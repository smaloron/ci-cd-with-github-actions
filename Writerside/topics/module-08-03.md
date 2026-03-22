# Sécurité des workflows

## Introduction

Imaginez que vous confiez les clés de votre appartement à un
serrurier pour qu'il change la serrure. Vous ne lui donneriez
pas aussi les clés de votre voiture, de votre coffre-fort et
de votre bureau. Pourtant, c'est exactement ce que font
beaucoup de développeurs avec leurs workflows GitHub Actions :
ils accordent toutes les permissions possibles "pour que ça
marche", sans se demander quelles permissions sont réellement
nécessaires.

Un workflow GitHub Actions a accès à votre code, vos secrets,
votre registre d'images, et parfois même à vos serveurs de
production. Une faille de sécurité dans un workflow peut
avoir des conséquences bien plus graves qu'un bug dans
l'application. Dans cette partie, vous allez apprendre à
verrouiller vos pipelines selon le principe du moindre
privilège et à vous protéger contre les attaques les plus
courantes sur les chaînes CI/CD.

### Le principe du moindre privilège avec `permissions`

Savez-vous quelles permissions votre workflow possède par
défaut ? Avant novembre 2023, le `GITHUB_TOKEN` avait des
permissions très larges par défaut : lecture et écriture sur
le contenu, les packages, les issues, les pull requests, et
plus encore. Aujourd'hui, les nouveaux dépôts utilisent des
permissions restreintes par défaut, mais beaucoup de dépôts
existants conservent les anciens paramètres permissifs.

Le principe du moindre privilège est simple : un workflow ne
devrait avoir que les permissions strictement nécessaires à
son fonctionnement. Un job de lint n'a besoin que de lire le
code source. Un job de build a besoin de lire le code et
d'écrire dans le registre de packages. Un job de déploiement
n'a pas besoin d'écrire dans les issues.

GitHub Actions permet de déclarer les permissions à deux
niveaux : au niveau du workflow (qui s'applique à tous les
jobs) et au niveau de chaque job (qui surcharge les
permissions du workflow).

```yaml
# Permissions minimales au niveau du workflow
permissions:
  contents: read

jobs:
  lint:
    # Hérite de contents: read, suffisant
    runs-on: ubuntu-latest
    steps: [...]

  build:
    runs-on: ubuntu-latest
    # Surcharge pour ce job uniquement
    permissions:
      contents: read
      packages: write
    steps: [...]

  security-scan:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps: [...]
```

```mermaid
graph TD
    A[Workflow<br/>permissions: contents read]

    A --> B[Job lint<br/>Hérite: contents read]
    A --> C[Job build<br/>Surcharge: contents read<br/>+ packages write]
    A --> D[Job security<br/>Surcharge: contents read<br/>+ security-events write]
```

La bonne pratique est de déclarer `permissions: contents: read`
au niveau du workflow, puis de surcharger au cas par cas dans
les jobs qui ont besoin de permissions supplémentaires. Cela
garantit que, par défaut, aucun job ne peut modifier quoi que
ce soit dans votre dépôt.

Voici les permissions les plus courantes et leur usage :

| Permission | Quand l'accorder |
|---|---|
| `contents: read` | Checkout du code (presque tous les jobs) |
| `contents: write` | Créer des tags, des releases, modifier des fichiers |
| `packages: write` | Pousser une image vers GHCR |
| `security-events: write` | Uploader des résultats SARIF (Trivy, CodeQL) |
| `pull-requests: write` | Commenter ou labelliser des PRs |
| `issues: write` | Créer ou modifier des issues |

#### Exemple pratique {id="exemple-pratique-permissions"}

Prenons un workflow complet et appliquons le moindre
privilège :

```yaml
name: CI/CD avec permissions minimales

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Défaut restrictif pour tout le workflow
permissions:
  contents: read

jobs:
  lint:
    name: Analyse statique
    runs-on: ubuntu-latest
    timeout-minutes: 10
    # Pas de surcharge : contents: read suffit
    steps:
      - uses: actions/checkout@v6
      - run: npx eslint .

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    timeout-minutes: 15
    # Pas de surcharge : contents: read suffit
    steps:
      - uses: actions/checkout@v6
      - run: npm test

  build:
    name: Build et push vers GHCR
    needs: test
    runs-on: ubuntu-latest
    timeout-minutes: 20
    # Ce job doit écrire dans le registre
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v6
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: >-
            ghcr.io/${{
              github.repository
            }}:${{ github.sha }}

  trivy:
    name: Scan de sécurité
    needs: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    # Ce job doit uploader les résultats SARIF
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v6
      - uses: aquasecurity/trivy-action@master
        with:
          image-ref: >-
            ghcr.io/${{
              github.repository
            }}:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
      - uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'
```

Chaque job ne possède que les permissions dont il a besoin.
Si une action malveillante s'exécutait dans le job `lint`,
elle ne pourrait ni modifier le code, ni publier d'image, ni
écrire dans l'onglet sécurité.

#### Exercice 1

Le workflow suivant a des permissions trop larges. Identifiez
les problèmes et proposez des permissions minimales pour
chaque job.

```yaml
permissions:
  contents: write
  packages: write
  issues: write
  pull-requests: write
  security-events: write

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npx eslint .

  deploy:
    runs-on: [self-hosted, deploy]
    steps:
      - uses: actions/checkout@v6
      - run: docker compose pull
      - run: docker compose up -d

  notify:
    if: failure()
    runs-on: ubuntu-latest
    steps:
      - name: Commenter la PR en cas d'échec
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: 'Le pipeline a échoué.'
            })
```

##### Correction exercice 1 {collapsible="true"}

Voici les permissions corrigées :

```yaml
# Défaut restrictif
permissions:
  contents: read

jobs:
  lint:
    runs-on: ubuntu-latest
    # contents: read suffit (hérité)
    steps:
      - uses: actions/checkout@v6
      - run: npx eslint .

  deploy:
    runs-on: [self-hosted, deploy]
    # contents: read suffit pour checkout
    # Le docker compose utilise GHCR via
    # docker/login-action, pas via GITHUB_TOKEN
    steps:
      - uses: actions/checkout@v6
      - run: docker compose pull
      - run: docker compose up -d

  notify:
    if: failure()
    runs-on: ubuntu-latest
    # Seul job qui a besoin d'écrire
    permissions:
      contents: read
      pull-requests: write
    steps:
      - name: Commenter la PR en cas d'échec
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number:
                context.issue.number,
              body: 'Pipeline en échec.'
            })
```

Les permissions `packages: write`, `issues: write` et
`security-events: write` ont été retirées car aucun job
n'en a besoin. La permission `pull-requests: write` est
isolée dans le seul job qui commente les PRs. Le job
`deploy` n'a besoin que de lire le code pour récupérer
le `docker-compose.yml`.

### Épingler les actions par SHA de commit

Quand vous écrivez `uses: actions/checkout@v6`, que se
passe-t-il réellement ? GitHub résout le tag `v4` vers
le commit le plus récent de cette branche de release. Si
le mainteneur de l'action (ou un attaquant qui a compromis
son compte) publie une version malveillante sous le même
tag, votre workflow exécutera ce code malveillant sans que
vous le sachiez.

C'est ce qu'on appelle une attaque par compromission de la
supply chain CI/CD. En 2022, plusieurs actions populaires
ont été la cible de ce type d'attaque, exposant les secrets
de milliers de dépôts.

La protection est simple : épinglez les actions critiques
par leur hash de commit complet (SHA) plutôt que par un tag.

```yaml
steps:
  # Au lieu de :
  # - uses: actions/checkout@v6
  
  # Préférer (SHA du tag v4.1.6) :
  - uses: actions/checkout@a5ac7e51b41094c92402da3b24376905380afc29
  
  # Ajouter un commentaire avec le tag
  # pour la lisibilité :
  # actions/checkout@v6.1.6
```

Le SHA est immuable : il pointe toujours vers exactement le
même code, quoi qu'il arrive au tag. Même si le tag est
déplacé, supprimé ou compromis, votre workflow continuera
d'utiliser la version que vous avez vérifiée.

En pratique, appliquez cette rigueur aux actions tierces
utilisées dans vos workflows de production. Pour les actions
officielles GitHub (`actions/checkout`, `actions/cache`,
`actions/setup-node`), le risque est moindre, mais l'épinglage
reste une bonne habitude. Pour les actions de la communauté,
c'est indispensable.

Pour maintenir les SHA à jour, utilisez Dependabot. GitHub
propose une configuration dédiée :

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

Dependabot ouvrira automatiquement des PRs quand de nouvelles
versions des actions sont disponibles, avec le SHA mis à jour.

#### Exercice 2

Convertissez le workflow suivant pour épingler toutes les
actions par SHA. Vous pouvez utiliser des SHA fictifs pour
l'exercice, mais respectez le format (40 caractères
hexadécimaux). Ajoutez un commentaire avec le tag d'origine
pour chaque action.

```yaml
steps:
  - uses: actions/checkout@v6
  - uses: actions/setup-node@v6
  - uses: actions/cache@v5
  - uses: docker/login-action@v4
  - uses: docker/build-push-action@v7
  - uses: aquasecurity/trivy-action@master
```

##### Correction exercice 2 {collapsible="true"}

```yaml
steps:
  # actions/checkout@v6.1.6
  - uses: actions/checkout@a5ac7e51b41094c92402da3b24376905380afc29

  # actions/setup-node@v6.0.3
  - uses: actions/setup-node@1e60f620b9541d16bece96c5465dc8ee9832be0b

  # actions/cache@v5.0.2
  - uses: actions/cache@0c45773b623bea8c8e75f6c82b208c3cf94d9d67

  # docker/login-action@v4.2.0
  - uses: docker/login-action@9780b0c442fbb1117ed29e0efdff1e18412f7567

  # docker/build-push-action@v7.5.0
  - uses: docker/build-push-action@5cd11c3a4ced054e52bdec65044f009077786093

  # aquasecurity/trivy-action@0.24.0
  - uses: aquasecurity/trivy-action@6e7b7d1fd3e4fef0c5fa8cce1229c54b2c9a30c8
```

Pour trouver les SHA réels, rendez-vous sur la page
"Releases" du dépôt GitHub de chaque action. Le SHA du
commit est visible dans l'URL du tag ou via
`git ls-remote`. Les SHA utilisés ci-dessus sont des
exemples : vérifiez toujours les SHA réels avant de les
utiliser en production.

### Gestion sécurisée des secrets

Comment vos secrets sont-ils consommés dans vos workflows ?
Si la réponse implique un `echo` ou une interpolation
directe dans une commande `run`, vous avez un problème de
sécurité.

GitHub masque automatiquement les secrets dans les logs
(ils apparaissent comme `***`), mais cette protection a des
limites. Si un secret est encodé en base64, découpé en
morceaux, ou utilisé dans une URL, le masquage peut
échouer. La règle d'or est de ne jamais manipuler un
secret dans un contexte où il pourrait fuiter.

La bonne pratique est de passer les secrets via des
variables d'environnement au niveau du step, jamais en
les interpolant directement dans les commandes :

```yaml
steps:
  # MAUVAIS : interpolation directe
  - name: Mauvaise pratique
    run: |
      curl -H "Authorization: token ${{
        secrets.API_KEY
      }}" https://api.example.com

  # BON : variable d'environnement
  - name: Bonne pratique
    env:
      API_KEY: ${{ secrets.API_KEY }}
    run: |
      curl -H "Authorization: token $API_KEY" \
        https://api.example.com
```

La différence est subtile mais importante. Dans le premier
cas, le secret est injecté directement dans la commande par
le moteur de templates de GitHub Actions, avant que le shell
ne l'exécute. Si la commande est loguée, le secret apparaît
en clair dans les traces du runner (même si GitHub tente de
le masquer dans l'interface). Dans le second cas, le secret
est transmis via l'environnement du processus, sans jamais
apparaître dans la ligne de commande elle-même.

Autre bonne pratique : préférez les secrets d'environnement
aux secrets de dépôt quand c'est possible. Les secrets
d'environnement sont scopés à un environnement spécifique
(staging, production) et ne sont accessibles que par les
jobs qui déclarent cet environnement. Cela réduit la surface
d'exposition.

```yaml
jobs:
  deploy-staging:
    environment: staging
    # Accède aux secrets de l'environnement staging
    steps:
      - env:
          DB_PASSWORD: >-
            ${{ secrets.DB_PASSWORD }}
          # Ce DB_PASSWORD est différent de celui
          # de production
        run: ./deploy.sh

  deploy-production:
    environment: production
    # Accède aux secrets de l'environnement production
    steps:
      - env:
          DB_PASSWORD: >-
            ${{ secrets.DB_PASSWORD }}
        run: ./deploy.sh
```

## Exercice final

Vous devez auditer le workflow suivant et corriger toutes
les failles de sécurité que vous identifiez. Le workflow
est fonctionnel mais présente au moins cinq problèmes de
sécurité.

```yaml
name: Deploy

on:
  push:

permissions: write-all

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: some-org/build-tool@main
      - run: |
          echo "Token: ${{ secrets.DEPLOY_TOKEN }}"
          docker build -t app .
          docker login ghcr.io -u user \
            -p ${{ secrets.GHCR_PASSWORD }}
          docker push ghcr.io/org/app:latest

  deploy:
    needs: build
    runs-on: self-hosted
    steps:
      - run: |
          export TOKEN=${{ secrets.DEPLOY_TOKEN }}
          ssh deploy@server "docker pull && up"
```

Identifiez chaque problème, expliquez le risque, et
proposez une version corrigée.

### Correction exercice final {collapsible="true"}

Les cinq problèmes de sécurité identifiés sont les suivants.

**Problème 1 : `permissions: write-all`**

Le workflow accorde toutes les permissions en écriture à
tous les jobs. Si l'action tierce `some-org/build-tool` est
compromise, elle a accès en écriture à tout le dépôt, aux
packages, aux issues, etc.

**Problème 2 : action épinglée sur `@main`**

L'action `some-org/build-tool@main` pointe vers la branche
`main` du dépôt, pas vers un tag ou un SHA. Le code de cette
action peut changer à tout moment sans préavis. Un mainteneur
malveillant (ou un compte compromis) peut injecter du code
qui exfiltre vos secrets.

**Problème 3 : `echo` d'un secret**

La ligne `echo "Token: ${{ secrets.DEPLOY_TOKEN }}"` affiche
le secret dans les logs. Même si GitHub le masque dans
l'interface web, il reste visible dans les logs bruts du
runner et potentiellement dans les artefacts.

**Problème 4 : secret en argument de ligne de commande**

La commande `docker login -p ${{ secrets.GHCR_PASSWORD }}`
passe le mot de passe en argument. Il est visible dans
`/proc` et dans l'historique des commandes du runner.

**Problème 5 : `self-hosted` sans labels qualifiants**

Le job `deploy` utilise `runs-on: self-hosted` sans labels
supplémentaires. N'importe quel runner auto-hébergé de
l'organisation peut prendre ce job, y compris des runners
qui ne sont pas destinés au déploiement.

**Problème 6 (bonus) : pas de filtres de déclenchement**

Le workflow se déclenche sur tout `push` de toute branche,
ce qui signifie que n'importe quel développeur peut déclencher
un déploiement en poussant sur n'importe quelle branche.

Voici le workflow corrigé :

```yaml
name: Deploy

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    name: Build et push de l'image
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    steps:
      # actions/checkout@v6.1.6
      - uses: actions/checkout@a5ac7e51b41094c92402da3b24376905380afc29

      # some-org/build-tool@v2.3.1
      - uses: some-org/build-tool@abc123def456789abc123def456789abc123def4

      - name: Se connecter à GHCR
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Construire et publier l'image
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: >-
            ghcr.io/${{
              github.repository
            }}:${{ github.sha }}

  deploy:
    name: Deploiement production
    needs: build
    runs-on: [self-hosted, linux, deploy]
    timeout-minutes: 10
    environment:
      name: production
    concurrency:
      group: deploy-production
      cancel-in-progress: false
    steps:
      - name: Deployer l'application
        env:
          DEPLOY_TOKEN: >-
            ${{ secrets.DEPLOY_TOKEN }}
        run: |
          ssh deploy@server \
            "docker pull && docker compose up -d"
```

Les corrections appliquées : `permissions` minimales par
job, action tierce épinglée par SHA, suppression du `echo`
du secret, utilisation de `docker/login-action` au lieu de
`docker login` en ligne de commande, labels sur le runner
self-hosted, ajout d'un filtre de branche, secrets passés
via `env:`, et ajout de `concurrency` sur le déploiement.

## Conclusion de la partie

La sécurité des workflows n'est pas un sujet optionnel
réservé aux grandes entreprises. Chaque pipeline CI/CD est
un vecteur d'attaque potentiel : il a accès à vos secrets,
à votre code, et à vos serveurs. En appliquant le principe
du moindre privilège, en épinglant les actions par SHA, et
en gérant vos secrets avec précaution, vous réduisez
considérablement la surface d'attaque de votre chaîne de
livraison. Ces pratiques demandent un petit effort
supplémentaire à la mise en place, mais elles vous
protègent contre des incidents qui peuvent avoir des
conséquences très lourdes.
