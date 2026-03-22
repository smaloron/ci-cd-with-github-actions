# TP : Construire un pipeline CI/CD complet

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe technique de TaskFlow, une
startup qui développe une application de gestion de tâches. Le
projet est une API REST Node.js (Express) avec une base
PostgreSQL, le tout conteneurisé avec Docker.

Jusqu'à présent, l'équipe déployait manuellement : un
développeur se connectait au serveur en SSH, faisait un
`git pull`, reconstruisait l'image et relançait les conteneurs.
Ce processus prenait 20 minutes, était source d'erreurs, et
personne ne savait exactement quelle version tournait en
production.

Votre mission : mettre en place un pipeline CI/CD complet avec
GitHub Actions, depuis l'analyse statique jusqu'au déploiement
automatique. Le pipeline doit être déclenché automatiquement à
chaque push sur `main` et valider chaque pull request avant le
merge.

### Objectifs du TP

1. Créer une action composite réutilisable pour le setup du
   projet
2. Mettre en place un workflow CI exécuté sur les pull requests
   (lint + tests)
3. Mettre en place un workflow CD exécuté sur les pushs vers
   `main` (build + scan + deploy)
4. Configurer un runner auto-hébergé pour le déploiement
5. Configurer un environnement `production` avec approbation
   manuelle

### Durée estimée

4 à 5 heures

### Prérequis techniques

- Un compte GitHub avec un dépôt privé
- Git installé localement
- Docker et Docker Compose installés
- Une machine pour le runner auto-hébergé (VM, WSL, ou machine
  locale)
- Node.js 20 installé localement (pour tester avant de pousser)

### Structure du projet fourni

Le formateur vous fournit un dépôt contenant :

```text
taskflow/
  src/
    app.js          # Application Express
    routes/
      tasks.js      # Routes CRUD des tâches
    db.js           # Connexion PostgreSQL
  tests/
    tasks.test.js   # Tests unitaires et d'intégration
  .eslintrc.json    # Configuration ESLint
  .prettierrc       # Configuration Prettier
  Dockerfile        # Image de production
  docker-compose.yml
  package.json
  package-lock.json
```

## Étape 1 : Préparer le terrain

### 1.1 Forker et cloner le projet

Forkez le dépôt fourni par le formateur sur votre compte GitHub.
Clonez-le localement et vérifiez que le projet fonctionne :

```bash
git clone https://github.com/VOTRE_USER/taskflow.git
cd taskflow
npm ci
npm run lint
npm test
docker compose up -d
curl http://localhost:3000/health
```

Corrigez tout problème avant de passer à la suite. Le pipeline
automatisera ces mêmes commandes : si elles échouent localement,
elles échoueront dans la CI.

### 1.2 Créer l'action composite `setup-projet`

Créez le fichier `.github/actions/setup-projet/action.yml` avec
les fonctionnalités suivantes :

- Installer Node.js version 20
- Configurer le cache des `node_modules` avec une clé basée sur
  `package-lock.json`
- Installer les dépendances avec `npm ci` uniquement si le cache
  n'est pas trouvé
- Exposer un output `cache_hit` indiquant si le cache a été
  utilisé

Testez cette action dans un workflow minimal qui fait simplement
un `echo "Setup OK"` après l'action.

### 1.3 Configurer les paramètres du dépôt

Dans les paramètres du dépôt GitHub :

1. Allez dans Settings > Environments et créez un environnement
   `production`
2. Ajoutez-vous comme "Required reviewer" pour cet
   environnement
3. Activez la restriction de branche : seule `main` peut
   déployer vers `production`

## Étape 2 : Workflow CI (Pull Requests)

### 2.1 Créer le workflow de validation

Créez le fichier `.github/workflows/ci.yml` qui se déclenche
sur les pull requests vers `main` et exécute :

1. Un job `lint` qui lance ESLint et Prettier
2. Un job `test` (dépendant du lint) qui lance les tests avec
   un service PostgreSQL

Le workflow doit ignorer les modifications sur les fichiers
Markdown et le dossier `docs/`.

### 2.2 Tester le workflow CI

Créez une branche `feature/add-health-check`, faites une
modification dans le code, poussez la branche et ouvrez une pull
request vers `main`. Observez le workflow dans l'onglet Actions :

- Les deux jobs s'exécutent-ils dans le bon ordre ?
- Les logs sont-ils lisibles (chaque step a un `name`) ?
- Le rapport de couverture est-il uploadé comme artefact ?

### 2.3 Provoquer un échec volontaire

Dans votre branche, introduisez une erreur de lint (par exemple,
déclarez une variable sans l'utiliser). Poussez et observez :

- Le job `lint` échoue-t-il comme attendu ?
- Le job `test` est-il bien sauté (et non échoué) ?
- L'annotation d'erreur apparaît-elle sur la pull request ?

Corrigez l'erreur, poussez à nouveau, et vérifiez que le
pipeline repasse au vert.

## Étape 3 : Build et scan de sécurité

### 3.1 Ajouter le job de build

Complétez le workflow (ou créez un nouveau fichier
`.github/workflows/cd.yml`) avec un job `build` qui :

- Ne s'exécute que sur un push vers `main`
- Dépend du job `test`
- Se connecte à GHCR avec le `GITHUB_TOKEN`
- Utilise `docker/metadata-action` pour générer les tags (SHA et
  branche)
- Utilise `docker/build-push-action` avec le cache GitHub
  Actions
- Expose les outputs `image_tag` et `image_digest`

Vérifiez que les permissions `packages: write` sont configurées.

### 3.2 Ajouter le job de scan Trivy

Ajoutez un job `security` qui :

- Dépend du job `build`
- Scanne l'image via son digest (pas le tag)
- Produit un rapport SARIF
- Bloque le pipeline sur les vulnérabilités CRITICAL et HIGH
- Uploade le rapport dans l'onglet Security du dépôt

### 3.3 Tester le build et le scan

Mergez votre pull request dans `main` et observez :

- Le build se lance-t-il correctement ?
- L'image apparaît-elle dans l'onglet Packages du dépôt ?
- Le scan Trivy produit-il des résultats ?
- Les résultats apparaissent-ils dans l'onglet Security ?

Si Trivy détecte des vulnérabilités qui bloquent le pipeline,
analysez-les : sont-elles pertinentes pour votre application ?
Si non, créez un fichier `.trivyignore` documenté.

## Étape 4 : Runner auto-hébergé et déploiement

### 4.1 Installer le runner

Sur votre machine de déploiement (VM, WSL, ou machine locale) :

1. Allez dans Settings > Actions > Runners > New self-hosted
   runner
2. Suivez les instructions d'installation pour Linux
3. Configurez le runner avec les labels `self-hosted`, `linux`
   et `deploy`
4. Installez le runner en tant que service (`svc.sh install` +
   `svc.sh start`)
5. Vérifiez que Docker et Docker Compose sont installés sur
   cette machine

Vérifiez dans l'interface GitHub que le runner apparaît comme
"Idle" (en attente de jobs).

### 4.2 Créer le fichier `.env` sur le serveur

Sur la machine du runner, créez un fichier `.env` dans le
répertoire de travail du runner avec les variables de production :

```bash
DATABASE_URL=postgresql://taskflow:secret@db:5432/taskflow
POSTGRES_DB=taskflow
POSTGRES_USER=taskflow
POSTGRES_PASSWORD=secret
NODE_ENV=production
```

<warning>
En production réelle, les mots de passe seraient générés
aléatoirement et stockés dans un gestionnaire de secrets, pas
dans un fichier `.env` avec des valeurs comme "secret".
</warning>

### 4.3 Ajouter le job de déploiement

Ajoutez un job `deploy` qui :

- Dépend des jobs `build` et `security`
- Cible le runner auto-hébergé avec les labels appropriés
- Utilise l'environnement `production` (avec approbation)
- Utilise `concurrency` pour éviter les déploiements simultanés
- Exécute `docker compose pull` puis `docker compose up -d`
- Vérifie la santé de l'application avec `curl`

### 4.4 Tester le déploiement complet

Faites une modification dans le code (par exemple, ajoutez un
nouveau champ dans la réponse de `/health`), poussez sur une
branche, ouvrez une PR, vérifiez la CI, mergez dans `main`, et
observez le pipeline complet :

1. Le lint et les tests passent-ils ?
2. L'image est-elle construite et poussée ?
3. Le scan Trivy est-il au vert ?
4. L'approbation de déploiement est-elle demandée ?
5. Après approbation, l'application est-elle déployée ?
6. Le health check confirme-t-il que l'application fonctionne ?

## Étape 5 : Validation de la robustesse

### 5.1 Tester le blocage par Trivy

Modifiez votre `Dockerfile` pour utiliser une image de base
connue pour contenir des vulnérabilités (par exemple, une
ancienne version de Node.js). Poussez sur `main` et vérifiez que
Trivy bloque le pipeline.

Revenez ensuite à l'image de base correcte et vérifiez que le
pipeline repasse au vert.

### 5.2 Tester la concurrence

Poussez deux commits rapides sur `main`. Observez le
comportement de la concurrence : le second déploiement attend-il
que le premier se termine ?

### 5.3 Vérifier les permissions

Revoyez votre workflow et vérifiez que chaque job déclare
uniquement les permissions dont il a besoin. Aucun job ne
devrait avoir plus de permissions que nécessaire.

## Correction du TP {collapsible="true"}

### Action composite `setup-projet`

```yaml
# .github/actions/setup-projet/action.yml
name: 'Setup du projet'
description: >-
  Installe Node.js, configure le cache et
  installe les dépendances

inputs:
  node_version:
    description: 'Version de Node.js'
    required: false
    default: '20'

outputs:
  cache_hit:
    description: 'Si le cache a été trouvé'
    value: >-
      ${{ steps.cache.outputs.cache-hit }}

runs:
  using: 'composite'
  steps:
    - uses: actions/setup-node@v6
      with:
        node-version: >-
          ${{ inputs.node_version }}

    - id: cache
      uses: actions/cache@v5
      with:
        path: node_modules
        key: >-
          deps-${{ runner.os }}-${{
          hashFiles('package-lock.json') }}

    - if: >-
        steps.cache.outputs.cache-hit != 'true'
      shell: bash
      run: npm ci
```

### Workflow CI

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'

permissions:
  contents: read

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Setup du projet
        uses: ./.github/actions/setup-projet
      - name: ESLint
        run: npx eslint . --max-warnings 0
      - name: Prettier
        run: npx prettier --check .

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Setup du projet
        uses: ./.github/actions/setup-projet
      - name: Lancer les tests
        run: npm test
        env:
          DATABASE_URL: >-
            postgresql://test:test@localhost:5432/test
      - name: Upload couverture
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 5
```

### Workflow CD

```yaml
# .github/workflows/cd.yml
name: CD

on:
  push:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'

permissions:
  contents: read

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Setup du projet
        uses: ./.github/actions/setup-projet
      - name: ESLint
        run: npx eslint . --max-warnings 0
      - name: Prettier
        run: npx prettier --check .

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Setup du projet
        uses: ./.github/actions/setup-projet
      - name: Lancer les tests
        run: npm test
        env:
          DATABASE_URL: >-
            postgresql://test:test@localhost:5432/test
      - name: Upload couverture
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 5

  build:
    name: Build et Push
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
      image_digest: >-
        ${{ steps.push.outputs.digest }}
    timeout-minutes: 15
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: >-
            ${{ secrets.GITHUB_TOKEN }}
      - name: Métadonnées de l'image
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
          tags: >-
            ${{ steps.meta.outputs.tags }}
          labels: >-
            ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  security:
    name: Scan de sécurité
    needs: build
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    timeout-minutes: 10
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Scanner avec Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: >-
            ghcr.io/${{ github.repository
            }}@${{ needs.build.outputs
            .image_digest }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
      - name: Uploader les résultats
        if: always()
        uses: >-
          github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'

  deploy:
    name: Déploiement
    needs: [build, security]
    runs-on: [self-hosted, linux, deploy]
    environment:
      name: production
      url: https://taskflow.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    timeout-minutes: 10
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: >-
            ${{ secrets.GITHUB_TOKEN }}
      - name: Déployer
        run: |
          export IMAGE_TAG="${{
            needs.build.outputs.image_tag }}"
          docker compose pull
          docker compose up -d \
            --remove-orphans
          docker image prune -f
      - name: Vérifier la santé
        run: |
          sleep 10
          curl --fail \
            --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health
```

### Points de vérification

Voici les éléments à contrôler pour valider que votre TP est
complet :

1. L'action composite installe Node.js, gère le cache et
   expose un output `cache_hit`.
2. Le workflow CI se déclenche uniquement sur les pull requests
   et exécute lint + tests.
3. Le workflow CD se déclenche uniquement sur les pushs vers
   `main` et exécute la chaîne complète.
4. Le build utilise le cache Docker (`type=gha`).
5. Le scan Trivy utilise le digest (pas le tag).
6. Le déploiement cible le runner auto-hébergé avec des labels
   précis.
7. L'environnement `production` est configuré avec approbation.
8. Chaque job a un `timeout-minutes`.
9. Le health check post-déploiement vérifie que l'application
   fonctionne.
10. Les permissions sont minimales sur chaque job.
