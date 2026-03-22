# Module 6 : Runners auto-hébergés

## Introduction

Depuis le début de ce cours, tous vos workflows se sont exécutés
sur des machines fournies par GitHub : les **runners hébergés**
(GitHub-hosted runners). Vous lancez un job, GitHub démarre une
machine virtuelle Ubuntu, macOS ou Windows, exécute vos steps,
puis détruit la machine. Simple, pratique, sans effort de
maintenance.

Mais posez-vous cette question : que se passe-t-il quand votre
pipeline doit déployer une application sur **votre propre
serveur** ? Un runner GitHub n'a aucun accès à votre réseau
interne. Il ne peut pas faire un `docker compose up` sur votre
machine de production. Il ne connaît pas votre infrastructure.

C'est exactement comme un livreur de colis. Un service de
livraison classique (le runner GitHub) dépose votre colis dans un
point relais accessible à tous. Mais si vous habitez dans une
résidence fermée avec un code d'accès, le livreur standard ne
peut pas entrer. Il vous faut quelqu'un **à l'intérieur** qui
réceptionne le colis et le monte chez vous. C'est le rôle du
runner auto-hébergé : un agent installé **sur votre propre
infrastructure**, qui reçoit les instructions de GitHub Actions et
les exécute localement.

Dans le monde professionnel, les runners auto-hébergés sont
incontournables dès que vous travaillez avec des environnements de
staging ou de production privés. Ils permettent de garder le
confort de GitHub Actions pour l'orchestration tout en exécutant
les tâches sensibles (déploiement, accès base de données, tests
sur matériel spécifique) sur des machines que vous contrôlez. La
majorité des pipelines CI/CD en entreprise combinent runners
hébergés pour le build et runners auto-hébergés pour le
déploiement.

## Objectifs du module

Au terme de ce module, vous serez capable de :

1. Expliquer les cas d'usage justifiant un runner auto-hébergé
   plutôt qu'un runner GitHub
2. Installer et configurer un runner auto-hébergé sur une machine
   Linux en tant que service persistant
3. Attribuer des labels personnalisés à un runner et cibler ce
   runner depuis un workflow
4. Appliquer les règles de sécurité essentielles pour protéger un
   runner auto-hébergé
5. Configurer un runner dédié au déploiement avec Docker et Docker
   Compose
