# Actions JavaScript et Docker

## Introduction

Les actions composites couvrent une grande partie des besoins
quotidiens. Mais que faire quand vous devez interroger une API
externe, manipuler des données JSON complexes, ou exécuter un
outil qui n'existe pas sur le runner ? Imaginez un artisan qui
dispose d'un établi standard (l'action composite) : il convient
pour assembler des pièces existantes, mais pour usiner une pièce
sur mesure, il faut une machine-outil (l'action JavaScript), et
pour travailler un matériau exotique, il faut un atelier
spécialisé (l'action Docker).

Ce sont ces deux types d'actions avancées que nous allons explorer.
L'action JavaScript vous donne accès à la puissance de Node.js
directement dans votre workflow, tandis que l'action Docker
encapsule un environnement complet et reproductible. Savoir
choisir entre ces trois types d'actions est une compétence clé
pour construire des pipelines maintenables.

## Les trois types d'actions en perspective

Avant de plonger dans chaque type, avez-vous remarqué que le
choix du type d'action ressemble beaucoup au choix d'un moyen de
transport ? Pour un court trajet en ville, le vélo (action
composite) suffit largement. Pour un voyage interurbain, la
voiture (action JavaScript) offre plus de confort et de
flexibilité. Et pour transporter du matériel spécialisé, le
camion (action Docker) est indispensable malgré sa lourdeur.

Chaque type a ses forces et ses limites. Voici un tableau
comparatif pour guider votre choix :

| Critère     | Composite          | JavaScript   | Docker        |
|-------------|--------------------|--------------|---------------|
| Complexité  | Faible             | Moyenne      | Élevée        |
| Langage     | YAML seul          | Node.js      | Tout langage  |
| Démarrage   | Instantané         | Rapide       | Lent (build)  |
| Dépendances | Actions existantes | npm          | Illimitées    |
| Cas d'usage | Factorisation      | Logique, API | Outils isolés |

```mermaid
flowchart LR
    A["Besoin identifié"] --> B{"Assemblage de<br/>steps existants ?"}
    B -->|" Oui "| C["Action composite"]
    B -->|" Non "| D{"Logique<br/>programmatique ?"}
    D -->|" Oui "| E["Action JavaScript"]
    D -->|" Non "| F{"Outil ou<br/>environnement<br/>spécifique ?"}
    F -->|" Oui "| G["Action Docker"]
```

La règle d'or : commencez toujours par une action composite.
Passez à JavaScript uniquement si le YAML ne suffit plus. Et
réservez Docker aux cas où l'environnement d'exécution lui-même
doit être contrôlé.

### Exercice 1

Pour chacun des scénarios suivants, indiquez quel type d'action
vous choisiriez et justifiez brièvement votre réponse :

1. Installer Node.js, restaurer le cache et lancer le lint
2. Poster un commentaire sur une pull request avec un résumé
   des résultats de tests formaté en Markdown
3. Exécuter un outil d'analyse statique qui n'est disponible
   que sous forme de binaire compilé pour Linux
4. Vérifier que le message de commit respecte la convention
   Conventional Commits

#### Correction exercice 1 {collapsible="true"}

1. **Action composite.** Il s'agit d'assembler des steps
   existants (`actions/setup-node`, `actions/cache`, `run`).
   Aucune logique programmatique n'est nécessaire.

2. **Action JavaScript.** Poster un commentaire sur une PR
   nécessite d'appeler l'API GitHub, de construire un corps
   Markdown dynamique, et potentiellement de gérer le cas où un
   commentaire existant doit être mis à jour. Le toolkit
   `@actions/github` rend cela simple en JavaScript.

3. **Action Docker.** Le binaire n'est pas installé sur le
   runner GitHub. Un Dockerfile permet de partir d'une image
   qui contient ce binaire ou de le compiler à partir des
   sources. L'environnement est ainsi garanti et reproductible.

4. **Action JavaScript** (ou composite selon la complexité).
   Valider un format de message de commit demande du parsing
   de texte avec des expressions régulières ou une librairie
   dédiée. Si la validation est simple (regex), une action
   composite avec un script bash peut suffire. Si elle nécessite
   une librairie npm comme `@commitlint/cli`, une action
   JavaScript est plus appropriée.

## Créer une action JavaScript

Comment GitHub exécute-t-il du JavaScript dans un workflow ?
La réponse est élégante : GitHub fournit un toolkit officiel,
un ensemble de paquets npm qui permettent à votre code Node.js
d'interagir avec le workflow. Votre action reçoit les inputs,
peut écrire des outputs, afficher des messages dans les logs,
et même interagir avec l'API GitHub, le tout via des fonctions
simples.

Le toolkit comprend deux paquets principaux :

- `@actions/core` : lecture des inputs, écriture des outputs,
  logging, gestion des erreurs
- `@actions/github` : client Octokit préconfiguré pour interagir
  avec l'API GitHub

La structure d'une action JavaScript comprend trois fichiers :

```
.github/actions/mon-action-js/
  action.yml      # Descripteur de l'action
  index.js        # Code principal
  package.json    # Dépendances
```

Voici un exemple concret : une action qui vérifie si le titre
d'une `pull request` respecte la convention Conventional Commits.

Le descripteur `action.yml` :

```yaml
# .github/actions/check-pr-title/action.yml
name: 'Vérification du titre de PR'
description: >-
  Vérifie que le titre de la PR respecte
  la convention Conventional Commits.

inputs:
  allowed_types:
    description: >-
      Types autorisés, séparés par des virgules
    required: false
    default: >-
      feat,fix,docs,style,refactor,test,chore

outputs:
  valid:
    description: 'true si le titre est valide'
  type:
    description: 'Le type extrait du titre'

runs:
  using: 'node20'
  main: 'index.js'
```

Notez le `using: 'node20'` qui indique à GitHub d'exécuter
le fichier `index.js` avec Node.js 20.

Le fichier `index.js` :

```javascript
const core = require('@actions/core');
const github = require('@actions/github');

async function run() {
    try {
        // Lire les inputs
        const allowedTypes = core
            .getInput('allowed_types')
            .split(',')
            .map(t => t.trim());

        // Récupérer le contexte de la PR
        const pr = github.context.payload.pull_request;
        if (!pr) {
            core.setFailed(
                'Cette action doit être utilisée '
                + 'sur une pull_request.'
            );
            return;
        }

        const title = pr.title;
        core.info(`Titre de la PR : ${title}`);

        // Vérifier le format
        const regex = /^(\w+)(\(.+\))?!?: .+$/;
        const match = title.match(regex);

        if (!match) {
            core.setFailed(
                `Le titre "${title}" ne respecte pas `
                + 'le format Conventional Commits. '
                + 'Format attendu : type(scope): desc'
            );
            return;
        }

        const type = match[1];
        core.info(`Type détecté : ${type}`);

        // Vérifier le type
        if (!allowedTypes.includes(type)) {
            core.setFailed(
                `Type "${type}" non autorisé. `
                + `Types valides : ${allowedTypes}`
            );
            return;
        }

        // Succès
        core.setOutput('valid', 'true');
        core.setOutput('type', type);
        core.info('Titre de PR valide.');

    } catch (error) {
        core.setFailed(error.message);
    }
}

run();
```

Le `package.json` :

```json
{
  "name": "check-pr-title",
  "version": "1.0.0",
  "private": true,
  "main": "index.js",
  "dependencies": {
    "@actions/core": "^1.10.0",
    "@actions/github": "^6.0.0"
  }
}
```

Plusieurs détails méritent votre attention. La fonction
`core.getInput()` lit la valeur d'un input déclaré dans
`action.yml`. La fonction `core.setFailed()` marque le step
comme échoué et affiche un message d'erreur. Et
`github.context.payload` donne accès aux données de l'événement
déclencheur, ici la `pull request`.

<warning title="Un point important">

Contrairement à un projet classique, `GitHub Actions` n'exécute pas `npm install` avant de lancer votre action. Le code doit
donc être autonome dès le checkout. Deux approches sont possibles : soit vous commitez le dossier `node_modules`
directement dans le dépôt, soit vous compilez tout le code et ses dépendances en un seul fichier avec un outil comme
ncc. Sans l'une de ces deux solutions, l'action échouera avec des erreurs de modules introuvables.
</warning>

```bash
# Installer ncc (facultatif)
npm install -g @vercel/ncc

# ou bien pour une utilisation locale
npm install --save-dev @vercel/ncc
```

```bash
# Compiler avec ncc (recommandé)
npx @vercel/ncc build index.js -o dist
```

Dans ce cas, `action.yml` pointe vers `dist/index.js` :

```yaml
runs:
  using: 'node20'
  main: 'dist/index.js'
```

```mermaid
sequenceDiagram
    participant W as Workflow
    participant GH as GitHub
    participant A as Action JS
    participant API as API GitHub
    W ->> GH: Événement pull_request
    GH ->> A: Exécute index.js<br/>avec inputs
    A ->> A: core.getInput()
    A ->> A: Analyse du titre PR
    alt Titre valide
        A ->> A: core.setOutput('valid','true')
        A -->> W: Step réussi
    else Titre invalide
        A ->> A: core.setFailed(message)
        A -->> W: Step échoué
    end
```

**Aborescence de stockage des actions javascript** :

```
.github/
├── actions/
│   ├── mon-action/
│   │   ├── action.yml
│   │   ├── index.js
│   │   ├── package.json
│   │   └── dist/
│   │       └── index.js
│   └── mon-autre-action/
│       ├── action.yml
│       ├── index.js
│       ├── package.json
│       └── dist/
│           └── index.js
└── workflows/
    └── ci.yml
```

### Exemple pratique {id="exemple-pratique-action-js"}

Utilisons l'action `check-pr-title` dans un workflow :

```yaml
# .github/workflows/pr-checks.yml
name: Vérifications PR

on:
  pull_request:
    types: [ opened, edited, synchronize ]
    branches: [ main ]

jobs:
  check-title:
    name: Titre de la PR
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Vérifier le titre
        id: title-check
        uses: ./.github/actions/check-pr-title
        with:
          allowed_types: >-
            feat,fix,docs,refactor,test,chore

      - name: Afficher le type
        if: success()
        run: >-
          echo "Type détecté :
          ${{ steps.title-check.outputs.type }}"
```

Remarquez le déclencheur `types: [opened, edited, synchronize]`.
Le type `edited` est crucial ici : il permet de relancer la
vérification quand l'auteur corrige le titre de sa PR après un
premier échec.

### Exercice 2

Créez une action JavaScript `comment-summary` qui :

1. S'exécute sur un événement `pull_request`
2. Lit un input `message` contenant du texte Markdown
3. Poste un commentaire sur la PR avec ce message
4. Si un commentaire de cette action existe déjà (identifié par
   un marqueur HTML `<!-- action-summary -->`), le met à jour
   au lieu d'en créer un nouveau

Indication : utilisez `github.getOctokit()` pour obtenir un
client API, puis les endpoints `issues.listComments` et
`issues.createComment` ou `issues.updateComment`.

#### Correction exercice 2 {collapsible="true"}

Le fichier `action.yml` :

```yaml
# .github/actions/comment-summary/action.yml
name: 'Commentaire de résumé'
description: >-
  Poste ou met à jour un commentaire
  de résumé sur une PR.

inputs:
  message:
    description: 'Contenu Markdown du commentaire'
    required: true
  github_token:
    description: 'Token GitHub pour l API'
    required: true

runs:
  using: 'node20'
  main: 'index.js'
```

Le fichier `index.js` :

```javascript
const core = require('@actions/core');
const github = require('@actions/github');

const MARKER = '<!-- action-summary -->';

async function run() {
    try {
        const message = core.getInput('message');
        const token = core.getInput('github_token');
        const octokit = github.getOctokit(token);

        const {owner, repo} = github.context.repo;
        const prNumber =
            github.context.payload.pull_request.number;

        const body = `${MARKER}\n${message}`;

        // Chercher un commentaire existant
        const {data: comments} =
            await octokit.rest.issues.listComments({
                owner,
                repo,
                issue_number: prNumber,
            });

        const existing = comments.find(
            c => c.body && c.body.includes(MARKER)
        );

        if (existing) {
            // Mettre à jour
            await octokit.rest.issues.updateComment({
                owner,
                repo,
                comment_id: existing.id,
                body,
            });
            core.info('Commentaire mis à jour.');
        } else {
            // Créer
            await octokit.rest.issues.createComment({
                owner,
                repo,
                issue_number: prNumber,
                body,
            });
            core.info('Commentaire créé.');
        }
    } catch (error) {
        core.setFailed(error.message);
    }
}

run();
```

**Points clés :**

1. Le marqueur HTML `<!-- action-summary -->` est invisible
   dans le rendu Markdown mais détectable dans le texte brut.
   C'est un pattern classique pour identifier les commentaires
   automatiques.

2. L'API GitHub traite les commentaires de PR via l'endpoint
   `issues` (une PR est techniquement une issue).

3. Le `github_token` est passé en input plutôt que lu
   directement depuis `secrets.GITHUB_TOKEN` car une action
   ne peut pas accéder aux secrets du workflow. C'est le
   workflow appelant qui lui transmet le token.

## Créer une action Docker

Quand faut-il recourir à une action Docker ? La question se pose
quand votre action nécessite un outil qui n'est pas disponible
sur les runners GitHub, ou quand vous avez besoin d'un
environnement parfaitement contrôlé et reproductible.

Prenons un exemple concret : vous souhaitez exécuter un outil
d'analyse de sécurité écrit en Python, avec des dépendances
système précises. Plutôt que d'installer tout cela via des
commandes `apt-get` et `pip` dans vos steps (fragile et lent),
vous encapsulez le tout dans une image Docker.

La structure d'une action Docker :

```
.github/
└── actions/
    └── security-check/
        ├── action.yml
        ├── Dockerfile
        └── entrypoint.sh
```

Le descripteur `action.yml` :

```yaml
# .github/actions/security-check/action.yml
name: 'Vérification de sécurité'
description: >-
  Analyse les dépendances du projet
  avec un outil dédié.

inputs:
  severity:
    description: >-
      Seuil de sévérité (low, medium, high,
      critical)
    required: false
    default: 'high'
  output_format:
    description: 'Format du rapport (json, table)'
    required: false
    default: 'table'

outputs:
  vulnerabilities_found:
    description: 'Nombre de vulnérabilités'
  report_path:
    description: 'Chemin du rapport généré'

runs:
  using: 'docker'
  image: 'Dockerfile'
  args:
    - ${{ inputs.severity }}
    - ${{ inputs.output_format }}
```

Le `Dockerfile` :

```docker
FROM python:3.12-slim

RUN pip install --no-cache-dir safety==3.2.0

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
```

Le script `entrypoint.sh` :

```bash
#!/bin/bash
set -euo pipefail

SEVERITY="$1"
FORMAT="$2"

echo "Analyse avec seuil : $SEVERITY"
echo "Format de sortie : $FORMAT"

# Exécuter l'analyse
safety check \
  --output "$FORMAT" \
  > /tmp/report.txt 2>&1 || true

# Compter les vulnérabilités
COUNT=$(grep -c "vulnerability" \
  /tmp/report.txt || echo "0")

# Écrire les outputs
echo "vulnerabilities_found=$COUNT" \
  >> "$GITHUB_OUTPUT"
echo "report_path=/tmp/report.txt" \
  >> "$GITHUB_OUTPUT"

# Afficher le rapport
cat /tmp/report.txt

# Échouer si des vulnérabilités sont trouvées
if [ "$COUNT" -gt "0" ]; then
  echo "::warning::$COUNT vulnérabilité(s)"
  if [ "$SEVERITY" = "critical" ] && \
     grep -q "critical" /tmp/report.txt; then
    echo "::error::Vulnérabilités critiques"
    exit 1
  fi
fi
```

<tip title="Un peu d'histoire">

La fin d'un `if` en bash est `fi`. Non, les développeurs du shell Bourne n'étaient pas francophones, 
ils ont simplement trouvé intéressant que la fermeture d'un bloc soit constitué de l'instruction inversée.
Dans le cas du `if`, c'est agréable, ça l'est moins pour `esac` qui ferme une instruction `case`.

</tip>

Plusieurs éléments distinguent l'action Docker des autres types.
Le `using: 'docker'` indique à GitHub de construire l'image à
partir du Dockerfile, puis d'exécuter le conteneur. Les inputs
sont transmis au conteneur via la directive `args` et reçus
comme arguments positionnels dans le script d'entrée (`$1`,
`$2`, etc.). Le script peut écrire dans `$GITHUB_OUTPUT` car
GitHub monte ce fichier dans le conteneur.

Le principal inconvénient est le temps de démarrage. À chaque
exécution, GitHub doit construire l'image Docker (sauf si elle
est mise en cache). Pour les images légères, cela ajoute 20 à
60 secondes. Pour les images lourdes, cela peut prendre
plusieurs minutes.

Une alternative est de référencer une image pré-construite
depuis un registre :

```yaml
runs:
  using: 'docker'
  image: 'docker://ghcr.io/mon-org/security-check:v1'
  args:
    - ${{ inputs.severity }}
```

Cette approche supprime le temps de build au prix d'une étape
de publication préalable de l'image.

```mermaid
flowchart TD
    A["GitHub détecte<br/>using: docker"] --> B{"Image locale<br/>ou distante ?"}
    B -->|" Dockerfile "| C["docker build<br/>(20-60s+)"]
    B -->|" docker://... "| D["docker pull<br/>(5-15s)"]
    C --> E["docker run<br/>avec args et env"]
    D --> E
    E --> F["Entrypoint reçoit<br/>les inputs en args"]
    F --> G["Script écrit dans<br/>GITHUB_OUTPUT"]
    G --> H["Outputs disponibles<br/>dans le workflow"]
```

### Exercice 3

Créez une action Docker `markdown-lint` qui :

1. Utilise une image basée sur `node:20-alpine`
2. Installe `markdownlint-cli` globalement
3. Accepte un input `config_path` (chemin vers un fichier de
   configuration `.markdownlint.json`, défaut : `.`)
4. Accepte un input `files` (pattern glob des fichiers à
   analyser, défaut : `'**/*.md'`)
5. Exécute le lint et échoue si des erreurs sont trouvées

Écrivez les trois fichiers : `action.yml`, `Dockerfile` et
`entrypoint.sh`.

#### Correction exercice 3 {collapsible="true"}

Le fichier `action.yml` :

```yaml
# .github/actions/markdown-lint/action.yml
name: 'Lint Markdown'
description: 'Vérifie la qualité des fichiers MD'

inputs:
  config_path:
    description: 'Chemin de la configuration'
    required: false
    default: '.'
  files:
    description: 'Pattern des fichiers à analyser'
    required: false
    default: '**/*.md'

runs:
  using: 'docker'
  image: 'Dockerfile'
  args:
    - ${{ inputs.config_path }}
    - ${{ inputs.files }}
```

Le `Dockerfile` :

```docker
FROM node:20-alpine

RUN npm install -g markdownlint-cli@0.41.0

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]
```

Le script `entrypoint.sh` :

```bash
#!/bin/sh
set -e

CONFIG_PATH="$1"
FILES="$2"

echo "Configuration : $CONFIG_PATH"
echo "Fichiers : $FILES"

# Construire la commande
CMD="markdownlint"

if [ -f "$CONFIG_PATH/.markdownlint.json" ]; then
  CMD="$CMD -c $CONFIG_PATH/.markdownlint.json"
fi

# Exécuter le lint
# shellcheck disable=SC2086
$CMD $FILES
```

**Points importants :**

1. L'image `node:20-alpine` est très légère (environ 180 Mo),
   ce qui réduit le temps de build.

2. La version de `markdownlint-cli` est épinglée (`0.41.0`)
   pour garantir la reproductibilité.

3. Le shebang utilise `/bin/sh` car Alpine n'inclut pas bash
   par défaut. Si vous avez besoin de bash, ajoutez
   `RUN apk add --no-cache bash` dans le Dockerfile.

4. Le `set -e` fait échouer le script dès qu'une commande
   retourne un code non nul. Si `markdownlint` trouve des
   erreurs, le script échoue et le step est marqué en échec.

## Bonnes pratiques pour les actions personnalisées

Quel que soit le type d'action que vous choisissez, certaines
règles s'appliquent universellement. Voici les pratiques qui
distinguent une action amateur d'une action professionnelle.

**Documenter systématiquement.** Chaque action doit avoir un
fichier README à côté de son `action.yml`. Ce README décrit
ce que fait l'action, ses inputs et outputs, et au moins un
exemple d'utilisation. Vos collègues (et votre futur vous) vous
remercieront.

**Tester avant de déployer.** Créez un workflow dédié au test
de votre action. Ce workflow l'appelle avec différentes
combinaisons d'inputs et vérifie que les outputs sont corrects.
C'est le même principe que les tests unitaires pour du code
applicatif.

**Versionner proprement.** Si votre action est partagée entre
plusieurs dépôts, publiez-la dans un dépôt dédié avec des tags
sémantiques. Les utilisateurs pourront alors l'appeler avec
`uses: mon-org/mon-action@v1` et bénéficier de mises à jour
rétrocompatibles.

**Gérer les erreurs avec élégance.** Ne laissez jamais une
action échouer silencieusement. Utilisez `core.setFailed()` en
JavaScript, `exit 1` dans les scripts shell, et les commandes
workflow `::error::` pour fournir des messages d'erreur
exploitables.

**Minimiser les permissions.** Si votre action n'a pas besoin
d'écrire dans le dépôt, ne demandez pas l'accès en écriture.
Documentez les permissions requises dans le README.

## Exercice final

Vous devez créer un petit écosystème de trois actions pour
un projet Node.js :

1. Une **action composite** `setup-node-project` qui installe
   Node.js, restaure le cache et installe les dépendances.
   Elle accepte `node_version` et `working_directory` en inputs.

2. Une **action JavaScript** `pr-size-label` qui :
    - Calcule le nombre de lignes ajoutées et supprimées dans
      la PR (via `github.context.payload.pull_request.additions`
      et `deletions`)
    - Ajoute un label de taille sur la PR : `size/S` (moins de
      50 lignes changées), `size/M` (50-200), `size/L` (200-500),
      ou `size/XL` (plus de 500)
    - Expose un output `size_label` avec le label attribué

3. Un **workflow** `pr-checks.yml` déclenché sur `pull_request`
   qui utilise ces deux actions : d'abord le setup, puis le
   lint, puis le label de taille.

Écrivez l'ensemble des fichiers nécessaires.

### Correction exercice final {collapsible="true"}

**Action composite `setup-node-project/action.yml`** :

```yaml
# .github/actions/setup-node-project/action.yml
name: 'Setup Node.js project'
description: 'Setup complet d un projet Node.js'

inputs:
  node_version:
    description: 'Version de Node.js'
    required: false
    default: '20'
  working_directory:
    description: 'Répertoire de travail'
    required: false
    default: '.'

outputs:
  cache_hit:
    description: 'Cache trouvé'
    value: ${{ steps.cache.outputs.cache-hit }}

runs:
  using: 'composite'
  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v6
      with:
        node-version: ${{ inputs.node_version }}

    - name: Cache npm
      id: cache
      uses: actions/cache@v5
      with:
        path: >-
          ${{ inputs.working_directory }}/
          node_modules
        key: >-
          deps-${{ runner.os }}-
          ${{ hashFiles(
            format('{0}/package-lock.json',
            inputs.working_directory)
          ) }}

    - name: Install
      if: >-
        steps.cache.outputs.cache-hit != 'true'
      shell: bash
      working-directory: >-
        ${{ inputs.working_directory }}
      run: npm ci
```

**Action JavaScript `pr-size-label/action.yml`** :

```yaml
# .github/actions/pr-size-label/action.yml
name: 'PR Size Label'
description: 'Ajoute un label de taille sur la PR'

inputs:
  github_token:
    description: 'Token GitHub'
    required: true

outputs:
  size_label:
    description: 'Label de taille attribué'

runs:
  using: 'node20'
  main: 'dist/index.js'
```

**Fichier `pr-size-label/index.js`** :

```javascript
const core = require('@actions/core');
const github = require('@actions/github');

function getLabel(additions, deletions) {
    const total = additions + deletions;
    if (total < 50) return 'size/S';
    if (total < 200) return 'size/M';
    if (total < 500) return 'size/L';
    return 'size/XL';
}

async function run() {
    try {
        const token = core.getInput('github_token');
        const octokit = github.getOctokit(token);
        const pr =
            github.context.payload.pull_request;

        if (!pr) {
            core.setFailed('Pas de PR détectée.');
            return;
        }

        const {additions, deletions} = pr;
        const label = getLabel(additions, deletions);
        const {owner, repo} = github.context.repo;

        core.info(
            `+${additions} -${deletions} = ${label}`
        );

        // Retirer les anciens labels de taille
        const sizeLabels = [
            'size/S', 'size/M',
            'size/L', 'size/XL'
        ];

        for (const old of sizeLabels) {
            try {
                await octokit.rest.issues.removeLabel({
                    owner,
                    repo,
                    issue_number: pr.number,
                    name: old,
                });
            } catch {
                // Le label n'existait pas
            }
        }

        // Ajouter le nouveau label
        await octokit.rest.issues.addLabels({
            owner,
            repo,
            issue_number: pr.number,
            labels: [label],
        });

        core.setOutput('size_label', label);
        core.info(`Label ${label} attribué.`);

    } catch (error) {
        core.setFailed(error.message);
    }
}

run();
```

**Workflow `pr-checks.yml`** :

```yaml
# .github/workflows/pr-checks.yml
name: Vérifications PR

on:
  pull_request:
    types: [ opened, synchronize ]
    branches: [ main ]

permissions:
  contents: read
  pull-requests: write

jobs:
  checks:
    name: Lint et labels
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Setup du projet
        uses: >-
          ./.github/actions/setup-node-project

      - name: Lint
        run: npx eslint . --max-warnings 0

      - name: Label de taille
        uses: ./.github/actions/pr-size-label
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

**Points clés de la correction :**

1. La permission `pull-requests: write` est nécessaire au
   niveau du job pour que l'action puisse ajouter des labels.
   C'est un bon exemple du principe du moindre privilège :
   on ne demande que ce dont on a besoin.

2. L'action JavaScript retire les anciens labels de taille
   avant d'en ajouter un nouveau. Sans cette étape, une PR
   pourrait accumuler plusieurs labels de taille au fil des
   modifications.

3. Le `try/catch` autour de `removeLabel` est intentionnel :
   si le label n'existe pas sur la PR, l'API renvoie une
   erreur 404 qu'on ignore silencieusement.

4. Le workflow combine les deux types d'actions (composite et
   JavaScript) de façon fluide. L'ordre est logique : d'abord
   le setup, puis le lint (qui nécessite les dépendances), puis
   le label de taille (indépendant du lint mais dans le même
   job pour simplifier).

## Conclusion de la partie

Vous maîtrisez désormais les trois types d'actions personnalisées
proposées par GitHub Actions. Les actions composites pour
factoriser du YAML, les actions JavaScript pour la logique
programmatique et les interactions avec l'API GitHub, et les
actions Docker pour encapsuler des environnements spécifiques.

Le choix entre ces types n'est pas une question de préférence
mais de besoin. Commencez toujours par le type le plus simple
qui répond à votre problème, et ne montez en complexité que
lorsque c'est justifié. Une action composite qui fait le travail
sera toujours préférable à une action Docker sophistiquée mais
lente à démarrer.
