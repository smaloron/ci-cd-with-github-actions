# Build et push vers GitHub Container Registry

## Introduction

Quand vous préparez un colis pour expédition, vous ne vous
contentez pas de jeter les objets dans un carton. Vous emballez
soigneusement, vous étiquetez avec l'adresse et un numéro de
suivi, puis vous déposez le colis dans un point relais où le
destinataire viendra le récupérer. Le build et le push d'une
image Docker suivent exactement la même logique : on empaquète
l'application, on l'étiquette avec des tags identifiables, et on
la dépose dans un registre (le point relais) d'où les étapes
suivantes viendront la récupérer.

Dans cette partie, vous allez construire l'image Docker de votre
application et la publier sur GitHub Container Registry (GHCR),
le registre d'images intégré à GitHub.

## Connexion au registre GHCR

Pourquoi faut-il s'authentifier avant de pousser une image ?
Imaginez un entrepôt où n'importe qui pourrait déposer des
colis sans identification. Impossible de savoir qui a livré quoi,
et un acteur malveillant pourrait remplacer un colis légitime par
un autre. L'authentification garantit la traçabilité et la
sécurité de vos images.

GHCR (GitHub Container Registry) est le registre d'images Docker
intégré à GitHub. Il est accessible à l'adresse `ghcr.io` et
offre plusieurs avantages par rapport à Docker Hub pour les
projets hébergés sur GitHub : il est directement lié à votre
dépôt, il utilise les permissions GitHub existantes, et les
images sont visibles dans l'onglet Packages du dépôt.

L'authentification auprès de GHCR utilise le `GITHUB_TOKEN`,
un token automatiquement généré par GitHub Actions pour chaque
exécution de workflow. Ce token a les permissions définies dans
le bloc `permissions` du job.

```yaml
jobs:
  build:
    name: Build et Push
    needs: test
    runs-on: ubuntu-latest
    if: >-
      github.event_name == 'push'
      && github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
```

Détaillons les permissions :

- `contents: read` : le job peut lire le code du dépôt (pour le
  checkout et le build).
- `packages: write` : le job peut publier des images dans GHCR.
  Sans cette permission, le push échouera avec une erreur 403.

Le `github.actor` est l'utilisateur qui a déclenché le workflow
(celui qui a poussé le commit). Le `GITHUB_TOKEN` est un secret
spécial, disponible automatiquement sans configuration.

### Exemple pratique {id="exemple-pratique-login-registre"}

Si vous devez pousser vers un registre autre que GHCR, la
configuration change légèrement. Voici un comparatif :

```yaml
# GHCR (GitHub Container Registry)
- uses: docker/login-action@v4
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}

# Docker Hub
- uses: docker/login-action@v4
  with:
    username: ${{ secrets.DOCKERHUB_USERNAME }}
    password: ${{ secrets.DOCKERHUB_TOKEN }}

# AWS ECR
- uses: aws-actions/amazon-ecr-login@v2
```

Pour GHCR, aucun secret à configurer manuellement : le
`GITHUB_TOKEN` est fourni par GitHub Actions. Pour Docker Hub ou
AWS ECR, vous devez créer des secrets dans les paramètres du
dépôt.

## Métadonnées et tags de l'image

Comment identifie-t-on une version précise d'une image Docker ?
Quand vous achetez un produit, l'étiquette indique la marque, la
référence et le numéro de lot. Pour une image Docker, les tags
jouent ce rôle. Un tag comme `ghcr.io/monorg/monapp:a1b2c3d`
identifie précisément quelle version du code a produit cette
image.

L'action `docker/metadata-action` génère automatiquement des
tags pertinents en fonction du contexte Git :

```yaml
      - name: Métadonnées de l'image
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: >-
            ghcr.io/${{ github.repository }}
          tags: |
            type=sha,prefix=
            type=ref,event=branch
            type=semver,pattern={{version}}
```

Cette configuration produit jusqu'à trois tags différents :

| Type           | Quand                   | Exemple                                  |
|----------------|-------------------------|------------------------------------------|
| `sha`          | Toujours                | `a1b2c3d` (7 premiers caractères du SHA) |
| `ref` (branch) | Sur un push de branche  | `main`                                   |
| `semver`       | Sur un tag Git `v1.2.3` | `1.2.3`                                  |

Le tag SHA est le plus important : il crée un lien direct et
univoque entre un commit Git et une image Docker. Si un problème
survient en production, vous pouvez immédiatement retrouver le
commit exact qui a produit l'image en cours d'exécution.

```mermaid
flowchart LR
    C["Commit a1b2c3d"] --> I["Image Docker"]
    I --> T1["ghcr.io/org/app:a1b2c3d"]
    I --> T2["ghcr.io/org/app:main"]
    I --> T3["ghcr.io/org/app:1.2.3"]

    style T1 fill:#c8e6c9
    style T2 fill:#fff9c4
    style T3 fill:#bbdefb
```

Le tag `main` est un tag "mouvant" : il pointe toujours vers la
dernière image construite depuis la branche `main`. Le tag
sémantique (`1.2.3`) n'apparaît que si le push concerne un tag
Git commençant par `v`.

### Exercice 1

Votre équipe souhaite que les images soient aussi taguées avec la
date du build au format `YYYYMMDD`. Par exemple, une image
construite le 15 mars 2026 aurait le tag `20260315`. Consultez la
documentation de `docker/metadata-action` et proposez la ligne à
ajouter dans le bloc `tags`.

#### Correction exercice 1 {collapsible="true"}

L'action `docker/metadata-action` supporte le type `raw` pour
des tags personnalisés, combiné avec la syntaxe de date :

```yaml
tags: |
  type=sha,prefix=
  type=ref,event=branch
  type=semver,pattern={{version}}
  type=raw,value={{date 'YYYYMMDD'}}
```

La syntaxe `{{date 'YYYYMMDD'}}` utilise le moteur de template
de l'action pour insérer la date du moment du build. Le type
`raw` permet de définir un tag libre.

**Point d'attention** : un tag basé sur la date seule ne
distingue pas deux builds faits le même jour. C'est pourquoi le
tag SHA reste indispensable comme identifiant unique. Le tag
date est un complément pour la lisibilité humaine, pas un
remplaçant.

## Build et push de l'image

C'est le moment central du pipeline : la transformation du code
source en une image Docker prête à être déployée.

Avez-vous déjà compilé un gros projet localement et attendu de
longues minutes ? Le cache de build est la solution pour réduire
drastiquement ce temps. L'action `docker/build-push-action`
supporte le cache natif de GitHub Actions, qui stocke les couches
Docker entre les exécutions du workflow.

```yaml
      - name: Build et push
        id: push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Chaque paramètre a son importance :

- `context: .` : le répertoire de contexte du build Docker. Le
  `.` signifie la racine du dépôt.
- `push: true` : l'image est poussée vers le registre
  immédiatement après le build. Sans cette option, l'image
  serait construite puis jetée.
- `tags` et `labels` : générés automatiquement par le step
  `meta` précédent.
- `cache-from: type=gha` : le build récupère le cache des
  couches Docker depuis le cache GitHub Actions.
- `cache-to: type=gha,mode=max` : après le build, toutes les
  couches intermédiaires sont mises en cache. Le `mode=max`
  cache chaque couche individuellement, pas seulement les
  couches finales.

L'effet du cache est spectaculaire. Un premier build peut
prendre 2 à 3 minutes. Les builds suivants, si le `Dockerfile`
et les dépendances n'ont pas changé, descendent souvent sous les
30 secondes.

```mermaid
sequenceDiagram
    participant W as Workflow
    participant C as Cache GHA
    participant G as GHCR

    W->>C: Récupérer le cache (cache-from)
    C-->>W: Couches en cache

    W->>W: Build Docker (seules les couches<br/>modifiées sont reconstruites)

    W->>C: Stocker le nouveau cache (cache-to)
    W->>G: Push de l'image avec tags
    G-->>W: Digest sha256:a1b2c3...
```

## Les outputs du job

Le job de build doit communiquer deux informations aux jobs
suivants : le tag de l'image (pour le déploiement) et le digest
(pour le scan de sécurité).

```yaml
  build:
    name: Build et Push
    needs: test
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
      image_digest: ${{ steps.push.outputs.digest }}
```

Le **digest** est un hash SHA256 unique qui identifie le contenu
exact de l'image. Contrairement à un tag (qui peut être
réassigné à une autre image), le digest est immuable. C'est
cette propriété qui garantit le principe de l'artefact immuable :
quand Trivy scanne `ghcr.io/org/app@sha256:a1b2c3...`, il
scanne exactement l'image construite à ce step, pas une version
antérieure ou modifiée.

### Exemple pratique {id="exemple-pratique-build-complet"}

Voici le job de build complet, assemblé avec tous les éléments
vus dans cette partie :

```yaml
  build:
    name: Build et Push
    needs: test
    runs-on: ubuntu-latest
    if: >-
      github.event_name == 'push'
      && github.ref == 'refs/heads/main'
    permissions:
      contents: read
      packages: write
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
      image_digest: ${{ steps.push.outputs.digest }}
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: >-
            ${{ secrets.GITHUB_TOKEN }}

      - name: Métadonnées de l'image
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: >-
            ghcr.io/${{ github.repository }}
          tags: |
            type=sha,prefix=
            type=ref,event=branch
            type=semver,pattern={{version}}

      - name: Build et push
        id: push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Remarquez que ce job ne s'exécute que sur un push vers `main`
(condition `if`). Sur une pull request, ce job est simplement
ignoré.

### Exercice 2

Votre projet utilise un Dockerfile situé dans le dossier
`docker/Dockerfile.prod` (et non à la racine du dépôt). Le
contexte du build reste la racine du dépôt. Modifiez le step
`Build et push` pour prendre en compte cet emplacement non
standard. Consultez la documentation de
`docker/build-push-action` pour trouver le paramètre adéquat.

#### Correction exercice 2 {collapsible="true"}

Le paramètre `file` de `docker/build-push-action` permet de
spécifier un Dockerfile à un emplacement personnalisé :

```yaml
- name: Build et push
  id: push
  uses: docker/build-push-action@v7
  with:
    context: .
    file: docker/Dockerfile.prod
    push: true
    tags: ${{ steps.meta.outputs.tags }}
    labels: ${{ steps.meta.outputs.labels }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

Le `context: .` reste la racine du dépôt (le build Docker a
accès à tous les fichiers du dépôt), mais le `file` pointe vers
le Dockerfile spécifique.

**Point d'attention** : le chemin dans `file` est relatif à la
racine du dépôt, pas au contexte. Si votre contexte était
`./backend` et votre Dockerfile dans `./backend/Dockerfile`, vous
écririez `file: ./backend/Dockerfile` (et non juste `Dockerfile`).

## Exercice final

Votre organisation gère trois environnements : `dev`, `staging`
et `production`. Chaque environnement a son propre Dockerfile :
`Dockerfile.dev`, `Dockerfile.staging` et `Dockerfile.prod`.
Les images doivent être publiées avec un préfixe d'environnement
dans le tag, par exemple `dev-a1b2c3d`, `staging-a1b2c3d`.

Écrivez un workflow réutilisable (déclenché par `workflow_call`)
qui accepte les inputs suivants :

- `environment` (string, requis) : le nom de l'environnement
- `dockerfile` (string, requis) : le chemin du Dockerfile

Le workflow doit exposer les outputs `image_tag` et
`image_digest`.

### Correction exercice final {collapsible="true"}

```yaml
# .github/workflows/reusable-build.yml
name: Build réutilisable

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      dockerfile:
        required: true
        type: string
    outputs:
      image_tag:
        description: "Tag de l'image"
        value: ${{ jobs.build.outputs.tag }}
      image_digest:
        description: "Digest de l'image"
        value: ${{ jobs.build.outputs.digest }}

jobs:
  build:
    name: "Build ${{ inputs.environment }}"
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      tag: ${{ steps.meta.outputs.tags }}
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: >-
            ${{ secrets.GITHUB_TOKEN }}

      - name: Métadonnées de l'image
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: >-
            ghcr.io/${{ github.repository }}
          tags: |
            type=sha,prefix=${{ inputs.environment }}-

      - name: Build et push
        id: push
        uses: docker/build-push-action@v7
        with:
          context: .
          file: ${{ inputs.dockerfile }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

L'appel depuis un workflow parent se ferait ainsi :

```yaml
jobs:
  build-staging:
    uses: >-
      ./.github/workflows/reusable-build.yml
    with:
      environment: staging
      dockerfile: Dockerfile.staging
    permissions:
      contents: read
      packages: write

  build-prod:
    uses: >-
      ./.github/workflows/reusable-build.yml
    with:
      environment: production
      dockerfile: Dockerfile.prod
    permissions:
      contents: read
      packages: write
```

**Points clés de cette correction** :

1. Le préfixe d'environnement dans le tag SHA est défini par
   `prefix=${{ inputs.environment }}-` dans la configuration
   `metadata-action`.
2. Le workflow réutilisable expose ses outputs via la syntaxe
   `jobs.build.outputs`.
3. Le bloc `permissions` doit être déclaré dans le workflow
   appelant (les permissions ne se propagent pas automatiquement
   aux workflows réutilisables).

## Conclusion de la partie

Vous savez désormais construire une image Docker dans GitHub
Actions, la taguer de manière traçable grâce aux métadonnées
Git, la publier sur GHCR, et exploiter le cache pour accélérer
les builds. Vous maîtrisez aussi la notion essentielle de digest,
qui garantit l'intégrité de l'artefact tout au long du pipeline.
L'image est maintenant dans le registre : dans la prochaine
partie, nous allons la passer au crible du scan de sécurité
avant de l'envoyer en production.
