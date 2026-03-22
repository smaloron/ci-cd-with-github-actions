# Rappel YAML essentiel

Avant de plonger dans la structure des workflows GitHub Actions,
il est indispensable de maîtriser le langage dans lequel ils sont
écrits : YAML. Pensez au YAML comme à l'alphabet d'une langue
étrangère. Vous pouvez avoir un vocabulaire riche et une grammaire
impeccable, mais si vous confondez les lettres, personne ne vous
comprendra. De la même manière, une erreur d'indentation en YAML
transforme un workflow parfaitement conçu en un fichier illisible
pour GitHub Actions.

YAML (YAML Ain't Markup Language) est un format de sérialisation
de données conçu pour être lisible par les humains. Il est
omniprésent dans le monde DevOps : Docker Compose, Kubernetes,
Ansible, et bien sûr GitHub Actions l'utilisent comme format de
configuration. Maîtriser YAML, c'est donc investir dans une
compétence transversale qui vous servira bien au-delà de ce cours.

### Les types scalaires

Avez-vous déjà rempli un formulaire papier avec des cases à
cocher, des champs de texte libre et des champs numériques ?
YAML fonctionne de la même façon : chaque valeur a un type, et
le moteur YAML le déduit automatiquement selon ce que vous
écrivez.

En YAML, les scalaires sont les valeurs simples : chaînes de
caractères, nombres, booléens et la valeur nulle. Contrairement
à JSON, les guillemets sont souvent optionnels, ce qui rend le
format plus lisible mais aussi plus piégeux.

Voici les principaux types scalaires et leur comportement :

```yaml
# Chaînes de caractères
nom: CloudShop
description: "Une startup e-commerce"
version: "3.10"  # Guillemets obligatoires ici !

# Nombres
port: 8080
prix: 29.99
hex: 0xFF

# Booléens
actif: true
maintenance: false
# Attention : yes, no, on, off sont aussi
# des booléens en YAML 1.1

# Valeur nulle
commentaire: null
alias: ~
```

Le piège le plus fréquent concerne les versions logicielles.
Sans guillemets, `version: 3.10` est interprété comme le nombre
flottant `3.1` (le zéro final est supprimé). Avec guillemets,
`version: "3.10"` reste la chaîne `"3.10"`. Cette subtilité a
causé de nombreux bugs dans des pipelines CI/CD.

Un autre piège classique concerne les booléens. En YAML 1.1
(utilisé par de nombreux parseurs), les valeurs `yes`, `no`,
`on`, `off`, `y`, `n` sont interprétées comme des booléens.
Dans un workflow GitHub Actions :

```yaml
# Piège : "on" est un booléen en YAML 1.1
# GitHub Actions gère ce cas spécifique,
# mais restez vigilants dans d'autres contextes
on:
  push:
    branches: [main]
```

#### Exemple pratique 1 {id="exemple-pratique-scalaires"}

Voici un extrait de configuration réaliste pour le projet
CloudShop. Observez comment chaque type scalaire est utilisé
à bon escient :

```yaml
app:
  name: cloudshop-api
  version: "2.1.0"
  port: 3000
  debug: false
  database_url: null
  node_version: "18.17"
  max_retries: 3
  timeout: 30.5
```

Remarquez que `version` et `node_version` sont entre guillemets
pour éviter toute interprétation numérique indésirable, tandis
que `port`, `max_retries` et `timeout` sont volontairement des
nombres.

### Listes et dictionnaires

Comment organisez-vous une liste de courses ? Vous écrivez les
éléments les uns sous les autres, chacun précédé d'un tiret.
YAML fait exactement la même chose. Et quand vous rangez vos
affaires dans des tiroirs étiquetés, vous créez un dictionnaire :
chaque tiroir a un nom (la clé) et un contenu (la valeur).

Les listes (ou séquences) et les dictionnaires (ou mappings)
sont les deux structures de données composites de YAML. Leur
combinaison permet de représenter n'importe quelle structure
de données.

```yaml
# Liste (forme bloc)
fruits:
  - pomme
  - banane
  - cerise

# Liste (forme flux, compacte)
fruits: [pomme, banane, cerise]

# Dictionnaire (forme bloc)
serveur:
  host: localhost
  port: 5432
  nom: cloudshop_db

# Dictionnaire (forme flux)
serveur: {host: localhost, port: 5432}
```

La puissance de YAML vient de l'imbrication : vous pouvez
combiner listes et dictionnaires à volonté pour créer des
structures complexes.

```yaml
# Liste de dictionnaires
employes:
  - nom: Alice
    role: backend
    skills:
      - Python
      - Go
  - nom: Bob
    role: frontend
    skills:
      - React
      - TypeScript

# Dictionnaire de listes
equipes:
  backend: [Alice, Charlie, Eve]
  frontend: [Bob, Diana]
  devops: [Frank]
```

La règle fondamentale de YAML est l'indentation. Contrairement
à JSON qui utilise des accolades et des crochets, YAML utilise
les espaces pour délimiter les blocs. Deux règles à retenir
absolument : utilisez des espaces (jamais de tabulations) et
soyez cohérents dans le nombre d'espaces (2 espaces est la
convention la plus répandue).

#### Exercice 1

Corrigez le YAML suivant qui contient cinq erreurs. Identifiez
chaque erreur et expliquez pourquoi elle pose problème.

```yaml
workflow:
  name: CI Pipeline
  version: 3.10
  steps:
    - name: Checkout
	  uses: actions/checkout@v6
    -name: Build
      run: npm run build
  env:
      NODE_ENV: production
       DEBUG: false
  branches: [main, develop,]
```

##### Correction exercice 1 {collapsible="true"}

Voici les 5 erreurs identifiées et corrigées :

1. **Ligne 3** : `version: 3.10` sera interprété comme le nombre
   `3.1`. Il faut écrire `version: "3.10"` avec des guillemets.

2. **Ligne 6** : l'indentation utilise une tabulation au lieu
   d'espaces. YAML interdit les tabulations pour l'indentation.
   Remplacez par 6 espaces.

3. **Ligne 7** : il manque un espace entre le tiret et `name`.
   Écrivez `- name: Build` avec un espace après le tiret.

4. **Ligne 11** : `DEBUG` a une indentation incohérente (7 espaces
   au lieu de 6). Alignez-le avec `NODE_ENV`.

5. **Ligne 12** : la virgule finale dans `[main, develop,]` est
   techniquement valide en YAML, mais elle peut poser des
   problèmes de compatibilité. Supprimez-la pour plus de sûreté.

Voici le YAML corrigé :

```yaml
workflow:
  name: CI Pipeline
  version: "3.10"
  steps:
    - name: Checkout
      uses: actions/checkout@v6
    - name: Build
      run: npm run build
  env:
    NODE_ENV: production
    DEBUG: false
  branches: [main, develop]
```

### Chaînes multi-lignes

Avez-vous déjà eu besoin d'écrire un long paragraphe dans un
fichier de configuration ? Ou un script shell de plusieurs
lignes ? YAML propose deux opérateurs pour gérer les chaînes
multi-lignes, et les confondre est une source d'erreurs
classique dans les workflows GitHub Actions.

Le pipe (`|`) préserve les sauts de ligne. Le chevron (`>`)
les remplace par des espaces (repliement ou "folding"). C'est
la différence entre copier-coller un poème (on garde les retours
à la ligne) et reformater un paragraphe (on fusionne les lignes).

```yaml
# Pipe : préserve les sauts de ligne
script_shell: |
  echo "Étape 1 : installation"
  npm install
  echo "Étape 2 : tests"
  npm test

# Chevron : replie en une seule ligne
description: >
  Cette application est un service
  e-commerce qui gère le catalogue
  produits et les commandes clients.
# Résultat : "Cette application est un service
# e-commerce qui gère le catalogue produits
# et les commandes clients.\n"
```

Les variantes avec tiret (`|-` et `>-`) suppriment le saut de
ligne final :

```yaml
# Avec saut de ligne final (par défaut)
avec_newline: |
  dernière ligne
# Valeur : "dernière ligne\n"

# Sans saut de ligne final
sans_newline: |-
  dernière ligne
# Valeur : "dernière ligne"
```

Dans GitHub Actions, le pipe `|` est omniprésent pour les steps
`run` multi-lignes :

```yaml
steps:
  - name: Build and test
    run: |
      npm ci
      npm run build
      npm test -- --coverage
```

Et le chevron `>-` est utile pour les longues conditions `if`
qui tiennent difficilement sur une seule ligne.

#### Récapitulatif des syntaxes multi-ligne


| Syntaxe | Type         | Gestion des retours à la ligne                                                            | Exemple YAML                                                            | Résultat interprété                       |
|---------|--------------|-------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|-------------------------------------------|
| `       | `            | Literal block                                                                             | Les retours à la ligne sont conservés                                   | `text: \|`<br>`  ligne 1`<br>`  ligne 2`  | `ligne 1\nligne 2\n` |
| `       | -`           | Literal block                                                                             | Les retours à la ligne sont conservés mais le dernier est supprimé      | `text: \|-`<br>`  ligne 1`<br>`  ligne 2` | `ligne 1\nligne 2` |
| `       | +`           | Literal block                                                                             | Les retours à la ligne sont conservés et les lignes vides finales aussi | `text: \|+`<br>`  ligne 1`<br>`  ligne 2` | `ligne 1\nligne 2\n\n` |
| `>`     | Folded block | Les retours à la ligne deviennent des espaces                                             | `text: >`<br>`  ligne 1`<br>`  ligne 2`                                 | `ligne 1 ligne 2\n`                       |
| `>-`    | Folded block | Les retours à la ligne deviennent des espaces et le dernier newline est supprimé          | `text: >-`<br>`  ligne 1`<br>`  ligne 2`                                | `ligne 1 ligne 2`                         |
| `>+`    | Folded block | Les retours à la ligne deviennent des espaces et les lignes vides finales sont conservées | `text: >+`<br>`  ligne 1`<br>`  ligne 2`                                | `ligne 1 ligne 2\n\n`                     |

**Exemples**
```yaml
# YAML — exemples des syntaxes multiligne

# ---------------------------------------------------
# 1 — Literal block (|)
# Les retours à la ligne sont conservés
# ---------------------------------------------------

message_literal: |
  Bonjour
  Ceci est un texte
  sur plusieurs lignes

# Résultat interprété
# "Bonjour\nCeci est un texte\nsur plusieurs lignes\n"


# ---------------------------------------------------
# 2 — Literal block sans newline final (|-)
# Identique à | mais supprime le retour à la ligne final
# ---------------------------------------------------

message_literal_strip: |-
  Bonjour
  Ceci est un texte
  sur plusieurs lignes

# Résultat interprété
# "Bonjour\nCeci est un texte\nsur plusieurs lignes"


# ---------------------------------------------------
# 3 — Literal block avec conservation des lignes vides finales (|+)
# Conserve explicitement les lignes vides finales
# ---------------------------------------------------

message_literal_keep: |+
  Bonjour
  Ceci est un texte
  sur plusieurs lignes


# Résultat interprété
# "Bonjour\nCeci est un texte\nsur plusieurs lignes\n\n"


# ---------------------------------------------------
# 4 — Folded block (>)
# Les retours à la ligne deviennent des espaces
# ---------------------------------------------------

message_folded: >
  Bonjour
  Ceci est un texte
  sur plusieurs lignes

# Résultat interprété
# "Bonjour Ceci est un texte sur plusieurs lignes\n"


# ---------------------------------------------------
# 5 — Folded block sans newline final (>-)
# Très utilisé dans GitHub Actions
# ---------------------------------------------------

condition: >-
  github.ref == 'refs/heads/main' &&
  github.event_name == 'push'

# Résultat interprété
# "github.ref == 'refs/heads/main' && github.event_name == 'push'"


# ---------------------------------------------------
# 6 — Folded block avec conservation des lignes vides finales (>+)
# ---------------------------------------------------

message_folded_keep: >+
  Bonjour
  Ceci est un texte
  sur plusieurs lignes


# Résultat interprété
# "Bonjour Ceci est un texte sur plusieurs lignes\n\n"
```

### Ancres et alias

Vous est-il déjà arrivé de copier-coller la même configuration
à plusieurs endroits d'un fichier, puis de modifier un endroit
en oubliant les autres ? Les ancres et alias YAML résolvent ce
problème en permettant de définir un bloc une seule fois et de
le réutiliser ailleurs.

Une ancre (`&nom`) marque un bloc. Un alias (`*nom`) le
réutilise. L'opérateur de fusion (`<<:`) permet d'injecter un
dictionnaire ancré dans un autre dictionnaire.

```yaml
# Définition d'une ancre
defaults: &default_config
  timeout: 30
  retries: 3
  verbose: false

# Réutilisation avec alias
production:
  <<: *default_config
  verbose: true
  # Résultat : timeout: 30, retries: 3,
  # verbose: true (écrasé)

staging:
  <<: *default_config
  timeout: 60
  # Résultat : timeout: 60 (écrasé),
  # retries: 3, verbose: false
```

<note>

Les ancres et alias YAML ne sont **pas supportés** dans les
fichiers workflow GitHub Actions. GitHub Actions utilise son
propre mécanisme de réutilisation (workflows réutilisables,
actions composites). Cependant, maîtriser les ancres reste utile
pour d'autres outils DevOps comme Docker Compose ou les fichiers
de configuration Ansible.
</note>

#### Exercice 2

Écrivez un fichier YAML représentant la configuration de
3 environnements (development, staging, production) pour le
projet CloudShop. Chaque environnement doit avoir : un `host`,
un `port`, un `database`, un `debug` (booléen) et un `replicas`
(nombre). Utilisez des ancres pour factoriser les valeurs
communes et surchargez uniquement ce qui diffère.

##### Correction exercice 2 {collapsible="true"}

```yaml
# Configuration par défaut
default_env: &defaults
  port: 3000
  replicas: 1
  debug: false

environments:
  development:
    <<: *defaults
    host: localhost
    database: cloudshop_dev
    debug: true

  staging:
    <<: *defaults
    host: staging.cloudshop.io
    database: cloudshop_staging
    replicas: 2

  production:
    <<: *defaults
    host: api.cloudshop.io
    database: cloudshop_prod
    replicas: 5
```

L'ancre `&defaults` est définie une seule fois avec les valeurs
communes. Chaque environnement fusionne ces valeurs avec
`<<: *defaults` puis surcharge uniquement ce qui lui est propre.
Par exemple, `development` active le mode `debug` tandis que
`production` augmente le nombre de `replicas` à 5.

## Exercice final

L'équipe CloudShop vous demande de valider un fichier de
configuration YAML complet. Le fichier suivant contient
8 erreurs de nature diverse (types, indentation, syntaxe,
sémantique). Identifiez et corrigez chaque erreur en
expliquant son impact potentiel.

```yaml
services:
  api:
    image: node:18-alpine
    port: 3000
    environment:
    	NODE_ENV: production
      LOG_LEVEL: info
      VERSION: 1.20
    volumes:
      - ./src:/app/src
      -./config:/app/config
    depends_on:
      - database
      - cache
    healthcheck:
      interval: 30s
      timeout: 10
      retries: three

  database:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: s3cr3t
      POSTGRES_DB: cloudshop
    ports: [5432:5432]

  cache:
    image redis:7-alpine
    ports:
      - 6379:6379
```

### Correction exercice final {collapsible="true"}

Voici les 8 erreurs identifiées :

1. **Ligne 6** : tabulation au lieu d'espaces pour l'indentation
   de `NODE_ENV`. Remplacez par des espaces.

2. **Ligne 8** : `VERSION: 1.20` sera interprété comme `1.2`.
   Écrivez `VERSION: "1.20"`.

3. **Ligne 11** : il manque un espace entre le tiret et `./config`.
   Écrivez `- ./config:/app/config`.

4. **Ligne 16** : `30s` est une chaîne, mais `timeout: 10` est un
   nombre. Si l'outil attend des chaînes avec unité, écrivez
   `timeout: 10s`. Si ce sont des nombres, écrivez `interval: 30`.
   L'incohérence est l'erreur.

5. **Ligne 17** : `retries: three` est une chaîne, pas un nombre.
   Écrivez `retries: 3`.

6. **Ligne 24** : `ports: [5432:5432]` pose problème car `5432:5432`
   en forme flux est interprété comme une paire clé-valeur. Utilisez
   `ports: ["5432:5432"]` avec des guillemets ou la forme bloc.

7. **Ligne 27** : il manque les deux-points après `image`.
   Écrivez `image: redis:7-alpine`.

8. **Indentation générale** : l'indentation de `NODE_ENV` (ligne 6)
   et `LOG_LEVEL` (ligne 7) ne sont pas alignées à cause de la
   tabulation en ligne 6.

Fichier corrigé :

```yaml
services:
  api:
    image: node:18-alpine
    port: 3000
    environment:
      NODE_ENV: production
      LOG_LEVEL: info
      VERSION: "1.20"
    volumes:
      - ./src:/app/src
      - ./config:/app/config
    depends_on:
      - database
      - cache
    healthcheck:
      interval: 30
      timeout: 10
      retries: 3

  database:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: s3cr3t
      POSTGRES_DB: cloudshop
    ports:
      - "5432:5432"

  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

## Conclusion de la partie

Vous maîtrisez désormais les fondamentaux de YAML : les types
scalaires et leurs pièges (versions, booléens), les structures
composites (listes et dictionnaires imbriqués), les chaînes
multi-lignes (`|` pour préserver, `>` pour replier), et les
ancres/alias pour la réutilisation. Ces compétences sont le
prérequis indispensable pour aborder sereinement la structure
des workflows GitHub Actions dans les parties suivantes. Gardez
en tête que la majorité des erreurs de workflow que vous
rencontrerez dans votre carrière seront, en réalité, des erreurs
YAML.