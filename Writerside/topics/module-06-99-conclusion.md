# Conclusion

Ce module vous a fait passer de l'autre côté du miroir : au lieu
de confier l'exécution de vos jobs à des machines anonymes dans
le cloud GitHub, vous avez appris à déployer votre propre agent
sur votre infrastructure. Vous avez compris pourquoi les runners
auto-hébergés existent, comment les installer et les configurer,
quels risques de sécurité ils introduisent, et comment les
transformer en runners de déploiement fiables.

En reprenant les objectifs du module :

- **Expliquer les cas d'usage** : la partie 1 a détaillé les
  limites des runners GitHub-hosted et les scénarios où un runner
  auto-hébergé devient nécessaire (accès réseau privé,
  déploiement, matériel spécifique, réduction des coûts).
- **Installer et configurer** : la partie 2 vous a guidé pas à
  pas dans l'installation (utilisateur dédié, téléchargement,
  configuration, service systemd).
- **Attribuer des labels et cibler** : la partie 2 a également
  couvert le système de labels et la directive `runs-on` pour
  diriger les jobs vers le bon runner.
- **Appliquer les règles de sécurité** : la partie 3 a présenté
  les six règles essentielles (dépôt privé, utilisateur dédié,
  nettoyage, mises à jour, restriction des dépôts, pas de
  secrets locaux).
- **Configurer un runner de déploiement** : la partie 3 a montré
  comment spécialiser un runner pour le déploiement Docker avec
  concurrency, health check et nettoyage.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel est le principal risque d'un runner
auto-hébergé configuré sur un dépôt public ?

- A. Le runner consomme trop de bande passante
- B. Les workflows sont plus lents qu'avec un runner GitHub-hosted
- C. N'importe qui peut ouvrir une PR et exécuter du code sur
   votre machine
- D. GitHub facture plus cher les runners auto-hébergés

**Question 2** : Quels labels sont automatiquement attribués à un
runner auto-hébergé Linux x64 ?

- A. `self-hosted`, `ubuntu`, `x64`
- B. `self-hosted`, `linux`, `x64`
- C. `custom`, `linux`, `amd64`
- D. `github-runner`, `linux`, `x86_64`

**Question 3** : Quelle commande permet d'installer le runner
comme service systemd persistant ?

- A. `./run.sh --service`
- B. `systemctl enable github-runner`
- C. `sudo ./svc.sh install <utilisateur>`
- D. `./config.sh --runasservice --permanent`

**Question 4** : Pourquoi la directive `cancel-in-progress: false`
est-elle recommandée pour un job de déploiement en production ?

- A. Pour économiser des minutes de runner
- B. Pour éviter d'interrompre un déploiement en cours et laisser
   l'application dans un état instable
- C. Pour permettre à plusieurs déploiements de s'exécuter en
   parallèle
- D. Pour que le job ne soit jamais annulé, même manuellement

**Question 5** : Quelle est la bonne pratique pour gérer les
secrets nécessaires au déploiement sur un runner auto-hébergé ?

- A. Les stocker dans un fichier `.env` sur le runner
- B. Les coder en dur dans le workflow YAML
- C. Utiliser les secrets GitHub Actions et les injecter via `env:`
- D. Les stocker dans les variables d'environnement système du
   runner

### Questions ouvertes

**Question 1** : Dans quels cas est-il justifié de combiner des
runners GitHub-hosted et des runners auto-hébergés dans un même
pipeline CI/CD ? Décrivez une architecture type.

**Question 2** : Expliquez pourquoi un health check après
déploiement est indispensable et décrivez ce qui pourrait mal
se passer sans lui.

**Question 3** : Un collègue vous propose d'installer le runner
auto-hébergé en tant que root pour éviter les problèmes de
permissions Docker. Rédigez un argumentaire pour le convaincre
de ne pas le faire, et proposez une alternative.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

Sur un dépôt public, n'importe quel utilisateur GitHub peut
forker le dépôt, modifier le fichier de workflow et ouvrir une
pull request. Si le workflow se déclenche sur `pull_request`, le
code de l'attaquant s'exécute sur le runner auto-hébergé, qui a
accès au réseau interne et à la machine hôte.

#### Réponse 2 : **B**

Trois labels sont attribués automatiquement : `self-hosted` (pour
distinguer des runners GitHub-hosted), le système d'exploitation
(`linux`, `macos` ou `windows`), et l'architecture (`x64` ou
`ARM64`). Les labels comme `ubuntu` ou `amd64` n'existent pas par
défaut.

#### Réponse 3 : **C**

La commande `sudo ./svc.sh install <utilisateur>` installe le
runner comme service systemd qui s'exécutera sous le compte
utilisateur spécifié. Le service démarre automatiquement au boot
de la machine et peut être géré avec les commandes systemd
standard.

#### Réponse 4 : **B**

Avec `cancel-in-progress: true`, un nouveau déploiement
annulerait celui en cours. Or, un déploiement interrompu peut
laisser l'application dans un état incohérent (anciens conteneurs
stoppés, nouveaux pas encore démarrés). Avec `false`, le nouveau
déploiement attend la fin du précédent.

#### Réponse 5 : **C**

Les secrets doivent être stockés dans les secrets GitHub Actions
(au niveau du dépôt ou de l'environnement) et injectés dans les
steps via la syntaxe `${{ secrets.NOM_SECRET }}` et le bloc
`env:`. Cette approche garantit que les secrets sont chiffrés au
repos, masqués dans les logs, et ne persistent pas sur la machine
du runner.

### Réponses aux questions ouvertes

#### Réponse 1

La combinaison runners GitHub-hosted et auto-hébergés est
justifiée quand le pipeline comprend des étapes qui n'ont pas
les mêmes besoins d'infrastructure. L'architecture type est :
les runners GitHub-hosted exécutent les étapes de CI (lint, tests
unitaires, build de l'image Docker, scan de sécurité) car ces
étapes n'ont pas besoin d'accéder au réseau interne et
bénéficient de l'isolation éphémère. Le runner auto-hébergé
exécute uniquement le déploiement, car il a besoin d'accéder au
serveur cible et à Docker pour orchestrer la mise en production.
Cette séparation respecte le principe du moindre privilège :
chaque runner n'a accès qu'à ce dont il a besoin.

#### Réponse 2

Un health check vérifie que l'application répond correctement
après le déploiement. Sans lui, un déploiement peut sembler
réussi (la commande `docker compose up` retourne un code 0)
alors que l'application ne démarre pas (erreur de configuration,
port déjà occupé, dépendance manquante, migration de base de
données échouée). Le workflow afficherait un statut vert, et
l'équipe ne serait alertée que par les utilisateurs signalant
une panne. Le health check transforme un problème silencieux en
échec visible et immédiat.

#### Réponse 3

Exécuter le runner en tant que root est dangereux pour plusieurs
raisons. Premièrement, tout workflow exécuté sur ce runner
dispose de privilèges administrateur complets sur la machine : un
workflow malveillant ou un bug pourrait supprimer des fichiers
système, modifier des configurations réseau ou installer des
logiciels non autorisés. Deuxièmement, l'accès Docker en tant
que root permet de monter n'importe quel répertoire du système
hôte dans un conteneur, ce qui aggrave encore les risques.

L'alternative est de créer un utilisateur dédié `github-runner`
et de l'ajouter au groupe `docker` :

```bash
sudo useradd -m -s /bin/bash github-runner
sudo usermod -aG docker github-runner
```

Cette approche résout les problèmes de permissions Docker sans
accorder de privilèges root. L'utilisateur peut exécuter les
commandes Docker nécessaires au déploiement, sans pouvoir
modifier le système.

## Conclusion du module

### Ce que vous avez appris

Vous savez désormais quand et pourquoi utiliser un runner
auto-hébergé : accès au réseau privé, déploiement sur votre
infrastructure, besoins matériels spécifiques, ou optimisation
des coûts. Vous maîtrisez le processus d'installation complet,
de la création de l'utilisateur dédié à la mise en service
systemd. Vous connaissez le système de labels qui permet de
cibler précisément un runner depuis un workflow.

Vous avez intégré les règles de sécurité fondamentales : dépôts
privés uniquement, utilisateur sans privilèges root, nettoyage
du workspace, mises à jour régulières, restriction des dépôts
autorisés, et secrets gérés par GitHub. Enfin, vous savez
configurer un runner spécialisé pour le déploiement Docker avec
les garde-fous nécessaires (concurrency, health check, nettoyage
des images).

### Aller plus loin

Pour approfondir le sujet des runners auto-hébergés, vous pouvez
explorer les runners éphémères (option `--ephemeral` qui détruit
le runner après chaque job, similaire au comportement
GitHub-hosted), les runner groups au niveau de l'organisation
pour gérer des flottes de runners, et les solutions comme
Actions Runner Controller (ARC) qui permettent de provisionner
des runners auto-hébergés dynamiquement sur Kubernetes.

### Conseils pour la pratique professionnelle

En entreprise, commencez par un runner de déploiement pour le
staging avant de passer à la production. Documentez l'installation
et la configuration de chaque runner dans un README ou un wiki
d'équipe. Planifiez une maintenance mensuelle (mises à jour OS,
Docker, runner). Surveillez l'espace disque du runner et mettez
en place des alertes. Traitez votre runner comme n'importe quel
serveur de production : il mérite le même soin.

### Ressources complémentaires

- Documentation officielle des runners auto-hébergés :
  https://docs.github.com/en/actions/hosting-your-own-runners
- Actions Runner Controller (ARC) pour Kubernetes :
  https://github.com/actions/actions-runner-controller
- Guide de sécurité GitHub Actions :
  https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
- Multipass pour créer des VM locales :
  https://multipass.run

### Mot de fin

Avec ce module, vous disposez de toutes les briques pour relier
GitHub Actions à votre propre infrastructure. Le runner
auto-hébergé est le pont entre le monde du CI dans le cloud et le
monde réel de vos serveurs. Dans le Module 7, vous assemblerez
toutes les pièces du puzzle : lint, tests, build, scan de
sécurité et déploiement, pour construire un pipeline de
production complet de bout en bout. Vous êtes prêt.
