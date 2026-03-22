# Performance et optimisation des coûts

## Introduction

Avez-vous déjà attendu 20 minutes qu'un pipeline termine
alors que vous venez de corriger une simple faute de frappe
dans un commentaire ? Ou découvert en fin de mois que votre
organisation a consommé 15 000 minutes GitHub Actions, dont
la moitié pour des exécutions inutiles ?

C'est un peu comme laisser tourner toutes les machines d'une
usine pour produire un seul boulon. Le résultat est correct,
mais le gaspillage est considérable. Un pipeline performant,
c'est un pipeline qui ne fait que le travail strictement
nécessaire, au bon moment, et le plus vite possible.

Dans cette partie, vous allez apprendre à réduire le temps
d'exécution de vos workflows et à maîtriser leur consommation
de minutes facturées, sans sacrifier la fiabilité.

### Le cache des dépendances

Combien de temps votre pipeline passe-t-il à télécharger et
installer les mêmes dépendances, exécution après exécution ?
Sur un projet Node.js typique, l'étape `npm ci` peut prendre
entre 30 secondes et 2 minutes. Multipliez cela par 10 pull
requests par jour, 5 jours par semaine, et vous obtenez
entre 25 et 100 minutes perdues chaque semaine à refaire
exactement la même chose.

Le cache GitHub Actions résout ce problème. L'action
`actions/cache` stocke un répertoire entre les exécutions
et le restaure quand la clé de cache correspond. Quand vos
dépendances ne changent pas (ce qui est le cas la plupart
du temps), l'installation est quasi instantanée.

Le mécanisme repose sur une clé de cache calculée
dynamiquement. La stratégie la plus courante utilise la
fonction `hashFiles()` sur le fichier de verrouillage des
dépendances. Si le `package-lock.json` n'a pas changé, le
hash reste le même, et le cache est restauré.

```yaml
steps:
  - name: Restaurer le cache des dépendances
    uses: actions/cache@v5
    id: cache-deps
    with:
      path: node_modules
      key: >-
        deps-${{ runner.os }}-${{
          hashFiles('package-lock.json')
        }}
      restore-keys: |
        deps-${{ runner.os }}-

  - name: Installer les dépendances
    if: steps.cache-deps.outputs.cache-hit != 'true'
    run: npm ci
```

```mermaid
flowchart TD
    A[Début du job] --> B{Cache disponible ?}
    B -->|Oui| C[Restaurer node_modules]
    B -->|Non| D[npm ci]
    D --> E[Sauvegarder dans le cache]
    C --> F[Suite du pipeline]
    E --> F
```

Le champ `restore-keys` est une subtilité importante. Si la
clé exacte n'est pas trouvée, GitHub cherche un cache dont
la clé commence par le préfixe indiqué. Le cache sera
partiellement périmé, mais `npm ci` n'aura qu'à mettre à
jour les paquets modifiés au lieu de tout retélécharger.

Quelques règles à retenir pour un cache efficace :
utilisez toujours le fichier de verrouillage
(`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`) dans
le `hashFiles()`, jamais le `package.json` seul. Incluez
`runner.os` dans la clé, car les binaires natifs diffèrent
entre Linux et macOS. Enfin, le cache GitHub Actions a une
limite de 10 Go par dépôt : les entrées les moins utilisées
sont évincées automatiquement.

#### Exemple pratique {id="exemple-pratique-cache"}

Voici un comparatif de temps d'exécution sur un projet
réel avec 1 200 dépendances npm :

| Scénario                          | Durée |
|-----------------------------------|-------|
| Sans cache (`npm ci` complet)     | 1m42s |
| Avec cache (hit exact)            | 8s    |
| Avec cache (hit partiel via restore-keys) | 22s |

Le gain est spectaculaire : le cache exact divise le temps
par 12. Même un hit partiel divise le temps par 4.

Pour un projet Python avec pip :

```yaml
steps:
  - name: Restaurer le cache pip
    uses: actions/cache@v5
    with:
      path: ~/.cache/pip
      key: >-
        pip-${{ runner.os }}-${{
          hashFiles('requirements.txt')
        }}
      restore-keys: |
        pip-${{ runner.os }}-

  - name: Installer les dépendances
    run: pip install -r requirements.txt
```

#### Exercice 1

Votre projet utilise un monorepo avec un backend Python
(dépendances dans `backend/requirements.txt`) et un frontend
React (dépendances dans `frontend/package-lock.json`).
Écrivez les steps de cache pour les deux parties, en
veillant à ce que chaque cache soit indépendant et que les
clés soient correctement construites.

##### Correction exercice 1 {collapsible="true"}

Voici les steps de cache pour le monorepo :

```yaml
steps:
  # Cache du backend Python
  - name: Restaurer le cache pip du backend
    uses: actions/cache@v5
    id: cache-backend
    with:
      path: ~/.cache/pip
      key: >-
        pip-${{ runner.os }}-${{
          hashFiles(
            'backend/requirements.txt'
          )
        }}
      restore-keys: |
        pip-${{ runner.os }}-

  - name: Installer les dépendances backend
    if: >-
      steps.cache-backend.outputs.cache-hit
      != 'true'
    working-directory: backend
    run: pip install -r requirements.txt

  # Cache du frontend React
  - name: Restaurer le cache npm du frontend
    uses: actions/cache@v5
    id: cache-frontend
    with:
      path: frontend/node_modules
      key: >-
        npm-${{ runner.os }}-${{
          hashFiles(
            'frontend/package-lock.json'
          )
        }}
      restore-keys: |
        npm-${{ runner.os }}-

  - name: Installer les dépendances frontend
    if: >-
      steps.cache-frontend.outputs.cache-hit
      != 'true'
    working-directory: frontend
    run: npm ci
```

Points importants : chaque cache a un préfixe différent
(`pip-` vs `npm-`) pour éviter les collisions. Les chemins
de `hashFiles()` pointent vers le bon fichier de verrouillage
dans le bon sous-répertoire. Le `working-directory` garantit
que les commandes s'exécutent au bon endroit.

### Le cache de build Docker

Saviez-vous que GitHub Actions propose un système de cache
spécifique pour les builds Docker ? Le build d'une image
Docker est souvent l'étape la plus longue d'un pipeline,
car il implique le téléchargement d'images de base,
l'installation de dépendances système, et la compilation
de l'application.

L'action `docker/build-push-action` supporte le cache
GitHub Actions nativement via les options `cache-from` et
`cache-to`. Grâce au cache, seules les couches Docker qui
ont changé sont reconstruites.

```yaml
steps:
  - name: Build et push de l'image
    uses: docker/build-push-action@v7
    with:
      context: .
      push: true
      tags: ghcr.io/${{ github.repository }}:latest
      cache-from: type=gha
      cache-to: type=gha,mode=max
```

L'option `mode=max` est importante : elle met en cache toutes
les couches intermédiaires, pas seulement les couches finales.
Cela maximise les chances de hit sur les couches inchangées.

Pour tirer le meilleur parti du cache Docker, structurez
votre Dockerfile de façon à placer les couches les plus
stables en premier. Les dépendances système changent rarement,
les dépendances applicatives changent parfois, et le code
source change souvent. En respectant cet ordre, le cache
reste valide plus longtemps.

```dockerfile
# Couche 1 : image de base (change rarement)
FROM node:20-alpine

WORKDIR /app

# Couche 2 : dépendances (change parfois)
COPY package.json package-lock.json ./
RUN npm ci --production

# Couche 3 : code source (change souvent)
COPY . .

RUN npm run build
```

### Filtrer les déclencheurs pour éviter les exécutions inutiles

Avez-vous vraiment besoin de relancer tout le pipeline quand
vous corrigez une faute d'orthographe dans le README ? La
réponse est évidemment non, mais c'est pourtant ce qui se
passe par défaut si vous déclenchez sur `push` sans filtre.

Les options `paths`, `paths-ignore`, `branches` et
`branches-ignore` sont vos meilleurs alliés pour maîtriser
les coûts. Un filtrage bien pensé peut réduire le nombre
d'exécutions de 30 à 50 % sur un projet actif.

```yaml
on:
  push:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - 'LICENSE'
      - '.gitignore'
      - '.editorconfig'
  pull_request:
    branches: [main]
    paths:
      - 'src/**'
      - 'tests/**'
      - 'package.json'
      - 'package-lock.json'
      - 'Dockerfile'
      - 'docker-compose.yml'
      - '.github/workflows/**'
```

Notez la nuance entre les deux approches. Sur `push` vers
`main`, on utilise `paths-ignore` pour exclure quelques
fichiers non critiques. Sur `pull_request`, on utilise `paths`
pour lister explicitement les fichiers qui justifient une
exécution. L'approche `paths` est plus stricte et convient
aux PRs où l'on veut économiser le maximum de minutes.

N'oubliez pas d'inclure `.github/workflows/**` dans vos
filtres `paths` : quand un développeur modifie le pipeline
lui-même, il faut bien sûr que le pipeline se déclenche pour
valider la modification.

#### Exercice 2

Votre projet a la structure suivante. Proposez les filtres
`paths` et `paths-ignore` optimaux pour le workflow CI et
le workflow CD.

```
projet/
  src/
    backend/
    frontend/
  tests/
  docs/
  scripts/
  docker-compose.yml
  Dockerfile
  package.json
  package-lock.json
  README.md
  CHANGELOG.md
  LICENSE
  .github/workflows/
```

##### Correction exercice 2 {collapsible="true"}

**Workflow CI** (déclenché sur PR) -- approche `paths`
explicite :

```yaml
on:
  pull_request:
    branches: [main]
    paths:
      - 'src/**'
      - 'tests/**'
      - 'package.json'
      - 'package-lock.json'
      - '.github/workflows/ci.yml'
```

On inclut uniquement les fichiers qui impactent le résultat
du lint et des tests. Le `Dockerfile` et le
`docker-compose.yml` ne sont pas inclus car la CI ne fait
pas de build Docker.

**Workflow CD** (déclenché sur push main) -- approche
`paths-ignore` :

```yaml
on:
  push:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - 'LICENSE'
      - 'scripts/**'
```

Le CD doit se déclencher pour tout changement de code, de
dépendances ou de configuration Docker. On exclut seulement
les fichiers qui n'impactent jamais le build ni le
déploiement. Le répertoire `scripts/` est exclu en supposant
qu'il contient des scripts utilitaires locaux sans impact
sur l'application.

### Paralléliser les jobs indépendants

Par défaut, les jobs d'un workflow s'exécutent en parallèle
sauf si vous ajoutez `needs:` pour créer des dépendances.
C'est une propriété puissante, mais beaucoup de développeurs
la sous-exploitent en mettant des `needs:` partout "par
sécurité".

La question à se poser est simple : ce job a-t-il réellement
besoin du résultat du job précédent pour fonctionner ? Si le
lint et les tests ne partagent aucune donnée, ils peuvent
tourner en parallèle. Le temps total du pipeline sera le
temps du job le plus long, pas la somme des deux.

```mermaid
graph LR
    subgraph Séquentiel
        A1[Lint 2min] --> A2[Tests 5min]
        A2 --> A3[Build 3min]
    end

    subgraph Parallèle
        B1[Lint 2min] --> B3[Build 3min]
        B2[Tests 5min] --> B3
    end
```

Dans l'exemple séquentiel, le pipeline prend 10 minutes.
Dans l'exemple parallèle, il prend 8 minutes (le lint et les
tests tournent en même temps, puis le build attend les deux).
Sur un pipeline plus complexe avec des tests end-to-end,
des tests de performance et de l'analyse de sécurité, le gain
peut atteindre 40 à 50 %.

Attention cependant : la parallélisation a un coût. Chaque
job parallèle consomme un runner distinct, donc des minutes
facturées séparément. Sur un forfait limité, il faut
arbitrer entre la vitesse et le coût. La bonne pratique est
de paralléliser les jobs longs et de garder en séquentiel
les jobs courts dont le résultat conditionne la suite.

### Matrices et fail-fast

La stratégie `matrix` permet de tester sur plusieurs
combinaisons en parallèle. L'option `fail-fast` (activée
par défaut) arrête toutes les combinaisons dès que l'une
échoue, ce qui économise des minutes.

```yaml
jobs:
  test:
    strategy:
      matrix:
        node-version: [18, 20, 22]
        os: [ubuntu-latest]
      fail-fast: true
      max-parallel: 2
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: >-
            ${{ matrix.node-version }}
      - run: npm ci
      - run: npm test
```

L'option `max-parallel` limite le nombre de jobs simultanés.
Cela peut sembler contre-productif, mais c'est utile dans
deux cas : quand vos runners sont partagés avec d'autres
projets (pour ne pas monopoliser les ressources), ou quand
vos tests accèdent à une ressource externe avec un nombre
de connexions limité.

## Exercice final

Vous êtes responsable CI/CD d'un projet qui compte 5
développeurs. Le pipeline actuel prend 18 minutes en moyenne
et consomme environ 8 000 minutes GitHub Actions par mois.
Votre objectif : réduire le temps moyen à moins de 10 minutes
et la consommation mensuelle à moins de 5 000 minutes.

Voici le pipeline actuel :

```yaml
name: CI/CD

on:
  push:
  pull_request:

jobs:
  pipeline:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '20'
      - run: npm ci                    # 2min
      - run: npx eslint .             # 1min
      - run: npx prettier --check .   # 30s
      - run: npm test                  # 4min
      - run: npm run build             # 3min
      - run: docker build -t app .     # 5min
      - run: docker push app           # 2min
```

Identifiez tous les problèmes de performance, puis proposez
un workflow optimisé avec vos améliorations. Justifiez chaque
changement et estimez le gain obtenu.

### Correction exercice final {collapsible="true"}

Les problèmes identifiés dans le pipeline actuel sont les
suivants.

**Aucun filtre de déclenchement** : le pipeline se lance
sur chaque push de chaque branche et chaque PR, y compris
pour des modifications de documentation.

**Pas de cache** : `npm ci` retélécharge 100 % des
dépendances à chaque exécution (2 minutes perdues).

**Un seul job séquentiel** : le lint, les tests et le build
s'enchaînent sans parallélisation.

**Pas de cache Docker** : l'image est reconstruite
entièrement à chaque fois (5 minutes).

**Build et push sur les PRs** : inutile, les PRs ne
devraient faire que lint + tests.

Voici le workflow optimisé :

```yaml
name: CI/CD Optimise

on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md', 'LICENSE']
  pull_request:
    branches: [main]
    paths-ignore: ['docs/**', '*.md', 'LICENSE']

jobs:
  lint:
    name: Analyse statique
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Restaurer le cache npm
        uses: actions/cache@v5
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-${{
              hashFiles('package-lock.json')
            }}

      - name: Installer les dépendances
        run: npm ci

      - name: ESLint
        run: npx eslint .

      - name: Prettier
        run: npx prettier --check .

  test:
    name: Tests
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Restaurer le cache npm
        uses: actions/cache@v5
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-${{
              hashFiles('package-lock.json')
            }}

      - name: Installer les dépendances
        run: npm ci

      - name: Lancer les tests
        run: npm test

  build:
    name: Build et push Docker
    needs: [lint, test]
    if: >-
      github.event_name == 'push'
      && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v6

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build et push avec cache
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: >-
            ghcr.io/${{
              github.repository
            }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**Estimation des gains :**

| Amélioration | Gain estimé |
|---|---|
| Cache npm (hit) | -1m45s par exécution |
| Lint et tests en parallèle | -1m30s (au lieu de séquentiel) |
| Cache Docker (hit partiel) | -2m30s sur le build |
| Pas de build sur les PRs | -7min par PR |
| Filtres `paths-ignore` | -30% d'exécutions |

Le temps sur une PR passe de 18 minutes à environ 5 minutes
(lint + tests en parallèle, avec cache). Le temps sur un
merge passe de 18 minutes à environ 9 minutes (lint + tests
en parallèle, puis build avec cache Docker). La consommation
mensuelle estimée passe de 8 000 à environ 3 500 minutes.

## Conclusion de la partie

La performance d'un pipeline n'est pas un luxe, c'est un
facteur direct de productivité. Chaque minute gagnée sur le
pipeline est une minute de feedback plus rapide pour le
développeur. Le cache des dépendances, le cache Docker, le
filtrage des déclencheurs et la parallélisation sont quatre
leviers complémentaires qui, combinés, peuvent diviser par
deux ou trois le temps et le coût de vos pipelines. Le plus
important est de mesurer avant d'optimiser : regardez vos
logs, identifiez les étapes les plus longues, et concentrez
vos efforts là où le gain est le plus significatif.
