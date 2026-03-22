# Organisation et maintenabilité des workflows

## Introduction

Avez-vous déjà ouvert un projet dont le code source tenait
dans un seul fichier de 3000 lignes ? Personne n'oserait
écrire une application entière dans un unique fichier, et
pourtant, c'est exactement ce que font beaucoup d'équipes avec
leurs workflows GitHub Actions. Un fichier `ci-cd.yml` de
500 lignes qui gère le lint, les tests, le build, le scan de
sécurité et le déploiement, le tout dans un bloc monolithique
impossible à relire.

Tout comme vous organisez votre code applicatif en modules,
classes et fonctions, vos workflows méritent une architecture
réfléchie. Dans cette partie, vous allez apprendre à structurer
vos fichiers de workflows pour qu'ils restent lisibles,
maintenables et évolutifs, même quand votre équipe grandit et
que vos besoins se complexifient.

### Le principe de responsabilité unique appliqué aux workflows

Connaissez-vous le principe de responsabilité unique en
programmation orientée objet ? Il stipule qu'une classe ne
devrait avoir qu'une seule raison de changer. Ce principe
s'applique remarquablement bien aux workflows CI/CD.

Un workflow qui fait tout -- lint, tests, build, déploiement,
notifications, nettoyage -- a autant de raisons de changer
qu'il a de responsabilités. Modifier le déclencheur du
déploiement risque de casser les tests. Ajouter une étape de
lint oblige à relire tout le fichier. L'équipe infrastructure
et l'équipe développement modifient le même fichier et
génèrent des conflits.

La solution est de découper vos workflows par responsabilité.
Chaque workflow a un rôle clair, un déclencheur adapté, et
peut évoluer indépendamment des autres.

Voici une organisation type pour un projet web :

```
.github/
  workflows/
    ci.yml            # Lint + Tests (sur PR)
    cd.yml            # Build + Deploy (sur merge main)
    release.yml       # Gestion des releases
    maintenance.yml   # Nettoyage, mises à jour
  actions/
    setup-projet/
      action.yml      # Action composite réutilisable
```

```mermaid
graph TD
    A[Développeur pousse du code]
    A -->|Pull Request| B[ci.yml]
    A -->|Merge sur main| C[cd.yml]
    A -->|Tag v*| D[release.yml]
    E[Cron hebdomadaire] --> F[maintenance.yml]

    B --> B1[Lint]
    B --> B2[Tests]

    C --> C1[Build + Push GHCR]
    C --> C2[Scan Trivy]
    C --> C3[Déploiement]

    D --> D1[Changelog]
    D --> D2[Release GitHub]

    F --> F1[Nettoyage images]
    F --> F2[Audit dépendances]
```

Avec cette organisation, un développeur qui cherche à
comprendre le processus de déploiement ouvre uniquement
`cd.yml`. S'il veut modifier les règles de lint, il ne
touche qu'à `ci.yml`. Les responsabilités sont claires, les
fichiers restent courts, et les conflits Git deviennent rares.

#### Exemple pratique {id="exemple-pratique-responsabilite"}

Prenons un projet e-commerce. L'équipe a d'abord tout mis dans
un seul workflow. Après plusieurs mois de maintenance
douloureuse, ils ont restructuré comme suit :

```yaml
# .github/workflows/ci.yml
name: Integration continue

on:
  pull_request:
    branches: [main, develop]
    paths-ignore: ['docs/**', '*.md', 'LICENSE']

permissions:
  contents: read

jobs:
  lint:
    name: Analyse statique
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
      - name: ESLint
        run: npx eslint . --max-warnings 0
      - name: Prettier
        run: npx prettier --check .

  test:
    name: Tests unitaires et integration
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
      - name: Lancer les tests
        run: npm test
```

```yaml
# .github/workflows/cd.yml
name: Deploiement continu

on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md', 'LICENSE']

permissions:
  contents: read

jobs:
  build:
    name: Build et push
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
      # ... build et push vers GHCR

  deploy:
    name: Deploiement production
    needs: build
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
    steps:
      # ... deploiement via docker compose
```

Chaque fichier fait moins de 60 lignes. Chaque fichier a un
déclencheur adapté à sa responsabilité. Chaque fichier peut
être relu et compris en quelques minutes.

#### Exercice 1

Vous avez hérité d'un projet dont le workflow unique contient
les responsabilités suivantes : lint ESLint, tests unitaires
Jest, tests end-to-end Cypress, build Docker, scan Trivy,
déploiement staging, déploiement production, notification
Slack en cas d'échec, et nettoyage hebdomadaire des anciennes
images Docker.

Proposez un découpage en fichiers de workflows distincts.
Pour chaque fichier, indiquez son nom, sa responsabilité, et
son déclencheur principal.

##### Correction exercice 1 {collapsible="true"}

Voici un découpage cohérent en cinq fichiers :

**`ci.yml`** -- Intégration continue, déclenché sur
`pull_request` vers `main` et `develop` :
responsable du lint ESLint, des tests unitaires Jest et des
tests end-to-end Cypress.

**`cd-staging.yml`** -- Déploiement staging, déclenché sur
`push` vers `develop` :
responsable du build Docker, du scan Trivy, et du déploiement
sur l'environnement de staging.

**`cd-production.yml`** -- Déploiement production, déclenché
sur `push` vers `main` ou via `workflow_dispatch` :
responsable du build Docker, du scan Trivy, et du déploiement
sur l'environnement de production avec approbation manuelle.

**`notify.yml`** -- Notifications, déclenché via
`workflow_run` quand `ci.yml`, `cd-staging.yml` ou
`cd-production.yml` échouent :
responsable de l'envoi des alertes Slack.

**`maintenance.yml`** -- Maintenance, déclenché sur
`schedule` (cron hebdomadaire) :
responsable du nettoyage des anciennes images Docker sur le
registre et sur les runners.

Le point clé de ce découpage : chaque workflow a une seule
raison de changer. L'ajout d'un nouveau linter ne touche que
`ci.yml`. Un changement de provider de notifications ne
touche que `notify.yml`. Les équipes peuvent travailler en
parallèle sans se marcher dessus.

### Nommer et commenter pour la lisibilité

Vous êtes-vous déjà retrouvé à lire les logs d'un workflow
en échec, à chercher quel step a planté parmi une série de
`Run actions/checkout@v6`, `Run npm ci`, `Run echo...` ?
Sans noms explicites, les logs de GitHub Actions deviennent
un cauchemar à déboguer.

La propriété `name:` existe à trois niveaux dans un workflow :
sur le workflow lui-même, sur les jobs, et sur les steps. Elle
est optionnelle partout, et c'est justement le piège. Beaucoup
de développeurs l'omettent pour gagner quelques secondes
d'écriture, et perdent ensuite des minutes à chaque
investigation.

Voici la différence dans les logs :

**Sans `name:` :**

```
Run actions/checkout@v6       ✓
Run npm ci                    ✓
Run npm run lint              ✗
Run npm test                  -
```

**Avec `name:` :**

```
Checkout du code source       ✓
Installation des dépendances  ✓
Analyse ESLint                ✗
Tests unitaires               -
```

La règle est simple : chaque step doit avoir un `name:` qui
décrit ce qu'il fait en langage humain, pas en langage
technique. Écrivez "Vérifier le formatage du code" plutôt
que "Run prettier --check".

Pour les commentaires YAML, adoptez la même philosophie que
pour le code applicatif : commentez le **pourquoi**, pas le
**quoi**. Un step nommé "Build et push vers GHCR" n'a pas
besoin d'un commentaire qui dit "Ce step build et push vers
GHCR". En revanche, un commentaire qui explique pourquoi on
utilise `cancel-in-progress: false` sur le job de déploiement
est précieux.

```yaml
jobs:
  deploy:
    # On ne cancel jamais un déploiement en cours :
    # un rollout interrompu peut laisser l'app dans
    # un état incohérent.
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - name: Vérifier la santé post-déploiement
        # Délai de 10s pour laisser le conteneur
        # démarrer complètement avant le health check.
        run: |
          sleep 10
          curl --fail --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health
```

#### Exercice 2

Le workflow suivant fonctionne mais manque cruellement de
lisibilité. Ajoutez des `name:` pertinents à chaque step
et des commentaires YAML là où le "pourquoi" n'est pas
évident.

```yaml
on:
  push:
    branches: [main]

jobs:
  job1:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run build
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

##### Correction exercice 2 {collapsible="true"}

Voici le workflow amélioré avec des noms explicites et des
commentaires pertinents :

```yaml
name: Build et publication de l'image Docker

on:
  push:
    branches: [main]

jobs:
  build-and-push:
    name: Build applicatif et push vers GHCR
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    steps:
      - name: Checkout du code source
        uses: actions/checkout@v6

      - name: Installer Node.js 20
        uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Installer les dépendances
        run: npm ci

      - name: Compiler l'application
        run: npm run build

      - name: Se connecter au registre GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # On tag avec :latest pour simplifier le
      # docker compose pull côté déploiement.
      # En production, préférez un tag basé sur
      # le SHA du commit pour la traçabilité.
      - name: Construire et publier l'image Docker
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: >-
            ghcr.io/${{ github.repository }}:latest
```

Les améliorations apportées sont les suivantes. Le workflow a
un `name:` descriptif. Le job est renommé de `job1` à
`build-and-push`. Chaque step a un `name:` en français qui
décrit l'action en langage clair. Un commentaire explique le
choix du tag `:latest` et ses limites. Les `permissions` sont
déclarées explicitement.

### Versionner les workflows comme du code applicatif

Avez-vous déjà modifié un workflow directement sur la branche
`main` parce que "c'est juste de la CI, pas du vrai code" ?
Cette pratique est la source de nombreux incidents en
entreprise.

Les fichiers de workflows sont du code. Ils méritent le même
traitement que votre code applicatif : branches, pull requests,
revues de code, et historique Git propre.

Concrètement, cela signifie trois choses.

Premièrement, toute modification de workflow passe par une
pull request. Cela permet à un pair de relire les changements,
de détecter les erreurs de syntaxe YAML, et de valider la
logique du pipeline avant qu'elle n'atteigne `main`.

Deuxièmement, les messages de commit sont explicites. Un
commit "fix CI" ne dit rien. Un commit "ci: ajouter le cache
npm pour réduire le temps d'install de 2min" est utile dans
six mois quand on cherchera pourquoi cette ligne de cache
existe.

Troisièmement, on utilise les conventions de commit pour les
workflows. Le préfixe `ci:` dans les commits conventionnels
existe pour cette raison : il permet de filtrer l'historique
et de retrouver rapidement les changements liés aux pipelines.

```mermaid
sequenceDiagram
    participant D as Développeur
    participant B as Branche feature
    participant PR as Pull Request
    participant R as Relecteur
    participant M as Branche main

    D->>B: ci: ajouter cache npm
    B->>PR: Ouvrir la PR
    PR->>R: Demande de revue
    R->>PR: Approuve avec commentaires
    PR->>M: Merge
    M->>M: Le workflow modifié s'exécute
```

## Exercice final

Vous rejoignez une équipe qui maintient une application
Node.js avec un backend Express et un frontend React.
Le projet possède un unique fichier de workflow de 180 lignes
qui gère tout : lint du frontend et du backend, tests
unitaires, tests d'intégration avec PostgreSQL, build Docker
multi-stage, push vers GHCR, et déploiement via SSH sur un
serveur distant.

Votre mission : proposer une réorganisation complète.
Fournissez l'arborescence des fichiers sous `.github/`,
le contenu squelette de chaque workflow (avec les `name:`,
les déclencheurs, les jobs, mais sans le détail de chaque
step), et un court paragraphe justifiant chaque découpage.
Pensez à inclure une action composite pour la logique
partagée entre les workflows.

### Correction exercice final {collapsible="true"}

Voici l'arborescence proposée :

```
.github/
  actions/
    setup-backend/
      action.yml
    setup-frontend/
      action.yml
  workflows/
    ci-backend.yml
    ci-frontend.yml
    cd.yml
```

**Action composite `setup-backend` :**

```yaml
# .github/actions/setup-backend/action.yml
name: 'Setup backend'
description: 'Node.js, cache npm, install backend'

inputs:
  node_version:
    required: false
    default: '20'

runs:
  using: 'composite'
  steps:
    - uses: actions/setup-node@v6
      with:
        node-version: ${{ inputs.node_version }}
    - uses: actions/cache@v5
      with:
        path: backend/node_modules
        key: >-
          back-${{ runner.os }}-${{
            hashFiles('backend/package-lock.json')
          }}
    - shell: bash
      working-directory: backend
      run: npm ci
```

L'action `setup-frontend` suit le même modèle pour le
répertoire `frontend/`.

**Workflow `ci-backend.yml` :**

```yaml
name: CI Backend

on:
  pull_request:
    branches: [main]
    paths: ['backend/**']

jobs:
  lint-backend:
    name: Lint du backend
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-backend
      # ... lint

  test-backend:
    name: Tests du backend
    needs: lint-backend
    runs-on: ubuntu-latest
    timeout-minutes: 15
    services:
      postgres:
        image: postgres:16
        # ... configuration
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-backend
      # ... tests unitaires et intégration
```

**Workflow `ci-frontend.yml` :**

```yaml
name: CI Frontend

on:
  pull_request:
    branches: [main]
    paths: ['frontend/**']

jobs:
  lint-frontend:
    name: Lint du frontend
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-frontend
      # ... lint

  test-frontend:
    name: Tests du frontend
    needs: lint-frontend
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-frontend
      # ... tests
```

**Workflow `cd.yml` :**

```yaml
name: Deploiement continu

on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']

jobs:
  build:
    name: Build et push Docker
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v6
      # ... build multi-stage, push GHCR

  deploy:
    name: Deploiement production
    needs: build
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      # ... docker compose pull + up
```

**Justification du découpage :**

Le backend et le frontend ont des cycles de vie différents.
Grâce au filtrage `paths`, une modification du frontend ne
déclenche pas les tests du backend (et inversement). Cela
divise le temps de CI par deux dans la majorité des cas.

Le workflow de déploiement est séparé car il n'a pas le même
déclencheur (push sur `main` vs pull request), pas le même
runner (self-hosted vs GitHub-hosted), et pas les mêmes
permissions.

Les actions composites mutualisent la logique d'installation
et de cache, évitant la duplication entre `ci-backend.yml` et
`cd.yml`.

## Conclusion de la partie

L'organisation des workflows est un investissement qui se
rentabilise dès que l'équipe dépasse un développeur. En
appliquant le principe de responsabilité unique, en nommant
chaque élément avec soin, et en versionnant les workflows
avec la même rigueur que le code applicatif, vous posez les
fondations d'un pipeline maintenable dans la durée. Ces
pratiques paraissent simples, et elles le sont. C'est
justement leur simplicité qui les rend si puissantes :
elles éliminent des classes entières de problèmes avant
même qu'ils ne surviennent.
