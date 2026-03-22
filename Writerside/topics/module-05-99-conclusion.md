# Conclusion

Ce module vous a fait passer du statut d'utilisateur d'actions
à celui de créateur d'actions. Vous avez découvert les trois
types d'actions personnalisées proposées par GitHub Actions,
chacun répondant à un niveau de complexité différent.

Dans la première partie, vous avez appris à créer des actions
composites. Ce type d'action, le plus courant, vous permet de
factoriser des séquences de steps YAML répétitives en briques
réutilisables avec inputs, outputs et gestion du cache. Vous
avez vu comment les appliquer dans un contexte monorepo pour
configurer chaque service de façon cohérente.

Dans la seconde partie, vous avez exploré les actions JavaScript
et Docker. L'action JavaScript vous donne accès au toolkit
officiel (`@actions/core` et `@actions/github`) pour interagir
programmatiquement avec le workflow et l'API GitHub. L'action
Docker encapsule un environnement complet quand les outils
nécessaires ne sont pas disponibles sur le runner.

Le TP vous a mis en situation réelle : construire une
bibliothèque d'actions pour un monorepo e-commerce, en combinant
action composite et action JavaScript dans un workflow cohérent.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel fichier est obligatoire dans le dossier
d'une action personnalisée ?

- A. `README.md`
- B. `index.js`
- C. `action.yml`
- D. `Dockerfile`

**Question 2** : Dans une action composite, quelle propriété
doit être explicitement déclarée sur chaque step utilisant `run`,
contrairement à un workflow classique ?

- A. `name`
- B. `working-directory`
- C. `env`
- D. `shell`

**Question 3** : Quelle commande permet de compiler une action
JavaScript en un seul fichier pour éviter de commiter le dossier
`node_modules` ?

- A. `npm run build`
- B. `npx @vercel/ncc build index.js -o dist`
- C. `npx webpack --mode production`
- D. `node --compile index.js`

**Question 4** : Vous devez créer une action qui poste un
commentaire sur une PR en fonction des résultats de tests. Quel
type d'action est le plus adapté ?

- A. Action composite
- B. Action Docker
- C. Action JavaScript
- D. Workflow réutilisable

**Question 5** : Dans une action Docker, comment les inputs
déclarés dans `action.yml` sont-ils transmis au conteneur quand
on utilise la directive `args` ?

- A. Via des variables d'environnement `INPUT_*`
- B. Via des arguments positionnels (`$1`, `$2`, etc.)
- C. Via un fichier JSON monté dans le conteneur
- D. Via la variable `$GITHUB_INPUT`

### Questions ouvertes

**Question 1** : Expliquez dans quelles situations vous
choisiriez une action composite plutôt qu'une action JavaScript.
Donnez au moins deux critères de décision.

**Question 2** : Un collègue a créé une action composite mais
oublie systématiquement d'ajouter `shell: bash` sur ses steps
`run`. Que va-t-il se passer ? Comment l'aider à ne plus faire
cette erreur ?

**Question 3** : Vous travaillez sur un projet avec 8 workflows
qui partagent tous le même bloc de 6 steps pour configurer
l'environnement. Décrivez la démarche que vous suivriez pour
factoriser ces steps en une action réutilisable, de la
conception au déploiement.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

Le fichier `action.yml` (ou `action.yaml`) est le seul fichier
obligatoire pour toute action personnalisée, quel que soit son
type. Il décrit le nom, la description, les inputs, les outputs
et le mode d'exécution de l'action.

#### Réponse 2 : **D**

Dans une action composite, chaque step qui utilise `run` doit
déclarer explicitement le `shell` (par exemple `shell: bash`).
Cela n'est pas nécessaire dans un workflow classique car le runner
fournit un shell par défaut, mais l'action composite ne bénéficie
pas de ce comportement.

#### Réponse 3 : **B**

La commande `npx @vercel/ncc build index.js -o dist` utilise
l'outil `ncc` de Vercel pour regrouper le code source et toutes
ses dépendances en un seul fichier JavaScript. L'`action.yml`
pointe ensuite vers `dist/index.js`.

#### Réponse 4 : **C**

Poster un commentaire sur une PR nécessite d'interagir avec
l'API GitHub (créer ou mettre à jour un commentaire, formater du
Markdown dynamique). Le toolkit `@actions/github` fournit un
client Octokit préconfiguré qui rend cette tâche simple en
JavaScript.

#### Réponse 5 : **B**

Lorsque la directive `args` est utilisée dans `action.yml`,
les valeurs sont transmises comme arguments positionnels au
script d'entrée du conteneur. Le premier argument devient `$1`,
le deuxième `$2`, etc. Les inputs sont aussi disponibles via
les variables d'environnement `INPUT_*` en majuscules, mais
c'est `args` qui contrôle les arguments positionnels.

### Réponses aux questions ouvertes

#### Réponse 1

L'action composite est préférable quand le besoin consiste à
assembler des steps existants sans logique programmatique. Deux
critères principaux guident ce choix. Premièrement, si toutes
les opérations peuvent être exprimées en commandes shell et en
appels à des actions existantes, la composite suffit et reste
plus simple à maintenir. Deuxièmement, si l'action n'a pas
besoin d'interagir avec l'API GitHub ni de manipuler des données
complexes (JSON, parsing avancé), le YAML est largement suffisant.
En revanche, dès qu'il faut du branching conditionnel élaboré,
des appels API ou du traitement de données, l'action JavaScript
devient nécessaire.

#### Réponse 2

Le workflow échouera avec une erreur explicite de GitHub Actions
indiquant que le champ `shell` est requis pour les steps `run`
dans une action composite. L'erreur apparaît dès l'exécution du
step concerné. Pour aider ce collègue, plusieurs approches sont
possibles : ajouter un commentaire rappelant cette règle dans le
fichier `action.yml` existant, mettre en place une revue de code
systématique des fichiers d'actions, ou utiliser un linter YAML
comme `actionlint` qui détecte automatiquement cette erreur avant
l'exécution.

#### Réponse 3

La démarche se déroule en cinq étapes. D'abord, identifier les
steps communs en comparant les 8 workflows pour extraire le bloc
exact qui se répète et repérer les éventuelles variations.
Ensuite, concevoir l'action en définissant les inputs nécessaires
pour couvrir les variations (version de Node.js, répertoire de
travail, etc.) et les outputs utiles aux workflows appelants.
Puis, implémenter l'action composite dans
`.github/actions/setup-env/action.yml` avec les steps factorisés,
en ajoutant la gestion du cache et la validation des inputs.
Après, tester l'action dans un workflow dédié déclenché par
`workflow_dispatch` avec différentes combinaisons d'inputs.
Enfin, migrer progressivement les 8 workflows un par un, en
vérifiant après chaque migration que le comportement est
identique à l'original.

## Conclusion du module

### Ce que vous avez appris

Vous savez désormais créer les trois types d'actions
personnalisées de GitHub Actions. Les actions composites vous
permettent de factoriser du YAML sans écrire de code. Les actions
JavaScript vous ouvrent l'accès au toolkit officiel pour
interagir avec l'API GitHub et implémenter de la logique
complexe. Les actions Docker vous permettent d'encapsuler
n'importe quel outil dans un environnement reproductible.

Reprenons les objectifs du module. Vous savez identifier quel
type d'action convient à un besoin donné (partie 2, tableau
comparatif et arbre de décision). Vous savez structurer une
action avec ses inputs, outputs et documentation (parties 1 et
2, exemples pratiques). Et vous savez intégrer vos actions dans
des workflows réels, y compris dans un contexte monorepo (TP).

### Aller plus loin

Pour approfondir le sujet des actions personnalisées, explorez la
Marketplace GitHub Actions et étudiez le code source des actions
populaires comme `actions/cache` ou `docker/build-push-action`.
Vous y trouverez des patterns avancés : gestion du post-run
(nettoyage après exécution), actions avec plusieurs points
d'entrée (`pre`, `main`, `post`), et stratégies de versionnement
sémantique pour les actions publiées.

### Conseils pour la pratique professionnelle

En entreprise, commencez par auditer vos workflows existants pour
identifier les blocs dupliqués. Créez d'abord des actions
composites pour les cas simples, c'est un gain rapide avec peu
de risque. Documentez chaque action avec un README et testez-la
dans un workflow dédié avant de l'utiliser en production. Si vous
partagez des actions entre dépôts, publiez-les dans un dépôt
dédié avec des tags sémantiques et un CHANGELOG.

### Ressources complémentaires

- Documentation officielle sur la création d'actions :
  https://docs.github.com/en/actions/sharing-automations/creating-actions
- Toolkit officiel `@actions/core` :
  https://github.com/actions/toolkit/tree/main/packages/core
- Toolkit officiel `@actions/github` :
  https://github.com/actions/toolkit/tree/main/packages/github
- Outil `ncc` pour compiler les actions JavaScript :
  https://github.com/vercel/ncc
- `actionlint`, un linter pour les workflows GitHub Actions :
  https://github.com/rhysd/actionlint

### Mot de fin

Vous avez franchi une étape importante dans votre maîtrise de
GitHub Actions. Créer ses propres actions, c'est passer de
consommateur à producteur d'outillage CI/CD. Dans les modules
suivants, vous mettrez ces compétences au service d'un pipeline
complet, du lint au déploiement. Chaque action que vous créez
aujourd'hui est un investissement qui simplifiera vos workflows
de demain.
