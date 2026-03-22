# Gestion des échecs

## Introduction

Un cuisinier expérimenté ne se distingue pas par le fait
qu'il ne rate jamais un plat, mais par la façon dont il
réagit quand quelque chose tourne mal. Il a un plan B pour
chaque situation : un fond de sauce de secours, une technique
de rattrapage, un protocole de remplacement. De la même
manière, un bon pipeline CI/CD ne se distingue pas par
l'absence d'échecs, mais par sa capacité à les détecter, les
communiquer et les résoudre rapidement.

Les échecs de pipeline sont inévitables. Un test qui échoue
après une régression, un registre Docker temporairement
indisponible, un health check qui timeout après un
déploiement. Ce qui fait la différence entre une équipe qui
perd des heures et une équipe qui résout en minutes, c'est
la qualité de la gestion des échecs dans le pipeline. Dans
cette partie, vous allez apprendre à transformer vos
pipelines en systèmes résilients qui savent échouer
proprement.

### Notifier en cas d'échec avec `if: failure()`

Quand un pipeline échoue à 3 heures du matin sur un merge
automatique, qui est au courant ? Si la réponse est "personne
jusqu'au lendemain matin", votre gestion des échecs est
insuffisante.

GitHub Actions fournit plusieurs fonctions de statut
utilisables dans les conditions `if:`. La plus importante
pour la gestion des échecs est `failure()`. Elle retourne
`true` quand au moins un job dont dépend le job courant
(via `needs:`) a échoué.

Voici les quatre fonctions de statut disponibles :

| Fonction | Retourne `true` quand... |
|---|---|
| `success()` | Tous les jobs précédents ont réussi (défaut) |
| `failure()` | Au moins un job précédent a échoué |
| `always()` | Toujours, quel que soit le statut |
| `cancelled()` | Le workflow a été annulé |

La distinction entre `failure()` et `always()` est
importante. Utilisez `failure()` pour les actions de
récupération et de notification d'erreur. Réservez
`always()` aux actions de nettoyage qui doivent
s'exécuter dans tous les cas (libérer des ressources,
supprimer des fichiers temporaires).

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npx eslint .

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: docker build -t app .

  # Ce job ne s'exécute que si un job a échoué
  notify-failure:
    name: Notifier l'équipe en cas d'échec
    needs: [lint, test, build]
    if: failure()
    runs-on: ubuntu-latest
    steps:
      - name: Envoyer une notification Slack
        env:
          SLACK_WEBHOOK: >-
            ${{ secrets.SLACK_WEBHOOK_URL }}
        run: |
          curl -X POST "$SLACK_WEBHOOK" \
            -H 'Content-type: application/json' \
            -d '{
              "text": "Pipeline en échec sur ${{
                github.repository
              }} (branche ${{
                github.ref_name
              }}). Auteur: ${{
                github.actor
              }}. Voir: ${{
                github.server_url
              }}/${{
                github.repository
              }}/actions/runs/${{
                github.run_id
              }}"
            }'
```

```mermaid
flowchart TD
    A[lint] --> D{Résultat ?}
    B[test] --> D
    C[build] --> D

    D -->|Tous OK| E[Fin normale]
    D -->|Au moins 1 échec| F[notify-failure]
    F --> G[Notification Slack]
```

Notez que le job `notify-failure` déclare `needs` sur tous
les jobs du pipeline. C'est nécessaire pour que `failure()`
puisse détecter l'échec de n'importe lequel d'entre eux.
Sans `needs`, le job de notification s'exécuterait en
parallèle des autres et ne pourrait pas connaître leur
statut.

#### Exemple pratique {id="exemple-pratique-notification"}

Voici un exemple plus élaboré qui inclut des informations
de contexte dans la notification :

```yaml
  notify-failure:
    name: Alerter en cas d'échec
    needs: [lint, test, build, deploy]
    if: failure()
    runs-on: ubuntu-latest
    steps:
      - name: Identifier le job en échec
        id: failed
        run: |
          FAILED_JOBS=""
          if [ "${{ needs.lint.result }}" \
            = "failure" ]; then
            FAILED_JOBS="lint"
          fi
          if [ "${{ needs.test.result }}" \
            = "failure" ]; then
            FAILED_JOBS="$FAILED_JOBS test"
          fi
          if [ "${{ needs.build.result }}" \
            = "failure" ]; then
            FAILED_JOBS="$FAILED_JOBS build"
          fi
          if [ "${{ needs.deploy.result }}" \
            = "failure" ]; then
            FAILED_JOBS="$FAILED_JOBS deploy"
          fi
          echo "jobs=$FAILED_JOBS" \
            >> "$GITHUB_OUTPUT"

      - name: Envoyer l'alerte
        env:
          SLACK_WEBHOOK: >-
            ${{ secrets.SLACK_WEBHOOK_URL }}
        run: |
          curl -X POST "$SLACK_WEBHOOK" \
            -H 'Content-type: application/json' \
            -d "{
              \"text\": \"Jobs en échec : ${{
                steps.failed.outputs.jobs
              }}\"
            }"
```

Ce script identifie précisément quels jobs ont échoué en
inspectant `needs.<job>.result` pour chacun. L'information
est ensuite transmise dans la notification pour que l'équipe
sache immédiatement où regarder.

#### Exercice 1

Écrivez un job de notification qui s'exécute en cas d'échec
d'un pipeline de déploiement et qui envoie un email via
l'action `dawidd6/action-send-mail`. Le message doit
inclure le nom du dépôt, la branche concernée, l'auteur
du commit, et un lien vers l'exécution du workflow.

##### Correction exercice 1 {collapsible="true"}

```yaml
  notify-email:
    name: Notification email en cas d'échec
    needs: [build, deploy]
    if: failure()
    runs-on: ubuntu-latest
    steps:
      - name: Envoyer un email d'alerte
        uses: dawidd6/action-send-mail@v3
        with:
          server_address: smtp.gmail.com
          server_port: 587
          username: >-
            ${{ secrets.MAIL_USERNAME }}
          password: >-
            ${{ secrets.MAIL_PASSWORD }}
          subject: >-
            Pipeline en échec - ${{
              github.repository
            }}
          to: equipe-dev@example.com
          from: ci-bot@example.com
          body: |
            Le pipeline CI/CD a échoué.

            Dépôt : ${{ github.repository }}
            Branche : ${{ github.ref_name }}
            Auteur : ${{ github.actor }}
            Commit : ${{ github.sha }}

            Voir les logs :
            ${{ github.server_url }}/${{
              github.repository
            }}/actions/runs/${{
              github.run_id
            }}
```

Les secrets SMTP sont passés via `secrets` pour ne jamais
apparaître dans les logs. Le lien vers l'exécution est
construit dynamiquement grâce aux contextes GitHub.

### Produire des résumés lisibles avec `GITHUB_STEP_SUMMARY`

Avez-vous déjà passé 10 minutes à fouiller dans les logs
d'un workflow pour comprendre pourquoi il a échoué ? Les
logs bruts sont verbeux, techniques, et souvent noyés dans
des informations de diagnostic inutiles.

La variable `GITHUB_STEP_SUMMARY` permet de publier un
résumé en Markdown directement visible dans la page de
l'exécution du workflow, sans avoir à ouvrir les logs
détaillés. C'est l'équivalent d'un tableau de bord pour
chaque exécution.

```yaml
steps:
  - name: Lancer les tests
    id: tests
    run: |
      npm test -- --json > test-results.json \
        2>&1 || true

  - name: Publier le résumé des tests
    if: always()
    run: |
      echo "## Résultats des tests" \
        >> "$GITHUB_STEP_SUMMARY"
      echo "" >> "$GITHUB_STEP_SUMMARY"

      TOTAL=$(jq '.numTotalTests' \
        test-results.json)
      PASSED=$(jq '.numPassedTests' \
        test-results.json)
      FAILED=$(jq '.numFailedTests' \
        test-results.json)

      echo "| Métrique | Valeur |" \
        >> "$GITHUB_STEP_SUMMARY"
      echo "|---|---|" \
        >> "$GITHUB_STEP_SUMMARY"
      echo "| Total | $TOTAL |" \
        >> "$GITHUB_STEP_SUMMARY"
      echo "| Réussis | $PASSED |" \
        >> "$GITHUB_STEP_SUMMARY"
      echo "| Échoués | $FAILED |" \
        >> "$GITHUB_STEP_SUMMARY"

      if [ "$FAILED" -gt 0 ]; then
        echo "" >> "$GITHUB_STEP_SUMMARY"
        echo "### Tests en échec" \
          >> "$GITHUB_STEP_SUMMARY"
        jq -r \
          '.testResults[]
            .assertionResults[]
            | select(.status=="failed")
            | "- \(.fullName)"' \
          test-results.json \
          >> "$GITHUB_STEP_SUMMARY"
      fi
```

Le résumé s'affiche directement sur la page du workflow run
dans GitHub, dans une section dédiée. Il supporte tout le
Markdown standard : titres, tableaux, listes, liens, et
même des images.

Pensez à utiliser `GITHUB_STEP_SUMMARY` de manière
systématique pour les informations clés : résultats de
tests, taille de l'image Docker construite, URL de
déploiement, résultats de scan de sécurité. Cela transforme
la page du workflow d'un mur de logs en un rapport concis.

### `continue-on-error` pour les étapes non bloquantes

Certaines étapes d'un pipeline sont importantes mais ne
doivent pas bloquer la suite en cas d'échec. L'upload d'un
rapport de couverture, l'envoi d'une notification, ou la
mise à jour d'un badge de statut sont des exemples typiques.
Si le serveur de couverture est temporairement indisponible,
il serait absurde de bloquer un déploiement critique.

L'option `continue-on-error: true` permet de marquer un step
ou un job comme non bloquant. Le step s'exécute normalement,
et s'il échoue, le workflow continue sans considérer cela
comme un échec global.

```yaml
steps:
  - name: Lancer les tests
    run: npm test

  # Non bloquant : l'upload de couverture
  # ne doit pas bloquer le pipeline
  - name: Uploader la couverture
    if: always()
    continue-on-error: true
    uses: actions/upload-artifact@v4
    with:
      name: coverage
      path: coverage/

  # Non bloquant : la notification n'est
  # pas critique
  - name: Notifier Slack du succès
    continue-on-error: true
    env:
      SLACK_WEBHOOK: >-
        ${{ secrets.SLACK_WEBHOOK_URL }}
    run: |
      curl -X POST "$SLACK_WEBHOOK" \
        -H 'Content-type: application/json' \
        -d '{"text": "Tests OK"}'

  # Bloquant : le build doit réussir
  - name: Build de l'application
    run: npm run build
```

Attention à ne pas abuser de `continue-on-error`. Si vous
l'utilisez sur des étapes critiques (tests, lint, build),
vous masquez des échecs réels et votre pipeline perd sa
raison d'être. La règle est : `continue-on-error` uniquement
pour les étapes de reporting, notification et nettoyage.

#### Exercice 2

Le pipeline suivant a un problème : si l'upload du rapport
de couverture échoue (ce qui arrive parfois à cause de
limites de taux), tout le pipeline est marqué comme échoué
et le déploiement est bloqué. Corrigez le problème sans
perdre la visibilité sur les échecs d'upload.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm test
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  deploy:
    needs: test
    runs-on: [self-hosted, deploy]
    steps:
      - run: docker compose up -d
```

##### Correction exercice 2 {collapsible="true"}

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Lancer les tests
        run: npm test

      - name: Uploader le rapport de couverture
        if: always()
        continue-on-error: true
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

      - name: Signaler l'échec d'upload
        if: >-
          steps.upload.outcome == 'failure'
        run: |
          echo "::warning::L'upload du rapport \
            de couverture a échoué"
          echo "## Avertissement" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "L'upload du rapport de couverture \
            a échoué. Les tests ont réussi." \
            >> "$GITHUB_STEP_SUMMARY"

  deploy:
    needs: test
    runs-on: [self-hosted, linux, deploy]
    steps:
      - name: Deployer l'application
        run: docker compose up -d
```

L'ajout de `continue-on-error: true` et `if: always()` sur
le step d'upload garantit que son échec ne bloque pas le
pipeline. Le step suivant utilise une annotation `::warning::`
pour signaler le problème dans les logs sans le traiter
comme une erreur. Le résumé `GITHUB_STEP_SUMMARY` documente
l'incident pour quiconque consulte l'exécution.

### Stratégie de rollback

Que se passe-t-il quand votre déploiement réussit
techniquement (les conteneurs démarrent) mais que
l'application ne fonctionne pas correctement (le health
check passe mais une fonctionnalité critique est cassée) ?
Vous avez besoin d'un mécanisme de rollback : revenir à la
version précédente rapidement et de manière fiable.

La stratégie la plus simple avec Docker Compose et GHCR
consiste à conserver le tag de la dernière version stable et
à pouvoir le redéployer à la demande via `workflow_dispatch`.

```yaml
name: Rollback

on:
  workflow_dispatch:
    inputs:
      target_tag:
        description: >-
          Tag de l'image à redéployer
          (ex: abc1234)
        required: true
        type: string

jobs:
  rollback:
    name: Rollback vers une version précédente
    runs-on: [self-hosted, linux, deploy]
    environment:
      name: production
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Redéployer la version cible
        env:
          IMAGE_TAG: >-
            ${{ inputs.target_tag }}
        run: |
          docker compose pull
          docker compose up -d \
            --remove-orphans

      - name: Vérifier la santé
        run: |
          sleep 10
          curl --fail --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health

      - name: Confirmer le rollback
        run: |
          echo "## Rollback effectué" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "Version déployée : \
            ${{ inputs.target_tag }}" \
            >> "$GITHUB_STEP_SUMMARY"
```

Ce workflow est déclenché manuellement via l'interface
GitHub Actions. L'opérateur saisit le tag de l'image à
redéployer, le workflow tire cette version depuis GHCR et
la déploie. Le health check confirme que l'application
fonctionne.

Pour que cette stratégie fonctionne, il faut que vos images
Docker soient taguées de manière traçable (par SHA de commit
ou numéro de version) et conservées dans le registre
suffisamment longtemps. Ne supprimez pas les anciennes
images automatiquement sans garder au moins les 5 à 10
dernières versions.

## Exercice final

Votre équipe déploie une application web en production via
GitHub Actions et Docker Compose. Actuellement, quand le
déploiement échoue, personne n'est prévenu et il n'existe
aucun mécanisme de rollback. Le health check est un simple
`curl` sans retry.

Écrivez deux workflows complets :

Un workflow de déploiement (`cd.yml`) qui inclut un health
check robuste avec retries, une notification Slack en cas
d'échec, et un résumé de déploiement via
`GITHUB_STEP_SUMMARY`.

Un workflow de rollback (`rollback.yml`) déclenché
manuellement, qui permet de revenir à n'importe quelle
version précédente et qui vérifie la santé de l'application
après le rollback.

### Correction exercice final {collapsible="true"}

**Workflow de déploiement :**

```yaml
# .github/workflows/cd.yml
name: Deploiement continu

on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']

permissions:
  contents: read

jobs:
  build:
    name: Build et push
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    outputs:
      image_tag: ${{ github.sha }}
    steps:
      - uses: actions/checkout@v6

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: >-
            ghcr.io/${{
              github.repository
            }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    name: Deploiement production
    needs: build
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Deployer
        env:
          IMAGE_TAG: >-
            ${{ needs.build.outputs.image_tag }}
        run: |
          docker compose pull
          docker compose up -d \
            --remove-orphans
          docker image prune -f

      - name: Vérifier la santé
        id: health
        run: |
          sleep 15
          HTTP_CODE=$(curl -s -o /dev/null \
            -w '%{http_code}' \
            --retry 5 --retry-delay 5 \
            --retry-all-errors \
            http://localhost:3000/health)
          if [ "$HTTP_CODE" != "200" ]; then
            echo "Health check échoué: $HTTP_CODE"
            exit 1
          fi
          echo "Health check OK"

      - name: Résumé du déploiement
        if: success()
        run: |
          echo "## Deploiement réussi" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "| Info | Valeur |" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "|---|---|" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "| Image | \`${{
            needs.build.outputs.image_tag
          }}\` |" >> "$GITHUB_STEP_SUMMARY"
          echo "| Auteur | ${{
            github.actor
          }} |" >> "$GITHUB_STEP_SUMMARY"
          echo "| Date | $(date -u) |" \
            >> "$GITHUB_STEP_SUMMARY"

  notify-failure:
    name: Alerte en cas d'échec
    needs: [build, deploy]
    if: failure()
    runs-on: ubuntu-latest
    steps:
      - name: Notifier Slack
        env:
          SLACK_WEBHOOK: >-
            ${{ secrets.SLACK_WEBHOOK_URL }}
        run: |
          curl -X POST "$SLACK_WEBHOOK" \
            -H 'Content-type: application/json' \
            -d '{
              "text": "Deploiement échoué sur ${{
                github.repository
              }}. Auteur: ${{
                github.actor
              }}. Lien: ${{
                github.server_url
              }}/${{
                github.repository
              }}/actions/runs/${{
                github.run_id
              }}"
            }'
```

**Workflow de rollback :**

```yaml
# .github/workflows/rollback.yml
name: Rollback

on:
  workflow_dispatch:
    inputs:
      target_tag:
        description: >-
          SHA du commit à redéployer
        required: true
        type: string
      reason:
        description: 'Raison du rollback'
        required: true
        type: string

permissions:
  contents: read

jobs:
  rollback:
    name: Rollback production
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Rollback vers la version cible
        env:
          IMAGE_TAG: >-
            ${{ inputs.target_tag }}
        run: |
          docker compose pull
          docker compose up -d \
            --remove-orphans

      - name: Vérifier la santé
        run: |
          sleep 15
          curl --fail --retry 5 \
            --retry-delay 5 \
            --retry-all-errors \
            http://localhost:3000/health

      - name: Résumé du rollback
        run: |
          echo "## Rollback effectué" \
            >> "$GITHUB_STEP_SUMMARY"
          echo "" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Version** : \`${{
            inputs.target_tag
          }}\`" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Raison** : ${{
            inputs.reason
          }}" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Opérateur** : ${{
            github.actor
          }}" >> "$GITHUB_STEP_SUMMARY"
          echo "- **Date** : $(date -u)" \
            >> "$GITHUB_STEP_SUMMARY"
```

Le workflow de déploiement inclut un health check robuste
avec retry et gestion du code HTTP, un résumé Markdown, et
un job de notification séparé. Le workflow de rollback
demande une raison (pour la traçabilité), utilise les mêmes
mécanismes de health check, et documente chaque rollback
dans le résumé du workflow.

## Conclusion de la partie

La gestion des échecs est ce qui sépare un pipeline amateur
d'un pipeline professionnel. Les notifications garantissent
que l'équipe est informée immédiatement. Les résumés
`GITHUB_STEP_SUMMARY` rendent les diagnostics accessibles
sans fouiller les logs. L'option `continue-on-error` empêche
les étapes non critiques de bloquer le pipeline. Et le
workflow de rollback offre un filet de sécurité quand un
déploiement tourne mal. En combinant ces quatre mécanismes,
vous construisez des pipelines qui savent échouer
proprement, ce qui est tout aussi important que de savoir
réussir.
