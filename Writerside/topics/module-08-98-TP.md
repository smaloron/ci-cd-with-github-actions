# TP : Audit et amélioration d'un pipeline CI/CD

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe technique de BookShelf, une
startup qui développe une application web de gestion de
bibliothèque personnelle. L'application est construite avec
Node.js (Express) pour le backend, React pour le frontend,
et PostgreSQL pour la base de données. Le projet utilise
Docker et Docker Compose pour le déploiement.

L'équipe précédente a mis en place un pipeline CI/CD avec
GitHub Actions, mais après plusieurs mois sans maintenance,
le pipeline est devenu lent, fragile et difficile à
comprendre. Votre responsable technique vous demande de
conduire un audit complet du pipeline existant, puis de le
refactoriser en appliquant les bonnes pratiques vues dans
ce module.

Vous travaillerez en binôme : chaque binôme audite le
pipeline d'un autre binôme (code review croisée) après
avoir refactorisé le sien.

### Objectifs du TP

- Auditer un pipeline CI/CD en identifiant les anti-patterns
  et les failles de sécurité
- Refactoriser un workflow monolithique en workflows
  modulaires et maintenables
- Appliquer les optimisations de performance (cache, filtres,
  parallélisation)
- Mettre en place une gestion des échecs robuste
  (notifications, résumés, rollback)
- Conduire une revue de pipeline d'un pair en utilisant une
  grille d'évaluation structurée

### Durée estimée

3 heures (1h30 de refactorisation + 30min de revue croisée
+ 1h de corrections et restitution)

### Prérequis techniques

- Un compte GitHub avec un dépôt de test
- Git installé et configuré
- Connaissances acquises aux modules 1 à 7 de ce cours
- Un éditeur de code avec support YAML (VS Code recommandé
  avec l'extension YAML)

## Étape 1 : Audit du pipeline existant

### 1.1 Analyse du workflow à auditer

Voici le workflow actuel du projet BookShelf. Lisez-le
attentivement et identifiez tous les problèmes.

```yaml
name: CI/CD

on: [push, pull_request]

permissions: write-all

env:
  REGISTRY_PASSWORD: ghp_xxxxxxxxxxxxxxxxxxxx

jobs:
  pipeline:
    runs-on: self-hosted
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6

      - run: npm ci

      - run: npx eslint .

      - run: npx prettier --check .

      - run: npm test

      - run: npx cypress run
        if: always()

      - run: npm run build

      - run: |
          docker login ghcr.io \
            -u ${{ github.actor }} \
            -p ${{ env.REGISTRY_PASSWORD }}
          docker build -t \
            ghcr.io/bookshelf/app:latest .
          docker push \
            ghcr.io/bookshelf/app:latest

      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: ghcr.io/bookshelf/app:latest
          severity: CRITICAL

      - run: |
          ssh deploy@prod \
            "cd /app && docker compose pull \
             && docker compose up -d"

      - if: always()
        run: echo "Pipeline terminé à $(date)"

      - if: always()
        uses: some-org/slack-notify@v1
        with:
          webhook: ${{ secrets.SLACK_WEBHOOK }}
          message: "Pipeline terminé"
```

### 1.2 Rédiger le rapport d'audit

Créez un fichier `audit-report.md` dans votre dépôt.
Pour chaque problème identifié, documentez :

- La ligne ou le bloc concerné
- La nature du problème (sécurité, performance,
  maintenabilité, fiabilité)
- La gravité (critique, importante, mineure)
- La recommandation de correction

Organisez votre rapport par catégorie de gravité, en
commençant par les problèmes critiques.

Vous devriez identifier au moins 12 problèmes distincts
dans ce workflow.

## Étape 2 : Refactorisation du pipeline

### 2.1 Concevoir l'architecture cible

Avant d'écrire du YAML, dessinez sur papier (ou dans un
fichier Mermaid) l'architecture cible de vos workflows.
Répondez aux questions suivantes :

- Combien de fichiers de workflows aurez-vous ?
- Quel est le déclencheur de chacun ?
- Quels jobs chaque workflow contient-il ?
- Quelles données circulent entre les jobs ?
- Avez-vous besoin d'actions composites ?

### 2.2 Créer l'action composite

Créez une action composite `setup-bookshelf` dans
`.github/actions/setup-bookshelf/action.yml` qui
mutualise l'installation de Node.js, la restauration du
cache npm, et l'installation des dépendances.

L'action doit accepter un input `node_version` optionnel
(défaut : `20`) et exposer un output `cache_hit` indiquant
si le cache a été trouvé.

### 2.3 Écrire le workflow CI

Créez le fichier `.github/workflows/ci.yml` qui :

- Se déclenche sur les pull requests vers `main`
- Filtre avec `paths-ignore` pour ignorer la documentation
- Exécute le lint (ESLint + Prettier) et les tests en
  parallèle
- Utilise l'action composite `setup-bookshelf`
- Déclare des `permissions` minimales
- Inclut un `timeout-minutes` sur chaque job
- Produit un résumé des tests via `GITHUB_STEP_SUMMARY`

### 2.4 Écrire le workflow CD

Créez le fichier `.github/workflows/cd.yml` qui :

- Se déclenche sur push vers `main` (avec filtres de paths)
- Contient les jobs build, scan Trivy, et déploiement en
  séquence
- Utilise le cache Docker (`cache-from: type=gha`)
- Tag les images avec le SHA du commit
- Épingle les actions tierces par SHA (ou au minimum par
  tag de version, pas par `@master` ou `@main`)
- Utilise `docker/login-action` au lieu de `docker login`
  en ligne de commande
- Inclut un health check post-déploiement avec retries
- Utilise `concurrency` sur le job de déploiement
- Déclare un environnement `production`

### 2.5 Écrire le workflow de notifications

Créez le fichier `.github/workflows/notify.yml` qui :

- Se déclenche via `workflow_run` quand `ci.yml` ou
  `cd.yml` échouent
- Envoie une notification avec le contexte (dépôt, branche,
  auteur, lien vers les logs)

### 2.6 Écrire le workflow de rollback

Créez le fichier `.github/workflows/rollback.yml` qui :

- Se déclenche manuellement via `workflow_dispatch`
- Accepte un input `target_tag` (SHA de la version cible)
  et un input `reason`
- Déploie la version demandée et vérifie la santé
- Documente le rollback dans `GITHUB_STEP_SUMMARY`

## Étape 3 : Revue croisée

### 3.1 Grille d'évaluation

Échangez vos dépôts avec un autre binôme. Auditez leur
pipeline refactorisé en utilisant la grille suivante.
Attribuez une note de 0 à 2 pour chaque critère (0 = non
respecté, 1 = partiellement, 2 = respecté).

**Organisation (sur 10)** :
- Découpage en fichiers par responsabilité
- Nommage explicite des workflows, jobs et steps
- Commentaires YAML pertinents (le "pourquoi")
- Action composite fonctionnelle
- Arborescence `.github/` propre

**Performance (sur 8)** :
- Cache des dépendances npm configuré
- Cache Docker configuré
- Filtres `paths` ou `paths-ignore` sur les déclencheurs
- Parallélisation des jobs indépendants

**Sécurité (sur 10)** :
- `permissions` minimales (workflow et jobs)
- Actions tierces épinglées (tag de version ou SHA)
- Secrets passés via `env:` (pas d'interpolation directe)
- Runner self-hosted avec labels qualifiants
- Pas de secret en dur dans le code

**Résilience (sur 8)** :
- Notification en cas d'échec
- `GITHUB_STEP_SUMMARY` utilisé
- `timeout-minutes` sur tous les jobs
- Workflow de rollback fonctionnel

**Qualité générale (sur 4)** :
- Pas d'anti-patterns résiduels
- Syntaxe YAML valide et cohérente

**Score total : /40**

### 3.2 Rédiger le rapport de revue

Produisez un fichier `review-report.md` qui contient :

- Le score obtenu par le binôme audité avec le détail par
  catégorie
- La liste des points positifs (au moins 3)
- La liste des améliorations suggérées (au moins 3)
- Un commentaire général de synthèse

## Étape 4 : Corrections et restitution

### 4.1 Intégrer les retours

Après avoir reçu le rapport de revue de votre pair, corrigez
les problèmes identifiés dans vos workflows. Chaque
correction doit faire l'objet d'un commit séparé avec un
message explicite préfixé `ci:`.

### 4.2 Restitution

Préparez une présentation de 5 minutes qui couvre :

- Les anti-patterns les plus graves trouvés dans le
  workflow original
- Les choix architecturaux de votre refactorisation
  (pourquoi ce découpage ?)
- Le point le plus intéressant relevé lors de la revue
  croisée
- La leçon principale que vous retenez de cet exercice

## Correction du TP {collapsible="true"}

### Rapport d'audit attendu (Étape 1)

Les problèmes identifiés dans le workflow original, classés
par gravité :

**Critiques :**

1. **Secret en dur dans le code** : la variable
   `REGISTRY_PASSWORD: ghp_xxxxxxxxxxxxxxxxxxxx` est un token
   GitHub écrit en clair dans le fichier YAML, visible par
   quiconque a accès au dépôt. C'est la faille la plus grave.
   Le token doit être révoqué immédiatement et remplacé par
   un secret GitHub.

2. **`permissions: write-all`** : toutes les permissions sont
   accordées à tous les jobs. Un seul job (build) a besoin de
   `packages: write`.

3. **Runner self-hosted sans labels** : un dépôt potentiellement
   public avec un runner auto-hébergé non qualifié. Risque
   d'exécution de code arbitraire.

4. **`docker login` avec secret en ligne de commande** : le
   token est interpolé directement dans la commande.

**Importantes :**

5. **Action Trivy sur `@master`** : branche mouvante,
   aucune garantie de stabilité ni de sécurité.

6. **`some-org/slack-notify@v1`** : action tierce non
   épinglée par SHA.

7. **Pas de filtres de déclencheurs** : `on: [push, pull_request]`
   sans branches ni paths. Le pipeline complet (y compris le
   déploiement) se lance sur chaque PR.

8. **Pas de `timeout-minutes`** : le job peut tourner
   pendant 6 heures.

9. **Build et déploiement sur les PRs** : le docker build,
   le push et le SSH de déploiement s'exécutent aussi sur les
   pull requests, ce qui est inutile et dangereux.

10. **Tag `:latest` uniquement** : impossible de tracer
    quelle version est déployée ni de faire un rollback.

**Mineures :**

11. **`if: always()` sur Cypress** : les tests e2e
    s'exécutent même si les tests unitaires échouent.

12. **`if: always()` sur "Pipeline terminé"** : step
    inutile sans valeur fonctionnelle.

13. **Pas de `name:` sur les steps** : logs illisibles.

14. **Pas de cache npm** : `npm ci` retélécharge tout à
    chaque exécution.

15. **Pas de cache Docker** : l'image est reconstruite
    entièrement à chaque fois.

16. **Notification identique succès/échec** : le message
    Slack dit "Pipeline terminé" sans distinguer le succès de
    l'échec.

### Architecture cible attendue (Étape 2)

```
.github/
  actions/
    setup-bookshelf/
      action.yml
  workflows/
    ci.yml
    cd.yml
    notify.yml
    rollback.yml
```

### Workflow CI attendu

```yaml
# .github/workflows/ci.yml
name: Integration continue

on:
  pull_request:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - 'LICENSE'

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

      - name: Setup du projet
        uses: ./.github/actions/setup-bookshelf

      - name: ESLint
        run: npx eslint . --max-warnings 0

      - name: Prettier
        run: npx prettier --check .

  test:
    name: Tests unitaires
    runs-on: ubuntu-latest
    timeout-minutes: 15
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
        uses: ./.github/actions/setup-bookshelf

      - name: Lancer les tests
        run: npm test
        env:
          DATABASE_URL: >-
            postgresql://test:test@localhost:5432/test

      - name: Résumé des tests
        if: always()
        run: |
          echo "## Résultats des tests" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Voir les logs pour le détail." \
            >> "$GITHUB_STEP_SUMMARY"
```

Notez que le lint et les tests s'exécutent en parallèle
(pas de `needs:`), ce qui réduit le temps total.

### Workflow CD attendu

```yaml
# .github/workflows/cd.yml
name: Deploiement continu

on:
  push:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - 'LICENSE'

permissions:
  contents: read

jobs:
  build:
    name: Build et push vers GHCR
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    outputs:
      image_tag: ${{ github.sha }}
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Métadonnées de l'image
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: >-
            ghcr.io/${{ github.repository }}
          tags: |
            type=sha,prefix=

      - name: Build et push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: >-
            ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  scan:
    name: Scan de sécurité Trivy
    needs: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
      security-events: write
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      # aquasecurity/trivy-action@v0.24.0
      - name: Scanner l'image
        uses: aquasecurity/trivy-action@6e7b7d1fd3e4fef0c5fa8cce1229c54b2c9a30c8
        with:
          image-ref: >-
            ghcr.io/${{
              github.repository
            }}:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

      - name: Uploader les résultats SARIF
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'

  deploy:
    name: Deploiement production
    needs: scan
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
      url: https://bookshelf.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Deployer via Docker Compose
        env:
          IMAGE_TAG: ${{ needs.build.outputs.image_tag }}
        run: |
          docker compose pull
          docker compose up -d --remove-orphans
          docker image prune -f

      - name: Vérifier la santé
        run: |
          sleep 15
          curl --fail --retry 5 \
            --retry-delay 5 \
            --retry-all-errors \
            http://localhost:3000/health

      - name: Résumé du deploiement
        if: success()
        run: |
          echo "## Deploiement réussi" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "- Image : \`${{
            needs.build.outputs.image_tag
          }}\`" >> "$GITHUB_STEP_SUMMARY"
          echo "- Auteur : ${{
            github.actor
          }}" >> "$GITHUB_STEP_SUMMARY"
```

Les points clés de cette correction : `docker/login-action`
remplace `docker login` en ligne de commande, les images
sont taguées par SHA (pas `:latest`), Trivy est épinglé par
SHA, les permissions sont minimales par job, et le
déploiement a un `concurrency` et un health check robuste.
