# Conclusion

Ce module vous a fait passer de l'autre côté du miroir.
Construire un pipeline qui fonctionne est une compétence
technique. Construire un pipeline qui reste maintenable,
performant et sécurisé dans la durée est une compétence
professionnelle. Vous avez exploré cinq dimensions
complémentaires : l'organisation des workflows par
responsabilité, l'optimisation des performances et des coûts,
la sécurité par le moindre privilège, la gestion structurée
des échecs, et la détection des anti-patterns.

Rappelons les objectifs que nous avions fixés et voyons
comment chaque partie du module y répond.

L'objectif d'organiser vos workflows selon le principe de
responsabilité unique est couvert par la partie 1, où vous
avez appris à découper un workflow monolithique en fichiers
dédiés, à nommer chaque élément avec soin, et à versionner
les workflows comme du code applicatif.

L'objectif d'optimiser les performances est couvert par la
partie 2, qui vous a montré comment exploiter le cache npm,
le cache Docker, les filtres de déclencheurs et la
parallélisation pour diviser par deux ou trois le temps et
le coût de vos pipelines.

L'objectif d'appliquer les bonnes pratiques de sécurité est
couvert par la partie 3, où vous avez appris le principe du
moindre privilège avec `permissions`, l'épinglage des actions
par SHA, et la gestion sécurisée des secrets.

L'objectif de gérer les échecs est couvert par la partie 4,
qui vous a montré comment notifier l'équipe avec `failure()`,
produire des résumés avec `GITHUB_STEP_SUMMARY`, utiliser
`continue-on-error` à bon escient, et mettre en place un
workflow de rollback.

L'objectif d'identifier les anti-patterns est couvert par la
partie 5, où vous avez passé en revue les six erreurs les
plus courantes et appris à les corriger systématiquement.

Enfin, l'objectif de conduire une revue de pipeline a été
mis en pratique dans le TP, où vous avez audité un workflow
réel et produit un rapport de recommandations structuré.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle est la bonne pratique pour déclarer
les permissions dans un workflow GitHub Actions ?

A. Déclarer `permissions: write-all` au niveau du workflow
pour simplifier la configuration

B. Ne pas déclarer de permissions et utiliser les valeurs par
défaut de GitHub

C. Déclarer `permissions: contents: read` au niveau du
workflow et surcharger par job si nécessaire

D. Déclarer toutes les permissions au niveau de chaque job
sans valeur par défaut au niveau workflow

**Question 2** : Pourquoi faut-il épingler les actions
tierces par SHA de commit plutôt que par tag ?

A. Les SHA sont plus courts et plus faciles à lire

B. Les tags peuvent être déplacés ou compromis, tandis que
les SHA sont immuables

C. GitHub impose l'utilisation des SHA depuis 2024

D. Les SHA permettent de télécharger les actions plus
rapidement

**Question 3** : Quelle fonction de statut utiliser pour
exécuter un step de notification uniquement quand un job
précédent a échoué ?

A. `if: always()`

B. `if: cancelled()`

C. `if: failure()`

D. `if: success() == false`

**Question 4** : Quel est le problème principal de l'absence
de `timeout-minutes` sur un job ?

A. Le job ne pourra pas accéder aux secrets du dépôt

B. Le job s'exécute sur un runner moins performant

C. Le job peut rester bloqué pendant 6 heures (le timeout
par défaut), gaspillant des minutes facturées

D. Le job ne pourra pas utiliser le cache GitHub Actions

**Question 5** : Comment passer un secret à une commande
shell de manière sécurisée dans GitHub Actions ?

A. L'interpoler directement dans la commande `run` :
`run: curl -H "token ${{ secrets.KEY }}"`

B. Le déclarer dans une variable d'environnement au niveau
du step via `env:` et l'utiliser via `$VARIABLE`

C. L'écrire dans un fichier avec `echo` puis le lire depuis
le fichier

D. Le passer en argument de ligne de commande via `--secret`

### Questions ouvertes

**Question 1** : Expliquez pourquoi le cache des dépendances
npm utilise `hashFiles('package-lock.json')` dans sa clé de
cache plutôt que `hashFiles('package.json')`. Quelles
seraient les conséquences d'utiliser `package.json` à la
place ?

**Question 2** : Un collègue propose de mettre
`continue-on-error: true` sur le job de tests unitaires
"pour ne pas bloquer le déploiement quand un test flaky
échoue". Expliquez pourquoi cette approche est dangereuse et
proposez une meilleure stratégie pour gérer les tests
instables.

**Question 3** : Décrivez les étapes que vous suivriez pour
effectuer un rollback de production après un déploiement
raté dans un environnement utilisant GitHub Actions, Docker
Compose et GHCR. Quelles conditions doivent être réunies en
amont pour que le rollback soit possible ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

Déclarer `permissions: contents: read` au niveau du workflow
établit un défaut restrictif pour tous les jobs. Les jobs
qui ont besoin de permissions supplémentaires les déclarent
explicitement dans leur propre bloc `permissions`. Cela
applique le principe du moindre privilège tout en restant
lisible.

#### Réponse 2 : **B**

Un tag Git est une référence mutable : le mainteneur d'une
action peut déplacer un tag vers un autre commit. Un SHA de
commit est immuable et pointe toujours vers exactement le
même code. Si un compte est compromis et qu'un tag est
déplacé vers du code malveillant, les workflows épinglés
par SHA ne sont pas affectés.

#### Réponse 3 : **C**

La fonction `failure()` retourne `true` uniquement quand au
moins un job dont dépend le job courant (via `needs:`) a
échoué. C'est la bonne fonction pour les notifications
d'erreur. `always()` s'exécute dans tous les cas (succès,
échec, annulation), ce qui n'est pas souhaitable pour une
notification d'échec.

#### Réponse 4 : **C**

Sans `timeout-minutes`, un job utilise le timeout par défaut
de GitHub Actions qui est de 6 heures (360 minutes). Un
test qui boucle, un `npm install` bloqué ou un `docker build`
qui ne répond plus consommera ces 360 minutes avant d'être
automatiquement annulé. Sur un plan payant, cela représente
un coût significatif.

#### Réponse 5 : **B**

La méthode sécurisée est de déclarer le secret dans une
variable d'environnement au niveau du step via `env:`, puis
de l'utiliser avec `$VARIABLE` dans la commande. Cela évite
que le secret apparaisse dans la ligne de commande du
processus (visible dans `/proc` ou dans l'historique) et
réduit le risque de fuite dans les logs.

### Réponses aux questions ouvertes

#### Réponse 1

Le fichier `package-lock.json` contient les versions exactes
de toutes les dépendances (directes et transitives) avec
leurs checksums. Son hash change uniquement quand les
dépendances réellement installées changent.

Le fichier `package.json` contient les plages de versions
(comme `^1.2.0`) et change pour d'autres raisons que les
dépendances : modification d'un script npm, ajout d'une
description, changement de la licence. Utiliser
`package.json` comme clé de cache invaliderait le cache trop
souvent (faux négatifs) et, inversement, pourrait conserver
un cache périmé quand une dépendance transitive est mise à
jour sans que le `package.json` ne change (faux positifs).

#### Réponse 2

Mettre `continue-on-error: true` sur les tests unitaires
revient à désactiver le filet de sécurité principal du
pipeline. Si un test échoue à cause d'une vraie régression,
le code défectueux sera quand même déployé en production. Le
terme "test flaky" est souvent utilisé pour masquer un
problème plus profond (test mal isolé, dépendance à un état
externe, problème de timing).

La meilleure stratégie est de corriger les tests instables.
En attendant, on peut isoler les tests connus comme flaky
dans une suite séparée exécutée avec `continue-on-error: true`
tout en gardant la suite principale stricte. On peut aussi
configurer une stratégie de retry au niveau du framework de
test (Jest, Vitest) qui relance automatiquement un test
échoué une ou deux fois avant de le déclarer en échec réel.
Le nombre de tests flaky doit être suivi comme une métrique
d'équipe, et leur correction doit être priorisée.

#### Réponse 3

Pour effectuer un rollback, les étapes sont les suivantes.
D'abord, identifier la dernière version stable en consultant
l'historique des déploiements dans l'onglet Actions de GitHub
ou les tags d'images dans GHCR. Ensuite, déclencher le
workflow de rollback via `workflow_dispatch` en indiquant le
SHA de la version cible et la raison du rollback. Le workflow
tire l'image correspondante depuis GHCR, exécute
`docker compose pull` puis `docker compose up -d`, et vérifie
la santé de l'application via un health check.

Les conditions préalables sont : les images Docker doivent
être taguées par SHA de commit (pas uniquement `:latest`)
pour pouvoir identifier précisément chaque version ; les
anciennes images doivent être conservées dans GHCR
suffisamment longtemps (au moins 5 à 10 versions) ; le
workflow de rollback doit être écrit et testé avant qu'un
incident ne survienne ; et l'environnement de production doit
être configuré dans GitHub avec une approbation manuelle pour
éviter les rollbacks accidentels.

## Conclusion du module

### Ce que vous avez appris

Dans ce module, vous avez acquis les compétences nécessaires
pour transformer un pipeline fonctionnel en un pipeline de
qualité professionnelle. Vous savez désormais structurer vos
workflows par responsabilité, les nommer et les commenter
pour la lisibilité, et les versionner avec la rigueur du
code applicatif.

Vous maîtrisez les techniques d'optimisation : le cache des
dépendances et du build Docker, le filtrage intelligent des
déclencheurs, et la parallélisation des jobs indépendants.
Ces techniques vous permettent de diviser par deux ou trois
le temps et le coût de vos pipelines.

Vous appliquez les bonnes pratiques de sécurité : le
moindre privilège avec `permissions`, l'épinglage des actions
par SHA, et la gestion sécurisée des secrets via les
variables d'environnement.

Vous savez construire des pipelines résilients : notifications
ciblées en cas d'échec, résumés Markdown dans
`GITHUB_STEP_SUMMARY`, utilisation judicieuse de
`continue-on-error`, et workflows de rollback pour récupérer
rapidement après un déploiement raté.

Enfin, vous êtes capable d'identifier et de corriger les
six anti-patterns les plus courants, et de conduire une
revue de pipeline structurée.

### Aller plus loin

Pour approfondir les sujets de ce module, explorez la
documentation officielle de GitHub sur le durcissement de
la sécurité des workflows
(https://docs.github.com/en/actions/security-guides).
Intéressez-vous également à l'OIDC (OpenID Connect) pour
remplacer les secrets statiques par des tokens éphémères
lors de l'authentification vers des fournisseurs cloud.
Enfin, regardez du côté de Dependabot pour automatiser la
mise à jour des actions épinglées par SHA.

### Conseils pour la pratique professionnelle

En entreprise, commencez par auditer les pipelines existants
avant d'en créer de nouveaux. Utilisez la grille
d'évaluation du TP comme point de départ pour vos revues.
Instaurez la revue de pipeline comme une pratique d'équipe
systématique, au même titre que la revue de code. Ne cherchez
pas la perfection immédiate : améliorez progressivement,
un anti-pattern à la fois. Et documentez vos choix
d'architecture CI/CD dans le README du projet pour que les
nouveaux arrivants comprennent pourquoi le pipeline est
structuré ainsi.

### Ressources complémentaires

- Documentation GitHub Actions Security Hardening :
  https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions
- StepSecurity Harden-Runner (action de sécurité pour
  runners) : https://github.com/step-security/harden-runner
- GitHub Actions Importer (migration depuis d'autres CI) :
  https://docs.github.com/en/actions/migrating-to-github-actions
- OpenSSF Scorecard (audit de sécurité open-source) :
  https://securityscorecards.dev/
- Blog GitHub sur les bonnes pratiques Actions :
  https://github.blog/tag/github-actions/

### Mot de fin

Vous avez parcouru un chemin considérable depuis le Module 1.
Vous êtes passé de la compréhension des concepts CI/CD à la
capacité de construire, sécuriser, optimiser et maintenir
des pipelines de production. Les compétences que vous avez
acquises dans ce dernier module sont celles qui distinguent
un développeur junior d'un développeur confirmé dans le
domaine du CI/CD. Emportez cette grille de bonnes pratiques
avec vous : elle vous servira sur chaque projet que vous
rencontrerez.
