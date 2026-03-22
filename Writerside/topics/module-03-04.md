# Variables, secrets et contextes

## Introduction

Comment faire circuler de l'information dans un
workflow ? Comment passer la version de l'application
d'un step à un autre ? Comment injecter un mot de
passe de base de données sans le mettre en clair dans
le code ?

Imaginez un jeu de piste. À chaque étape, vous
trouvez un indice (une variable) que vous notez sur
votre feuille de route. Certains indices sont publics
(visibles par tous), d'autres sont dans des enveloppes
scellées (les secrets). Et à chaque étape, vous avez
accès à un tableau d'informations contextuelles : qui
a lancé le jeu, quel parcours vous suivez, à quelle
étape vous êtes. Ce sont les contextes de GitHub
Actions.

## Les variables d'environnement

Les variables d'environnement permettent de
configurer le comportement des commandes exécutées
dans vos steps. Elles peuvent être définies à trois
niveaux, du plus global au plus local.

### Les trois niveaux de définition

```yaml
# Niveau workflow (accessible par tous les jobs)
env:
  APP_NAME: mon-app
  NODE_ENV: production

jobs:
  build:
    # Niveau job (accessible par tous les steps)
    env:
      BUILD_MODE: release
    runs-on: ubuntu-latest
    steps:
      - name: Build
        # Niveau step (accessible ici uniquement)
        env:
          API_KEY: ${{ secrets.API_KEY }}
        run: |
          echo "App : $APP_NAME"
          echo "Mode : $BUILD_MODE"
          echo "Clé API injectée"
```

La hiérarchie fonctionne par surcharge : une variable
définie au niveau step écrase celle du job, qui
elle-même écrase celle du workflow.

```mermaid
flowchart TD
    A["Niveau workflow<br/>env: APP_NAME=mon-app"]
    B["Niveau job<br/>env: BUILD_MODE=release"]
    C["Niveau step<br/>env: API_KEY=***"]
    A --> B
    B --> C
    D["Surcharge : le niveau<br/>le plus local gagne"]
    A -.-> D
    B -.-> D
    C -.-> D
```

### Variables de configuration (vars)

En plus des variables dans le YAML, GitHub permet de
définir des variables au niveau du dépôt, de
l'organisation ou de l'environnement, via l'interface
web (Settings > Secrets and variables > Variables).

```yaml
steps:
  - name: Utiliser une variable de config
    run: |
      echo "URL : ${{ vars.API_BASE_URL }}"
      echo "Version : ${{ vars.APP_VERSION }}"
```

L'intérêt : modifier la configuration sans toucher
au code du workflow. Pratique pour les URL
d'environnements, les noms de domaine ou les
paramètres de build.

## Les secrets

Les secrets sont le mécanisme sécurisé pour stocker
des informations sensibles : mots de passe, tokens
d'API, clés SSH, etc.

Avez-vous déjà vu un mot de passe collé sur un
post-it à côté de l'écran ? C'est exactement ce que
fait un développeur qui met un secret en dur dans
un fichier YAML. Les secrets GitHub sont l'équivalent
d'un coffre-fort : le contenu est chiffré, accessible
uniquement pendant l'exécution du workflow, et masqué
dans les logs.

### Créer et utiliser un secret

Les secrets se créent dans les paramètres du dépôt
(Settings > Secrets and variables > Actions) ou
via l'API GitHub.

```yaml
steps:
  - name: Connexion au registry
    env:
      TOKEN: ${{ secrets.REGISTRY_TOKEN }}
    run: |
      echo "$TOKEN" | docker login \
        ghcr.io -u ${{ github.actor }} \
        --password-stdin
```

Règles importantes :

1. **Jamais de `echo` sur un secret** : même si
   GitHub masque les secrets dans les logs (remplacés
   par `***`), il existe des techniques de
   contournement (encodage base64, caractère par
   caractère). Ne prenez pas ce risque.
2. **Le secret `GITHUB_TOKEN`** est créé
   automatiquement pour chaque exécution. Il donne
   accès au dépôt avec les permissions définies dans
   le workflow. Pas besoin de le créer manuellement.
3. **Les secrets ne sont pas disponibles dans les
   PRs depuis des forks** pour éviter l'exfiltration.

### Secrets d'environnement

Les secrets peuvent être scopés par environnement.
Un secret défini dans l'environnement `production`
n'est accessible que par les jobs qui déclarent
`environment: production`.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Déployer
        env:
          DB_PASSWORD: >-
            ${{ secrets.DB_PASSWORD }}
        run: echo "Déploiement avec le secret"
```

C'est plus sûr qu'un secret de dépôt : même un
workflow mal configuré ne peut pas accéder au mot
de passe de production s'il ne déclare pas le bon
environnement.

### Exemple pratique {id="exemple-pratique-secrets"}

Configuration typique pour se connecter à GitHub
Container Registry (GHCR) et pousser une image :

```yaml
jobs:
  build-push:
    runs-on: ubuntu-latest
    permissions:
      packages: write
    steps:
      - uses: actions/checkout@v6

      - name: Login GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build et push
        run: |
          docker build \
            -t ghcr.io/${{ github.repository }}:latest \
            .
          docker push \
            ghcr.io/${{ github.repository }}:latest
```

Notez que `secrets.GITHUB_TOKEN` est utilisé ici :
pas besoin de créer un secret supplémentaire pour
GHCR.

### Exercice 1

Un collègue a écrit le step suivant. Identifiez les
problèmes de sécurité et proposez une version
corrigée :

```yaml
steps:
  - name: Déployer
    run: |
      echo "Token: ${{ secrets.DEPLOY_TOKEN }}"
      curl -H "Authorization: ${{ secrets.DEPLOY_TOKEN }}" \
        https://api.example.com/deploy
```

#### Correction exercice 1 {collapsible="true"}

**Problèmes identifiés** :
1. Le `echo` affiche le secret dans les logs. Même
   si GitHub le masque, c'est une mauvaise pratique.
2. Le secret est injecté directement dans la commande
   via l'interpolation `${{ }}`. Si la valeur contient
   des caractères spéciaux, cela peut causer des
   problèmes d'injection.

**Version corrigée** :

```yaml
steps:
  - name: Déployer
    env:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
    run: |
      curl -H "Authorization: $DEPLOY_TOKEN" \
        https://api.example.com/deploy
```

**Ce qui a changé** :
- Le `echo` du secret est supprimé.
- Le secret est passé via `env` au niveau du step,
  puis utilisé comme variable d'environnement shell
  (`$DEPLOY_TOKEN`). Cette approche est plus sûre
  car elle évite l'injection dans la commande.

## Les contextes GitHub Actions

Les contextes sont des objets qui contiennent des
informations sur l'exécution en cours. Ils sont
accessibles via la syntaxe `${{ context.property }}`.

Comment savoir qui a lancé le workflow ? Sur quelle
branche ? Quel est le SHA du commit ? Toutes ces
informations sont dans les contextes.

### Le contexte github

Le plus riche et le plus utilisé. Il contient les
informations sur l'événement déclencheur, le dépôt,
l'auteur et l'exécution.

```yaml
steps:
  - name: Informations contextuelles
    run: |
      echo "Acteur : ${{ github.actor }}"
      echo "Dépôt : ${{ github.repository }}"
      echo "Branche : ${{ github.ref_name }}"
      echo "SHA : ${{ github.sha }}"
      echo "Événement : ${{ github.event_name }}"
      echo "Run ID : ${{ github.run_id }}"
      echo "Run # : ${{ github.run_number }}"
```

### Tableau récapitulatif des contextes

| Contexte  | Contenu principal                      |
|-----------|----------------------------------------|
| `github`  | Événement, dépôt, auteur, SHA          |
| `env`     | Variables d'environnement              |
| `vars`    | Variables de configuration (repo/org)  |
| `secrets` | Secrets chiffrés                       |
| `job`     | Infos sur le job en cours              |
| `steps`   | Outputs et statut des steps précédents |
| `runner`  | OS, architecture, répertoire temp      |
| `matrix`  | Valeurs de la matrice courante         |
| `needs`   | Outputs des jobs dont on dépend        |
| `inputs`  | Inputs du workflow_dispatch/call       |

### Expressions et fonctions

GitHub Actions fournit des fonctions utilitaires pour
manipuler les données dans les expressions :

```yaml
steps:
  - name: Exemples de fonctions
    if: >-
      contains(
        github.event.head_commit.message,
        '[deploy]'
      )
    run: echo "Commit marqué pour déploiement"
```

Les fonctions disponibles :

<deflist>
<def title="contains(string, search)">
Vérifie si une chaîne contient une sous-chaîne.
</def>
<def title="startsWith(string, prefix)">
Vérifie si une chaîne commence par un préfixe.
</def>
<def title="endsWith(string, suffix)">
Vérifie si une chaîne se termine par un suffixe.
</def>
<def title="format(template, args...)">
Formate une chaîne avec des arguments positionnels.
</def>
<def title="join(array, separator)">
Joint un tableau en chaîne avec un séparateur.
</def>
<def title="toJSON(value)">
Convertit une valeur en JSON (utile pour le debug).
</def>
<def title="fromJSON(string)">
Parse une chaîne JSON en objet.
</def>
<def title="hashFiles(patterns...)">
Calcule un hash SHA-256 de fichiers. Très utilisé
pour les clés de cache.
</def>
</deflist>

## Définir et consommer des outputs

Les outputs permettent à un step de transmettre une
valeur aux steps suivants, ou à un job de transmettre
une valeur aux jobs qui en dépendent.

C'est le mécanisme central pour faire circuler
l'information dans un pipeline. Par exemple : un
step calcule le tag de l'image Docker, et le step
de déploiement a besoin de ce tag.

### Outputs entre steps

```yaml
steps:
  - name: Calculer le tag
    id: version
    run: |
      TAG="v1.2.3-$(date +%Y%m%d)"
      echo "tag=$TAG" >> "$GITHUB_OUTPUT"

  - name: Utiliser le tag
    run: |
      echo "Tag : ${{ steps.version.outputs.tag }}"
```

Le mécanisme est simple :
1. Le step producteur a un `id` (ici `version`)
2. Il écrit dans le fichier `$GITHUB_OUTPUT` au
   format `clé=valeur`
3. Les steps suivants accèdent à la valeur via
   `${{ steps.<id>.outputs.<clé> }}`

### Outputs entre jobs

Pour partager des données entre jobs, il faut
déclarer les outputs au niveau du job :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.tag }}
    steps:
      - id: meta
        run: |
          echo "tag=sha-$(git rev-parse --short HEAD)" \
            >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      # Récupération de l'output du job avec le nom de l'output
      - run: |
          echo "Image : \
            ${{ needs.build.outputs.image_tag }}"
```

```mermaid
sequenceDiagram
    participant Build as Job: build
    participant Deploy as Job: deploy
    Build->>Build: step meta -> GITHUB_OUTPUT
    Build->>Build: outputs.image_tag = steps.meta...
    Build-->>Deploy: needs.build.outputs.image_tag
    Deploy->>Deploy: Utilise le tag pour déployer
```

### Les fichiers spéciaux GITHUB_*

Outre `GITHUB_OUTPUT`, plusieurs fichiers spéciaux
permettent de communiquer avec le système GitHub
Actions :

```yaml
steps:
  - name: Commandes workflow
    run: |
      # Variable pour les steps suivants
      echo "MY_VAR=hello" >> "$GITHUB_ENV"

      # Ajouter au PATH
      echo "/opt/mon-outil/bin" >> "$GITHUB_PATH"

      # Résumé du job (Markdown)
      echo "## Résultats" \
        >> "$GITHUB_STEP_SUMMARY"
      echo "Build réussi" \
        >> "$GITHUB_STEP_SUMMARY"
```

<deflist>
<def title="GITHUB_OUTPUT">
Définit des outputs pour le step courant, accessibles
par les steps suivants via le contexte `steps`.
</def>
<def title="GITHUB_ENV">
Définit des variables d'environnement pour tous les
steps suivants du même job.
</def>
<def title="GITHUB_PATH">
Ajoute un répertoire au PATH pour tous les steps
suivants.
</def>
<def title="GITHUB_STEP_SUMMARY">
Ajoute du contenu Markdown au résumé du job, visible
dans l'interface GitHub Actions.
</def>
</deflist>

> **Attention** : `GITHUB_ENV` et `GITHUB_PATH`
> prennent effet à partir du step **suivant**, pas
> du step courant. Si vous écrivez une variable dans
> `GITHUB_ENV` et essayez de la lire dans le même
> step, elle sera vide.
{style="warning"}

#### Exemple pratique {id="exemple-pratique-variables-env"}

```yaml
name: Démo variables spéciales

on:
  workflow_dispatch:

jobs:
  demo:
    runs-on: ubuntu-latest
    steps:

      # ── $GITHUB_ENV ──────────────────────────────────
      # Définit des variables d'environnement accessibles
      # par TOUS les steps suivants du même job.

      - name: Définir des variables d'env
        run: |
          echo "APP_VERSION=2.4.1" >> "$GITHUB_ENV"
          echo "DEPLOY_ENV=staging" >> "$GITHUB_ENV"

      - name: Utiliser les variables d'env
        run: |
          echo "Version : $APP_VERSION"
          echo "Environnement : $DEPLOY_ENV"

      # ── $GITHUB_PATH ─────────────────────────────────
      # Ajoute un répertoire au PATH pour tous les steps
      # suivants, sans avoir à le répéter à chaque fois.

      - name: Installer un outil custom
        run: |
          mkdir -p "$HOME/.local/mytools"
          echo '#!/bin/bash' > "$HOME/.local/mytools/greet"
          echo 'echo "Bonjour depuis mon outil !"' >> "$HOME/.local/mytools/greet"
          chmod +x "$HOME/.local/mytools/greet"
          echo "$HOME/.local/mytools" >> "$GITHUB_PATH"

      - name: Utiliser l'outil sans chemin absolu
        run: greet

      # ── $GITHUB_STEP_SUMMARY ─────────────────────────
      # Écrit du Markdown affiché dans le résumé du run,
      # visible directement dans l'onglet Actions.

      - name: Générer un résumé
        run: |
          echo "## Résultat du déploiement" >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "| Paramètre | Valeur |" >> "$GITHUB_STEP_SUMMARY"
          echo "|-----------|--------|" >> "$GITHUB_STEP_SUMMARY"
          echo "| Version | $APP_VERSION |" >> "$GITHUB_STEP_SUMMARY"
          echo "| Environnement | $DEPLOY_ENV |" >> "$GITHUB_STEP_SUMMARY"
          echo "| Statut | ✅ Succès |" >> "$GITHUB_STEP_SUMMARY"
```

### Les annotations

Les annotations permettent d'afficher des messages
dans l'interface GitHub, directement sur les fichiers
dans une PR :

```yaml
steps:
  - name: Vérification custom
    run: |
      echo "::warning file=app.js,line=10::\
        Variable non utilisée"
      echo "::error file=test.js,line=5::\
        Test en échec"
      echo "::notice::Build terminé avec succès"
```

Ces annotations apparaissent dans l'onglet "Files
changed" de la PR, à côté des lignes concernées.
C'est un excellent moyen de fournir du feedback
contextuel.

### Exemple pratique {id="exemple-pratique-outputs"}

Un workflow qui calcule un tag d'image Docker basé
sur le SHA du commit, le transmet entre jobs et
génère un résumé :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.tag.outputs.value }}
    steps:
      - uses: actions/checkout@v6

      - name: Calculer le tag
        id: tag
        run: |
          SHA=$(git rev-parse --short HEAD)
          echo "value=sha-$SHA" \
            >> "$GITHUB_OUTPUT"

      - name: Résumé
        run: |
          echo "## Build" \
            >> "$GITHUB_STEP_SUMMARY"
          TAG="${{ steps.tag.outputs.value }}"
          echo "Image tag : \`$TAG\`" \
            >> "$GITHUB_STEP_SUMMARY"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Déployer
        run: |
          TAG=${{ needs.build.outputs.image_tag }}
          echo "Déploiement de l'image $TAG"
```

### Exercice 2

Écrivez un job `prepare` qui :
1. Génère un numéro de version au format
   `YYYY.MM.DD-<numéro de run>` (utilisez le
   contexte `github.run_number`)
2. Expose cette version comme output du job
3. Génère un résumé Markdown affichant la version

Puis un job `use-version` qui dépend de `prepare`
et affiche la version reçue.

#### Correction exercice 2 {collapsible="true"}

```yaml
jobs:
  prepare:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.ver.outputs.value }}
    steps:
      - name: Générer la version
        id: ver
        run: |
          VER="$(date +%Y.%m.%d)"
          VER="$VER-${{ github.run_number }}"
          echo "value=$VER" >> "$GITHUB_OUTPUT"

      - name: Résumé
        run: |
          VER="${{ steps.ver.outputs.value }}"
          echo "## Version" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Version : \`$VER\`" \
            >> "$GITHUB_STEP_SUMMARY"

  use-version:
    needs: prepare
    runs-on: ubuntu-latest
    steps:
      - name: Afficher la version
        run: |
          echo "Version reçue : \
            ${{ needs.prepare.outputs.version }}"
```

**Points clés** :
1. L'output est déclaré au niveau du job (`outputs:`)
   et pointe vers le step via
   `${{ steps.ver.outputs.value }}`.
2. Le job `use-version` accède à la valeur via
   `needs.prepare.outputs.version`.
3. La date est calculée par la commande shell `date`,
   et le numéro de run vient du contexte `github`.

## Exercice final

Vous devez configurer un workflow avec deux jobs :

**Job `analyse`** :
- Clone le code
- Compte le nombre de fichiers TypeScript dans `src/`
  et expose ce nombre comme output `ts_count`
- Détermine si le projet utilise ESLint (teste
  l'existence de `.eslintrc*`) et expose un booléen
  `has_eslint` comme output
- Génère un résumé Markdown avec ces informations

**Job `rapport`** :
- Dépend de `analyse`
- Affiche les résultats reçus
- Si `has_eslint` est `true`, affiche "Lint
  configuré", sinon "Lint absent"

### Correction exercice final {collapsible="true"}

```yaml
jobs:
  analyse:
    runs-on: ubuntu-latest
    outputs:
      ts_count: ${{ steps.count.outputs.value }}
      has_eslint: ${{ steps.eslint.outputs.value }}
    steps:
      - uses: actions/checkout@v6

      - name: Compter les fichiers TS
        id: count
        run: |
          COUNT=$(find src/ -name "*.ts" | wc -l)
          echo "value=$COUNT" \
            >> "$GITHUB_OUTPUT"

      - name: Vérifier ESLint
        id: eslint
        run: |
          if ls .eslintrc* 1>/dev/null 2>&1; then
            echo "value=true" \
              >> "$GITHUB_OUTPUT"
          else
            echo "value=false" \
              >> "$GITHUB_OUTPUT"
          fi

      - name: Résumé
        run: |
          echo "## Analyse du projet" \
            >> "$GITHUB_STEP_SUMMARY"
          TS="${{ steps.count.outputs.value }}"
          echo "- Fichiers TS : $TS" \
            >> "$GITHUB_STEP_SUMMARY"
          ES="${{ steps.eslint.outputs.value }}"
          echo "- ESLint : $ES" \
            >> "$GITHUB_STEP_SUMMARY"

  rapport:
    needs: analyse
    runs-on: ubuntu-latest
    steps:
      - name: Afficher le rapport
        run: |
          COUNT=${{ needs.analyse.outputs.ts_count }}
          echo "Fichiers TS : $COUNT"
          LINT=${{ needs.analyse.outputs.has_eslint }}
          if [ "$LINT" = "true" ]; then
            echo "Lint configuré"
          else
            echo "Lint absent"
          fi
```

**Ce que cet exercice valide** :
- Définition d'outputs sur un step et sur un job
- Utilisation de commandes shell pour calculer des
  valeurs dynamiques
- Transmission de données entre jobs via `needs`
- Utilisation de `GITHUB_STEP_SUMMARY` pour le
  reporting
- Logique conditionnelle dans les commandes shell

## Conclusion de la partie

Les variables, secrets et contextes sont le système
nerveux de vos workflows. Les variables d'environnement
configurent le comportement, les secrets protègent les
informations sensibles, et les contextes donnent accès
à tout ce que GitHub sait sur l'exécution en cours.
Les outputs et les fichiers spéciaux (`GITHUB_OUTPUT`,
`GITHUB_ENV`, `GITHUB_STEP_SUMMARY`) permettent de
faire circuler l'information entre les steps et les
jobs. Maîtriser ces mécanismes est indispensable pour
construire des pipelines dynamiques et intelligents.
