# TP : Refactoriser un pipeline monolithique en workflows liés

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe DevOps de la société FreshMarket,
une startup qui développe une application web de livraison de
produits frais. L'application est composée d'un backend Node.js
avec une base de données PostgreSQL.

L'équipe précédente a mis en place un pipeline CI/CD fonctionnel,
mais tout est regroupé dans un unique fichier workflow de plus de
200 lignes. Ce fichier est devenu un cauchemar de maintenance :
chaque modification risque de casser quelque chose, personne ne
comprend l'ensemble du fichier, et il est impossible de réutiliser
une partie du pipeline pour un autre projet.

Votre responsable vous demande de refactoriser ce pipeline en
plusieurs workflows liés, maintenables et réutilisables. Vous
devez préserver le comportement actuel tout en améliorant
l'architecture.

### Objectifs du TP

1. Analyser un workflow monolithique et identifier les blocs
   fonctionnels
2. Créer un workflow réutilisable pour le setup et le lint
3. Découper le workflow en un pipeline CI (pull request) et un
   pipeline CD (merge dans main)
4. Lier les workflows et vérifier que les données circulent
   correctement entre eux

### Durée estimée

3 heures

### Prérequis techniques

- Un compte GitHub avec un dépôt de test
- Connaissances des modules 1 à 3 de ce cours
- Notions de base de Node.js (pour comprendre les commandes
  `npm`)

## Étape 1 : Analyser le workflow monolithique

### 1.1 Lire et comprendre le workflow existant

Voici le workflow monolithique actuel de FreshMarket. Lisez-le
attentivement et identifiez les blocs fonctionnels.

```yaml
# .github/workflows/pipeline.yml
name: Pipeline FreshMarket

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'
  REGISTRY: ghcr.io

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - uses: actions/cache@v5
        id: cache
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-
            ${{ hashFiles('package-lock.json') }}

      - name: Installer les dépendances
        if: steps.cache.outputs.cache-hit != 'true'
        run: npm ci

      - name: ESLint
        run: npx eslint . --max-warnings 0

      - name: Prettier
        run: npx prettier --check .

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: freshmarket_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: testpass
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - uses: actions/cache@v5
        id: cache
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-
            ${{ hashFiles('package-lock.json') }}

      - name: Installer les dépendances
        if: steps.cache.outputs.cache-hit != 'true'
        run: npm ci

      - name: Lancer les tests
        run: npm test
        env:
          DATABASE_URL: >-
            postgresql://test:testpass@localhost:5432/freshmarket_test

      - name: Rapport de couverture
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/
          retention-days: 7

  build:
    name: Build et Push Docker
    needs: test
    if: >-
      github.event_name == 'push'
      && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
      image_digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v6

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Métadonnées
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: >-
            ghcr.io/${{ github.repository }}
          tags: |
            type=sha,prefix=
            type=ref,event=branch

      - name: Build et push
        id: push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  security:
    name: Scan Trivy
    needs: build
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v6

      - name: Scan de sécurité
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: >-
            ghcr.io/${{ github.repository }}@${{ needs.build.outputs.image_digest }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

      - name: Upload SARIF
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'

  deploy:
    name: Déploiement
    needs: security
    if: github.ref == 'refs/heads/main'
    runs-on: [self-hosted, linux, deploy]
    environment:
      name: production
      url: https://freshmarket.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Déployer
        run: |
          IMAGE_TAG="${{ needs.build.outputs.image_tag }}"
          export IMAGE_TAG
          docker compose pull
          docker compose up -d --remove-orphans
          docker image prune -f

      - name: Vérifier la santé
        run: |
          sleep 10
          curl --fail --retry 5 --retry-delay 5 \
            http://localhost:3000/health
```

### 1.2 Identifier les blocs fonctionnels

Sur papier ou dans un fichier texte, répondez aux questions
suivantes :

1. Quels steps sont dupliqués entre les jobs `lint` et `test` ?
2. Quels jobs ne doivent s'exécuter que sur `main` ?
3. Quels jobs doivent s'exécuter sur les pull requests ?
4. Quel job nécessite un runner auto-hébergé ?
5. Comment les données circulent-elles entre les jobs (outputs,
   artefacts) ?

## Étape 2 : Créer le workflow réutilisable

### 2.1 Extraire le setup commun

Les jobs `lint` et `test` partagent les mêmes steps de setup :
checkout, setup-node, cache et installation des dépendances.
Créez un workflow réutilisable `reusable-setup.yml` qui
encapsule cette logique.

Le workflow doit :

- Accepter un input `node_version` (string, défaut '20')
- Retourner un output `cache_hit` indiquant si le cache a été
  utilisé
- Effectuer le checkout, le setup Node.js, la gestion du cache,
  et l'installation conditionnelle des dépendances

### 2.2 Créer une action composite pour le setup

En alternative (ou en complément) du workflow réutilisable, créez
une action composite `.github/actions/setup-projet/action.yml`
qui effectue le même setup. Cette action sera utilisable
directement dans les steps des jobs.

<tip>
L'action composite est souvent plus pratique que le workflow
réutilisable quand vous avez besoin d'ajouter des steps
supplémentaires après le setup dans le même job. Avec
`workflow_call`, le job entier est délégué au workflow réutilisable
et vous ne pouvez pas ajouter de steps.
</tip>

## Étape 3 : Créer le workflow CI

### 3.1 Écrire le workflow CI

Créez le fichier `.github/workflows/ci.yml` qui :

- Se déclenche sur les pull requests vers `main` et les push sur
  `main` et `develop`
- Filtre avec `paths-ignore` pour ignorer `docs/**` et `*.md`
- Contient un job `lint` qui utilise l'action composite puis
  lance ESLint et Prettier
- Contient un job `test` qui dépend de `lint`, lance un service
  PostgreSQL, utilise l'action composite, exécute les tests, et
  uploade le rapport de couverture

### 3.2 Tester le workflow CI

Poussez votre code sur une branche de feature et ouvrez une pull
request vers `main`. Vérifiez dans l'onglet Actions que :

- Le lint s'exécute en premier
- Les tests s'exécutent après le lint
- Le rapport de couverture est bien uploadé comme artefact
- Les jobs de build, sécurité et déploiement ne s'exécutent pas

## Étape 4 : Créer le workflow CD

### 4.1 Écrire le workflow CD

Créez le fichier `.github/workflows/cd.yml` qui :

- Se déclenche via `workflow_run` quand le workflow "CI" se
  termine sur la branche `main`
- Vérifie que le CI a réussi avant de continuer
- Contient le job `build` (build et push Docker vers GHCR)
- Contient le job `security` (scan Trivy)
- Contient le job `deploy` (déploiement via docker compose sur
  le runner auto-hébergé)
- Utilise `concurrency` pour éviter les déploiements simultanés

### 4.2 Gérer la circulation des données

Le workflow CD doit récupérer des informations du CI et les
transmettre entre ses propres jobs. Identifiez et implémentez :

- Comment le job `security` récupère le digest de l'image
  produite par le job `build`
- Comment le job `deploy` récupère le tag de l'image produite
  par le job `build`
- Comment les outputs circulent entre les jobs

### 4.3 Tester le workflow CD

Mergez votre pull request dans `main` et vérifiez que :

- Le workflow CI se déclenche et réussit
- Le workflow CD se déclenche automatiquement après le CI
- Les jobs s'enchaînent dans le bon ordre
- Le déploiement s'exécute sur le runner auto-hébergé (ou
  simulez avec un runner GitHub-hosted si vous n'avez pas de
  runner auto-hébergé)

## Étape 5 : Ajouter le déploiement d'urgence

### 5.1 Workflow de déploiement d'urgence

Créez un workflow `emergency-deploy.yml` déclenché par
`repository_dispatch` de type `emergency-deploy`. Ce workflow
doit :

- Lire la version à déployer depuis le `client_payload`
- Utiliser le même groupe de `concurrency` que le CD pour éviter
  les conflits
- Exécuter le déploiement avec la version spécifiée
- Produire un résumé dans `GITHUB_STEP_SUMMARY`

### 5.2 Tester avec curl

Écrivez la commande `curl` pour déclencher un déploiement
d'urgence de la version `v1.5.2` et exécutez-la. Vérifiez que le
workflow se déclenche et affiche les bonnes informations.

## Correction du TP {collapsible="true"}

### Étape 1 : Analyse

1. Steps dupliqués entre `lint` et `test` : checkout,
   setup-node, cache, installation des dépendances (4 steps).

2. Jobs uniquement sur `main` : `build`, `security`, `deploy`
   (grâce aux conditions `if`).

3. Jobs sur les pull requests : `lint` et `test`.

4. Job nécessitant un runner auto-hébergé : `deploy`
   (`runs-on: [self-hosted, linux, deploy]`).

5. Circulation des données : le job `build` expose `image_tag`
   et `image_digest` via outputs. Le job `security` consomme
   `image_digest` via `needs.build.outputs`. Le job `deploy`
   consomme `image_tag` via `needs.build.outputs`. Le job `test`
   uploade un artefact `coverage`.

### Étape 2 : Action composite

```yaml
# .github/actions/setup-projet/action.yml
name: 'Setup du projet FreshMarket'
description: >-
  Installe Node.js, gère le cache et installe les
  dépendances

inputs:
  node_version:
    description: 'Version de Node.js'
    required: false
    default: '20'

outputs:
  cache_hit:
    description: 'Si le cache a été utilisé'
    value: ${{ steps.cache.outputs.cache-hit }}

runs:
  using: 'composite'
  steps:
    - uses: actions/setup-node@v6
      with:
        node-version: ${{ inputs.node_version }}

    - id: cache
      uses: actions/cache@v5
      with:
        path: node_modules
        key: >-
          deps-${{ runner.os }}-
          ${{ hashFiles('package-lock.json') }}

    - name: Installer les dépendances
      if: steps.cache.outputs.cache-hit != 'true'
      shell: bash
      run: npm ci
```

### Étape 3 : Workflow CI

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
    paths-ignore: ['docs/**', '*.md']
  pull_request:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']

permissions:
  contents: read

jobs:
  lint:
    name: Lint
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
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 15
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: freshmarket_test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: testpass
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v6

      - uses: ./.github/actions/setup-projet

      - name: Lancer les tests
        run: npm test
        env:
          DATABASE_URL: >-
            postgresql://test:testpass@localhost:5432/freshmarket_test

      - name: Rapport de couverture
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/
          retention-days: 7
```

### Étape 4 : Workflow CD

```yaml
# .github/workflows/cd.yml
name: CD

on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    name: Build et Push Docker
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
      image_digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v6

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Métadonnées
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: >-
            ghcr.io/${{ github.repository }}
          tags: |
            type=sha,prefix=
            type=ref,event=branch

      - name: Build et push
        id: push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  security:
    name: Scan Trivy
    needs: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      security-events: write
    steps:
      - uses: actions/checkout@v6

      - name: Scan de sécurité
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: >-
            ghcr.io/${{ github.repository }}@${{ needs.build.outputs.image_digest }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

      - name: Upload SARIF
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'

  deploy:
    name: Déploiement
    needs: security
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
      url: https://freshmarket.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Déployer
        run: |
          IMAGE_TAG="${{ needs.build.outputs.image_tag }}"
          export IMAGE_TAG
          docker compose pull
          docker compose up -d --remove-orphans
          docker image prune -f

      - name: Vérifier la santé
        run: |
          sleep 10
          curl --fail --retry 5 --retry-delay 5 \
            http://localhost:3000/health

      - name: Résumé
        if: success()
        run: |
          {
            echo "## Déploiement réussi"
            echo ""
            echo "- **Image** : $IMAGE_TAG"
            echo "- **Commit** : $SHA"
            echo "- **CI Run** : $RUN_ID"
          } >> "$GITHUB_STEP_SUMMARY"
        env:
          IMAGE_TAG: >-
            ${{ needs.build.outputs.image_tag }}
          SHA: >-
            ${{ github.event.workflow_run.head_sha }}
          RUN_ID: >-
            ${{ github.event.workflow_run.id }}
```

### Étape 5 : Déploiement d'urgence

```yaml
# .github/workflows/emergency-deploy.yml
name: Déploiement d'urgence

on:
  repository_dispatch:
    types: [emergency-deploy]

jobs:
  deploy:
    name: Déploiement d'urgence
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Déployer la version demandée
        run: |
          VERSION="${{ github.event.client_payload.version }}"
          export IMAGE_TAG="$VERSION"
          echo "Déploiement d'urgence : $VERSION"
          docker compose pull
          docker compose up -d --remove-orphans
          docker image prune -f

      - name: Vérifier la santé
        run: |
          sleep 10
          curl --fail --retry 5 --retry-delay 5 \
            http://localhost:3000/health

      - name: Résumé
        run: |
          {
            echo "## Déploiement d'urgence"
            echo ""
            echo "- **Version** : $VERSION"
            echo "- **Déclenché par** : $SENDER"
            echo "- **Raison** : $REASON"
          } >> "$GITHUB_STEP_SUMMARY"
        env:
          VERSION: >-
            ${{ github.event.client_payload.version }}
          SENDER: >-
            ${{ github.event.sender.login }}
          REASON: >-
            ${{ github.event.client_payload.reason }}
```

Commande curl de test :

```bash
curl -X POST \
  -H "Authorization: token $GITHUB_PAT" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{
    "event_type": "emergency-deploy",
    "client_payload": {
      "version": "v1.5.2",
      "reason": "Correctif critique sécurité"
    }
  }'
```

### Schéma final de l'architecture

```mermaid
flowchart TD
    PR["Pull Request"] --> CI
    PUSH["Push main"] --> CI
    CURL["curl API"] --> EMERG

    subgraph CI["CI (ci.yml)"]
        direction TB
        L[Lint] --> T[Tests]
    end

    CI -->|"workflow_run<br>(si succès)"| CD

    subgraph CD["CD (cd.yml)"]
        direction TB
        B["Build + Push GHCR"] --> S["Scan Trivy"]
        S --> D["Deploy<br>(self-hosted)"]
    end

    subgraph EMERG["Urgence (emergency-deploy.yml)"]
        direction TB
        ED["Deploy d'urgence<br>(self-hosted)"]
    end

    D -.->|"même groupe<br>concurrency"| ED
```

Les améliorations par rapport au workflow monolithique :

1. **Séparation CI/CD** : le CI s'exécute sur toutes les PR et
   les push, le CD uniquement sur `main` après succès du CI.

2. **Action composite** : élimine la duplication du setup entre
   les jobs lint et test.

3. **Workflows indépendants** : le CI et le CD peuvent être
   modifiés séparément. Une modification du CI ne risque pas de
   casser le déploiement.

4. **Déploiement d'urgence** : un nouveau point d'entrée pour
   les situations critiques, avec le même groupe de concurrency
   pour éviter les conflits.

5. **`timeout-minutes`** sur chaque job : évite les runners
   bloqués indéfiniment.
