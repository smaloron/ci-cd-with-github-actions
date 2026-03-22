# Déploiement et assemblage du pipeline

## Introduction

Vous avez franchi toutes les étapes de validation : le code est
propre, les tests passent, l'image est construite et les scans de
sécurité sont au vert. Il reste la dernière étape, celle qui
compte vraiment pour les utilisateurs : mettre l'application en
ligne. C'est comme le lancement d'une fusée --- tous les
contrôles pré-vol sont terminés, il est temps d'appuyer sur le
bouton.

Dans cette partie, vous allez configurer le déploiement
automatique via Docker Compose sur un runner auto-hébergé, puis
assembler toutes les étapes en un workflow complet et robuste.

## Le job de déploiement

Avez-vous déjà mis à jour manuellement une application sur un
serveur ? Se connecter en SSH, tirer la dernière image, relancer
les conteneurs, vérifier que tout fonctionne. Chaque étape est
une occasion d'erreur humaine : oublier un conteneur, se tromper
de tag, ne pas vérifier la santé de l'application après le
redémarrage. Le déploiement automatisé élimine ces risques en
exécutant toujours la même séquence, sans oubli.

Le déploiement s'exécute sur un **runner auto-hébergé** --- une
machine que vous contrôlez, installée sur le serveur de
production ou sur une machine qui y a accès. Contrairement aux
runners hébergés par GitHub, ce runner a accès à votre
infrastructure interne.

```yaml
  deploy:
    name: Déploiement
    needs: security
    if: github.ref == 'refs/heads/main'
    runs-on: [self-hosted, linux, deploy]
    environment:
      name: production
      url: https://mon-app.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    timeout-minutes: 10
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Déployer
        run: |
          export IMAGE_TAG="${{ needs.build.outputs.image_tag }}"
          docker compose pull
          docker compose up -d --remove-orphans
          docker image prune -f

      - name: Vérifier la santé
        run: |
          sleep 10
          curl --fail \
            --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health
```

Décortiquons chaque élément important :

**`runs-on: [self-hosted, linux, deploy]`** : le job cible
un runner portant ces trois labels. Sans le label `deploy`, un
autre runner auto-hébergé (dédié au build par exemple) pourrait
prendre le job par erreur. Les labels sont votre mécanisme de
ciblage précis.

**`environment: production`** : ce bloc active les protections
d'environnement configurées dans les paramètres du dépôt. Vous
pouvez exiger une approbation manuelle avant le déploiement, ce
qui ajoute une dernière validation humaine dans le pipeline. Le
champ `url` apparaît dans l'interface GitHub pour accéder
directement à l'application déployée.

**`concurrency`** : ce bloc garantit qu'un seul déploiement
s'exécute à la fois. Si un nouveau commit est poussé pendant
un déploiement, le nouveau job attend que le précédent se
termine (`cancel-in-progress: false`). C'est crucial : annuler
un déploiement en cours pourrait laisser l'application dans un
état incohérent.

**Le step de déploiement** exécute trois commandes :

1. `docker compose pull` : télécharge les nouvelles images
   depuis GHCR.
2. `docker compose up -d --remove-orphans` : redémarre les
   conteneurs avec les nouvelles images. L'option
   `--remove-orphans` supprime les conteneurs qui ne sont plus
   définis dans le `docker-compose.yml`.
3. `docker image prune -f` : supprime les anciennes images
   inutilisées pour libérer de l'espace disque sur le serveur.

**Le health check** attend 10 secondes (le temps que
l'application démarre), puis vérifie que l'endpoint `/health`
répond correctement. L'option `--retry 5` avec `--retry-delay 5`
retente 5 fois avec un délai de 5 secondes entre chaque essai.
Si après toutes les tentatives l'endpoint ne répond toujours
pas, le step échoue et le job est marqué comme échoué.

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant R as Runner auto-hébergé
    participant GHCR as GHCR
    participant App as Application

    GH->>R: Déclencher le job deploy
    R->>GHCR: docker compose pull
    GHCR-->>R: Nouvelles images

    R->>App: docker compose up -d
    App-->>R: Conteneurs redémarrés

    R->>R: sleep 10

    R->>App: curl /health
    App-->>R: 200 OK

    R-->>GH: Job réussi
```

### Exemple pratique {id="exemple-pratique-docker-compose"}

Voici un fichier `docker-compose.yml` typique pour une
application Node.js avec PostgreSQL, compatible avec ce pipeline :

```yaml
# docker-compose.yml
services:
  app:
    image: >-
      ghcr.io/monorg/monapp:${IMAGE_TAG:-latest}
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - NODE_ENV=production
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f",
        "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  db:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=${POSTGRES_DB}
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U
        ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  pgdata:
```

La variable `IMAGE_TAG` est injectée par le step de déploiement
via `export`. La syntaxe `${IMAGE_TAG:-latest}` fournit une
valeur par défaut (`latest`) si la variable n'est pas définie,
ce qui permet de lancer le fichier localement sans configuration
supplémentaire.

Les autres variables d'environnement (`DATABASE_URL`,
`POSTGRES_DB`, etc.) sont stockées dans un fichier `.env` sur
le serveur, jamais dans le dépôt Git.

### Exercice 1

Votre application a besoin d'exécuter des migrations de base de
données avant de démarrer. La commande de migration est
`npx prisma migrate deploy`. Cette commande doit s'exécuter
après que les conteneurs sont lancés mais avant le health check.

Modifiez le step de déploiement pour intégrer cette migration.
Attention : la migration doit s'exécuter à l'intérieur du
conteneur de l'application (pas sur le runner directement).

#### Correction exercice 1 {collapsible="true"}

La commande `docker compose exec` permet d'exécuter une commande
dans un conteneur en cours d'exécution :

```yaml
- name: Déployer
  run: |
    export IMAGE_TAG="${{ needs.build.outputs.image_tag }}"
    docker compose pull
    docker compose up -d --remove-orphans
    docker image prune -f

- name: Exécuter les migrations
  run: |
    # Attendre que le conteneur soit prêt
    sleep 5
    docker compose exec -T app \
      npx prisma migrate deploy

- name: Vérifier la santé
  run: |
    sleep 10
    curl --fail \
      --retry 5 \
      --retry-delay 5 \
      http://localhost:3000/health
```

**Points d'attention** :

1. L'option `-T` de `docker compose exec` désactive
   l'allocation d'un pseudo-TTY, ce qui est nécessaire dans un
   contexte CI (pas de terminal interactif).
2. Le `sleep 5` avant la migration laisse le temps au conteneur
   de démarrer. Sans cela, `exec` pourrait échouer car le
   conteneur n'est pas encore prêt.
3. La migration est dans un step séparé pour que le diagnostic
   soit clair en cas d'échec : est-ce le déploiement qui a
   échoué, la migration, ou le health check ?

## Assemblage du workflow complet

Toutes les pièces sont prêtes. Il est temps de les assembler en
un seul fichier workflow. La vision d'ensemble du fichier final
illustre comment les jobs s'enchaînent avec leurs dépendances,
leurs conditions et leurs permissions.

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - 'LICENSE'
  pull_request:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - 'LICENSE'

permissions:
  contents: read

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Setup du projet
        uses: ./.github/actions/setup-projet
      - name: ESLint
        run: npx eslint . --max-warnings 0
      - name: Prettier
        run: npx prettier --check .

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 10
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: test
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Setup du projet
        uses: ./.github/actions/setup-projet
      - name: Lancer les tests
        run: npm test
        env:
          DATABASE_URL: >-
            postgresql://test:test@localhost:5432/test
      - name: Upload couverture
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 5

  build:
    name: Build et Push
    needs: test
    if: >-
      github.event_name == 'push'
      && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
      image_digest: >-
        ${{ steps.push.outputs.digest }}
    timeout-minutes: 15
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: >-
            ${{ secrets.GITHUB_TOKEN }}
      - name: Métadonnées de l'image
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: >-
            ghcr.io/${{ github.repository }}
          tags: |
            type=sha,prefix=
            type=ref,event=branch
      - name: Build et push
        id: push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: >-
            ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  security:
    name: Scan de sécurité
    needs: build
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    timeout-minutes: 10
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Scanner avec Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: >-
            ghcr.io/${{ github.repository
            }}@${{ needs.build.outputs
            .image_digest }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
      - name: Uploader les résultats
        if: always()
        uses: >-
          github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'

  deploy:
    name: Déploiement
    needs: [build, security]
    if: github.ref == 'refs/heads/main'
    runs-on: [self-hosted, linux, deploy]
    environment:
      name: production
      url: https://mon-app.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    timeout-minutes: 10
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6
      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: >-
            ${{ secrets.GITHUB_TOKEN }}
      - name: Déployer
        run: |
          export IMAGE_TAG="${{ needs.build.outputs.image_tag }}"
          docker compose pull
          docker compose up -d --remove-orphans
          docker image prune -f
      - name: Vérifier la santé
        run: |
          sleep 10
          curl --fail \
            --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health
```

Le diagramme suivant résume l'enchaînement complet :

```mermaid
flowchart TD
    subgraph pr["Pull Request"]
        L1[Lint] --> T1[Tests]
    end

    subgraph main["Push sur main"]
        L2[Lint] --> T2[Tests]
        T2 --> B[Build + Push GHCR]
        B --> S[Scan Trivy]
        S --> D[Déploiement]
    end

    D --> HC{Health Check}
    HC -->|OK| V["Application en ligne"]
    HC -->|Échec| E["Alerte"]
```

## Bonnes pratiques de robustesse

Maintenant que le pipeline fonctionne, posons-nous la question :
que se passe-t-il quand les choses tournent mal ?

**Le timeout sur chaque job** : sans `timeout-minutes`, un job
bloqué (runner figé, commande infinie) consommera des minutes
pendant 6 heures, la valeur par défaut. Mettez toujours un
timeout raisonnable : 5 minutes pour le lint, 10-15 pour les
tests, 15 pour le build, 10 pour le déploiement.

**Le health check post-déploiement** : c'est votre filet de
sécurité final. Si l'application ne démarre pas correctement
(erreur de configuration, migration échouée, port occupé), le
health check échoue et le job est marqué en erreur. Sans ce
contrôle, un déploiement raté pourrait passer inaperçu.

**`cancel-in-progress: false` sur le déploiement** : si deux
commits sont poussés rapidement, le second déploiement attend
que le premier se termine. Si on utilisait `true`, le premier
déploiement serait annulé en plein milieu, ce qui pourrait
laisser l'application dans un état instable.

**Le nettoyage des images** : `docker image prune -f` après
chaque déploiement empêche le disque du serveur de se remplir
progressivement avec d'anciennes images. C'est une petite
commande qui évite un gros problème à long terme.

### Exercice 2

Votre équipe souhaite recevoir une notification Slack quand le
déploiement réussit ou échoue. Ajoutez un job `notify` au
workflow qui :

1. S'exécute après le job `deploy`, que celui-ci ait réussi ou
   échoué
2. Envoie un message différent selon le résultat du déploiement
3. Utilise l'action `slackapi/slack-github-action@v1` avec un
   webhook URL stocké dans le secret `SLACK_WEBHOOK_URL`

#### Correction exercice 2 {collapsible="true"}

```yaml
  notify:
    name: Notification Slack
    needs: deploy
    if: always() && needs.deploy.result != 'skipped'
    runs-on: ubuntu-latest
    timeout-minutes: 2
    steps:
      - name: Notifier le succès
        if: needs.deploy.result == 'success'
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "Déploiement réussi pour ${{ github.repository }} (commit ${{ github.sha }})"
            }
        env:
          SLACK_WEBHOOK_URL: >-
            ${{ secrets.SLACK_WEBHOOK_URL }}

      - name: Notifier l'échec
        if: needs.deploy.result == 'failure'
        uses: slackapi/slack-github-action@v1
        with:
          payload: |
            {
              "text": "Déploiement ÉCHOUÉ pour ${{ github.repository }} (commit ${{ github.sha }}). Vérifiez les logs."
            }
        env:
          SLACK_WEBHOOK_URL: >-
            ${{ secrets.SLACK_WEBHOOK_URL }}
```

**Points clés** :

1. `if: always() && needs.deploy.result != 'skipped'` : le job
   de notification s'exécute même si le déploiement échoue,
   mais pas si le déploiement a été sauté (cas d'une pull
   request).

2. Deux steps avec des conditions différentes évitent d'utiliser
   du scripting complexe pour construire le message.

3. Le webhook URL est dans un secret, jamais en dur.

## Exercice final

Votre pipeline fonctionne, mais votre responsable technique vous
demande d'ajouter une stratégie de rollback : si le health check
échoue après le déploiement, l'application doit automatiquement
revenir à la version précédente.

Voici les contraintes :

1. Avant le déploiement, sauvegardez le tag de l'image
   actuellement en production (via `docker compose images`)
2. Si le health check échoue, relancez `docker compose up -d`
   avec l'ancien tag
3. Si le rollback réussit, marquez quand même le job comme
   échoué (pour alerter l'équipe)

Écrivez le job de déploiement modifié avec cette logique de
rollback.

### Correction exercice final {collapsible="true"}

```yaml
  deploy:
    name: Déploiement avec rollback
    needs: [build, security]
    if: github.ref == 'refs/heads/main'
    runs-on: [self-hosted, linux, deploy]
    environment:
      name: production
      url: https://mon-app.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    timeout-minutes: 15
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: >-
            ${{ secrets.GITHUB_TOKEN }}

      - name: Sauvegarder la version actuelle
        id: current
        run: |
          # Récupérer le tag de l'image en cours
          CURRENT_TAG=$(docker compose images \
            --format json | \
            jq -r '.[0].Tag // "unknown"')
          echo "tag=$CURRENT_TAG" \
            >> "$GITHUB_OUTPUT"
          echo "Version actuelle : $CURRENT_TAG"

      - name: Déployer la nouvelle version
        run: |
          export IMAGE_TAG="${{
            needs.build.outputs.image_tag }}"
          docker compose pull
          docker compose up -d --remove-orphans
          docker image prune -f

      - name: Vérifier la santé
        id: healthcheck
        continue-on-error: true
        run: |
          sleep 10
          curl --fail \
            --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health

      - name: Rollback si échec
        if: >-
          steps.healthcheck.outcome == 'failure'
        run: |
          echo "Health check échoué."
          echo "Rollback vers ${{
            steps.current.outputs.tag }}"
          export IMAGE_TAG="${{
            steps.current.outputs.tag }}"
          docker compose pull
          docker compose up -d --remove-orphans

      - name: Vérifier le rollback
        if: >-
          steps.healthcheck.outcome == 'failure'
        run: |
          sleep 10
          curl --fail \
            --retry 3 \
            --retry-delay 5 \
            http://localhost:3000/health
          echo "Rollback réussi."

      - name: Échouer si rollback nécessaire
        if: >-
          steps.healthcheck.outcome == 'failure'
        run: |
          echo "::error::Le déploiement a échoué."
          echo "Rollback vers ${{
            steps.current.outputs.tag }} effectué."
          exit 1
```

**Logique expliquée pas à pas** :

1. **Sauvegarde** : avant tout changement, on note le tag de
   l'image actuellement en production. `docker compose images`
   liste les images des conteneurs en cours, et `jq` extrait le
   tag.

2. **Déploiement** : la nouvelle version est déployée
   normalement.

3. **Health check avec `continue-on-error: true`** : le health
   check peut échouer sans arrêter le job. Son résultat est
   accessible via `steps.healthcheck.outcome`.

4. **Rollback conditionnel** : si le health check a échoué, on
   redéploie l'ancienne version en réexportant l'ancien tag.

5. **Vérification du rollback** : on vérifie que l'ancienne
   version fonctionne toujours.

6. **Échec explicite** : même si le rollback a réussi, le job
   doit échouer (`exit 1`) pour alerter l'équipe que le
   déploiement initial n'a pas fonctionné. L'annotation
   `::error::` ajoute un message visible dans l'interface
   GitHub.

## Conclusion de la partie

Vous avez assemblé toutes les pièces du puzzle : le déploiement
automatisé via Docker Compose sur un runner auto-hébergé, les
protections de concurrence, le health check post-déploiement, et
même une stratégie de rollback. Le workflow complet que vous avez
construit dans cette partie est un pipeline de production
fonctionnel, couvrant de l'analyse statique au déploiement. Dans
le TP qui suit, vous allez mettre tout cela en pratique de
manière autonome sur un projet concret.
