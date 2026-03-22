# Anti-patterns à éviter

## Introduction

Connaissez-vous la notion d'anti-pattern en génie logiciel ?
C'est une solution qui semble raisonnable au premier abord
mais qui crée plus de problèmes qu'elle n'en résout. En
cuisine, l'équivalent serait d'ajouter du sucre dans chaque
plat pour "améliorer le goût" : ça marche sur le moment,
mais les conséquences à long terme sont désastreuses.

Les pipelines CI/CD ont leurs propres anti-patterns, et ils
sont remarquablement courants. La plupart naissent de
décisions prises dans l'urgence ("je mets `always()` pour
être sûr que ça tourne") ou par manque de recul ("un seul
fichier, c'est plus simple"). Dans cette partie, vous allez
apprendre à reconnaître les six anti-patterns les plus
répandus et à les corriger systématiquement.

## Le workflow monolithique

Avez-vous déjà ouvert un fichier YAML de 500 lignes et
ressenti l'envie de le refermer immédiatement ? C'est
l'anti-pattern le plus courant : tout mettre dans un seul
workflow.

Le symptôme est évident : un fichier `ci-cd.yml` qui gère
le lint, les tests unitaires, les tests d'intégration, les
tests end-to-end, le build Docker, le scan de sécurité, le
déploiement staging, le déploiement production, les
notifications et le nettoyage. Ce fichier est devenu
l'unique point d'entrée, et personne n'ose le modifier de
peur de tout casser.

Les conséquences sont multiples. Le fichier est illisible :
il faut scroller pendant deux minutes pour trouver le job
de déploiement. Le débogage est difficile : quand le
pipeline échoue, il faut comprendre 500 lignes de contexte.
Les conflits Git sont fréquents : deux développeurs qui
modifient différentes parties du pipeline se retrouvent
à résoudre des conflits dans le même fichier. Et les
permissions sont mal gérées : comme tout est dans un seul
workflow, les permissions sont globales et trop larges.

La solution a été abordée dans la partie sur l'organisation :
découper par responsabilité.

```yaml
# ANTI-PATTERN : tout dans un fichier
# .github/workflows/ci-cd.yml (500 lignes)
name: CI/CD
on: [push, pull_request]
jobs:
  lint: [...]       # 50 lignes
  test: [...]       # 80 lignes
  test-e2e: [...]   # 60 lignes
  build: [...]      # 70 lignes
  scan: [...]       # 40 lignes
  deploy-stg: [...] # 60 lignes
  deploy-prd: [...] # 60 lignes
  notify: [...]     # 30 lignes
  cleanup: [...]    # 30 lignes
```

```yaml
# BONNE PRATIQUE : un fichier par responsabilité
# .github/workflows/ci.yml (~80 lignes)
# .github/workflows/cd-staging.yml (~60 lignes)
# .github/workflows/cd-production.yml (~70 lignes)
# .github/workflows/notify.yml (~30 lignes)
# .github/workflows/maintenance.yml (~30 lignes)
```

### Exemple pratique {id="exemple-pratique-monolithe"}

Voici un cas réel simplifié. L'équipe avait ce workflow
monolithique :

```yaml
name: Tout-en-un

on:
  push:
  pull_request:

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm ci
      - run: npx eslint .

  test:
    needs: lint
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
    steps:
      - uses: actions/checkout@v6
      - run: npm ci
      - run: npm test

  build-and-deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: docker build -t app .
      - run: docker push app
      - run: ssh server "docker pull && up"
```

Les problèmes : le build et le déploiement se font aussi
sur les PRs (inutile et dangereux), `npm ci` est dupliqué
dans chaque job sans cache, pas de filtres sur les
déclencheurs, le déploiement est dans le même workflow que
les tests.

Après refactorisation en deux fichiers séparés avec les
bonnes pratiques vues précédemment, chaque fichier fait
moins de 60 lignes, les PRs ne déclenchent que le lint et
les tests, et le déploiement est isolé avec ses propres
permissions et ses propres contrôles.

## Le runner self-hosted sans labels

Quand vous écrivez `runs-on: self-hosted` sans aucun label
supplémentaire, vous dites à GitHub : "exécute ce job sur
n'importe quel runner auto-hébergé disponible". C'est
l'équivalent d'envoyer un colis "quelque part en France"
sans adresse précise.

Dans une organisation qui possède plusieurs runners (un pour
le build, un pour le déploiement staging, un pour la
production), un job de déploiement production pourrait
s'exécuter sur le runner de staging, ou inversement.

```yaml
# ANTI-PATTERN
jobs:
  deploy:
    runs-on: self-hosted
    steps:
      - run: docker compose up -d

# BONNE PRATIQUE
jobs:
  deploy:
    runs-on: [self-hosted, linux, deploy, production]
    steps:
      - run: docker compose up -d
```

Les labels sont configurés lors de l'installation du runner.
Utilisez au minimum trois labels : `self-hosted` (obligatoire),
le système d'exploitation (`linux`, `macos`, `windows`), et
un label fonctionnel qui décrit le rôle du runner (`deploy`,
`build`, `staging`, `production`).

## Les secrets dans les commandes `run`

Cet anti-pattern est particulièrement dangereux. Il consiste
à interpoler les secrets directement dans les commandes
shell au lieu de les passer par des variables d'environnement.

```yaml
# ANTI-PATTERN : interpolation directe
steps:
  - run: |
      curl -H "Authorization: Bearer ${{
        secrets.API_TOKEN
      }}" https://api.example.com
      docker login -u user -p ${{
        secrets.REGISTRY_PASSWORD
      }} ghcr.io

# BONNE PRATIQUE : variables d'environnement
steps:
  - name: Appeler l'API
    env:
      API_TOKEN: ${{ secrets.API_TOKEN }}
    run: |
      curl -H "Authorization: Bearer $API_TOKEN" \
        https://api.example.com

  - name: Se connecter au registre
    uses: docker/login-action@v4
    with:
      registry: ghcr.io
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
```

Quand un secret est interpolé directement dans une commande
`run`, il se retrouve dans la ligne de commande du processus.
Sur un runner partagé, un autre processus pourrait le lire
via `/proc`. Et si le step utilise `set -x` (mode debug du
shell), le secret apparaît en clair dans les logs.

En passant par `env:`, le secret est transmis via
l'environnement du processus, ce qui est le mécanisme
standard et sécurisé pour transmettre des informations
sensibles à un programme.

### Exercice 1

Identifiez tous les anti-patterns dans le workflow suivant
et proposez une version corrigée.

```yaml
name: Deploy
on: push

jobs:
  everything:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v6
      - uses: cool-org/deploy-tool@latest
      - run: |
          echo ${{ secrets.SSH_KEY }} > key.pem
          chmod 600 key.pem
          ssh -i key.pem deploy@server \
            "docker pull app && docker up"
      - if: always()
        run: echo "Terminé"
      - if: always()
        run: rm -f key.pem
```

#### Correction exercice 1 {collapsible="true"}

Anti-patterns identifiés :

**1. Pas de filtres de déclencheurs** (`on: push` sans
branches ni paths). Le déploiement se déclenche sur chaque
push de chaque branche.

**2. Runner sans labels** (`runs-on: self-hosted`). Le job
peut s'exécuter sur n'importe quel runner.

**3. Action sur `@latest`** (`cool-org/deploy-tool@latest`).
Le code peut changer sans préavis.

**4. Secret écrit dans un fichier via `echo`**. La clé SSH
se retrouve dans la commande et potentiellement dans les logs.

**5. `if: always()` sur le step "Terminé"**. Ce step n'a
aucune utilité et consomme du temps inutilement.

**6. `if: always()` sur le nettoyage**. Correct dans
l'intention (nettoyer la clé), mais la clé ne devrait pas
être écrite de cette façon.

**7. Pas de `timeout-minutes`**. Le job peut rester bloqué
pendant 6 heures.

Version corrigée :

```yaml
name: Deploy

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  deploy:
    name: Deploiement production
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6

      # cool-org/deploy-tool@v2.1.0
      - uses: cool-org/deploy-tool@abc123def456789abc123def456789abc123def4

      - name: Deployer via SSH
        env:
          SSH_KEY: ${{ secrets.SSH_KEY }}
        run: |
          echo "$SSH_KEY" > /tmp/key.pem
          chmod 600 /tmp/key.pem
          ssh -i /tmp/key.pem \
            -o StrictHostKeyChecking=no \
            deploy@server \
            "docker compose pull && \
             docker compose up -d"

      - name: Nettoyer la clé SSH
        if: always()
        run: rm -f /tmp/key.pem
```

Le secret est passé via `env:` et écrit dans `/tmp` (pas
dans le workspace). L'action est épinglée par SHA. Le runner
a des labels. Le déclencheur filtre sur `main`.
`always()` est conservé uniquement sur le step de nettoyage
car c'est un cas légitime.

## L'abus de `if: always()`

L'utilisation systématique de `if: always()` sur tous les
steps est un anti-pattern insidieux. L'intention est souvent
bonne ("je veux être sûr que ça s'exécute"), mais le résultat
est que des steps inutiles s'exécutent après un échec,
consommant du temps et masquant le vrai problème.

```yaml
# ANTI-PATTERN
steps:
  - run: npm ci
    if: always()      # Inutile : premier step
  - run: npm run lint
    if: always()      # Dangereux : lint sans install
  - run: npm test
    if: always()      # Dangereux : test sans install
  - run: npm run build
    if: always()      # Dangereux : build sans install

# BONNE PRATIQUE
steps:
  - run: npm ci
  - run: npm run lint
  - run: npm test
  - run: npm run build
  # always() seulement pour le nettoyage
  - if: always()
    run: rm -rf tmp/
```

Chaque `always()` doit être justifié. Les cas légitimes
sont le nettoyage de ressources, l'upload de rapports de
test (pour diagnostiquer l'échec), et les notifications.

## L'absence de filtres sur les déclencheurs

Écrire `on: push` ou `on: [push, pull_request]` sans aucun
filtre est le moyen le plus sûr de gaspiller des minutes.
Chaque push sur chaque branche, chaque modification du
README, chaque ajout de commentaire dans le code déclenche
le pipeline complet.

```yaml
# ANTI-PATTERN
on:
  push:
  pull_request:

# BONNE PRATIQUE
on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md', 'LICENSE']
  pull_request:
    branches: [main]
    paths-ignore: ['docs/**', '*.md', 'LICENSE']
```

## L'absence de `timeout-minutes`

Par défaut, un job GitHub Actions peut s'exécuter pendant
**6 heures** avant d'être automatiquement annulé. Six heures.
Si un test boucle indéfiniment, si un `npm install` reste
bloqué sur un paquet, ou si un `docker build` ne répond plus,
vous perdez 360 minutes de facturation pour rien.

```yaml
# ANTI-PATTERN
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - run: npm test   # Peut tourner 6h

# BONNE PRATIQUE
jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15  # Maximum raisonnable
    steps:
      - run: npm test
```

La valeur du timeout dépend du job. Un lint prend rarement
plus de 5 minutes. Des tests unitaires dépassent rarement
15 minutes. Un build Docker prend rarement plus de 20 minutes.
Un déploiement prend rarement plus de 10 minutes. Mettez un
timeout légèrement supérieur au temps normal d'exécution.

### Exercice 2

Voici un tableau récapitulatif incomplet des anti-patterns.
Complétez les colonnes manquantes.

| Anti-pattern             | Conséquence                        | Correction                             |
|--------------------------|------------------------------------|----------------------------------------|
| Workflow monolithique    | ?                                  | ?                                      |
| ?                        | N'importe quel runner prend le job | Ajouter des labels                     |
| Secrets dans `run`       | ?                                  | ?                                      |
| `if: always()` partout   | ?                                  | Cibler avec `failure()` ou `success()` |
| ?                        | CI qui tourne pour rien            | ?                                      |
| Pas de `timeout-minutes` | ?                                  | ?                                      |

##### Correction exercice 2 {collapsible="true"}

| Anti-pattern                        | Conséquence                                                                       | Correction                                                               |
|-------------------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Workflow monolithique               | Illisible, conflits Git, impossible à déboguer, permissions trop larges           | Découper en workflows par responsabilité                                 |
| Runner `self-hosted` sans labels    | N'importe quel runner prend le job, déploiement sur le mauvais environnement      | Ajouter des labels : `[self-hosted, linux, deploy]`                      |
| Secrets dans `run` en clair         | Fuites dans les logs, visible dans `/proc`, risque d'exfiltration                 | Utiliser `env:` au niveau du step                                        |
| `if: always()` partout              | Steps inutiles après un échec, consommation de minutes, masquage du vrai problème | Cibler avec `failure()` ou `success()`, réserver `always()` au nettoyage |
| Pas de filtres sur les déclencheurs | CI qui tourne pour chaque push de chaque branche, gaspillage de minutes           | Utiliser `branches`, `paths`, `paths-ignore`, `types`                    |
| Pas de `timeout-minutes`            | Runners bloqués pendant 6h (défaut), gaspillage massif de minutes                 | Toujours déclarer un timeout adapté au job                               |

## Exercice final

Vous êtes chargé de l'audit CI/CD d'un projet open-source.
Le mainteneur vous fournit le workflow suivant et vous
demande un rapport de recommandations. Identifiez tous les
anti-patterns, évaluez leur gravité (critique, importante,
mineure), et proposez une version corrigée du workflow.

```yaml
name: CI

on: [push, pull_request]

permissions: write-all

jobs:
  ci:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
      - uses: random-org/super-linter@main
      - run: npm ci
      - run: npm test
      - if: always()
        run: npm run build
      - run: |
          docker login ghcr.io -u ${{ github.actor }} \
            -p ${{ secrets.GITHUB_TOKEN }}
          docker build -t ghcr.io/org/app .
          docker push ghcr.io/org/app:latest
      - run: |
          echo ${{ secrets.DEPLOY_KEY }} > key
          ssh -i key user@prod "docker pull && up"
      - if: always()
        run: echo "Pipeline terminé"
```

### Correction exercice final {collapsible="true"}

Voici le rapport d'audit avec les anti-patterns identifiés :

**1. CRITIQUE -- `permissions: write-all`**

Toutes les permissions sont accordées. Sur un dépôt
**public** avec un runner self-hosted, c'est une faille de
sécurité majeure. Une PR malveillante peut exécuter du code
avec des permissions complètes sur le dépôt.

**2. CRITIQUE -- Runner self-hosted sur dépôt open-source**

Un runner self-hosted sur un dépôt public est dangereux :
n'importe qui peut ouvrir une PR qui exécute du code
arbitraire sur votre machine. GitHub déconseille
explicitement cette configuration.

**3. CRITIQUE -- Secret SSH écrit via `echo`**

La clé de déploiement est écrite dans un fichier via `echo`
avec interpolation directe. Elle est exposée dans la ligne
de commande et potentiellement dans les logs.

**4. IMPORTANTE -- Action sur `@main`**

`random-org/super-linter@main` pointe vers une branche
mouvante. Le code peut changer sans contrôle.

**5. IMPORTANTE -- Pas de filtres de déclencheurs**

`on: [push, pull_request]` sans branches ni paths.
Le pipeline tourne sur chaque push de chaque branche.

**6. IMPORTANTE -- Pas de `timeout-minutes`**

Le job peut rester bloqué 6 heures.

**7. IMPORTANTE -- Runner sans labels**

`runs-on: self-hosted` sans qualification.

**8. IMPORTANTE -- `docker login` en ligne de commande**

Le token est passé en argument via `-p ${{ secrets... }}`.

**9. MINEURE -- `if: always()` sur le build**

Le build s'exécute même si les tests échouent, ce qui
gaspille du temps et n'a pas de sens.

**10. MINEURE -- `if: always()` sur "Pipeline terminé"**

Ce step n'a aucune utilité fonctionnelle.

**11. MINEURE -- Pas de `name:` sur les steps**

Les logs sont difficiles à lire.

Version corrigée (pour un dépôt public, on utilise les
runners GitHub-hosted) :

```yaml
name: Integration continue

on:
  pull_request:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']

permissions:
  contents: read

jobs:
  lint:
    name: Analyse statique
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Installer Node.js
        uses: actions/setup-node@v6
        with:
          node-version: '20'

      # random-org/super-linter@v5.0.0
      - name: Linter
        uses: random-org/super-linter@abc123def456789abc123def456789abc123def4

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Installer Node.js
        uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Installer les dépendances
        run: npm ci

      - name: Lancer les tests
        run: npm test
```

Le build Docker et le déploiement sont déplacés dans un
workflow `cd.yml` séparé, déclenché uniquement sur push vers
`main`, avec les permissions appropriées et un runner
GitHub-hosted pour le build. Le déploiement nécessite une
refonte plus profonde pour être sécurisé (utilisation d'un
runner self-hosted privé avec labels, secrets d'environnement,
approbation manuelle).

## Conclusion de la partie

Les anti-patterns CI/CD sont comme des dettes techniques :
ils s'accumulent silencieusement jusqu'à ce qu'ils causent
un incident. En apprenant à les reconnaître, vous développez un regard critique qui vous sera précieux
tout au long de votre carrière. La prochaine fois que vous
relirez un pipeline, posez-vous systématiquement la question :
"Quel anti-pattern se cache ici ?" Vous serez surpris de
la fréquence à laquelle vous en trouverez.
