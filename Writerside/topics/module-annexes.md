# Annexes

## Introduction

Ces annexes constituent votre compagnon de référence au quotidien.
Vous y retrouverez l'ensemble des commandes, syntaxes, contextes
et ressources abordés tout au long de cette formation. Gardez-les
sous la main : en situation professionnelle, même les développeurs
expérimentés consultent régulièrement ce type de document.

---

## A. Aide-mémoire des contextes GitHub Actions

Les contextes sont des objets accessibles dans les expressions
`${{ ... }}` de vos workflows. Ils donnent accès aux informations
sur l'événement déclencheur, l'environnement d'exécution, les
secrets et bien plus encore.

### A.1 Contexte `github`

Le contexte le plus utilisé. Il contient toutes les informations
sur l'événement qui a déclenché le workflow.

| Expression | Description | Exemple de valeur |
|---|---|---|
| `github.actor` | Utilisateur qui a déclenché le workflow | `jean-dev` |
| `github.repository` | Nom complet du dépôt | `owner/mon-app` |
| `github.repository_owner` | Propriétaire du dépôt | `owner` |
| `github.ref` | Référence Git complète | `refs/heads/main` |
| `github.ref_name` | Nom court de la référence | `main` ou `v1.0.0` |
| `github.sha` | SHA complet du commit | `a1b2c3d4e5...` |
| `github.event_name` | Type d'événement déclencheur | `push`, `pull_request` |
| `github.event` | Objet complet de l'événement (payload) | *(objet JSON)* |
| `github.run_id` | Identifiant unique de l'exécution | `1234567890` |
| `github.run_number` | Numéro incrémental de l'exécution | `42` |
| `github.run_attempt` | Numéro de tentative (re-run) | `1` |
| `github.workflow` | Nom du workflow | `CI/CD Pipeline` |
| `github.job` | Identifiant du job en cours | `build` |
| `github.action` | Identifiant de l'action en cours | `__run_2` |
| `github.workspace` | Répertoire de travail du runner | `/home/runner/work/repo/repo` |
| `github.server_url` | URL du serveur GitHub | `https://github.com` |
| `github.api_url` | URL de l'API GitHub | `https://api.github.com` |
| `github.token` | Token automatique du workflow | *(masqué)* |
| `github.head_ref` | Branche source d'une PR | `feature/login` |
| `github.base_ref` | Branche cible d'une PR | `main` |

### A.2 Contexte `env`

Accès aux variables d'environnement définies aux niveaux workflow,
job ou step.

```yaml
env:
  APP_NAME: mon-app

jobs:
  build:
    steps:
      - run: echo "${{ env.APP_NAME }}"
```

### A.3 Contexte `vars`

Accès aux variables de configuration définies au niveau du dépôt,
de l'organisation ou de l'environnement.

```yaml
steps:
  - run: echo "${{ vars.DEPLOY_URL }}"
```

### A.4 Contexte `secrets`

Accès aux secrets chiffrés. Les valeurs sont masquées dans les
logs.

```yaml
steps:
  - run: echo "${{ secrets.API_KEY }}"
  # Le token automatique :
  - run: echo "${{ secrets.GITHUB_TOKEN }}"
```

### A.5 Contexte `job`

Informations sur le job en cours d'exécution.

| Expression | Description |
|---|---|
| `job.status` | Statut actuel : `success`, `failure`, `cancelled` |
| `job.container.id` | ID du conteneur de job si défini |
| `job.container.network` | Réseau du conteneur de job |
| `job.services.<id>.id` | ID d'un conteneur de service |
| `job.services.<id>.ports` | Ports exposés d'un service |

### A.6 Contexte `steps`

Accès aux outputs et au statut des steps précédents du même job.

```yaml
steps:
  - id: build
    run: echo "tag=v1.0.0" >> "$GITHUB_OUTPUT"

  - run: echo "${{ steps.build.outputs.tag }}"
  - run: echo "${{ steps.build.outcome }}"
    # outcome : success, failure, cancelled, skipped
```

### A.7 Contexte `runner`

Informations sur la machine qui exécute le job.

| Expression | Description | Exemple |
|---|---|---|
| `runner.os` | Système d'exploitation | `Linux` |
| `runner.arch` | Architecture | `X64`, `ARM64` |
| `runner.name` | Nom du runner | `GitHub Actions 2` |
| `runner.temp` | Répertoire temporaire | `/home/runner/work/_temp` |
| `runner.tool_cache` | Répertoire du cache d'outils | `/opt/hostedtoolcache` |

### A.8 Contexte `matrix`

Valeurs de la matrice pour l'itération en cours.

```yaml
strategy:
  matrix:
    node: [18, 20]
    os: [ubuntu-latest, macos-latest]

steps:
  - run: echo "${{ matrix.node }} sur ${{ matrix.os }}"
```

### A.9 Contexte `needs`

Outputs et statut des jobs dont le job courant dépend.

```yaml
jobs:
  build:
    outputs:
      tag: ${{ steps.meta.outputs.tag }}
    steps:
      - id: meta
        run: echo "tag=v1.0.0" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    steps:
      - run: echo "${{ needs.build.outputs.tag }}"
      - run: echo "${{ needs.build.result }}"
        # result : success, failure, cancelled, skipped
```

### A.10 Contexte `inputs`

Inputs reçus via `workflow_dispatch` ou `workflow_call`.

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]

jobs:
  deploy:
    steps:
      - run: echo "${{ inputs.environment }}"
```

---

## B. Référence complète des commandes

### B.1 Commandes YAML des workflows

#### Déclencheurs (`on`)

| Commande | Description | Exemple |
|---|---|---|
| `on: push` | Déclenche sur un push | `on: push` |
| `on: pull_request` | Déclenche sur une PR | `on: pull_request` |
| `on: workflow_dispatch` | Déclenchement manuel | `on: workflow_dispatch` |
| `on: schedule` | Déclenchement programmé (cron) | `on: schedule:` |
| `on: workflow_call` | Workflow réutilisable | `on: workflow_call:` |
| `on: workflow_run` | Chaînage de workflows | `on: workflow_run:` |
| `on: release` | Déclenche sur une release | `on: release:` |
| `on: repository_dispatch` | Déclenche via API | `on: repository_dispatch:` |
| `on: issues` | Déclenche sur des issues | `on: issues:` |

#### Filtres de déclencheurs

| Filtre | Description | Exemple |
|---|---|---|
| `branches` | Filtre par branche | `branches: [main, develop]` |
| `branches-ignore` | Exclut des branches | `branches-ignore: [feature/**]` |
| `paths` | Filtre par chemin modifié | `paths: ['src/**']` |
| `paths-ignore` | Exclut des chemins | `paths-ignore: ['docs/**']` |
| `tags` | Filtre par tag | `tags: ['v*']` |
| `types` | Filtre par type d'événement | `types: [opened, closed]` |

#### Configuration des jobs

| Mot-clé | Description | Exemple |
|---|---|---|
| `runs-on` | Runner cible | `runs-on: ubuntu-latest` |
| `needs` | Dépendances entre jobs | `needs: [lint, test]` |
| `if` | Condition d'exécution | `if: github.ref == 'refs/heads/main'` |
| `timeout-minutes` | Durée maximale du job | `timeout-minutes: 15` |
| `continue-on-error` | Ne pas bloquer le pipeline | `continue-on-error: true` |
| `strategy` | Matrice de build | `strategy: matrix:` |
| `fail-fast` | Arrêter si un job échoue | `fail-fast: false` |
| `max-parallel` | Parallélisme maximum | `max-parallel: 3` |
| `environment` | Environnement de déploiement | `environment: name: production` |
| `permissions` | Permissions du token | `permissions: contents: read` |
| `concurrency` | Contrôle de concurrence | `concurrency: group: deploy` |
| `cancel-in-progress` | Annuler les exécutions en cours | `cancel-in-progress: true` |
| `services` | Conteneurs auxiliaires | `services: postgres:` |
| `container` | Conteneur de job | `container: image: node:20` |
| `outputs` | Valeurs partagées entre jobs | `outputs: tag: ${{ steps... }}` |

#### Configuration des steps

| Mot-clé | Description | Exemple |
|---|---|---|
| `name` | Nom affiché dans les logs | `name: Build de l'app` |
| `run` | Exécuter une commande shell | `run: npm install` |
| `uses` | Utiliser une action | `uses: actions/checkout@v6` |
| `with` | Paramètres d'une action | `with: node-version: 20` |
| `env` | Variables d'environnement du step | `env: NODE_ENV: test` |
| `if` | Condition d'exécution du step | `if: failure()` |
| `id` | Identifiant pour référencer le step | `id: build-step` |
| `shell` | Shell à utiliser | `shell: bash` |
| `working-directory` | Répertoire de travail | `working-directory: ./app` |

#### Inputs de `workflow_dispatch` et `workflow_call`

| Propriété | Description | Exemple |
|---|---|---|
| `description` | Description de l'input | `description: 'Cible'` |
| `required` | Obligatoire ou non | `required: true` |
| `default` | Valeur par défaut | `default: 'staging'` |
| `type` | Type de l'input | `type: choice` |
| `options` | Choix possibles (type choice) | `options: [staging, prod]` |

### B.2 Variables spéciales `GITHUB_*`

Ces fichiers permettent de communiquer entre les steps d'un
même job.

| Variable | Usage | Commande |
|---|---|---|
| `GITHUB_OUTPUT` | Définir un output de step | `echo "key=val" >> "$GITHUB_OUTPUT"` |
| `GITHUB_ENV` | Définir une variable d'environnement | `echo "VAR=val" >> "$GITHUB_ENV"` |
| `GITHUB_PATH` | Ajouter au PATH | `echo "/opt/bin" >> "$GITHUB_PATH"` |
| `GITHUB_STEP_SUMMARY` | Résumé en Markdown du job | `echo "## OK" >> "$GITHUB_STEP_SUMMARY"` |

### B.3 Commandes de workflow (annotations)

Ces commandes s'écrivent dans un `run` et produisent des
annotations visibles dans l'interface GitHub.

```bash
# Avertissement sur un fichier et une ligne
echo "::warning file=app.js,line=10::Variable non utilisée"

# Erreur sur un fichier et une ligne
echo "::error file=test.js,line=5::Test en échec"

# Notice (information)
echo "::notice::Build terminé avec succès"

# Grouper des lignes de log
echo "::group::Installation des dépendances"
npm install
echo "::endgroup::"

# Masquer une valeur dans les logs
echo "::add-mask::valeur-sensible"

# Débug (visible seulement si debug activé)
echo "::debug::Information de débogage"
```

### B.4 Fonctions disponibles dans les expressions

| Fonction | Description | Exemple |
|---|---|---|
| `contains(a, b)` | Vérifie si `a` contient `b` | `contains(github.ref, 'main')` |
| `startsWith(a, b)` | Vérifie si `a` commence par `b` | `startsWith(github.ref, 'refs/tags')` |
| `endsWith(a, b)` | Vérifie si `a` finit par `b` | `endsWith(github.actor, '-bot')` |
| `format(s, ...)` | Formate une chaîne | `format('Hello {0}', 'World')` |
| `join(arr, sep)` | Joint un tableau | `join(matrix.os, ', ')` |
| `toJSON(val)` | Convertit en JSON | `toJSON(github.event)` |
| `fromJSON(s)` | Parse du JSON | `fromJSON(steps.x.outputs.data)` |
| `hashFiles(p)` | Hash SHA-256 de fichiers | `hashFiles('**/package-lock.json')` |
| `success()` | Vrai si tous les steps précédents OK | `if: success()` |
| `failure()` | Vrai si un step précédent a échoué | `if: failure()` |
| `cancelled()` | Vrai si le workflow est annulé | `if: cancelled()` |
| `always()` | Toujours vrai | `if: always()` |

### B.5 Actions officielles courantes

| Action | Version | Description |
|---|---|---|
| `actions/checkout` | `@v4` | Clone le dépôt dans le runner |
| `actions/setup-node` | `@v4` | Installe Node.js |
| `actions/cache` | `@v4` | Met en cache des répertoires |
| `actions/upload-artifact` | `@v4` | Publie un artefact |
| `actions/download-artifact` | `@v4` | Télécharge un artefact |
| `docker/login-action` | `@v3` | Connexion à un registre Docker |
| `docker/metadata-action` | `@v5` | Génère tags et labels Docker |
| `docker/build-push-action` | `@v6` | Build et push d'image Docker |
| `aquasecurity/trivy-action` | `@master` | Scan de sécurité Trivy |
| `github/codeql-action/upload-sarif` | `@v3` | Upload de résultats SARIF |

### B.6 Commandes shell courantes dans les pipelines

#### Git et GitHub

```bash
# Cloner avec profondeur limitée
git clone --depth 1 https://github.com/owner/repo.git

# Récupérer le SHA court du commit courant
git rev-parse --short HEAD

# Lister les fichiers modifiés entre deux commits
git diff --name-only HEAD~1 HEAD

# Créer et pousser un tag
git tag v1.0.0
git push origin v1.0.0
```

#### npm (Node.js)

```bash
# Installation propre (CI)
npm ci

# Lancer le linter
npx eslint . --max-warnings 0

# Vérifier le formatage
npx prettier --check .

# Lancer les tests
npm test

# Build de l'application
npm run build
```

#### Docker

```bash
# Se connecter à GHCR
echo "$TOKEN" | docker login ghcr.io \
  -u "$USER" --password-stdin

# Construire une image avec tag
docker build -t ghcr.io/owner/app:latest .

# Pousser une image
docker push ghcr.io/owner/app:latest

# Tirer et redémarrer avec Compose
docker compose pull
docker compose up -d --remove-orphans

# Nettoyer les images inutilisées
docker image prune -f

# Vérifier la santé d'un service
curl --fail --retry 5 --retry-delay 5 \
  http://localhost:3000/health
```

#### Runner auto-hébergé

```bash
# Créer le répertoire du runner
mkdir actions-runner && cd actions-runner

# Télécharger le runner (remplacer la version)
curl -o actions-runner-linux-x64-2.XXX.X.tar.gz \
  -L https://github.com/actions/runner/releases/\
download/v2.XXX.X/actions-runner-linux-x64-2.XXX.X.tar.gz

# Extraire l'archive
tar xzf ./actions-runner-linux-x64-2.XXX.X.tar.gz

# Configurer le runner
./config.sh \
  --url https://github.com/OWNER/REPO \
  --token VOTRE_TOKEN \
  --labels deploy,linux

# Installer en tant que service systemd
sudo ./svc.sh install

# Démarrer le service
sudo ./svc.sh start

# Vérifier le statut
sudo ./svc.sh status

# Arrêter le service
sudo ./svc.sh stop
```

#### Déclenchement via API (`repository_dispatch`)

```bash
curl -X POST \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/OWNER/REPO/dispatches \
  -d '{
    "event_type": "trigger-deploy",
    "client_payload": {
      "env": "production"
    }
  }'
```

### B.7 Syntaxe cron pour `schedule`

Le format cron comporte 5 champs, tous obligatoires.

```
┌───────────── minute (0-59)
│ ┌───────────── heure (0-23)
│ │ ┌───────────── jour du mois (1-31)
│ │ │ ┌───────────── mois (1-12)
│ │ │ │ ┌───────────── jour de la semaine (0-6, 0=dimanche)
│ │ │ │ │
* * * * *
```

| Caractère | Signification | Exemple |
|---|---|---|
| `*` | Toute valeur | `* * * * *` = chaque minute |
| `,` | Liste de valeurs | `1,15` = 1 et 15 |
| `-` | Plage | `1-5` = lundi à vendredi |
| `/` | Pas | `*/15` = toutes les 15 unités |

Exemples courants :

| Expression | Signification |
|---|---|
| `0 6 * * 1-5` | Du lundi au vendredi à 6h UTC |
| `0 0 * * 0` | Chaque dimanche à minuit UTC |
| `*/30 * * * *` | Toutes les 30 minutes |
| `0 8 1 * *` | Le 1er de chaque mois à 8h UTC |
| `0 12 * * 1` | Chaque lundi à 12h UTC |

<warning>
Les horaires `schedule` sont en UTC. Pour la France
métropolitaine, ajoutez 1h en hiver (CET) ou 2h en été (CEST).
Exemple : `0 6 * * *` correspond à 7h ou 8h en France.
</warning>

---

## C. Référence rapide des permissions

Le mot-clé `permissions` contrôle les droits du `GITHUB_TOKEN`
pour chaque job.

| Permission | Description | Valeurs |
|---|---|---|
| `contents` | Accès au code du dépôt | `read`, `write`, `none` |
| `packages` | Accès aux packages (GHCR) | `read`, `write`, `none` |
| `issues` | Accès aux issues | `read`, `write`, `none` |
| `pull-requests` | Accès aux PR | `read`, `write`, `none` |
| `security-events` | Upload SARIF, alertes | `read`, `write`, `none` |
| `actions` | Gestion des workflows | `read`, `write`, `none` |
| `deployments` | Gestion des déploiements | `read`, `write`, `none` |
| `statuses` | Statuts de commit | `read`, `write`, `none` |
| `checks` | Checks sur les commits | `read`, `write`, `none` |
| `id-token` | Jeton OIDC | `write`, `none` |

<tip>
Appliquez toujours le principe du moindre privilège : ne donnez
que les permissions strictement nécessaires à chaque job. Par
défaut, limitez `contents: read` au niveau du workflow, puis
ajoutez les permissions spécifiques par job.
</tip>

---

## D. Mécanismes de partage de données

### D.1 Au sein d'un même job (entre steps)

| Mécanisme | Commande | Portée |
|---|---|---|
| Output de step | `echo "key=val" >> "$GITHUB_OUTPUT"` | Steps suivants via `steps.<id>.outputs.key` |
| Variable d'env | `echo "VAR=val" >> "$GITHUB_ENV"` | Steps suivants via `$VAR` ou `env.VAR` |
| Ajout au PATH | `echo "/opt/bin" >> "$GITHUB_PATH"` | Steps suivants |

### D.2 Entre jobs d'un même workflow

| Mécanisme | Usage | Taille |
|---|---|---|
| `outputs` de job | Valeurs légères (tags, URLs, statuts) | Quelques Ko |
| `artifacts` | Fichiers (builds, rapports, binaires) | Jusqu'à plusieurs Go |
| `cache` | Dépendances entre exécutions | Jusqu'à 10 Go par dépôt |

### D.3 Entre workflows distincts

| Mécanisme | Direction | Usage |
|---|---|---|
| `workflow_call` + outputs | Appelant <-> appelé | Valeurs retournées |
| `workflow_run` + artifacts | Déclencheur -> déclenché | Fichiers produits |
| `repository_dispatch` + payload | Externe -> workflow | Données via API |

---

## E. Types d'actions personnalisées

| Type | Fichier requis | Langage | Cas d'usage |
|---|---|---|---|
| Composite | `action.yml` | YAML + shell | Assemblage de steps réutilisables |
| JavaScript | `action.yml` + `index.js` | Node.js | Logique complexe, appels API |
| Docker | `action.yml` + `Dockerfile` | Tout langage | Outils spécifiques, isolation |

Structure minimale d'une action composite :

```yaml
# action.yml
name: 'Nom de l action'
description: 'Description courte'

inputs:
  param1:
    description: 'Premier paramètre'
    required: false
    default: 'valeur'

outputs:
  result:
    description: 'Résultat'
    value: ${{ steps.run.outputs.result }}

runs:
  using: 'composite'
  steps:
    - id: run
      shell: bash
      run: echo "result=ok" >> "$GITHUB_OUTPUT"
```

---

## F. Runners disponibles

### F.1 Runners hébergés par GitHub

| Label | OS | Architecture |
|---|---|---|
| `ubuntu-latest` | Ubuntu 24.04 | x64 |
| `ubuntu-24.04` | Ubuntu 24.04 | x64 |
| `ubuntu-22.04` | Ubuntu 22.04 | x64 |
| `macos-latest` | macOS 15 (Sequoia) | ARM64 |
| `macos-14` | macOS 14 (Sonoma) | ARM64 |
| `macos-13` | macOS 13 (Ventura) | x64 |
| `windows-latest` | Windows Server 2022 | x64 |
| `windows-2022` | Windows Server 2022 | x64 |

### F.2 Runners auto-hébergés

| Label | Description |
|---|---|
| `self-hosted` | Identifie un runner auto-hébergé (obligatoire) |
| `linux` / `macos` / `windows` | Système d'exploitation |
| `x64` / `arm64` | Architecture |
| Labels personnalisés | Ex : `deploy`, `gpu`, `staging` |

```yaml
# Ciblage d'un runner auto-hébergé
runs-on: [self-hosted, linux, deploy]
```

---

## G. Glossaire

| Terme | Définition |
|---|---|
| **Action** | Bloc réutilisable qui exécute une tâche précise dans un step, disponible sur la Marketplace ou créé localement |
| **Artefact** | Fichier produit par un job et partageable entre jobs ou conservé après l'exécution du workflow |
| **Cache** | Mécanisme de stockage temporaire entre exécutions pour accélérer les builds (dépendances, images) |
| **CD** | Continuous Delivery ou Continuous Deployment : livraison ou déploiement automatisé de l'application |
| **CI** | Continuous Integration : validation automatique du code à chaque modification via lint, tests et build |
| **Concurrency** | Mécanisme qui contrôle l'exécution simultanée de workflows ou jobs pour éviter les conflits |
| **Cron** | Format de planification temporelle utilisé par `schedule` pour déclencher des workflows périodiquement |
| **Event** | Événement GitHub qui déclenche un workflow (push, pull_request, schedule, etc.) |
| **Expression** | Syntaxe `${{ ... }}` permettant d'accéder aux contextes, d'évaluer des conditions et d'appeler des fonctions |
| **Fail fast** | Stratégie consistant à exécuter les vérifications rapides en premier pour détecter les erreurs au plus tôt |
| **GHCR** | GitHub Container Registry : registre d'images Docker intégré à GitHub, accessible via `ghcr.io` |
| **Job** | Ensemble de steps qui s'exécutent sur un même runner, dans un environnement isolé |
| **Marketplace** | Catalogue d'actions réutilisables créées par la communauté et les éditeurs |
| **Matrice** | Stratégie `matrix` permettant d'exécuter un job avec plusieurs combinaisons de paramètres |
| **Output** | Valeur produite par un step ou un job, consommable par les steps ou jobs suivants |
| **Pipeline** | Enchaînement automatisé d'étapes de validation et de déploiement du code |
| **Runner** | Machine (VM ou physique) qui exécute les jobs d'un workflow |
| **SARIF** | Static Analysis Results Interchange Format : format standard pour les résultats d'analyse de sécurité |
| **Secret** | Valeur chiffrée stockée dans GitHub, injectée dans les workflows sans être exposée dans les logs |
| **Self-hosted runner** | Runner installé et géré par l'utilisateur sur sa propre infrastructure |
| **Step** | Tâche unitaire au sein d'un job : une commande shell ou une action |
| **Trivy** | Outil open source de scan de vulnérabilités pour les images Docker et les systèmes de fichiers |
| **Workflow** | Processus automatisé décrit dans un fichier YAML, déclenché par un événement |
| **Workflow réutilisable** | Workflow appelable par d'autres workflows via le déclencheur `workflow_call` |
| **YAML** | Format de sérialisation de données utilisé pour décrire les workflows GitHub Actions |

---

## H. Anti-patterns et solutions

| Anti-pattern | Problème | Solution |
|---|---|---|
| Workflow monolithique de 500+ lignes | Illisible, difficile à débugger | Découper en workflows liés via `workflow_call` |
| `runs-on: self-hosted` sans labels | N'importe quel runner peut prendre le job | Toujours qualifier : `[self-hosted, linux, deploy]` |
| Secrets dans les commandes `run` | Risque de fuite dans les logs | Utiliser `env:` au niveau du step |
| `if: always()` sur tous les steps | Steps inutiles tournent après un échec | Cibler avec `if: failure()` ou `if: success()` |
| Aucun filtre sur les déclencheurs | CI qui tourne pour chaque push de chaque branche | Utiliser `paths`, `branches`, `types` |
| Pas de `timeout-minutes` | Runner potentiellement bloqué 6h (défaut GitHub) | Toujours définir un timeout raisonnable |
| Actions épinglées par tag seul | Risque de supply chain attack | Épingler par SHA complet pour les actions critiques |
| Pas de `concurrency` sur le deploy | Déploiements simultanés conflictuels | Ajouter `concurrency: group: deploy-${{ github.ref }}` |
| Build sur les PR et sur main | Gaspillage de minutes et doublons | Build uniquement sur main, lint et tests sur les PR |

---

## I. Ressources complémentaires

### Documentation officielle

- **GitHub Actions** :
  `https://docs.github.com/en/actions`
- **Syntaxe des workflows** :
  `https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions`
- **Contextes et expressions** :
  `https://docs.github.com/en/actions/learn-github-actions/contexts`
- **Variables d'environnement** :
  `https://docs.github.com/en/actions/learn-github-actions/variables`
- **Runners auto-hébergés** :
  `https://docs.github.com/en/actions/hosting-your-own-runners`

### Marketplace et exemples

- **Marketplace des actions** :
  `https://github.com/marketplace?type=actions`
- **Starter Workflows** :
  `https://github.com/actions/starter-workflows`
- **Awesome GitHub Actions** (liste communautaire) :
  `https://github.com/sdras/awesome-actions`

### Outils utilisés dans la formation

- **Trivy** (scan de vulnérabilités) :
  `https://aquasecurity.github.io/trivy`
- **Docker** (documentation officielle) :
  `https://docs.docker.com`
- **GHCR** (GitHub Container Registry) :
  `https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry`

### Outils de validation

- **actionlint** (linter pour workflows GitHub Actions) :
  `https://github.com/rhysd/actionlint`
- **act** (exécuter les workflows localement) :
  `https://github.com/nektos/act`
- **crontab.guru** (visualiser les expressions cron) :
  `https://crontab.guru`
