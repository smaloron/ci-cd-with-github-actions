# TP : Analyser et améliorer un workflow existant

## Introduction

### Contexte du TP

Vous venez d'intégrer une équipe de développement
qui travaille sur une application web Node.js. Le
développeur précédent a mis en place un workflow
GitHub Actions, mais il a quitté l'entreprise sans
documentation. Le workflow fonctionne, mais l'équipe
se plaint de plusieurs problèmes :

- Le pipeline se déclenche trop souvent (même quand
  seul le README est modifié)
- Les exécutions sont lentes (les dépendances sont
  réinstallées à chaque fois)
- Les logs sont difficiles à lire (les steps n'ont
  pas de noms clairs)
- Il n'y a pas de résumé lisible des résultats
- Les permissions sont trop larges
- Il manque des timeouts

Votre mission : analyser ce workflow, identifier
chaque problème, et produire une version améliorée
en appliquant les bonnes pratiques vues dans ce module.

### Objectifs du TP

1. Identifier les anti-patterns et mauvaises
   pratiques dans un workflow existant
2. Appliquer les filtres de déclenchement appropriés
3. Mettre en place le cache des dépendances
4. Structurer les jobs avec des dépendances, des
   conditions et des timeouts
5. Utiliser les outputs, le résumé Markdown et les
   permissions minimales

### Durée estimée

3 heures

### Prérequis techniques

- Un compte GitHub avec un dépôt de test
- Connaissance de la syntaxe YAML (Module 3)
- Navigateur web pour l'interface GitHub Actions

## Étape 1 : Analyser le workflow existant

### 1.1 Le workflow à analyser

Voici le workflow que le développeur précédent a
laissé. Lisez-le attentivement et notez tous les
problèmes que vous identifiez.

```yaml
name: CI

on: [push, pull_request]

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm install
      - run: npx eslint .
      - run: npm test
      - run: npm run build
      - run: |
          echo ${{ secrets.DEPLOY_TOKEN }}
          curl -X POST https://api.deploy.example.com \
            -H "Auth: ${{ secrets.DEPLOY_TOKEN }}"
```

### 1.2 Grille d'analyse

Pour chaque problème identifié, notez :

1. La ligne ou le bloc concerné
2. La nature du problème (sécurité, performance,
   maintenabilité, fiabilité)
3. Le risque concret que cela représente
4. La solution que vous proposez

Essayez d'identifier au moins 8 problèmes avant de
passer à l'étape suivante.

## Étape 2 : Restructurer les déclencheurs

### 2.1 Configurer les déclencheurs

Réécrivez le bloc `on` du workflow avec les filtres
suivants :

- Push : uniquement sur `main` et `develop`, en
  ignorant les fichiers `docs/**` et `*.md`
- Pull request : uniquement vers `main`, mêmes
  filtres de chemins
- Ajoutez la possibilité de lancer manuellement
  le workflow

### 2.2 Séparer CI et CD

Le workflow actuel mélange CI (lint, test, build) et
CD (déploiement) dans un seul job. Repensez
l'architecture :

- Le déploiement ne doit se faire que sur `main`
  après un push (pas sur les PRs)
- La CI (lint, test) doit tourner sur les PRs et
  les pushs

Dessinez le graphe de dépendances de vos jobs avant
de coder.

## Étape 3 : Optimiser avec le cache et les artefacts

### 3.1 Ajouter le cache des dépendances

Configurez le cache `node_modules` avec une clé
basée sur le hash du `package-lock.json`. Le step
d'installation ne doit s'exécuter que si le cache
n'est pas trouvé.

### 3.2 Partager le build entre jobs

Le job de build doit produire un artefact contenant
le dossier `dist/`. Le job de déploiement doit
récupérer cet artefact au lieu de refaire le build.

Choisissez des durées de rétention appropriées pour
chaque artefact.

## Étape 4 : Appliquer les bonnes pratiques

### 4.1 Sécurité et permissions

- Ajoutez un bloc `permissions` au niveau du workflow
  avec les droits minimaux (`contents: read`)
- Corrigez l'injection de secret dans la commande
  curl (passez par une variable d'environnement)
- Supprimez le `echo` du secret
- Ajoutez des permissions spécifiques aux jobs qui
  en ont besoin

### 4.2 Robustesse

- Ajoutez un `timeout-minutes` à chaque job
- Ajoutez un `name` à chaque step
- Utilisez `concurrency` sur le job de déploiement
- Ajoutez un résumé Markdown (`GITHUB_STEP_SUMMARY`)
  au job de test et au job de build
- Ajoutez une condition pour que le déploiement ne
  se fasse que sur `main`

### 4.3 Outputs et communication entre jobs

- Le job de build doit exposer le chemin du build
  comme output
- Le job de déploiement doit utiliser cet output
- Ajoutez un job de notification qui se lance en cas
  d'échec de n'importe quel job

## Correction du TP {collapsible="true"}

### Analyse des problèmes (Étape 1)

| # | Problème | Catégorie | Risque |
|---|----------|-----------|--------|
| 1 | `on: [push, pull_request]` sans filtre | Performance | CI sur chaque push de chaque branche |
| 2 | Pas de filtre `paths` | Performance | CI relancée pour un changement de README |
| 3 | Un seul job pour tout | Maintenabilité | Impossible de relancer une étape seule |
| 4 | `npm install` au lieu de `npm ci` | Fiabilité | Versions non déterministes |
| 5 | Pas de cache | Performance | Dépendances retéléchargées chaque fois |
| 6 | `echo` du secret | Sécurité | Token visible dans les logs |
| 7 | Secret injecté dans la commande | Sécurité | Risque d'injection |
| 8 | Pas de `permissions` | Sécurité | Token trop permissif |
| 9 | Pas de `timeout-minutes` | Fiabilité | Job potentiellement bloqué 6h |
| 10 | Steps sans `name` | Maintenabilité | Logs illisibles |
| 11 | Déploiement sur toutes les branches | Sécurité | Deploy accidentel depuis une feature branch |
| 12 | Pas de `concurrency` sur le deploy | Fiabilité | Déploiements simultanés possibles |

### Workflow corrigé (Étapes 2, 3, 4)

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
    paths-ignore:
      - 'docs/**'
      - '*.md'
  pull_request:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
  workflow_dispatch:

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

      - name: Cache des dépendances
        uses: actions/cache@v5
        id: cache
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-
            ${{ hashFiles('package-lock.json') }}

      - name: Installer les dépendances
        if: >-
          steps.cache.outputs.cache-hit != 'true'
        run: npm ci

      - name: Lancer ESLint
        run: npx eslint . --max-warnings 0

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Cache des dépendances
        uses: actions/cache@v5
        id: cache
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-
            ${{ hashFiles('package-lock.json') }}

      - name: Installer les dépendances
        if: >-
          steps.cache.outputs.cache-hit != 'true'
        run: npm ci

      - name: Lancer les tests
        run: npm test -- --coverage

      - name: Résumé des tests
        if: always()
        run: |
          echo "## Résultats des tests" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Statut : ${{ job.status }}" \
            >> "$GITHUB_STEP_SUMMARY"

      - name: Sauvegarder la couverture
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/
          retention-days: 5

  build:
    name: Build
    needs: test
    if: >-
      github.event_name == 'push'
      && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    timeout-minutes: 10
    outputs:
      build_path: dist/
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Cache des dépendances
        uses: actions/cache@v5
        id: cache
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-
            ${{ hashFiles('package-lock.json') }}

      - name: Installer les dépendances
        if: >-
          steps.cache.outputs.cache-hit != 'true'
        run: npm ci

      - name: Build de l'application
        run: npm run build

      - name: Résumé du build
        run: |
          echo "## Build" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Artefact : dist/" \
            >> "$GITHUB_STEP_SUMMARY"
          SIZE=$(du -sh dist/ | cut -f1)
          echo "Taille : $SIZE" \
            >> "$GITHUB_STEP_SUMMARY"

      - name: Sauvegarder le build
        uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/
          retention-days: 3
          if-no-files-found: error

  deploy:
    name: Déploiement
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    timeout-minutes: 10
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - name: Récupérer le build
        uses: actions/download-artifact@v4
        with:
          name: build-output
          path: dist/

      - name: Déployer
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
        run: |
          curl -X POST \
            https://api.deploy.example.com \
            -H "Auth: $DEPLOY_TOKEN" \
            --fail --silent --show-error

  notify:
    name: Notification d'échec
    if: failure()
    needs: [lint, test, build, deploy]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Notifier l'échec
        run: |
          echo "## Pipeline en échec" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Workflow : ${{ github.workflow }}" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Branche : ${{ github.ref_name }}" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Auteur : ${{ github.actor }}" \
            >> "$GITHUB_STEP_SUMMARY"
```

### Graphe des dépendances

```mermaid
flowchart TD
    L[lint] --> T[test]
    T --> B["build<br/>(main uniquement)"]
    B --> D["deploy<br/>(concurrency)"]
    L -.->|failure| N[notify]
    T -.->|failure| N
    B -.->|failure| N
    D -.->|failure| N
```

### Résumé des améliorations

1. **Déclencheurs filtrés** : branches + paths-ignore
   + workflow_dispatch
2. **Jobs séparés** : lint, test, build, deploy,
   notify — chacun avec sa responsabilité
3. **Cache** : `node_modules` avec clé basée sur le
   lock file
4. **Artefacts** : couverture et build partagés
   entre jobs
5. **Sécurité** : permissions minimales, secret via
   env, plus de echo
6. **Robustesse** : timeouts, concurrency, conditions
   sur main
7. **Lisibilité** : noms sur tous les steps, résumés
   Markdown
8. **Notification** : job dédié en cas d'échec
