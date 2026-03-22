# Panorama des outils CI/CD

## Introduction

Vous savez maintenant pourquoi le CI/CD existe et comment un
pipeline est structuré. Mais avec quel outil le mettre en
place ? Le marché propose une dizaine de solutions majeures,
chacune avec ses forces et ses compromis.

C'est un peu comme choisir un véhicule : un camion, une
voiture citadine et un vélo répondent tous au besoin de "se
déplacer", mais chacun excelle dans un contexte différent.
De la même manière, Jenkins, GitLab CI et GitHub Actions
résolvent tous le problème du CI/CD, mais leur approche et
leur contexte d'utilisation diffèrent sensiblement.

## Les grands acteurs du marché

Comment s'y retrouver parmi les outils CI/CD disponibles ?
Plutôt que de dresser une liste exhaustive, concentrons-nous
sur les solutions que vous rencontrerez le plus souvent en
entreprise et comprenons ce qui les distingue.

**Jenkins** est le vétéran du domaine. Créé en 2011 (sous le
nom Hudson dès 2004), c'est un serveur d'automatisation
open source auto-hébergé. Jenkins est extrêmement flexible
grâce à son écosystème de plus de 1800 plugins, mais cette
flexibilité a un prix : la configuration est complexe, la
maintenance du serveur est à votre charge, et l'interface
a vieilli. Jenkins reste très présent dans les grandes
entreprises qui l'utilisent depuis des années.

**GitLab CI/CD** est intégré directement dans la plateforme
GitLab. Les pipelines sont définis dans un fichier
`.gitlab-ci.yml` à la racine du projet. Son point fort est
l'intégration native avec le reste de l'écosystème GitLab
(registre de conteneurs, gestion de projets, revue de code).
C'est un choix naturel pour les équipes déjà sur GitLab.

**CircleCI** est une plateforme cloud spécialisée dans le
CI/CD. Elle se distingue par ses performances (parallélisation
agressive, cache intelligent) et sa simplicité de
configuration. CircleCI est souvent choisi par les startups
et les projets open source pour sa rapidité de mise en place.

**Travis CI** a été pendant longtemps la référence pour les
projets open source sur GitHub. Sa configuration minimaliste
dans un fichier `.travis.yml` a popularisé l'approche
"CI as code". Bien que moins dominant aujourd'hui, il reste
utilisé dans de nombreux projets historiques.

**GitHub Actions** est la solution CI/CD intégrée à GitHub.
Lancée en 2019, elle a rapidement gagné en popularité grâce
à son intégration profonde avec l'écosystème GitHub et sa
marketplace d'actions réutilisables. C'est l'outil que nous
étudierons en détail dans cette formation.

#### Exemple pratique {id="exemple-comparaison"}

Pour illustrer les différences d'approche, voici comment
la même tâche — lancer des tests Node.js — se configure
dans trois outils différents :

**GitHub Actions** (`.github/workflows/test.yml`) :

```yaml
name: Tests
on: push
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '20'
      - run: npm ci
      - run: npm test
```

**GitLab CI** (`.gitlab-ci.yml`) :

```yaml
test:
  image: node:20
  script:
    - npm ci
    - npm test
```

**Jenkins** (`Jenkinsfile`) :

```groovy
pipeline {
  agent {
    docker { image 'node:20' }
  }
  stages {
    stage('Install') {
      steps { sh 'npm ci' }
    }
    stage('Test') {
      steps { sh 'npm test' }
    }
  }
}
```

Remarquez que GitLab CI est le plus concis pour ce cas
simple, que GitHub Actions offre un bon équilibre entre
lisibilité et flexibilité, et que Jenkins nécessite une
syntaxe Groovy plus verbeuse.

## Positionnement de GitHub Actions

Pourquoi avons-nous choisi GitHub Actions pour cette
formation ? Au-delà de sa popularité croissante, plusieurs
caractéristiques le rendent particulièrement adapté à
l'apprentissage et à l'usage professionnel.

**Intégration native avec GitHub.** Si votre code est sur
GitHub — ce qui est le cas de la majorité des projets
aujourd'hui — le CI/CD est à portée de clic. Pas de serveur
à installer, pas de compte tiers à créer, pas d'intégration
à configurer. Les résultats apparaissent directement dans
les `pull requests`.

**Approche événementielle.** GitHub Actions ne se limite pas
aux événements `push` et `pull_request`. Il peut réagir à
plus de 30 types d'événements GitHub : création d'une issue,
publication d'une release, ajout d'un commentaire, etc. Cette
richesse permet d'automatiser bien plus que le CI/CD
classique.

**Marketplace d'actions.** Des milliers d'actions
réutilisables sont disponibles sur la marketplace GitHub.
Besoin de déployer sur AWS ? Il y a une action. Scanner
les vulnérabilités ? Il y a une action. Envoyer une
notification Slack ? Il y a une action. Cette réutilisabilité
accélère considérablement la mise en place des pipelines.

**Runners hébergés et auto-hébergés.** GitHub fournit des
machines virtuelles gratuites (avec des limites) pour
exécuter vos workflows. Pour les besoins spécifiques
(déploiement sur infrastructure privée, GPU, performances),
vous pouvez installer vos propres runners.

```mermaid
flowchart TD
  A["GitHub Actions"] --> B["Intégration GitHub
  native"]
  A --> C["Événementiel
  30+ déclencheurs"]
  A --> D["Marketplace
  milliers d'actions"]
  A --> E["Runners flexibles
  hébergés ou auto-hébergés"]
  A --> F["Gratuit pour
  les dépôts publics"]

  style A fill:#e1f5fe
```

### Exercice 1

Pour chacun des scénarios suivants, indiquez quel outil
CI/CD vous recommanderiez et justifiez votre choix :

1. Une grande banque avec des serveurs internes et des
   exigences strictes de sécurité
2. Une startup de 5 personnes dont le code est sur GitHub
3. Une équipe qui utilise GitLab pour tout son workflow
   (issues, merge requests, registre Docker)

#### Correction exercice 1 {collapsible="true"}

1. **Jenkins** serait un choix pertinent pour la banque.
   Les exigences de sécurité imposent souvent de garder
   toute l'infrastructure en interne, sans dépendre de
   services cloud. Jenkins, auto-hébergé, permet un
   contrôle total sur l'environnement d'exécution. Les
   grandes entreprises ont généralement les ressources
   pour maintenir un serveur Jenkins.

2. **GitHub Actions** est le choix naturel pour la startup.
   Le code est déjà sur GitHub, l'intégration est immédiate,
   et la gratuité pour les dépôts publics (ou les minutes
   gratuites pour les dépôts privés) correspond au budget
   d'une jeune entreprise. La marketplace accélère la mise
   en place.

3. **GitLab CI/CD** est la réponse évidente. L'équipe
   utilise déjà GitLab pour tout son workflow, et le CI/CD
   est nativement intégré. Ajouter un outil externe
   créerait de la fragmentation et de la complexité
   inutile.

**Point important** : il n'y a pas de "meilleur" outil dans
l'absolu. Le meilleur outil est celui qui correspond le mieux
au contexte de l'équipe.

### Ce que GitHub Actions n'est pas

Il est tout aussi important de comprendre les limites de
GitHub Actions que ses forces. Cette clarté vous évitera de
l'utiliser pour des tâches pour lesquelles il n'est pas conçu.

GitHub Actions **n'est pas un orchestrateur de conteneurs**.
Si vous avez besoin de gérer des dizaines de conteneurs en
production avec du scaling automatique, du load balancing
et de la haute disponibilité, vous avez besoin de Kubernetes,
Docker Swarm ou d'un service managé (ECS, Cloud Run). GitHub
Actions peut **déclencher** un déploiement sur ces plateformes,
mais il ne les remplace pas.

GitHub Actions **n'est pas un serveur d'exécution permanent**.
Les runners hébergés par GitHub sont éphémères : ils sont
créés pour un job et détruits ensuite. Les workflows ont une
durée maximale de 6 heures. Pour des tâches longues ou
continues, d'autres outils sont plus appropriés.

GitHub Actions **n'est pas gratuit sans limites**. Les dépôts
privés disposent d'un quota mensuel de minutes (2000 pour
le plan gratuit). Au-delà, les minutes sont facturées.
Les runners auto-hébergés permettent de contourner cette
limite.

#### Exercice 2

Un collègue propose d'utiliser GitHub Actions pour :

1. Lancer les tests à chaque pull request
2. Héberger une API en continu
3. Déployer une image Docker sur un serveur
4. Monitorer les performances de l'application 24h/24

Pour chaque cas, indiquez si GitHub Actions est adapté ou
non, et justifiez brièvement.

##### Correction exercice 2 {collapsible="true"}

1. **Adapté.** C'est exactement le cas d'usage principal de
   GitHub Actions. Les tests sont exécutés à chaque PR, le
   résultat est affiché directement dans l'interface GitHub.

2. **Non adapté.** GitHub Actions exécute des tâches
   ponctuelles (jobs), pas des services permanents. Pour
   héberger une API, il faut un serveur ou un service cloud
   (VPS, Heroku, Cloud Run, etc.).

3. **Adapté.** GitHub Actions peut construire l'image,
   la pousser dans un registre, puis déclencher le
   déploiement sur le serveur (via un runner auto-hébergé
   ou une connexion SSH).

4. **Non adapté.** Le monitoring continu nécessite un
   service qui tourne en permanence. GitHub Actions peut
   au mieux lancer des vérifications périodiques via
   `schedule` (par exemple toutes les 5 minutes), mais
   ce n'est pas un outil de monitoring. Des solutions
   comme Prometheus, Grafana ou Datadog sont conçues
   pour cela.

## Exercice final

Rédigez un tableau comparatif de trois outils CI/CD de votre
choix parmi ceux présentés dans cette partie. Pour chaque
outil, précisez :

- Le type d'hébergement (cloud, auto-hébergé, hybride)
- Le format de configuration (YAML, Groovy, etc.)
- Le principal point fort
- La principale limite
- Un cas d'usage idéal

Justifiez en quelques lignes pourquoi GitHub Actions est
le choix retenu pour cette formation.

### Correction exercice final {collapsible="true"}

| Critère       | GitHub Actions                  | GitLab CI                 | Jenkins                    |
|---------------|---------------------------------|---------------------------|----------------------------|
| Hébergement   | Cloud + self-hosted             | Cloud + self-hosted       | Auto-hébergé               |
| Configuration | YAML                            | YAML                      | Groovy (Jenkinsfile)       |
| Point fort    | Intégration GitHub, marketplace | Écosystème GitLab complet | Flexibilité maximale       |
| Limite        | Dépendance à GitHub             | Dépendance à GitLab       | Maintenance complexe       |
| Cas idéal     | Projets sur GitHub              | Équipes full GitLab       | Grandes entreprises legacy |

**Justification du choix de GitHub Actions** : dans le cadre
de cette formation, GitHub Actions est le choix le plus
pertinent, car GitHub est la plateforme d'hébergement de
code la plus utilisée, ce qui maximise l'applicabilité des
compétences acquises. De plus, son approche déclarative en
YAML est accessible aux débutants, et sa marketplace permet
de construire rapidement des pipelines fonctionnels. Enfin,
la gratuité pour les dépôts publics permet de pratiquer
sans contrainte budgétaire.

## Conclusion de la partie

Vous avez maintenant une vision claire du paysage des outils
CI/CD. Jenkins, GitLab CI, CircleCI, Travis CI et GitHub
Actions répondent tous au même besoin fondamental, mais
avec des approches et des contextes d'utilisation différents.
Vous comprenez pourquoi GitHub Actions s'impose comme un
choix solide pour la majorité des projets hébergés sur
GitHub, tout en connaissant ses limites. Dans la prochaine
partie, nous verrons comment concevoir un pipeline avant
même d'écrire la première ligne de YAML.
