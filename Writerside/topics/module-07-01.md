# Vue d'ensemble du pipeline cible

## Introduction

Avant de poser la première ligne de YAML, il faut savoir où l'on
va. Vous n'iriez pas construire une maison sans plan
d'architecte : les fondations, les murs porteurs, la toiture,
chaque élément a un ordre logique. Inverser deux étapes, c'est
risquer l'effondrement.

Un pipeline CI/CD, c'est la même chose. Chaque étape existe pour
une raison précise, et leur enchaînement obéit à une logique de
coût et de vitesse : on veut détecter les problèmes le plus tôt
possible, au moindre coût. Cette partie vous donne la vision
d'ensemble avant de plonger dans l'implémentation.

## L'architecture en cinq étapes

Comment décide-t-on de l'ordre des étapes dans un pipeline ?
Pensez à un contrôle qualité dans une usine automobile. On ne
peint pas une carrosserie avant de vérifier que la tôle n'est pas
déformée. On ne monte pas le moteur avant d'avoir vérifié que
chaque pièce est conforme. Chaque contrôle filtre les défauts
avant qu'ils ne se propagent en aval, là où ils coûteraient plus
cher à corriger.

En CI/CD, le principe fondamental est le **fail fast** : les
vérifications les plus rapides et les moins coûteuses passent en
premier. Si le code ne respecte même pas les conventions de style,
inutile de lancer une suite de tests qui prendra cinq minutes.
Si les tests échouent, inutile de construire une image Docker.
Chaque étape agit comme un filtre : seul le code qui passe tous
les contrôles précédents avance vers l'étape suivante.

Voici le pipeline que vous allez construire dans ce module :

```mermaid
flowchart TD
    A[Lint] -->|Succès| B[Tests]
    B -->|Succès| C[Build + Push GHCR]
    C -->|Succès| D[Scan Trivy]
    D -->|Succès| E[Déploiement]

    A -->|Échec| F[Pipeline stoppé]
    B -->|Échec| F
    C -->|Échec| F
    D -->|Vulnérabilité critique| F
```

Chaque boîte correspond à un **job** dans le workflow GitHub
Actions. La flèche entre deux boîtes représente une relation
`needs` : le job suivant ne démarre que si le précédent a réussi.

Détaillons le rôle de chaque étape :

| Étape        | Rôle                                                | Durée type | Coût si ignorée                 |
|--------------|-----------------------------------------------------|------------|---------------------------------|
| Lint         | Vérifier le style et détecter les erreurs statiques | 15-30 s    | Accumulation de dette technique |
| Tests        | Valider le comportement fonctionnel                 | 1-5 min    | Bugs en production              |
| Build + Push | Construire l'image Docker et la publier             | 1-3 min    | Pas d'artefact déployable       |
| Scan Trivy   | Détecter les vulnérabilités de sécurité             | 30-90 s    | Failles en production           |
| Déploiement  | Mettre à jour l'application en production           | 30-60 s    | Pas de livraison                |

#### L'artefact immuable

Un concept central de ce pipeline est celui de l'**artefact
immuable**. L'image Docker construite à l'étape 3 est identifiée
par un digest unique (un hash SHA256). C'est exactement cette
image --- pas une reconstruction --- qui est scannée par Trivy,
puis déployée en production. On ne reconstruit jamais entre deux
étapes. Cela garantit que ce qui a été testé et validé est
précisément ce qui tourne en production.

```mermaid
flowchart LR
    B[Build] -->|"sha256:a1b2c3..."| S[Scan]
    S -->|"sha256:a1b2c3..."| D[Deploy]

    B2[Build] -->|"sha256:x9y8z7..."| S2[Scan]
    S2 -->|Rebuild ?| D2[Deploy]

    style B fill:#c8e6c9
    style S fill:#c8e6c9
    style D fill:#c8e6c9
    style B2 fill:#ffcdd2
    style S2 fill:#ffcdd2
    style D2 fill:#ffcdd2
```

La ligne du haut illustre la bonne pratique : le même digest
traverse tout le pipeline. La ligne du bas montre l'anti-pattern :
reconstruire entre les étapes introduit un risque de divergence.

### Stratégie de déclenchement

Le pipeline ne se comporte pas de la même façon selon l'événement
déclencheur. C'est une décision architecturale importante :

| Événement       | Étapes exécutées                     | Raison                                |
|-----------------|--------------------------------------|---------------------------------------|
| Pull Request    | Lint + Tests                         | Valider avant la review, sans publier |
| Push sur `main` | Lint + Tests + Build + Scan + Deploy | Pipeline complet vers la production   |

Pourquoi ne pas tout exécuter sur les `pull requests` ? Parce que
publier une image Docker et déployer en production n'a aucun sens
tant que le code n'est pas mergé. De plus, cela consomme des
minutes de CI inutilement et pourrait écraser l'environnement de
production avec du code non validé.

Cette distinction se traduit par une condition `if` sur les jobs
de build, scan et déploiement :

```yaml
if: >-
  github.event_name == 'push'
  && github.ref == 'refs/heads/main'
```

#### Exemple pratique {id="exemple-pratique-declencheurs"}

Voici la section `on` du workflow, avec un filtrage précis des
déclencheurs :

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - 'LICENSE'
  pull_request:
    branches: [main]
    paths-ignore:
      - 'docs/**'
      - '*.md'
      - 'LICENSE'

permissions:
  contents: read
```

Remarquez le `paths-ignore` : modifier la documentation ou le
README ne déclenche pas le pipeline. C'est une économie simple
mais efficace de minutes de CI.

Le bloc `permissions` au niveau du workflow applique le principe
du moindre privilège. Chaque job pourra demander des permissions
supplémentaires si nécessaire, mais le workflow entier démarre
avec le strict minimum.

### Exercice 1

Vous travaillez sur un projet qui contient un dossier `frontend/`
et un dossier `backend/`. Vous souhaitez que le pipeline ne se
déclenche que lorsque le code du backend est modifié (pas le
frontend, pas la documentation). Écrivez la section `on` du
workflow correspondante, en gérant les événements `push` sur
`main` et `pull_request` vers `main`.

#### Correction exercice 1 {collapsible="true"}

La clé est d'utiliser `paths` (et non `paths-ignore`) pour cibler
uniquement les fichiers du backend :

```yaml
on:
  push:
    branches: [main]
    paths:
      - 'backend/**'
  pull_request:
    branches: [main]
    paths:
      - 'backend/**'
```

En utilisant `paths` avec un pattern inclusif, seules les
modifications dans le dossier `backend/` déclenchent le workflow.
C'est plus sûr que `paths-ignore` dans ce cas, car vous n'avez
pas besoin de lister tous les dossiers à exclure.

**Point d'attention** : si vos fichiers de configuration
(`.eslintrc`, `package.json`, `Dockerfile`) sont à la racine et
concernent le backend, pensez à les ajouter :

```yaml
paths:
  - 'backend/**'
  - 'Dockerfile'
  - 'package.json'
  - 'package-lock.json'
```

## Le flux de données entre les jobs

Les cinq jobs de notre pipeline ne sont pas isolés : ils doivent
se transmettre des informations. Le job de build doit communiquer
le tag et le digest de l'image au job de scan et au job de
déploiement.

```mermaid
flowchart TD
    A[Lint] -->|needs| B[Tests]
    B -->|needs| C[Build + Push]
    C -->|needs + outputs| D[Scan Trivy]
    C -->|needs + outputs| E[Déploiement]
    D -->|needs| E

    C -. "image_tag" .-> D
    C -. "image_digest" .-> D
    C -. "image_tag" .-> E
```

Le mécanisme utilisé est celui des **outputs de job**, que vous
avez découvert dans les modules précédents. Le job `build`
expose deux outputs : `image_tag` (le tag lisible de l'image) et
`image_digest` (le hash SHA256 unique). Les jobs suivants y
accèdent via `needs.build.outputs.image_tag`.

## Exercice final

Vous êtes chargé de concevoir le pipeline CI/CD d'une application
composée de deux microservices : une API REST (Node.js) et un
worker de traitement asynchrone (Python). Chaque microservice a
son propre `Dockerfile`. Les deux sont déployés ensemble via un
fichier `docker-compose.yml`.

Dessinez sur papier (ou en Mermaid) le pipeline complet en
répondant à ces questions :

1. Combien de jobs prévoyez-vous ? Lesquels ?
2. Quels jobs peuvent s'exécuter en parallèle ?
3. Quelles données doivent circuler entre les jobs ?
4. Quelles conditions déterminent si un job s'exécute ou non ?
5. Quel est l'événement déclencheur et quels filtres appliquez-vous ?

### Correction exercice final {collapsible="true"}

Voici une architecture possible :

```mermaid
flowchart TD
    LA[Lint API] --> TA[Tests API]
    LW[Lint Worker] --> TW[Tests Worker]

    TA --> BA[Build API]
    TW --> BW[Build Worker]

    BA --> SA[Scan API]
    BW --> SW[Scan Worker]

    SA --> D[Déploiement]
    SW --> D
```

**1. Jobs prévus (8 jobs)** : Lint API, Lint Worker, Tests API,
Tests Worker, Build API, Build Worker, Scan API, Scan Worker,
Déploiement.

**2. Parallélisme** : les deux chaînes (API et Worker) sont
totalement indépendantes jusqu'au déploiement. Lint API et Lint
Worker tournent en parallèle, de même pour les tests, les builds
et les scans. Seul le déploiement attend que les deux chaînes
aient réussi.

**3. Données entre jobs** : chaque job de build expose
`image_tag` et `image_digest`. Le scan utilise le digest pour
scanner la bonne image. Le déploiement utilise les tags des deux
images pour le `docker compose pull`.

**4. Conditions** : les jobs de build, scan et déploiement ne
s'exécutent que sur un push vers `main`. Sur une pull request,
seuls les jobs de lint et de tests tournent.

**5. Déclencheurs** :

```yaml
on:
  push:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']
  pull_request:
    branches: [main]
    paths-ignore: ['docs/**', '*.md']
```

On pourrait aller plus loin avec des filtres `paths` par
microservice, mais cela complexifie la configuration. Dans un
premier temps, un pipeline unique pour les deux services reste
plus simple à maintenir.

## Conclusion de la partie

Dans cette partie, vous avez pris du recul pour comprendre
l'architecture globale du pipeline avant de coder. Vous
connaissez désormais les cinq étapes, leur ordre logique fondé
sur le principe du fail fast, la notion d'artefact immuable, et
la stratégie de déclenchement différenciée entre pull requests et
pushs. Ces décisions architecturales guideront toute
l'implémentation dans les parties suivantes.
