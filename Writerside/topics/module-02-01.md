# Les concepts fondamentaux de GitHub Actions

## Introduction

Avant d'écrire la moindre ligne de YAML, il faut comprendre le
vocabulaire. C'est comme apprendre à conduire : avant de prendre
le volant, vous devez savoir ce qu'est un embrayage, un frein, un
clignotant. Sinon, vous appuyez sur des pédales au hasard.

GitHub Actions repose sur six concepts clés qui s'emboîtent comme
des poupées russes. Maîtriser cette hiérarchie, c'est s'épargner
des heures de confusion quand vous lirez des workflows écrits par
d'autres ou quand vous diagnostiquerez des erreurs dans les vôtres.



## Le vocabulaire de GitHub Actions

Avez-vous déjà organisé un événement ? Un mariage, une fête
d'anniversaire, un séminaire d'entreprise ? Si oui, vous avez déjà
manipulé les mêmes concepts que GitHub Actions, sans le savoir.

Imaginez que vous organisez un repas de famille. Quelqu'un lance
l'invitation (c'est l'**événement déclencheur**). Vous avez un plan
général de la journée (c'est le **workflow**). Ce plan est découpé
en grandes étapes : préparer l'apéritif, cuisiner le plat principal,
dresser la table (ce sont les **jobs**). Chaque étape contient des
gestes précis : éplucher les légumes, préchauffer le four, assaisonner
(ce sont les **steps**). Parfois, vous utilisez un robot de cuisine
plutôt que de faire à la main : c'est une **action** réutilisable.
Et la cuisine où tout cela se passe, c'est le **runner**.

Cette analogie n'est pas parfaite, mais elle capture l'essentiel :
une hiérarchie claire où chaque niveau a un rôle précis.

Voyons chaque concept en détail.

### Le Workflow

Un workflow est un processus automatisé, décrit dans un fichier
YAML. C'est le niveau le plus haut de l'organisation. Un dépôt
GitHub peut contenir autant de workflows que nécessaire : un pour
la CI, un pour le déploiement, un pour la maintenance.

Chaque workflow est un fichier `.yml` ou `.yaml` placé dans le
répertoire `.github/workflows/` de votre dépôt. GitHub détecte
automatiquement ces fichiers et les enregistre.

```yaml
# .github/workflows/ci.yml
name: CI Pipeline
```

Le `name` est ce qui apparaît dans l'interface GitHub. Choisissez
un nom explicite : vos collègues (et vous dans six mois) vous
remercieront.

### L'Event (événement)

Un événement est ce qui déclenche l'exécution d'un workflow.
Sans événement, un workflow ne fait rien : il attend.

Les événements les plus courants sont :

- `push` : quelqu'un pousse du code sur le dépôt
- `pull_request` : une pull request est ouverte ou mise à jour
- `workflow_dispatch` : déclenchement manuel depuis l'interface
- `schedule` : exécution programmée (cron)

```yaml
on: push
```

Un même workflow peut écouter plusieurs événements. Nous
approfondirons la syntaxe des déclencheurs dans le module suivant.

### Le Job

Un job est un ensemble d'étapes qui s'exécutent sur un même runner.
C'est le niveau intermédiaire de l'organisation. Un workflow
contient un ou plusieurs jobs.

Point essentiel : par défaut, les jobs s'exécutent **en parallèle**.
Si votre workflow contient un job `lint` et un job `test`, les deux
démarrent en même temps. Pour imposer un ordre, il faut déclarer
des dépendances avec le mot-clé `needs`.

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps: [...]
```

Dans cet exemple, `test` attend que `lint` soit terminé avant de
démarrer. Si `lint` échoue, `test` ne s'exécute pas.

### Le Step (étape)

Un step est une tâche unitaire au sein d'un job. C'est le niveau
le plus fin de l'exécution. Les steps d'un même job s'exécutent
**séquentiellement**, dans l'ordre où ils sont déclarés.

Un step peut être de deux types :

- Une **commande shell** exécutée avec `run`
- Une **action** appelée avec `uses`

```yaml
steps:
  - name: Afficher un message
    run: echo "Bonjour !"

  - name: Checkout du code
    uses: actions/checkout@v6
```

Chaque step peut avoir un `name` qui apparaît dans les logs. C'est
facultatif mais fortement recommandé pour la lisibilité.

### L'Action

Une action est un bloc réutilisable qui encapsule une logique
complexe. Plutôt que de réécrire dix lignes de commandes shell
pour cloner un dépôt, configurer Node.js, ou mettre en cache des
dépendances, vous utilisez une action existante.

Les actions proviennent de trois sources :

- La **Marketplace GitHub** : des milliers d'actions maintenues
  par la communauté et par des éditeurs
- Votre **propre dépôt** : des actions locales dans
  `.github/actions/`
- Un **autre dépôt GitHub** : référencé par
  `owner/repo@version`

```yaml
# Action de la Marketplace
- uses: actions/setup-node@v6
  with:
    node-version: '20'

# Action locale
- uses: ./.github/actions/mon-action
```

Le `@v4` après le nom de l'action indique la version. Nous
verrons dans un module ultérieur pourquoi il est important de
contrôler précisément cette version.

### Le Runner

Un runner est la machine qui exécute un job. C'est l'environnement
physique (ou virtuel) où votre code tourne réellement.

GitHub propose des runners hébergés (hosted runners) :

- `ubuntu-latest` : le plus courant, une VM Linux
- `macos-latest` : pour les builds iOS ou macOS
- `windows-latest` : pour les projets .NET ou Windows

Vous pouvez aussi installer vos propres runners (self-hosted) sur
votre infrastructure. Nous consacrerons un module entier à ce sujet.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
```

Le mot-clé `runs-on` détermine quel runner exécute le job.

## La hiérarchie en un coup d'œil

Le diagramme suivant résume comment les six concepts s'articulent :

```mermaid
graph TD
    E["Event (push, PR, cron...)"] -->|déclenche| W["Workflow (.yml)"]
    W -->|contient| J1["Job 1"]
    W -->|contient| J2["Job 2"]
    J1 -->|tourne sur| R1["Runner (ubuntu-latest)"]
    J2 -->|tourne sur| R2["Runner (macos-latest)"]
    J1 -->|contient| S1["Step 1 : run echo"]
    J1 -->|contient| S2["Step 2 : uses action"]
    J1 -->|contient| S3["Step 3 : run npm test"]
    S2 -->|appelle| A["Action (checkout@v4)"]
```

Pour rendre ces concepts concrets, utilisons une analogie que vous
connaissez bien : une usine de fabrication.

| Composant GitHub Actions | Analogie usine             | Rôle                                           |
|--------------------------|----------------------------|------------------------------------------------|
| **Repository**           | L'usine                    | Héberge le code et les plans d'automatisation  |
| **Workflow**             | Le plan de fabrication     | Décrit l'ensemble du processus à exécuter      |
| **Event**                | La commande client         | Déclenche le lancement de la fabrication       |
| **Job**                  | Un atelier spécialisé      | Regroupe un ensemble d'opérations liées        |
| **Step**                 | Une opération de l'atelier | Une tâche unitaire à réaliser                  |
| **Runner**               | L'ouvrier avec ses outils  | La machine qui exécute physiquement le travail |


#### Exemple pratique {id="exemple-pratique-concepts"}

Mettons ces concepts en contexte avec un workflow simple mais
réaliste. Supposons que vous travaillez sur une application
Node.js et que vous voulez lancer les tests à chaque push :

```yaml
name: Tests unitaires

on: push

jobs:
  run-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer le code
        uses: actions/checkout@v6

      - name: Installer Node.js
        uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Installer les dépendances
        run: npm ci

      - name: Lancer les tests
        run: npm test
```

Identifions chaque concept dans ce fichier :

- **Workflow** : le fichier entier, nommé "Tests unitaires"
- **Event** : `push` (chaque push déclenche le workflow)
- **Job** : `run-tests` (un seul job ici)
- **Runner** : `ubuntu-latest`
- **Steps** : quatre étapes séquentielles
- **Actions** : `actions/checkout@v6` et `actions/setup-node@v6`

### Exercice 1

Vous devez automatiser les tâches suivantes pour un projet Python
hébergé sur GitHub :

1. Vérifier le formatage du code avec `black --check .`
2. Lancer les tests avec `pytest`
3. Générer la documentation avec `mkdocs build`

Pour chaque tâche, indiquez si elle correspond à un workflow, un
job, un step ou une action. Justifiez votre réponse. Puis
déterminez si ces trois tâches devraient être dans un seul job ou
dans des jobs séparés.

#### Correction exercice 1 {collapsible="true"}

Les trois tâches sont des **steps**. Elles représentent chacune
un geste unitaire (une commande à exécuter).

L'ensemble de l'automatisation constitue un **workflow** unique
(un fichier `.yml`).

Pour l'organisation en jobs, deux approches sont défendables :

**Approche 1 : un seul job**

Si les trois tâches sont rapides et interdépendantes, un seul
job est plus simple. Les steps partagent le même runner, donc
le code est cloné une seule fois.

```yaml
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: pip install black pytest mkdocs
      - run: black --check .
      - run: pytest
      - run: mkdocs build
```

**Approche 2 : jobs séparés avec dépendances**

Si vous voulez du fail-fast (arrêter tôt si le formatage est
mauvais) et des logs séparés :

```yaml
jobs:
  format:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: pip install black
      - run: black --check .

  test:
    needs: format
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: pip install pytest
      - run: pytest

  docs:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: pip install mkdocs
      - run: mkdocs build
```

L'approche 2 consomme plus de minutes (chaque job clone le
code et installe les dépendances séparément) mais offre une
meilleure visibilité sur l'étape qui échoue. Le choix dépend
du contexte du projet.

Aucune des trois commandes (`black`, `pytest`, `mkdocs`) n'est
une **action** au sens GitHub Actions : ce sont des commandes
shell exécutées via `run`. En revanche, `actions/checkout@v6`
est bien une action.

### Jobs en parallèle et jobs séquentiels

Vous avez peut-être remarqué un détail important dans les exemples
précédents : parfois les jobs s'exécutent en même temps, parfois
l'un attend l'autre. Comment GitHub Actions décide-t-il ?

Imaginez un chantier de construction. Le maçon et l'électricien
peuvent travailler en parallèle sur des parties différentes de la
maison. Mais le peintre doit attendre que les murs soient montés
et le câblage posé. Le mot-clé `needs` fonctionne exactement
comme cette dépendance logique.

Par défaut, tous les jobs d'un workflow démarrent en parallèle.
C'est le comportement le plus performant : pourquoi attendre si
les tâches sont indépendantes ?

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]

  test:
    runs-on: ubuntu-latest
    steps: [...]
```

Dans cet exemple, `lint` et `test` démarrent simultanément.

Pour forcer un ordre, on utilise `needs` :

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps: [...]

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps: [...]
```

Le diagramme d'exécution devient :

```mermaid
graph LR
    L["lint"] --> T["test"]
    L --> B["build"]
    T --> B
```

`build` ne démarre que lorsque `lint` **et** `test` ont tous les
deux réussi. Si `lint` échoue, ni `test` ni `build` ne
s'exécutent.

#### Exercice 2

Voici quatre jobs à organiser pour un projet web :

- `lint` : vérification du style de code (30 secondes)
- `unit-tests` : tests unitaires (2 minutes)
- `e2e-tests` : tests end-to-end (5 minutes)
- `build` : construction de l'image Docker (3 minutes)

Dessinez le graphe de dépendances optimal sachant que :
- Le build ne doit se faire que si lint et unit-tests passent
- Les tests e2e nécessitent que le build soit terminé
- Le lint et les unit-tests sont indépendants

Écrivez ensuite la section `jobs` correspondante (sans les steps,
juste la structure avec `needs`).

##### Correction exercice 2 {collapsible="true"}

Le graphe de dépendances optimal est :

```mermaid
graph LR
    L["lint (30s)"] --> B["build (3min)"]
    U["unit-tests (2min)"] --> B
    B --> E["e2e-tests (5min)"]
```

`lint` et `unit-tests` s'exécutent en parallèle (ils sont
indépendants). `build` attend les deux. `e2e-tests` attend le
build.

Durée totale estimée : 8 minutes (le chemin critique passe par
`unit-tests` → `build` → `e2e-tests` : 2 + 3 + 5 = 10 min, mais
`lint` à 30s se termine bien avant).

Voici la structure YAML :

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]

  unit-tests:
    runs-on: ubuntu-latest
    steps: [...]

  build:
    needs: [lint, unit-tests]
    runs-on: ubuntu-latest
    steps: [...]

  e2e-tests:
    needs: build
    runs-on: ubuntu-latest
    steps: [...]
```

Si `lint` et `unit-tests` n'avaient pas été parallélisés (l'un
après l'autre), le pipeline aurait pris 30 secondes de plus.
Sur un projet avec des dizaines de PRs par jour, ces secondes
s'accumulent.

## Exercice final

Vous êtes développeur dans une startup qui vient de créer son
premier dépôt GitHub pour une application web. L'équipe vous
demande de concevoir (sans l'implémenter encore) le pipeline CI/CD
idéal.

L'application est composée de :
- Un frontend React
- Un backend Node.js avec Express
- Une base de données PostgreSQL

Votre mission :

1. Listez tous les jobs nécessaires pour un pipeline complet
   (du commit au déploiement)
2. Pour chaque job, identifiez le runner approprié et les steps
   principaux (sans écrire le YAML complet)
3. Dessinez le graphe de dépendances entre les jobs en utilisant
   la syntaxe Mermaid
4. Justifiez vos choix : pourquoi certains jobs sont en parallèle
   et d'autres séquentiels ?

### Correction exercice final {collapsible="true"}

Voici une proposition de pipeline pour cette application :

**Jobs identifiés :**

1. `lint-frontend` : vérification ESLint + Prettier sur le
   code React
2. `lint-backend` : vérification ESLint sur le code Express
3. `test-frontend` : tests unitaires React (Jest)
4. `test-backend` : tests unitaires + intégration du backend
   (nécessite PostgreSQL en service)
5. `build-frontend` : build de production React
6. `build-backend` : build de l'image Docker du backend
7. `deploy` : déploiement en production

**Runners :** tous sur `ubuntu-latest` sauf le déploiement
qui pourrait cibler un runner `self-hosted` sur le serveur de
production.

**Graphe de dépendances :**

```mermaid
graph TD
    LF["lint-frontend"] --> TF["test-frontend"]
    LB["lint-backend"] --> TB["test-backend"]
    TF --> BF["build-frontend"]
    TB --> BB["build-backend"]
    BF --> D["deploy"]
    BB --> D
```

**Justifications :**

- `lint-frontend` et `lint-backend` sont en parallèle car ils
  portent sur des parties différentes du code. Même logique pour
  les tests.
- Le lint passe avant les tests (fail-fast) : inutile de lancer
  des tests si le code ne respecte pas les conventions.
- Les builds passent après les tests : on ne construit que du code
  validé.
- Le déploiement attend les deux builds car l'application a besoin
  du frontend **et** du backend pour fonctionner.

Cette structure maximise le parallélisme tout en respectant les
dépendances logiques. Le chemin critique est celui du composant le
plus lent.

## Conclusion de la partie

Vous connaissez maintenant les six briques fondamentales de GitHub
Actions : le workflow, l'événement, le job, le step, l'action et le
runner. Vous savez comment ces éléments s'emboîtent, comment les
jobs s'exécutent en parallèle par défaut, et comment le mot-clé
`needs` permet d'imposer un ordre d'exécution.

Ces concepts sont le socle sur lequel repose tout le reste du cours.
Dans la partie suivante, nous allons mettre ces connaissances en
pratique en écrivant un vrai fichier workflow, ligne par ligne.
