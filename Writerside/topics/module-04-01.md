# Les workflows réutilisables avec workflow_call

## Introduction

Avez-vous déjà copié-collé un bloc de code d'un fichier à un autre,
puis réalisé trois mois plus tard que vous aviez corrigé un bug dans
une copie mais pas dans les autres ? C'est exactement ce qui arrive
quand on duplique des étapes de CI/CD entre plusieurs workflows.

Dans le développement logiciel, la solution est connue : on extrait
le code commun dans une fonction ou un module réutilisable. GitHub
Actions propose le même concept avec les **workflows réutilisables**.
Un workflow réutilisable est un workflow que d'autres workflows
peuvent appeler, comme on appelle une fonction. Il accepte des
paramètres en entrée, peut recevoir des secrets, et retourne des
résultats en sortie.

Cette partie vous apprendra à créer, configurer et consommer des
workflows réutilisables pour éliminer la duplication et centraliser
la logique de vos pipelines.

## Le principe du workflow réutilisable

Comment fonctionne un appel de fonction dans votre langage de
programmation préféré ? Vous définissez une signature (nom,
paramètres, type de retour), vous implémentez le corps de la
fonction, puis vous l'appelez depuis d'autres endroits du code.
Les workflows réutilisables suivent exactement ce modèle.

Un workflow réutilisable se déclare avec le déclencheur
`workflow_call`. Ce déclencheur spécial indique à GitHub Actions
que ce workflow n'est pas destiné à tourner seul en réponse à un
push ou une pull request : il est conçu pour être invoqué par un
autre workflow, qu'on appelle le **workflow appelant** (caller).

Le workflow appelant utilise le mot-clé `uses` au niveau du job
(et non au niveau du step) pour référencer le workflow réutilisable.
Il peut lui passer des `inputs` (les paramètres) et des `secrets`
(les données sensibles). En retour, le workflow réutilisable peut
exposer des `outputs` que le workflow appelant consomme.

Voici le schéma de cette interaction :

```mermaid
sequenceDiagram
    participant Appelant as Workflow appelant<br>(ci.yml)
    participant Réutilisable as Workflow réutilisable<br>(reusable-build.yml)

    Appelant->>Réutilisable: uses + inputs + secrets
    Note over Réutilisable: Exécute ses jobs
    Réutilisable-->>Appelant: outputs (image_tag, status...)
    Note over Appelant: Utilise les outputs<br>dans les jobs suivants
```

Quelques règles importantes à retenir. Un workflow réutilisable peut
contenir plusieurs jobs. Le workflow appelant le référence comme un
job unique, mais en interne, tous les jobs du workflow réutilisable
s'exécutent. Les secrets ne sont pas transmis automatiquement : il
faut les passer explicitement (ou utiliser `secrets: inherit`, que
nous verrons plus loin). Enfin, on peut chaîner les appels : un
workflow réutilisable peut lui-même appeler un autre workflow
réutilisable, jusqu'à une profondeur de 4 niveaux.

### Définir un workflow réutilisable

Commençons par le côté **définition**. Un workflow réutilisable est
un fichier YAML classique placé dans `.github/workflows/`, dont le
déclencheur est `workflow_call`.

La section `on.workflow_call` accepte trois blocs optionnels :
`inputs` pour les paramètres d'entrée, `secrets` pour les données
sensibles, et `outputs` pour les valeurs de retour.

Voici la structure complète :

```yaml
# .github/workflows/reusable-build.yml
name: Build réutilisable

on:
  workflow_call:
    inputs:
      node_version:
        description: "Version de Node.js"
        required: false
        type: string
        default: '20'
      environment:
        description: "Environnement cible"
        required: true
        type: string
    secrets:
      REGISTRY_TOKEN:
        required: true
    outputs:
      image_tag:
        description: "Tag de l'image construite"
        value: ${{ jobs.build.outputs.tag }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      tag: ${{ steps.meta.outputs.tag }}
    steps:
      - uses: actions/checkout@v6

      - name: Générer le tag de l'image
        id: meta
        run: |
          TAG="${{ inputs.environment }}-${{ github.sha }}"
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      - name: Build de l'application
        run: |
          echo "Build avec Node ${{ inputs.node_version }}"
          echo "Tag : ${{ steps.meta.outputs.tag }}"
```

Détaillons chaque élément.

Les **inputs** supportent quatre types : `string`, `boolean`,
`number` et `choice`. Chaque input peut être `required` ou non,
et peut avoir une valeur `default`. Le workflow appelant fournit
ces valeurs via le bloc `with`.

Les **secrets** sont déclarés séparément des inputs pour des raisons
de sécurité. Ils sont masqués dans les logs. Chaque secret peut être
marqué `required`. Le workflow appelant les fournit via le bloc
`secrets`.

Les **outputs** sont définis au niveau du `workflow_call` et font
référence aux outputs des jobs internes. C'est un système à deux
niveaux : le step produit un output, le job l'expose, puis le
workflow le remonte au workflow appelant.

```mermaid
flowchart TB
    A["Step : echo tag=v1 >> GITHUB_OUTPUT"] --> B["Job output :<br>tag = steps.meta.outputs.tag"]
    B --> C["Workflow output :<br>image_tag = jobs.build.outputs.tag"]
    C --> D["Workflow appelant :<br>needs.call-build.outputs.image_tag"]
```

### Appeler un workflow réutilisable

Le workflow appelant utilise `uses` au niveau du job (pas du step).
Il référence le fichier du workflow réutilisable, soit dans le même
dépôt avec un chemin relatif, soit dans un autre dépôt avec la
syntaxe `owner/repo/.github/workflows/file.yml@ref`.

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]

jobs:
  call-build:
    uses: ./.github/workflows/reusable-build.yml
    with:
      node_version: '20'
      environment: staging
    secrets:
      REGISTRY_TOKEN: ${{ secrets.GHCR_TOKEN }}

  deploy:
    needs: call-build
    runs-on: ubuntu-latest
    steps:
      - name: Déployer l'image
        run: |
          echo "Déploiement de l'image :"
          echo "${{ needs.call-build.outputs.image_tag }}"
```

Notez comment le job `deploy` récupère l'output du workflow
réutilisable via `needs.call-build.outputs.image_tag`. Le nom
`call-build` est l'identifiant du job dans le workflow appelant.

<tip>

Pour transmettre automatiquement tous les secrets du dépôt au
workflow réutilisable, utilisez `secrets: inherit` au lieu de
lister chaque secret individuellement. C'est pratique, mais moins
explicite : préférez la transmission explicite pour les workflows
critiques.
</tip>

```yaml
jobs:
  call-build:
    uses: ./.github/workflows/reusable-build.yml
    with:
      environment: staging
    secrets: inherit  # Tous les secrets sont transmis
```

#### Exemple pratique {id="exemple-pratique-workflow-call"}

Mettons en pratique avec un cas réaliste. Vous avez deux workflows :
un pour la CI sur les `pull requests`, un pour le CD sur les merges
dans `main`. Les deux ont besoin d'installer les dépendances et de
lancer le build. Plutôt que de dupliquer ces étapes, vous créez un
workflow réutilisable.

Workflow réutilisable pour le setup et le build :

```yaml
# .github/workflows/reusable-setup-build.yml
name: Setup et Build

on:
  workflow_call:
    inputs:
      node_version:
        type: string
        default: '20'
      run_build:
        type: boolean
        default: true
    outputs:
      build_success:
        description: "Si le build a réussi"
        value: ${{ jobs.setup-build.outputs.success }}

jobs:
  setup-build:
    runs-on: ubuntu-latest
    outputs:
      success: ${{ steps.build.outputs.result }}
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: ${{ inputs.node_version }}

      - uses: actions/cache@v5
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-
            ${{ hashFiles('package-lock.json') }}

      - name: Installer les dépendances
        run: npm ci

      - name: Build
        id: build
        if: inputs.run_build
        run: |
          npm run build
          echo "result=true" >> "$GITHUB_OUTPUT"
```

Workflow CI (sur pull request) :

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  setup-and-build:
    uses: ./.github/workflows/reusable-setup-build.yml
    with:
      run_build: true

  lint:
    needs: setup-and-build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm ci
      - run: npx eslint . --max-warnings 0

  test:
    needs: setup-and-build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm ci
      - run: npm test
```

Workflow CD (sur push dans main) :

```yaml
# .github/workflows/cd.yml
name: CD

on:
  push:
    branches: [main]

jobs:
  setup-and-build:
    uses: ./.github/workflows/reusable-setup-build.yml
    with:
      run_build: true

  deploy:
    needs: setup-and-build
    if: >-
      needs.setup-and-build.outputs.build_success
      == 'true'
    runs-on: ubuntu-latest
    steps:
      - name: Déployer
        run: echo "Déploiement en cours..."
```

Le workflow réutilisable est défini une seule fois et consommé
par deux workflows différents. Si vous modifiez la logique de
build, un seul fichier change.

#### Exercice 1

Vous travaillez sur un projet avec trois environnements : `dev`,
`staging` et `production`. Chaque environnement a sa propre
configuration de build (variable `NODE_ENV` différente) et son
propre secret de base de données (`DB_URL`).

Créez un workflow réutilisable `reusable-deploy.yml` qui :

1. Accepte un input `environment` de type `choice` avec les trois
   valeurs possibles
2. Accepte un input `image_tag` de type `string` obligatoire
3. Accepte un secret `DB_URL` obligatoire
4. Retourne un output `deploy_url` contenant l'URL de déploiement
   (construite à partir de l'environnement)
5. Contient un job qui affiche l'environnement, le tag de l'image
   et l'URL de déploiement

Puis écrivez un workflow appelant `deploy-staging.yml` déclenché
manuellement qui appelle ce workflow réutilisable avec
`environment: staging`.

##### Correction exercice 1 {collapsible="true"}

Voici le workflow réutilisable :

```yaml
# .github/workflows/reusable-deploy.yml
name: Déploiement réutilisable

on:
  workflow_call:
    inputs:
      environment:
        description: "Environnement cible"
        required: true
        type: string
      image_tag:
        description: "Tag de l'image à déployer"
        required: true
        type: string
    secrets:
      DB_URL:
        required: true
    outputs:
      deploy_url:
        description: "URL de déploiement"
        value: ${{ jobs.deploy.outputs.url }}

jobs:
  deploy:
    runs-on: ubuntu-latest
    outputs:
      url: ${{ steps.set-url.outputs.deploy_url }}
    steps:
      - name: Construire l'URL
        id: set-url
        run: |
          URL="https://${{ inputs.environment }}.mon-app.com"
          echo "deploy_url=$URL" >> "$GITHUB_OUTPUT"

      - name: Afficher les informations
        run: |
          echo "Environnement : ${{ inputs.environment }}"
          echo "Image : ${{ inputs.image_tag }}"
          URL="${{ steps.set-url.outputs.deploy_url }}"
          echo "URL : $URL"
```

**Point important** : le type `choice` n'est pas disponible pour
`workflow_call` inputs, uniquement pour `workflow_dispatch`. On
utilise donc `string` et on documente les valeurs attendues dans
la description. La validation se fait côté appelant ou avec une
condition `if` dans le workflow réutilisable.

Voici le workflow appelant :

```yaml
# .github/workflows/deploy-staging.yml
name: Deploy Staging

on:
  workflow_dispatch:

jobs:
  deploy:
    uses: ./.github/workflows/reusable-deploy.yml
    with:
      environment: staging
      image_tag: staging-abc1234
    secrets:
      DB_URL: ${{ secrets.STAGING_DB_URL }}

  notify:
    needs: deploy
    runs-on: ubuntu-latest
    steps:
      - name: Confirmer le déploiement
        run: |
          DEPLOY_URL="${{ needs.deploy.outputs.deploy_url }}"
          echo "Déployé sur : $DEPLOY_URL"
```

La clé de cet exercice est de comprendre la chaîne de remontée
des outputs : step -> job -> workflow_call output -> workflow
appelant via `needs`. Chaque maillon doit être correctement
câblé.

### Les limites de workflow_call

Les workflows réutilisables sont puissants, mais ils ont des
contraintes qu'il faut connaître pour éviter les mauvaises
surprises.

Premièrement, un job qui utilise `uses` pour appeler un workflow
réutilisable ne peut pas contenir de `steps` ni de `runs-on`.
Le job est entièrement délégué au workflow réutilisable.
Concrètement, vous ne pouvez pas faire ceci :

```yaml
# INVALIDE - steps et uses ne cohabitent pas
jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
    steps:  # Erreur !
      - run: echo "Ceci ne marche pas"
```

Deuxièmement, la profondeur d'appel est limitée à 4 niveaux.
Un workflow A appelle B, qui appelle C, qui appelle D : c'est la
limite. Au-delà, GitHub Actions refuse l'exécution.

Troisièmement, un workflow réutilisable ne peut pas appeler un
autre workflow réutilisable **s'il est lui-même appelé depuis un
dépôt différent**. Les appels inter-dépôts ne supportent qu'un
seul niveau de profondeur.

Enfin, les variables d'environnement définies au niveau `env`
dans le workflow appelant ne sont pas propagées au workflow
réutilisable. Il faut les passer explicitement via les inputs.

## Exercice final

Vous êtes développeur dans une équipe qui gère trois
microservices : `api`, `frontend` et `worker`. Chaque
microservice a son propre dépôt GitHub. Les trois dépôts
utilisent la même logique de build : checkout, setup Node.js,
installation des dépendances avec cache, exécution des tests,
et build de l'image Docker.

Actuellement, cette logique est copiée-collée dans chaque dépôt,
avec des divergences (l'un utilise Node 18, les autres Node 20 ;
le cache n'est pas configuré de la même façon partout).

Votre mission : créez un workflow réutilisable
`reusable-ci.yml` dans un dépôt commun `org/shared-workflows`
qui centralise toute cette logique. Le workflow doit accepter la
version de Node, le nom du service, et un booléen indiquant si
le build Docker doit être exécuté. Il doit retourner le tag de
l'image Docker et le statut du build.

Écrivez ensuite le workflow appelant pour le microservice `api`.

### Correction exercice final {collapsible="true"}

Le workflow réutilisable centralisé :

```yaml
# org/shared-workflows
# .github/workflows/reusable-ci.yml
name: CI réutilisable

on:
  workflow_call:
    inputs:
      node_version:
        description: "Version de Node.js"
        type: string
        default: '20'
      service_name:
        description: "Nom du microservice"
        required: true
        type: string
      build_docker:
        description: "Construire l'image Docker"
        type: boolean
        default: false
    secrets:
      REGISTRY_TOKEN:
        required: false
    outputs:
      image_tag:
        description: "Tag de l'image Docker"
        value: ${{ jobs.ci.outputs.image_tag }}
      build_status:
        description: "Statut du build"
        value: ${{ jobs.ci.outputs.status }}

jobs:
  ci:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.docker.outputs.tag }}
      status: ${{ steps.status.outputs.result }}
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: ${{ inputs.node_version }}

      - uses: actions/cache@v5
        id: cache
        with:
          path: node_modules
          key: >-
            ${{ inputs.service_name }}-
            ${{ runner.os }}-
            ${{ hashFiles('package-lock.json') }}

      - name: Installer les dépendances
        if: steps.cache.outputs.cache-hit != 'true'
        run: npm ci

      - name: Exécuter les tests
        run: npm test

      - name: Build Docker
        id: docker
        if: inputs.build_docker
        run: |
          TAG="${{ inputs.service_name }}"
          TAG="$TAG-${{ github.sha }}"
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"
          echo "Build de l'image $TAG"

      - name: Statut final
        id: status
        run: echo "result=success" >> "$GITHUB_OUTPUT"
```

Le workflow appelant dans le dépôt `api` :

```yaml
# org/api
# .github/workflows/ci.yml
name: CI - API

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  ci:
    uses: org/shared-workflows/.github/workflows/reusable-ci.yml@main
    with:
      node_version: '20'
      service_name: api
      build_docker: ${{ github.event_name == 'push' }}
    secrets:
      REGISTRY_TOKEN: ${{ secrets.GHCR_TOKEN }}

  deploy:
    needs: ci
    if: >-
      github.event_name == 'push'
      && needs.ci.outputs.build_status == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Déployer
        run: |
          echo "Déploiement de :"
          echo "${{ needs.ci.outputs.image_tag }}"
```

Les points clés de cette correction sont :

1. Le workflow réutilisable est dans un **dépôt séparé**, référencé
   avec la syntaxe `org/shared-workflows/...@main`. En production,
   on épinglerait sur un tag versionné (`@v1`) plutôt que `@main`.

2. Le **cache** utilise le nom du service dans la clé pour éviter
   les collisions entre microservices.

3. Le build Docker est **conditionnel** grâce à l'input booléen.
   On ne construit l'image que sur les push, pas sur les pull
   requests.

4. Les **outputs** remontent du step au job, puis du job au
   workflow appelant, en suivant la chaîne complète.

## Conclusion de la partie

Les workflows réutilisables avec `workflow_call` sont l'outil
principal pour factoriser la logique CI/CD. Ils fonctionnent comme
des fonctions : ils acceptent des paramètres, exécutent une logique,
et retournent des résultats. La chaîne de remontée des outputs
(step -> job -> workflow -> appelant) demande de la rigueur dans
le câblage, mais une fois en place, elle élimine la duplication et
centralise la maintenance.

Dans la prochaine partie, nous verrons un mécanisme complémentaire :
`workflow_run`, qui permet de chaîner des workflows qui restent
indépendants les uns des autres.
