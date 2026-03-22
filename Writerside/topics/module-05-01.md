# Les actions composites

## Introduction

Quand vous cuisinez régulièrement, vous finissez par développer
des routines. Préparer une vinaigrette, par exemple, c'est
toujours la même séquence : mesurer l'huile, ajouter le vinaigre,
saler, poivrer, émulsionner. Vous ne réfléchissez plus à chaque
geste, c'est devenu un bloc automatique. Les actions composites
fonctionnent exactement de la même façon : elles regroupent une
séquence de steps que vous exécutez systématiquement, et les
transforment en une seule brique réutilisable.

L'action composite est le type d'action le plus courant et le
plus accessible. Elle ne nécessite aucun langage de programmation
particulier : vous assemblez des steps YAML que vous connaissez
déjà. C'est le point de départ naturel pour toute équipe qui
souhaite factoriser ses workflows.

## Pourquoi factoriser ses steps

Vous êtes-vous déjà retrouvé à modifier la même chose dans cinq
fichiers différents ? C'est ce qui arrive quand vos workflows
partagent des blocs identiques sans les factoriser. Imaginez une
équipe de développeurs qui travaille sur un projet Node.js. Chaque
workflow commence par les mêmes étapes : checkout du code,
installation de Node.js, restauration du cache npm, et
installation des dépendances. Ces quatre steps apparaissent dans
le workflow de CI, dans celui de CD, dans celui de lint, et dans
celui de documentation.

Le problème émerge le jour où l'équipe décide de passer de
Node.js 18 à Node.js 20. Il faut modifier chaque workflow. Et si
on oublie le workflow de documentation ? Il continuera à utiliser
Node.js 18 jusqu'à ce que quelqu'un remarque l'incohérence,
peut-être des semaines plus tard.

La factorisation résout ce problème. En isolant ces steps dans
une action composite, la version de Node.js n'est définie qu'à
un seul endroit. Chaque workflow appelle l'action, et le jour de
la migration, une seule modification suffit.

Le principe DRY (Don't Repeat Yourself) s'applique aux workflows
exactement comme au code applicatif. Dès que vous copiez-collez
les mêmes steps dans deux workflows, c'est le signal qu'une
action composite serait pertinente.

```mermaid
flowchart TD
    A["Workflow CI"] --> D["Action composite<br/>setup-projet"]
    B["Workflow CD"] --> D
    C["Workflow Lint"] --> D
    D --> E["checkout"]
    D --> F["setup-node"]
    D --> G["cache npm"]
    D --> H["npm ci"]
```

## Anatomie d'une action composite

Comment est structurée une action composite ? Où la placer dans
votre dépôt ? Quel fichier écrire ? Reprenons depuis le début.

Une action composite vit dans un dossier de votre dépôt. Par
convention, les actions locales sont placées dans
`.github/actions/<nom-de-l-action>/`. Ce dossier contient un
fichier obligatoire : `action.yml` (ou `action.yaml`). C'est ce
fichier qui décrit l'action : son nom, sa description, ses
entrées, ses sorties, et la séquence de steps à exécuter.

Voici la structure minimale d'une action composite :

```yaml
# .github/actions/mon-action/action.yml
name: 'Nom de mon action'
description: 'Ce que fait mon action'

runs:
  using: 'composite'
  steps:
    - name: Première étape
      shell: bash
      run: echo "Hello depuis mon action"
```

Trois éléments sont obligatoires : `name` pour identifier
l'action, `runs.using` qui vaut `'composite'` pour indiquer le
type, et `runs.steps` qui contient la liste des steps. Notez un
détail important : dans une action composite, chaque step qui
utilise `run` doit explicitement déclarer le `shell`. Cela
n'est pas nécessaire dans un workflow classique, car le runner
fournit un shell par défaut, mais l'action composite ne bénéficie
pas de ce défaut.

Le fichier `action.yml` accepte également des sections
optionnelles très utiles : `inputs` pour déclarer les paramètres
que l'appelant peut fournir, et `outputs` pour exposer des
valeurs calculées par l'action.

```yaml
name: 'Setup du projet'
description: 'Installe Node.js, le cache et les
  dépendances'

inputs:
  node_version:
    description: 'Version de Node.js à utiliser'
    required: false
    default: '20'

outputs:
  cache_hit:
    description: 'true si le cache a été trouvé'
    value: ${{ steps.cache.outputs.cache-hit }}

runs:
  using: 'composite'
  steps:
    - name: Installer Node.js
      uses: actions/setup-node@v6
      with:
        node-version: ${{ inputs.node_version }}

    - name: Restaurer le cache npm
      id: cache
      uses: actions/cache@v5
      with:
        path: ~/.npm
        key: npm-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
        restore-keys: |
          npm-${{ runner.os }}-

    - name: Installer les dépendances
      if: steps.cache.outputs.cache-hit != 'true'
      shell: bash
      run: npm ci
```

Observez plusieurs points essentiels dans cet exemple. Les inputs
sont référencés avec `${{ inputs.nom }}` et non
`${{ github.event.inputs.nom }}` comme dans un
`workflow_dispatch`. Les outputs renvoient la valeur d'un step
interne identifié par son `id`. Et le step conditionnel
`npm ci` ne s'exécute que si le cache n'a pas été trouvé, ce
qui économise du temps à chaque exécution.

```mermaid
flowchart TD
    A["Workflow appelle<br/>l'action composite"] -->|"node_version: '20'"| B["action.yml"]
    B --> C["Step 1 :<br/>setup-node v4"]
    C --> D["Step 2 :<br/>actions/cache"]
    D -->|"cache-hit = true"| F["Fin de l'action"]
    D -->|"cache-hit = false"| E["Step 3 :<br/>npm ci"]
    E --> F
    F -->|"output: cache_hit"| A
```

### Exemple pratique {id="exemple-pratique-action-composite"}

Mettons en œuvre une action composite complète pour un projet
Node.js. Créez la structure suivante dans votre dépôt :

```
.github/
  actions/
    setup-projet/
      action.yml
  workflows/
    ci.yml
```

Le fichier `action.yml` de l'action `setup-projet` :

```yaml
# .github/actions/setup-projet/action.yml
name: 'Setup du projet Node.js'
description: >-
  Configure Node.js, restaure le cache npm
  et installe les dépendances du projet.

inputs:
  node_version:
    description: 'Version de Node.js'
    required: false
    default: '20'
  working_directory:
    description: 'Répertoire du projet'
    required: false
    default: '.'

outputs:
  cache_hit:
    description: 'Si le cache npm a été trouvé'
    value: ${{ steps.cache.outputs.cache-hit }}

runs:
  using: 'composite'
  steps:
    - name: Installer Node.js
      uses: actions/setup-node@v6
      with:
        node-version: ${{ inputs.node_version }}

    - name: Restaurer le cache npm
      uses: actions/cache@v5
      with:
        path: ~/.npm
        key: >-
            npm-${{ runner.os }}-
            ${{ hashFiles(
              format('{0}/package-lock.json',
              inputs.working_directory)
            ) }}
        restore-keys: |
            npm-${{ runner.os }}-

    - name: Installer les dépendances
      shell: bash
      working-directory: >-
        ${{ inputs.working_directory }}
      run: npm ci
```

Puis le workflow `ci.yml` qui utilise cette action :

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Setup du projet
        uses: ./.github/actions/setup-projet
        with:
          node_version: '20'

      - name: Lancer ESLint
        run: npx eslint . --max-warnings 0

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Setup du projet
        uses: ./.github/actions/setup-projet

      - name: Lancer les tests
        run: npm test
```

L'action `setup-projet` est appelée deux fois avec la syntaxe
`uses: ./.github/actions/setup-projet`. Le chemin est relatif
à la racine du dépôt. Remarquez que le job `test` ne précise
pas de `node_version` : la valeur par défaut `'20'` définie
dans l'action sera utilisée automatiquement.

### Inputs avancés et validation

Comment sécuriser les entrées de votre action ? Que se passe-t-il
si un collègue passe une valeur inattendue ? Les inputs d'une
action composite n'offrent pas de validation native aussi riche
que les inputs de `workflow_dispatch` (pas de type `choice` par
exemple). Mais vous pouvez ajouter votre propre validation dans
les steps.

Imaginons une action qui accepte un environnement cible. Vous
voulez vous assurer que la valeur fournie fait partie d'une liste
autorisée.

```yaml
name: 'Déploiement'
description: 'Déploie sur un environnement donné'

inputs:
  environment:
    description: 'staging ou production'
    required: true
  image_tag:
    description: 'Tag de l image Docker'
    required: true

runs:
  using: 'composite'
  steps:
    - name: Valider l'environnement
      shell: bash
      run: |
        VALID="staging production"
        ENV="${{ inputs.environment }}"
        if [[ ! " $VALID " =~ " $ENV " ]]; then
          echo "::error::Environnement invalide"
          echo "Valeurs acceptées : $VALID"
          exit 1
        fi

    - name: Déployer
      shell: bash
      run: |
        echo "Déploiement de ${{ inputs.image_tag }}"
        echo "sur ${{ inputs.environment }}"
```

Le step de validation utilise la commande workflow `::error::`
pour afficher un message d'erreur clair dans les logs, puis
`exit 1` pour stopper l'exécution. C'est un pattern que vous
retrouverez souvent dans les actions bien conçues.

#### Exercice 1

Créez une action composite nommée `setup-and-lint` qui :

1. Accepte un input `node_version` (défaut : `'20'`) et un input
   `lint_command` (défaut : `'npx eslint . --max-warnings 0'`)
2. Installe Node.js à la version demandée
3. Restaure le cache npm basé sur le `package-lock.json`
4. Installe les dépendances si le cache est absent
5. Exécute la commande de lint fournie en input
6. Expose un output `lint_result` valant `'success'` si le lint
   passe

Écrivez le fichier `action.yml` complet et un workflow
`lint.yml` qui utilise cette action.

##### Correction exercice 1 {collapsible="true"}

Voici le fichier `action.yml` de l'action `setup-and-lint` :

```yaml
# .github/actions/setup-and-lint/action.yml
name: 'Setup et Lint'
description: >-
  Installe le projet et lance le linter
  en une seule action.

inputs:
  node_version:
    description: 'Version de Node.js'
    required: false
    default: '20'
  lint_command:
    description: 'Commande de lint à exécuter'
    required: false
    default: 'npx eslint . --max-warnings 0'

outputs:
  lint_result:
    description: 'Résultat du lint'
    value: ${{ steps.lint.outputs.result }}

runs:
  using: 'composite'
  steps:
    - name: Installer Node.js
      uses: actions/setup-node@v6
      with:
        node-version: ${{ inputs.node_version }}

    - name: Restaurer le cache npm
      id: cache
      uses: actions/cache@v5
      with:
        path: ~/.npm
        key: >-
          deps-${{ runner.os }}-
          ${{ hashFiles('package-lock.json') }}
        restore-keys: |
          npm-${{ runner.os }}-

    - name: Installer les dépendances
      if: >-
        steps.cache.outputs.cache-hit != 'true'
      shell: bash
      run: npm ci

    - name: Lancer le lint
      id: lint
      shell: bash
      run: |
        ${{ inputs.lint_command }}
        echo "result=success" >> "$GITHUB_OUTPUT"
```

**Points importants de la correction :**

1. L'output `lint_result` est alimenté par le step `lint`
   identifié par `id: lint`. Si le lint échoue (code de retour
   non nul), le step s'arrête avant d'écrire l'output, donc
   `lint_result` restera vide. Seul un lint réussi produit la
   valeur `'success'`.

2. Le `shell: bash` est obligatoire sur chaque step `run` d'une
   action composite. C'est une erreur fréquente de l'oublier.

3. La clé de cache inclut `runner.os` pour éviter les conflits
   si l'action est utilisée sur différents systèmes
   d'exploitation.

Et le workflow `lint.yml` qui l'utilise :

```yaml
# .github/workflows/lint.yml
name: Lint

on:
  pull_request:
    branches: [main]
    paths: ['src/**', '*.ts', '*.js']

jobs:
  lint:
    name: Vérification du code
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Setup et lint
        id: setup-lint
        uses: ./.github/actions/setup-and-lint
        with:
          node_version: '20'

      - name: Résultat
        run: >-
          echo "Lint terminé :
          ${{ steps.setup-lint.outputs.lint_result }}"
```

### Actions composites et monorepos

Avez-vous déjà travaillé sur un projet qui contient à la fois un
frontend et un backend dans le même dépôt ? C'est ce qu'on
appelle un monorepo. Dans ce contexte, les actions composites
deviennent particulièrement précieuses, car elles permettent de
factoriser la configuration tout en s'adaptant à chaque
sous-projet.

L'input `working_directory` que nous avons vu dans l'exemple
pratique prend tout son sens ici. Vous pouvez appeler la même
action pour le frontend et le backend, en ne changeant que le
répertoire de travail :

```yaml
jobs:
  lint-frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
        with:
          working_directory: './frontend'

      - name: Lint du frontend
        working-directory: ./frontend
        run: npx eslint . --max-warnings 0

  lint-backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
        with:
          working_directory: './backend'

      - name: Lint du backend
        working-directory: ./backend
        run: npx eslint . --max-warnings 0
```

Chaque job utilise la même action, mais avec un répertoire
différent. Le cache sera distinct pour chaque sous-projet grâce
au `hashFiles` qui pointe vers le `package-lock.json` du
répertoire concerné.

#### Exercice 2

Vous travaillez sur un monorepo avec la structure suivante :

```
monorepo/
  frontend/
    package.json
    package-lock.json
  backend/
    package.json
    package-lock.json
  .github/
    actions/
    workflows/
```

Écrivez un workflow `ci.yml` qui :

1. Utilise une action composite `setup-projet` (avec un input
   `working_directory`)
2. Lance le lint du frontend et du backend en **parallèle**
3. Lance les tests du frontend et du backend **après** le lint
   (chacun dépend du lint correspondant)

Dessinez d'abord le graphe de dépendances des jobs avant
d'écrire le YAML.

##### Correction exercice 2 {collapsible="true"}

Le graphe de dépendances des jobs :

```mermaid
flowchart TD
    LF["lint-frontend"] --> TF["test-frontend"]
    LB["lint-backend"] --> TB["test-backend"]
```

Les jobs `lint-frontend` et `lint-backend` s'exécutent en
parallèle. Puis `test-frontend` attend `lint-frontend`, et
`test-backend` attend `lint-backend`.

Voici le workflow complet :

```yaml
# .github/workflows/ci.yml
name: CI Monorepo

on:
  pull_request:
    branches: [main]

jobs:
  lint-frontend:
    name: Lint Frontend
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
        with:
          working_directory: './frontend'
      - name: ESLint
        working-directory: ./frontend
        run: npx eslint . --max-warnings 0

  lint-backend:
    name: Lint Backend
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
        with:
          working_directory: './backend'
      - name: ESLint
        working-directory: ./backend
        run: npx eslint . --max-warnings 0

  test-frontend:
    name: Tests Frontend
    needs: lint-frontend
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
        with:
          working_directory: './frontend'
      - name: Tests
        working-directory: ./frontend
        run: npm test

  test-backend:
    name: Tests Backend
    needs: lint-backend
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: ./.github/actions/setup-projet
        with:
          working_directory: './backend'
      - name: Tests
        working-directory: ./backend
        run: npm test
```

**Points importants :**

1. Les deux jobs de lint n'ont pas de `needs`, ils démarrent donc
   en parallèle. C'est un gain de temps significatif.

2. Chaque job de test dépend uniquement du lint de son propre
   sous-projet. Si le lint du backend échoue, les tests du
   frontend ne sont pas bloqués.

3. L'action `setup-projet` est réutilisée quatre fois avec des
   répertoires différents. Sans elle, les steps de setup
   seraient dupliqués dans chaque job.

## Exercice final

Vous êtes développeur dans une startup qui gère un monorepo
contenant trois services : `api`, `web` et `worker`. Chaque
service a son propre `package.json` et ses propres tests.

Créez une action composite `check-service` qui accepte les
inputs suivants :

- `service_name` (requis) : nom du service (`api`, `web` ou
  `worker`)
- `node_version` (défaut : `'20'`)
- `run_tests` (défaut : `'true'`) : si `'false'`, l'action
  ne lance que le lint, pas les tests

L'action doit :

1. Valider que `service_name` fait partie des valeurs autorisées
   (`api`, `web`, `worker`), sinon échouer avec un message clair
2. Configurer Node.js et le cache pour le bon répertoire
3. Installer les dépendances
4. Lancer le lint
5. Si `run_tests` vaut `'true'`, lancer les tests
6. Exposer deux outputs : `lint_passed` et `tests_passed`

Ensuite, écrivez un workflow `ci.yml` qui utilise une stratégie
`matrix` pour appeler cette action sur les trois services en
parallèle.

### Correction exercice final {collapsible="true"}

Le fichier `action.yml` :

```yaml
# .github/actions/check-service/action.yml
name: 'Vérification de service'
description: >-
  Lint et tests d un service du monorepo.

inputs:
  service_name:
    description: 'Nom du service (api, web, worker)'
    required: true
  node_version:
    description: 'Version de Node.js'
    required: false
    default: '20'
  run_tests:
    description: 'Lancer les tests (true/false)'
    required: false
    default: 'true'

outputs:
  lint_passed:
    description: 'Le lint est passé'
    value: ${{ steps.lint.outputs.passed }}
  tests_passed:
    description: 'Les tests sont passés'
    value: ${{ steps.tests.outputs.passed }}

runs:
  using: 'composite'
  steps:
    - name: Valider le nom du service
      shell: bash
      run: |
        VALID="api web worker"
        SVC="${{ inputs.service_name }}"
        if [[ ! " $VALID " =~ " $SVC " ]]; then
          echo "::error::Service inconnu : $SVC"
          echo "Services valides : $VALID"
          exit 1
        fi

    - name: Installer Node.js
      uses: actions/setup-node@v6
      with:
        node-version: ${{ inputs.node_version }}

    - name: Restaurer le cache
      id: cache
      uses: actions/cache@v5
      with:
        path: ~/.npm
        key: >-
          deps-${{ runner.os }}-
          ${{ inputs.service_name }}-
          ${{ hashFiles(
            format('{0}/package-lock.json',
            inputs.service_name)
          ) }}
        restore-keys: npm-${{ runner.os }}-

    - name: Installer les dépendances
      shell: bash
      working-directory: >-
        ${{ inputs.service_name }}
      run: npm ci

    - name: Lancer le lint
      id: lint
      shell: bash
      working-directory: >-
        ${{ inputs.service_name }}
      run: |
        npx eslint . --max-warnings 0
        echo "passed=true" >> "$GITHUB_OUTPUT"

    - name: Lancer les tests
      id: tests
      if: inputs.run_tests == 'true'
      shell: bash
      working-directory: >-
        ${{ inputs.service_name }}
      run: |
        npm test
        echo "passed=true" >> "$GITHUB_OUTPUT"
```

Et le workflow avec matrice :

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  check:
    name: Check ${{ matrix.service }}
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [api, web, worker]
      fail-fast: false
    steps:
      - uses: actions/checkout@v6

      - name: Vérifier le service
        id: check
        uses: ./.github/actions/check-service
        with:
          service_name: ${{ matrix.service }}
          node_version: '20'

      - name: Résumé
        run: |
          echo "## ${{ matrix.service }}" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Lint : \
            ${{ steps.check.outputs.lint_passed }}" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Tests : \
            ${{ steps.check.outputs.tests_passed }}" \
            >> "$GITHUB_STEP_SUMMARY"
```

**Points clés de la correction :**

1. La validation du `service_name` est le premier step. Si un
   nom invalide est fourni, l'action échoue immédiatement avec
   un message explicite grâce à `::error::`.

2. La clé de cache inclut le nom du service pour éviter les
   collisions entre `api/node_modules` et `web/node_modules`.

3. `fail-fast: false` dans la matrice garantit que si le service
   `api` échoue, les vérifications de `web` et `worker`
   continuent. Cela donne une vue complète de l'état du projet.

4. Le step de résumé utilise `GITHUB_STEP_SUMMARY` pour produire
   un rapport lisible directement dans l'interface GitHub,
   sans avoir à fouiller les logs.

## Conclusion de la partie

Les actions composites sont l'outil de factorisation le plus
accessible dans GitHub Actions. Elles ne demandent aucune
connaissance en programmation au-delà du YAML que vous maîtrisez
déjà. Vous avez appris à structurer une action avec ses inputs,
outputs et steps, à gérer le cache et les répertoires de travail,
et à valider les entrées pour rendre vos actions robustes.

Dans la partie suivante, vous découvrirez les actions JavaScript
et Docker, qui ouvrent la porte à des cas d'usage plus avancés :
appels API, logique conditionnelle complexe, et encapsulation
d'outils spécifiques dans des conteneurs.
