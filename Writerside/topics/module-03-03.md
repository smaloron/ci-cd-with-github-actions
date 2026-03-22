# Configuration des steps

## Introduction

Si les jobs sont les postes de travail de votre
pipeline, les steps sont les gestes précis que chaque
poste exécute. Installer les dépendances, lancer le
linter, exécuter les tests, construire l'image Docker :
chaque action concrète est un step.

Pensez à une recette de cuisine. Le job "Préparer le
gâteau" contient plusieurs steps : préchauffer le four,
mélanger les ingrédients secs, battre les oeufs, etc.
Chaque step s'exécute dans l'ordre, et si l'un échoue
(le four ne s'allume pas), les suivants sont annulés
par défaut. Mais certains steps doivent s'exécuter
quoi qu'il arrive, comme le nettoyage du plan de
travail.

## Exécuter des commandes shell

La façon la plus directe d'écrire un step est
d'utiliser le mot-clé `run` pour exécuter une ou
plusieurs commandes shell. C'est l'équivalent de taper
des commandes dans un terminal.

### Commande simple

```yaml
steps:
  - name: Afficher un message
    run: echo "Hello, GitHub Actions !"
```

Le `name` est facultatif, mais fortement recommandé.
Sans lui, le step apparaît dans les logs avec le texte
de la commande, ce qui devient illisible dès que la
commande est longue.

### Commandes multiples

Pour exécuter plusieurs commandes dans un même step,
utilisez le pipe YAML (`|`) qui préserve les retours
à la ligne :

```yaml
steps:
  - name: Installer et tester
    run: |
      echo "Installation des dépendances"
      npm ci
      echo "Lancement des tests"
      npm test
```

Chaque ligne est exécutée séquentiellement. Si une
commande échoue (code de retour non nul), les
suivantes ne s'exécutent pas et le step est marqué
en échec.

#### Shell et mode strict

Par défaut, GitHub Actions utilise `bash` sur Linux
et macOS, et `pwsh` (PowerShell) sur Windows. Vous
pouvez spécifier explicitement le shell et activer
le mode strict :

```yaml
steps:
  - name: Mode strict Bash
    shell: bash
    run: |
      set -euo pipefail
      echo "Ce script échoue au premier"
      echo "problème, y compris les pipes"
```

Les options du mode strict :

<deflist>
<def title="set -e">
Arrête le script dès qu'une commande échoue.
</def>
<def title="set -u">
Traite les variables non définies comme des erreurs.
</def>
<def title="set -o pipefail">
Un pipe échoue si n'importe quelle commande du pipe
échoue (et pas seulement la dernière).
</def>
</deflist>

> **Bonne pratique** : utilisez `set -euo pipefail`
> dans vos scripts multilignes. Sans cela, une
> commande peut échouer silencieusement et le step
> continue comme si de rien n'était.
> {style="tip"}

### Répertoire de travail

Par défaut, les commandes s'exécutent à la racine
du workspace (là où `actions/checkout` a cloné le
dépôt). Pour travailler dans un sous-dossier, utilisez
`working-directory` :

```yaml
steps:
  - name: Build du frontend
    working-directory: ./frontend
    run: npm run build
```

C'est plus propre que de faire `cd frontend && npm
run build`, et surtout plus fiable : si le `cd` échoue
silencieusement, la commande suivante s'exécute au
mauvais endroit.

### Exemple pratique {id="exemple-pratique-shell"}

Un step complet qui installe les dépendances d'un
projet Node.js en mode strict, dans un sous-dossier :

```yaml
steps:
  - name: Checkout du code
    uses: actions/checkout@v6

  - name: Installer les dépendances backend
    shell: bash
    working-directory: ./backend
    run: |
      set -euo pipefail
      echo "Node $(node --version)"
      echo "npm $(npm --version)"
      npm ci --prefer-offline
      echo "Dépendances installées"
```

### Exercice 1

Écrivez un step qui exécute les commandes suivantes
dans le dossier `api/` en mode strict Bash :

1. Affiche la version de Python
2. Installe les dépendances depuis `requirements.txt`
3. Lance les tests avec `pytest`

#### Correction exercice 1 {collapsible="true"}

```yaml
steps:
  - name: Tests du backend Python
    shell: bash
    working-directory: ./api
    run: |
      set -euo pipefail
      python --version
      pip install -r requirements.txt
      pytest
```

**Pourquoi `set -euo pipefail` ici** : si
`pip install` échoue (paquet introuvable, problème
réseau), le script s'arrête immédiatement au lieu
de lancer `pytest` sur un environnement incomplet,
ce qui produirait des erreurs trompeuses.

## Utiliser des actions

Les commandes shell sont puissantes, mais pour les
tâches courantes, des actions prêtes à l'emploi
existent sur la Marketplace GitHub. Pourquoi
réinventer la roue ?

Avez-vous déjà installé une application sur votre
téléphone plutôt que de la coder vous-même ? Les
actions sont les "applications" de GitHub Actions :
quelqu'un a déjà résolu le problème, testé la
solution, et la met à disposition.

Le mot-clé `uses` permet d'utiliser une action. Il
existe trois sources possibles.

### Actions de la Marketplace

```yaml
steps:
  - name: Checkout du code
    uses: actions/checkout@v6
    with:
      fetch-depth: 0
```

La syntaxe est `owner/repo@version`. Le `with`
permet de passer des paramètres à l'action. Ici,
`fetch-depth: 0` demande à cloner tout l'historique
Git (par défaut, seul le dernier commit est cloné
pour gagner du temps).

Les actions officielles les plus utilisées :

<deflist>
<def title="actions/checkout@v6">
Clone le dépôt dans le workspace du runner.
Quasi obligatoire dans chaque job.
</def>
<def title="actions/setup-node@v6">
Installe une version spécifique de Node.js.
</def>
<def title="actions/cache@v5">
Met en cache des dossiers entre exécutions
(node_modules, .m2, pip cache...).
</def>
<def title="actions/upload-artifact@v4">
Sauvegarde des fichiers produits par le job pour
les partager avec d'autres jobs ou les télécharger.
</def>
<def title="actions/download-artifact@v4">
Récupère les fichiers sauvegardés par un autre job.
</def>
</deflist>

#### **Liste de toutes les actions disponibles**

[](https://github.com/marketplace?type=actions)

![CleanShot 2026-03-16 at 09.16.31@2x.png](CleanShot 2026-03-16 at 09.16.31@2x.png)

### Actions locales

Vous pouvez créer vos propres actions dans le même
dépôt. Elles sont référencées par leur chemin relatif :

```yaml
steps:
  - name: Setup personnalisé
    uses: ./.github/actions/mon-action
```

Nous verrons en détail la création d'actions
personnalisées dans le Module 5.

### Actions d'un autre dépôt

```yaml
steps:
  - name: Action depuis un autre dépôt
    uses: organisation/repo-actions@v1
    with:
      param1: valeur1
```

Utile pour les organisations qui centralisent leurs
actions dans un dépôt partagé.

Le dépôt organisation/repo-actions contient à sa racine (ou dans des sous-dossiers) un fichier action.yml qui décrit
l'action — ses inputs, ses outputs et ce qu'elle fait. C'est une action composite, une action Docker ou une action
JavaScript.

#### Exemple pratique {id="exemple-pratique-actions"}

Un dépôt d'actions partagées par l'ensemble de dépôts de l'organisation

```
shared-actions/
├── lint/
│   └── action.yml
├── deploy/
│   └── action.yml
└── notify-slack/
    └── action.yml
```

Et dans n'importe quel autre dépôt de l'organisation

```yaml
steps:
  - uses: mon-orga/shared-actions/lint@v1
  - uses: mon-orga/shared-actions/deploy@v1
    with:
      environment: staging
  - uses: mon-orga/shared-actions/notify-slack@v1
    with:
      channel: "#deploys"

```

`@v1` fait référence à un tag git (ou une branche, ou un SHA de commit) du dépôt partagé.

**Pourquoi faire ça**  
L'intérêt principal est la centralisation : si 20 dépôts de l'organisation ont besoin de linter le code ou de notifier
Slack de la même façon, la logique est codée une seule fois dans le dépôt partagé. Quand on corrige un bug ou
améliore l'action, tous les dépôts en profitent (en mettant à jour le tag référencé).

**La différence avec `workflow_call`**   
Ce sont deux approches complémentaires. Une action (fichier `action.yml`) est un step — une brique élémentaire qu'on
insère dans un job existant. Un workflow réutilisable (`workflow_call`) est un job entier avec son propre `runs-on`. 

En résumé : l'action est une étape, le workflow réutilisable est un job complet.

### Épingler les actions par SHA

Pour les workflows critiques, épinglez les actions
tierces par le hash complet du commit plutôt que par
un tag. Cela vous protège contre une modification
malveillante du tag.

```yaml
steps:
  # Tag (plus lisible, moins sûr)
  - uses: actions/checkout@v6

  # SHA complet (moins lisible, plus sûr)
  - uses: actions/checkout@a5ac7e51b41094c92402da3b24376905380afc29
```

> **Conseil de sécurité** : pour les actions
> officielles de GitHub (`actions/*`), le tag majeur
> est suffisant. Pour les actions tierces dans un
> pipeline de production, préférez le SHA.
> {style="tip"}

## Conditions sur les steps

Tout comme les jobs, les steps acceptent le mot-clé
`if` pour une exécution conditionnelle. C'est
indispensable pour les steps de nettoyage, de
notification ou de logique conditionnelle.

### Conditions basiques

```yaml
steps:
  - name: Seulement sur main
    if: github.ref == 'refs/heads/main'
    run: echo "Nous sommes sur main"

  - name: Seulement sur les PRs
    if: github.event_name == 'pull_request'
    run: echo "Ceci est une PR"

  - name: Si une variable est définie
    if: env.DEPLOY_KEY != ''
    run: echo "Clé de déploiement présente"
```

### Fonctions de statut

Les fonctions de statut sont particulièrement
puissantes sur les steps :

```yaml
steps:
  - name: Lancer les tests
    id: tests
    run: npm test

  - name: Toujours exécuté
    if: always()
    run: echo "Nettoyage du workspace"

  - name: Seulement si les tests échouent
    if: failure()
    run: echo "Les tests ont échoué !"

  - name: Seulement si les tests réussissent
    if: success()
    run: echo "Tous les tests passent"
```

```mermaid
flowchart TD
    A[Step: npm test] -->|Succès| B["if: success()"]
    A -->|Échec| C["if: failure()"]
    A -->|Succès ou échec| D["if: always()"]
    B --> E[Steps suivants normaux]
    C --> F[Notification d'erreur]
    D --> G[Nettoyage]
```

La différence clé entre `always()` et `failure()` :
`always()` s'exécute même si le workflow a été annulé,
`failure()` s'exécute uniquement en cas d'échec réel.

### Vérifier le résultat d'un step précis

Chaque step avec un `id` expose son statut via le
contexte `steps` :

```yaml
steps:
  - name: Tenter le build
    id: build
    run: npm run build
    continue-on-error: true

  - name: Build de secours
    if: steps.build.outcome == 'failure'
    run: npm run build:fallback
```

`continue-on-error: true` sur le premier step
empêche l'arrêt du job en cas d'échec, permettant
au step suivant de réagir.

### Exemple pratique {id="exemple-pratique-conditions"}

Un pattern courant : uploader le rapport de couverture
de tests même si les tests échouent (pour analyser
la couverture des tests qui passent) :

```yaml
steps:
  - name: Lancer les tests avec couverture
    id: tests
    run: npm test -- --coverage
    continue-on-error: true

  - name: Uploader la couverture
    if: always()
    uses: actions/upload-artifact@v4
    with:
      name: coverage-report
      path: coverage/

  - name: Échouer si les tests ont échoué
    if: steps.tests.outcome == 'failure'
    run: exit 1
```

Cette séquence garantit que le rapport de couverture
est toujours uploadé, tout en faisant échouer le
job si les tests ont échoué.

### Exercice 2

Écrivez une séquence de trois steps :

1. Un step `build` qui lance `npm run build`
2. Un step qui uploade le dossier `dist/` comme
   artefact, même si le build échoue
3. Un step de notification qui affiche "Build
   échoué !" uniquement en cas d'échec du build

#### Correction exercice 2 {collapsible="true"}

```yaml
steps:
  - name: Build de l'application
    id: build
    run: npm run build
    continue-on-error: true

  - name: Sauvegarder les artefacts
    if: always()
    uses: actions/upload-artifact@v4
    with:
      name: build-output
      path: dist/
      if-no-files-found: warn

  - name: Notification d'échec
    if: steps.build.outcome == 'failure'
    run: |
      echo "Build échoué !"
      exit 1
```

**Subtilités** :

- `continue-on-error: true` sur le build permet aux
  steps suivants de s'exécuter malgré l'échec.
- `if: always()` sur l'upload garantit la
  sauvegarde dans tous les cas.
- `if-no-files-found: warn` évite que l'upload
  échoue si le dossier `dist/` n'existe pas (en cas
  d'échec du build, il peut ne pas être créé).
- Le `exit 1` final fait échouer le job si le build
  a échoué, rétablissant le statut d'erreur.

## Exercice final

Écrivez la séquence complète de steps pour un job
de CI d'une application Node.js. Le job doit :

1. Cloner le code (avec tout l'historique Git)
2. Installer Node.js 20
3. Installer les dépendances avec `npm ci`
   (dans le dossier `app/`)
4. Lancer le linter ESLint (max 0 warning)
5. Lancer les tests avec couverture
6. Uploader le rapport de couverture comme artefact,
   même si les tests échouent
7. Ajouter un résumé Markdown au job indiquant le
   nombre de tests passés (simulez avec un message
   statique)

### Correction exercice final {collapsible="true"}

```yaml
steps:
  - name: Checkout du code
    uses: actions/checkout@v6
    with:
      fetch-depth: 0

  - name: Installer Node.js 20
    uses: actions/setup-node@v6
    with:
      node-version: '20'

  - name: Installer les dépendances
    working-directory: ./app
    run: npm ci

  - name: Linter ESLint
    working-directory: ./app
    run: npx eslint . --max-warnings 0

  - name: Tests avec couverture
    id: tests
    working-directory: ./app
    run: npm test -- --coverage
    continue-on-error: true

  - name: Sauvegarder la couverture
    if: always()
    uses: actions/upload-artifact@v4
    with:
      name: coverage-report
      path: app/coverage/
      retention-days: 5

  - name: Résumé du job
    if: always()
    run: |
      echo "## Résultats CI" \
        >> "$GITHUB_STEP_SUMMARY"
      echo "- Lint : OK" \
        >> "$GITHUB_STEP_SUMMARY"
      echo "- Tests : ${{ steps.tests.outcome }}" \
        >> "$GITHUB_STEP_SUMMARY"

  - name: Échouer si tests en erreur
    if: steps.tests.outcome == 'failure'
    run: exit 1
```

**Points notables** :

- `fetch-depth: 0` est utile si vous avez besoin
  de l'historique Git (versioning automatique,
  changelogs).
- `npm ci` est préférable à `npm install` en CI car
  il installe exactement les versions du
  `package-lock.json` et échoue si le lock file
  est désynchronisé.
- Le résumé Markdown (`GITHUB_STEP_SUMMARY`) apparaît
  dans la page du workflow et fournit un aperçu rapide
  sans fouiller les logs.
- Le pattern `continue-on-error` + `if: always()` +
  `exit 1` permet d'exécuter des steps post-erreur
  tout en préservant le statut final du job.

## Conclusion de la partie

Les steps sont les briques élémentaires de vos
workflows. Vous savez maintenant exécuter des commandes
shell en mode strict, utiliser des actions de la
Marketplace et locales, et contrôler finement
l'exécution conditionnelle avec `if`, les fonctions
de statut et `continue-on-error`. Ces techniques vous
donnent le contrôle précis dont vous avez besoin pour
construire des pipelines fiables et informatifs.
