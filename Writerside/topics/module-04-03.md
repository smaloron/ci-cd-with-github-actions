# Déclencher des workflows via l'API et partager des données

## Introduction

Jusqu'ici, vos workflows réagissent à des événements internes à
GitHub : un push, une pull request, la fin d'un autre workflow.
Mais que se passe-t-il quand le signal de déclenchement vient de
l'extérieur ? Un outil de monitoring qui détecte une anomalie, un
CMS headless qui publie un nouveau contenu, un pipeline Jenkins
existant qui doit déclencher une action dans GitHub.

Imaginez un interphone : quelqu'un sonne depuis l'extérieur, et
le système à l'intérieur de l'immeuble réagit. C'est le rôle de
`repository_dispatch` : il permet à n'importe quel système externe
d'envoyer un signal à un dépôt GitHub, accompagné de données
(un payload), pour déclencher un workflow.

Cette partie couvre le déclenchement externe avec
`repository_dispatch`, puis fait la synthèse de tous les
mécanismes de partage de données entre jobs et entre workflows.

## Déclencher un workflow depuis l'extérieur

Avez-vous déjà utilisé un webhook ? Un service envoie une requête
HTTP à une URL, et le système cible réagit. `repository_dispatch`
fonctionne de manière similaire : un appel à l'API GitHub déclenche
un événement personnalisé dans un dépôt, et les workflows abonnés
à cet événement s'exécutent.

La mise en place se fait en deux parties : le workflow qui écoute
l'événement, et l'appel API qui le déclenche.

Voici le workflow récepteur :

```yaml
# .github/workflows/external-deploy.yml
name: Déploiement externe

on:
  repository_dispatch:
    types: [deploy-command, rollback-command]

jobs:
  deploy:
    if: github.event.action == 'deploy-command'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Afficher le payload
        run: |
          echo "Environnement : $ENV"
          echo "Version : $VERSION"
          echo "Déclenché par : $SENDER"
        env:
          ENV: >-
            ${{ github.event.client_payload.environment }}
          VERSION: >-
            ${{ github.event.client_payload.version }}
          SENDER: >-
            ${{ github.event.sender.login }}

  rollback:
    if: github.event.action == 'rollback-command'
    runs-on: ubuntu-latest
    steps:
      - name: Rollback
        run: |
          echo "Rollback vers : $VERSION"
        env:
          VERSION: >-
            ${{ github.event.client_payload.version }}
```

Le champ `types` filtre les événements par leur `event_type`. Un
même workflow peut réagir à plusieurs types d'événements et
utiliser des conditions `if` pour router vers le bon job.

Le `client_payload` est un objet JSON libre que l'appelant fournit
dans sa requête. Il peut contenir n'importe quelle donnée :
environnement cible, version à déployer, paramètres de
configuration.

Pour déclencher ce workflow, on envoie une requête POST à l'API
GitHub :

```bash
curl -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{
    "event_type": "deploy-command",
    "client_payload": {
      "environment": "production",
      "version": "v2.1.0"
    }
  }'
```

<note>

Le token utilisé dans l'appel API doit avoir la permission `repo`
(pour les dépôts privés) ou `public_repo` (pour les dépôts
publics). Un `GITHUB_TOKEN` de workflow n'a pas cette permission
par défaut : il faut utiliser un Personal Access Token (PAT) ou
un token d'application GitHub.
</note>

```mermaid
sequenceDiagram
    participant Ext as Système externe<br>(monitoring, CMS, Jenkins)
    participant API as API GitHub
    participant WF as Workflow<br>(external-deploy.yml)

    Ext->>API: POST /repos/OWNER/REPO/dispatches
    Note over Ext,API: event_type + client_payload
    API->>WF: Déclenche repository_dispatch
    WF->>WF: Lit github.event.action<br>et github.event.client_payload
    WF->>WF: Exécute le job correspondant
```

### Comment créer un Personal Access Token (PAT) sur GitHub

#### Les deux types de PAT

GitHub propose deux types de tokens. Les **fine-grained personal access tokens** sont recommandés car ils offrent un contrôle granulaire sur les permissions. Les **tokens classiques** restent disponibles mais sont moins précis dans la gestion des accès.

#### Étapes communes

1. Cliquez sur votre **photo de profil** en haut à droite de n'importe quelle page GitHub
2. Sélectionnez **Settings**
3. Dans la barre latérale gauche, cliquez sur **Developer settings**
4. Cliquez sur **Personal access tokens**

À partir de là, vous avez deux options.

#### Option 1 : Fine-grained token (recommandé)

1. Cliquez sur **Fine-grained tokens**, puis sur **Generate new token**
2. Donnez un **nom descriptif** à votre token (par exemple "CI/CD projet-X" ou "CLI poste-perso")
3. Choisissez une **date d'expiration**
4. Sous **Repository access**, sélectionnez les dépôts auxquels le token aura accès (tous, une sélection, ou uniquement vos dépôts publics)
5. Sous **Permissions**, accordez uniquement les permissions nécessaires (lecture seule, lecture-écriture) pour chaque catégorie : contents, pull requests, issues, actions, etc.
6. Cliquez sur **Generate token**

> **Note :** Vous êtes limité à 50 fine-grained tokens par compte. Si vous avez besoin de davantage de tokens, envisagez l'utilisation d'une GitHub App.

#### Option 2 : Token classique

1. Cliquez sur **Tokens (classic)**, puis sur **Generate new token**
2. Donnez un **nom descriptif** dans le champ "Note"
3. Choisissez une **durée d'expiration**
4. Sélectionnez les **scopes** (permissions) souhaitées :

| Scope             | Utilité                                     |
|-------------------|---------------------------------------------|
| `repo`            | Accès complet aux dépôts (push, pull, etc.) |
| `workflow`        | Mise à jour des fichiers GitHub Actions     |
| `admin:repo_hook` | Gestion des webhooks                        |
| `read:org`        | Lecture des données d'organisation          |

5. Cliquez sur **Generate token**

#### Après la génération

**Copiez immédiatement votre token.** Il ne sera affiché qu'une seule fois — vous ne pourrez plus le consulter après avoir quitté la page. Conservez-le dans un endroit sécurisé, comme un gestionnaire de mots de passe.

#### Utilisation du token

Vous pouvez utiliser votre PAT de deux manières :

En ligne de commande, lors d'une opération Git en HTTPS, entrez le token à la place de votre mot de passe :

```
git clone https://github.com/votre-orga/votre-repo.git
Username: votre-username
Password: <votre-token-ici>
```

Pour les appels à l'API GitHub, passez le token dans le header `Authorization` :

```bash
curl -H "Authorization: Bearer ghp_votre_token_ici" \
  https://api.github.com/user/repos
```

#### Bonnes pratiques

- **Privilégiez les fine-grained tokens** pour limiter l'accès aux seuls dépôts et permissions nécessaires
- **Définissez toujours une date d'expiration** et renouvelez vos tokens régulièrement
- **N'accordez que les permissions minimales** requises pour votre cas d'usage
- **Ne partagez jamais un token** et ne le commitez jamais dans votre code source
- **Dans GitHub Actions**, préférez le `GITHUB_TOKEN` intégré plutôt qu'un PAT quand cela est possible
- **Révoquez immédiatement** tout token compromis depuis *Settings > Developer settings > Personal access tokens*

### Exemple pratique {id="exemple-pratique-repository-dispatch"}

Un cas d'usage courant : déclencher un rebuild de site statique
quand un contenu est publié dans un CMS headless. Le CMS envoie
un webhook à un serveur intermédiaire (ou une GitHub App), qui
transforme l'appel en `repository_dispatch`.

Workflow qui reconstruit le site :

```yaml
# .github/workflows/rebuild-site.yml
name: Rebuild du site

on:
  repository_dispatch:
    types: [content-published]

jobs:
  rebuild:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Log du déclenchement
        run: |
          echo "Contenu publié : $CONTENT_ID"
          echo "Type : $CONTENT_TYPE"
          echo "Auteur : $AUTHOR"
        env:
          CONTENT_ID: >-
            ${{ github.event.client_payload.content_id }}
          CONTENT_TYPE: >-
            ${{ github.event.client_payload.type }}
          AUTHOR: >-
            ${{ github.event.client_payload.author }}

      - name: Build du site
        run: |
          npm ci
          npm run build

      - name: Déployer
        run: echo "Déploiement du site statique..."
```

Le script de déclenchement (exécuté par le webhook du CMS) :

```bash
#!/bin/bash
# Script appelé par le webhook du CMS

CONTENT_ID="$1"
CONTENT_TYPE="$2"
AUTHOR="$3"

curl -X POST \
  -H "Authorization: token $GITHUB_PAT" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d "{
    \"event_type\": \"content-published\",
    \"client_payload\": {
      \"content_id\": \"$CONTENT_ID\",
      \"type\": \"$CONTENT_TYPE\",
      \"author\": \"$AUTHOR\"
    }
  }"
```

### Exercice 3

Votre équipe utilise un outil de monitoring (Datadog, Grafana,
ou autre) qui peut envoyer des webhooks. Quand une alerte critique
est détectée, vous voulez déclencher automatiquement un workflow
GitHub Actions qui exécute un script de diagnostic.

Écrivez :

1. Un workflow `diagnostic.yml` déclenché par un
   `repository_dispatch` de type `alert-critical`
2. Le workflow doit lire le payload pour récupérer le nom du
   service en alerte (`service_name`), la sévérité (`severity`),
   et le message d'alerte (`message`)
3. Le workflow exécute un job qui affiche ces informations et
   simule l'exécution d'un diagnostic
4. Écrivez la commande `curl` pour déclencher ce workflow

#### Correction exercice 3 {collapsible="true"}

Le workflow de diagnostic :

```yaml
# .github/workflows/diagnostic.yml
name: Diagnostic automatique

on:
  repository_dispatch:
    types: [alert-critical]

jobs:
  diagnose:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Informations de l'alerte
        run: |
          echo "=== ALERTE CRITIQUE ==="
          echo "Service : $SERVICE"
          echo "Sévérité : $SEVERITY"
          echo "Message : $MESSAGE"
          echo "Déclenché par : $SENDER"
        env:
          SERVICE: >-
            ${{ github.event.client_payload.service_name }}
          SEVERITY: >-
            ${{ github.event.client_payload.severity }}
          MESSAGE: >-
            ${{ github.event.client_payload.message }}
          SENDER: >-
            ${{ github.event.sender.login }}

      - name: Exécuter le diagnostic
        run: |
          echo "Lancement du diagnostic pour $SERVICE..."
          echo "Vérification de la santé..."
          echo "Collecte des logs récents..."
          echo "Diagnostic terminé"
        env:
          SERVICE: >-
            ${{ github.event.client_payload.service_name }}

      - name: Résumé
        run: |
          {
            echo "## Diagnostic automatique"
            echo ""
            echo "| Champ | Valeur |"
            echo "|---|---|"
            echo "| Service | $SERVICE |"
            echo "| Sévérité | $SEVERITY |"
            echo "| Message | $MESSAGE |"
          } >> "$GITHUB_STEP_SUMMARY"
        env:
          SERVICE: >-
            ${{ github.event.client_payload.service_name }}
          SEVERITY: >-
            ${{ github.event.client_payload.severity }}
          MESSAGE: >-
            ${{ github.event.client_payload.message }}
```

La commande `curl` de déclenchement :

```bash
curl -X POST \
  -H "Authorization: token $GITHUB_PAT" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{
    "event_type": "alert-critical",
    "client_payload": {
      "service_name": "api-gateway",
      "severity": "critical",
      "message": "Temps de réponse > 5s"
    }
  }'
```

Le point important est d'utiliser un PAT avec les bonnes
permissions plutôt que le `GITHUB_TOKEN` du workflow, qui n'a pas
le droit de déclencher des `repository_dispatch`.

## Synthèse des mécanismes de partage de données

Après avoir vu les trois mécanismes de liaison entre workflows,
faisons le point sur le partage de données. C'est un sujet qui
revient constamment en pratique : "Comment passer une valeur
d'un job à un autre ?" ou "Comment récupérer un fichier produit
par un autre workflow ?"

### Partage entre steps d'un même job

Les steps d'un même job partagent le même environnement
d'exécution (le même runner, le même filesystem). Le partage de
données est donc direct :

```yaml
steps:
  - name: Produire une valeur
    id: producer
    run: |
      echo "version=1.2.3" >> "$GITHUB_OUTPUT"
      echo "BUILD_DATE=$(date -u +%Y-%m-%d)" \
        >> "$GITHUB_ENV"

  - name: Consommer la valeur
    run: |
      echo "Version : $VERSION"
      echo "Date : $BUILD_DATE"
    env:
      VERSION: ${{ steps.producer.outputs.version }}
```

`GITHUB_OUTPUT` expose des valeurs nommées accessibles via
`steps.<id>.outputs.<name>`. `GITHUB_ENV` définit des variables
d'environnement disponibles pour tous les steps suivants du job.
Les fichiers écrits sur le filesystem sont aussi directement
accessibles par les steps suivants.

### Partage entre jobs d'un même workflow

Les jobs s'exécutent sur des runners différents (sauf cas
particulier). Le filesystem n'est pas partagé. Il faut utiliser
des mécanismes explicites :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.meta.outputs.version }}
    steps:
      - id: meta
        run: echo "version=1.2.3" >> "$GITHUB_OUTPUT"

      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Lire l'output du job build
        run: echo "${{ needs.build.outputs.version }}"

      - uses: actions/download-artifact@v4
        with:
          name: dist
```

Pour les valeurs simples (un tag, une URL, un statut), utilisez
les **outputs de job**. Pour les fichiers (un build, un rapport),
utilisez les **artefacts**.

### Partage entre workflows distincts

C'est le cas le plus contraint. Chaque workflow a son propre
contexte. Les mécanismes disponibles dépendent du type de liaison :

```mermaid
flowchart TD
    A{Quel type de liaison ?}

    A -->|workflow_call| B["Outputs directs<br>via needs.job.outputs"]
    A -->|workflow_run| C["Artefacts avec run-id<br>du workflow parent"]
    A -->|repository_dispatch| D["client_payload<br>dans la requête API"]

    B --> E["Le plus simple<br>Valeurs + fichiers via artefacts"]
    C --> F["Plus complexe<br>Re-upload nécessaire entre jobs"]
    D --> G["Données légères<br>JSON dans le payload"]
```

### Tableau récapitulatif complet

| Mécanisme                  | Portée                | Type de données | Complexité |
|----------------------------|-----------------------|-----------------|------------|
| `GITHUB_OUTPUT`            | Steps d'un job        | Valeurs simples | Faible     |
| `GITHUB_ENV`               | Steps d'un job        | Variables d'env | Faible     |
| Filesystem                 | Steps d'un job        | Fichiers        | Faible     |
| Job `outputs`              | Jobs liés par `needs` | Valeurs simples | Moyenne    |
| `upload/download-artifact` | Jobs du workflow      | Fichiers        | Moyenne    |
| `cache`                    | Entre exécutions      | Dépendances     | Moyenne    |
| `workflow_call` outputs    | Appelant et appelé    | Valeurs simples | Moyenne    |
| Artefacts + `run-id`       | Workflows liés        | Fichiers        | Haute      |
| `client_payload`           | Externe vers workflow | JSON            | Moyenne    |

#### Exercice 4

Pour chacun des scénarios suivants, indiquez quel mécanisme de
partage de données vous utiliseriez et pourquoi :

1. Passer un tag Docker d'un step de build à un step de push
   dans le même job
2. Transmettre un rapport de tests d'un job "test" à un job
   "publish" dans le même workflow
3. Récupérer le build d'un workflow CI dans un workflow CD
   déclenché par `workflow_run`
4. Envoyer l'identifiant d'un ticket Jira depuis un script
   externe vers un workflow GitHub Actions
5. Partager les `node_modules` entre plusieurs exécutions du
   même workflow pour économiser du temps

##### Correction exercice 4 {collapsible="true"}

1. **`GITHUB_OUTPUT`** : les deux steps sont dans le même job.
   On utilise `echo "tag=v1.0" >> "$GITHUB_OUTPUT"` dans le step
   de build, puis `${{ steps.build.outputs.tag }}` dans le step
   de push. C'est le mécanisme le plus simple et le plus direct.

2. **`upload-artifact` / `download-artifact`** : un rapport de
   tests est un fichier (ou un dossier de fichiers). Les outputs
   de job ne conviennent que pour des valeurs simples (une chaîne
   de caractères). Ici, on upload l'artefact dans le job "test"
   et on le download dans le job "publish".

3. **Artefacts avec `run-id`** : entre deux workflows liés par
   `workflow_run`, les artefacts du premier ne sont pas
   directement accessibles par le second. Il faut utiliser
   `actions/download-artifact` avec le paramètre
   `run-id: ${{ github.event.workflow_run.id }}` pour cibler
   l'exécution du workflow parent.

4. **`repository_dispatch` avec `client_payload`** : le signal
   vient de l'extérieur de GitHub. On envoie une requête POST à
   l'API avec `"event_type": "jira-update"` et
   `"client_payload": {"ticket_id": "PROJ-123"}`. Le workflow
   lit la valeur via
   `${{ github.event.client_payload.ticket_id }}`.

5. **`actions/cache`** : les `node_modules` sont des dépendances
   qui changent rarement. Le cache persiste entre les exécutions
   du workflow. On utilise `hashFiles('package-lock.json')` comme
   clé pour invalider le cache quand les dépendances changent.

## Bonne pratique : architecture de workflows

Pour conclure ce tour d'horizon des mécanismes de liaison,
voici quelques principes directeurs pour bien architecturer vos
workflows :

Préférez `workflow_call` pour les relations parent-enfant claires.
C'est le mécanisme le plus simple à comprendre et à déboguer. Il
crée un couplage explicite et permet un partage de données direct
via les outputs.

Réservez `workflow_run` aux cas où l'indépendance est nécessaire.
Si deux équipes maintiennent des workflows séparés, si les
permissions doivent être différentes, ou si le second workflow
doit réagir à la complétion du premier sans que le premier le
sache.

Utilisez `repository_dispatch` pour les déclenchements externes.
C'est le point d'entrée pour les systèmes tiers : monitoring,
CMS, pipelines externes.

Ne créez pas de chaînes de plus de trois workflows. Au-delà, la
traçabilité se dégrade : il devient difficile de comprendre
pourquoi un workflow s'est déclenché et de remonter à la cause
d'un échec.

Documentez les dépendances entre workflows. Un schéma dans le
README du dépôt montrant quel workflow appelle quel autre, avec
quels inputs et outputs, est un investissement qui paie rapidement.

Nommez vos workflows de façon explicite. Le champ `name` apparaît
dans l'interface GitHub, dans les logs, et dans les événements
`workflow_run`. Un nom comme "CI" est trop vague ; préférez
"CI - Lint et Tests" ou "CD - Deploy Production".

## Exercice final

Vous devez concevoir l'architecture de workflows pour un projet
composé d'une API backend et d'un frontend SPA. Les contraintes
sont les suivantes :

Le linting et les tests sont communs aux deux composants (même
logique, même outils) et doivent être factorisés. Le build Docker
est spécifique à chaque composant. Le déploiement est déclenché
sur merge dans `main` et utilise un runner auto-hébergé. Un
système de monitoring externe doit pouvoir déclencher un
redéploiement d'urgence.

Dessinez l'architecture (sous forme de schéma Mermaid) et
écrivez les blocs `on` et `jobs` (sans les steps) de chaque
workflow, en indiquant les inputs, outputs, et secrets de
chaque liaison.

### Correction exercice final {collapsible="true"}

Architecture proposée :

```mermaid
flowchart TD
    subgraph Réutilisables
        R1["reusable-lint-test.yml<br>(workflow_call)"]
    end

    subgraph CI
        CI_API["ci-api.yml<br>on: pull_request"]
        CI_FRONT["ci-frontend.yml<br>on: pull_request"]
    end

    subgraph CD
        CD_MAIN["cd-pipeline.yml<br>on: push main"]
        CD_DEPLOY["deploy.yml<br>on: workflow_run"]
    end

    subgraph Externe
        EXT["emergency-deploy.yml<br>on: repository_dispatch"]
    end

    CI_API -->|uses| R1
    CI_FRONT -->|uses| R1
    CD_MAIN -->|uses| R1
    CD_MAIN -->|"completes"| CD_DEPLOY
    EXT -->|"déclenchement API"| CD_DEPLOY

    style R1 fill:#e1f5fe
    style CD_DEPLOY fill:#fff3e0
```

Workflow réutilisable pour lint et tests :

```yaml
# .github/workflows/reusable-lint-test.yml
name: Lint et Tests réutilisable

on:
  workflow_call:
    inputs:
      working_directory:
        type: string
        required: true
      node_version:
        type: string
        default: '20'
    outputs:
      test_passed:
        value: ${{ jobs.lint-test.outputs.passed }}
        description: "Si les tests ont réussi"

jobs:
  lint-test:
    runs-on: ubuntu-latest
    outputs:
      passed: ${{ steps.test.outputs.result }}
    steps:
      # Lint puis tests dans working_directory
      # Output result=true si succès
```

Workflow CI pour l'API :

```yaml
# .github/workflows/ci-api.yml
name: CI - API

on:
  pull_request:
    branches: [main]
    paths: ['api/**']

jobs:
  lint-test:
    uses: ./.github/workflows/reusable-lint-test.yml
    with:
      working_directory: api
      node_version: '20'
```

Workflow CI pour le frontend (même structure avec
`working_directory: frontend`).

Workflow CD principal :

```yaml
# .github/workflows/cd-pipeline.yml
name: CD Pipeline

on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']

jobs:
  lint-test-api:
    uses: ./.github/workflows/reusable-lint-test.yml
    with:
      working_directory: api

  lint-test-frontend:
    uses: ./.github/workflows/reusable-lint-test.yml
    with:
      working_directory: frontend

  build-api:
    needs: lint-test-api
    runs-on: ubuntu-latest
    steps:
      # Build et push image Docker API
      # Upload artefact avec le tag

  build-frontend:
    needs: lint-test-frontend
    runs-on: ubuntu-latest
    steps:
      # Build et push image Docker frontend
      # Upload artefact avec le tag
```

Workflow de déploiement :

```yaml
# .github/workflows/deploy.yml
name: Déploiement

on:
  workflow_run:
    workflows: ["CD Pipeline"]
    types: [completed]
    branches: [main]

jobs:
  deploy:
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: [self-hosted, linux, deploy]
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      # Récupère les artefacts du CD Pipeline
      # docker compose pull + up
```

Workflow de déploiement d'urgence :

```yaml
# .github/workflows/emergency-deploy.yml
name: Déploiement d'urgence

on:
  repository_dispatch:
    types: [emergency-deploy]

jobs:
  deploy:
    runs-on: [self-hosted, linux, deploy]
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      # Lit github.event.client_payload.version
      # docker compose pull + up avec la version
```

Les choix d'architecture sont justifiés par :

1. **`workflow_call`** pour le lint et les tests : logique
   identique, relation parent-enfant claire, besoin des outputs.

2. **`workflow_run`** pour le déploiement : séparation des
   responsabilités entre le build (CD Pipeline) et le déploiement.
   Le déploiement a besoin de permissions différentes (runner
   auto-hébergé).

3. **`repository_dispatch`** pour le déploiement d'urgence : le
   signal vient de l'extérieur (monitoring), avec une version
   spécifique dans le payload.

4. **`concurrency`** sur le même groupe pour les deux workflows
   de déploiement : évite les déploiements simultanés, qu'ils
   soient déclenchés par le CD normal ou par une urgence.

## Conclusion de la partie

Cette partie a complété votre compréhension des mécanismes de
liaison entre workflows. Avec `repository_dispatch`, vous pouvez
déclencher des workflows depuis n'importe quel système externe.
La synthèse des mécanismes de partage de données vous donne une
grille de décision claire : `GITHUB_OUTPUT` entre steps,
`outputs` entre jobs, artefacts pour les fichiers, et
`client_payload` pour les données externes.

Le principe directeur est toujours le même : choisir le mécanisme
le plus simple qui répond au besoin. `workflow_call` pour la
réutilisabilité, `workflow_run` pour l'indépendance,
`repository_dispatch` pour l'ouverture vers l'extérieur.
