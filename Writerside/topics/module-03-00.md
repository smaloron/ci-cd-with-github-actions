# Module 3 : Syntaxe YAML complète des workflows

## Introduction

Vous savez désormais créer un workflow minimal et
l'observer s'exécuter dans l'onglet Actions de GitHub.
Mais un `echo "Hello"` déclenché sur chaque `push`
ne suffira pas à construire un pipeline de production.
Pour cela, il faut maîtriser le langage dans lequel
on décrit ces pipelines : le YAML des workflows
GitHub Actions.

Pourquoi consacrer un module entier à la syntaxe ?
Parce que dans la pratique, la majorité des erreurs
de CI/CD ne viennent pas d'un bug applicatif,
mais d'une mauvaise configuration du workflow lui-même.
Un déclencheur trop large qui gaspille des minutes
de build, un job qui ne reçoit pas les bonnes
permissions, un secret mal injecté qui fait échouer
silencieusement le déploiement : tous ces problèmes
se règlent en comprenant précisément ce que chaque
mot-clé YAML signifie et comment il interagit avec
les autres.

Prenons une analogie. Imaginez que vous êtes
chef d'orchestre. Chaque musicien (un job) sait jouer
de son instrument (ses steps), mais c'est la partition
(le fichier workflow) qui détermine quand chacun entre
en scène, à quel tempo, et dans quel ordre. Si la
partition est mal écrite, même d'excellents musiciens
produiront de la cacophonie. Le YAML de GitHub Actions
est votre partition : il orchestre précisément qui fait
quoi, quand, et sous quelles conditions.

Dans le monde professionnel, les équipes qui
maîtrisent cette syntaxe gagnent un avantage
considérable. Elles construisent des pipelines
fiables, performants et maintenables. Elles savent
déboguer un workflow en lisant ses logs plutôt qu'en
tâtonnant. Elles évitent les pièges classiques qui
font perdre des heures à leurs collègues moins
expérimentés.

Ce module est le plus dense du cours. Prenez le temps
de pratiquer chaque notion avant de passer à la
suivante. À la fin, vous aurez une vision complète
de tout ce que le YAML GitHub Actions permet
d'exprimer.

## Objectifs du module

Au terme de ce module, vous serez capable de :

1. Configurer des déclencheurs précis et adaptés
   à chaque situation (push filtré, PR, cron,
   déclenchement manuel, inter-workflows)
2. Structurer des jobs avec des dépendances,
   des matrices de build et des conditions
   d'exécution
3. Écrire des steps qui utilisent des actions
   de la Marketplace, des commandes shell et
   des conditions
4. Manipuler les variables d'environnement,
   les secrets et les contextes GitHub Actions
   pour faire circuler l'information dans
   un workflow
5. Mettre en place le cache des dépendances
   et le partage d'artefacts entre jobs
6. Appliquer les bonnes pratiques de sécurité
   et de performance sur vos workflows
