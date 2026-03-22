# Module 7 : Pipeline complet : du lint au déploiement

## Introduction

Vous avez appris à écrire des workflows, à maîtriser la syntaxe
YAML, à lier des workflows entre eux, à créer des actions
personnalisées et à configurer des runners auto-hébergés. Chaque
module vous a apporté une brique essentielle. Mais une brique
seule ne fait pas un mur : c'est maintenant que tout prend son
sens.

Imaginez un chef cuisinier qui maîtrise parfaitement chaque
technique : découper, saisir, assaisonner, dresser. Ces
compétences individuelles sont indispensables, mais ce qui fait
la différence en cuisine, c'est la capacité à orchestrer toutes
ces techniques dans un seul service, au bon moment, dans le bon
ordre, sans que rien ne brûle. Un plat réussi, c'est une
chorégraphie où chaque geste s'enchaîne avec le précédent.

C'est exactement ce que représente un pipeline CI/CD complet.
Chaque étape --- le lint, les tests, le build, le scan de
sécurité, le déploiement --- est une technique que vous
connaissez déjà. Le défi de ce module est de les assembler en
une chaîne fluide, robuste et automatisée, qui transforme chaque
commit poussé sur `main` en une application déployée en
production.

Dans la réalité professionnelle, c'est ce pipeline complet que
vos futurs employeurs ou clients attendent. Personne ne vous
demandera "sais-tu écrire un step ?". On vous demandera "peux-tu
mettre en place la CI/CD du projet ?". Ce module vous prépare à
répondre oui avec confiance.

Vous allez construire, de A à Z, un pipeline de production pour
une application Node.js. Le code sera analysé statiquement,
testé avec une vraie base de données, packagé dans une image
Docker, scanné pour détecter des vulnérabilités, puis déployé
automatiquement sur un serveur via Docker Compose et un runner
auto-hébergé. Ce n'est pas un exercice théorique : c'est le
pipeline que vous retrouverez, avec des variantes, dans la
quasi-totalité des projets professionnels.

## Objectifs du module

Au terme de ce module, vous serez capable de :

1. Concevoir l'architecture complète d'un pipeline CI/CD en
   identifiant chaque étape et son rôle
2. Mettre en place un job de lint et de tests automatisés avec
   des services conteneurisés (PostgreSQL)
3. Construire une image Docker et la publier sur GitHub Container
   Registry (GHCR) avec des tags pertinents
4. Intégrer un scan de sécurité Trivy dans le pipeline et
   exploiter ses résultats
5. Déployer automatiquement une application via Docker Compose
   sur un runner auto-hébergé
6. Assembler toutes ces étapes en un workflow cohérent, robuste
   et maintenable
