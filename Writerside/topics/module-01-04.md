# Penser son pipeline avant de l'écrire

## Introduction

Vous connaissez maintenant les concepts du CI/CD, les étapes
d'un pipeline et les outils disponibles. La tentation est grande
de foncer dans le code YAML. Résistez. Un pipeline mal pensé,
même parfaitement codé, restera un pipeline mal pensé.

C'est comme un architecte qui dessine les plans avant de poser
la première brique. Personne ne construit une maison en commençant
par le toit. En CI/CD, la phase de conception est tout aussi
cruciale : elle vous évitera des heures de réécriture et de
débogage. Cette partie vous apprend à réfléchir avant de coder.

## Dessiner le pipeline sur papier

Avez-vous déjà essayé de monter un meuble sans regarder la
notice ? On pense gagner du temps, et on finit par démonter
trois fois la même pièce. Concevoir un pipeline CI/CD sans
schéma préalable produit le même résultat : des allers-retours
inutiles, des étapes oubliées, et un résultat bancal.

Avant d'ouvrir votre éditeur de code, prenez une feuille de
papier (ou un outil de diagramme) et dessinez votre pipeline.
Cette étape paraît triviale, mais elle force votre cerveau à
structurer le flux complet. Vous identifierez naturellement les
dépendances entre étapes, les parallélisations possibles, et
les points de décision.

Un bon schéma de pipeline répond visuellement à ces questions :

- Quelles sont les étapes ?
- Dans quel ordre s'exécutent-elles ?
- Lesquelles peuvent tourner en parallèle ?
- Où sont les points d'arrêt (fail fast) ?
- Quelles données circulent entre les étapes ?

```mermaid
flowchart TD
  subgraph "Conception sur papier"
    A["Lister les étapes
    nécessaires"] --> B["Ordonner selon
    le fail fast"]
    B --> C["Identifier les
    parallélisations"]
    C --> D["Repérer les données
    partagées entre étapes"]
    D --> E["Dessiner le
    schéma complet"]
  end

  subgraph "Implémentation"
    E --> F["Traduire en YAML
    étape par étape"]
    F --> G["Tester chaque étape
    individuellement"]
    G --> H["Assembler et
    valider l'ensemble"]
  end
```

#### Exemple pratique {id="exemple-conception-papier"}

Prenons un projet concret : une application de gestion de
tâches avec un frontend Vue.js, un backend Python Django,
et une base PostgreSQL. Voici le raisonnement de conception :

**Étape 1 — Lister les besoins de validation :**

- Le code frontend respecte les conventions (ESLint)
- Le code backend respecte les conventions (flake8, black)
- Les tests frontend passent (Vitest)
- Les tests backend passent (pytest avec la base de données)
- L'image Docker se construit correctement
- Pas de vulnérabilité critique dans l'image
- L'application fonctionne sur staging

**Étape 2 — Ordonner selon le fail fast :**

Les linters d'abord (quelques secondes), puis les tests
unitaires (quelques minutes), puis les tests d'intégration
(plus longs, car ils nécessitent PostgreSQL), puis le build,
le scan, et enfin le déploiement.

**Étape 3 — Identifier les parallélisations :**

Le lint frontend et le lint backend sont indépendants :
ils peuvent tourner en parallèle. De même, les tests
frontend et les tests backend n'ont pas de dépendance
mutuelle.

**Étape 4 — Résultat visuel :**

```mermaid
flowchart TD
  A["Push"] --> B["Lint frontend
  ESLint"]
  A --> C["Lint backend
  flake8 + black"]
  B --> D["Tests frontend
  Vitest"]
  C --> E["Tests backend
  pytest + PostgreSQL"]
  D --> F["Build image
  Docker"]
  E --> F
  F --> G["Scan Trivy"]
  G --> H["Deploy staging"]
  H --> I["Tests de fumée"]
  I --> J["Deploy production"]

  style A fill:#e1f5fe
  style J fill:#c8e6c9
```

Ce schéma montre clairement que les chemins frontend et
backend sont parallèles jusqu'au build, ce qui réduit le
temps total du pipeline.

## Se poser les bonnes questions

Le schéma ne suffit pas. Pour chaque étape, vous devez vous
poser trois questions fondamentales qui guideront votre
implémentation.

**Quand déclencher ?** Tous les pipelines n'ont pas besoin
de tourner à chaque push. Si vous modifiez uniquement la
documentation, faut-il relancer les tests ? Probablement
pas. Si vous travaillez sur une branche de feature, faut-il
déployer en production ? Certainement pas. Définir précisément
les déclencheurs évite de gaspiller des ressources et du temps.

**Que valider ?** Chaque étape doit avoir un critère de
succès clair. "Les tests passent" est un bon critère. "Le
code a l'air correct" n'en est pas un. Pour le lint, le
critère est "zéro warning, zéro erreur". Pour le scan de
sécurité, c'est "aucune vulnérabilité critique". Ces critères
doivent être définis avant l'implémentation.

**Où déployer ?** La destination du déploiement conditionne
l'architecture du pipeline. Un déploiement sur un serveur
dédié nécessitera un runner auto-hébergé. Un déploiement sur
un service cloud (Heroku, Vercel, AWS) utilisera des actions
spécifiques. Un déploiement via Docker Compose aura des
besoins différents d'un déploiement Kubernetes.

#### Exercice 1

Pour chacun des projets suivants, répondez aux trois questions
(quand, quoi, où) :

1. Un blog personnel statique généré avec Hugo
2. Une API REST d'entreprise avec base de données
3. Une bibliothèque open source publiée sur npm

##### Correction exercice 1 {collapsible="true"}

**1. Blog statique Hugo**

- **Quand ?** Sur push sur `main` (publication) et sur PR
  (prévisualisation). Pas besoin de déclencher si seul le
  README change.
- **Que valider ?** Le site se génère sans erreurs, les liens
  internes fonctionnent (vérification de liens morts), le HTML
  est valide.
- **Où ?** Sur un hébergement statique (GitHub Pages, Netlify,
  Vercel). Pas besoin de serveur, pas de base de données.

**2. API REST d'entreprise**

- **Quand ?** Sur chaque push et chaque PR pour la CI (lint +
  tests). Le déploiement uniquement sur merge dans `main`.
- **Que valider ?** Lint du code, tests unitaires, tests
  d'intégration avec la base de données, scan de sécurité
  de l'image Docker, health check post-déploiement.
- **Où ?** Sur un serveur d'entreprise (staging puis
  production), probablement via un runner auto-hébergé
  et Docker Compose.

**3. Bibliothèque npm open source**

- **Quand ?** Sur chaque PR pour les tests. Sur création d'un
  tag (`v*`) pour la publication sur npm.
- **Que valider ?** Lint, tests sur plusieurs versions de
  Node.js (matrice), build du package, vérification que le
  package s'installe correctement.
- **Où ?** Publication sur le registre npm. Pas de déploiement
  serveur, mais une étape de publication (`npm publish`).

## Le pipeline comme documentation vivante

Un aspect souvent négligé du CI/CD est sa valeur
documentaire. Un pipeline bien écrit raconte l'histoire du
projet : quelles sont les étapes de validation, dans quel
ordre, avec quelles dépendances. Un nouveau développeur qui
rejoint l'équipe peut lire le pipeline pour comprendre le
processus de livraison sans qu'on ait besoin de lui
expliquer.

Pour que cette documentation soit utile, le pipeline doit
être lisible. Cela implique de nommer chaque étape de
façon explicite, de commenter les choix non évidents, et
de structurer le fichier de façon cohérente. Un pipeline
de 500 lignes sans commentaires ni noms explicites n'est
pas de la documentation, c'est de la dette technique.

Considérez vos fichiers de workflow comme du code à part
entière : ils méritent la même rigueur de revue, de
versioning et de documentation que votre code applicatif.

### Exercice 2

Voici deux noms de jobs dans un pipeline. Pour chacun,
proposez un meilleur nom et expliquez pourquoi :

1. `job1`
2. `build-and-test-and-lint-and-deploy`

#### Correction exercice 2 {collapsible="true"}

1. **`job1`** est un mauvais nom, car il ne donne aucune
   information sur le contenu du job. Dans les logs GitHub
   Actions, on verra "job1" sans savoir ce qu'il fait.
   Un meilleur nom dépend du contenu :
   - Si c'est un lint : `lint` ou `code-quality`
   - Si ce sont des tests : `test-unit` ou `test-integration`
   - Si c'est un build : `build-docker-image`

2. **`build-and-test-and-lint-and-deploy`** est un mauvais nom,
   car il indique que le job fait trop de choses. Un job qui
   lint, teste, build et déploie viole le principe de
   responsabilité unique. Si le lint échoue, on ne sait pas
   où regarder dans les logs. La solution : découper en
   quatre jobs séparés (`lint`, `test`, `build`, `deploy`)
   avec des dépendances explicites via `needs`.

## Les metriques DORA

Avez-vous deja eu cette conversation frustrante : 

"Notre équipe est-elle performante ?"   
"Ça depend de ce qu'on mesure..." ? 

Les métriques DORA mettent fin à ce debat en proposant quatre
indicateurs objectifs, validés par des années de recherche
scientifique.

### Origine et crédibilité

Les métriques DORA (DevOps Research and Assessment) sont issues
d'un programme de recherche lancé par Nicole Forsgren, Jez Humble
et Gene Kim. Leurs travaux, publiés dans le livre "Accelerate"
(2018), s'appuient sur l'analyse de dizaines de milliers de
réponses collectées auprès de professionnels du monde entier
entre 2014 et 2017. Ce programme, désormais intégré à Google
Cloud, continue de publier chaque année le rapport "State of
DevOps" qui actualise les seuils et les corrélations.

La force de ces métriques est double. D'une part, elles sont
validées statistiquement : les équipes qui obtiennent de bons
scores livrent effectivement plus de valeur avec moins de bugs.
D'autre part, elles sont simples à comprendre et à mesurer, ce
qui facilite leur adoption.

### Les quatre metriques en detail

```plantuml
@startuml
!theme plain
skinparam backgroundColor transparent
skinparam defaultFontSize 11
skinparam rectangleBackgroundColor #E3F2FD
skinparam rectangleBorderColor #1565C0

title Les 4 métriques DORA

rectangle "Vitesse" {
  rectangle "Fréquence de<br>déploiement<br>(Deployment Frequency)" as df
  rectangle "Délai de mise<br>en production<br>(Lead Time for Changes)" as lt
}

rectangle "Stabilité" {
  rectangle "Taux d'échec des<br>changements<br>(Change Failure Rate)" as cfr
  rectangle "Temps de<br>restauration<br>(MTTR)" as mttr
}

note bottom of df
  À quelle fréquence
  déployez-vous ?
end note

note bottom of lt
  Combien de temps entre
  le commit et la production ?
end note

note bottom of cfr
  Quel % de déploiements
  cause un incident ?
end note

note bottom of mttr
  Combien de temps pour
  restaurer le service ?
end note

@enduml
```

**Metrique 1 : Fréquence de déploiement**

Cette métrique mesure à quelle frequence votre equipe déploie du
code en production. Elle reflète la capacité de l'équipe à livrer
de la valeur de maniere incrementale.

| Niveau | Fréquence                                       |
|--------|-------------------------------------------------|
| Elite  | Plusieurs fois par jour                         |
| High   | Entre une fois par jour et une fois par semaine |
| Medium | Entre une fois par semaine et une fois par mois |
| Low    | Moins d'une fois par mois                       |

Chez CloudShop, l'équipe deploie toutes les deux semaines, ce
qui la place au niveau "Medium". L'objectif à six mois est
d'atteindre le niveau "High" avec un deploiement au moins
hebdomadaire.

**Métrique 2 : Délai de mise en production (Lead Time for Changes)**

Cette métrique mesure le temps écoulé entre le premier commit d'une
modification et son déploiement en production. Elle englobe le
temps de développement, de revue de code, de tests et de
déploiement.

| Niveau | Delai                        |
|--------|------------------------------|
| Elite  | Moins d'une heure            |
| High   | Entre un jour et une semaine |
| Medium | Entre une semaine et un mois |
| Low    | Plus d'un mois               |

Un délai court signifie que la boucle de feedback est rapide : les
développeurs voient l'impact de leur travail rapidement, les bugs
sont corrigés vite, et les nouvelles fonctionnalités atteignent
les utilisateurs sans attendre.

**Métrique 3 : Taux d'échec des changements (Change Failure Rate)**

Cette métrique mesure le pourcentage de déploiements qui causent
un incident en production nécessitant un correctif urgent, un
rollback ou un patch. Elle reflète la qualite des tests et du
processus de validation.

| Niveau | Taux d'echec |
|--------|--------------|
| Elite  | 0 - 5%       |
| High   | 5 - 10%      |
| Medium | 10 - 15%     |
| Low    | Plus de 15%  |

Un taux d'échec élevé est le symptome d'un manque de tests, d'un
environnement de staging trop different de la production, ou d'un
processus de validation insuffisant.

**Métrique 4 : Temps de restauration du service (MTTR)**

Le MTTR (Mean Time To Restore) mesure le temps nécessaire pour
restaurer le service après un incident en production. Il ne mesure
pas la fréquence des incidents (c'est le role du taux d'echec) mais
la capacité de l'équipe à reagir quand un problème survient.

| Niveau | Temps de restauration        |
|--------|------------------------------|
| Elite  | Moins d'une heure            |
| High   | Moins d'un jour              |
| Medium | Entre un jour et une semaine |
| Low    | Plus d'une semaine           |

Un MTTR court suppose trois choses : un bon monitoring (détecter
le probleme rapidement), des procédures de rollback testées
(revenir en arrière facilement) et une équipe formée à la
gestion d'incidents.

### La correlation vitesse-stabilite

L'un des résultats les plus contre-intuitifs de la recherche DORA
est que **vitesse et stabilité ne sont pas en opposition**. Les
équipes qui déploient le plus souvent sont aussi celles qui ont le
moins de bugs en production. Ce résultat s'explique par le fait
que des déploiements fréquents signifient des changements plus
petits, donc plus faciles à tester, à comprendre et à corriger en
cas de problème.

```plantuml
@startuml
!theme plain
skinparam backgroundColor transparent
skinparam defaultFontSize 11

title Correlation vitesse / stabilite (DORA)

rectangle "Équipe Elite" as elite #C8E6C9 {
  rectangle "Deploy: plusieurs fois/jour" as e1
  rectangle "Lead time: < 1 heure" as e2
  rectangle "Échec: 0-5%" as e3
  rectangle "MTTR: < 1 heure" as e4
}

rectangle "Équipe Low" as low #FFCDD2 {
  rectangle "Deploy: < 1 fois/mois" as l1
  rectangle "Lead time: > 1 mois" as l2
  rectangle "Échec: > 15%" as l3
  rectangle "MTTR: > 1 semaine" as l4
}

note right of elite
  Plus vite ET
  plus stable
end note

note right of low
  Plus lent ET
  plus fragile
end note

@enduml
```

## Exercice final

Vous êtes en charge d'un projet e-commerce composé de :

- Un frontend Next.js
- Un backend NestJS
- Une base de données PostgreSQL
- Un service Redis pour le cache
- Un service de paiement externe (Stripe)

Concevez le pipeline CI/CD complet de ce projet. Livrez :

1. Un diagramme montrant toutes les étapes, leurs
   dépendances et les parallélisations possibles
2. Pour chaque étape, les réponses aux trois questions
   (quand, quoi, où)
3. Une justification de l'ordre choisi

Bonus : identifiez les étapes qui ne s'exécutent que sur
`main` et celles qui s'exécutent aussi sur les PRs.

### Correction exercice final {collapsible="true"}

**1. Diagramme du pipeline :**

```mermaid
flowchart TD
  A["Push / PR"] --> B["Lint frontend
  ESLint + Prettier"]
  A --> C["Lint backend
  ESLint + Prettier"]

  B --> D["Tests frontend
  Jest + React Testing Library"]
  C --> E["Tests backend unitaires
  Jest"]
  E --> F["Tests backend intégration
  Jest + PostgreSQL + Redis"]

  D --> G["Build image frontend"]
  F --> G
  F --> H["Build image backend"]

  G --> I["Scan Trivy frontend"]
  H --> J["Scan Trivy backend"]

  I --> K["Deploy staging
  docker compose up"]
  J --> K

  K --> L["Tests E2E staging
  Cypress / Playwright"]
  L --> M["Deploy production
  docker compose up"]

  style A fill:#e1f5fe
  style M fill:#c8e6c9
```

**2. Réponses aux trois questions :**

| Étape                | Quand ?         | Que valider ?                      | Où ?                     |
|----------------------|-----------------|------------------------------------|--------------------------|
| Lint frontend        | Push + PR       | Zéro erreur ESLint et Prettier     | Runner GitHub            |
| Lint backend         | Push + PR       | Zéro erreur ESLint et Prettier     | Runner GitHub            |
| Tests frontend       | Push + PR       | Tous les tests passent             | Runner GitHub            |
| Tests backend unit.  | Push + PR       | Tous les tests passent             | Runner GitHub            |
| Tests backend intég. | Push + PR       | Tests OK avec PostgreSQL et Redis  | Runner GitHub (services) |
| Build images         | main uniquement | Images construites sans erreur     | Runner GitHub            |
| Scan Trivy           | main uniquement | Aucune vulnérabilité CRITICAL/HIGH | Runner GitHub            |
| Deploy staging       | main uniquement | Compose up sans erreur             | Runner auto-hébergé      |
| Tests E2E            | main uniquement | Parcours utilisateur OK            | Runner auto-hébergé      |
| Deploy production    | main uniquement | Health check OK                    | Runner auto-hébergé      |

**3. Justification :**

- Les linters en premier (fail fast, quelques secondes)
- Les tests frontend et backend en parallèle (indépendants)
- Les tests d'intégration backend après les tests unitaires
  (plus lents, nécessitent PostgreSQL et Redis)
- Le build uniquement sur `main` (pas besoin de construire
  des images pour les PRs)
- Le scan avant tout déploiement (sécurité)
- Staging avant production (validation finale)
- Les tests E2E sur staging pour valider le parcours
  Stripe en environnement sandbox

**Étapes sur PR uniquement :** lint + tests (frontend et
backend).

**Étapes sur main uniquement :** build, scan, deploy staging,
tests E2E, deploy production.

## Conclusion de la partie

Vous savez désormais qu'un bon pipeline se conçoit avant de
se coder. Dessiner le schéma sur papier, se poser les trois
questions fondamentales (quand, quoi, où), et traiter le
pipeline comme de la documentation vivante sont des pratiques
qui vous feront gagner un temps considérable. Avec ces bases
conceptuelles solides, vous êtes prêt à passer à la pratique
dans les modules suivants, en traduisant vos schémas en
fichiers YAML pour GitHub Actions.
