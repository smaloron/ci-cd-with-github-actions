# Anatomie d'un pipeline CI/CD

## Introduction

Maintenant que vous comprenez pourquoi le CI/CD existe, il est
temps de regarder **comment** il se concrétise. Un pipeline CI/CD
n'est pas une boîte noire mystérieuse : c'est une succession
d'étapes logiques, chacune avec un rôle précis.

Pensez à un contrôle qualité dans une boulangerie industrielle.
Avant qu'un pain n'arrive en rayon, il passe par plusieurs postes :
vérification des ingrédients, contrôle de la forme, test de
cuisson, emballage, puis expédition. Chaque poste peut rejeter
le produit. Si la farine est périmée, inutile de pétrir la pâte.
Un pipeline CI/CD fonctionne exactement de la même manière.

## Les étapes classiques et leur ordre logique

Quels sont les postes de contrôle d'un pipeline CI/CD typique ?
Pourquoi sont-ils organisés dans cet ordre précis ? Ce n'est pas
un hasard : chaque étape est positionnée de façon à maximiser
l'efficacité de la détection des problèmes.

Voici les étapes classiques d'un pipeline de production, de la
plus rapide à la plus longue :

```mermaid
flowchart TD
  A["1 - Lint / Analyse statique
  ~30 secondes"] --> B["2 - Tests unitaires
  ~2-5 minutes"]
  B --> C["3 - Tests d'intégration
  ~5-15 minutes"]
  C --> D["4 - Build de l'artefact
  ~3-10 minutes"]
  D --> E["5 - Scan de sécurité
  ~2-5 minutes"]
  E --> F["6 - Déploiement staging
  ~2-5 minutes"]
  F --> G["7 - Tests de validation
  ~5-15 minutes"]
  G --> H["8 - Déploiement production
  ~2-5 minutes"]

  style A fill:#e8f5e9
  style B fill:#e8f5e9
  style C fill:#fff3e0
  style D fill:#fff3e0
  style E fill:#fce4ec
  style F fill:#e3f2fd
  style G fill:#e3f2fd
  style H fill:#f3e5f5
```

**Le lint et l'analyse statique** constituent la première ligne
de défense. Le linter vérifie le respect des conventions de
code (indentation, nommage, imports inutilisés) et détecte
certaines erreurs évidentes sans même exécuter le code. C'est
l'étape la plus rapide — souvent moins de 30 secondes — et
elle attrape les problèmes les plus simples.

**Les tests unitaires** vérifient que chaque fonction, chaque
méthode, fait ce qu'elle est censée faire, isolément.
Ils s'exécutent rapidement, car ils ne dépendent d'aucun
service externe (pas de base de données, pas d'API).

**Les tests d'intégration** vérifient que les composants
fonctionnent correctement ensemble. Ils nécessitent souvent
des services auxiliaires (base de données, cache) et prennent
donc plus de temps.

**Le build de l'artefact** produit le livrable final : une
image Docker, un binaire, un package. C'est le moment où le
code source devient un produit déployable.

**Le scan de sécurité** analyse l'artefact construit à la
recherche de vulnérabilités connues dans les dépendances ou
dans l'image de base.

**Le déploiement sur staging** installe l'artefact dans un
environnement identique à la production pour une dernière
vérification.

**Les tests de validation** ou smoke tests (tests de fumée) vérifient
que l'application fonctionne dans son environnement réel :
les pages s'affichent, les API répondent, la base de données
est accessible.

**Le déploiement en production** est l'étape finale : le
livrable validé est mis à disposition des utilisateurs.

#### Exemple pratique {id="exemple-pipeline-node"}

Voici à quoi ressemble un pipeline simplifié pour une
application Node.js avec une base de données PostgreSQL :

```mermaid
flowchart TD
  A[Push sur main] --> B[ESLint + Prettier]
  B --> C[Jest - Tests unitaires]
  C --> D["Jest - Tests d'intégration
  avec PostgreSQL"]
  D --> E["docker build
  Image de l'application"]
  E --> F["Trivy - Scan de
  vulnérabilités"]
  F --> G["docker compose up
  sur staging"]
  G --> H["curl /health
  Vérification"]
  H --> I["docker compose up
  sur production"]

  style A fill:#e1f5fe
  style I fill:#c8e6c9
```

Chaque flèche représente une dépendance : si une étape échoue,
les suivantes ne s'exécutent pas. C'est le principe du
**fail fast**.

#### Exercice 1

Un collègue propose le pipeline suivant pour une application
Python Flask :

1. Build de l'image Docker
2. Déploiement en production
3. Lancement des tests
4. Lint avec flake8

Identifiez les problèmes dans cet ordre et proposez un
ordre corrigé en justifiant chaque repositionnement.

##### Correction exercice 1 {collapsible="true"}

Le pipeline proposé comporte plusieurs problèmes majeurs :

**Problème 1** : Le lint (étape 4) arrive en dernier alors
qu'il devrait être en premier. Le lint est l'étape la plus
rapide et détecte les erreurs les plus évidentes. Le placer
à la fin gaspille du temps de build et de déploiement pour
du code qui contient peut-être des erreurs triviales.

**Problème 2** : Le build (étape 1) se fait avant les tests
(étape 3). On construit un artefact potentiellement défectueux.

**Problème 3** : Le déploiement en production (étape 2) se fait
avant les tests. C'est le problème le plus grave : on déploie
du code non validé directement aux utilisateurs.

**Ordre corrigé** :

1. **Lint avec flake8** — Rapide, détecte les erreurs de style
   et les problèmes statiques
2. **Lancement des tests** — Valide le comportement du code
3. **Build de l'image Docker** — Construit l'artefact validé
4. **Déploiement en production** — Déploie uniquement le code
   validé et construit

## La notion de fail fast

Pourquoi le lint passe-t-il toujours avant les tests, et les
tests unitaires avant les tests d'intégration ? Le principe
est simple : les étapes les plus rapides et les plus
susceptibles d'échouer passent en premier.

Si votre code contient une erreur de syntaxe que le linter
détecte en 10 secondes, il serait absurde d'attendre 15 minutes
de tests d'intégration pour l'apprendre. Le **fail fast**
garantit que le développeur reçoit le feedback le plus rapide
possible.

Ce principe s'applique aussi au sein d'une même étape. Dans
une suite de tests, les tests les plus rapides devraient
idéalement s'exécuter en premier. Certains frameworks de
test permettent de trier les tests par durée d'exécution.

```mermaid
flowchart LR
  A["Lint
  10s"] -->|Échec ?| B["STOP
  Feedback immédiat"]
  A -->|OK| C["Tests unitaires
  2min"]
  C -->|Échec ?| D["STOP
  Feedback rapide"]
  C -->|OK| E["Tests intégration
  10min"]
  E -->|Échec ?| F["STOP
  Feedback avant build"]
  E -->|OK| G["Build + Deploy
  15min"]

  style B fill:#ffcdd2
  style D fill:#ffcdd2
  style F fill:#ffcdd2
  style G fill:#c8e6c9
```

### La notion d'artefact immuable

Avez-vous déjà cuisiné un plat, goûté pour vérifier
l'assaisonnement, puis ajouté des épices avant de servir ?
Si un convive se plaint, vous ne savez pas si le problème
vient de votre recette validée ou des épices ajoutées après.
En CI/CD, on applique le principe de l'**artefact immuable** :
on construit une seule fois, et on déploie exactement le même
artefact partout.

Concrètement, cela signifie que l'image Docker construite à
l'étape de build est exactement la même que celle déployée
en staging, puis en production. On ne reconstruit pas pour
chaque environnement. On ne modifie pas l'artefact entre
les étapes.

Ce qui change entre les environnements, ce sont les
**variables de configuration** (URL de base de données,
clés d'API, niveau de log), jamais l'artefact lui-même.

```mermaid
flowchart TD
  A["Code source"] --> B["Build unique
  Image Docker v1.2.3"]
  B --> C["Tests sur l'image"]
  C --> D["Déploiement staging
  Même image + config staging"]
  D --> E["Déploiement production
  Même image + config production"]

  style B fill:#fff9c4
  style D fill:#e3f2fd
  style E fill:#c8e6c9
```

Cette approche garantit que ce qui a été testé est exactement
ce qui sera déployé. Plus de "ça marchait en staging mais pas
en prod" causé par une différence de build.

### Exercice 2

Votre collègue propose de modifier le `Dockerfile` entre
le déploiement staging et le déploiement production pour
ajouter une variable d'environnement spécifique à la
production. Expliquez pourquoi c'est une mauvaise pratique
et proposez une alternative.

#### Correction exercice 2 {collapsible="true"}

**Pourquoi c'est une mauvaise pratique** : modifier le
Dockerfile entre staging et production signifie reconstruire
l'image. L'image déployée en production n'est donc plus
celle qui a été testée en staging. On perd la garantie
que l'artefact validé est celui qui est déployé. Un bug
pourrait être introduit par la modification du Dockerfile
elle-même.

**Alternative** : utiliser des variables d'environnement
externes à l'image. L'image Docker reste identique, et la
configuration spécifique à chaque environnement est injectée
au moment du déploiement via :

- Des variables d'environnement dans le `docker-compose.yml`
- Un fichier `.env` spécifique à chaque environnement
- Des secrets gérés par l'orchestrateur (GitHub Actions
  secrets, Vault, etc.)

Ainsi, la même image `mon-app:v1.2.3` tourne en staging avec
`DATABASE_URL=postgres://staging-db:5432/app` et en production
avec `DATABASE_URL=postgres://prod-db:5432/app`, sans aucune
reconstruction.

## Exercice final

Vous devez concevoir le pipeline CI/CD d'une application web
composée de :

- Un frontend React
- Un backend Node.js avec Express
- Une base de données PostgreSQL

Dessinez (en texte ou en diagramme) le pipeline complet en
respectant les principes suivants :

- Fail fast : les étapes rapides en premier
- Artefact immuable : un seul build par composant
- Au moins 6 étapes distinctes

Pour chaque étape, indiquez son nom, sa durée estimée, et
justifiez sa position dans le pipeline.

### Correction exercice final {collapsible="true"}

Voici un pipeline possible :

```mermaid
flowchart TD
  A["1 Lint frontend + backend
  ESLint, Prettier
  ~30s"] --> B["2 Tests unitaires
  Jest frontend + backend
  ~3min"]
  B --> C["3 Tests d'intégration backend
  avec PostgreSQL
  ~8min"]
  C --> D["4 Build des images Docker
  Frontend + Backend
  ~5min"]
  D --> E["5 Scan de sécurité Trivy
  sur les deux images
  ~3min"]
  E --> F["6 Déploiement staging
  docker compose up
  ~3min"]
  F --> G["7 Tests de fumée
  curl sur les endpoints
  ~2min"]
  G --> H["8 Déploiement production
  docker compose up
  ~3min"]
```

**Justification de l'ordre** :

1. **Lint** en premier car c'est l'étape la plus rapide.
   Elle vérifie les deux projets en parallèle et détecte
   les erreurs triviales immédiatement.

2. **Tests unitaires** ensuite car ils ne nécessitent aucun
   service externe et valident la logique métier de base.

3. **Tests d'intégration** après, car ils nécessitent une
   base PostgreSQL et prennent plus de temps. On ne les
   lance que si les tests unitaires passent.

4. **Build Docker** uniquement si tous les tests passent.
   On construit les deux images (frontend et backend) une
   seule fois.

5. **Scan de sécurité** sur les images construites pour
   détecter les vulnérabilités avant tout déploiement.

6. **Staging** pour tester l'application dans un
   environnement proche de la production.

7. **Tests de fumée** pour vérifier que l'application
   répond correctement après déploiement.

8. **Production** en dernier, uniquement si tout est validé.

## Conclusion de la partie

Vous connaissez désormais l'anatomie d'un pipeline CI/CD :
ses étapes classiques, leur ordre logique guidé par le
principe du fail fast, et la notion essentielle d'artefact
immuable. Ces concepts ne sont pas liés à un outil
particulier — ils s'appliquent que vous utilisiez GitHub
Actions, GitLab CI ou Jenkins. Dans la partie suivante, nous
ferons un tour d'horizon des outils CI/CD disponibles avant
de nous concentrer sur GitHub Actions.
