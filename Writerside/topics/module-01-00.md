# Module 1 : Comprendre le CI/CD et sa philosophie

## Introduction

Imaginez une équipe de cinq développeurs travaillant sur la même
application web. Chacun code de son côté pendant deux semaines,
puis arrive le jour fatidique : il faut fusionner tout le travail.
Les conflits s'accumulent, des fonctionnalités se cassent
mutuellement, et personne ne sait exactement quelle version
fonctionne. Le chef de projet demande une démonstration au client
dans deux jours. La panique s'installe.

Ce scénario catastrophe porte un nom dans l'industrie : le
**merge hell**, ou "enfer de la fusion". Il a été pendant des
décennies le quotidien de milliers d'équipes de développement.
C'est précisément pour résoudre ce problème que les pratiques
de CI/CD — Intégration Continue et Livraison/Déploiement
Continu — ont émergé.

Le CI/CD repose sur une idée simple, mais puissante : plutôt que
d'attendre la fin d'un cycle pour tout assembler, on intègre et
on valide le code **en permanence**, à chaque modification. Chaque
commit déclenche automatiquement une série de vérifications :
le code compile-t-il ? Les tests passent-ils ? L'application
se construit-elle correctement ? Peut-on la déployer ?

Pensez au CI/CD comme à une chaîne de montage automobile. Dans
une usine, chaque poste de travail vérifie la pièce qu'il reçoit
avant d'ajouter la sienne. Si un défaut est détecté au poste 3,
on arrête immédiatement plutôt que de découvrir le problème
une fois la voiture entièrement assemblée. Le coût de correction
est incomparablement plus faible quand on détecte le défaut tôt.

En contexte professionnel, la maîtrise du CI/CD n'est plus
optionnelle. Les entreprises attendent des développeurs qu'ils
sachent non seulement écrire du code, mais aussi automatiser
sa validation et son déploiement. Le titre de Concepteur
Développeur d'Applications exige cette compétence : vous devez
être capable de mettre en place un pipeline qui garantit la
qualité du code livré. Ce module pose les fondations
conceptuelles sur lesquelles vous construirez ensuite vos
pipelines avec GitHub Actions.

## Objectifs du module

Au terme de ce module, vous serez capable de :

1. Expliquer la différence entre intégration continue, livraison
   continue et déploiement continu, et justifier l'intérêt de
   chaque pratique
2. Décrire les étapes classiques d'un pipeline CI/CD et leur
   ordre logique
3. Comparer les principaux outils CI/CD du marché et positionner
   GitHub Actions parmi eux
4. Concevoir sur papier un pipeline CI/CD adapté à un projet web
   donné, en justifiant chaque étape
