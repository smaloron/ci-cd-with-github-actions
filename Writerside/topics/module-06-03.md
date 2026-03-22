# Sécurité et bonnes pratiques

## Introduction

Installer un runner auto-hébergé, c'est ouvrir une porte entre
GitHub et votre infrastructure. Cette porte est nécessaire pour le
déploiement, mais elle doit être soigneusement gardée. Imaginez
que vous donnez un double de la clé de votre bureau à un coursier
de confiance. Vous ne laisseriez pas cette clé traîner dans un
hall d'immeuble accessible à tous, et vous limiteriez les pièces
auxquelles le coursier a accès.

C'est exactement la démarche que nous allons suivre : comprendre
les risques liés aux runners auto-hébergés, appliquer les règles
de sécurité indispensables, puis configurer un runner
spécifiquement optimisé pour le déploiement.

## Les risques de sécurité d'un runner auto-hébergé

Pourquoi les runners auto-hébergés méritent-ils une attention
particulière en matière de sécurité ? Parce que contrairement
aux runners GitHub-hosted, qui sont des machines éphémères
détruites après chaque job, un runner auto-hébergé est une
machine **persistante** qui tourne sur **votre infrastructure**.

Cela crée plusieurs vecteurs de risque qu'il faut comprendre
avant de les mitiger.

**Exécution de code arbitraire.** Un workflow GitHub Actions
exécute des commandes shell sur le runner. Si un utilisateur
malveillant peut déclencher un workflow (par exemple via une pull
request sur un dépôt public), il peut potentiellement exécuter
n'importe quel code sur votre machine. C'est le risque numéro un.

**Persistance entre les jobs.** Sur un runner GitHub-hosted, chaque
job démarre sur une machine vierge. Sur un runner auto-hébergé, le
workspace n'est pas nettoyé automatiquement. Un job malveillant
pourrait laisser des fichiers piégés qui seraient lus par le job
suivant, ou lire des fichiers laissés par un job précédent
(secrets, tokens, données applicatives).

**Accès réseau élargi.** Le runner auto-hébergé a accès à votre
réseau interne. Un workflow malveillant pourrait scanner votre
réseau, accéder à des services internes ou exfiltrer des données.

**Élévation de privilèges.** Si le runner a accès à Docker (ce qui
est nécessaire pour le déploiement), un workflow malveillant
pourrait monter le système de fichiers de l'hôte dans un
conteneur et obtenir un accès root à la machine.

```mermaid
flowchart TD
    A[Pull Request\nmalveillante] -->|Declenche| B[Workflow]
    B -->|Execute sur| C[Runner auto-heberge]
    C --> D[Code arbitraire\nsur votre machine]
    C --> E[Acces au\nreseau interne]
    C --> F[Lecture du workspace\ndes jobs precedents]
    C --> G[Acces Docker\n= acces root potentiel]

    style A fill:#ff6b6b,color:#fff
    style D fill:#ff6b6b,color:#fff
    style E fill:#ff6b6b,color:#fff
    style F fill:#ff6b6b,color:#fff
    style G fill:#ff6b6b,color:#fff
```

<warning>

La règle la plus importante de ce module : ne configurez
<b>jamais</b> un runner auto-hébergé sur un dépôt public. Sur un
dépôt public, n'importe qui peut ouvrir une `pull request` et
potentiellement exécuter du code sur votre runner. Réservez les
runners auto-hébergés aux dépôts privés, où seuls les
collaborateurs autorisés peuvent déclencher des workflows.
</warning>

### Exemple pratique : une PR malveillante {id="exemple-pr-malveillante"}

Voici ce qu'un attaquant pourrait inclure dans une `pull request
sur un dépôt public avec un runner auto-hébergé :

```yaml
# .github/workflows/attack.yml
# Ceci est un exemple pedagogique
# de ce qu'il NE FAUT PAS permettre
name: Malicious Workflow

on: pull_request

jobs:
  exploit:
    runs-on: [self-hosted, linux]
    steps:
      - name: Scanner le reseau interne
        run: |
          # Decouvrir les machines du reseau
          for i in $(seq 1 254); do
            ping -c 1 -W 1 192.168.1.$i \
              &>/dev/null \
              && echo "192.168.1.$i actif"
          done

      - name: Lire les fichiers sensibles
        run: |
          # Chercher des secrets dans le
          # workspace et l'environnement
          cat /home/github-runner/.env \
            2>/dev/null
          printenv | grep -i secret
```

Cet exemple illustre pourquoi l'accès au runner doit être
strictement contrôlé. Sur un dépôt privé, seuls les membres de
l'équipe peuvent proposer des workflows, ce qui réduit
considérablement le risque.

### Règles de sécurité essentielles

Maintenant que les risques sont identifiés, comment les mitiger ?
Voici les règles de sécurité à appliquer systématiquement. Aucune
n'est optionnelle : chacune couvre un vecteur d'attaque spécifique.

**Règle 1 : dépôts privés uniquement.** Comme vu précédemment,
n'utilisez jamais de runner auto-hébergé sur un dépôt public.
C'est non négociable.

**Règle 2 : utilisateur dédié avec permissions minimales.**
Le runner doit tourner sous un compte utilisateur dédié (comme
`github-runner`) qui n'a accès qu'aux répertoires et commandes
strictement nécessaires. Pas de droits `sudo` généraux.

```bash
# Creer un utilisateur avec des droits minimaux
sudo useradd -m -s /bin/bash github-runner

# Donner uniquement l'acces Docker
sudo usermod -aG docker github-runner

# NE PAS ajouter au groupe sudo
# NE PAS donner de droits sudoers
```

**Règle 3 : nettoyer le workspace entre les exécutions.**
Par défaut, le runner ne supprime pas les fichiers entre les
jobs. Ajoutez un step de nettoyage dans vos workflows, ou
configurez le runner pour supprimer le workspace
automatiquement :

```yaml
steps:
  # Au debut du job : nettoyer le workspace
  - name: Nettoyer le workspace
    run: |
      rm -rf $GITHUB_WORKSPACE/*
      rm -rf $GITHUB_WORKSPACE/.[!.]*

  # ... vos steps ...

  # A la fin du job : nettoyer aussi
  - name: Nettoyage final
    if: always()
    run: |
      rm -rf $GITHUB_WORKSPACE/*
      docker system prune -f
```

**Règle 4 : mettre à jour régulièrement.** Le runner
auto-hébergé doit être maintenu à jour, tout comme le système
d'exploitation. GitHub publie constamment des mises à jour de
sécurité pour le runner.

```bash
# Le runner se met a jour automatiquement
# par defaut, mais verifiez regulierement
cd /home/github-runner/actions-runner
./config.sh --check
```

**Règle 5 : limiter les dépôts autorisés.** Si votre runner est
enregistré au niveau de l'organisation (plutôt qu'au niveau du
dépôt), configurez-le pour n'accepter les jobs que de certains
dépôts spécifiques :

<procedure>
<step>
Aller dans les paramètres de l'organisation sur GitHub
</step>
<step>
Naviguer vers <b>Actions > Runner groups</b>
</step>
<step>
Créer un groupe de runners dédié
</step>
<step>
Restreindre le groupe à des dépôts spécifiques
</step>
</procedure>

**Règle 6 : ne pas stocker de secrets sur le runner.** Les secrets
doivent venir des secrets GitHub Actions, pas de fichiers `.env`
ou de variables d'environnement persistantes sur la machine du
runner.

| Règle                 | Risque couvert               | Implémentation          |
|-----------------------|------------------------------|-------------------------|
| Dépôts privés         | Exécution de code arbitraire | Configuration du dépôt  |
| Utilisateur dédié     | Élévation de privilèges      | `useradd` + permissions |
| Nettoyage workspace   | Fuite de données inter-jobs  | Steps de nettoyage      |
| Mises à jour          | Vulnérabilités connues       | Maintenance régulière   |
| Limiter les dépôts    | Surface d'attaque            | Runner groups           |
| Pas de secrets locaux | Fuite de credentials         | Secrets GitHub          |

### Exercice 3

Votre collègue a installé un runner auto-hébergé sur le serveur
de production. Voici sa configuration :

- Le runner tourne sous le compte `root`
- Il est enregistré sur un dépôt public (un fork open source)
- Le fichier `/root/.env` contient les variables de connexion à
  la base de données de production
- Aucun nettoyage de workspace n'est configuré
- Le runner n'a pas été mis à jour depuis 6 mois

Identifiez chaque problème de sécurité et proposez la correction
appropriée pour chacun.

#### Correction exercice 3 {collapsible="true"}

Voici les cinq problèmes identifiés et leurs corrections :

**Problème 1 : le runner tourne sous root.**
C'est le problème le plus grave. Un workflow malveillant aurait
un accès total à la machine. Correction : créer un utilisateur
dédié `github-runner` et réinstaller le runner sous ce compte.

**Problème 2 : dépôt public.**
N'importe qui peut forker le dépôt, modifier le workflow et
exécuter du code sur le serveur de production. Correction :
retirer le runner du dépôt public immédiatement. Ne l'utiliser
que sur des dépôts privés.

**Problème 3 : secrets dans un fichier local.**
Le fichier `/root/.env` avec les credentials de la base de
données est lisible par le runner (puisqu'il tourne en root).
Un workflow peut lire et exfiltrer ces données. Correction :
supprimer le fichier `.env`, utiliser les secrets GitHub Actions
ou les secrets d'environnement, et déplacer les credentials hors
de la portée du runner.

**Problème 4 : pas de nettoyage du workspace.**
Les fichiers d'un job précédent (code source, artefacts,
éventuels tokens temporaires) restent accessibles au job
suivant. Correction : ajouter un step de nettoyage au début et
à la fin de chaque job (`rm -rf $GITHUB_WORKSPACE/*`).

**Problème 5 : runner non mis à jour depuis 6 mois.**
Des vulnérabilités connues ont pu être corrigées entre-temps.
Correction : mettre à jour le runner et le système
d'exploitation. Planifier des mises à jour régulières
(mensuelles au minimum).

## Configurer un runner de déploiement

Un runner de déploiement a un rôle très spécifique : il ne build
pas, il ne teste pas, il **orchestre le déploiement**. Cette
spécialisation influe directement sur sa configuration.

Reprenons l'analogie du coursier. Votre runner de déploiement
est un réceptionniste d'immeuble. Il ne fabrique pas les colis
(build), il ne les contrôle pas (tests, scan de sécurité). Son
rôle est de réceptionner le colis validé (l'image Docker) et de
le mettre en place (déploiement). Il doit donc être rapide,
fiable, et disponible, mais pas nécessairement puissant.

**Ressources minimales.** Le runner de déploiement ne fait que
tirer des images Docker et exécuter `docker compose up`. Il n'a
pas besoin de 16 Go de RAM ou de 8 CPU. Une petite VM (2 vCPU,
2 Go de RAM) suffit amplement. La bande passante réseau est plus
importante que la puissance de calcul, car la majorité du temps
est consacré au téléchargement de l'image.

**Docker et Docker Compose obligatoires.** Ce sont les deux seuls
outils métier dont le runner a besoin. Assurez-vous que les
versions sont récentes et compatibles avec vos images.

**Un seul déploiement à la fois.** Deux déploiements simultanés
sur la même machine provoqueraient des conflits. La directive
`concurrency` dans le workflow garantit qu'un seul job de
déploiement s'exécute à la fois :

```yaml
jobs:
  deploy:
    runs-on: [self-hosted, linux, deploy]
    concurrency:
      group: deploy-production
      # Ne pas annuler un deploiement en cours
      cancel-in-progress: false
    steps:
      - uses: actions/checkout@v6

      - name: Se connecter au registre
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Deployer
        run: |
          docker compose pull
          docker compose up -d --remove-orphans

      - name: Nettoyer les images inutilisees
        run: docker image prune -f

      - name: Verifier la sante
        run: |
          sleep 10
          curl --fail --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health
```

**Le health check est indispensable.** Après un
`docker compose up`, le fait que la commande réussisse ne
garantit pas que l'application fonctionne. Le health check
vérifie que l'application répond effectivement aux requêtes.
Sans lui, un déploiement raté passerait inaperçu.

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant R as Runner deploiement
    participant D as Docker
    participant App as Application

    GH->>R: Job de deploiement
    R->>D: docker compose pull
    D-->>R: Image telechargee
    R->>D: docker compose up -d
    D->>App: Demarrage conteneurs
    R->>R: sleep 10 (attente demarrage)
    R->>App: curl /health
    alt Application OK
        App-->>R: HTTP 200
        R-->>GH: Job reussi
    else Application KO
        App-->>R: Timeout ou erreur
        R-->>GH: Job echoue
    end
```

**Nettoyage des images Docker.** Chaque déploiement télécharge
une nouvelle image. Sans nettoyage, le disque du runner se
remplit progressivement. La commande `docker image prune -f`
supprime les images qui ne sont plus référencées par aucun
conteneur.

<tip>

Pour une stratégie de nettoyage plus agressive, vous pouvez
programmer un cron job sur le runner qui exécute
<code>docker system prune -af --volumes</code> chaque semaine.
Attention : cette commande supprime aussi les volumes non
utilisés.

</tip>

### Exercice 4

Rédigez un workflow complet de déploiement qui respecte toutes
les bonnes pratiques vues dans ce module. Le workflow doit :

- Se déclencher uniquement sur un push sur la branche `main`
- Cibler un runner auto-hébergé avec les labels appropriés
- Utiliser `concurrency` pour empêcher les déploiements
  simultanés
- Nettoyer le workspace au début du job
- Se connecter à GHCR, tirer les images et déployer avec Docker
  Compose
- Vérifier la santé de l'application après déploiement
- Nettoyer les images Docker inutilisées

##### Correction exercice 4 {collapsible="true"}

```yaml
name: Deploiement production

on:
  push:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'

jobs:
  deploy:
    name: Deployer en production
    runs-on: [self-hosted, linux, deploy, production]
    environment:
      name: production
      url: https://mon-app.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    timeout-minutes: 15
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

      - name: Tirer et deployer les images
        run: |
          docker compose pull
          docker compose up -d \
            --remove-orphans

      - name: Verifier la sante
        run: |
          sleep 10
          curl --fail \
            --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health

      - name: Nettoyer les images inutilisees
        if: always()
        run: docker image prune -f
```

**Points notables de cette correction :**

- `paths-ignore` évite un déploiement quand seule la
  documentation change.
- `environment: production` permet de configurer une approbation
  manuelle dans les paramètres du dépôt.
- `cancel-in-progress: false` ne coupe jamais un déploiement en
  cours, même si un nouveau commit arrive.
- `timeout-minutes: 15` évite qu'un job bloqué monopolise le
  runner pendant 6 heures.
- Le nettoyage des images a `if: always()` pour s'exécuter même
  si le déploiement échoue (évite l'accumulation d'images).
- Le nettoyage du workspace est au début (pas seulement à la
  fin) pour garantir un état propre.

## Exercice final

Vous êtes responsable DevOps d'une petite équipe de 5
développeurs. L'équipe gère deux environnements : staging et
production. Chaque environnement dispose de son propre serveur
Linux. Actuellement, les déploiements sont manuels (connexion
SSH, `git pull`, `docker compose up`).

Votre mission : rédiger un document d'architecture qui décrit
la stratégie de runners auto-hébergés pour l'équipe. Ce document
doit couvrir :

1. **Inventaire des runners** : combien de runners, sur quelles
   machines, avec quels labels.
2. **Matrice de sécurité** : pour chaque risque identifié dans
   ce module, la mesure de mitigation choisie.
3. **Workflow de déploiement staging** : déclenché sur push sur
   `develop`, cible le runner staging.
4. **Workflow de déploiement production** : déclenché sur push
   sur `main`, cible le runner production, avec approbation
   manuelle via `environment`.
5. **Procédure de maintenance** : comment mettre à jour les
   runners et le système d'exploitation sans interrompre les
   déploiements.

### Correction exercice final {collapsible="true"}

**1. Inventaire des runners :**

| Runner | Machine | Labels |
|---|---|---|
| staging-deploy | staging-server | self-hosted, linux, deploy, staging |
| prod-deploy | prod-server | self-hosted, linux, deploy, production |

Chaque runner est installé sous un utilisateur dédié
`github-runner` avec accès au groupe `docker`. Les deux runners
sont enregistrés au niveau de l'organisation dans un groupe
restreint aux dépôts de l'équipe.

**2. Matrice de sécurité :**

| Risque | Mitigation |
|---|---|
| Code arbitraire via PR | Dépôts privés uniquement |
| Élévation de privilèges | Utilisateur dédié sans sudo |
| Fuite inter-jobs | Nettoyage workspace début et fin |
| Vulnérabilités runner | Mise à jour mensuelle planifiée |
| Surface d'attaque | Runner group restreint |
| Secrets exposés | Secrets GitHub + environnements |

**3. Workflow staging :**

```yaml
name: Deploy Staging

on:
  push:
    branches: [develop]
    paths-ignore: ['docs/**', '*.md']

jobs:
  deploy-staging:
    runs-on:
      [self-hosted, linux, deploy, staging]
    concurrency:
      group: deploy-staging
      cancel-in-progress: true
    timeout-minutes: 10
    steps:
      - run: rm -rf $GITHUB_WORKSPACE/*
      - uses: actions/checkout@v6
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - run: |
          docker compose pull
          docker compose up -d --remove-orphans
      - run: |
          sleep 10
          curl --fail --retry 3 \
            --retry-delay 5 \
            http://localhost:3000/health
      - if: always()
        run: docker image prune -f
```

Notez que `cancel-in-progress: true` est acceptable sur staging
(contrairement à la production) : on peut interrompre un
déploiement staging si un nouveau commit arrive.

**4. Workflow production :**

```yaml
name: Deploy Production

on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']

jobs:
  deploy-production:
    runs-on:
      [self-hosted, linux, deploy, production]
    environment:
      name: production
      url: https://mon-app.example.com
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    timeout-minutes: 15
    steps:
      - run: rm -rf $GITHUB_WORKSPACE/*
      - uses: actions/checkout@v6
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - run: |
          docker compose pull
          docker compose up -d --remove-orphans
      - run: |
          sleep 15
          curl --fail --retry 5 \
            --retry-delay 5 \
            http://localhost:3000/health
      - if: always()
        run: docker image prune -f
```

L'environnement `production` est configuré dans GitHub avec :
au moins 1 reviewer requis pour approbation, restriction aux
branches `main` uniquement.

**5. Procédure de maintenance :**

<procedure>
<step>
Vérifier qu'aucun job n'est en cours sur le runner :
<code>systemctl status actions.runner.*</code>
</step>
<step>
Arrêter le service runner :
<code>sudo ./svc.sh stop</code>
</step>
<step>
Mettre à jour le système :
<code>sudo apt update && sudo apt upgrade -y</code>
</step>
<step>
Mettre à jour Docker :
<code>sudo apt install --only-upgrade docker.io</code>
</step>
<step>
Le runner se met à jour automatiquement au
redémarrage. Vérifier dans les logs.
</step>
<step>
Redémarrer le service :
<code>sudo ./svc.sh start</code>
</step>
<step>
Vérifier dans GitHub que le statut est Idle.
</step>
</procedure>

Planifier cette maintenance mensuellement, hors heures de
déploiement (par exemple un samedi matin). Prévenir l'équipe
via Slack avant de couper le runner.

## Conclusion de la partie

La sécurité d'un runner auto-hébergé repose sur des règles
simples mais non négociables : dépôts privés, utilisateur dédié,
nettoyage systématique, mises à jour régulières. Un runner de
déploiement n'a pas besoin d'être puissant, mais il doit être
fiable et sécurisé. Avec les bonnes pratiques en place, il
devient le maillon final d'un pipeline CI/CD robuste, capable
de déployer automatiquement votre application sur votre propre
infrastructure.
