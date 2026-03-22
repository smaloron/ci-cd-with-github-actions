# TP : Concevoir le pipeline CI/CD d'un projet web

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe de développement de **TaskFlow**,
une application web de gestion de projets collaboratifs. L'équipe
de six développeurs travaille sur un dépôt GitHub et n'a, pour
l'instant, aucun pipeline CI/CD en place. Les mises en production
se font manuellement le vendredi soir, et les deux dernières ont
causé des incidents en production.

Le CTO vous confie une mission : concevoir le pipeline CI/CD de
l'application, en le documentant suffisamment pour que l'équipe
puisse l'implémenter dans les sprints suivants. Vous ne coderez
pas de YAML dans ce TP : vous concevrez, documenterez et
présenterez votre pipeline.

L'application TaskFlow est composée de :

- **Frontend** : React 18 avec TypeScript, bundlé avec Vite
- **Backend** : Node.js 20 avec Express et TypeScript
- **Base de données** : PostgreSQL 16
- **Cache** : Redis 7
- **Recherche** : Elasticsearch 8
- **Conteneurisation** : Dockerfile pour le frontend et le backend,
  `docker-compose.yml` pour l'ensemble

### Objectifs du TP

1. Identifier toutes les étapes de validation nécessaires pour
   le projet TaskFlow
2. Organiser ces étapes en respectant le principe du fail fast
3. Distinguer les étapes exécutées sur PR de celles exécutées
   sur `main`
4. Concevoir un schéma de pipeline clair et documenté
5. Anticiper les besoins en infrastructure (runners, services)

### Durée estimée

2 heures

### Prérequis techniques

- Compréhension des concepts CI/CD (Module 1, parties 1 à 4)
- Connaissances de base en développement web (frontend, backend,
  base de données)
- Notions de Docker (Dockerfile, docker compose)
- Un outil de dessin de diagrammes (papier, draw.io, Mermaid,
  ou tout autre outil de votre choix)

## Étape 1 : Inventaire des besoins de validation

### 1.1 Lister les vérifications nécessaires

Pour chaque composant de l'application (frontend, backend),
listez toutes les vérifications que vous jugez nécessaires
avant une mise en production. Pensez à :

- La qualité du code (conventions, formatage)
- La correction fonctionnelle (tests)
- La sécurité (vulnérabilités)
- La construction de l'artefact (build)
- La validation en environnement réel (déploiement)

Organisez votre liste en distinguant clairement les
vérifications du frontend et celles du backend.

### 1.2 Prioriser les vérifications

Pour chaque vérification identifiée, estimez :

- Sa durée d'exécution approximative
- Sa probabilité d'échouer (haute, moyenne, basse)
- Les services externes dont elle a besoin (PostgreSQL,
  Redis, Elasticsearch)

Classez vos vérifications de la plus rapide à la plus lente.

## Étape 2 : Conception du pipeline CI

### 2.1 Pipeline pour les pull requests

Concevez le pipeline qui s'exécutera à chaque pull request.
Ce pipeline doit valider que le code proposé est correct
sans effectuer de déploiement.

Dessinez un diagramme montrant :

- Chaque job avec son nom explicite
- Les dépendances entre jobs (flèches)
- Les jobs parallèles (sur la même ligne verticale)
- Les services nécessaires pour chaque job
- La durée estimée totale du pipeline

### 2.2 Identifier les optimisations

Examinez votre pipeline et identifiez :

- Les étapes qui peuvent tourner en parallèle
- Les données qui peuvent être mises en cache (dépendances
  npm, images de base Docker)
- Les étapes qui ne doivent pas tourner si certains fichiers
  n'ont pas changé (par exemple, ne pas relancer les tests
  frontend si seul le backend a été modifié)

## Étape 3 : Conception du pipeline CD

### 3.1 Pipeline pour les merges sur main

Concevez le pipeline complet qui s'exécutera lors d'un merge
sur la branche `main`. Ce pipeline inclut la CI (lint, tests)
et le CD (build, scan, déploiement).

Votre diagramme doit montrer :

- Toutes les étapes de la CI (reprises du pipeline PR)
- L'étape de build des images Docker (frontend et backend)
- L'étape de scan de sécurité
- L'étape de déploiement sur staging
- L'étape de déploiement en production
- Les points de décision (conditions pour passer à l'étape
  suivante)

### 3.2 Définir la stratégie de déploiement

Répondez aux questions suivantes pour documenter votre
stratégie :

- Les images Docker seront-elles taguées avec le SHA du
  commit, le numéro de version, ou les deux ?
- Le déploiement en production nécessite-t-il une approbation
  manuelle ?
- Que se passe-t-il si le health check échoue après le
  déploiement ?
- Comment gérez-vous les déploiements simultanés (deux
  merges rapprochés sur `main`) ?

## Étape 4 : Documentation et présentation

### 4.1 Rédiger la documentation du pipeline

Produisez un document synthétique (1 à 2 pages) qui contient :

- Le diagramme du pipeline complet (CI + CD)
- Un tableau récapitulatif de chaque étape (nom, durée,
  déclencheur, critère de succès, runner)
- La liste des secrets et variables d'environnement
  nécessaires
- Les pré-requis d'infrastructure (runner auto-hébergé,
  accès réseau, outils installés)

### 4.2 Préparer la présentation

Préparez une présentation orale de 5 minutes destinée au
CTO et à l'équipe de développement. Votre présentation doit
répondre à ces questions :

- Pourquoi ce pipeline ? (problème résolu)
- Comment fonctionne-t-il ? (schéma et étapes)
- Quels sont les bénéfices attendus ?
- Quels sont les pré-requis pour l'implémenter ?

## Correction du TP {collapsible="true"}

### Étape 1 : Inventaire des besoins

**Frontend (React + TypeScript + Vite) :**

| Vérification              | Durée | Probabilité d'échec | Services |
|---------------------------|-------|---------------------|----------|
| ESLint + Prettier         | ~20s  | Haute               | Aucun    |
| TypeScript (tsc --noEmit) | ~30s  | Moyenne             | Aucun    |
| Tests unitaires (Vitest)  | ~2min | Moyenne             | Aucun    |
| Build Vite                | ~1min | Basse               | Aucun    |

**Backend (Node.js + Express + TypeScript) :**

| Vérification                | Durée | Probabilité d'échec | Services          |
|-----------------------------|-------|---------------------|-------------------|
| ESLint + Prettier           | ~20s  | Haute               | Aucun             |
| TypeScript (tsc --noEmit)   | ~30s  | Moyenne             | Aucun             |
| Tests unitaires (Jest)      | ~3min | Moyenne             | Aucun             |
| Tests intégration (Jest)    | ~8min | Moyenne             | PostgreSQL, Redis |
| Tests intégration recherche | ~5min | Basse               | Elasticsearch     |

**Transversal :**

| Vérification        | Durée | Services             |
|---------------------|-------|----------------------|
| Build images Docker | ~5min | Aucun                |
| Scan Trivy          | ~3min | Aucun                |
| Deploy staging      | ~3min | Runner auto-hébergé  |
| Tests de fumée      | ~2min | Application déployée |
| Deploy production   | ~3min | Runner auto-hébergé  |

### Étape 2 : Pipeline CI (pull requests)

```mermaid
flowchart TD
  A["PR ouverte / mise à jour"] --> B["Lint + TypeCheck
  frontend
  ~50s"]
  A --> C["Lint + TypeCheck
  backend
  ~50s"]

  B --> D["Tests unitaires
  frontend (Vitest)
  ~2min"]
  C --> E["Tests unitaires
  backend (Jest)
  ~3min"]

  E --> F["Tests intégration
  backend
  PostgreSQL + Redis
  ~8min"]

  E --> G["Tests intégration
  recherche
  Elasticsearch
  ~5min"]

  style A fill:#e1f5fe
```

**Optimisations identifiées :**

- Lint frontend et backend en parallèle
- Tests frontend et backend unitaires en parallèle
- Cache npm (`node_modules`) basé sur le hash de
  `package-lock.json`
- Filtrage par `paths` : si seuls des fichiers dans
  `frontend/` changent, ne pas lancer les tests backend
  (et inversement)

**Durée totale estimée :**

- Chemin critique (le plus long) : lint backend (50s) +
  tests unitaires (3min) + tests intégration (8min) =
  environ 12 minutes
- Sans parallélisation, ce serait environ 20 minutes

### Étape 3 : Pipeline CD (merge sur main)

```mermaid
flowchart TD
  A["Merge sur main"] --> B["CI complète
  lint + tests
  (même pipeline PR)"]

  B --> C["Build image
  frontend"]
  B --> D["Build image
  backend"]

  C --> E["Scan Trivy
  frontend"]
  D --> F["Scan Trivy
  backend"]

  E --> G["Deploy staging
  docker compose up
  runner auto-hébergé"]
  F --> G

  G --> H["Tests de fumée
  curl /health
  + parcours critique"]

  H --> I{"Approbation
  manuelle"}

  I --> J["Deploy production
  docker compose up
  runner auto-hébergé"]

  J --> K["Health check
  production"]

  style A fill:#e1f5fe
  style I fill:#fff9c4
  style J fill:#c8e6c9
```

**Stratégie de déploiement :**

- **Tags des images** : SHA du commit (identifiant unique) +
  tag de branche (`main`). Ajout du tag semver (`v1.2.3`)
  lors des releases.
- **Approbation manuelle** : oui, via un environnement
  `production` avec reviewer requis. Le CTO ou un lead
  dev doit approuver.
- **Échec du health check** : le job échoue, l'équipe est
  notifiée. Le rollback est manuel (redéployer la version
  précédente via `workflow_dispatch`).
- **Déploiements simultanés** : utilisation de `concurrency`
  avec `cancel-in-progress: false` pour que le premier
  déploiement se termine avant que le suivant ne commence.

### Étape 4 : Documentation

**Tableau récapitulatif :**

| Étape                  | Durée | Déclencheur        | Critère de succès | Runner        |
|------------------------|-------|--------------------|-------------------|---------------|
| Lint frontend          | ~50s  | PR + main          | Zéro erreur       | GitHub-hosted |
| Lint backend           | ~50s  | PR + main          | Zéro erreur       | GitHub-hosted |
| Tests unit. frontend   | ~2min | PR + main          | 100% pass         | GitHub-hosted |
| Tests unit. backend    | ~3min | PR + main          | 100% pass         | GitHub-hosted |
| Tests intég. backend   | ~8min | PR + main          | 100% pass         | GitHub-hosted |
| Tests intég. recherche | ~5min | PR + main          | 100% pass         | GitHub-hosted |
| Build images           | ~5min | main               | Build OK          | GitHub-hosted |
| Scan Trivy             | ~3min | main               | 0 CRITICAL/HIGH   | GitHub-hosted |
| Deploy staging         | ~3min | main               | Compose up OK     | Self-hosted   |
| Tests de fumée         | ~2min | main               | HTTP 200          | Self-hosted   |
| Deploy production      | ~3min | main + approbation | Health OK         | Self-hosted   |

**Secrets nécessaires :**

- `GITHUB_TOKEN` (automatique) pour l'accès au registre GHCR
- Variables d'environnement de production (DATABASE_URL,
  REDIS_URL, ELASTICSEARCH_URL) dans l'environnement
  `production`
- Clés d'API externes si nécessaire (dans les secrets de
  l'environnement)

**Pré-requis d'infrastructure :**

- Un runner auto-hébergé installé sur le serveur de staging
  et/ou de production, avec Docker et Docker Compose
  installés
- Labels configurés : `self-hosted`, `linux`, `deploy`
- Accès réseau du runner vers GHCR (pour pull les images)
- Environnements `staging` et `production` configurés dans
  les paramètres du dépôt GitHub
