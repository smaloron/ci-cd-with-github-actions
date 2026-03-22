# Installation et configuration d'un runner

## Introduction

Installer un logiciel sur un serveur, tout le monde sait faire.
Mais installer un logiciel qui restera connecté en permanence à un
service externe, qui recevra des instructions à toute heure et les
exécutera de manière autonome, c'est une autre affaire. C'est un
peu comme installer une boîte aux lettres intelligente : elle doit
être bien fixée (service persistant), bien identifiée (labels), et
le facteur (GitHub) doit savoir exactement où elle se trouve.

Dans cette partie, nous allons installer un runner auto-hébergé
pas à pas, le configurer comme un service système, lui attribuer
des labels pour le cibler précisément, et vérifier qu'il
fonctionne depuis un workflow.

## Prérequis de la machine hôte

Avant de vous lancer dans l'installation, avez-vous vérifié que
votre machine est prête ? Un runner auto-hébergé est un programme
léger, mais il a tout de même besoin d'un environnement minimal
pour fonctionner correctement.

Le runner GitHub Actions est compatible avec Linux (x64 et ARM64),
macOS (x64 et ARM64) et Windows (x64). Dans ce cours, nous
travaillons exclusivement sur **Linux Ubuntu**, qui est le
système le plus courant pour les serveurs de déploiement.

Voici les prérequis techniques :

- **Système d'exploitation** : Ubuntu 22.04 ou 24.04 (LTS
  recommandé)
- **Architecture** : x64 (AMD/Intel) ou ARM64
- **Connectivité** : accès HTTPS sortant vers `github.com` et
  `*.actions.githubusercontent.com`
- **Espace disque** : au minimum 5 Go libres pour le runner et
  son workspace
- **Droits** : accès `sudo` pour l'installation en tant que
  service

Si votre runner est destiné au déploiement Docker (ce qui sera
notre cas dans le Module 7), ajoutez ces prérequis :

- **Docker Engine** installé et fonctionnel
- **Docker Compose** (v2, intégré au plugin Docker)
- L'utilisateur du runner doit appartenir au groupe `docker`

```bash
# Verifier que Docker est installe et fonctionnel
docker --version
docker compose version
docker run --rm hello-world

# Si l'utilisateur n'est pas dans le groupe docker
sudo usermod -aG docker $USER
# Puis se reconnecter pour appliquer
```

<warning>

Ne lancez jamais le runner en tant que root. Créez un utilisateur
dédié avec les permissions minimales nécessaires. Nous
détaillerons les règles de sécurité dans la partie suivante.
</warning>

### Exemple pratique : vérifier la connectivité {id="exemple-verifier-connectivite"}

Avant d'installer le runner, vérifiez que la machine peut
communiquer avec GitHub :

```bash
# Tester la connectivite vers GitHub
curl -s \
  -o /dev/null \
  -w "%{http_code}" \
  https://github.com
# Doit retourner 200 ou 301

# Tester l'acces aux services Actions
curl -s \
  -o /dev/null \
  -w "%{http_code}" \
  https://pipelines.actions.githubusercontent.com
# Doit retourner 200 ou 403 (pas de timeout)
```

Si vous obtenez un timeout, votre pare-feu bloque probablement le
trafic HTTPS sortant. Le runner a besoin d'un accès sortant sur le
port 443 vers les domaines GitHub.

## Processus d'installation pas à pas

Comment passe-t-on d'une machine Linux vierge à un runner connecté
à GitHub et prêt à recevoir des jobs ? Le processus est
étonnamment simple : GitHub fournit un script de configuration
interactif qui gère la majorité du travail.

L'installation se déroule en quatre grandes étapes : la création
d'un utilisateur dédié, le téléchargement du runner, la
configuration avec un jeton d'inscription, et la mise en service.

```mermaid
sequenceDiagram
    participant A as Administrateur
    participant S as Serveur
    participant G as GitHub

    A->>G: Settings > Actions > Runners
    G-->>A: Token d inscription + instructions
    A->>S: Creer utilisateur github-runner
    A->>S: Telecharger et extraire le runner
    A->>S: Lancer config.sh avec le token
    S->>G: Inscription du runner
    G-->>S: Confirmation
    A->>S: Installer et demarrer le service
    S->>G: Runner en ligne (Idle)
    Note over S,G: Le runner attend des jobs
```

### Étape 1 : créer un utilisateur dédié

La première bonne pratique est de ne jamais exécuter le runner
avec votre compte personnel ou, pire, avec le compte root.
Créez un utilisateur dédié :

```bash
# Creer un utilisateur systeme dedie
sudo useradd -m -s /bin/bash github-runner

# Si le runner doit utiliser Docker
sudo usermod -aG docker github-runner

# Basculer vers cet utilisateur
sudo su - github-runner
```

### Étape 2 : obtenir le jeton d'inscription

Rendez-vous dans les paramètres de votre dépôt (ou de votre
organisation) sur GitHub :

<procedure>
<step>
Aller dans <b>Settings</b> du dépôt
</step>
<step>
Dans le menu latéral, cliquer sur <b>Actions</b> puis
<b>Runners</b>
</step>
<step>
Cliquer sur <b>New self-hosted runner</b>
</step>
<step>
Sélectionner <b>Linux</b> et l'architecture <b>x64</b>
</step>
<step>
GitHub affiche les commandes d'installation avec un jeton
temporaire (valable 1 heure)
</step>
</procedure>

<note>

Le jeton affiché par GitHub est temporaire. Si vous ne l'utilisez
pas dans l'heure, retournez sur la page pour en générer un
nouveau.
</note>

### Étape 3 : télécharger et configurer le runner

GitHub affiche les commandes exactes à exécuter. Voici à quoi
elles ressemblent (les versions et hashes changent
régulièrement) :

```bash
# Creer le repertoire du runner
mkdir ~/actions-runner && cd ~/actions-runner

# Telecharger la derniere version du runner
curl -o actions-runner-linux-x64-2.321.0.tar.gz \
  -L https://github.com/actions/runner/releases/\
download/v2.321.0/\
actions-runner-linux-x64-2.321.0.tar.gz

# Verifier l'integrite du fichier (hash fourni
# par GitHub)
echo "HASH_FOURNI_PAR_GITHUB \
  actions-runner-linux-x64-2.321.0.tar.gz" \
  | shasum -a 256 -c

# Extraire l'archive
tar xzf \
  ./actions-runner-linux-x64-2.321.0.tar.gz
```

Lancez ensuite le script de configuration :

```bash
./config.sh \
  --url https://github.com/OWNER/REPO \
  --token VOTRE_TOKEN_TEMPORAIRE \
  --name mon-runner-deploy \
  --labels deploy,linux,production \
  --work _work \
  --runasservice
```

Le script vous posera quelques questions interactives :

- **Nom du runner** : un identifiant unique (par défaut le
  hostname de la machine)
- **Labels** : des étiquettes pour cibler ce runner depuis vos
  workflows
- **Dossier de travail** : le répertoire où les jobs seront
  exécutés (par défaut `_work`)

Les labels sont particulièrement importants. Ils permettent de
différencier vos runners quand vous en avez plusieurs. Par
exemple : `deploy` pour un runner de déploiement, `gpu` pour un
runner avec carte graphique, `staging` ou `production` pour
distinguer les environnements.

### Étape 4 : installer le runner comme service systemd

Un runner lancé manuellement dans un terminal s'arrête dès que
vous fermez la session SSH. Pour qu'il fonctionne en permanence,
installez-le comme service systemd :

```bash
# Revenir en utilisateur avec sudo
exit  # Quitter le compte github-runner

# Installer le service (en tant que root ou sudo)
cd /home/github-runner/actions-runner
sudo ./svc.sh install github-runner

# Demarrer le service
sudo ./svc.sh start

# Verifier le statut
sudo ./svc.sh status
```

Le service est maintenant configuré pour démarrer
automatiquement au boot de la machine. Vous pouvez le gérer avec
les commandes systemd habituelles :

```bash
# Verifier que le service est actif
systemctl status \
  actions.runner.OWNER-REPO.mon-runner-deploy

# Consulter les logs du runner
journalctl -u \
  actions.runner.OWNER-REPO.mon-runner-deploy \
  -f
```

### Exemple pratique : vérifier l'inscription {id="exemple-verifier-inscription"}

Une fois le service démarré, retournez dans les paramètres du
dépôt sur GitHub (**Settings > Actions > Runners**). Votre runner
doit apparaître avec le statut **Idle** (en attente de jobs) et
les labels que vous avez configurés.

```mermaid
stateDiagram-v2
    [*] --> Offline : Runner arrete
    Offline --> Idle : Service demarre
    Idle --> Active : Job assigne
    Active --> Idle : Job termine
    Idle --> Offline : Service arrete
    Active --> Offline : Erreur critique
```

Si le runner affiche **Offline**, vérifiez :

1. Que le service systemd est bien démarré
   (`sudo ./svc.sh status`)
2. Que la machine a accès à Internet (port 443 sortant)
3. Que le jeton n'a pas expiré lors de la configuration

## Cibler un runner depuis un workflow

À quoi sert un runner auto-hébergé si vos workflows ne savent pas
l'utiliser ? Le ciblage se fait via la directive `runs-on`, que
vous connaissez déjà. Mais au lieu de spécifier `ubuntu-latest`,
vous allez utiliser les labels de votre runner.

Quand GitHub Actions doit assigner un job, il cherche un runner
qui possède **tous les labels** listés dans `runs-on`. C'est un
ET logique, pas un OU.

```yaml
jobs:
  # Cible n'importe quel runner auto-heberge
  # sous Linux
  job-basique:
    runs-on: [self-hosted, linux]
    steps:
      - run: echo "Sur un runner auto-heberge"

  # Cible specifiquement le runner de deploiement
  deploy:
    runs-on: [self-hosted, linux, deploy]
    steps:
      - run: echo "Sur le runner de deploiement"

  # Cible le runner de production
  # (labels personnalises)
  deploy-prod:
    runs-on: [self-hosted, linux, production]
    steps:
      - run: echo "Sur le runner de production"
```

Trois labels sont ajoutés automatiquement à tout runner
auto-hébergé :

- `self-hosted` : distingue des runners GitHub-hosted
- Le système d'exploitation : `linux`, `macos` ou `windows`
- L'architecture : `x64` ou `ARM64`

Vos labels personnalisés (comme `deploy` ou `production`)
s'ajoutent à ceux-ci.

<warning>

Si aucun runner ne correspond aux labels demandés, le job reste
en file d'attente indéfiniment (jusqu'au timeout de 6 heures par
défaut). Vérifiez toujours que vos labels correspondent.
</warning>

### Exemple pratique : workflow de vérification {id="exemple-workflow-verification"}

Voici un workflow simple pour tester que votre runner auto-hébergé
fonctionne correctement. Il vérifie l'environnement disponible sur
le runner :

```yaml
name: Test du runner auto-heberge

on: workflow_dispatch

jobs:
  verify-runner:
    runs-on: [self-hosted, linux, deploy]
    steps:
      - name: Informations systeme
        run: |
          echo "Hostname: $(hostname)"
          echo "OS: $(uname -a)"
          echo "User: $(whoami)"
          echo "Docker: $(docker --version)"
          echo "Compose: \
            $(docker compose version)"

      - name: Verifier acces Docker
        run: docker run --rm hello-world

      - name: Espace disque
        run: df -h /
```

Déclenchez ce workflow manuellement depuis l'onglet Actions
(`workflow_dispatch`). Si tous les steps passent au vert, votre
runner est prêt pour le déploiement.

### Gérer les labels après installation

Les besoins évoluent. Vous pouvez modifier les labels d'un runner
après son installation, sans le réinstaller, directement depuis
l'interface GitHub :

<procedure>
<step>
Aller dans <b>Settings > Actions > Runners</b>
</step>
<step>
Cliquer sur le nom du runner
</step>
<step>
Dans la section <b>Labels</b>, ajouter ou supprimer des labels
</step>
<step>
Les changements prennent effet immédiatement
</step>
</procedure>

Vous pouvez aussi modifier les labels en ligne de commande en
relançant le script de configuration, mais la méthode via
l'interface est plus pratique pour des ajustements ponctuels.

### Exercice 2

Vous disposez de deux serveurs : un serveur de staging
(`staging-server`) et un serveur de production (`prod-server`).
Vous souhaitez installer un runner sur chacun.

1. Proposez un jeu de labels pour chaque runner, en veillant à
   ce qu'un workflow puisse cibler l'un ou l'autre
   spécifiquement, ou les deux à la fois.

2. Écrivez les directives `runs-on` pour trois jobs :
   - Un job qui s'exécute uniquement sur le runner de staging
   - Un job qui s'exécute uniquement sur le runner de production
   - Un job qui s'exécute sur n'importe lequel des deux

#### Correction exercice 2 {collapsible="true"}

**1. Labels proposés :**

Pour le serveur de staging :
`self-hosted`, `linux`, `x64` (automatiques) +
`deploy`, `staging` (personnalisés)

Pour le serveur de production :
`self-hosted`, `linux`, `x64` (automatiques) +
`deploy`, `production` (personnalisés)

Le label commun `deploy` permet de cibler les deux runners
indifféremment. Les labels `staging` et `production` permettent
de cibler un runner spécifique.

**2. Directives `runs-on` :**

```yaml
jobs:
  # Uniquement sur le runner de staging
  deploy-staging:
    runs-on: [self-hosted, linux, deploy, staging]
    steps:
      - run: echo "Deploiement staging"

  # Uniquement sur le runner de production
  deploy-production:
    runs-on: [self-hosted, linux, deploy, production]
    steps:
      - run: echo "Deploiement production"

  # Sur n'importe quel runner de deploiement
  health-check:
    runs-on: [self-hosted, linux, deploy]
    steps:
      - run: echo "Verification sante"
```

**Point d'attention** : le job `health-check` s'exécutera sur le
premier runner disponible portant le label `deploy`. Si les deux
runners sont libres, GitHub en choisit un arbitrairement. Si vous
avez besoin que le job s'exécute sur les deux, utilisez une
matrice de stratégie ou deux jobs distincts.

## Exercice final

Votre entreprise développe une API REST en Node.js. L'équipe
utilise GitHub Actions pour le CI (lint + tests) sur des runners
GitHub-hosted. Vous devez maintenant préparer le terrain pour le
déploiement automatisé.

Rédigez une documentation technique (en Markdown) destinée à
l'administrateur système, qui décrit :

1. Les prérequis à installer sur le serveur de production avant
   le runner (Docker, Docker Compose, utilisateur dédié)
2. Les commandes d'installation du runner, étape par étape
   (vous pouvez utiliser des placeholders pour les tokens et
   URLs)
3. Les labels à attribuer au runner et la justification de
   chaque label
4. La directive `runs-on` que le workflow de déploiement
   devra utiliser
5. Les commandes pour vérifier que le runner est opérationnel

### Correction exercice final {collapsible="true"}

Voici un exemple de documentation technique :

```markdown
# Installation du runner de déploiement

## Prérequis

### Logiciels requis

Installer Docker Engine et le plugin Compose :

    sudo apt update
    sudo apt install -y docker.io docker-compose-v2

Vérifier l'installation :

    docker --version
    docker compose version

### Utilisateur dédié

    sudo useradd -m -s /bin/bash github-runner
    sudo usermod -aG docker github-runner

## Installation du runner

    sudo su - github-runner
    mkdir ~/actions-runner && cd ~/actions-runner

    curl -o actions-runner-linux-x64-2.321.0.tar.gz \
      -L https://github.com/actions/runner/\
    releases/download/v2.321.0/\
    actions-runner-linux-x64-2.321.0.tar.gz

    tar xzf actions-runner-linux-x64-2.321.0.tar.gz

    ./config.sh \
      --url https://github.com/OWNER/REPO \
      --token TOKEN_GITHUB \
      --name prod-deploy-runner \
      --labels deploy,linux,production \
      --work _work

    exit

    cd /home/github-runner/actions-runner
    sudo ./svc.sh install github-runner
    sudo ./svc.sh start

## Labels et justification

| Label | Type | Justification |
|---|---|---|
| self-hosted | Auto | Distingue des GitHub-hosted |
| linux | Auto | Système d'exploitation |
| x64 | Auto | Architecture processeur |
| deploy | Custom | Identifie un runner de CD |
| production | Custom | Cible l'environnement |

## Utilisation dans le workflow

    jobs:
      deploy:
        runs-on: [self-hosted, linux, deploy, production]

## Vérification

1. Interface GitHub : Settings > Actions > Runners
   → statut "Idle"
2. Logs : journalctl -u actions.runner.* -f
3. Workflow de test : déclencher un workflow_dispatch
   avec le runs-on ci-dessus
```

**Points clés de cette documentation** :

- Elle suit un ordre logique : prérequis avant installation
- Elle utilise un utilisateur dédié (sécurité)
- Les labels sont justifiés (pas de label arbitraire)
- La vérification est prévue (on ne fait pas confiance
  aveuglément)

## Conclusion de la partie

Installer un runner auto-hébergé est un processus accessible :
créer un utilisateur, télécharger le runner, le configurer avec
un jeton GitHub, et l'installer comme service systemd. Les labels
sont la clé du ciblage : ils permettent à vos workflows de
diriger chaque job vers le bon runner. Mais un runner mal
sécurisé peut devenir une porte d'entrée sur votre
infrastructure. C'est ce que nous allons aborder dans la
prochaine partie.
