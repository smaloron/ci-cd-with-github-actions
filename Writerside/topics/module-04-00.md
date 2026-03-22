# Module 4 : Lier des workflows et partager des données

## Introduction

Dans les modules précédents, vous avez appris à écrire des workflows
GitHub Actions complets : déclencheurs, jobs, steps, variables,
secrets. Chaque workflow fonctionnait de manière autonome, comme une
machine indépendante. Mais dans la réalité d'un projet professionnel,
un seul workflow ne suffit presque jamais.

Prenons un exemple concret. Votre équipe maintient une application
web. Le pipeline CI/CD complet comprend le linting, les tests
unitaires, les tests d'intégration, le build de l'image Docker, le
scan de sécurité et le déploiement. Si vous mettez tout cela dans
un unique fichier YAML de 400 lignes, vous obtenez un monstre
illisible que personne n'ose toucher. Pire : si une autre équipe
veut réutiliser votre étape de build, elle doit copier-coller
le code, ce qui crée de la duplication et des divergences
inévitables.

C'est exactement le même problème qu'en développement logiciel :
quand une fonction fait 400 lignes, on la découpe en fonctions
plus petites et réutilisables. Les workflows GitHub Actions
fonctionnent de la même manière.

Imaginez une chaîne de restaurants. Chaque restaurant a sa cuisine,
mais les recettes viennent d'un livre centralisé. Si le chef
exécutif modifie une recette, tous les restaurants l'appliquent.
En plus, chaque restaurant transmet ses chiffres de vente au siège,
qui les agrège et décide des approvisionnements. Il y a à la fois
de la réutilisation (les recettes) et de la communication (les
chiffres).

Dans GitHub Actions, vous disposez de trois mécanismes principaux
pour lier vos workflows : `workflow_call` pour créer des workflows
réutilisables (les recettes), `workflow_run` pour chaîner des
workflows indépendants (la transmission des chiffres), et
`repository_dispatch` pour déclencher des workflows depuis
l'extérieur (un fournisseur qui signale une livraison). À cela
s'ajoutent les mécanismes de partage de données : outputs, artefacts,
cache, variables d'environnement.

En contexte professionnel, la capacité à architecturer un ensemble
de workflows cohérent est ce qui distingue un pipeline artisanal
d'un pipeline industriel. Les équipes DevOps passent une part
significative de leur temps à organiser, découper et relier leurs
pipelines. C'est une compétence recherchée et valorisée.

## Objectifs du module

Au terme de ce module vous serez capable de :

1. Créer un workflow réutilisable avec des inputs, des secrets et
   des outputs, puis l'appeler depuis un autre workflow
2. Chaîner deux workflows indépendants avec `workflow_run` en
   réagissant au résultat du premier
3. Déclencher un workflow depuis l'extérieur via l'API
   `repository_dispatch`
4. Choisir le bon mécanisme de partage de données selon le contexte
   (outputs, artefacts, cache)
5. Refactoriser un workflow monolithique en plusieurs workflows
   liés et maintenables
