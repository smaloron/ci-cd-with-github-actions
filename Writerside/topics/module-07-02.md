# Lint et tests automatisés

## Introduction

Vous avez probablement déjà vécu cette situation : un collègue
pousse du code qui "fonctionne chez lui", mais qui casse les
tests ou introduit des incohérences de style. Le lendemain, toute
l'équipe passe une heure à démêler les conflits. Le lint et les
tests automatisés sont les deux premiers remparts contre ce genre
de problème. Ce sont les fondations de votre pipeline : si elles
ne sont pas solides, rien de ce qui suit n'a de valeur.

Dans cette partie, vous allez mettre en place les deux premiers
jobs du pipeline : l'analyse statique du code (lint) et
l'exécution des tests avec une base de données conteneurisée.

## Le job de lint

Avez-vous déjà relu un document truffé de fautes d'orthographe ?
Même si le fond est bon, les fautes parasitent la lecture et font
douter de la rigueur de l'auteur. Le lint joue exactement ce rôle
pour le code : il vérifie le respect des conventions de style, la
cohérence du formatage, et détecte certaines erreurs courantes
sans même exécuter le programme.

Le lint est volontairement la première étape du pipeline, car
c'est la plus rapide (quelques secondes) et la moins coûteuse en
ressources. Si le code ne passe pas le lint, cela ne sert à rien
de lancer des tests qui prendront plusieurs minutes. C'est le
principe du fail fast appliqué concrètement.

Dans notre pipeline, le job de lint utilise deux outils
complémentaires :

- **ESLint** : analyse statique du code JavaScript/TypeScript.
  Il détecte les variables inutilisées, les imports manquants,
  les patterns dangereux, et applique des règles de qualité.
- **Prettier** : vérification du formatage. Indentation, points-
  virgules, longueur des lignes. Prettier ne corrige pas ici, il
  vérifie que le formatage est conforme (`--check`).

Voici le job complet :

```yaml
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

      - name: Prettier (vérification)
        run: npx prettier --check .
```

Décortiquons les choix importants :

- `timeout-minutes: 5` : le lint ne devrait jamais prendre plus
  de quelques secondes. Un timeout de 5 minutes est une sécurité
  contre un runner bloqué.
- `uses: ./.github/actions/setup-projet` : on réutilise l'action
  composite créée au Module 5, qui installe Node.js, configure le
  cache et lance `npm ci`. Cela évite de dupliquer ces steps dans
  chaque job.
- `--max-warnings 0` : ESLint distingue les erreurs (qui font
  échouer par défaut) et les warnings (qui passent). Avec cette
  option, même un seul warning fait échouer le job. C'est strict,
  mais cela empêche l'accumulation silencieuse de problèmes.
- `--check` sur Prettier : le mode vérification. Si un fichier
  n'est pas formaté correctement, Prettier signale le problème
  sans modifier le fichier. C'est au développeur de lancer
  `prettier --write` localement avant de pousser.

### Exemple pratique {id="exemple-pratique-lint"}

Voici ce que produit ESLint quand il détecte un problème. Prenons
un fichier `src/app.js` contenant une variable non utilisée :

```javascript
// src/app.js
const express = require('express');
const unusedVar = 42; // Jamais utilisé

const app = express();
app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});
```

La sortie ESLint dans les logs GitHub Actions ressemblera à :

```text
src/app.js
  2:7  error  'unusedVar' is defined but never
              used  no-unused-vars

1 problem (1 error, 0 warnings)
```

GitHub Actions affiche également cette erreur en annotation
directement sur la `pull request`, à la ligne concernée. Le
développeur voit immédiatement le problème sans fouiller les logs.

### Exercice 1

Votre projet utilise un monorepo avec un dossier `frontend/`
(React) et un dossier `backend/` (Express). Chacun a son propre
fichier `.eslintrc` et son propre `package.json`. Écrivez le job
de lint qui vérifie les deux parties du projet. Le lint du
frontend et du backend doivent pouvoir échouer indépendamment
(on veut savoir précisément lequel a un problème).

#### Correction exercice 1 {collapsible="true"}

Deux approches sont possibles. La plus lisible est d'utiliser
deux steps séparés avec des `working-directory` différents :

```yaml
jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Setup Node.js
        uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Installer les dépendances backend
        working-directory: ./backend
        run: npm ci

      - name: Lint du backend
        working-directory: ./backend
        run: npx eslint . --max-warnings 0

      - name: Installer les dépendances frontend
        working-directory: ./frontend
        run: npm ci

      - name: Lint du frontend
        working-directory: ./frontend
        run: npx eslint . --max-warnings 0
```

**Point d'attention** : avec cette approche, si le lint du
backend échoue, le lint du frontend ne s'exécute pas (le job
s'arrête au premier step en erreur). Si vous voulez exécuter les
deux systématiquement, vous pouvez ajouter `continue-on-error:
true` sur chaque step de lint et ajouter un step final qui
vérifie les résultats. Mais cela complexifie le workflow pour un
gain limité.

## Le job de tests

Vous testez manuellement votre application avant chaque mise en
production ? Combien de temps cela prend-il ? Et combien de
scénarios oubliez-vous à chaque fois ? Les tests automatisés ne
se fatiguent jamais, ne "zappent" jamais un cas, et s'exécutent
en quelques minutes. Ils sont le filet de sécurité qui vous
permet de déployer en confiance.

Le job de tests est le deuxième filtre du pipeline. Il ne
s'exécute que si le lint a réussi (grâce à `needs: lint`). Son
rôle est de valider que le code fonctionne correctement, y
compris avec ses dépendances externes comme la base de données.

La particularité de ce job est l'utilisation des **services
conteneurisés** de GitHub Actions. Au lieu de mocker la base de
données, nous lançons un vrai PostgreSQL dans un conteneur Docker
directement dans le runner. Les tests s'exécutent contre une
vraie base, ce qui augmente considérablement la confiance dans
les résultats.

```yaml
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

      - name: Upload du rapport de couverture
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 5
```

Analysons les éléments clés :

**Le bloc `services`** : GitHub Actions lance le conteneur
PostgreSQL avant les steps du job. Le conteneur est accessible
via `localhost` car il partage le réseau du runner. Le bloc
`options` configure un health check : le runner attend que
PostgreSQL soit prêt avant de lancer les steps, ce qui évite les
erreurs de connexion au démarrage.

**Le bloc `env` sur le step de test** : la variable
`DATABASE_URL` est injectée uniquement dans le step qui en a
besoin. Les identifiants sont en clair ici, car c'est une base de
test éphémère, détruite à la fin du job. En revanche, les
identifiants de bases de staging ou production doivent
impérativement être dans des secrets.

**Le step `upload-artifact`** : le rapport de couverture est
uploadé même si les tests échouent (`if: always()`). Cela permet
de diagnostiquer quels tests ont échoué et quelle est la
couverture, même en cas de problème.

```mermaid
sequenceDiagram
    participant R as Runner
    participant P as PostgreSQL
    participant N as Node.js (tests)

    R->>P: Lancer le conteneur
    R->>P: Health check (pg_isready)
    P-->>R: Ready

    R->>N: npm test
    N->>P: Connexion DATABASE_URL
    N->>P: Requêtes SQL (migrations, seeds, tests)
    P-->>N: Résultats
    N-->>R: Rapport de tests + couverture

    R->>R: Upload artefact coverage
```

### Exemple pratique {id="exemple-pratique-services-multiples"}

Certains projets nécessitent plusieurs services. Voici comment
ajouter Redis en plus de PostgreSQL, par exemple pour tester un
système de cache ou de files d'attente :

```yaml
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
  redis:
    image: redis:7-alpine
    ports:
      - 6379:6379
    options: >-
      --health-cmd "redis-cli ping"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 5
```

Les deux services sont accessibles via `localhost` sur leurs
ports respectifs. Le step de test reçoit les deux URLs :

```yaml
- name: Lancer les tests
  run: npm test
  env:
    DATABASE_URL: >-
      postgresql://test:test@localhost:5432/test
    REDIS_URL: redis://localhost:6379
```

Le health check sur Redis utilise `redis-cli ping` : tant que
Redis ne répond pas `PONG`, le runner attend. Cela garantit que
les deux services sont opérationnels avant de lancer les tests.

### Exercice 2

Votre application utilise MongoDB au lieu de PostgreSQL. L'image
Docker officielle est `mongo:7`. Le health check pour MongoDB
est `mongosh --eval "db.adminCommand('ping')"`. Le port par
défaut est 27017. La variable d'environnement pour la connexion
est `MONGO_URL` et sa valeur est
`mongodb://localhost:27017/test`.

Écrivez le job de test complet avec ce service MongoDB.

#### Correction exercice 2 {collapsible="true"}

```yaml
test:
  name: Tests
  needs: lint
  runs-on: ubuntu-latest
  timeout-minutes: 10
  services:
    mongo:
      image: mongo:7
      ports:
        - 27017:27017
      options: >-
        --health-cmd
        "mongosh --eval \"db.adminCommand('ping')\""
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
        MONGO_URL: >-
          mongodb://localhost:27017/test

    - name: Upload du rapport de couverture
      if: always()
      uses: actions/upload-artifact@v4
      with:
        name: coverage-report
        path: coverage/
        retention-days: 5
```

**Points d'attention** :

1. Les guillemets dans le health check sont échappés car ils
   sont imbriqués dans le bloc YAML `>-`.
2. MongoDB n'a pas besoin de variables d'environnement pour le
   mode test (pas de mot de passe par défaut en développement).
   En revanche, en production, vous configureriez
   `MONGO_INITDB_ROOT_USERNAME` et
   `MONGO_INITDB_ROOT_PASSWORD`.
3. La structure globale est identique à PostgreSQL : seuls
   l'image, le port, le health check et l'URL de connexion
   changent. C'est l'avantage des services conteneurisés :
   le pattern reste le même quel que soit le service.

## Exercice final

Vous travaillez sur un projet qui utilise TypeScript. Le
`package.json` contient les scripts suivants :

```json
{
  "scripts": {
    "lint": "eslint src/ --ext .ts --max-warnings 0",
    "format:check": "prettier --check 'src/**/*.ts'",
    "typecheck": "tsc --noEmit",
    "test": "jest --coverage --forceExit",
    "test:e2e": "jest --config jest.e2e.config.js"
  }
}
```

Les tests unitaires (`test`) n'ont besoin d'aucun service
externe. Les tests end-to-end (`test:e2e`) nécessitent une base
PostgreSQL et un serveur Redis.

Écrivez les deux jobs (`lint` et `test`) en respectant les
exigences suivantes :

1. Le job de lint doit exécuter ESLint, Prettier ET la
   vérification de types TypeScript (`typecheck`)
2. Le job de test doit exécuter les tests unitaires ET les tests
   e2e
3. Les rapports de couverture des deux suites de tests doivent
   être uploadés comme artefacts avec des noms distincts
4. Chaque job doit avoir un timeout raisonnable

### Correction exercice final {collapsible="true"}

```yaml
jobs:
  lint:
    name: Lint et vérification de types
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Setup du projet
        uses: ./.github/actions/setup-projet

      - name: ESLint
        run: npm run lint

      - name: Prettier
        run: npm run format:check

      - name: Vérification TypeScript
        run: npm run typecheck

  test:
    name: Tests
    needs: lint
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
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Setup du projet
        uses: ./.github/actions/setup-projet

      - name: Tests unitaires
        run: npm test

      - name: Upload couverture unitaire
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-unit
          path: coverage/
          retention-days: 5

      - name: Tests end-to-end
        run: npm run test:e2e
        env:
          DATABASE_URL: >-
            postgresql://test:test@localhost:5432/test
          REDIS_URL: redis://localhost:6379

      - name: Upload couverture e2e
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-e2e
          path: coverage/
          retention-days: 5
```

**Choix expliqués** :

1. Le `typecheck` est dans le job de lint car c'est une analyse
   statique (pas besoin d'exécuter le code). Il s'exécute après
   ESLint et Prettier car il est un peu plus lent.

2. Les services PostgreSQL et Redis sont déclarés dans le job de
   test même si seuls les tests e2e en ont besoin. C'est
   acceptable car les services démarrent en parallèle des
   premiers steps et sont prêts quand les tests e2e arrivent.

3. Les artefacts ont des noms distincts (`coverage-unit` et
   `coverage-e2e`) car deux artefacts ne peuvent pas avoir le
   même nom dans un même workflow.

4. Le timeout du job de test est de 15 minutes, plus large que
   celui du lint, car les tests e2e sont généralement plus lents
   et le démarrage des services prend quelques secondes.

## Conclusion de la partie

Vous avez mis en place les deux premières lignes de défense de
votre pipeline : le lint qui vérifie la forme du code en quelques
secondes, et les tests qui valident son comportement avec une
vraie base de données. Vous maîtrisez l'utilisation des services
conteneurisés pour reproduire un environnement réaliste dans la
CI, et vous savez comment remonter les rapports de couverture en
artefacts. Le code qui survit à ces deux filtres est prêt à être
construit en image Docker : c'est l'objet de la partie suivante.
