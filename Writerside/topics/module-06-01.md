# Pourquoi un runner auto-hébergé

## Introduction

Quand vous réservez une voiture de location pour un trajet
ponctuel, c'est pratique : pas d'entretien, pas d'assurance à
gérer, vous la rendez à la fin. Mais si vous devez faire le même
trajet chaque jour, avec du matériel spécifique dans le coffre, la
location devient coûteuse et contraignante. Acheter votre propre
véhicule prend alors tout son sens.

Les runners GitHub-hosted sont cette voiture de location :
parfaits pour des tâches standards et ponctuelles. Mais quand vos
besoins deviennent spécifiques (accès réseau privé, outils
préinstallés, déploiement sur vos machines), il est temps de
passer à votre propre runner. Voyons dans quels cas cette
transition se justifie.

## Les limites des runners GitHub-hosted

Avez-vous déjà essayé d'accéder à un serveur interne depuis un
workflow GitHub Actions ? Vous obtenez un timeout, car le runner
GitHub tourne dans le cloud Microsoft Azure, sans aucun accès à
votre réseau d'entreprise. C'est la première limite, et
probablement la plus contraignante.

Les runners hébergés par GitHub présentent plusieurs
caractéristiques qui peuvent devenir des limitations selon votre
contexte :

- Ils sont **éphémères** : chaque job démarre sur une machine
  vierge, ce qui signifie que tout doit être réinstallé à chaque
  exécution.
- Ils n'ont **aucun accès réseau privé** : impossible d'atteindre
  un serveur de staging, une base de données interne ou un
  registre d'images privé derrière un VPN.
- Ils offrent des **ressources matérielles fixes** : 4 vCPU et
  16 Go de RAM sur Ubuntu, sans possibilité de personnalisation.
- Ils consomment des **minutes facturées** : les dépôts privés
  disposent d'un quota mensuel, au-delà duquel chaque minute
  est payante.
- Ils ne disposent pas de **matériel spécialisé** : pas de GPU,
  pas d'architecture ARM native, pas de périphériques physiques.

Pour la phase de CI (lint, tests, build), ces limites sont
rarement bloquantes. Mais pour le déploiement, l'accès aux données
internes ou les tests sur matériel spécifique, elles deviennent
rédhibitoires.

Voici les caractéristiques des runners hébergés standard :

| Caractéristique | Linux           | Windows         | macOS           |
|-----------------|-----------------|-----------------|-----------------|
| vCPU            | 4               | 4               | 3 (M1)          |
| RAM             | 16 Go           | 16 Go           | 14 Go           |
| Stockage SSD    | 14 Go           | 14 Go           | 14 Go           |
| Coût/minute     | `$0.008`        | `$0.016`        | `$0.08`         |
| Réseau          | Internet public | Internet public | Internet public |

GitHub propose également des **runners plus puissants** (Larger
runners) sur les plans Team et Enterprise, avec jusqu'à 64 vCPU et
256 Go de RAM, mais à un coût significativement plus élevé.

### Exemple pratique : le runner GitHub bloqué {id="exemple-runner-bloque"}

Imaginons un workflow qui tente de déployer sur un serveur
interne :

```yaml
# Ce workflow ECHOUERA sur un runner GitHub-hosted
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deployer sur le serveur interne
        run: |
          # Le runner GitHub n'a pas acces
          # au reseau interne
          ssh deploy@192.168.1.50 \
            "cd /app && docker compose pull \
            && docker compose up -d"
```

Ce job échouera systématiquement : le runner GitHub ne peut pas
résoudre l'adresse `192.168.1.50` car elle appartient à un réseau
privé. Le runner auto-hébergé résout ce problème en s'exécutant
**directement sur le réseau cible**.

## Les cas d'usage du runner auto-hébergé

Quand est-ce qu'un runner auto-hébergé devient non seulement utile,
mais indispensable ? Prenons l'exemple d'une équipe qui développe
une application web avec une base de données PostgreSQL hébergée sur
un serveur interne. Leur pipeline de CI fonctionne parfaitement sur
les runners GitHub : lint, tests unitaires, build Docker. Mais au
moment du déploiement, ils sont bloqués. Leur serveur de production
n'est pas accessible depuis Internet.

Voici les principaux scénarios qui justifient un runner
auto-hébergé :

**Déploiement sur infrastructure privée.** C'est le cas le plus
fréquent. Votre serveur de staging ou de production n'est pas
exposé sur Internet, ou vous ne souhaitez pas ouvrir de port SSH
vers l'extérieur. Le runner tourne directement sur la machine
cible (ou sur une machine du même réseau) et exécute les commandes
de déploiement localement.

**Accès à un réseau interne.** Tests d'intégration contre une base
de données interne, appels à une API disponible uniquement sur le
réseau de l'entreprise, accès à un registre d'images privé : autant
de scénarios où le runner doit se trouver à l'intérieur du réseau.

**Contrôle de l'environnement d'exécution.** Vous avez besoin
d'outils spécifiques préinstallés, d'une version précise d'un SDK,
ou de configurations système particulières. Plutôt que de les
installer à chaque exécution, vous les maintenez sur votre runner.

**Besoins matériels spécifiques.** Entraînement de modèles de
machine learning sur GPU, tests sur architecture ARM, tests avec
des périphériques physiques (lecteurs de carte, imprimantes).

**Réduction des coûts.** Sur des dépôts privés avec un volume
important de CI (centaines de minutes par jour), un runner
auto-hébergé peut-être plus économique que les minutes GitHub
payantes.

```mermaid
flowchart TD
    A[Besoin identifie] --> B{Acces reseau\nprive requis ?}
    B -->|Oui| F[Runner auto-heberge]
    B -->|Non| C{Materiel\nspecifique requis ?}
    C -->|Oui| F
    C -->|Non| D{Volume CI\ntres eleve ?}
    D -->|Oui| F
    D -->|Non| E{Environnement\ncustom requis ?}
    E -->|Oui| G{Reinstallation\nacceptable ?}
    G -->|Non| F
    G -->|Oui| H[Runner GitHub-hosted]
    E -->|Non| H
```

### Runner GitHub-hosted vs auto-hébergé : comparaison

Le choix entre les deux types de runners n'est pas binaire. Dans
la pratique, la plupart des équipes **combinent les deux** : les
runners GitHub pour le CI (lint, tests, build) et un runner
auto-hébergé pour le CD (déploiement).

| Critère          | GitHub-hosted       | Auto-hébergé                  |
|------------------|---------------------|-------------------------------|
| Maintenance      | Aucune              | À votre charge                |
| Accès réseau     | Internet uniquement | Réseau local + Internet       |
| Environnement    | Vierge à chaque job | Persistant                    |
| Coût             | Minutes facturées   | Coût de la machine            |
| Sécurité         | Isolé par défaut    | Votre responsabilité          |
| Performance      | Fixe (2 vCPU, 7 Go) | Selon votre machine           |
| Mise à l'échelle | Automatique         | Manuelle                      |
| Dépôts publics   | Illimité et gratuit | Risqué (voir module sécurité) |

<note>

En pratique, la combinaison la plus courante est : runners
GitHub-hosted pour le CI (lint, tests, build d'image) et un
runner auto-hébergé pour le CD (déploiement sur votre
infrastructure). C'est l'architecture que nous mettrons en
place dans le Module 7.
</note>

### Exercice 1

Vous travaillez dans une startup qui développe une application web
déployée sur un serveur dédié OVH. Le serveur n'est accessible que
par SSH avec une clé privée. L'équipe utilise actuellement GitHub
Actions avec des runners GitHub-hosted pour le lint et les tests.
Elle souhaite automatiser le déploiement.

Rédigez un court argumentaire (5-10 lignes) expliquant pourquoi un
runner auto-hébergé est nécessaire pour le déploiement, et pourquoi
les runners GitHub-hosted restent pertinents pour le CI.

#### Correction exercice 1 {collapsible="true"}

Voici un argumentaire type :

Les runners GitHub-hosted sont parfaitement adaptés au CI (lint et
tests) : ils ne nécessitent aucune maintenance, offrent un
environnement propre à chaque exécution, et n'ont pas besoin
d'accéder au serveur de production. En revanche, pour le
déploiement, un runner auto-hébergé est nécessaire car :

1. **Accès réseau** : le serveur OVH n'est accessible que par SSH
   depuis des adresses autorisées. Un runner GitHub a une adresse
   IP dynamique et imprévisible, ce qui empêche de le whitelister
   de manière fiable.
2. **Sécurité** : stocker la clé SSH privée dans les secrets
   GitHub et l'utiliser depuis un runner cloud expose la clé en
   dehors de votre infrastructure. Un runner auto-hébergé sur le
   même réseau (ou directement sur le serveur) évite ce risque.
3. **Fiabilité** : le runner auto-hébergé peut exécuter
   `docker compose pull && docker compose up -d` directement,
   sans dépendre d'une connexion SSH distante sujette aux
   timeouts.

La combinaison CI sur GitHub-hosted et CD sur auto-hébergé offre
le meilleur des deux mondes.

## Conclusion de la partie

Les runners auto-hébergés répondent à un besoin précis : exécuter
des jobs GitHub Actions sur votre propre infrastructure, avec un
accès au réseau local et un contrôle total de l'environnement.
Ils ne remplacent pas les runners GitHub-hosted mais les
complètent, principalement pour les étapes de déploiement. Dans la
prochaine partie, nous verrons concrètement comment installer,
configurer et cibler un runner auto-hébergé.
