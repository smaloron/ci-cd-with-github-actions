# Bonnes pratiques avancées et retours d'expérience

## Introduction

Vous avez construit un pipeline CI/CD complet au module
précédent : lint, tests, build, scan de sécurité, déploiement.
Votre code est automatiquement validé, conteneurisé et déployé
à chaque merge sur `main`. Félicitations, c'est une vraie
réussite technique.

Mais posez-vous cette question : que se passe-t-il dans six
mois ? Un nouveau développeur rejoint l'équipe. Il ouvre le
fichier de workflow, découvre 400 lignes de YAML sans
commentaire, des secrets éparpillés, des actions épinglées
sur `@latest`, et un job de déploiement sans timeout qui a
déjà bloqué un runner pendant six heures la semaine dernière.
Il n'ose toucher à rien. Le pipeline, censé être un filet de
sécurité, est devenu une boîte noire que personne ne veut
maintenir.

C'est un scénario bien plus courant qu'on ne le pense. La
majorité des pipelines CI/CD ne meurent pas d'un défaut
technique : ils meurent d'un manque de rigueur dans leur
conception et leur maintenance. Un pipeline qui fonctionne
n'est pas forcément un bon pipeline. Un bon pipeline est
lisible, performant, sécurisé, et résilient face aux échecs.

Pensez à la différence entre une cuisine où l'on peut préparer
un repas et une cuisine professionnelle. Dans les deux cas, on
produit des plats. Mais la cuisine professionnelle est
organisée en postes, chaque ustensile a sa place, les
procédures d'hygiène sont affichées, et il existe un protocole
quand quelque chose tourne mal. Ce n'est pas du perfectionnisme
: c'est ce qui permet de servir 200 couverts chaque soir sans
incident.

Ce module va vous apprendre à transformer vos pipelines
fonctionnels en pipelines professionnels. Vous allez découvrir
comment organiser vos workflows pour qu'ils restent
maintenables dans la durée, comment optimiser leurs
performances pour maîtriser les coûts, comment appliquer les
principes de sécurité du moindre privilège, et comment
anticiper et gérer les échecs de manière élégante. Vous
apprendrez également à reconnaître les anti-patterns les plus
répandus pour les éviter dans vos projets.

En entreprise, la qualité d'un pipeline CI/CD est souvent le
reflet de la maturité technique d'une équipe. Lors d'un
entretien ou d'une revue de code, la façon dont vous
structurez et sécurisez vos workflows en dit long sur votre
rigueur professionnelle. Ce module vous donnera les clés pour
atteindre ce niveau d'exigence.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Organiser vos workflows GitHub Actions selon le principe
  de responsabilité unique pour garantir leur maintenabilité
- Optimiser les performances de vos pipelines en exploitant
  le cache, le filtrage des déclencheurs et la parallélisation
- Appliquer les bonnes pratiques de sécurité (moindre
  privilège, épinglage par SHA, gestion des secrets)
- Mettre en place une stratégie de gestion des échecs avec
  notifications, rollback et résumés de jobs
- Identifier et corriger les anti-patterns les plus courants
  dans les pipelines CI/CD
- Conduire une revue de pipeline en appliquant une grille
  de bonnes pratiques
