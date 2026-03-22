# Les déclencheurs de workflows

## Introduction

Quand devez-vous lancer votre pipeline ? À chaque
commit ? Seulement sur certaines branches ? Quand
quelqu'un ouvre une pull request ? Tous les matins
à 6 heures ?

Imaginez un système d'alarme domestique. Vous ne
voulez pas qu'il se déclenche à chaque courant d'air,
mais vous voulez qu'il réagisse immédiatement si une
porte s'ouvre la nuit. Les déclencheurs de GitHub
Actions fonctionnent selon le même principe : ils
vous permettent de définir précisément quels
événements doivent lancer quels workflows, et de
filtrer pour éviter les exécutions inutiles.

Maîtriser les déclencheurs, c'est contrôler quand et
pourquoi votre CI/CD se met en route. C'est aussi une
question de coûts : chaque exécution consomme des
minutes facturées. Un workflow mal filtré peut
représenter des dizaines d'heures gaspillées par mois.

## Les événements liés au code

Avez-vous déjà poussé un commit qui ne modifiait que
le fichier README, et vu toute la suite de tests se
lancer pendant dix minutes ? C'est le symptôme d'un
déclencheur trop permissif.

Les deux événements les plus courants sont `push`
et `pull_request`. Chacun peut être affiné avec des
filtres qui ciblent des branches, des chemins de
fichiers ou des tags.

Le mot-clé `on` est le point d'entrée de tout
déclencheur. Il accepte un événement unique ou une
liste d'événements, chacun pouvant être accompagné
de filtres.

### Déclencher sur push

Le déclencheur `push` réagit à chaque fois que du code
est poussé vers le dépôt distant. Sans filtre, il se
déclenche sur toutes les branches, pour tous les
fichiers. C'est rarement ce que l'on souhaite.

```yaml
on:
  push:
    branches: [main, develop]
    paths:
      - 'src/**'
      - '*.ts'
    tags:
      - 'v*'
```

Dans cet exemple, le workflow ne se déclenche que si
le push concerne la branche `main` ou `develop`, et
si au moins un fichier modifié se trouve dans le
dossier `src/` ou est un fichier TypeScript. Le filtre
`tags` permet de réagir aussi aux tags de version.

Les filtres `branches-ignore` et `paths-ignore`
fonctionnent en logique inverse. Ils excluent
certaines branches ou certains chemins.

```yaml
on:
  push:
    branches-ignore:
      - 'feature/**'
    paths-ignore:
      - 'docs/**'
      - '*.md'
```

Ici, le workflow se déclenche sur tous les pushs sauf
ceux sur les branches `feature/*` et sauf si seuls des
fichiers de documentation ou Markdown ont été modifiés.

> **Attention** : vous ne pouvez pas combiner
> `branches` et `branches-ignore` dans un même
> déclencheur. Même règle pour `paths` et
> `paths-ignore`. Choisissez l'un ou l'autre.
{style="warning"}

### Déclencher sur pull request

Le déclencheur `pull_request` offre un contrôle
supplémentaire grâce au filtre `types`, qui permet
de cibler des actions spécifiques sur la PR.

```yaml
on:
  pull_request:
    types:
      - opened
      - synchronize
      - reopened
    branches: [main]
    paths:
      - 'src/**'
```

Les types les plus utilisés sont :

<deflist>
<def title="opened">
La PR vient d'être créée.
</def>
<def title="synchronize">
De nouveaux commits ont été poussés sur la branche
source de la PR.
</def>
<def title="reopened">
La PR a été rouverte après fermeture.
</def>
<def title="closed">
La PR a été fermée (avec ou sans merge).
</def>
</deflist>

Par défaut, sans `types` explicite, GitHub Actions
déclenche le workflow sur `opened`, `synchronize` et
`reopened`. C'est un bon défaut pour la plupart des
cas d'usage CI.

Voici un diagramme qui résume la logique de filtrage :

```mermaid
flowchart TD
    A[Événement détecté] --> B{Type d'événement ?}
    B -->|push| C{Branche filtrée ?}
    B -->|pull_request| D{Type de PR filtré ?}
    C -->|Oui| E{Chemin filtré ?}
    C -->|Non| F[Workflow ignoré]
    D -->|Oui| G{Branche cible filtrée ?}
    D -->|Non| F
    G -->|Oui| H{Chemin filtré ?}
    G -->|Non| F
    E -->|Oui| I[Workflow déclenché]
    E -->|Non| F
    H -->|Oui| I
    H -->|Non| F
```

### Exemple pratique {id="exemple-pratique-filtres"}

Prenons un projet web classique avec la structure
suivante :

```text
mon-projet/
  src/
    index.ts
    app.ts
  docs/
    guide.md
  tests/
    app.test.ts
  README.md
  package.json
```

Vous souhaitez que la CI se lance uniquement quand
le code source ou les tests changent, mais pas quand
seule la documentation est mise à jour.

```yaml
name: CI

on:
  push:
    branches: [main, develop]
    paths:
      - 'src/**'
      - 'tests/**'
      - 'package.json'
      - 'package-lock.json'
  pull_request:
    branches: [main]
    paths:
      - 'src/**'
      - 'tests/**'
      - 'package.json'
      - 'package-lock.json'
```

Notez l'inclusion de `package.json` et
`package-lock.json` : une modification des
dépendances peut casser le build même si aucun
fichier source n'a changé.

### Exercice 1

Vous travaillez sur un dépôt qui contient une
application frontend dans `frontend/`, un backend
dans `backend/`, et de la documentation dans `docs/`.

Écrivez un déclencheur qui lance le workflow
uniquement quand le backend est modifié, sur les
branches `main` et `develop`, et sur les pull requests
ciblant `main`.

#### Correction exercice 1 {collapsible="true"}

La clé est d'utiliser le filtre `paths` pour cibler
uniquement le dossier `backend/` :

```yaml
on:
  push:
    branches: [main, develop]
    paths:
      - 'backend/**'
  pull_request:
    branches: [main]
    paths:
      - 'backend/**'
```

**Pourquoi cette solution fonctionne** : le filtre
`paths: ['backend/**']` utilise le pattern glob `**`
qui correspond à tous les fichiers et sous-dossiers
de `backend/`. Ainsi, une modification dans
`frontend/` ou `docs/` ne déclenchera pas ce
workflow.

**Point d'attention** : pensez à inclure aussi les
fichiers de configuration à la racine qui pourraient
impacter le backend (comme `docker-compose.yml` ou
un fichier `.env.example`), selon votre projet.

## Les événements manuels et programmés

Tous les pipelines ne doivent pas se déclencher
automatiquement. Parfois, vous voulez lancer un
déploiement à la main, après validation humaine.
D'autres fois, vous avez besoin d'un job qui tourne
chaque nuit pour nettoyer des données ou générer
un rapport.

Pensez à une machine à laver. Le programme automatique
(déclencheur sur push) couvre la plupart des besoins.
Mais parfois, vous avez besoin du mode manuel pour un
cycle spécial (workflow_dispatch), et le programmateur
(schedule) permet de lancer un lavage à une heure
précise sans intervention.

### Déclenchement manuel avec workflow_dispatch

Le déclencheur `workflow_dispatch` ajoute un bouton
"Run workflow" dans l'interface GitHub Actions. Il
peut accepter des paramètres saisis par l'utilisateur
au moment du lancement.

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environnement cible'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production
      dry_run:
        description: 'Mode simulation'
        type: boolean
        default: false
      version:
        description: 'Version à déployer'
        type: string
        required: false
```

Les types d'inputs disponibles sont :

<deflist>
<def title="string">
Texte libre saisi par l'utilisateur.
</def>
<def title="boolean">
Case à cocher (true/false).
</def>
<def title="choice">
Menu déroulant avec options prédéfinies.
</def>
<def title="environment">
Sélecteur d'environnement GitHub.
</def>
</deflist>

Dans les steps du workflow, vous accédez à ces
valeurs via le contexte `inputs` :

```yaml
steps:
  - name: Afficher la configuration
    run: |
      echo "Cible : ${{ inputs.environment }}"
      echo "Dry run : ${{ inputs.dry_run }}"
```

## Exécution programmée avec schedule

Le déclencheur `schedule` utilise la syntaxe cron
pour planifier des exécutions récurrentes.

```yaml
on:
  schedule:
    - cron: '0 6 * * 1-5'
```

Voici un rappel de la syntaxe cron :

```text
┌───────────── minute (0-59)
│ ┌───────────── heure (0-23)
│ │ ┌───────────── jour du mois (1-31)
│ │ │ ┌───────────── mois (1-12)
│ │ │ │ ┌───────────── jour de la semaine
│ │ │ │ │              (0-6, 0 = dimanche)
│ │ │ │ │
* * * * *
```

Quelques exemples courants :

```yaml
on:
  schedule:
    # Chaque jour à minuit UTC
    - cron: '0 0 * * *'
    # Lundi au vendredi à 6h UTC
    - cron: '0 6 * * 1-5'
    # Chaque dimanche à 3h UTC
    - cron: '0 3 * * 0'
    # Le premier de chaque mois à 8h UTC
    - cron: '0 8 1 * *'
```

> **Attention** : les horaires sont en UTC.
> Pour la France (UTC+1 en hiver, UTC+2 en été),
> `cron: '0 6 * * *'` correspond à 7h ou 8h selon
> la saison. GitHub ne garantit pas une exécution
> à la seconde près : en période de forte charge,
> un délai de quelques minutes est possible.
{style="note"}

#### Exemple pratique {id="exemple-pratique-schedule"}

Un cas d'usage classique : un workflow de nettoyage
qui supprime les images Docker de plus de 30 jours
dans le registry, chaque lundi matin.

```yaml
name: Nettoyage hebdomadaire

on:
  schedule:
    - cron: '0 5 * * 1'
  workflow_dispatch:

jobs:
  cleanup:
    runs-on: ubuntu-latest
    steps:
      - name: Nettoyer les anciennes images
        run: |
          echo "Nettoyage lancé le $(date)"
          # Script de nettoyage ici
```

Notez l'ajout de `workflow_dispatch` sans paramètres :
cela permet de lancer manuellement le nettoyage en cas
de besoin, en plus de l'exécution programmée.

#### Exercice 2

Vous devez configurer un workflow qui :
- se lance automatiquement tous les jours à 7h UTC
  du lundi au vendredi
- peut être lancé manuellement avec un paramètre
  `force` de type booléen (défaut : false)

Écrivez le bloc `on` correspondant.

##### Correction exercice 2 {collapsible="true"}

Voici la configuration qui répond aux deux
exigences :

```yaml
on:
  schedule:
    - cron: '0 7 * * 1-5'
  workflow_dispatch:
    inputs:
      force:
        description: 'Forcer le traitement'
        type: boolean
        default: false
```

**Explications** :
- `0 7 * * 1-5` signifie : à la minute 0, à 7h,
  tous les jours du mois, tous les mois, du lundi (1)
  au vendredi (5).
- Le `workflow_dispatch` avec un input `force` ajoute
  le bouton manuel avec la case à cocher.
- Les deux déclencheurs coexistent : le workflow
  peut être lancé par le cron OU manuellement.

## Les événements inter-workflows

Comment faire quand un workflow doit en déclencher
un autre ? Ou quand vous voulez créer un workflow
réutilisable, appelable comme une fonction ?

Imaginez une chaîne de montage automobile. L'atelier
peinture ne commence pas tant que l'atelier carrosserie
n'a pas terminé. Mais l'atelier peinture est aussi
un processus autonome, avec ses propres étapes. Les
événements inter-workflows permettent exactement ce
type de coordination.

#### workflow_call : le workflow réutilisable

Le déclencheur `workflow_call` transforme un workflow
en "fonction" appelable par d'autres workflows. C'est
le mécanisme le plus propre pour la réutilisation.

```yaml
on:
  workflow_call:
    inputs:
      image_tag:
        required: true
        type: string
    secrets:
      DEPLOY_KEY:
        required: true
    outputs:
      deploy_url:
        description: "URL de déploiement"
        value: ${{ jobs.deploy.outputs.url }}
```

Ce workflow déclare qu'il attend un paramètre
`image_tag`, un secret `DEPLOY_KEY`, et qu'il
retourne une URL de déploiement. Nous approfondirons
ce mécanisme dans le Module 4.

##### Exemple pratique {id="exemple-pratique-workflow-call"}

```yaml
# .github/workflows/greet.yml — Workflow réutilisable
name: Greet

on:
  workflow_call:
    inputs:
      name:
        type: string
        required: true

jobs:
  greet:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Bonjour ${{ inputs.name }} !"
```

```yaml
# .github/workflows/ci.yml — Workflow appelant
name: CI

on:
  push:
    branches: [main]

jobs:
  say-hello:
    # Ici uses remplace runs-on
    uses: ./.github/workflows/greet.yml
    # Valorisation des paramètres du workflow appelé
    with:
      name: Alice

  say-hello-again:
    uses: ./.github/workflows/greet.yml
    with:
      name: Bob
```

#### workflow_run : réagir à la fin d'un autre workflow

Le déclencheur `workflow_run` permet de lancer un
workflow quand un autre se termine (avec succès,
en échec, ou dans tous les cas).

```yaml
on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: [main]
```

Ce workflow se déclenche quand le workflow nommé "CI"
termine son exécution sur la branche `main`. Le type
`completed` signifie qu'il se lance que la CI ait
réussi ou échoué : c'est dans le job qu'on testera
la conclusion.

```yaml
jobs:
  deploy:
    if: >-
      github.event.workflow_run.conclusion
      == 'success'
    runs-on: ubuntu-latest
    steps:
      - run: echo "La CI a réussi, on déploie"
```

```mermaid
sequenceDiagram
    participant Dev as Développeur
    participant CI as Workflow CI
    participant CD as Workflow CD
    Dev->>CI: push sur main
    CI->>CI: lint + test + build
    CI-->>CD: workflow_run (completed)
    CD->>CD: Vérifie conclusion == success
    CD->>CD: Déploiement
```

### Autres événements utiles

GitHub Actions propose des dizaines d'événements
au-delà du code. En voici quelques-uns utiles :

```yaml
on:
  release:
    types: [published]
```

Déclenche le workflow quand une release GitHub est
publiée. Utile pour automatiser la publication
de packages ou d'images Docker versionnées.

```yaml
on:
  issues:
    types: [opened, labeled]
```

Réagit à l'ouverture ou à l'ajout de labels sur
les issues. Pratique pour l'automatisation du triage.

```yaml
on:
  repository_dispatch:
    types: [deploy-command]
```

Permet de déclencher un workflow depuis l'extérieur
via un appel API. Nous détaillerons ce mécanisme
dans le Module 4.

#### Exercice 3

Vous avez un workflow "Build" et un workflow "Deploy".
Le workflow "Deploy" doit se lancer automatiquement
uniquement quand "Build" se termine avec succès sur
la branche `main`.

Écrivez le bloc `on` du workflow "Deploy" et la
condition sur le job de déploiement.

##### Correction exercice 3 {collapsible="true"}

```yaml
name: Deploy

on:
  workflow_run:
    workflows: ["Build"]
    types: [completed]
    branches: [main]

jobs:
  deploy:
    if: >-
      github.event.workflow_run.conclusion
      == 'success'
    runs-on: ubuntu-latest
    steps:
      - name: Déployer
        run: echo "Déploiement en cours..."
```

**Points clés** :
1. Le `workflows: ["Build"]` doit correspondre
   exactement au champ `name:` du workflow Build
   (attention à la casse).
2. `types: [completed]` signifie "quand le workflow
   est terminé", pas "quand il a réussi". C'est
   pourquoi la condition `if` sur le job est
   indispensable.
3. `branches: [main]` filtre pour ne réagir qu'aux
   exécutions du Build sur `main`.

### Bonne pratique : filtrer au maximum

Un workflow qui se déclenche sur chaque push de chaque
branche consomme des minutes de CI inutilement.
En entreprise, ces minutes ont un coût direct.

Voici les règles d'or :

1. **Toujours spécifier `branches`** : ne laissez
   jamais un workflow se déclencher sur toutes
   les branches.
2. **Utiliser `paths` ou `paths-ignore`** : évitez
   de relancer la CI quand seul le README change.
3. **Combiner les filtres** : `branches` ET `paths`
   se cumulent (les deux conditions doivent être
   remplies).
4. **Préférer `paths` à `paths-ignore`** : lister
   explicitement ce qui déclenche est plus sûr que
   lister ce qui ne déclenche pas (un nouveau dossier
   oublié dans `paths-ignore` lancera le workflow).

## Exercice final

Vous êtes responsable CI/CD d'un projet full-stack
avec la structure suivante :

```text
mon-app/
  frontend/     # Application React
  backend/      # API Node.js
  infra/        # Fichiers Terraform
  docs/         # Documentation
  README.md
```

Configurez les déclencheurs pour trois workflows
distincts :

1. **CI Frontend** : se déclenche sur push et PR
   vers `main` et `develop`, uniquement si le
   dossier `frontend/` est modifié.
2. **CI Backend** : même logique pour `backend/`.
3. **Infra** : se déclenche uniquement manuellement
   avec un paramètre `action` (choice : plan, apply)
   et un paramètre `environment` (choice : staging,
   production).

### Correction exercice final {collapsible="true"}

**CI Frontend** :

```yaml
name: CI Frontend

on:
  push:
    branches: [main, develop]
    paths:
      - 'frontend/**'
  pull_request:
    branches: [main, develop]
    paths:
      - 'frontend/**'
```

**CI Backend** :

```yaml
name: CI Backend

on:
  push:
    branches: [main, develop]
    paths:
      - 'backend/**'
  pull_request:
    branches: [main, develop]
    paths:
      - 'backend/**'
```

**Infra** :

```yaml
name: Infrastructure

on:
  workflow_dispatch:
    inputs:
      action:
        description: 'Action Terraform'
        required: true
        type: choice
        options:
          - plan
          - apply
      environment:
        description: 'Environnement cible'
        required: true
        type: choice
        options:
          - staging
          - production
```

**Pourquoi cette organisation** :
- Séparer frontend et backend en workflows distincts
  évite de relancer les tests frontend quand seul
  le backend change (et inversement).
- L'infrastructure est déclenchée manuellement car
  les changements Terraform doivent être revus et
  validés humainement avant application.
- Les paramètres `choice` empêchent les erreurs de
  saisie (pas de risque de taper "prod" au lieu de
  "production").

## Conclusion de la partie

Vous savez maintenant configurer précisément quand
vos workflows se déclenchent. Les filtres `branches`,
`paths` et `types` sont vos outils principaux pour
éviter les exécutions inutiles. Le `workflow_dispatch`
vous donne le contrôle manuel quand c'est nécessaire,
et le `schedule` automatise les tâches récurrentes.
Les événements inter-workflows (`workflow_call` et
`workflow_run`) ouvrent la porte à des architectures
de pipelines modulaires, que nous approfondirons
dans le Module 4.
