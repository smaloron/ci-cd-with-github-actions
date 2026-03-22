# Module 2 :  Premiers pas avec GitHub Actions

## Introduction

Vous avez compris pourquoi le CI/CD existe et à quoi ressemble un
pipeline idéal. Mais entre dessiner un schéma sur un tableau blanc
et voir du code s'exécuter automatiquement sur un serveur distant,
il y a un pas à franchir. Ce module est exactement ce pas.

Pensez à votre premier jour dans une nouvelle cuisine. Avant de
préparer un repas gastronomique, vous devez comprendre comment le
four fonctionne, où se trouvent les ustensiles, et comment lire une
recette. GitHub Actions, c'est votre cuisine d'automatisation : un
environnement complet, intégré directement dans GitHub, qui attend
vos instructions pour exécuter des tâches à votre place.

L'analogie va plus loin. Dans une cuisine professionnelle, chaque
poste a un rôle précis : le chef coordonne, les commis exécutent,
les plats passent d'un poste à l'autre dans un ordre défini. GitHub
Actions fonctionne exactement de la même manière : un **workflow**
coordonne l'ensemble, les **jobs** représentent les postes de
travail, et les **steps** sont les gestes individuels de chaque
commis. Comprendre cette hiérarchie, c'est comprendre 80 % du
fonctionnement de GitHub Actions.

En entreprise, GitHub Actions s'est imposé comme l'un des outils
CI/CD les plus utilisés, en grande partie parce qu'il est
directement intégré à GitHub. Pas de serveur Jenkins à maintenir,
pas de compte CircleCI à configurer : tout vit dans votre dépôt.
Pour les équipes qui utilisent déjà GitHub pour leur code source,
c'est un choix naturel qui réduit la friction et accélère la mise
en place de l'automatisation.

Dans ce module, vous allez mettre les mains dans le moteur. Vous
allez créer votre premier workflow, comprendre chaque mot-clé du
fichier YAML qui le décrit, et apprendre à lire les logs quand
quelque chose ne se passe pas comme prévu. Car en CI/CD, savoir
diagnostiquer un échec est aussi important que savoir écrire un
pipeline qui fonctionne.

## Objectifs du module

Au terme de ce module, vous serez capable de :

1. Nommer et expliquer le rôle de chaque composant de GitHub
   Actions (workflow, event, job, step, action, runner)
2. Écrire un fichier workflow YAML minimal et le placer au bon
   endroit dans un dépôt GitHub
3. Déclencher un workflow sur un événement `push` et observer son
   exécution dans l'interface GitHub
4. Lire et interpréter les logs d'exécution pour diagnostiquer une
   erreur
5. Appliquer la démarche itérative : commencer simple, puis enrichir
   progressivement un workflow
