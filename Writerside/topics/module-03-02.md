# Configuration des jobs

## Introduction

Un workflow sans jobs, c'est comme un plan de bataille
sans troupes. Les jobs sont les unités d'exécution
de votre pipeline : chacun tourne sur sa propre
machine, avec son propre environnement, et peut
réussir ou échouer indépendamment des autres.

Pensez à un restaurant. Le chef (le workflow)
coordonne plusieurs postes : l'entrée, le plat, le
dessert. Chaque poste (un job) a son propre espace
de travail et ses propres ustensiles. Certains postes
dépendent des autres (le dessert attend que le plat
soit servi), d'autres travaillent en parallèle
(l'entrée et la mise en place du plat). Bien
configurer vos jobs, c'est orchestrer cette cuisine
pour que le service soit fluide.

## Les runners : où s'exécutent vos jobs

Où tourne votre code quand GitHub Actions l'exécute ?
Sur des machines virtuelles éphémères, créées
spécialement pour votre job et détruites juste après.
Ce sont les runners.

Le mot-clé `runs-on` détermine quel type de machine
sera utilisé. GitHub propose des runners hébergés
(gratuits dans certaines limites) et vous pouvez aussi
utiliser vos propres machines (runners auto-hébergés,
que nous verrons au Module 6).

```yaml
jobs:
  build:
    name: "Build de l'application"
    runs-on: ubuntu-latest
    timeout-minutes: 15
```

Les runners GitHub hébergés les plus courants :

<deflist>
<def title="ubuntu-latest">
Machine Linux Ubuntu. Le choix par défaut pour la
très grande majorité des pipelines. Rapide,
bien outillé, le moins cher.
</def>
<def title="ubuntu-22.04 / ubuntu-24.04">
Versions spécifiques d'Ubuntu. Utile quand vous
avez besoin d'un environnement reproductible et
que vous ne voulez pas que `latest` change sous
vos pieds.
</def>
<def title="macos-latest">
Machine macOS. Nécessaire pour compiler des
applications iOS ou macOS. Consomme 10x plus
de minutes que Linux.
</def>
<def title="windows-latest">
Machine Windows. Pour les projets .NET, les tests
Windows-spécifiques, ou la compilation d'installeurs.
Consomme 2x plus de minutes que Linux.
</def>
</deflist>

Pour un runner auto-hébergé, la syntaxe utilise
un tableau de labels :

```yaml
jobs:
  deploy:
    runs-on: [self-hosted, linux, deploy]
```

Le `timeout-minutes` est un garde-fou indispensable.
Sans lui, un job bloqué peut tourner jusqu'à 6 heures
(le défaut de GitHub). Mettez toujours un timeout
raisonnable.

## Dépendances entre jobs

Par défaut, les jobs d'un workflow s'exécutent en
parallèle. C'est souvent souhaitable (le lint et
les tests unitaires peuvent tourner en même temps),
mais parfois vous avez besoin d'un ordre précis.

Avez-vous déjà essayé de mettre le toit d'une maison
avant les murs ? Le mot-clé `needs` établit des
dépendances : un job ne démarre que quand ceux dont
il dépend ont réussi.

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm run lint

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm test

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm run build
```

```mermaid
flowchart TD
    A[lint] --> B[test]
    A --> C[build]
    B --> C
```

Dans cet exemple, `test` attend que `lint` réussisse.
`build` attend que `lint` ET `test` réussissent tous
les deux. Si `lint` échoue, ni `test` ni `build` ne
se lancent.

Le tableau passé à `needs` crée un graphe de
dépendances. GitHub Actions détecte automatiquement
les cycles et refuse un workflow qui en contient.

### Exemple pratique {id="exemple-pratique-needs"}

Un pipeline classique avec quatre étapes séquentielles
et une notification en cas d'échec :

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm run lint

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm run build

  notify-failure:
    if: failure()
    needs: [lint, test, build]
    runs-on: ubuntu-latest
    steps:
      - run: echo "Le pipeline a échoué"
```

Le job `notify-failure` utilise `if: failure()` pour
ne s'exécuter que si au moins un des jobs dont il
dépend a échoué. Sans cette condition, il ne se
lancerait jamais (car `needs` attend le succès par
défaut).

### Exercice 1

Dessinez le graphe de dépendances du workflow suivant,
puis indiquez quels jobs s'exécutent en parallèle :

```yaml
jobs:
  checkout:
    runs-on: ubuntu-latest
    steps: [...]

  lint:
    needs: checkout
    runs-on: ubuntu-latest
    steps: [...]

  unit-test:
    needs: checkout
    runs-on: ubuntu-latest
    steps: [...]

  integration-test:
    needs: [lint, unit-test]
    runs-on: ubuntu-latest
    steps: [...]

  deploy:
    needs: integration-test
    runs-on: ubuntu-latest
    steps: [...]
```

#### Correction exercice 1 {collapsible="true"}

```mermaid
flowchart TD
    A[checkout] --> B[lint]
    A --> C[unit-test]
    B --> D[integration-test]
    C --> D
    D --> E[deploy]
```

**Jobs en parallèle** : `lint` et `unit-test`
s'exécutent en parallèle après `checkout`, car ils
dépendent tous les deux uniquement de `checkout` et
n'ont pas de dépendance entre eux.

**Séquence complète** :
1. `checkout` s'exécute en premier
2. `lint` et `unit-test` en parallèle
3. `integration-test` quand les deux ont réussi
4. `deploy` quand `integration-test` a réussi

## La matrice de build

Comment tester votre application sur plusieurs
versions de Node.js et plusieurs systèmes
d'exploitation sans dupliquer tout le job ?

Imaginez que vous devez tester une recette de gâteau
avec trois types de farine et deux types de four.
Plutôt que d'écrire neuf recettes différentes, vous
créez une grille (une matrice) et vous testez chaque
combinaison. C'est exactement ce que fait la
`strategy.matrix`.

```yaml
jobs:
  test:
    strategy:
      matrix:
        node-version: [18, 20, 22]
        os: [ubuntu-latest, macos-latest]
      fail-fast: false
      max-parallel: 3
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm test
```

Ce workflow génère 6 jobs (3 versions x 2 OS).
Chaque combinaison s'exécute indépendamment.

Les options de contrôle :

<deflist>
<def title="fail-fast">
Si `true` (défaut), l'échec d'une combinaison
annule toutes les autres. Mettre à `false` pour
exécuter toutes les combinaisons quoi qu'il arrive.
</def>
<def title="max-parallel">
Limite le nombre de jobs simultanés. Utile pour
ne pas saturer les runners ou un service externe
(base de données de test, par exemple).
</def>
</deflist>

### Inclure et exclure des combinaisons

Toutes les combinaisons ne sont pas forcément
pertinentes. Vous pouvez en exclure certaines et
en ajouter d'autres avec des propriétés
supplémentaires.

```yaml
strategy:
  matrix:
    node-version: [18, 20, 22]
    os: [ubuntu-latest, macos-latest]
    exclude:
      - os: macos-latest
        node-version: 18
    include:
      - os: ubuntu-latest
        node-version: 22
        experimental: true
  fail-fast: false
```

Ici, la combinaison macOS + Node 18 est exclue
(5 combinaisons au lieu de 6). La combinaison
Ubuntu + Node 22 reçoit une propriété supplémentaire
`experimental: true` que l'on peut utiliser plus loin :

```yaml
    continue-on-error: >-
      ${{ matrix.experimental || false }}
```

Cela permet à la combinaison expérimentale d'échouer
sans faire échouer l'ensemble du workflow.

### Exercice 2

Écrivez une matrice qui teste une application Python
sur les versions 3.10, 3.11 et 3.12, uniquement sur
Ubuntu, en excluant la version 3.10 sur Ubuntu 24.04.
Limitez l'exécution parallèle à 2 jobs.

#### Correction exercice 2 {collapsible="true"}

```yaml
jobs:
  test:
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']
        os: [ubuntu-22.04, ubuntu-24.04]
        exclude:
          - os: ubuntu-24.04
            python-version: '3.10'
      max-parallel: 2
      fail-fast: false
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v5
        with:
          python-version: >-
            ${{ matrix.python-version }}
      - run: python -m pytest
```

**Point d'attention** : les versions Python doivent
être entre guillemets (`'3.10'` et non `3.10`) car
YAML interpréterait `3.10` comme le nombre `3.1`,
ce qui causerait une erreur subtile et difficile
à déboguer.

## Exécution conditionnelle des jobs

Tous les jobs ne doivent pas s'exécuter à chaque
fois. Le déploiement ne se fait que sur `main`. Les
notifications ne partent qu'en cas d'échec. Le mot-clé
`if` sur un job permet ce contrôle.

```yaml
jobs:
  deploy:
    if: >-
      github.ref == 'refs/heads/main'
      && github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Déploiement sur main"
```

Les fonctions de statut sont particulièrement utiles :

<deflist>
<def title="success()">
Le job ne se lance que si tous les jobs dont il
dépend ont réussi. C'est le comportement par défaut.
</def>
<def title="failure()">
Le job se lance si au moins un job dont il dépend
a échoué.
</def>
<def title="always()">
Le job se lance dans tous les cas, même si un job
précédent a été annulé.
</def>
<def title="cancelled()">
Le job se lance uniquement si le workflow a été
annulé.
</def>
</deflist>

## Environnements et approbations

Pour les déploiements sensibles (production), GitHub
permet de configurer des environnements avec des
règles de protection.

```yaml
jobs:
  deploy-production:
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://mon-app.example.com
    steps:
      - run: echo "Déploiement en production"
```

Le mot-clé `environment` associe le job à un
environnement configuré dans les paramètres du
dépôt (Settings > Environments). Vous pouvez y
définir :

- Des reviewers requis (approbation manuelle avant
  le déploiement)
- Un timer d'attente (délai minimum avant exécution)
- Des restrictions de branches (seule `main` peut
  déployer en production)
- Des secrets et variables spécifiques à
  l'environnement

```mermaid
flowchart TD
    A[Job build] --> B[Job deploy-staging]
    B --> C{Approbation manuelle}
    C -->|Approuvé| D[Job deploy-production]
    C -->|Refusé| E[Pipeline arrêté]
    B --> F["environment: staging"]
    D --> G["environment: production"]
```

### Permissions

Par défaut, le `GITHUB_TOKEN` fourni à chaque job
a des permissions assez larges. Le principe du moindre
privilège recommande de restreindre ces permissions
à ce qui est strictement nécessaire.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      security-events: write
    steps:
      - uses: actions/checkout@v6
```

Les permissions peuvent être définies au niveau du
workflow entier ou au niveau de chaque job. La
définition au niveau du job est plus fine et
préférable.

## Services : conteneurs auxiliaires

Comment lancer des tests d'intégration qui nécessitent
une base de données ou un cache Redis ? En déclarant
des services.

Imaginez que votre job est un cuisinier et que les
services sont les fournisseurs qui livrent les
ingrédients frais. Le cuisinier ne produit pas
lui-même le lait ou la farine, mais il a besoin
qu'ils soient disponibles pour travailler.

```yaml
jobs:
  test-integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7
        ports:
          - 6379:6379
    steps:
      - uses: actions/checkout@v6
      - run: npm test
        env:
          DATABASE_URL: >-
            postgresql://testuser:testpass
            @localhost:5432/testdb
          REDIS_URL: redis://localhost:6379
```

Les services sont des conteneurs Docker lancés avant
les steps du job et arrêtés après. Le `options` avec
les health checks garantit que PostgreSQL est prêt
à recevoir des connexions avant que les tests ne
démarrent.

## Concurrence

Que se passe-t-il si deux pushs arrivent presque
simultanément et que deux déploiements se lancent
en parallèle ? Le chaos. Le mot-clé `concurrency`
empêche cela.

```yaml
jobs:
  deploy:
    concurrency:
      group: deploy-${{ github.ref }}
      cancel-in-progress: true
    runs-on: ubuntu-latest
    steps:
      - run: echo "Déploiement"
```

Le `group` définit un nom de groupe de concurrence.
Deux jobs dans le même groupe ne peuvent pas tourner
en même temps. Si `cancel-in-progress` est `true`,
un nouveau job annule l'ancien. Si `false`, le nouveau
job attend que l'ancien se termine.

> **Attention** : pour les déploiements, préférez
> `cancel-in-progress: false` afin de ne jamais
> interrompre un déploiement en cours. Pour la CI
> sur les PRs, `cancel-in-progress: true` est
> pertinent, car un nouveau push rend l'ancienne
> exécution obsolète.
{style="warning"}

### Exercice 3

Configurez un job de déploiement qui :
- ne s'exécute que sur la branche `main` après un
  push
- utilise l'environnement `production`
- empêche deux déploiements simultanés sans annuler
  celui en cours
- a un timeout de 10 minutes

#### Correction exercice 3 {collapsible="true"}

```yaml
jobs:
  deploy:
    if: >-
      github.ref == 'refs/heads/main'
      && github.event_name == 'push'
    runs-on: ubuntu-latest
    timeout-minutes: 10
    environment:
      name: production
      url: https://mon-app.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6
      - run: echo "Déploiement en production"
```

**Points clés** :
1. La condition `if` filtre sur la branche et
   l'événement. Double sécurité avec le déclencheur.
2. `cancel-in-progress: false` garantit qu'un
   déploiement en cours n'est jamais interrompu.
3. Le groupe `deploy-production` est un nom fixe
   (pas de variable `github.ref`) car on ne déploie
   que depuis `main`. Si vous déployez sur plusieurs
   environnements, utilisez
   `deploy-${{ inputs.environment }}`.
4. `timeout-minutes: 10` évite qu'un déploiement
   bloqué monopolise le runner pendant des heures.

## Exercice final

Configurez les jobs d'un workflow CI/CD complet avec
les contraintes suivantes :

- **Job `lint`** : tourne sur Ubuntu, timeout 5 min
- **Job `test`** : dépend de `lint`, tourne sur une
  matrice Node 18 et 20, avec un service PostgreSQL,
  timeout 15 min
- **Job `build`** : dépend de `test`, tourne sur
  Ubuntu, permissions `contents: read` et
  `packages: write`, timeout 10 min
- **Job `deploy`** : dépend de `build`, uniquement
  sur `main`, environnement `production`, concurrence
  sans annulation, timeout 10 min, sur un runner
  self-hosted avec les labels `linux` et `deploy`

Écrivez la structure complète des jobs (les steps
peuvent rester sous forme de commentaires).

### Correction exercice final {collapsible="true"}

```yaml
jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      # Checkout + lint

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 15
    strategy:
      matrix:
        node-version: [18, 20]
      fail-fast: false
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      # Checkout + setup Node
      # + tests avec DATABASE_URL

  build:
    name: Build & Push
    needs: test
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
      packages: write
    steps:
      # Checkout + login GHCR
      # + build + push

  deploy:
    name: Déploiement
    needs: build
    if: >-
      github.ref == 'refs/heads/main'
      && github.event_name == 'push'
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
      url: https://mon-app.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      # Checkout + deploy
      # + health check
```

**Ce qui est vérifié dans cette correction** :
- Chaque job a un `timeout-minutes` adapté.
- Les dépendances (`needs`) forment une chaîne
  linéaire : lint → test → build → deploy.
- La matrice teste deux versions de Node.
- Le service PostgreSQL a des health checks.
- Le build a les permissions minimales nécessaires.
- Le deploy est conditionné à `main`, utilise un
  runner self-hosted, un environnement et la
  concurrence.

```mermaid
flowchart TD
    A["lint (ubuntu, 5min)"]
    B["test (matrice Node 18/20, 15min)"]
    C["build (ubuntu, 10min)"]
    D["deploy (self-hosted, 10min)"]
    A --> B
    B --> C
    C --> D
    D -.- E["Uniquement sur main"]
    D -.- F["environment: production"]
    D -.- G["concurrency: deploy-production"]
```

## Conclusion de la partie

Vous maîtrisez maintenant la configuration des jobs :
le choix du runner, les dépendances avec `needs`, les
matrices de build, l'exécution conditionnelle, les
environnements avec approbation, les permissions, les
services Docker auxiliaires et le contrôle de
concurrence. Ces mécanismes combinés vous permettent
de construire des pipelines sophistiqués et robustes.
