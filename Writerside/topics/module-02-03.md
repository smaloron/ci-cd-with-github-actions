# Structure d'un fichier workflow

## Introduction

Vous connaissez les concepts, il est temps de passer au concret.
Un fichier workflow, c'est du YAML. Pas du JavaScript, pas du
Python, pas du Java : du YAML. Ce format de configuration est
à la fois puissant et impitoyable. Une indentation mal placée,
et tout s'effondre.

Pensez au YAML comme à une recette de cuisine très stricte. Si
la recette dit "2 cuillères à soupe", vous ne pouvez pas mettre
"2 cuillères à café" en espérant que ça passe. La structure doit
être exacte. Mais une fois que vous maîtrisez les règles, écrire
un workflow devient aussi naturel que rédiger une liste de courses.

## L'emplacement obligatoire

Où ranger vos valises quand vous arrivez à l'hôtel ? Dans la
chambre, pas dans le hall. Pour GitHub Actions, c'est pareil :
les fichiers workflow doivent se trouver dans un endroit précis,
sinon GitHub ne les voit tout simplement pas.

Cet endroit, c'est le répertoire `.github/workflows/` à la racine
de votre dépôt. Le point devant `github` n'est pas une coquille :
c'est un répertoire caché, une convention Unix.

```
mon-projet/
  .github/
    workflows/
      ci.yml
      deploy.yml
  src/
    index.js
  package.json
```

Quelques règles à retenir :

- L'extension doit être `.yml` ou `.yaml` (les deux fonctionnent)
- Le nom du fichier est libre, mais choisissez quelque chose
  d'explicite : `ci.yml`, `deploy.yml`, `nightly-tests.yml`
- Vous pouvez avoir autant de fichiers workflow que nécessaire
- Chaque fichier définit un workflow indépendant

#### Exemple pratique {id="exemple-pratique-emplacement"}

Créez la structure suivante dans un nouveau dépôt :

```
mkdir -p .github/workflows
touch .github/workflows/hello.yml
```

Si vous oubliez le `s` à `workflows` ou si vous placez le fichier
au mauvais endroit, GitHub l'ignore silencieusement. C'est une
source d'erreur fréquente chez les débutants.



## Anatomie d'un workflow minimal

Comment fonctionne un distributeur automatique ? Vous insérez
une pièce (l'événement), la machine sélectionne le produit (le
job) et effectue les opérations nécessaires pour le livrer (les
steps). Un workflow minimal fonctionne sur le même principe :
un déclencheur, un job, des étapes.

Voici le workflow le plus simple qui puisse exister :

```yaml
name: Mon premier workflow

on: push

jobs:
  saluer:
    runs-on: ubuntu-latest
    steps:
      - name: Dire bonjour
        run: echo "Hello, GitHub Actions !"
```

Décomposons chaque ligne.

**`name: Mon premier workflow`**

Le nom du workflow. Il apparaît dans l'onglet Actions de votre
dépôt. Si vous l'omettez, GitHub utilise le chemin du fichier
comme nom. Préférez toujours un nom explicite.

**`on: push`**

Le déclencheur. Ici, le workflow s'exécute à chaque `push` sur
n'importe quelle branche. Nous verrons dans le module suivant
comment filtrer les déclencheurs pour cibler des branches ou
des chemins spécifiques.

**`jobs:`**

Le bloc qui contient tous les jobs du workflow. C'est un
dictionnaire YAML : chaque clé est l'identifiant du job.

**`saluer:`**

L'identifiant du job. C'est un nom technique (pas d'espaces, pas
de caractères spéciaux). Il sert de référence interne, notamment
pour les dépendances entre jobs avec `needs`.

**`runs-on: ubuntu-latest`**

Le runner sur lequel le job s'exécute. `ubuntu-latest` est le
choix par défaut pour la grande majorité des projets.

**`steps:`**

La liste des étapes du job, exécutées dans l'ordre.

**`- name: Dire bonjour`**

Le nom humain de l'étape, affiché dans les logs.

**`run: echo "Hello, GitHub Actions !"`**

La commande shell à exécuter. Ici, un simple `echo`.

#### Le piège de l'indentation YAML

YAML utilise les espaces (jamais les tabulations) pour exprimer
la hiérarchie. Chaque niveau d'imbrication ajoute deux espaces.
Une erreur d'indentation produit une erreur de parsing, et le
workflow ne démarre même pas.

```yaml
# CORRECT
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Test
        run: echo "OK"

# INCORRECT - indentation incohérente
jobs:
  build:
   runs-on: ubuntu-latest   # 3 espaces au lieu de 4
    steps:
      - name: Test
        run: echo "OK"
```

<tip>

Configurez votre éditeur de code pour afficher les espaces
et utiliser 2 espaces par niveau d'indentation dans les fichiers
YAML. VS Code propose l'extension "YAML" de Red Hat qui
valide la syntaxe en temps réel.
</tip>

#### Exercice 1

Écrivez un workflow minimal qui :
- Se nomme "Vérification rapide"
- Se déclenche sur chaque push
- Contient un job nommé `check` qui tourne sur `ubuntu-latest`
- Ce job contient deux steps :
  1. Afficher la date avec la commande `date`
  2. Afficher "Pipeline OK" avec `echo`

##### Correction exercice 1 {collapsible="true"}

```yaml
name: Vérification rapide

on: push

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Afficher la date
        run: date

      - name: Confirmer le pipeline
        run: echo "Pipeline OK"
```

Points importants :

1. Le `name` du workflow apparaît dans l'onglet Actions
2. L'identifiant `check` n'a pas de majuscules ni d'espaces
3. Chaque step a un `name` descriptif pour faciliter la
   lecture des logs
4. L'indentation est rigoureusement de 2 espaces par niveau


## Commandes simples et commandes multilignes

Un step avec `run` exécute une commande shell. Mais que faire
quand vous devez exécuter plusieurs commandes à la suite ?

En cuisine, certaines recettes demandent "mélangez, puis laissez
reposer, puis enfournez" en une seule instruction. En YAML, le
caractère `|` (pipe) permet d'écrire plusieurs commandes sur des
lignes séparées. C'est l'équivalent d'un script bash inline.

```yaml
steps:
  - name: Une seule commande
    run: echo "Simple"

  - name: Plusieurs commandes
    run: |
      echo "Étape 1 : installation"
      npm ci
      echo "Étape 2 : vérification"
      npm run lint
      echo "Terminé"
```

<warning>

Attention : si une commande échoue (code de retour non nul), les
commandes suivantes ne s'exécutent pas et le step est marqué en
erreur. C'est le comportement par défaut, et c'est généralement
ce que l'on souhaite.

</warning>




## Utiliser des actions existantes avec `uses`

Vous n'avez pas besoin de tout réinventer. La Marketplace GitHub
contient des milliers d'actions prêtes à l'emploi. L'action la
plus utilisée de tout l'écosystème est `actions/checkout` : elle
clone votre dépôt sur le runner.

Pourquoi est-ce nécessaire ? Parce que le runner est une machine
vierge. Quand un job démarre, le runner ne contient pas votre
code. Il faut explicitement le récupérer.

```yaml
steps:
  - name: Récupérer le code source
    uses: actions/checkout@v6

  - name: Lister les fichiers
    run: ls -la
```

Sans le `checkout`, la commande `ls -la` afficherait un répertoire
vide (ou presque).

La syntaxe `uses` suit le format `propriétaire/action@version` :

- `actions/checkout@v6` : action officielle GitHub, version 4
- `actions/setup-node@v6` : installe Node.js sur le runner
- `docker/login-action@v4` : authentification Docker

Le `@v4` référence un tag Git. C'est un compromis entre stabilité
(on ne prend pas n'importe quelle version) et simplicité (on ne
copie pas le hash complet du commit).

Certaines actions acceptent des paramètres via le mot-clé `with` :

```yaml
steps:
  - uses: actions/checkout@v6

  - uses: actions/setup-node@v6
    with:
      node-version: '20'
```

Ici, `node-version: '20'` indique à l'action quelle version de
Node.js installer.

#### Exemple pratique {id="exemple-pratique-actions"}

Voici un workflow réaliste pour un projet Node.js qui combine
commandes shell et actions :

```yaml
name: CI Node.js

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer le code
        uses: actions/checkout@v6

      - name: Installer Node.js 20
        uses: actions/setup-node@v6
        with:
          node-version: '20'

      - name: Installer les dépendances
        run: npm ci

      - name: Vérifier le formatage
        run: npx prettier --check .

      - name: Lancer les tests
        run: npm test
```

Remarquez l'alternance entre `uses` (actions) et `run` (commandes
shell). Les deux premiers steps utilisent des actions pour
préparer l'environnement. Les trois suivants exécutent des
commandes sur le code récupéré.

#### Exercice 2

Le workflow suivant contient trois erreurs. Identifiez-les et
proposez la version corrigée :

```yaml
name: Build projet
on: push
jobs:
  build:
  runs-on: ubuntu-latest
  steps:
    - name: Checkout
      uses: actions/checkout@v6
    - name: Install
      run: npm ci
    - name: Build
     run: npm run build
```

##### Correction exercice 2 {collapsible="true"}

Les trois erreurs sont :

**Erreur 1 : indentation de `runs-on`**

`runs-on` est au même niveau que `build:`, alors qu'il devrait
être indenté d'un niveau supplémentaire (c'est une propriété
du job `build`).

**Erreur 2 : indentation de `steps`**

`steps` est au même niveau que `runs-on` dans le fichier
erroné, mais il doit être au même niveau... en étant lui-même
correctement indenté sous `build`.

**Erreur 3 : indentation de `run` dans le step "Build"**

`run` a un seul espace d'indentation au lieu de correspondre
au niveau de `name`.

Version corrigée :

```yaml
name: Build projet

on: push

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Install
        run: npm ci

      - name: Build
        run: npm run build
```

Le secret pour éviter ces erreurs : utilisez un éditeur avec
validation YAML intégrée et ajoutez des lignes vides entre les
steps pour améliorer la lisibilité.

## Nommage et organisation des workflows

Quand votre projet grandit, vous allez accumuler plusieurs fichiers
workflow. Sans conventions de nommage, le répertoire
`.github/workflows/` devient un fouillis incompréhensible.

Quelques conventions éprouvées :

- **Un workflow par responsabilité** : `ci.yml` pour l'intégration
  continue, `deploy.yml` pour le déploiement, `release.yml` pour
  les versions
- **Noms de fichiers en kebab-case** : `build-and-test.yml` plutôt
  que `BuildAndTest.yml`
- **Un `name:` descriptif** : c'est ce qui apparaît dans
  l'interface, pas le nom du fichier

```
.github/
  workflows/
    ci.yml              # Lint + tests sur chaque PR
    cd.yml              # Build + déploiement sur main
    nightly-scan.yml    # Scan de sécurité quotidien
    release.yml         # Publication d'une nouvelle version
```

## Exercice final

Vous travaillez sur un projet Python (Flask) avec la structure
suivante :

```
mon-api/
  app/
    __init__.py
    routes.py
    models.py
  tests/
    test_routes.py
    test_models.py
  requirements.txt
  Dockerfile
```

Écrivez un workflow complet nommé "CI Python" qui :

1. Se déclenche sur chaque push
2. Tourne sur `ubuntu-latest`
3. Contient un seul job `ci` avec les steps suivants :
   - Récupérer le code (action `checkout`)
   - Installer Python 3.12 (action `actions/setup-python@v5`
     avec le paramètre `python-version: '3.12'`)
   - Installer les dépendances (`pip install -r requirements.txt`)
   - Vérifier le formatage (`black --check .`)
   - Lancer les tests (`pytest`)

### Correction exercice final {collapsible="true"}

```yaml
name: CI Python

on: push

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer le code source
        uses: actions/checkout@v6

      - name: Installer Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Installer les dépendances
        run: pip install -r requirements.txt

      - name: Vérifier le formatage
        run: black --check .

      - name: Lancer les tests
        run: pytest
```

Points à vérifier dans votre solution :

1. Le fichier doit être placé dans
   `.github/workflows/ci-python.yml` (ou un nom similaire)
2. L'indentation est de 2 espaces par niveau, sans tabulation
3. Chaque step a un `name` explicite
4. L'action `setup-python` utilise bien `@v5` avec le paramètre
   `python-version`
5. Les commandes `pip`, `black` et `pytest` utilisent `run`
   (ce sont des commandes shell, pas des actions)

L'ordre des steps est important : `black --check` passe avant
`pytest` pour appliquer le principe du fail-fast. Si le code
n'est pas correctement formaté, les tests ne sont pas lancés.

## Conclusion de la partie

Vous savez maintenant écrire un fichier workflow de A à Z. Vous
maîtrisez la structure YAML, la différence entre `run` et `uses`,
et l'importance de l'indentation. Vous savez aussi où placer vos
fichiers et comment les nommer.

Dans la prochaine partie, nous allons découvrir l'interface
GitHub Actions : comment lire les logs, interpréter les erreurs,
et relancer un workflow qui a échoué.
