# Lab 4 — Pipeline CI/CD avec GitHub Actions

## Objectifs du lab

À l'issue de ce lab, vous serez capable de :

- Créer un workflow GitHub Actions complet pour un projet full-stack
- Configurer des jobs de linting, tests, build et sécurité
- Mettre en cache les dépendances pour accélérer le pipeline
- Builder et pusher des images Docker vers un registry
- Scanner les images pour détecter des vulnérabilités
- Déployer manuellement sur un serveur

**Prérequis :**

- Le projet Yapuka fonctionnel en local avec Docker Compose
- Un compte GitHub avec un repository contenant le projet
- Connaissances de base en YAML

> **Rappel de l'architecture Yapuka**
>
> Le projet est composé de :
> - Un backend **Symfony 7.2** (PHP 8.4, API Platform, PostgreSQL, Redis)
> - Un frontend **React 18** (Vite, Tailwind CSS)
> - Une orchestration **Docker Compose** (Nginx, PHP-FPM, Node, PostgreSQL, Redis)

---

## Étape 1 — Comprendre le pipeline cible

Avant d'écrire la moindre ligne de YAML, prenez 5 minutes pour comprendre l'architecture du pipeline que vous allez
construire.

### Schéma du pipeline

```
  push / PR sur main ou develop
              │
     ┌────────┴────────┐
     ▼                 ▼
 lint-backend     lint-frontend
     │                 │
     └────────┬────────┘
              ▼
        test-backend
              │
              ▼
        build-images
              │
              ▼
       security-scan
              │
              ▼
            deploy
    
```

**Règles importantes :**

- Les jobs de lint s'exécutent **en parallèle**
- Les tests ne démarrent que si **les deux lints** réussissent
- Le build ne démarre que si **les tests** réussissent
- Le déploiement ne se fait que sur la branche `develop`

### Questions de réflexion

Avant de passer à la suite, répondez mentalement à ces questions :

1. Pourquoi exécuter les lints en parallèle plutôt qu'en séquence ?
2. Pourquoi bloquer le build si les tests échouent ?
3. Quel est l'intérêt de scanner les images **après** le build ?

---

## Étape 2 — Créer la structure du workflow

### Consignes {id="consignes_1"}

1. Créez le répertoire `.github/workflows/` à la racine du projet sur la branche main
2. Créez un fichier `ci-cd.yml` dans ce répertoire
3. Définissez :
    - Le **nom** du workflow : `CI/CD Pipeline`
    - Les **triggers** : le workflow doit se déclencher sur les `push` et `pull_request` vers les branches `main` et
      `develop`

> **Aide — Syntaxe des triggers**
>
> La clé `on` accepte plusieurs événements. Chaque événement peut filtrer sur des branches :
> ```yaml
> on:
>   evenement1:
>     branches: [ branche1, branche2 ]
> ```

### Correction {collapsible="true" id="correction_1"}

```yaml
# =============================================================================
# Pipeline CI/CD - Yapuka
# =============================================================================
# Ce workflow s'exécute à chaque push ou pull request sur main et develop.
# Il enchaîne : lint → tests → build → scan sécurité → déploiement.
# =============================================================================

name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

```

---

## Étape 3 — Job : Linting backend (PHP)

### Contexte {id="contexte_1"}

Le linting vérifie la **qualité du code** sans l'exécuter. Pour PHP, deux outils sont courants :

| Outil            | Rôle                                                                 |
|------------------|----------------------------------------------------------------------|
| **PHP CS Fixer** | Vérifie le respect des conventions de style (PSR-12)                 |
| **PHPStan**      | Analyse statique — détecte les bugs potentiels sans exécuter le code |

### Consignes {id="consignes_2"}

Ajoutez un fichier `.github/workflows/lint-backend.yml` avec les déclencheurs suivants :

```yaml
name: Lint-backend
on:
  # Pour appeler ce workflow depuis le worflow principal
  workflow_call:
  # Pour exécuter ce workflow manuellement
  workflow_dispatch:

  jobs:
    lint-backend:

```

Voici les règles de ce job :

1. S'exécute sur `ubuntu-latest`
2. Utilise l'action `actions/checkout@v6` pour récupérer le code
3. Configure PHP 8.4 avec l'action `shivammathur/setup-php@v2` (extensions : `intl, pdo_pgsql, redis`)
4. **Met en cache** les dépendances Composer pour accélérer les exécutions suivantes
5. Installe les dépendances avec `composer install`
6. Exécute PHP CS Fixer en mode **vérification** (sans modifier les fichiers)
7. Exécute PHPStan

> **Aide — Cache Composer**
>
> L'action `actions/cache@v5` utilise une `key` basée sur un hash de fichier pour savoir si le cache est valide. Pour
> Composer, le fichier de référence est `composer.lock`. Le chemin à mettre en cache est `api/vendor`.

> **Aide — PHP CS Fixer**
>
> PHP CS Fixer n'est pas encore installé dans le projet. Vous devrez l'installer via Composer (`require-dev`), puis
> créer un fichier de configuration `.php-cs-fixer.dist.php` dans le dossier `api/`.
>
> En mode vérification (dry-run), la commande est :
> ```bash
> vendor/bin/php-cs-fixer fix --dry-run --diff
> ```

> **Aide — PHPStan**
>
> De même, PHPStan doit être installé via Composer. Il nécessite un fichier `phpstan.neon` pour sa configuration. Un bon
> point de départ est le niveau d'analyse `5` sur le dossier `src`.

### Correction {collapsible="true" id="correction_2"}

**Fichier `api/.php-cs-fixer.dist.php` :**

```php
<?php

// =============================================================================
// Configuration PHP CS Fixer - Règles de style PSR-12
// =============================================================================

$finder = (new PhpCsFixer\Finder())
    ->in(__DIR__ . '/src')
    ->in(__DIR__ . '/tests');

return (new PhpCsFixer\Config())
    ->setRules([
        '@Symfony' => true,
    ])
    ->setFinder($finder);
```

**Fichier `api/phpstan.neon` :**

```neon
# =============================================================================
# Configuration PHPStan - Analyse statique du code PHP
# =============================================================================

parameters:
    # Niveau d'analyse (0 = permissif, 9 = strict)
    level: 1
    # Dossiers à analyser
    paths:
        - src
```

**Job dans `lint-backend.yml` :**

```yaml
jobs:
  # ===========================================================================
  # Job : Vérification de la qualité du code PHP
  # ===========================================================================
  lint-backend:
    name: Lint Backend (PHP)
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: api

    steps:
      # --- Récupérer le code source ---
      - name: Checkout du code
        uses: actions/checkout@v6

      # --- Installer PHP avec les extensions nécessaires ---
      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          extensions: intl, pdo_pgsql, redis
          tools: composer

      # --- Mettre en cache les dépendances Composer ---
      - name: Cache Composer
        uses: actions/cache@v5
        with:
          path: api/vendor
          key: composer-${{ hashFiles('api/composer.lock') }}
          restore-keys: composer-

      # --- Installer les dépendances ---
      - name: Installation des dépendances
        run: composer install --no-interaction --prefer-dist

      # --- Vérifier le style du code (PSR-12) ---
      - name: PHP CS Fixer
        run: vendor/bin/php-cs-fixer fix --dry-run --diff

      # --- Analyse statique du code ---
      - name: PHPStan
        run: vendor/bin/phpstan analyse
```

---

## Étape 4 — Job : Linting frontend (JavaScript)

### Contexte {id="contexte_2"}

Le projet React utilise déjà ESLint (déclaré dans `package.json`). Vous allez ajouter un job qui vérifie le code
JavaScript.

### Consignes {id="consignes_3"}

Ajoutez un fichier `.github/workflows/lint-frontend.yml` avec les déclencheurs suivants :

```yaml
name: Lint-frontend
on:
  # Pour appeler ce workflow depuis le worflow principal
  workflow_call:
  # Pour exécuter ce workflow manuellement
  workflow_dispatch:

  jobs:
    lint-frontend:

```

Voici les règles du job 'lint' de ce workflow :

1. S'exécute sur `ubuntu-latest`
2. Récupère le code
3. Configure Node.js 22 avec l'action `actions/setup-node@v6`
4. Met en cache les dépendances npm (le chemin à cacher est `~/.npm`, la clé se base sur `package-lock.json`)
5. Installe les dépendances avec `npm ci` (plus rapide et reproductible que `npm install`)
6. Exécute ESLint

> **Attention :** Ce job ne doit **pas** dépendre du job `lint-backend`. Les deux lints s'exécutent en parallèle (pas de
> mot-clé `needs`).

> **Aide — `npm ci` vs `npm install`**
>
> `npm ci` :
> - Supprime `node_modules` et installe depuis le `package-lock.json` exact
> - Plus rapide en CI car pas de résolution de dépendances
> - Échoue si `package-lock.json` n'est pas à jour

**Pourquoi mettre en cache `~/.npm` ?**

npm ci supprime systématiquement le dossier node_modules avant de réinstaller les dépendances. C'est par conception :
il garantit une installation propre et reproductible à partir du package-lock.json. Donc mettre node_modules en
cache est inutile, il sera effacé à chaque exécution.
~/.npm est le cache interne de npm. C'est un magasin local de tarballs déjà téléchargées.
Quand on le met en cache dans la CI :

- `npm ci` supprime node_modules (comme toujours)
- Il lit le package-lock.json pour déterminer les dépendances exactes
- Au lieu de retélécharger chaque paquet depuis le registre, il retrouve les tarballs dans ~/.npm
- Il les décompresse et reconstruit node_modules à partir de zéro

On économise ainsi le temps réseau (le plus coûteux en CI), tout en gardant la garantie d'intégrité de
`npm ci`.
À l'inverse, avec `npm install` (sans le ci), mettre node_modules en cache aurait du sens, puisque npm install
ne le supprime pas et peut le réutiliser tel quel. On perd alors la garantie d'une installation strictement
conforme au lockfile.

### Correction {collapsible="true" id="correction_3"}

```yaml
  # ===========================================================================
  # Job : Vérification de la qualité du code JavaScript
  # ===========================================================================
  lint-frontend:
    name: Lint Frontend (JS)
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: front

    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      # --- Installer Node.js ---
      - name: Setup Node.js
        uses: actions/setup-node@v6
        with:
          node-version: '22'

      # --- Mettre en cache les dépendances npm ---
      - name: Cache npm
        uses: actions/cache@v5
        with:
          path: ~/.npm
          key: npm-${{ hashFiles('front/package-lock.json') }}
          restore-keys: npm-

      - name: Installation des dépendances
        run: npm ci

      # --- Vérifier la qualité du code ---
      - name: ESLint
        run: npm run lint
```

---

## Étape 5 — Job : Tests unitaires backend

### Contexte {id="contexte_3"}

Les tests PHPUnit du projet nécessitent une base de données PostgreSQL et un serveur Redis. GitHub Actions permet de
démarrer des **services** (conteneurs Docker) accessibles par les jobs.

### Consignes {id="consignes_4"}

Ajoutez un fichier `.github/workflows/test-backend.yml` avec les déclencheurs suivants :

```yaml
name: Test backend
on:
  # Pour appeler ce workflow depuis le worflow principal
  workflow_call:
  # Pour exécuter ce workflow manuellement
  workflow_dispatch:

  jobs:
    test-backend::

```

1. Déclare deux **services** :
    - `postgres` : image `postgres:16-alpine`, avec les variables `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`
      correspondant à la configuration du projet, et un **healthcheck** via `pg_isready`
    - `redis` : image `redis:7-alpine`
2. Définit les **variables d'environnement** nécessaires au job (DATABASE_URL pointant vers le service `postgres`,
   REDIS_URL, APP_ENV=test, APP_SECRET)
3. Installe PHP, les dépendances Composer
4. Génère les clés JWT (commande Symfony : `php bin/console lexik:jwt:generate-keypair`)
5. Crée le schéma de la base de données de test
6. Exécute PHPUnit avec génération de couverture au format Clover
7. Upload le rapport de couverture en tant qu'**artifact** avec `actions/upload-artifact@v4`

> **Aide — Services GitHub Actions**
>
> Les services sont des conteneurs accessibles via `localhost` depuis le runner. Les ports doivent être mappés
> explicitement :
> ```yaml
> services:
>   mon-service:
>     image: mon-image
>     ports:
>       - 5432:5432
>     options: >-
>       --health-cmd "commande"
>       --health-interval 10s
>       --health-timeout 5s
>       --health-retries 5
> ```

> **Aide — DATABASE_URL**
>
> En CI, le host de la base de données est `localhost` (pas `database` comme dans Docker Compose). Adaptez l'URL en
> conséquence.

> **Aide — Couverture de code**
>
> PHPUnit génère un rapport Clover avec l'option `--coverage-clover`. Xdebug doit être activé dans les extensions PHP (
> ajoutez `xdebug` dans le setup-php avec `coverage: xdebug`).

### Correction {collapsible="true" id="correction_4"}

```yaml
  # ===========================================================================
  # Job : Tests unitaires PHP avec PHPUnit
  # ===========================================================================
  test-backend:
    name: Tests Backend (PHPUnit)
    runs-on: ubuntu-latest
    # --- Ce job attend la fin des deux lints ---
    needs: [ lint-backend, lint-frontend ]
    defaults:
      run:
        working-directory: api

    # --- Services nécessaires (conteneurs Docker) ---
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_DB: yapuka_test
          POSTGRES_USER: yapuka
          POSTGRES_PASSWORD: yapuka
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U yapuka"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    # --- Variables d'environnement pour Symfony ---
    env:
      DATABASE_URL: "postgresql://yapuka:yapuka@localhost:5432/yapuka_test?serverVersion=16&charset=utf8"
      REDIS_URL: "redis://localhost:6379"
      APP_ENV: test
      APP_SECRET: ci-test-secret

    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
          extensions: intl, pdo_pgsql, redis
          coverage: xdebug
          tools: composer

      - name: Cache Composer
        uses: actions/cache@v5
        with:
          path: api/vendor
          key: composer-${{ hashFiles('api/composer.lock') }}
          restore-keys: composer-

      - name: Installation des dépendances
        run: composer install --no-interaction --prefer-dist

      # --- Générer les clés JWT pour l'authentification ---
      - name: Génération des clés JWT
        run: php bin/console lexik:jwt:generate-keypair --skip-if-exists

      # --- Créer le schéma de la base de données de test ---
      - name: Création du schéma de base de données
        run: php bin/console doctrine:schema:create --env=test

      # --- Exécuter les tests avec rapport de couverture ---
      - name: Exécution de PHPUnit
        run: php bin/phpunit --coverage-clover coverage.xml

      # --- Sauvegarder le rapport de couverture ---
      - name: Upload du rapport de couverture
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: backend-coverage
          path: api/coverage.xml
```

### Exécution du pipeline CI complet

Dans le fichier `.github/workflows/ci-cd.yml`, appeler les jobs `lint-backend`, `lint-frontend`, `test-backend` en
définissant une dépendance `needs: [ lint-backend, lint-frontend]` sur le job `test-backend`.

```yaml
# =============================================================================
# Pipeline CI/CD - Yapuka
# =============================================================================
# Ce workflow s'exécute à chaque push ou pull request sur main et develop.
# Il enchaîne : lint → tests → build → scan sécurité → déploiement.
# =============================================================================

name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  lint-backend:
    name: Lint Backend (PHP)
    uses: ./.github/workflows/lint-backend.yml
  lint-frontend:
    name: Lint Frontend (JS)
    uses: ./.github/workflows/lint-frontend.yml
  # --- Ce job attend la fin des deux lints ---
  test-backend:
    name: Tests Backend (PHPUnit)
    uses: ./.github/workflows/test-backend.yml
    needs: [ lint-backend, lint-frontend ]
```

---

## Étape 6 — Job : Build et push des images Docker

### Contexte {id="contexte_4"}

Une fois les tests validés, il faut construire les images Docker et les envoyer sur un **registry** pour pouvoir les
déployer. Vous utiliserez le **GitHub Container Registry** (ghcr.io), intégré à GitHub.

### Consignes {id="consignes_5"}

Ajoutez un fichier `.github/workflows/build.yml` avec les déclencheurs suivants :

```yaml
name: build
on:
  # Pour appeler ce workflow depuis le worflow principal
  workflow_call:
  # Pour exécuter ce workflow manuellement
  workflow_dispatch:

  jobs:
    build-images:

```

1. Se connecte au registry GHCR avec l'action `docker/login-action@v4` (le username est `${{ github.actor }}`, le
   password est `${{ secrets.GITHUB_TOKEN }}`)
2. Configure Docker Buildx avec `docker/setup-buildx-action@v4`
3. Build et push l'image **backend** avec `docker/build-push-action@v7` :
    - Contexte : `./api`
    - Tags : `ghcr.io/${{ github.repository }}/backend:latest` et
      `ghcr.io/${{ github.repository }}/backend:${{ github.sha }}`
    - Activez le cache des layers Docker (`cache-from` et `cache-to` de type `gha`)
4. Faites de même pour l'image **frontend** (contexte `./front`)

> **Aide — Tags d'images**
>
> Deux tags par image :
> - `latest` : pointe toujours vers la dernière version
> - `<sha du commit>` : permet de tracer exactement quelle version est déployée
>
> L'utilisation de `github.sha` dans le tag garantit l'unicité.

> **Aide — Cache des layers Docker**
>
> Docker Buildx peut utiliser le cache de GitHub Actions :
> ```yaml
> cache-from: type=gha
> cache-to: type=gha,mode=max
> ```
> Cela évite de reconstruire les layers inchangés à chaque pipeline.

### Correction {collapsible="true" id="correction_5"}

```yaml
  # ===========================================================================
  # Job : Build et push des images Docker vers GHCR
  # ===========================================================================
  build-images:
    name: Build Images Docker
    runs-on: ubuntu-latest
    needs: [ test-backend ]
    # --- Ne builder que sur un push (pas sur les PR) ---
    if: github.event_name == 'push'

    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      # --- Configurer Docker Buildx (builder amélioré) ---
      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v4

      # --- Se connecter au GitHub Container Registry ---
      - name: Login GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # --- Build et push de l'image backend ---
      - name: Build & Push Backend
        uses: docker/build-push-action@v7
        with:
          context: ./api
          push: true
          tags: |
            ghcr.io/${{ github.repository }}/backend:latest
            ghcr.io/${{ github.repository }}/backend:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      # --- Build et push de l'image frontend ---
      - name: Build & Push Frontend
        uses: docker/build-push-action@v7
        with:
          context: ./front
          push: true
          tags: |
            ghcr.io/${{ github.repository }}/frontend:latest
            ghcr.io/${{ github.repository }}/frontend:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Intégration du build au pipeline CI/CD

1. **Dépend** du job `test-backend`
2. Ne s'exécute que sur un **push** (pas sur une PR) — utilisez la condition `if: github.event_name == 'push'`

```yaml
# =============================================================================
# Pipeline CI/CD - Yapuka
# =============================================================================
# Ce workflow s'exécute à chaque push ou pull request sur main et develop.
# Il enchaîne : lint → tests → build → scan sécurité → déploiement.
# =============================================================================

name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  lint-backend:
    name: Lint Backend (PHP)
    uses: ./.github/workflows/lint-backend.yml
  lint-frontend:
    name: Lint Frontend (JS)
    uses: ./.github/workflows/lint-frontend.yml
  # --- Ce job attend la fin des deux lints ---
  test-backend:
    name: Tests Backend (PHPUnit)
    uses: ./.github/workflows/test-backend.yml
    needs: [ lint-backend, lint-frontend ]

  # --- Ce job construit et push les images Docker ---
  build-images:
    name: Build Images Docker
    uses: ./.github/workflows/build.yml
    needs: [ test-backend ]
    # --- Ne builder que sur un push (pas sur les PR) ---
    if: github.event_name == 'push'
```

---

## Étape 7 — Job : Scan de sécurité avec Trivy

### Contexte {id="contexte_5"}

**Trivy** est un scanner de vulnérabilités open-source qui analyse les images Docker pour détecter :

- Des vulnérabilités connues (CVE pour Common Vulnerabilities and Exposures) dans les packages système
- Des dépendances applicatives obsolètes ou vulnérables
- Des mauvaises configurations

### Consignes {id="consignes_6"}

Ajoutez un fichier `.github/workflows/security-scan.yml` avec les déclencheurs suivants :

```yaml
name: security-scan
on:
  # Pour appeler ce workflow depuis le worflow principal
  workflow_call:
  # Pour exécuter ce workflow manuellement
  workflow_dispatch:

  jobs:
    security-scan:

```

1. Scanne l'image **backend** avec l'action `aquasecurity/trivy-action@master` :
    - Image à scanner : celle que vous venez de pusher (tag `latest`)
    - Format de sortie : `table` (lisible dans les logs)
    - Sévérités à vérifier : `CRITICAL,HIGH`
    - **Exit code `1`** pour les vulnérabilités CRITICAL (le job échoue si une vulnérabilité critique est trouvée)
2. Scanne l'image **frontend** de la même manière
3. Génère un rapport au format `sarif` et l'uploade en artifact

> **Aide — Exit code**
>
> Le paramètre `exit-code: '1'` fait échouer le step (et donc le job) si des vulnérabilités du niveau de sévérité
> indiqué sont trouvées. Utilisez `exit-code: '0'` si vous voulez simplement signaler sans bloquer.

> **Réflexion :** En pratique, il est courant de ne bloquer que sur les vulnérabilités `CRITICAL` et de simplement
> alerter pour les `HIGH`. Comment feriez-vous cela avec deux steps distincts ?

### Correction {collapsible="true" id="correction_6"}

```yaml
  # ===========================================================================
  # Job : Scan de sécurité des images Docker
  # ===========================================================================
  security-scan:
    name: Security Scan (Trivy)
    runs-on: ubuntu-latest
    needs: [ build-images ]

    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      # --- Scanner l'image backend (bloque si vulnérabilité CRITICAL) ---
      - name: Scan image backend (critical)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ghcr.io/${{ github.repository }}/backend:latest
          format: table
          severity: CRITICAL
          exit-code: '1'

      - name: Scan image backend (high)
        uses: aquasecurity/trivy-action@master
        if: always()
        with:
          image-ref: ghcr.io/${{ github.repository }}/backend:latest
          format: table
          severity: HIGH
          exit-code: '0'

      # --- Scanner l'image frontend ---
      - name: Scan image frontend (critical)
        uses: aquasecurity/trivy-action@0.35.0
        with:
          image-ref: ghcr.io/${{ github.repository }}/frontend:latest
          format: table
          severity: CRITICAL
          exit-code: '1'

      - name: Scan image frontend (high)
        uses: aquasecurity/trivy-action@0.35.0
        if: always()
        with:
          image-ref: ghcr.io/${{ github.repository }}/frontend:latest
          format: table
          severity: HIGH
          exit-code: '0'

      # --- Générer un rapport détaillé (ne bloque pas) ---
      - name: Rapport SARIF backend
        uses: aquasecurity/trivy-action@0.35.0
        if: always()
        with:
          image-ref: ghcr.io/${{ github.repository }}/backend:latest
          format: sarif
          output: backend-trivy.sarif
          severity: CRITICAL,HIGH

      - name: Rapport SARIF frontend
        uses: aquasecurity/trivy-action@0.35.0
        if: always()
        with:
          image-ref: ghcr.io/${{ github.repository }}/frontend:latest
          format: sarif
          output: frontend-trivy.sarif
          severity: CRITICAL,HIGH

      # --- Sauvegarder le rapport ---
      - name: Upload rapport de sécurité
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: trivy-reports
          path: "*.sarif"
```

### Intégration du security scan au pipeline CI/CD

1. **Dépend** du job `build-images`

```yaml
# =============================================================================
# Pipeline CI/CD - Yapuka
# =============================================================================
# Ce workflow s'exécute à chaque push ou pull request sur main et develop.
# Il enchaîne : lint → tests → build → scan sécurité → déploiement.
# =============================================================================

name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  lint-backend:
    name: Lint Backend (PHP)
    uses: ./.github/workflows/lint-backend.yml
  lint-frontend:
    name: Lint Frontend (JS)
    uses: ./.github/workflows/lint-frontend.yml
  # --- Ce job attend la fin des deux lints ---
  test-backend:
    name: Tests Backend (PHPUnit)
    uses: ./.github/workflows/test-backend.yml
    needs: [ lint-backend, lint-frontend ]

  # --- Ce job construit et push les images Docker ---
  build-images:
    name: Build Images Docker
    uses: ./.github/workflows/build.yml
    needs: [ test-backend ]
    # --- Ne builder que sur un push (pas sur les PR) ---
    if: github.event_name == 'push'

  security-scan:
    name: Security Scan (Trivy)
    uses: ./.github/workflows/security-scan.yml
    needs: [ build-images ]
```

### Workflow utilitaire

Au fur et à mesure des tests, le nombre d'images s'accumule, ce workflow permet de faire le ménage et de ne
conserver que les trois dernières images générées.

```yaml
name: cleanup-packages
on:
  workflow_dispatch:
  schedule:
    - cron: '0 0 * * *'

jobs:
  cleanup-packages:
    name: Cleanup old package versions
    runs-on: ubuntu-latest
    permissions:
      packages: write

    strategy:
      matrix:
        package-name:
          - yapuka-symfony-react-app/frontend
          - yapuka-symfony-react-app/backend

    steps:
      - name: Delete old package versions
        uses: actions/delete-package-versions@v5
        with:
          package-name: ${{ matrix.package-name }}
          package-type: container
          min-versions-to-keep: 3
          delete-only-untagged-versions: false
```

---

## Étape 8 — Job : Déploiement manuel


### 1. Vue d'ensemble de l'architecture

Avant de plonger dans le fichier, comprenons ce que nous déployons. L'application Yapuka se compose de **5 services**
qui collaborent ensemble :

```
Navigateur → :8080 → Nginx (reverse proxy)
                        ├── /api/*  → PHP-FPM (:9000) → PostgreSQL + Redis
                        └── /*      → React (frontend)
```

L'utilisateur ne communique jamais directement avec PHP ou React. Tout passe par **Nginx**, qui joue le rôle
d'aiguilleur : il regarde l'URL demandée et redirige vers le bon service.



### 2. Le service Nginx (reverse proxy)

```yaml
nginx:
  image: nginx:alpine
  ports:
    - "8080:80"
  volumes:
    - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
  depends_on:
    - php
    - front
  networks:
    - yapuka
```


**`image: nginx:alpine`** — On utilise l'image officielle Nginx dans sa variante Alpine. Alpine Linux est une
distribution ultra-légère (~5 Mo) : elle réduit la taille de l'image et la surface d'attaque (moins de paquets
installés = moins de failles potentielles).

**`ports: - "8080:80"`** — C'est un **mapping de port**. La syntaxe est `hôte:conteneur`. Le conteneur Nginx écoute sur
le port 80 (son port par défaut), et nous l'exposons sur le port 8080 de la machine hôte. Résultat : on accède à
l'application via `http://adresse-du-serveur:8080`.

**`volumes: - ./docker/nginx/default.conf:...default.conf:ro`** — C'est un **bind mount** : on monte un fichier de la
machine hôte directement dans le conteneur. Le suffixe `:ro` signifie *read-only* — le conteneur peut lire ce fichier
mais pas le modifier. C'est une bonne pratique de sécurité pour les fichiers de configuration.

**`depends_on: - php / - front`** — Indique à Compose que Nginx doit démarrer **après** les services `php` et `front`.
Attention : cela garantit l'ordre de démarrage, mais pas que les services soient réellement prêts à recevoir des
requêtes (contrairement à `condition: service_healthy` que nous verrons plus loin).

**`networks: - yapuka`** — Connecte ce service au réseau interne `yapuka`. Tous les services sur ce réseau peuvent se
joindre par leur nom (ex. `php`, `front`, `database`).

#### Pourquoi Nginx comme point d'entrée ?

On pourrait exposer chaque service directement, mais Nginx apporte plusieurs avantages : un point d'entrée unique (un
seul port à ouvrir sur le pare-feu), le routage intelligent basé sur l'URL, la possibilité d'ajouter du HTTPS plus tard,
et une couche de sécurité supplémentaire puisque les services internes ne sont pas directement accessibles depuis
l'extérieur.

---

### 3. Le service PHP-FPM (backend Symfony)

```yaml
php:
  image: ghcr.io/ton-org/yapuka-symfony-react-app/backend:latest
  environment:
    APP_ENV: dev
    DATABASE_URL: "postgresql://yapuka:yapuka@database:5432/yapuka?serverVersion=16"
    REDIS_URL: "redis://redis:6379"
  depends_on:
    database:
      condition: service_healthy
    redis:
      condition: service_started
  networks:
    - yapuka
```

**`image: ghcr.io/ton-org/yapuka-symfony-react-app/backend:latest`** — Contrairement à Nginx où on utilise une image
publique, ici, on pointe vers le **GitHub Container Registry** (GHCR). C'est notre image custom, construite par la CI/CD
et poussée sur le registry. Au `docker compose up`, Docker la télécharge automatiquement si elle n'est pas déjà présente
localement.

**`environment:`** — Ces variables d'environnement sont injectées dans le conteneur au démarrage. Elles surchargent le
fichier `.env` de Symfony.

- `APP_ENV: dev` — Mode de Symfony. En production, on mettrait `prod` pour désactiver le debug et activer les
  optimisations.
- `DATABASE_URL` — L'URL de connexion à PostgreSQL. Notez que le nom d'hôte est `database`, pas `localhost`. Dans Docker
  Compose, chaque service est joignable par son **nom de service** grâce au DNS interne. La syntaxe est
  `postgresql://utilisateur:mot_de_passe@hôte:port/base`.
- `REDIS_URL` — Même principe pour Redis : le nom d'hôte `redis` correspond au nom du service.

**`depends_on` avec conditions** — C'est ici qu'on voit une gestion plus fine des dépendances :

- `database: condition: service_healthy` — PHP ne démarrera que lorsque PostgreSQL aura passé son **healthcheck** (voir
  plus loin). Cela évite que Symfony tente de se connecter à une base de données qui n'est pas encore prête.
- `redis: condition: service_started` — Pour Redis, on se contente de vérifier que le conteneur est démarré. Redis est
  extrêmement rapide à initialiser, un healthcheck n'est pas indispensable ici.

#### Pourquoi pas de port exposé ?

PHP-FPM écoute sur le port 9000, mais on ne le mappe pas vers l'hôte. Il n'a pas besoin d'être accessible depuis
l'extérieur : seul Nginx communique avec lui, et ce, via le réseau interne Docker. C'est un principe de sécurité : **on
n'expose que le strict nécessaire**.

---

### 4. Le service Frontend (React)

```yaml
front:
  image: ghcr.io/ton-org/yapuka-symfony-react-app/frontend:latest
  environment:
    VITE_API_URL: "http://localhost:8080"
  networks:
    - yapuka
```



**`image: ghcr.io/.../frontend:latest`** — Même logique que le backend : l'image est construite par la CI/CD et stockée
sur GHCR.

**`VITE_API_URL: "http://localhost:8080"`** — Cette variable indique au frontend l'adresse de l'API. Comme les requêtes
API sont envoyées **par le navigateur de l'utilisateur** (et non par le conteneur), l'URL doit pointer vers le Nginx tel
qu'il est accessible depuis l'extérieur. C'est une subtilité importante : côté serveur, les services se parlent par
leurs noms Docker (`database`, `redis`...), mais côté client (navigateur), il faut l'URL publique.

#### Pas de port exposé ici non plus

Le frontend est servi via Nginx en interne. Pas besoin de l'exposer directement sur l'hôte.

---

### 5. Le service PostgreSQL (base de données)

```yaml
database:
  image: postgres:16-alpine
  environment:
    POSTGRES_DB: yapuka
    POSTGRES_USER: yapuka
    POSTGRES_PASSWORD: yapuka
  ports:
    - "5432:5432"
  volumes:
    - db_data:/var/lib/postgresql/data
  healthcheck:
    test: [ "CMD-SHELL", "pg_isready -U yapuka" ]
    interval: 5s
    timeout: 5s
    retries: 5
  networks:
    - yapuka
```

**`image: postgres:16-alpine`** — Image officielle PostgreSQL version 16, variante Alpine.

**`environment:`** — Les trois variables `POSTGRES_DB`, `POSTGRES_USER` et `POSTGRES_PASSWORD` sont spécifiques à
l'image officielle PostgreSQL. Au premier démarrage, le conteneur crée automatiquement la base de données et
l'utilisateur avec ces paramètres.

> ⚠️ **En production**, les mots de passe ne doivent jamais figurer en clair dans le fichier Compose. On utiliserait des
**secrets Docker** ou des **variables d'environnement** chargées depuis un fichier `.env` non versionné.

**`ports: - "5432:5432"`** — On expose PostgreSQL sur l'hôte pour pouvoir s'y connecter avec des outils comme DBeaver ou
pgAdmin pendant le développement. En production, ce port ne devrait pas être exposé.

**`volumes: - db_data:/var/lib/postgresql/data`** — C'est un **volume nommé** (par opposition au bind mount vu avec
Nginx). Docker gère lui-même le stockage. Le chemin `/var/lib/postgresql/data` est l'emplacement standard où PostgreSQL
stocke ses données. Grâce à ce volume, les données survivent à un `docker compose down` et même à la suppression du
conteneur. Seul `docker compose down -v` détruit les volumes.

**`healthcheck:`** — Le healthcheck est un mécanisme qui permet à Docker de vérifier périodiquement si un service
fonctionne correctement :

- `test: ["CMD-SHELL", "pg_isready -U yapuka"]` — La commande `pg_isready` est un utilitaire PostgreSQL qui vérifie si
  le serveur accepte les connexions.
- `interval: 5s` — Docker exécute la vérification toutes les 5 secondes.
- `timeout: 5s` — Si la vérification ne répond pas en 5 secondes, elle est considérée comme échouée.
- `retries: 5` — Après 5 échecs consécutifs, le service est marqué comme `unhealthy`.

C'est ce healthcheck qui permet la condition `service_healthy` dans le `depends_on` du service PHP.

---

### 6. Le service Redis (cache)

```yaml
redis:
  image: redis:7-alpine
  ports:
    - "6379:6379"
  volumes:
    - redis_data:/data
  networks:
    - yapuka
```

Redis est configuré simplement : une image officielle, un volume pour persister les données, et un port exposé pour le
débogage. En production, comme pour PostgreSQL, le port ne devrait pas être exposé sur l'hôte.

---

### 7. Volumes et réseaux

```yaml
volumes:
  db_data:
  redis_data:

networks:
  yapuka:
    driver: bridge
```

#### Volumes

Le bloc `volumes:` au niveau racine **déclare** les volumes nommés utilisés par les services. Sans cette déclaration,
Docker Compose refuserait de démarrer. Les volumes nommés présentent plusieurs avantages par rapport aux bind mounts :
ils sont gérés par Docker (indépendants du système de fichiers hôte), ils offrent de meilleures performances (surtout
sur macOS/Windows), et ils persistent automatiquement entre les redémarrages.

#### Réseaux

**`driver: bridge`** — Le driver `bridge` crée un réseau isolé. Les conteneurs sur ce réseau peuvent communiquer entre
eux par leur nom de service (grâce au DNS intégré de Docker), mais sont isolés des autres conteneurs qui ne font pas
partie de ce réseau. On pourrait se passer de cette déclaration (Docker Compose crée un réseau par défaut), mais la
déclarer explicitement rend l'architecture plus lisible et intentionnelle.

---

### 8. Procédure de déploiement

Voici les étapes concrètes pour déployer sur un serveur distant.

#### 8.1 — Préparer le serveur

```bash
# Se connecter au serveur
ssh user@mon-serveur

# Installer Docker si nécessaire
# (voir la documentation officielle Docker pour votre distribution)

# S'authentifier auprès du registry GitHub (Si le registry est privé
echo $GHCR_TOKEN | docker login ghcr.io -u MON_USER --password-stdin
```

#### 8.2 — Transférer les fichiers nécessaires (si vous ne travaillez pas en local)

Depuis votre machine locale, envoyez le fichier Compose et la configuration Nginx :

```bash
scp docker-compose.yml user@mon-serveur:~/yapuka/
scp -r docker/nginx/ user@mon-serveur:~/yapuka/docker/nginx/
```


#### 8.3 — Lancer la stack

```bash
cd ~/yapuka
docker compose up -d --pull always
```

Docker va automatiquement télécharger (pull) les images depuis GHCR si elles ne sont pas présentes localement, créer les
volumes et le réseau, puis démarrer les conteneurs dans le bon ordre.

`--pull always` force le téléchargement des images depuis le registry Github, même si elles sont déja dans le cache 
local. Très utile lorsque, comme ici, on utilise un tag `latest` pour identifier les images.

#### 8.4 — Vérifier que tout fonctionne

```bash
# État des services
docker compose ps

# Vérifier PostgreSQL
docker compose exec database psql -U yapuka -c "SELECT version();"

# Vérifier Redis
docker compose exec redis redis-cli ping

# Vérifier Symfony
docker compose exec php php bin/console about

# Suivre les logs en temps réel
docker compose logs -f
```

#### 8.5 — Initialiser l'application (premier déploiement uniquement)

```bash
# Générer les clés JWT
docker compose exec php php bin/console lexik:jwt:generate-keypair

# Créer le schéma de la base
docker compose exec php php bin/console doctrine:schema:create

# Charger les données de démo (optionnel)
docker compose exec php php bin/console doctrine:fixtures:load --no-interaction
```

#### 8.6 — Mettre à jour l'application

Lors des déploiements suivants, il faut forcer le téléchargement des nouvelles images :

```bash
docker compose pull          # Télécharger les dernières images
docker compose up -d         # Recréer les conteneurs modifiés
```

Ou en une seule commande :

```bash
docker compose up -d --pull always
```

> ⚠️ Le tag `latest` est **mutable** : il pointe vers la dernière image poussée. Docker ne re-télécharge pas
> automatiquement une image si elle est déjà présente localement avec le même tag. C'est pourquoi le `--pull always` est
> indispensable pour les mises à jour.

---

### Avantages du déploiement manuel

**Simplicité** — Un seul fichier décrit toute l'infrastructure. Pas besoin d'outils supplémentaires ni de courbe d'
apprentissage importante au-delà de Docker Compose.

**Contrôle total** — Vous décidez exactement quand et comment le déploiement se fait. Vous pouvez inspecter, tester et
valider chaque étape avant de passer à la suivante.

**Portabilité** — Le même fichier `docker-compose.yml` fonctionne sur n'importe quelle machine disposant de Docker, que
ce soit un serveur dédié, une VM cloud ou votre machine locale.

**Transparence** — Pas de "magie" : chaque action est explicite et traçable. C'est un excellent outil d'apprentissage
pour comprendre le fonctionnement d'une infrastructure conteneurisée.

**Coût réduit** — Aucun outil d'orchestration payant ou complexe à maintenir. Un simple serveur avec Docker suffit.

---

### Limites du déploiement manuel

**Aucun rollback automatique** — Si une nouvelle version casse l'application, il faut manuellement revenir à la version
précédente. Cela signifie identifier le bon tag d'image, modifier le Compose, et relancer. Pendant ce temps,
l'application est potentiellement indisponible.

**Downtime lors des mises à jour** — `docker compose up -d` arrête l'ancien conteneur avant de démarrer le nouveau. Il y
a donc une interruption de service, même si elle est brève (quelques secondes). Il n'y a pas de mécanisme de *rolling
update* comme avec Kubernetes ou Docker Swarm.

**Pas de scalabilité horizontale** — Avec Docker Compose en mode standalone, on ne peut pas lancer plusieurs instances
du même service derrière un load balancer de façon native. Un seul conteneur par service, sur une seule machine.

**Intervention humaine requise** — Chaque déploiement nécessite qu'un développeur se connecte au serveur, lance les
commandes et vérifie que tout fonctionne. C'est un processus sujet aux erreurs et non reproductible de manière fiable.

**Pas de monitoring intégré** — Si un conteneur plante à 3h du matin, personne n'est prévenu. Il faudrait mettre en
place un outil de surveillance externe (Uptime Kuma, Prometheus, etc.) ou au minimum configurer la politique de
redémarrage Docker (`restart: unless-stopped`).

**Gestion des secrets fragile** — Les mots de passe sont en clair dans le fichier Compose ou dans un fichier `.env`. Il
n'y a pas de mécanisme de chiffrement ou de rotation des secrets comparable à ce qu'offrent les solutions
d'orchestration (Docker Secrets en Swarm, Kubernetes Secrets, ou des outils comme Vault).

**Un seul serveur = point de défaillance unique** — Si le serveur tombe, toute l'application est indisponible. Il n'y a
pas de réplication ni de basculement automatique vers une autre machine.

---

### Pour aller plus loin sur le déploiement

Ce déploiement manuel est parfaitement adapté pour des projets personnels, des environnements de développement/staging
ou des applications internes à faible trafic. Pour aller au-delà, voici les pistes d'évolution classiques :

- **CI/CD automatisée** — Remplacer les commandes manuelles par un pipeline GitHub Actions qui déploie automatiquement à
  chaque push sur `main`.
- **Docker Swarm** — Étape intermédiaire vers l'orchestration, avec rolling updates, secrets intégrés et scalabilité,
  tout en conservant la syntaxe Compose.
- **Kubernetes** — Pour les projets à forte charge nécessitant auto-scaling, haute disponibilité et gestion avancée des
  déploiements.
- **Reverse proxy avec HTTPS** — Ajouter Traefik ou Caddy devant Nginx pour gérer automatiquement les certificats TLS
  via Let's Encrypt.

### Le fichier `docker-compose.yml` final
```yaml
# =============================================================================
# Docker Compose - Orchestration de tous les services Yapuka
# =============================================================================
# Services :
#   - nginx     : Reverse proxy (port 8080)
#   - php       : Backend Symfony avec PHP-FPM
#   - front     : Frontend React avec Vite (port 5173)
#   - database  : PostgreSQL (port 5432)
#   - redis     : Cache Redis (port 6379)
#
# Démarrage : docker compose up -d
# Arrêt :     docker compose down
# Logs :      docker compose logs -f [service]
# =============================================================================

services:
  # ===========================================================================
  # Nginx - Reverse proxy et point d'entrée unique
  # ===========================================================================
  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"    # Accessible sur http://localhost:8080
    volumes:
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - php
      - front
    networks:
      - yapuka

  # ===========================================================================
  # PHP-FPM - Backend Symfony
  # ===========================================================================
  php:
    image: ghcr.io/ton-org/yapuka-symfony-react-app/backend:latest
    environment:
      # Variables Symfony (surchargent le .env)
      APP_ENV: dev
      DATABASE_URL: "postgresql://yapuka:yapuka@database:5432/yapuka?serverVersion=16"
      REDIS_URL: "redis://redis:6379"
    depends_on:
      database:
        condition: service_healthy
      redis:
        condition: service_started
    networks:
      - yapuka

  # ===========================================================================
  # Frontend React
  # ===========================================================================
  front:
    image: ghcr.io/ton-org/yapuka-symfony-react-app/frontend:latest
    environment:
      VITE_API_URL: "http://localhost:8080"
    networks:
      - yapuka

  # ===========================================================================
  # PostgreSQL - Base de données
  # ===========================================================================
  database:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: yapuka
      POSTGRES_USER: yapuka
      POSTGRES_PASSWORD: yapuka
    ports:
      - "5432:5432"    # Accès direct pour les outils DB (DBeaver, pgAdmin)
    volumes:
      - db_data:/var/lib/postgresql/data
    # Healthcheck : Docker attend que PostgreSQL soit prêt avant de démarrer PHP
    healthcheck:
      test: [ "CMD-SHELL", "pg_isready -U yapuka" ]
      interval: 5s
      timeout: 5s
      retries: 5
    networks:
      - yapuka

  # ===========================================================================
  # Redis - Cache et pub/sub pour les notifications
  # ===========================================================================
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - yapuka

# =============================================================================
# Volumes persistants (survivent aux docker compose down)
# =============================================================================
volumes:
  db_data:       # Données PostgreSQL
  redis_data:    # Données Redis

# =============================================================================
# Réseau interne (les services communiquent par leur nom)
# =============================================================================
networks:
  yapuka:
    driver: bridge
```


## Étape 9 — Validation

### Consignes

1. Assemblez tous les jobs dans un seul fichier `ci-cd.yml`
2. Vérifiez la syntaxe YAML (l'indentation est cruciale !)
3. Commitez et poussez sur une branche `develop` pour déclencher le pipeline
4. Observez l'exécution dans l'onglet **Actions** de votre repository GitHub

### Points de vérification

- [ ] Les jobs `lint-backend` et `lint-frontend` s'exécutent en **parallèle**
- [ ] Le job `test-backend` attend la fin des **deux** lints
- [ ] Le job `build-images` ne s'exécute **pas** sur les Pull Requests
- [ ] Le job `deploy-staging` ne s'exécute que sur la branche **develop**
- [ ] Les artifacts (couverture, rapports Trivy) sont bien uploadés
- [ ] Les caches Composer et npm sont utilisés à la deuxième exécution

### Dépannage courant

| Problème                                                     | Solution probable                                                                       |
|--------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| `Error: Process completed with exit code 2` sur PHP CS Fixer | Le code ne respecte pas PSR-12. Exécutez `vendor/bin/php-cs-fixer fix` localement       |
| `Connection refused` sur PostgreSQL                          | Vérifiez que le healthcheck du service est bien configuré et que le port 5432 est mappé |
| `Permission denied` sur les clés JWT                         | Ajoutez `--skip-if-exists` à la commande de génération                                  |
| Job `build-images` skipped                                   | Normal sur une PR — il ne s'exécute que sur un push                                     |
| Erreur YAML `mapping values are not allowed here`            | Problème d'indentation — utilisez des espaces, jamais des tabulations                   |



---
<!--
## Pour aller plus loin

Si vous avez terminé en avance, voici des améliorations à explorer :

1. **Deploy production avec approval :** Ajoutez un job `deploy-production` conditionné à `main` avec un environment
   protégé par une approval manuelle dans les settings GitHub.

2. **Matrix strategy :** Testez le backend sur plusieurs versions de PHP (8.3 et 8.4) en utilisant une matrice :
   ```yaml
   strategy:
     matrix:
       php-version: ['8.3', '8.4']
   ```

3. **Notifications Slack :** Ajoutez une notification en cas d'échec du pipeline avec l'action `8398a7/action-slack@v3`.

4. **Badge de statut :** Ajoutez un badge dans votre `README.md` pour afficher le statut du pipeline :
   ```markdown
   ![CI/CD](https://github.com/<user>/<repo>/actions/workflows/ci-cd.yml/badge.svg)
   ```

5. **Concurrency :** Empêchez deux pipelines de se déployer simultanément :
   ```yaml
   concurrency:
     group: deploy-${{ github.ref }}
     cancel-in-progress: true
   ```

-->