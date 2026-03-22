# Artefacts et cache

## Introduction

Vos jobs s'exécutent sur des machines éphémères qui
sont détruites à la fin de chaque exécution. Comment
alors partager des fichiers entre jobs ? Comment
éviter de retélécharger les mêmes dépendances à
chaque exécution ?

Imaginez un atelier partagé. Chaque artisan (job)
travaille à son poste et range ses outils en partant.
Les artefacts, ce sont les pièces qu'un artisan dépose
dans un casier commun pour que le suivant puisse les
récupérer. Le cache, c'est l'armoire à fournitures
qui reste entre les journées de travail : pas besoin
de racheter les vis et les clous chaque matin.

## Les artefacts

Les artefacts sont des fichiers produits par un job
et conservés par GitHub Actions. Ils servent à deux
choses : partager des fichiers entre jobs d'un même
workflow, et conserver des résultats après l'exécution
(rapports de test, binaires compilés, etc.).

### Uploader un artefact

L'action `actions/upload-artifact@v4` sauvegarde un
fichier ou un dossier :

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm run build

      - name: Sauvegarder le build
        uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/
          retention-days: 5
          if-no-files-found: error
```

Les paramètres importants :

<deflist>
<def title="name">
Nom unique de l'artefact. Permet de le retrouver
lors du download.
</def>
<def title="path">
Chemin du fichier ou dossier à uploader. Supporte
les patterns glob (`dist/**/*.js`).
</def>
<def title="retention-days">
Durée de conservation en jours (défaut : 90 pour
les dépôts publics, configurable). Réduire cette
valeur pour les artefacts volumineux et temporaires.
</def>
<def title="if-no-files-found">
Comportement si aucun fichier ne correspond au path.
`error` fait échouer le step, `warn` affiche un
avertissement, `ignore` passe silencieusement.
</def>
</deflist>

### Downloader un artefact

Le job suivant récupère l'artefact avec
`actions/download-artifact@v4` :

```yaml
jobs:
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Récupérer le build
        uses: actions/download-artifact@v4
        with:
          name: build-output
          path: dist/

      - name: Déployer
        run: |
          ls -la dist/
          echo "Déploiement des fichiers"
```

Le `path` indique où extraire les fichiers sur le
runner. Si omis, les fichiers sont extraits dans le
répertoire courant.

```mermaid
sequenceDiagram
    participant B as Job: build
    participant GH as GitHub Storage
    participant D as Job: deploy
    B ->> B: npm run build
    B ->> GH: upload-artifact (dist/)
    Note over GH: Artefact stocké<br/>retention: 5 jours
    GH -->> D: download-artifact (dist/)
    D ->> D: Déploiement
```

### Uploader plusieurs artefacts

Un même job peut produire plusieurs artefacts
distincts :

```yaml
steps:
  - name: Rapport de tests
    uses: actions/upload-artifact@v4
    with:
      name: test-report
      path: reports/test-results.xml

  - name: Rapport de couverture
    uses: actions/upload-artifact@v4
    with:
      name: coverage-report
      path: coverage/
```

Pour downloader tous les artefacts d'un coup, omettez
le paramètre `name` :

```yaml
steps:
  - name: Récupérer tous les artefacts
    uses: actions/download-artifact@v4
```

Chaque artefact est extrait dans un sous-dossier
portant son nom.

### Exemple pratique {id="exemple-pratique-artefacts"}

Un workflow complet qui compile une application,
sauvegarde le résultat, et le déploie dans un job
séparé :

```yaml
name: Build et Deploy

on:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run build

      - uses: actions/upload-artifact@v4
        with:
          name: app-build
          path: |
            dist/
            package.json
          retention-days: 1
          if-no-files-found: error

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: app-build
          path: ./app

      - name: Vérifier les fichiers
        run: ls -la ./app/dist/

      - name: Déployer
        run: echo "Déploiement de ./app/dist/"
```

Notez le `retention-days: 1` : l'artefact de build
est temporaire, inutile de le garder longtemps.

### Exercice 1

Écrivez deux jobs : un job `test` qui lance les tests
et uploade le rapport JUnit (fichier
`reports/junit.xml`) avec une rétention de 3 jours,
et un job `publish-report` qui récupère ce rapport
et affiche son contenu.

#### Correction exercice 1 {collapsible="true"}

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm ci
      - run: npm test -- --reporter junit
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-report
          path: reports/junit.xml
          retention-days: 3
          if-no-files-found: warn

  publish-report:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: test-report
          path: ./report

      - name: Afficher le rapport
        run: cat ./report/junit.xml
```

**Points importants** :

- `if: always()` sur l'upload garantit que le rapport
  est sauvegardé même si les tests échouent. C'est
  justement quand les tests échouent que le rapport
  est le plus utile.
- `if-no-files-found: warn` plutôt que `error`
  évite un double échec si le framework de test n'a
  pas pu générer le fichier.

## Le cache des dépendances

Chaque job démarre sur une machine vierge. Sans cache,
`npm ci` retélécharge toutes les dépendances à chaque
exécution. Sur un gros projet, cela peut prendre
plusieurs minutes.

Avez-vous remarqué que votre navigateur charge plus
vite un site déjà visité ? C'est le cache. Le même
principe s'applique à la CI : stocker les dépendances
entre exécutions pour accélérer les suivantes.

### Mise en cache avec actions/cache

```yaml
steps:
  - uses: actions/cache@v5
    id: cache-deps
    with:
      path: node_modules
      key: >-
        deps-${{ runner.os }}-
        ${{ hashFiles('package-lock.json') }}
      restore-keys: |
        deps-${{ runner.os }}-

  - name: Installer si pas de cache
    if: steps.cache-deps.outputs.cache-hit != 'true'
    run: npm ci
```

Décortiquons chaque paramètre :

<deflist>
<def title="path">
Le ou les dossiers à mettre en cache. Pour Node.js,
c'est `node_modules`. Pour Python, c'est le dossier
pip cache. Pour Maven, `~/.m2/repository`.
</def>
<def title="key">
La clé unique du cache. Si cette clé existe dans le
cache, les fichiers sont restaurés. Sinon, le cache
est recréé à la fin du job. La fonction
`hashFiles()` produit un hash du fichier de lock :
si les dépendances changent, la clé change, et le
cache est recalculé.
</def>
<def title="restore-keys">
Clés de repli. Si la clé exacte n'est pas trouvée,
GitHub cherche un cache dont la clé commence par
un des préfixes listés. Utile pour récupérer un
cache partiel plutôt que rien du tout.
</def>
</deflist>

```mermaid
flowchart TD
    A["Clé calculée :<br/>deps-Linux-abc123"]
    A --> B{Cache exact ?}
    B -->|Oui| C["Restauration du cache<br/>cache-hit = true"]
    B -->|Non| D{restore-keys ?}
    D -->|Trouvé| E["Restauration partielle<br/>cache-hit = false"]
    D -->|Non trouvé| F["Pas de cache<br/>cache-hit = false"]
    C --> G[Steps suivants]
    E --> H["npm ci (mise à jour)"]
    F --> H
    H --> G
    G --> I["Fin du job :<br/>cache sauvegardé si<br/>clé différente"]
```

### Caches courants par écosystème

Voici les configurations de cache typiques pour les
écosystèmes les plus répandus :

**Node.js** :

```yaml
- uses: actions/cache@v5
  with:
    path: node_modules
    key: >-
      node-${{ runner.os }}-
      ${{ hashFiles('package-lock.json') }}
```

<warning title="Attention">

Si vous chargez les dépendances avec `npm ci`, le contenu de `node_modules` est complétement remplacé ce 
qui rend le cache inutile. Dans ce cas, il est judicieux de cacher le dossier `.npm` qui contient les fichiers tarballs
des dépendances.

```yaml
- uses: actions/cache@v5
  with:
    path: ~/.npm
    key: npm-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      npm-${{ runner.os }}-

- run: npm ci
```

<br>

`restore-keys` est un fallback : si `package-lock.json` a changé et que la clé exacte ne matche pas, `GitHub Actions`
cherche le cache le plus récent qui commence par `npm-Linux-` (par exemple). Ce cache partiel est moins optimal qu'un
match exact, mais toujours mieux que de tout retélécharger.

</warning>

**Python (pip)** :

```yaml
- uses: actions/cache@v5
  with:
    path: ~/.cache/pip
    key: >-
      pip-${{ runner.os }}-
      ${{ hashFiles('requirements.txt') }}
```

**Java (Maven)** :

```yaml
- uses: actions/cache@v5
  with:
    path: ~/.m2/repository
    key: >-
      maven-${{ runner.os }}-
      ${{ hashFiles('pom.xml') }}
```

### Cache intégré dans les actions setup

Certaines actions de setup intègrent directement
le cache, ce qui simplifie la configuration :

```yaml
steps:
  - uses: actions/setup-node@v6
    with:
      node-version: '20'
      cache: 'npm'
```

Avec `cache: 'npm'`, l'action `setup-node` gère
automatiquement le cache des dépendances npm. C'est
plus concis que de configurer `actions/cache`
manuellement, mais offre moins de contrôle sur la
clé et le chemin.

### Exercice 2

Vous travaillez sur un projet Python qui utilise
`pip` et `requirements.txt`. Écrivez la séquence de
steps pour :

1. Restaurer le cache pip si disponible
2. Installer les dépendances uniquement si le cache
   est absent
3. Lancer les tests avec pytest

#### Correction exercice 2 {collapsible="true"}

```yaml
steps:
  - uses: actions/checkout@v6

  - uses: actions/setup-python@v5
    with:
      python-version: '3.12'

  - name: Cache pip
    id: cache-pip
    uses: actions/cache@v5
    with:
      path: ~/.cache/pip
      key: >-
        pip-${{ runner.os }}-
        ${{ hashFiles('requirements.txt') }}
      restore-keys: |
        pip-${{ runner.os }}-

  - name: Installer les dépendances
    if: >-
      steps.cache-pip.outputs.cache-hit != 'true'
    run: pip install -r requirements.txt

  - name: Lancer les tests
    run: pytest
```

**Attention** : ici, le cache porte sur
`~/.cache/pip` (le cache de téléchargement de pip),
pas sur l'environnement virtuel. L'installation
(`pip install`) est donc toujours nécessaire, mais
elle sera quasi instantanée car pip utilisera les
paquets en cache local au lieu de les retélécharger.

Pour un cache plus agressif (éviter même le
`pip install`), on pourrait cacher le dossier
`site-packages` ou un virtualenv, mais c'est plus
fragile entre versions de Python.

## Artefacts vs cache : quand utiliser quoi

La distinction est importante et souvent source de
confusion.

| Critère             | Artefacts            | Cache             |
|---------------------|----------------------|-------------------|
| **Usage**           | Partage entre jobs   | Accélération      |
| **Portée**          | Un workflow          | Entre exécutions  |
| **Contenu typique** | Build, rapports      | Dépendances       |
| **Durée de vie**    | Configurable (jours) | 7 jours inactif   |
| **Taille max**      | 10 Go par dépôt      | 10 Go par dépôt   |
| **Accès**           | Download explicite   | Automatique (clé) |

Règle simple : si vous partagez des fichiers entre
jobs du même workflow, utilisez les artefacts. Si
vous voulez accélérer des exécutions successives
en réutilisant des fichiers stables, utilisez le
cache.

## Exercice final

Concevez un workflow complet pour un projet Node.js
avec les contraintes suivantes :

- **Job `install`** : installe les dépendances avec
  cache `node_modules` (clé basée sur le hash du
  `package-lock.json`), puis uploade `node_modules`
  comme artefact pour les jobs suivants.
- **Job `lint`** : dépend de `install`, récupère
  l'artefact `node_modules`, lance ESLint.
- **Job `test`** : dépend de `install`, récupère
  l'artefact, lance les tests avec couverture,
  uploade le rapport de couverture.
- **Job `build`** : dépend de `lint` et `test`,
  récupère l'artefact, lance le build, uploade
  le dossier `dist/`.

### Correction exercice final {collapsible="true"}

```yaml
name: CI avec artefacts et cache

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  install:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: '20'

      - uses: actions/cache@v5
        id: cache
        with:
          path: node_modules
          key: >-
            deps-${{ runner.os }}-
            ${{ hashFiles('package-lock.json') }}

      - name: Installer les dépendances
        if: steps.cache.outputs.cache-hit != 'true'
        run: npm ci

      - uses: actions/upload-artifact@v4
        with:
          name: node-modules
          path: node_modules/
          retention-days: 1

  lint:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/download-artifact@v4
        with:
          name: node-modules
          path: node_modules/
      - run: npx eslint . --max-warnings 0

  test:
    needs: install
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/download-artifact@v4
        with:
          name: node-modules
          path: node_modules/
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: coverage
          path: coverage/
          retention-days: 5

  build:
    needs: [ lint, test ]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/download-artifact@v4
        with:
          name: node-modules
          path: node_modules/
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build-output
          path: dist/
          retention-days: 3
          if-no-files-found: error
```

```mermaid
flowchart TD
    A["install<br/>(cache + artefact node_modules)"]
    B["lint<br/>(download node_modules)"]
    C["test<br/>(download node_modules,<br/>upload coverage)"]
    D["build<br/>(download node_modules,<br/>upload dist/)"]
    A --> B
    A --> C
    B --> D
    C --> D
```

**Pourquoi cette architecture** :

- Le job `install` centralise l'installation. Le
  cache accélère les exécutions successives, et
  l'artefact permet aux autres jobs de récupérer
  `node_modules` sans refaire l'installation.
- `lint` et `test` tournent en parallèle après
  `install`, ce qui réduit la durée totale.
- Chaque artefact a une rétention adaptée :
  `node_modules` 1 jour (temporaire), couverture
  5 jours (utile pour analyse), build 3 jours
  (pour un éventuel déploiement).
- Le `if: always()` sur l'upload de couverture
  garantit le rapport même si les tests échouent.

**Alternative** : dans un projet simple, vous pourriez
utiliser directement `actions/setup-node` avec
`cache: 'npm'` dans chaque job au lieu du pattern
artefact. Le pattern artefact devient intéressant
quand l'installation est longue (plus de 2-3 minutes)
ou quand beaucoup de jobs partagent les mêmes
dépendances.

## Conclusion de la partie

Artefacts et cache sont deux mécanismes
complémentaires. Les artefacts transportent des
fichiers entre les jobs d'un workflow (builds,
rapports, binaires). Le cache persiste des données
entre les exécutions successives pour accélérer les
étapes répétitives (installation de dépendances).
Bien les combiner permet de construire des pipelines
à la fois rapides et modulaires, où chaque job ne
fait que le strict nécessaire.
