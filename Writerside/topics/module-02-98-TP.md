# TP : Votre premier pipeline GitHub Actions

## Introduction

### Contexte du TP

Vous êtes développeur junior dans une agence web. Votre tech lead
vous confie un projet Node.js existant qui n'a aucune intégration
continue. Le projet est une API REST simple qui gère une liste de
tâches (todo list). Le code source est hébergé sur GitHub, les
tests unitaires sont écrits et fonctionnent en local, mais personne
ne les lance systématiquement avant de merger du code.

Votre mission : mettre en place un premier pipeline CI avec GitHub
Actions pour que les tests soient automatiquement lancés à chaque
push et à chaque pull request.

### Objectifs du TP

1. Créer un dépôt GitHub et y configurer un workflow fonctionnel
2. Observer l'exécution du workflow dans l'interface GitHub Actions
3. Diagnostiquer et corriger une erreur de pipeline
4. Enrichir progressivement le workflow en suivant la démarche
   itérative

### Durée estimée

2 heures

### Prérequis techniques

- Un compte GitHub actif
- Git installé sur votre machine
- Node.js 20 installé localement (pour tester avant de pousser)
- Un éditeur de code avec support YAML (VS Code recommandé)

## Étape 1 : Préparer le projet

### 1.1 Créer le dépôt GitHub

Rendez-vous sur GitHub et créez un nouveau dépôt public nommé
`tp-github-actions`. Initialisez-le avec un README.

Clonez le dépôt en local :

```bash
git clone https://github.com/VOTRE-NOM/tp-github-actions
cd tp-github-actions
```

### 1.2 Initialiser le projet Node.js

Créez le projet avec la structure suivante :

```bash
npm init -y
npm install express
npm install --save-dev jest eslint prettier
```

Créez le fichier `src/calculator.js` :

```javascript
// Fonctions utilitaires de calcul
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

function multiply(a, b) {
  return a * b;
}

function divide(a, b) {
  if (b === 0) {
    throw new Error("Division by zero");
  }
  return a / b;
}

module.exports = {
  add,
  subtract,
  multiply,
  divide,
};
```

Créez le fichier `tests/calculator.test.js` :

```javascript
const {
  add,
  subtract,
  multiply,
  divide,
} = require("../src/calculator");

describe("Calculator", () => {
  test("adds two numbers", () => {
    expect(add(2, 3)).toBe(5);
  });

  test("subtracts two numbers", () => {
    expect(subtract(5, 3)).toBe(2);
  });

  test("multiplies two numbers", () => {
    expect(multiply(4, 3)).toBe(12);
  });

  test("divides two numbers", () => {
    expect(divide(10, 2)).toBe(5);
  });

  test("throws on division by zero", () => {
    expect(() => divide(10, 0)).toThrow(
      "Division by zero"
    );
  });
});
```

Ajoutez les scripts dans `package.json` :

```json
{
  "scripts": {
    "test": "jest",
    "lint": "eslint .",
    "format:check": "prettier --check ."
  }
}
```

Créez un fichier `.eslintrc.json` minimal :

```json
{
  "env": {
    "node": true,
    "jest": true,
    "es2021": true
  },
  "extends": "eslint:recommended"
}
```

Créez un fichier `.prettierrc` :

```json
{
  "semi": true,
  "singleQuote": false,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

### 1.3 Vérifier en local

Avant de configurer la CI, vérifiez que tout fonctionne
localement :

```bash
npm test
npm run lint
npm run format:check
```

Les cinq tests doivent passer. Corrigez les éventuels problèmes
avant de continuer.

Poussez le projet sur GitHub :

```bash
git add .
git commit -m "feat: initialiser le projet todo API"
git push origin main
```

## Étape 2 : Créer le premier workflow

### 2.1 Commencer par le minimum vital

En suivant la démarche itérative, créez d'abord un workflow qui
ne fait qu'afficher un message.

Créez le fichier `.github/workflows/ci.yml` :

```yaml
name: CI

on: push

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Vérifier le runner
        run: echo "Le runner fonctionne !"
```

Poussez et vérifiez dans l'onglet Actions que le workflow
s'exécute avec succès.

### 2.2 Ajouter le checkout et l'installation

Une fois le premier run validé, enrichissez le workflow :

```yaml
name: CI

on: push

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer le code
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

Poussez et vérifiez que les 5 tests passent dans les logs.

### 2.3 Ajouter le lint et le formatage

Complétez le pipeline avec les vérifications de qualité :

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  quality:
    name: Qualité du code
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer le code
        uses: actions/checkout@v6

      - name: Installer Node.js
        uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Installer les dépendances
        run: npm ci

      - name: Vérifier le style (ESLint)
        run: npm run lint

      - name: Vérifier le formatage (Prettier)
        run: npm run format:check

      - name: Lancer les tests
        run: npm test
```

Remarquez les changements :

- Le déclencheur cible maintenant `main` spécifiquement
- Les pull requests sont aussi couvertes
- Le job a un `name` descriptif
- Le lint et le formatage passent avant les tests

Poussez sur `main` et vérifiez l'exécution complète.

## Étape 3 : Provoquer et diagnostiquer une erreur

### 3.1 Introduire un bug volontaire

Créez une nouvelle branche :

```bash
git checkout -b feature/bug-volontaire
```

Modifiez `src/calculator.js` en introduisant un bug dans la
fonction `add` :

```javascript
function add(a, b) {
  return a - b;  // Bug volontaire : - au lieu de +
}
```

Poussez la branche et ouvrez une pull request vers `main` :

```bash
git add .
git commit -m "feat: modifier la calculatrice"
git push origin feature/bug-volontaire
```

### 3.2 Observer l'échec dans l'interface

Rendez-vous sur votre pull request. Le workflow CI va se déclencher
automatiquement. Observez :

1. Le statut de la PR affiche un indicateur rouge
2. L'onglet Actions montre l'exécution en échec
3. Cliquez sur le détail du job pour identifier quel step échoue
4. Lisez les logs du step "Lancer les tests" pour trouver
   l'assertion en erreur

Notez le message d'erreur exact et le test qui échoue.

### 3.3 Corriger et relancer

Corrigez le bug dans `src/calculator.js` (remettez `+` à la place
de `-`), poussez la correction :

```bash
git add .
git commit -m "fix: corriger la fonction add"
git push origin feature/bug-volontaire
```

Observez que le workflow se relance automatiquement sur la PR.
Cette fois, tous les steps doivent être verts.

## Étape 4 : Enrichir le pipeline

### 4.1 Ajouter un résumé de job

Ajoutez un step qui écrit un résumé visible dans l'interface
GitHub :

```yaml
      - name: Résumé du pipeline
        if: always()
        run: |
          echo "## Résultats CI" >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "- Branche : ${{ github.ref_name }}" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "- Commit : ${{ github.sha }}" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "- Auteur : ${{ github.actor }}" \
            >> "$GITHUB_STEP_SUMMARY"
```

Le `if: always()` garantit que ce step s'exécute même si un step
précédent a échoué.

Poussez et vérifiez que le résumé apparaît dans la page de détail
de l'exécution.

### 4.2 Séparer en deux jobs

Pour aller plus loin, refactorisez le workflow en deux jobs :

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    name: Lint et formatage
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - run: npm ci

      - name: ESLint
        run: npm run lint

      - name: Prettier
        run: npm run format:check

  test:
    name: Tests unitaires
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - run: npm ci

      - name: Jest
        run: npm test
```

Poussez et observez dans l'interface que les deux jobs apparaissent
séparément avec une relation de dépendance visuelle.

## Correction du TP {collapsible="true"}

Ce TP est guidé pas à pas, la correction principale porte sur
les points de vérification à chaque étape.

**Étape 1 : vérifications attendues**

- `npm test` affiche 5 tests passants
- `npm run lint` ne retourne aucune erreur
- `npm run format:check` ne signale aucune différence
- Le projet est poussé sur GitHub avec tous les fichiers

**Étape 2 : vérifications dans l'interface**

- Le workflow "CI" apparaît dans l'onglet Actions
- Le premier run (echo) est vert
- Le deuxième run (avec tests) montre les 5 tests dans les logs
- Le troisième run (complet) montre lint + format + tests

**Étape 3 : diagnostic de l'erreur**

Le log du step "Lancer les tests" doit afficher quelque chose
comme :

```
FAIL  tests/calculator.test.js
  Calculator
    ✕ adds two numbers
    ✓ subtracts two numbers
    ✓ multiplies two numbers
    ✓ divides two numbers
    ✓ throws on division by zero

  ● Calculator > adds two numbers

    expect(received).toBe(expected)

    Expected: 5
    Received: -1

Test Suites: 1 failed, 1 total
Tests:       1 failed, 4 passed, 5 total
```

Le test `adds two numbers` échoue car `add(2, 3)` retourne
`-1` (2 - 3) au lieu de `5` (2 + 3). Le problème est dans
`src/calculator.js`, ligne où `+` a été remplacé par `-`.

**Étape 4 : workflow final avec deux jobs**

Le workflow complet doit afficher deux jobs dans l'interface :
"Lint et formatage" et "Tests unitaires", avec une flèche de
dépendance du premier vers le second.

Le résumé (`GITHUB_STEP_SUMMARY`) est visible en cliquant sur
un job puis en faisant défiler vers le bas de la page de détail
de l'exécution.

Points de vigilance :

- Les deux jobs installent Node.js et les dépendances
  séparément (c'est normal, chaque job a son propre runner)
- Le mot-clé `needs: lint` dans le job `test` crée la
  dépendance séquentielle
- Le déclencheur filtre sur la branche `main` pour le push
  et les pull requests
