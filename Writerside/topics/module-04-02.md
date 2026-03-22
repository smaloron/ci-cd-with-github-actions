# Chaîner des workflows avec workflow_run

## Introduction

Dans la partie précédente, vous avez découvert `workflow_call`, qui
crée une relation parent-enfant explicite entre workflows. Mais que
faire quand deux workflows doivent rester indépendants tout en
réagissant l'un à l'autre ?

Pensez à un système de surveillance incendie dans un immeuble. Le
détecteur de fumée et le système d'arrosage sont deux systèmes
indépendants, conçus et maintenus séparément. Pourtant, quand le
détecteur se déclenche, l'arrosage démarre automatiquement. Il n'y
a pas de relation parent-enfant : le détecteur ne "contrôle" pas
l'arrosage, il émet un signal auquel l'arrosage réagit.

C'est exactement le rôle de `workflow_run` dans GitHub Actions : un
workflow réagit à la fin d'un autre workflow, sans que le premier
ait connaissance du second. Cette partie vous montrera quand et
comment utiliser ce mécanisme de chaînage par événement.

## Le principe de workflow_run

Avez-vous déjà configuré une règle de messagerie du type "quand je
reçois un email de tel expéditeur, le déplacer dans tel dossier" ?
Le mécanisme `workflow_run` fonctionne sur le même principe : un
workflow s'abonne aux événements de complétion d'un autre workflow.

Concrètement, un workflow déclare dans son bloc `on` qu'il souhaite
être déclenché quand un workflow spécifique (identifié par son
`name`) se termine. Il peut filtrer par type d'événement (`completed`,
`requested`) et par branche.

Voici la différence fondamentale avec `workflow_call` :

```mermaid
flowchart LR
    subgraph workflow_call
        direction TB
        A1[Workflow appelant] -->|"uses (synchrone)"| B1[Workflow réutilisable]
        B1 -->|outputs| A1
    end

    subgraph workflow_run
        direction TB
        A2[Workflow CI] -->|"termine"| E["Événement<br>workflow_run"]
        E -->|"déclenche"| B2[Workflow CD]
    end
```

Avec `workflow_call`, le workflow appelant attend la fin du workflow
réutilisable avant de continuer. C'est une relation synchrone.
Avec `workflow_run`, les deux workflows sont des entités séparées.
Le premier ne sait même pas que le second existe. Le second réagit
à un événement, pas à un appel.

Cette indépendance a des conséquences importantes. Le workflow
déclenché par `workflow_run` s'exécute dans un contexte différent :
il a ses propres permissions, son propre `GITHUB_TOKEN`, et il ne
partage pas directement les outputs du workflow déclencheur. Pour
récupérer des données du premier workflow, il faut passer par les
artefacts.

### Syntaxe et configuration

La déclaration d'un workflow déclenché par `workflow_run` se fait
dans le bloc `on` :

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]
```

Trois paramètres configurent le déclenchement :

`workflows` est une liste de noms de workflows (la valeur du champ
`name`, pas le nom du fichier). Quand l'un de ces workflows se
termine, le workflow courant est déclenché. Attention : c'est le
`name` du workflow, pas le nom du fichier YAML. Si votre workflow
CI s'appelle "CI Pipeline" dans son champ `name`, c'est cette
chaîne qu'il faut utiliser.

`types` accepte deux valeurs : `completed` (le workflow s'est
terminé, qu'il ait réussi ou échoué) et `requested` (le workflow
a été demandé, c'est-à-dire mis en file d'attente). Dans la très
grande majorité des cas, vous utiliserez `completed`.

`branches` filtre sur la branche qui a déclenché le workflow
**source**. Si le workflow CI a été lancé par un push sur `main`,
et que vous filtrez sur `branches: [main]`, le workflow CD sera
déclenché.

<warning>

Le type `completed` ne signifie pas "réussi". Un workflow qui
échoue déclenche aussi l'événement `completed`. C'est pourquoi il
est crucial de vérifier la conclusion du workflow déclencheur avec
une condition `if`, comme nous le verrons juste après.
</warning>

### Vérifier le résultat du workflow déclencheur

Puisque `completed` inclut les échecs, vous devez toujours vérifier
la conclusion du workflow parent avant d'agir :

```yaml
jobs:
  deploy:
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Déployer
        run: echo "Le workflow CI a réussi, on déploie"
```

Le contexte `github.event.workflow_run` contient de nombreuses
informations sur le workflow déclencheur :

```yaml
steps:
  - name: Informations du workflow parent
    run: |
      echo "Nom : ${{ github.event.workflow_run.name }}"
      echo "Conclusion : $WR_CONCLUSION"
      echo "Branche : $WR_BRANCH"
      echo "SHA : $WR_SHA"
      echo "Run ID : $WR_ID"
    env:
      WR_CONCLUSION: >-
        ${{ github.event.workflow_run.conclusion }}
      WR_BRANCH: >-
        ${{ github.event.workflow_run.head_branch }}
      WR_SHA: >-
        ${{ github.event.workflow_run.head_sha }}
      WR_ID: >-
        ${{ github.event.workflow_run.id }}
```

### Récupérer les artefacts du workflow parent

Un cas d'usage très fréquent : le workflow CI produit un artefact
(un build, un rapport, une image) et le workflow CD doit le
récupérer. Comme les deux workflows ne partagent pas de contexte
d'exécution, il faut utiliser les artefacts avec le `run-id` du
workflow parent.

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]

jobs:
  deploy:
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Télécharger l'artefact du CI
        uses: actions/download-artifact@v4
        with:
          name: build-output
          github-token: ${{ secrets.GITHUB_TOKEN }}
          run-id: ${{ github.event.workflow_run.id }}

      - name: Lister les fichiers récupérés
        run: ls -la build-output/

      - name: Déployer
        run: echo "Déploiement des fichiers..."
```

Le paramètre `run-id` est la clé : il indique à l'action
`download-artifact` d'aller chercher l'artefact dans l'exécution
du workflow parent, et non dans l'exécution courante. Sans ce
paramètre, l'action chercherait un artefact produit par le
workflow actuel et ne trouverait rien.

```mermaid
sequenceDiagram
    participant CI as Workflow CI
    participant GH as GitHub (stockage)
    participant CD as Workflow CD

    CI->>GH: upload-artifact (build-output)
    CI->>GH: Statut : completed (success)
    GH->>CD: Événement workflow_run
    CD->>CD: Vérifie conclusion == success
    CD->>GH: download-artifact (run-id du CI)
    GH-->>CD: Fichiers de build-output
    CD->>CD: Déploiement
```

#### Exemple pratique {id="exemple-pratique-workflow-run"}

Voici un scénario complet et réaliste. Le workflow CI lance les
tests et produit un rapport de couverture. Le workflow de
notification, séparé, récupère ce rapport et envoie un résumé.

Workflow CI qui produit l'artefact :

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Installer et tester
        run: |
          npm ci
          npm test -- --coverage

      - name: Sauvegarder le rapport
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 3
```

Workflow de notification déclenché par le CI :

```yaml
# .github/workflows/notify-coverage.yml
name: Notification couverture

on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]

jobs:
  notify:
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer le rapport
        uses: actions/download-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          github-token: ${{ secrets.GITHUB_TOKEN }}
          run-id: ${{ github.event.workflow_run.id }}

      - name: Résumer la couverture
        run: |
          echo "## Rapport de couverture" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Branche : $WR_BRANCH" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Commit : $WR_SHA" \
            >> "$GITHUB_STEP_SUMMARY"
          if [ -f coverage/coverage-summary.json ]; then
            echo "Fichier trouvé" \
              >> "$GITHUB_STEP_SUMMARY"
          fi
        env:
          WR_BRANCH: >-
            ${{ github.event.workflow_run.head_branch }}
          WR_SHA: >-
            ${{ github.event.workflow_run.head_sha }}
```

L'intérêt de cette séparation : l'équipe QA peut modifier le
workflow de notification sans toucher au workflow CI, et
inversement. Chaque workflow a sa propre responsabilité.

#### Exercice 2

Vous avez un workflow CI nommé "Tests" qui s'exécute sur les pull
requests et les push sur `main`. Ce workflow produit un artefact
`test-results` contenant les résultats des tests.

Écrivez un workflow `publish-results.yml` qui :

1. Se déclenche quand le workflow "Tests" se termine sur `main`
2. Ne s'exécute que si le workflow "Tests" a réussi
3. Récupère l'artefact `test-results`
4. Affiche un résumé dans `GITHUB_STEP_SUMMARY` avec le nom de
   la branche et le SHA du commit

##### Correction exercice 2 {collapsible="true"}

```yaml
# .github/workflows/publish-results.yml
name: Publication des résultats

on:
  workflow_run:
    workflows: ["Tests"]
    types: [completed]
    branches: [main]

jobs:
  publish:
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer les résultats
        uses: actions/download-artifact@v4
        with:
          name: test-results
          path: results/
          github-token: ${{ secrets.GITHUB_TOKEN }}
          run-id: ${{ github.event.workflow_run.id }}

      - name: Publier le résumé
        run: |
          echo "## Résultats des tests" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Branche** : $WR_BRANCH" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "- **Commit** : $WR_SHA" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "- **Run ID** : $WR_ID" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "### Fichiers récupérés" \
            >> "$GITHUB_STEP_SUMMARY"
          ls results/ >> "$GITHUB_STEP_SUMMARY"
        env:
          WR_BRANCH: >-
            ${{ github.event.workflow_run.head_branch }}
          WR_SHA: >-
            ${{ github.event.workflow_run.head_sha }}
          WR_ID: >-
            ${{ github.event.workflow_run.id }}
```

Les points essentiels de cette correction :

1. La condition `if` sur `conclusion == 'success'` est
   indispensable car `completed` inclut aussi les échecs.

2. Le `run-id` récupéré depuis
   `github.event.workflow_run.id` permet de cibler les artefacts
   du bon workflow.

3. Le contexte `github.event.workflow_run` donne accès à toutes
   les métadonnées du workflow déclencheur.

### Quand choisir workflow_run plutôt que workflow_call

Le choix entre `workflow_call` et `workflow_run` dépend de la
relation que vous souhaitez entre vos workflows :

| Critère              | workflow_call        | workflow_run          |
|----------------------|----------------------|-----------------------|
| Relation             | Parent-enfant        | Observateur           |
| Couplage             | Fort (synchrone)     | Faible (événementiel) |
| Partage de données   | Outputs directs      | Via artefacts         |
| Équipes              | Même équipe          | Équipes différentes   |
| Contexte de sécurité | Hérité de l'appelant | Propre au workflow    |
| Débogage             | Plus simple          | Plus complexe         |

Utilisez `workflow_call` quand vous voulez factoriser du code
commun et que le workflow appelant a besoin des résultats
immédiatement. Utilisez `workflow_run` quand les workflows
doivent rester indépendants, gérés par des équipes différentes,
ou quand le second workflow a besoin de permissions différentes.

## Exercice final

Vous travaillez dans une entreprise où l'équipe Backend gère un
workflow CI et l'équipe DevOps gère le déploiement. Les deux
équipes ne veulent pas modifier le workflow de l'autre.

Le workflow CI (nommé "Backend CI") lance les tests et produit
deux artefacts : `api-build` (le build de l'API) et
`db-migrations` (les scripts de migration de base de données).

Créez le workflow de déploiement qui :

1. Se déclenche après "Backend CI" sur la branche `main`
2. Vérifie que le CI a réussi
3. Récupère les deux artefacts
4. Exécute les migrations de base de données (simulé avec un
   `echo`)
5. Déploie l'API (simulé avec un `echo`)
6. Produit un résumé complet dans `GITHUB_STEP_SUMMARY`

Attention : les migrations doivent être exécutées avant le
déploiement de l'API.

### Correction exercice final {collapsible="true"}

```yaml
# .github/workflows/deploy-backend.yml
name: Deploy Backend

on:
  workflow_run:
    workflows: ["Backend CI"]
    types: [completed]
    branches: [main]

jobs:
  download-artifacts:
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer le build API
        uses: actions/download-artifact@v4
        with:
          name: api-build
          path: api-build/
          github-token: ${{ secrets.GITHUB_TOKEN }}
          run-id: ${{ github.event.workflow_run.id }}

      - name: Récupérer les migrations
        uses: actions/download-artifact@v4
        with:
          name: db-migrations
          path: db-migrations/
          github-token: ${{ secrets.GITHUB_TOKEN }}
          run-id: ${{ github.event.workflow_run.id }}

      - name: Re-uploader pour les jobs suivants
        uses: actions/upload-artifact@v4
        with:
          name: deploy-bundle
          path: |
            api-build/
            db-migrations/

  migrate:
    needs: download-artifacts
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: deploy-bundle

      - name: Exécuter les migrations
        run: |
          echo "Exécution des migrations..."
          ls db-migrations/
          echo "Migrations terminées"

  deploy-api:
    needs: migrate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: deploy-bundle

      - name: Déployer l'API
        run: |
          echo "Déploiement de l'API..."
          ls api-build/
          echo "API déployée"

      - name: Résumé du déploiement
        run: |
          {
            echo "## Déploiement Backend"
            echo ""
            echo "- **CI Run** : $WR_ID"
            echo "- **Branche** : $WR_BRANCH"
            echo "- **Commit** : $WR_SHA"
            echo ""
            echo "### Étapes"
            echo "1. Migrations : OK"
            echo "2. Déploiement API : OK"
          } >> "$GITHUB_STEP_SUMMARY"
        env:
          WR_ID: >-
            ${{ github.event.workflow_run.id }}
          WR_BRANCH: >-
            ${{ github.event.workflow_run.head_branch }}
          WR_SHA: >-
            ${{ github.event.workflow_run.head_sha }}
```

Les points importants de cette correction :

1. Le premier job récupère les artefacts du workflow parent (via
   `run-id`) puis les re-uploade. C'est nécessaire car les
   artefacts téléchargés avec un `run-id` ne sont pas directement
   disponibles pour les autres jobs du workflow courant.

2. La chaîne `download-artifacts` -> `migrate` -> `deploy-api`
   garantit l'ordre : les migrations passent avant le déploiement.

3. Le résumé `GITHUB_STEP_SUMMARY` fournit une trace lisible du
   déploiement sans avoir à fouiller les logs.

## Conclusion de la partie

Le mécanisme `workflow_run` permet de chaîner des workflows tout
en préservant leur indépendance. Le workflow déclenché réagit à un
événement de complétion, vérifie le résultat, et peut récupérer
les artefacts du workflow source via son `run-id`. C'est l'outil
idéal quand des équipes différentes gèrent des pipelines connectés.

Le piège principal est d'oublier la vérification de `conclusion` :
sans elle, votre workflow de déploiement se déclenchera même quand
le CI échoue. La prochaine partie aborde un troisième mécanisme :
le déclenchement de workflows depuis l'extérieur via l'API.
