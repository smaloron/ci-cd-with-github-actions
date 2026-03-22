# Partager des données entre jobs et entre workflows

## Introduction

Vous connaissez maintenant trois mécanismes pour lier des
workflows : `workflow_call`, `workflow_run` et
`repository_dispatch`. Mais un point revient sans cesse : comment
transmettre une information d'un endroit à un autre ? Comment
passer le tag d'une image Docker du job de build au job de
déploiement ? Comment partager un rapport de tests entre deux
workflows indépendants ?

Imaginez un relais 4x100 mètres en athlétisme. Quatre coureurs
se succèdent, mais le résultat de la course dépend autant de
leur vitesse que de la qualité du passage de témoin. Si le
bâton tombe dans la zone de transmission, l'équipe est
disqualifiée. Dans GitHub Actions, les données sont ce bâton :
il existe plusieurs façons de le passer, et chaque mécanisme
a sa zone de transmission, ses avantages et ses limites.

## Partage entre steps d'un même job

Comment un step peut-il communiquer une valeur à un step
suivant au sein du même job ?

Quand vous travaillez à votre bureau, vous pouvez poser un
post-it sur votre écran. Le post-it reste là tant que vous
êtes à votre bureau. Mais si vous changez de bureau (un
autre job), le post-it ne vous suit pas. C'est exactement
le comportement des variables d'environnement et des outputs
au sein d'un job.

Deux mécanismes principaux existent pour partager des données
entre steps :

**`GITHUB_OUTPUT`** permet à un step de définir une valeur
nommée que les steps suivants peuvent lire via le contexte
`steps`. C'est le mécanisme le plus propre pour des valeurs
simples (chaînes de caractères, nombres, booléens).

**`GITHUB_ENV`** permet de définir une variable
d'environnement disponible pour tous les steps suivants du
même job. C'est pratique mais moins explicite que les
outputs car la source de la variable est moins traçable.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # Méthode 1 : GITHUB_OUTPUT (recommandé)
      - name: Définir le tag via output
        id: version
        run: |
          TAG="v1.2.3-$(date +%s)"
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

      - name: Utiliser l'output
        run: echo "Tag : ${{ steps.version.outputs.tag }}"

      # Méthode 2 : GITHUB_ENV
      - name: Définir via variable d'environnement
        run: |
          echo "BUILD_DATE=$(date -u +%Y-%m-%d)" >> "$GITHUB_ENV"

      - name: Utiliser la variable
        run: echo "Date : $BUILD_DATE"
```

La différence fondamentale : `GITHUB_OUTPUT` crée des
valeurs nommées et traçables (on sait quel step les a
produites), tandis que `GITHUB_ENV` crée des variables
globales au job (on ne sait pas facilement d'où elles
viennent quand le job grossit).

```mermaid
graph TD
    subgraph "Job build"
        S1[Step 1<br>Définit output tag] -->|GITHUB_OUTPUT| S2[Step 2<br>Lit steps.version.outputs.tag]
        S1 -->|GITHUB_ENV| S3[Step 3<br>Lit $BUILD_DATE]
        S2 --> S3
    end
    style S1 fill:#f0f0f0
```

<tip>

Privilégiez `GITHUB_OUTPUT` plutôt que `GITHUB_ENV` pour
les valeurs que d'autres steps doivent consommer. Les
outputs sont plus explicites et plus faciles à déboguer
dans les logs.

</tip>

### Exemple pratique {id="exemple-partage-steps"}

Voici un cas concret où un job calcule plusieurs
informations en amont et les utilise en aval :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Calculer les métadonnées
        id: meta
        run: |
          # SHA court pour le tag
          SHA=$(echo "${{ github.sha }}" | cut -c1-7)
          echo "short_sha=$SHA" >> "$GITHUB_OUTPUT"

          # Nom de branche nettoyé (pour le tag Docker)
          BRANCH="${{ github.ref_name }}"
          CLEAN=$(echo "$BRANCH" | sed 's/[^a-zA-Z0-9]/-/g')
          echo "branch=$CLEAN" >> "$GITHUB_OUTPUT"

          # Timestamp
          echo "timestamp=$(date +%s)" >> "$GITHUB_OUTPUT"

      - name: Construire le tag complet
        id: tag
        run: |
          TAG="$BRANCH-$SHA-$TS"
          echo "full_tag=$TAG" >> "$GITHUB_OUTPUT"
          echo "Tag complet : $TAG"
        env:
          BRANCH: ${{ steps.meta.outputs.branch }}
          SHA: ${{ steps.meta.outputs.short_sha }}
          TS: ${{ steps.meta.outputs.timestamp }}

      - name: Build Docker
        run: |
          docker build \
            -t "ghcr.io/owner/app:$TAG" .
        env:
          TAG: ${{ steps.tag.outputs.full_tag }}
```

## Partage entre jobs d'un même workflow

Comment transmettre des données d'un job à un autre au sein
du même workflow ?

Les jobs s'exécutent sur des runners différents. Chaque job
démarre avec un environnement vierge. C'est comme si deux
collègues travaillaient dans deux bureaux séparés : ils ne
peuvent pas simplement poser un post-it sur le bureau de
l'autre. Ils doivent utiliser un canal de communication.

Deux mécanismes principaux existent :

**Les outputs de job** transmettent des valeurs légères
(chaînes de caractères) entre jobs liés par `needs`. Le
job producteur déclare ses outputs, et le job consommateur
y accède via le contexte `needs`.

**Les artefacts** transmettent des fichiers entre jobs.
Ils sont uploadés par un job et downloadés par un autre.
C'est le mécanisme adapté pour les fichiers de build, les
rapports de tests ou tout contenu volumineux.

```mermaid
graph LR
    subgraph "Valeurs légères"
        J1[Job build] -->|"needs.build.outputs.tag"| J2[Job deploy]
    end

    subgraph "Fichiers"
        J3[Job build] -->|"upload-artifact"| A[(Artefact)]
        A -->|"download-artifact"| J4[Job deploy]
    end
```

Voici comment utiliser les outputs entre jobs :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    # Déclarer les outputs du job
    outputs:
      image_tag: ${{ steps.tag.outputs.value }}
      image_digest: ${{ steps.push.outputs.digest }}
    steps:
      - id: tag
        run: echo "value=v1.2.3" >> "$GITHUB_OUTPUT"
      - id: push
        run: echo "digest=sha256:abc123" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Utiliser les outputs du build
        run: |
          echo "Tag : ${{ needs.build.outputs.image_tag }}"
          echo "Digest : $DIGEST"
        env:
          DIGEST: ${{ needs.build.outputs.image_digest }}
```

Et voici comment utiliser les artefacts entre jobs :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm run build

      - name: Uploader le build
        uses: actions/upload-artifact@v4
        with:
          name: app-build
          path: dist/
          retention-days: 1

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Télécharger le build
        uses: actions/download-artifact@v4
        with:
          name: app-build
          path: dist/

      - name: Déployer
        run: |
          ls -la dist/
          echo "Déploiement des fichiers..."
```

<note>

Les outputs de job ne supportent que des **chaînes de
caractères**. Si vous devez transmettre un objet JSON,
utilisez `toJSON()` pour le sérialiser et `fromJSON()` pour
le désérialiser côté consommateur.

</note>

### Exercice 4

Vous avez un workflow avec trois jobs : `lint`, `test` et
`report`. Le job `lint` doit produire le nombre de warnings
trouvés (output `warning_count`). Le job `test` doit produire
le taux de couverture en pourcentage (output `coverage`).
Le job `report`, qui dépend des deux premiers, doit afficher
un résumé dans `GITHUB_STEP_SUMMARY` avec les deux valeurs.

Écrivez ce workflow. Pour simplifier, simulez les valeurs
avec des `echo` (par exemple, `warning_count=3` et
`coverage=87`).

#### Correction exercice 4 {collapsible="true"}

```yaml
# .github/workflows/quality-report.yml
name: Rapport qualité

on:
  push:
    branches: [main]

jobs:
  lint:
    name: Analyse statique
    runs-on: ubuntu-latest
    outputs:
      warning_count: ${{ steps.lint.outputs.warnings }}
    steps:
      - id: lint
        name: Lancer le linter
        run: |
          # Simulation : en réalité, parser la sortie
          # d'ESLint pour extraire le nombre
          echo "warnings=3" >> "$GITHUB_OUTPUT"

  test:
    name: Tests unitaires
    runs-on: ubuntu-latest
    outputs:
      coverage: ${{ steps.cov.outputs.percent }}
    steps:
      - id: cov
        name: Lancer les tests avec couverture
        run: |
          # Simulation : en réalité, parser la sortie
          # de Jest ou NYC
          echo "percent=87" >> "$GITHUB_OUTPUT"

  report:
    name: Rapport de synthèse
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - name: Générer le résumé
        run: |
          cat >> "$GITHUB_STEP_SUMMARY" << EOF
          ## Rapport qualité

          | Métrique | Valeur |
          |---|---|
          | Warnings ESLint | $WARNINGS |
          | Couverture de tests | $COVERAGE % |

          ### Analyse

          $(if [ "$WARNINGS" -eq 0 ]; then
            echo "Aucun warning. Le code est propre."
          else
            echo "**$WARNINGS warning(s)** à corriger."
          fi)

          $(if [ "$COVERAGE" -ge 80 ]; then
            echo "Couverture satisfaisante (>= 80%)."
          else
            echo "**Couverture insuffisante** (< 80%)."
          fi)
          EOF
        env:
          WARNINGS: >-
            ${{ needs.lint.outputs.warning_count }}
          COVERAGE: >-
            ${{ needs.test.outputs.coverage }}
```

Points clés :

1. Les jobs `lint` et `test` sont parallèles (pas de `needs`
   entre eux) car ils sont indépendants.
2. Le job `report` utilise `needs: [lint, test]` pour
   attendre les deux et accéder à leurs outputs.
3. Le résumé inclut une analyse conditionnelle des valeurs
   avec des commandes Bash `if`.

## Partage entre workflows distincts

Comment transmettre des données entre deux workflows
complètement séparés qui ne partagent pas le même fichier
YAML ?

Ce cas est le plus complexe car les workflows distincts
n'ont pas de canal de communication direct. Le mécanisme
dépend de la façon dont les workflows sont liés.

Voici un récapitulatif des stratégies selon le type de
liaison :

| Liaison               | Mécanisme de partage        | Exemple                                 |
|-----------------------|-----------------------------|-----------------------------------------|
| `workflow_call`       | Inputs et outputs natifs    | Tag d'image retourné par le build       |
| `workflow_run`        | Artefacts avec `run-id`     | Fichier de configuration transmis       |
| `repository_dispatch` | Champ `client_payload`      | Données envoyées par un système externe |
| Aucune liaison        | Cache partagé ou API GitHub | Dépendances communes entre exécutions   |

Pour `workflow_call`, le partage est transparent grâce aux
inputs et outputs, comme nous l'avons vu dans la partie 1.

Pour `workflow_run`, vous devez passer par les artefacts.
Le workflow déclencheur uploade un artefact, et le workflow
déclenché le télécharge en spécifiant le `run-id` du
workflow source :

```yaml
# Dans le workflow déclenché via workflow_run
steps:
  - name: Récupérer l'artefact du workflow source
    uses: actions/download-artifact@v4
    with:
      name: build-info
      github-token: ${{ secrets.GITHUB_TOKEN }}
      run-id: ${{ github.event.workflow_run.id }}
```

Pour `repository_dispatch`, les données voyagent dans le
`client_payload` de la requête API, comme vu dans la
partie 3.

Enfin, le **cache** (`actions/cache`) est un mécanisme
transversal qui persiste entre les exécutions d'un même
workflow ou entre workflows du même dépôt. Il est
principalement utilisé pour les dépendances (node_modules,
packages pip), mais peut servir à partager d'autres données
entre exécutions :

```yaml
# Workflow A : écrit dans le cache
- uses: actions/cache/save@v4
  with:
    path: shared-data/
    key: shared-${{ github.sha }}

# Workflow B : lit depuis le cache
- uses: actions/cache/restore@v4
  with:
    path: shared-data/
    key: shared-${{ github.sha }}
```

<warning>

Le cache est partagé entre les branches : une branche peut
lire le cache créé par une autre branche (avec des règles
de priorité). Ne mettez jamais de données sensibles dans le
cache.

</warning>

## Choisir le bon mécanisme : arbre de décision

Face à un besoin de partage de données, comment choisir le
bon mécanisme sans hésitation ?

Voici un arbre de décision qui couvre les cas les plus
courants :

```mermaid
graph TD
    A{Même job ?} -->|Oui| B[GITHUB_OUTPUT<br>ou GITHUB_ENV]
    A -->|Non| C{Même workflow ?}
    C -->|Oui| D{Type de données ?}
    D -->|Valeur simple| E[Job outputs<br>via needs]
    D -->|Fichier| F[Artefacts<br>upload/download]
    C -->|Non| G{Type de liaison ?}
    G -->|workflow_call| H[Inputs / Outputs]
    G -->|workflow_run| I[Artefacts<br>avec run-id]
    G -->|repository_dispatch| J[client_payload]
    G -->|Aucune| K[Cache partagé<br>ou API GitHub]
```

Quelques principes directeurs :

- **Valeur simple** (tag, URL, statut, nombre) : outputs
- **Fichier ou répertoire** (build, rapport, binaire) :
  artefacts
- **Dépendances réutilisables** (node_modules, pip) : cache
- **Données depuis l'extérieur** : payload API

### Exercice 5

Pour chacun des scénarios suivants, indiquez quel mécanisme
de partage de données vous utiliseriez et pourquoi :

1. Transmettre le numéro de version calculé dans un step
   `version` au step suivant `build` dans le même job.
2. Transmettre un fichier `coverage.xml` du job `test` au
   job `sonarqube` dans le même workflow.
3. Retourner l'URL de déploiement d'un workflow réutilisable
   `deploy.yml` au workflow parent `ci.yml`.
4. Transmettre le digest d'une image Docker d'un workflow CI
   à un workflow de scan déclenché par `workflow_run`.
5. Partager les `node_modules` entre deux exécutions
   successives du même workflow.

#### Correction exercice 5 {collapsible="true"}

1. **`GITHUB_OUTPUT`** : même job, valeur simple. Le step
   `version` écrit dans `$GITHUB_OUTPUT` et le step `build`
   lit via `${{ steps.version.outputs.xxx }}`. Pas besoin
   d'artefact pour une simple chaîne.

2. **Artefacts** (`upload-artifact` + `download-artifact`) :
   même workflow mais jobs différents, et la donnée est un
   fichier. Le job `test` uploade `coverage.xml`, le job
   `sonarqube` le télécharge.

3. **Outputs de `workflow_call`** : le workflow réutilisable
   déclare un output dans sa section `on: workflow_call:
   outputs:`, et le workflow parent y accède via
   `needs.deploy.outputs.deploy_url`.

4. **Artefacts avec `run-id`** : workflows distincts liés
   par `workflow_run`. Le workflow CI uploade un artefact
   contenant le digest. Le workflow de scan le télécharge
   avec `run-id: ${{ github.event.workflow_run.id }}`.

5. **Cache** (`actions/cache`) : entre exécutions du même
   workflow, pour des données réutilisables. La clé de cache
   basée sur `hashFiles('package-lock.json')` garantit que
   le cache est invalidé quand les dépendances changent.

## Exercice final

Vous devez concevoir l'architecture de partage de données
pour un pipeline CI/CD complet. Le pipeline est composé de
trois workflows :

- `ci.yml` (déclenché sur push) : lint, tests, et build
  d'une image Docker avec tag basé sur le SHA du commit
- `security.yml` (déclenché via `workflow_run` après `ci.yml`) :
  scan de l'image Docker avec Trivy
- `deploy.yml` (workflow réutilisable appelé par `ci.yml`) :
  déploiement sur un environnement passé en input

Pour chaque flux de données ci-dessous, précisez le
mécanisme utilisé et écrivez le code YAML correspondant :

1. Le job `build` de `ci.yml` doit transmettre le tag de
   l'image au job qui appelle `deploy.yml`
2. `ci.yml` doit transmettre le tag de l'image et le digest
   au workflow `security.yml`
3. `ci.yml` doit passer l'environnement `"staging"` et le
   tag de l'image à `deploy.yml`
4. `deploy.yml` doit retourner l'URL de déploiement à
   `ci.yml`

### Correction exercice final {collapsible="true"}

**Flux 1 : tag du build vers le job d'appel (même workflow)**

Mécanisme : **outputs de job** via `needs`.

```yaml
# ci.yml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.tag.outputs.value }}
      image_digest: ${{ steps.push.outputs.digest }}
    steps:
      - id: tag
        run: |
          echo "value=${{ github.sha }}" >> "$GITHUB_OUTPUT"
      - id: push
        run: |
          echo "digest=sha256:abc..." >> "$GITHUB_OUTPUT"

  call-deploy:
    needs: build
    uses: ./.github/workflows/deploy.yml
    with:
      environment: staging
      image_tag: ${{ needs.build.outputs.image_tag }}
```

**Flux 2 : tag et digest vers security.yml (workflow_run)**

Mécanisme : **artefacts** avec `run-id`.

Dans `ci.yml`, le job `build` uploade un artefact :

```yaml
  build:
    # ... (steps précédents)
    steps:
      # ... (build et push)
      - name: Sauvegarder les métadonnées
        run: |
          mkdir -p build-meta
          echo "${{ steps.tag.outputs.value }}" \
            > build-meta/tag.txt
          echo "${{ steps.push.outputs.digest }}" \
            > build-meta/digest.txt

      - uses: actions/upload-artifact@v4
        with:
          name: build-meta
          path: build-meta/
          retention-days: 1
```

Dans `security.yml`, le workflow récupère l'artefact :

```yaml
# security.yml
name: Scan de sécurité

on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]

jobs:
  scan:
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer les métadonnées
        uses: actions/download-artifact@v4
        with:
          name: build-meta
          github-token: ${{ secrets.GITHUB_TOKEN }}
          run-id: >-
            ${{ github.event.workflow_run.id }}

      - name: Lire les valeurs
        id: info
        run: |
          TAG=$(cat build-meta/tag.txt)
          DIGEST=$(cat build-meta/digest.txt)
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"
          echo "digest=$DIGEST" >> "$GITHUB_OUTPUT"

      - name: Scanner l'image
        run: |
          echo "Scan de ghcr.io/owner/app@$DIGEST"
        env:
          DIGEST: ${{ steps.info.outputs.digest }}
```

**Flux 3 : environnement et tag vers deploy.yml
(workflow_call)**

Mécanisme : **inputs** de `workflow_call`.

Le workflow réutilisable déclare ses inputs :

```yaml
# deploy.yml
name: Déploiement

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      image_tag:
        required: true
        type: string
    outputs:
      deploy_url:
        description: "URL de déploiement"
        value: ${{ jobs.deploy.outputs.url }}
```

L'appel depuis `ci.yml` (déjà montré dans le flux 1) :

```yaml
  call-deploy:
    needs: build
    uses: ./.github/workflows/deploy.yml
    with:
      environment: staging
      image_tag: ${{ needs.build.outputs.image_tag }}
```

**Flux 4 : URL de déploiement retournée (workflow_call
outputs)**

Mécanisme : **outputs** de `workflow_call`.

Dans `deploy.yml` :

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    outputs:
      url: ${{ steps.deploy.outputs.url }}
    steps:
      - id: deploy
        name: Déployer
        run: |
          URL="https://$ENV.example.com"
          echo "url=$URL" >> "$GITHUB_OUTPUT"
        env:
          ENV: ${{ inputs.environment }}
```

Dans `ci.yml`, le job suivant peut lire l'URL :

```yaml
  notify:
    needs: call-deploy
    runs-on: ubuntu-latest
    steps:
      - name: Afficher l'URL
        run: |
          echo "Déployé sur : $URL"
        env:
          URL: >-
            ${{ needs.call-deploy.outputs.deploy_url }}
```

Voici le schéma complet des flux de données :

```mermaid
graph TD
    subgraph "ci.yml"
        B[Job build] -->|"outputs (tag, digest)"| CD[Job call-deploy]
        B -->|"artefact build-meta"| UP[(Upload)]
        CD -->|"outputs (deploy_url)"| N[Job notify]
    end

    subgraph "deploy.yml (réutilisable)"
        CD -->|"inputs (env, tag)"| D[Job deploy]
        D -->|"outputs (url)"| CD
    end

    subgraph "security.yml (workflow_run)"
        UP -->|"download avec run-id"| S[Job scan]
    end
```

## Conclusion de la partie

Vous maîtrisez maintenant l'ensemble des mécanismes de
partage de données dans GitHub Actions. Des simples outputs
entre steps (`GITHUB_OUTPUT`) aux artefacts entre workflows
distincts, en passant par les outputs de jobs et les inputs
de `workflow_call`, chaque mécanisme a sa portée et son cas
d'usage. L'arbre de décision présenté dans cette partie vous
permet de choisir le bon outil sans hésitation. Avec les
quatre parties de ce module, vous disposez de tous les outils
pour architecturer un pipeline CI/CD modulaire, maintenable et
efficace.
