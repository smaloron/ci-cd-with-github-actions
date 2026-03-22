# L'interface GitHub Actions et bonnes pratiques

## Introduction

Écrire un workflow, c'est une chose. Savoir ce qui se passe quand
il s'exécute, c'en est une autre. Imaginez un pilote d'avion qui
sait décoller, mais ne sait pas lire ses instruments de bord. En
CI/CD, les logs et l'interface sont vos instruments de bord.

Cette partie est consacrée à deux compétences essentielles : lire
les résultats d'exécution dans l'interface GitHub, et adopter les
réflexes qui vous feront gagner du temps au quotidien. Car un bon
développeur n'est pas celui qui écrit des pipelines parfaits du
premier coup, mais celui qui sait diagnostiquer et corriger
rapidement.

## L'onglet Actions

Vous venez de pousser du code et votre workflow s'est déclenché.
Où regarder ? C'est comme un tableau d'affichage des départs
dans une gare : il y a un endroit central qui résume tout.

L'onglet **Actions** de votre dépôt GitHub est ce tableau
d'affichage. Pour y accéder, rendez-vous sur votre dépôt et
cliquez sur l'onglet "Actions" dans la barre de navigation
horizontale (à côté de "Code", "Issues", "Pull requests").

Cet onglet présente la liste de toutes les exécutions de
workflows, avec pour chacune :

- Le **nom du workflow** (défini par `name:` dans le YAML)
- L'**événement déclencheur** (push, pull_request, etc.)
- La **branche** concernée
- Le **statut** : en cours, réussi ou échoué
- La **durée** d'exécution
- L'**auteur** du commit ou de la PR qui a déclenché le workflow

Les statuts sont représentés par des icônes de couleur :

- Cercle vert : tous les jobs ont réussi
- Cercle rouge : au moins un job a échoué
- Cercle jaune : exécution en cours
- Cercle gris : exécution annulée


### Règles d'affichage des workflows dans l'onglet Actions de GitHub

#### Principe fondamental

L'onglet **Actions** d'un dépôt GitHub n'affiche pas automatiquement tous les fichiers workflow présents dans toutes les
branches. Les règles d'affichage dépendent de deux facteurs principaux :

1. **La branche où le fichier workflow existe** (branche par défaut ou autre branche)
2. **Le type de déclencheur (`on:`)** défini dans le workflow

---

#### La branche par défaut : le point de référence

GitHub utilise la **branche par défaut** (généralement `main` ou `master`) comme référence pour déterminer quels
workflows apparaissent dans l'onglet Actions.

Un workflow doit **exister sur la branche par défaut** pour être listé dans la barre latérale de l'onglet Actions. C'est
la règle centrale qui conditionne tout le reste.

---

#### Règles par type de déclencheur

##### `push`

| Situation                                                                                                   | Affiché dans l'onglet Actions ? | Exécuté ?                                                 |
|-------------------------------------------------------------------------------------------------------------|---------------------------------|-----------------------------------------------------------|
| Workflow présent sur la branche par défaut, push sur cette branche                                          | Oui                             | Oui                                                       |
| Workflow présent sur la branche par défaut, push sur une autre branche (si le filtre de branches le permet) | Oui                             | Oui, avec la version du fichier **de la branche poussée** |
| Workflow présent **uniquement** sur une feature branch                                                      | Non (pas listé dans la sidebar) | Oui, mais le run n'apparaît que si on filtre manuellement |

Le déclencheur `push` utilise toujours la version du workflow **présente sur la branche qui reçoit le push**, pas celle
de la branche par défaut.

##### `pull_request`

| Situation                                                         | Affiché ?       | Exécuté ?                         |
|-------------------------------------------------------------------|-----------------|-----------------------------------|
| Workflow sur la branche par défaut, PR vers cette branche         | Oui             | Oui                               |
| Workflow sur la branche par défaut, PR entre deux autres branches | Oui             | Oui, si les filtres correspondent |
| Workflow **uniquement** sur la branche source de la PR            | Non (pas listé) | Oui, mais visibilité réduite      |

Pour `pull_request`, GitHub utilise la version du workflow **issue du merge fictif** entre la branche source et la
branche cible. Concrètement, c'est le fichier présent sur la branche source qui est utilisé dans la majorité des cas.

##### `workflow_dispatch` (déclenchement manuel)

| Situation                                     | Affiché ?                          | Déclenchable manuellement ?                        |
|-----------------------------------------------|------------------------------------|----------------------------------------------------|
| Workflow sur la branche par défaut            | Oui, avec le bouton "Run workflow" | Oui, sur n'importe quelle branche via le sélecteur |
| Workflow **uniquement** sur une autre branche | Non                                | Non — le bouton n'apparaît pas                     |

C'est le cas le plus strict : **le workflow doit impérativement exister sur la branche par défaut** pour que le bouton "
Run workflow" soit visible. La version exécutée est celle de la branche sélectionnée au moment du lancement.

##### `schedule` (cron)

| Situation                                 | Affiché ? | Exécuté selon le cron ?                                             |
|-------------------------------------------|-----------|---------------------------------------------------------------------|
| Workflow sur la branche par défaut        | Oui       | Oui                                                                 |
| Workflow uniquement sur une autre branche | Non       | Non — les schedules ne s'exécutent que depuis la branche par défaut |

Les workflows planifiés sont **toujours exécutés avec la version présente sur la branche par défaut**. Un schedule
défini uniquement sur une feature branch ne se déclenchera jamais.

##### `repository_dispatch` et autres événements webhook

Ces déclencheurs suivent la même logique que `schedule` : seule la version du workflow sur la branche par défaut est
prise en compte pour l'exécution.

---

#### Résumé : quelle version du workflow est exécutée ?

| Déclencheur           | Version du fichier utilisée                           |
|-----------------------|-------------------------------------------------------|
| `push`                | Celle de la branche qui reçoit le push                |
| `pull_request`        | Celle de la branche source (via le merge ref)         |
| `workflow_dispatch`   | Celle de la branche sélectionnée dans l'interface     |
| `schedule`            | Celle de la branche par défaut uniquement             |
| `repository_dispatch` | Celle de la branche par défaut uniquement             |
| `workflow_call`       | Celle spécifiée par le workflow appelant (via `@ref`) |

---

#### Résumé : visibilité dans l'onglet Actions

```
Branche par défaut ──► Le workflow apparaît dans la sidebar Actions
                       ✔ Toujours listé
                       ✔ Bouton "Run workflow" visible (si workflow_dispatch)
                       ✔ Schedules actifs

Autre branche ────────► Le workflow N'apparaît PAS dans la sidebar
                        ✘ Pas de bouton "Run workflow"
                        ✘ Schedules ignorés
                        ⚠ Les runs push/PR existent mais sont moins visibles
```

---

## Cas pratiques et pièges courants

### Nouveau workflow sur une feature branch

Quand on crée un nouveau workflow sur une feature branch, il **ne sera pas visible** dans l'onglet Actions tant qu'il
n'aura pas été mergé dans la branche par défaut. Les exécutions déclenchées par `push` sur cette branche existent, mais
il faut les chercher manuellement dans la liste des runs.

### Modifier un workflow existant sur une feature branch

Si le workflow existe déjà sur la branche par défaut, les modifications faites sur une feature branch seront utilisées
lors d'un `push` sur cette branche ou d'une `pull_request` depuis cette branche. Le workflow reste visible dans l'onglet
Actions grâce à sa présence sur la branche par défaut.

### Tester un `workflow_dispatch`

Pour tester un workflow avec déclenchement manuel, il faut d'abord merger au minimum un squelette du workflow dans la
branche par défaut (avec le trigger `workflow_dispatch`). On peut ensuite sélectionner la feature branch dans le menu
déroulant pour exécuter la version en cours de développement.

### Workflows désactivés automatiquement

GitHub désactive automatiquement les workflows planifiés (`schedule`) sur les dépôts **publics** qui n'ont pas eu d'
activité depuis 60 jours. Un commit ou une action manuelle suffit à les réactiver.

### Exemple pratique {id="exemple-pratique-onglet"}

Pour naviguer dans l'interface, voici le chemin typique :

1. Cliquez sur l'onglet **Actions**
2. La colonne de gauche liste vos workflows par nom
3. Cliquez sur un workflow pour voir ses exécutions récentes
4. Cliquez sur une exécution pour voir le détail des jobs
5. Cliquez sur un job pour voir ses steps et leurs logs

```mermaid
graph TD
    A["Onglet Actions"] --> B["Liste des workflows"]
    B --> C["Exécutions d'un workflow"]
    C --> D["Détail d'une exécution"]
    D --> E["Logs d'un job"]
    E --> F["Logs d'un step"]
```

Chaque niveau offre plus de détails. C'est un système de zoom
progressif : de la vue d'ensemble à la ligne de log précise.

## Lire les logs d'exécution

Les logs sont votre meilleur allié quand un workflow échoue. Ils
contiennent tout ce que le runner a fait, commande par commande,
ligne par ligne.

Avez-vous déjà essayé de trouver une fuite d'eau dans un
appartement ? Vous suivez la trace, étage par étage, pièce par
pièce, tuyau par tuyau. La lecture des logs suit la même logique :
on part du haut (quel job a échoué ?) et on descend (quel step ?
quelle ligne ?).

Quand vous ouvrez les logs d'un job, chaque step apparaît comme
une section repliable. Les steps réussis sont marqués d'une coche
verte, les steps échoués d'une croix rouge. Dépliez le step en
erreur et cherchez le message d'erreur.

Voici un exemple typique de log d'erreur pour un step `npm test` :

```
Run npm test
  npm test

> mon-app@1.0.0 test
> jest

FAIL  tests/api.test.js
  ● Test suite failed to run

    Cannot find module '../src/utils'

Test Suites: 1 failed, 1 total
Tests:       0 total
Error: Process completed with exit code 1.
```

La dernière ligne est la plus importante : `exit code 1` signifie
que la commande a échoué. Le message au-dessus indique pourquoi :
un module manquant.

<tip>

Les logs GitHub Actions peuvent être volumineux. Utilisez
la barre de recherche intégrée (raccourci Ctrl+F dans le
navigateur) pour chercher des mots-clés comme "error", "fail",
"FAIL", ou le nom du fichier qui pose problème.

</tip>

### Les annotations sur les pull requests

Quand un workflow se déclenche sur une pull request, GitHub
affiche les résultats directement dans la PR. Les erreurs de
lint, les tests en échec, et les avertissements apparaissent
comme des annotations sur les lignes de code concernées.

C'est extrêmement pratique : le développeur voit l'erreur
exactement là où elle se trouve, sans avoir à fouiller les logs.

Cette fonctionnalité est automatique pour certaines actions
(comme les linters) et peut être configurée manuellement avec
les commandes workflow :

```yaml
steps:
  - name: Signaler un problème
    run: |
      echo "::warning file=src/app.js,line=42"\
      "::Variable non utilisée"
```

Cette commande `::warning` crée une annotation visible dans la
PR, associée au fichier `src/app.js` à la ligne 42.

### Exercice 1

Un collègue vous signale que son workflow "CI" échoue depuis
ce matin. Vous ouvrez l'onglet Actions et voyez les logs suivants
pour le step "Lancer les tests" :

```
Run npm test
npm ERR! code ELIFECYCLE
npm ERR! errno 1
npm ERR! mon-app@2.0.0 test: `jest --coverage`
npm ERR! Exit status 1
npm ERR!
npm ERR! Failed at the mon-app@2.0.0 test script.
Error: Process completed with exit code 1.
```

Le step précédent "Installer les dépendances" (`npm ci`) a
réussi avec une coche verte.

Identifiez :

1. Quel step a échoué ?
2. Quel est le code d'erreur ?
3. Quelle commande a échoué ?
4. Le problème vient-il de l'installation des dépendances ?
5. Quelle serait votre première piste d'investigation ?

#### Correction exercice 1 {collapsible="true"}

1. Le step **"Lancer les tests"** a échoué (c'est celui dont
   les logs sont affichés avec une erreur).

2. Le code d'erreur est **1** (`Exit status 1`, confirmé par
   `exit code 1`).

3. La commande qui a échoué est **`jest --coverage`** (le
   script `test` défini dans `package.json`).

4. **Non**, le problème ne vient pas de l'installation. Le
   step `npm ci` a réussi (coche verte). Les dépendances sont
   correctement installées.

5. Première piste : **les tests eux-mêmes échouent**. Le code
   `ELIFECYCLE` indique que le script a retourné un code
   d'erreur non nul. Il faut regarder plus haut dans les logs
   pour trouver les résultats détaillés de Jest (quels tests
   échouent et pourquoi). Le développeur devrait aussi lancer
   `npm test` en local pour reproduire le problème.

## Relancer un workflow

Un workflow peut échouer pour des raisons qui n'ont rien à voir
avec votre code : un serveur npm temporairement indisponible, un
timeout réseau, un runner GitHub surchargé. Dans ces cas, il
suffit souvent de relancer le workflow.

GitHub offre deux options :

- **Re-run all jobs** : relance l'intégralité du workflow depuis
  le début
- **Re-run failed jobs** : relance uniquement les jobs qui ont
  échoué, en conservant les résultats des jobs réussis

La seconde option est précieuse quand un pipeline possède cinq jobs et
que seul le dernier a échoué à cause d'un problème transitoire.
Elle fait gagner du temps et des minutes de CI.

Pour relancer, ouvrez le détail de l'exécution échouée et
cliquez sur le bouton "Re-run" en haut à droite.

<warning>

Ne relancez pas un workflow en boucle en espérant que
l'erreur disparaisse d'elle-même. Si un workflow échoue deux
fois de suite avec la même erreur, le problème est probablement
dans votre code ou votre configuration, pas dans
l'infrastructure GitHub.
</warning>

### Commencer simple, itérer

Vous avez maintenant les outils pour écrire et observer des
workflows. Reste une question : par où commencer ? La réponse
est toujours la même : par le plus simple possible.

Imaginez que vous apprenez à jongler. Vous ne commencez pas avec
cinq balles enflammées. Vous commencez avec une seule balle, puis
deux, puis trois. Les workflows suivent la même logique.

Voici la démarche recommandée :

**Étape 1 : le workflow qui ne fait rien d'utile**

```yaml
name: Test pipeline

on: push

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Vérifier que le runner fonctionne
        run: echo "Le pipeline fonctionne !"
```

Poussez ce fichier et vérifiez qu'il s'exécute dans l'onglet
Actions. Si cette étape échoue, le problème est dans
l'emplacement du fichier ou dans sa syntaxe YAML, pas dans
votre logique.

**Étape 2 : ajouter le checkout**

```yaml
steps:
  - uses: actions/checkout@v6
  - run: ls -la
```

Vérifiez que votre code est bien récupéré.

**Étape 3 : ajouter l'installation des outils**

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
    with:
      node-version: '20'
  - run: node --version
```

Vérifiez que Node.js est bien installé.

**Étape 4 : ajouter les commandes métier**

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
    with:
      node-version: '20'
  - run: npm ci
  - run: npm test
```

À chaque étape, vous poussez, vous vérifiez, et vous ajoutez
la brique suivante. Si quelque chose casse, vous savez exactement
quelle brique est en cause.

```mermaid
graph LR
    A["echo OK"] --> B["+ checkout"]
    B --> C["+ setup-node"]
    C --> D["+ npm ci"]
    D --> E["+ npm test"]
    style A fill: #e8f5e9
    style B fill: #e8f5e9
    style C fill: #e8f5e9
    style D fill: #e8f5e9
    style E fill: #e8f5e9
```

#### Versionner ses workflows comme du code

Les fichiers workflow vivent dans votre dépôt Git. Ils doivent
être traités avec la même rigueur que votre code applicatif :

- **Créez des branches** pour modifier un workflow
- **Ouvrez des pull requests** pour faire relire vos changements
- **Écrivez des messages de commit** explicites :
  "ci: ajouter le cache des dépendances npm" est bien meilleur
  que "fix CI"
- **Consultez l'historique** quand un pipeline commence à
  dysfonctionner : `git log .github/workflows/` vous montre
  qui a modifié quoi et quand

<note>

Les workflows déclenchés par `pull_request` utilisent la
version du workflow **de la branche source** de la PR, pas
celle de la branche cible. Si vous modifiez un workflow dans
une PR, c'est la version modifiée qui s'exécute. Pratique
pour tester ses changements avant de fusionner.
</note>

#### Exercice 2

Vous devez mettre en place un workflow CI pour un projet React
existant. Le projet utilise Node.js 20, les commandes `npm run
lint` et `npm test` sont déjà configurées dans `package.json`.

En suivant la démarche itérative, écrivez les quatre versions
successives du workflow (du plus simple au plus complet). Pour
chaque version, indiquez ce que vous vérifiez avant de passer à
la suivante.

##### Correction exercice 2 {collapsible="true"}

**Version 1 : vérifier que le pipeline fonctionne**

```yaml
name: CI React

on: push

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - name: Test du runner
        run: echo "Le runner fonctionne"
```

Vérification : le workflow apparaît dans l'onglet Actions avec
une coche verte.

**Version 2 : vérifier que le code est récupéré**

```yaml
name: CI React

on: push

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Lister les fichiers
        run: |
          ls -la
          cat package.json
```

Vérification : les logs affichent la liste des fichiers du
projet et le contenu de `package.json`.

**Version 3 : vérifier que Node.js est installé et que les
dépendances s'installent**

```yaml
name: CI React

on: push

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Vérifier Node.js
        run: node --version

      - name: Installer les dépendances
        run: npm ci
```

Vérification : Node.js 20.x est affiché et `npm ci` se
termine sans erreur.

**Version 4 : version finale avec lint et tests**

```yaml
name: CI React

on: push

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Installer les dépendances
        run: npm ci

      - name: Vérifier le code
        run: npm run lint

      - name: Lancer les tests
        run: npm test
```

Vérification : le lint et les tests passent. Si l'un échoue,
vous savez que le problème vient du code (pas de la
configuration du pipeline) car les étapes précédentes ont été
validées individuellement.

Cette démarche en quatre versions a pris quelques minutes de
plus que d'écrire directement la version finale, mais elle
garantit que chaque couche fonctionne avant d'ajouter la
suivante.

## Exercice final

Vous venez d'arriver dans une équipe qui n'a aucune CI en place.
Le projet est une API Node.js (Express) avec la structure suivante :

```
api-projet/
  src/
    server.js
    routes/
      users.js
      products.js
  tests/
    users.test.js
    products.test.js
  package.json
  .eslintrc.json
```

Le `package.json` contient les scripts `lint` (`eslint .`),
`test` (`jest`), et `format:check` (`prettier --check .`).

Votre mission en trois étapes :

1. Écrivez le workflow CI complet en suivant la démarche itérative
   (fournissez directement la version finale, mais commentez
   dans le YAML l'ordre dans lequel vous auriez ajouté les steps)
2. Expliquez comment vous vérifieriez dans l'interface GitHub
   que chaque step fonctionne correctement
3. Un collègue suggère de mettre le lint, les tests et le check
   de formatage dans trois jobs séparés. Donnez un argument pour
   et un argument contre cette approche.

### Correction exercice final {collapsible="true"}

**1. Workflow CI complet :**

```yaml
name: CI API

on: push

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      # Itération 1 : vérifier le checkout
      - name: Récupérer le code
        uses: actions/checkout@v6

      # Itération 2 : installer l'environnement
      - name: Installer Node.js
        uses: actions/setup-node@v6
        with:
          node-version: '20'

      # Itération 3 : installer les dépendances
      - name: Installer les dépendances
        run: npm ci

      # Itération 4 : ajouter le lint (fail-fast)
      - name: Vérifier le style de code
        run: npm run lint

      # Itération 5 : ajouter le formatage
      - name: Vérifier le formatage
        run: npm run format:check

      # Itération 6 : ajouter les tests
      - name: Lancer les tests
        run: npm test
```

L'ordre lint → formatage → tests respecte le principe du
fail-fast : les vérifications les plus rapides passent en premier.

**2. Vérification dans l'interface :**

- Aller dans l'onglet Actions du dépôt
- Cliquer sur l'exécution la plus récente de "CI API"
- Cliquer sur le job `ci`
- Vérifier que chaque step est marqué d'une coche verte
- Pour chaque step, déplier les logs et vérifier :
    - Checkout : la liste des fichiers est conforme au dépôt
    - Setup Node : la version affichée est 20.x
    - npm ci : aucun message d'erreur, `added X packages` visible
    - Lint : aucun avertissement ou erreur ESLint
    - Format : aucune différence de formatage détectée
    - Tests : tous les tests passent (X passed, 0 failed)

**3. Trois jobs séparés, pour et contre :**

**Pour** : chaque job a ses propres logs et son propre statut.
Dans l'interface, on voit immédiatement si c'est le lint, le
formatage ou les tests qui ont échoué, sans ouvrir les logs
détaillés. C'est aussi plus lisible pour les annotations sur
les `pull requests`.

**Contre** : chaque job tourne sur un runner distinct. Le code
doit être cloné trois fois, Node.js installé trois fois, les
dépendances téléchargées trois fois. Pour un petit projet, cela
triple le temps d'exécution et la consommation de minutes GitHub
Actions. L'approche un seul job est plus économique et
suffisante tant que le projet reste simple.

Le bon compromis évolue avec la taille du projet. Un projet de
cinq fichiers ne justifie pas trois jobs séparés. Un monorepo de
200 fichiers avec 10 minutes de tests, probablement oui.

## Conclusion de la partie

Vous savez maintenant naviguer dans l'interface GitHub Actions,
lire les logs d'exécution, relancer un workflow en échec, et
appliquer la démarche itérative pour construire vos pipelines
brique par brique.

Cette démarche vous accompagnera tout au long de la formation :
chaque nouveau concept sera ajouté progressivement à vos
workflows existants. Commencer simple et itérer n'est pas un
signe de prudence excessive, c'est la marque d'un développeur
qui sait diagnostiquer ses erreurs.
