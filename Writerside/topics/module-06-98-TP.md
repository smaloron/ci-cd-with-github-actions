# TP : Installer et exploiter un runner auto-hébergé

## Introduction

### Contexte du TP

Vous venez d'être recruté comme développeur DevOps dans une
startup qui développe une application web de gestion de tâches.
L'équipe utilise déjà GitHub Actions pour le lint et les tests,
mais le déploiement est encore manuel : un développeur se
connecte en SSH au serveur, fait un `git pull`, rebuild l'image
Docker, et relance les conteneurs. Cette procédure est source
d'erreurs et de stress, surtout le vendredi après-midi.

Votre première mission : automatiser le déploiement en installant
un runner auto-hébergé sur le serveur et en créant un workflow de
déploiement sécurisé.

### Objectifs du TP

1. Installer et configurer un runner auto-hébergé sur une machine
   Linux
2. Attribuer des labels pertinents et vérifier l'inscription du
   runner
3. Écrire un workflow de déploiement ciblant le runner
4. Appliquer les bonnes pratiques de sécurité vues dans le module
5. Valider le bon fonctionnement du pipeline complet

### Durée estimée

2 heures

### Prérequis techniques

- Un compte GitHub avec un dépôt privé
- Une machine Linux accessible (VM locale via WSL, Lima,
  Multipass, ou VM cloud)
- Docker et Docker Compose installés sur cette machine
- Git installé sur cette machine
- Accès `sudo` sur la machine

<note>
Si vous n'avez pas de VM disponible, vous pouvez utiliser
WSL 2 sous Windows, Lima sous macOS, ou Multipass (toutes
plateformes). L'essentiel est d'avoir un environnement Linux
avec Docker.
</note>

## Étape 1 : préparer le dépôt et l'application

### 1.1 Créer le dépôt GitHub

Créez un nouveau dépôt **privé** sur GitHub nommé
`tp-runner-deploy`.

Clonez-le sur votre machine locale (pas sur la VM du runner) :

```bash
git clone \
  https://github.com/VOTRE_USER/tp-runner-deploy
cd tp-runner-deploy
```

### 1.2 Ajouter une application minimale

Créez une application Node.js simple avec un endpoint `/health` :

Créez le fichier `package.json` :

```json
{
  "name": "tp-runner-deploy",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js"
  }
}
```

Créez le fichier `server.js` :

```javascript
const http = require("http");

const server = http.createServer(
  (req, res) => {
    if (req.url === "/health") {
      res.writeHead(200, {
        "Content-Type": "application/json",
      });
      res.end(
        JSON.stringify({
          status: "ok",
          timestamp: new Date().toISOString(),
        })
      );
    } else {
      res.writeHead(200, {
        "Content-Type": "text/plain",
      });
      res.end("Hello from TP Runner!");
    }
  }
);

server.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

### 1.3 Ajouter le Dockerfile et le docker-compose.yml

Fichier `Dockerfile` :

```docker
FROM node:20-alpine

WORKDIR /app

COPY package.json ./
RUN npm install --production

COPY server.js ./

EXPOSE 3000

CMD ["npm", "start"]
```

Fichier `docker-compose.yml` :

```yaml
services:
  app:
    image: ghcr.io/VOTRE_USER/tp-runner-deploy:latest
    ports:
      - "3000:3000"
    restart: unless-stopped
```

<warning>
Remplacez <code>VOTRE_USER</code> par votre nom d'utilisateur
GitHub en minuscules dans le fichier
<code>docker-compose.yml</code>.
</warning>

### 1.4 Pousser le code

```bash
git add .
git commit -m "feat: application initiale"
git push origin main
```

## Étape 2 : installer le runner auto-hébergé

### 2.1 Préparer la machine

Connectez-vous à votre VM Linux (ou ouvrez WSL) et créez un
utilisateur dédié :

```bash
sudo useradd -m -s /bin/bash github-runner
sudo usermod -aG docker github-runner
```

Vérifiez que Docker fonctionne :

```bash
sudo su - github-runner
docker run --rm hello-world
```

### 2.2 Installer le runner

Restez connecté en tant que `github-runner`. Rendez-vous sur
GitHub dans les paramètres de votre dépôt : **Settings >
Actions > Runners > New self-hosted runner**.

Suivez les instructions affichées par GitHub pour votre système.
Lors de la configuration, utilisez ces paramètres :

- **Nom du runner** : `tp-deploy-runner`
- **Labels** : `deploy,linux,tp`
- **Dossier de travail** : `_work` (par défaut)

### 2.3 Installer le service

```bash
# Quitter le compte github-runner
exit

# Installer et demarrer le service
cd /home/github-runner/actions-runner
sudo ./svc.sh install github-runner
sudo ./svc.sh start
sudo ./svc.sh status
```

### 2.4 Vérifier l'inscription

Retournez dans **Settings > Actions > Runners** sur GitHub.
Votre runner doit apparaître avec le statut **Idle**.

Si le statut est **Offline**, vérifiez les logs :

```bash
journalctl -u actions.runner.* -n 50
```

## Étape 3 : écrire le workflow de build et push

Avant de déployer, il faut construire l'image Docker et la
pousser vers GHCR. Ce workflow s'exécute sur un runner
GitHub-hosted (pas sur votre runner auto-hébergé).

### 3.1 Créer le workflow de build

Créez le fichier `.github/workflows/build.yml` :

```yaml
name: Build and Push

on:
  push:
    branches: [main]
    paths-ignore:
      - '*.md'
      - 'docs/**'

permissions:
  contents: read
  packages: write

jobs:
  build:
    name: Build et push image Docker
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Se connecter a GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build et push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:latest
            ghcr.io/${{ github.repository }}:${{ github.sha }}
```

### 3.2 Tester le build

Poussez le workflow et vérifiez dans l'onglet Actions que le
build se termine avec succès et que l'image apparaît dans
l'onglet **Packages** du dépôt.

```bash
git add .github/workflows/build.yml
git commit -m "ci: ajout workflow build"
git push origin main
```

## Étape 4 : écrire le workflow de déploiement

### 4.1 Créer le workflow de déploiement

Créez le fichier `.github/workflows/deploy.yml`. Ce workflow
doit :

- Se déclencher après le succès du workflow de build
  (utiliser `workflow_run`)
- Cibler votre runner auto-hébergé
- Utiliser `concurrency` pour éviter les déploiements simultanés
- Nettoyer le workspace
- Tirer et déployer les images Docker
- Vérifier la santé de l'application
- Nettoyer les images inutilisées

Écrivez ce workflow en vous appuyant sur les exemples vus dans
le module. Assurez-vous de respecter toutes les bonnes pratiques
de sécurité.

### 4.2 Tester le déploiement

Poussez le workflow de déploiement et observez l'exécution :

```bash
git add .github/workflows/deploy.yml
git commit -m "cd: ajout workflow deploiement"
git push origin main
```

Vérifiez dans l'onglet Actions que :

1. Le workflow **Build and Push** se déclenche et réussit
2. Le workflow **Deploy** se déclenche après le build
3. Le job de déploiement s'exécute sur votre runner auto-hébergé
4. L'application répond sur `http://localhost:3000/health`

### 4.3 Valider manuellement

Sur la machine du runner, vérifiez :

```bash
# Verifier les conteneurs
docker compose ps

# Tester le endpoint
curl http://localhost:3000/health

# Verifier les logs applicatifs
docker compose logs
```

## Étape 5 : tester la robustesse du pipeline

### 5.1 Modifier l'application

Modifiez le fichier `server.js` pour changer le message de la
route principale :

```javascript
res.end("Hello from TP Runner - v2!");
```

Poussez la modification et observez le pipeline complet :
build, push, puis déploiement automatique.

### 5.2 Simuler un problème

Modifiez temporairement le health check dans le workflow de
déploiement pour pointer vers un endpoint qui n'existe pas
(`/healthz` par exemple). Poussez et observez : le workflow de
déploiement doit échouer au step de vérification de santé.

Corrigez ensuite le health check et repoussez pour vérifier que
le pipeline revient au vert.

### 5.3 Tester la concurrence

Si possible, poussez deux commits rapprochés et observez le
comportement de `concurrency`. Le deuxième déploiement doit
attendre que le premier se termine (grâce à
`cancel-in-progress: false`).

## Correction du TP {collapsible="true"}

### Workflow de déploiement (étape 4.1)

Voici le workflow de déploiement attendu :

```yaml
name: Deploy

on:
  workflow_run:
    workflows: ["Build and Push"]
    types: [completed]
    branches: [main]

jobs:
  deploy:
    name: Deploiement
    # Ne deployer que si le build a reussi
    if: >-
      github.event.workflow_run.conclusion
      == 'success'
    runs-on: [self-hosted, linux, deploy, tp]
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    timeout-minutes: 10
    steps:
      - name: Nettoyer le workspace
        run: |
          rm -rf $GITHUB_WORKSPACE/*
          rm -rf $GITHUB_WORKSPACE/.[!.]*

      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Se connecter a GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Deployer avec Docker Compose
        run: |
          docker compose pull
          docker compose up -d \
            --remove-orphans

      - name: Attendre le demarrage
        run: sleep 10

      - name: Verifier la sante
        run: |
          curl --fail \
            --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health

      - name: Nettoyer les images
        if: always()
        run: docker image prune -f
```

### Points de vérification

Pour valider que votre TP est complet, vérifiez ces éléments :

| Vérification                   | Attendu                        |
|--------------------------------|--------------------------------|
| Runner visible dans Settings   | Statut Idle                    |
| Labels du runner               | self-hosted, linux, deploy, tp |
| Utilisateur du runner          | github-runner (pas root)       |
| Dépôt                          | Privé                          |
| Build déclenché sur push main  | Oui                            |
| Deploy déclenché après build   | Oui                            |
| Deploy sur runner auto-hébergé | Oui                            |
| Health check fonctionnel       | curl retourne HTTP 200         |
| Concurrency configurée         | Oui                            |
| Nettoyage workspace            | Oui                            |
| Nettoyage images Docker        | Oui                            |
| timeout-minutes                | Défini                         |

### Difficultés courantes

**Le workflow deploy ne se déclenche pas.** Vérifiez que le nom
dans `workflows:` correspond exactement au `name:` du workflow
de build (sensible à la casse).

**Le runner ne prend pas le job.** Vérifiez que les labels dans
`runs-on` correspondent exactement aux labels du runner. Un
label manquant empêche l'assignation.

**Erreur de permissions sur GHCR.** Assurez-vous que le package
(image Docker) est bien visible par le runner. Dans les
paramètres du package sur GitHub, ajoutez le dépôt comme source
autorisée si nécessaire.

**curl échoue au health check.** L'application met peut-être
plus de 10 secondes à démarrer. Augmentez le `sleep` ou le
nombre de `--retry`.
