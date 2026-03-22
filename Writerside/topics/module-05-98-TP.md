# TP : Construire une bibliothèque d'actions pour un projet e-commerce

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe technique de **ShopFlow**, une
startup qui développe une plateforme e-commerce en Node.js. Le
projet est un monorepo contenant trois services : `api` (le
backend Express), `web` (le frontend React) et `mailer` (un
service d'envoi d'emails).

L'équipe utilise GitHub Actions pour sa CI/CD, mais les workflows
actuels sont devenus difficiles à maintenir. Chaque workflow
duplique les mêmes blocs de setup, et les conventions d'équipe
(nommage des branches, format des messages de commit, taille des
PRs) ne sont pas vérifiées automatiquement.

Votre mission : créer une bibliothèque d'actions personnalisées
qui factorisent les tâches répétitives et automatisent les
vérifications d'équipe.

### Objectifs du TP

- Créer une action composite de setup adaptée au monorepo
- Créer une action JavaScript de vérification des PRs
- Intégrer ces actions dans un workflow cohérent
- Documenter chaque action avec un README

### Durée estimée

2 heures

### Prérequis techniques

- Un compte GitHub avec un dépôt de test
- Node.js 20 installé localement
- Connaissances des modules précédents (workflows, syntaxe YAML,
  partage de données)
- Bases de JavaScript (variables, fonctions, async/await)

## Étape 1 : Préparer le dépôt

### 1.1 Créer la structure du monorepo

Créez un nouveau dépôt GitHub nommé `shopflow-actions-tp` et
initialisez-le avec la structure suivante :

```
shopflow-actions-tp/
  api/
    package.json
    src/
      index.js
  web/
    package.json
    src/
      App.js
  mailer/
    package.json
    src/
      index.js
  .github/
    actions/
    workflows/
```

Pour chaque service, créez un `package.json` minimal avec un
script `lint` et un script `test`. Vous pouvez utiliser des
commandes simples comme `echo "lint ok"` et `echo "tests ok"`
pour simuler les vrais outils.

Exemple de `package.json` pour le service `api` :

```json
{
  "name": "shopflow-api",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "lint": "echo 'Lint API OK'",
    "test": "echo 'Tests API OK'"
  }
}
```

### 1.2 Pousser la structure sur GitHub

Commitez et poussez cette structure sur la branche `main`.
Vérifiez que le dépôt est bien accessible sur GitHub.

## Étape 2 : Créer l'action composite de setup

### 2.1 Concevoir l'action `setup-service`

Créez le dossier `.github/actions/setup-service/` contenant un
fichier `action.yml`. Cette action doit :

- Accepter un input `service_name` (requis) correspondant au
  nom du dossier du service (`api`, `web` ou `mailer`)
- Accepter un input `node_version` (défaut : `'20'`)
- Valider que `service_name` correspond à un service existant
- Installer Node.js à la version demandée
- Restaurer le cache npm spécifique au service
- Installer les dépendances si le cache est absent
- Exposer un output `cache_hit` indiquant si le cache a été
  trouvé

### 2.2 Documenter l'action

Créez un fichier `README.md` dans le dossier de l'action avec :

- Une description de ce que fait l'action
- Le tableau des inputs (nom, description, requis, défaut)
- Le tableau des outputs
- Un exemple d'utilisation dans un workflow

### 2.3 Tester l'action

Créez un workflow temporaire `.github/workflows/test-action.yml`
déclenché sur `workflow_dispatch` qui appelle votre action pour
chacun des trois services. Poussez sur `main`, déclenchez
manuellement le workflow et vérifiez dans les logs que tout
fonctionne.

## Étape 3 : Créer l'action JavaScript de vérification PR

### 3.1 Concevoir l'action `pr-checks`

Créez le dossier `.github/actions/pr-checks/` et développez
une action JavaScript qui effectue trois vérifications sur une
pull request :

1. **Format du titre** : le titre doit commencer par un type
   Conventional Commits (`feat`, `fix`, `docs`, `refactor`,
   `test`, `chore`) suivi de `:` et d'un espace. Exemples
   valides : `feat: add cart page`, `fix: resolve payment bug`.

2. **Taille de la PR** : calculez le nombre total de lignes
   modifiées (additions + deletions). Ajoutez un label :
   `size/S` (moins de 50), `size/M` (50-200), `size/L`
   (200-500), `size/XL` (plus de 500).

3. **Description non vide** : vérifiez que le corps (body) de
   la PR contient au moins 10 caractères. Si ce n'est pas le
   cas, postez un commentaire rappelant à l'auteur de décrire
   ses changements.

L'action doit exposer les outputs suivants : `title_valid`,
`size_label` et `description_valid`.

### 3.2 Compiler et commiter

Utilisez `@vercel/ncc` pour compiler votre action en un seul
fichier `dist/index.js`. Commitez le dossier `dist/` avec le
reste de l'action.

### 3.3 Documenter l'action

Comme pour l'étape 2, rédigez un README complet pour cette
action.

## Étape 4 : Assembler le workflow final

### 4.1 Créer le workflow `ci.yml`

Créez le workflow `.github/workflows/ci.yml` déclenché sur
`pull_request` vers `main`. Ce workflow doit :

1. Exécuter le job `pr-checks` qui utilise l'action `pr-checks`
2. Exécuter en parallèle les jobs de lint pour chaque service
   (en utilisant une matrice et l'action `setup-service`)
3. Exécuter en parallèle les jobs de test pour chaque service,
   après le lint correspondant

Le graphe de dépendances attendu :

```mermaid
flowchart TD
    PR["pr-checks"] --> END["Fin"]
    LA["lint api"] --> TA["test api"]
    LW["lint web"] --> TW["test web"]
    LM["lint mailer"] --> TM["test mailer"]
    TA --> END
    TW --> END
    TM --> END
```

### 4.2 Tester le workflow complet

Créez une branche `feature/test-actions`, faites une
modification quelconque, et ouvrez une pull request vers `main`.
Observez l'exécution du workflow dans l'onglet Actions :

- Les vérifications de PR passent-elles ?
- Le lint s'exécute-t-il bien pour les trois services ?
- Les tests se lancent-ils après le lint ?

Testez également les cas d'erreur :

- Créez une PR avec un titre invalide (par exemple `update stuff`)
- Créez une PR sans description

### 4.3 Itérer et corriger

Corrigez les éventuels problèmes rencontrés. Vérifiez que les
labels de taille apparaissent sur la PR et que les commentaires
automatiques sont postés quand nécessaire.

## Correction du TP {collapsible="true"}

### Action composite `setup-service`

```yaml
# .github/actions/setup-service/action.yml
name: 'Setup Service ShopFlow'
description: >-
  Configure Node.js, le cache npm et les
  dépendances pour un service du monorepo.

inputs:
  service_name:
    description: 'Nom du service (api, web, mailer)'
    required: true
  node_version:
    description: 'Version de Node.js'
    required: false
    default: '20'

outputs:
  cache_hit:
    description: 'true si le cache a été trouvé'
    value: ${{ steps.cache.outputs.cache-hit }}

runs:
  using: 'composite'
  steps:
    - name: Valider le service
      shell: bash
      run: |
        VALID="api web mailer"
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
        path: >-
          ${{ inputs.service_name }}/node_modules
        key: >-
          deps-${{ runner.os }}-
          ${{ inputs.service_name }}-
          ${{ hashFiles(
            format('{0}/package-lock.json',
            inputs.service_name)
          ) }}
        restore-keys: >-
          deps-${{ runner.os }}-
          ${{ inputs.service_name }}-

    - name: Installer les dépendances
      if: >-
        steps.cache.outputs.cache-hit != 'true'
      shell: bash
      working-directory: >-
        ${{ inputs.service_name }}
      run: npm install
```

### Action JavaScript `pr-checks`

Fichier `action.yml` :

```yaml
# .github/actions/pr-checks/action.yml
name: 'Vérifications PR ShopFlow'
description: >-
  Vérifie le titre, la taille et la
  description d une PR.

inputs:
  github_token:
    description: 'Token GitHub'
    required: true

outputs:
  title_valid:
    description: 'Titre conforme'
  size_label:
    description: 'Label de taille attribué'
  description_valid:
    description: 'Description présente'

runs:
  using: 'node20'
  main: 'dist/index.js'
```

Fichier `index.js` :

```javascript
const core = require('@actions/core');
const github = require('@actions/github');

const MARKER = '<!-- shopflow-pr-check -->';

const TYPES = [
  'feat', 'fix', 'docs',
  'refactor', 'test', 'chore'
];

function getSizeLabel(additions, deletions) {
  const total = additions + deletions;
  if (total < 50) return 'size/S';
  if (total < 200) return 'size/M';
  if (total < 500) return 'size/L';
  return 'size/XL';
}

function checkTitle(title) {
  const regex = new RegExp(
    `^(${TYPES.join('|')})(\\(.+\\))?!?: .+$`
  );
  return regex.test(title);
}

async function run() {
  try {
    const token = core.getInput('github_token');
    const octokit = github.getOctokit(token);
    const pr =
      github.context.payload.pull_request;

    if (!pr) {
      core.setFailed('Pas de pull request.');
      return;
    }

    const { owner, repo } = github.context.repo;
    const errors = [];

    // 1. Vérifier le titre
    const titleOk = checkTitle(pr.title);
    core.setOutput(
      'title_valid',
      titleOk.toString()
    );

    if (!titleOk) {
      errors.push(
        '**Titre** : ne respecte pas le format '
        + 'Conventional Commits. '
        + `Types autorisés : ${TYPES.join(', ')}`
      );
    }

    // 2. Label de taille
    const label = getSizeLabel(
      pr.additions, pr.deletions
    );
    core.setOutput('size_label', label);

    const sizeLabels = [
      'size/S', 'size/M',
      'size/L', 'size/XL'
    ];
    for (const old of sizeLabels) {
      try {
        await octokit.rest.issues.removeLabel({
          owner, repo,
          issue_number: pr.number,
          name: old,
        });
      } catch { /* label absent */ }
    }

    await octokit.rest.issues.addLabels({
      owner, repo,
      issue_number: pr.number,
      labels: [label],
    });

    // 3. Vérifier la description
    const body = pr.body || '';
    const descOk = body.trim().length >= 10;
    core.setOutput(
      'description_valid',
      descOk.toString()
    );

    if (!descOk) {
      errors.push(
        '**Description** : veuillez décrire '
        + 'vos changements (min. 10 caractères).'
      );
    }

    // Poster un commentaire si erreurs
    if (errors.length > 0) {
      const msg =
        `${MARKER}\n`
        + '## Vérifications PR\n\n'
        + errors
            .map(e => `- ${e}`)
            .join('\n');

      const { data: comments } =
        await octokit.rest.issues.listComments({
          owner, repo,
          issue_number: pr.number,
        });

      const existing = comments.find(
        c => c.body && c.body.includes(MARKER)
      );

      if (existing) {
        await octokit.rest.issues.updateComment({
          owner, repo,
          comment_id: existing.id,
          body: msg,
        });
      } else {
        await octokit.rest.issues.createComment({
          owner, repo,
          issue_number: pr.number,
          body: msg,
        });
      }

      core.setFailed(
        'Certaines vérifications ont échoué.'
      );
    } else {
      core.info('Toutes les vérifications OK.');
    }

  } catch (error) {
    core.setFailed(error.message);
  }
}

run();
```

### Workflow `ci.yml`

```yaml
# .github/workflows/ci.yml
name: CI ShopFlow

on:
  pull_request:
    types: [opened, edited, synchronize]
    branches: [main]

permissions:
  contents: read
  pull-requests: write

jobs:
  pr-checks:
    name: Vérifications PR
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Vérifier la PR
        uses: ./.github/actions/pr-checks
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}

  lint:
    name: Lint ${{ matrix.service }}
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [api, web, mailer]
      fail-fast: false
    steps:
      - uses: actions/checkout@v6

      - name: Setup
        uses: ./.github/actions/setup-service
        with:
          service_name: ${{ matrix.service }}

      - name: Lint
        working-directory: ${{ matrix.service }}
        run: npm run lint

  test:
    name: Test ${{ matrix.service }}
    needs: lint
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [api, web, mailer]
      fail-fast: false
    steps:
      - uses: actions/checkout@v6

      - name: Setup
        uses: ./.github/actions/setup-service
        with:
          service_name: ${{ matrix.service }}

      - name: Tests
        working-directory: ${{ matrix.service }}
        run: npm test
```

### Points importants de la correction

1. Le workflow utilise `types: [opened, edited, synchronize]`
   pour relancer les vérifications quand le titre ou la
   description de la PR sont modifiés.

2. Les jobs `lint` et `pr-checks` s'exécutent en parallèle car
   ils n'ont pas de dépendance `needs` entre eux. Cela accélère
   le feedback.

3. Le job `test` utilise `needs: lint` sans qualifier de service
   spécifique. Cela signifie que **tous** les jobs de lint
   doivent réussir avant que les tests démarrent. Pour une
   indépendance totale par service, il faudrait sortir de la
   matrice et définir des jobs nommés individuellement.

4. L'action `pr-checks` met à jour son commentaire au lieu
   d'en créer un nouveau à chaque push. Cela évite de polluer
   la conversation de la PR.

5. Les README des actions ne sont pas inclus dans cette
   correction, mais sont essentiels en contexte professionnel.
   Documentez au minimum : la description, les inputs/outputs
   sous forme de tableau, et un exemple de `uses:`.
