# Conclusion

Ce module était le plus dense du cours, et pour
cause : la syntaxe YAML des workflows est le langage
dans lequel vous exprimerez toute votre logique de
CI/CD. Vous avez parcouru l'ensemble des mécanismes
qui composent un workflow GitHub Actions.

Dans la partie sur les déclencheurs, vous avez appris
à contrôler précisément quand un workflow se lance :
sur un push filtré par branche et par chemin, sur une
`pull request` avec des types spécifiques, selon un
planning cron, manuellement avec des paramètres, ou
en réaction à un autre workflow.

La partie sur les jobs vous a montré comment
structurer l'exécution : choisir un runner, établir
des dépendances entre jobs, tester sur plusieurs
configurations avec les matrices, conditionner
l'exécution, protéger les déploiements avec les
environnements, restreindre les permissions et gérer
la concurrence.

Avec les steps, vous avez acquis le contrôle fin de
chaque action : commandes shell en mode strict,
actions de la Marketplace, conditions d'exécution
et gestion des erreurs.

Les variables, secrets et contextes vous ont donné
les outils pour faire circuler l'information : des
variables d'environnement aux outputs entre jobs, en
passant par les secrets chiffrés et les résumés
Markdown.

Enfin, les artefacts et le cache vous permettent
de partager des fichiers entre jobs et d'accélérer
vos pipelines en évitant les téléchargements
répétitifs.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel filtre empêche un workflow de
se déclencher quand seul un fichier Markdown est
modifié ?

- A. `branches-ignore: ['*.md']`
- B. `paths-ignore: ['*.md']`
- C. `files-ignore: ['*.md']`
- D. `exclude: ['*.md']`

**Question 2** : Que se passe-t-il si un job déclare
`needs: [lint, test]` et que le job `lint` échoue ?

- A. Le job s'exécute quand même car `test` a réussi
- B. Le job est marqué comme annulé (skipped)
- C. Le job attend que `test` finisse puis échoue
- D. Le job s'exécute avec un statut dégradé

**Question 3** : Comment un step peut-il transmettre
une valeur au step suivant ?

- A. En la stockant dans `$GITHUB_ENV`
- B. En la stockant dans `$GITHUB_OUTPUT`
- C. En la passant via `with:`
- D. En l'écrivant dans un fichier temporaire

**Question 4** : Quelle est la différence principale
entre un artefact et un cache dans GitHub Actions ?

- A. L'artefact est plus rapide que le cache
- B. Le cache persiste entre exécutions, l'artefact
   est limité à un workflow
- C. L'artefact peut contenir des secrets,
   pas le cache
- D. Le cache est illimité en taille, l'artefact
   est plafonné

**Question 5** : Quel est le risque d'utiliser
`cancel-in-progress: true` sur un job de
déploiement ?

- A. Le déploiement précédent est annulé, laissant
   l'application dans un état incohérent
- B. Le nouveau déploiement est annulé à la place
- C. Les deux déploiements s'exécutent en parallèle
- D. GitHub refuse la configuration et le workflow
   ne se lance pas

### Questions ouvertes

**Question 1** : Expliquez la différence entre
`GITHUB_OUTPUT` et `GITHUB_ENV`. Dans quels cas
utiliseriez-vous l'un plutôt que l'autre ?

**Question 2** : Un collègue propose de mettre
`if: always()` sur tous les steps de nettoyage
d'un workflow. Est-ce une bonne pratique ? Justifiez
votre réponse.

**Question 3** : Décrivez comment vous configureriez
un workflow qui doit tester une application sur
Node.js 18 et 20, sur Ubuntu et macOS, mais en
excluant la combinaison macOS + Node 18. Quelle
fonctionnalité utiliseriez-vous et pourquoi ?

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

Le filtre `paths-ignore: ['*.md']` empêche le
déclenchement si seuls des fichiers Markdown à la
racine sont modifiés. Pour inclure les sous-dossiers,
on utiliserait `paths-ignore: ['**/*.md']`. Les
options A, C et D n'existent pas dans la syntaxe
GitHub Actions.

#### Réponse 2 : **B**

Quand un job dont on dépend via `needs` échoue,
le job dépendant est automatiquement marqué comme
"skipped" (annulé). Il ne s'exécute pas. Pour
qu'il s'exécute malgré l'échec, il faudrait ajouter
`if: always()` ou `if: failure()` sur le job.

#### Réponse 3 : **B**

Le fichier `$GITHUB_OUTPUT` est le mécanisme dédié
pour les outputs de step. L'écriture se fait avec
`echo "clé=valeur" >> "$GITHUB_OUTPUT"`, et la
lecture via `${{ steps.<id>.outputs.clé }}`.
`$GITHUB_ENV` (option A) est pour les variables
d'environnement, pas les outputs. `with:` (option C)
sert à passer des paramètres à une action, pas entre
steps.

#### Réponse 4 : **B**

Le cache persiste entre les exécutions successives
d'un workflow (il survit à la fin du job) et sert à
accélérer les installations répétitives. L'artefact
est produit dans un workflow et consommé dans le même
workflow (ou téléchargé après). Les deux ont une
limite de 10 Go par dépôt.

#### Réponse 5 : **A**

Avec `cancel-in-progress: true`, si un nouveau job
de déploiement se lance alors qu'un précédent est
en cours, l'ancien est annulé brutalement. Cela peut
laisser l'application dans un état incohérent (par
exemple, base de données migrée mais nouvelle version
pas encore lancée). C'est pourquoi on utilise
`cancel-in-progress: false` pour les déploiements.

### Réponses aux questions ouvertes

#### Réponse 1

`GITHUB_OUTPUT` et `GITHUB_ENV` servent deux
objectifs distincts. `GITHUB_OUTPUT` définit des
outputs de step : des valeurs nommées accessibles
par les steps suivants via le contexte
`${{ steps.<id>.outputs.<clé> }}`, et qui peuvent
être remontées au niveau du job pour être partagées
entre jobs. `GITHUB_ENV` définit des variables
d'environnement disponibles pour tous les steps
suivants du même job, comme si elles avaient été
déclarées dans le bloc `env:`.

On utilise `GITHUB_OUTPUT` quand on veut transmettre
une valeur structurée (un tag, une URL, un statut)
qui sera utilisée dans des expressions ou des
conditions. On utilise `GITHUB_ENV` quand on veut
configurer l'environnement shell pour les commandes
suivantes (par exemple, ajouter une variable
`DATABASE_URL` calculée dynamiquement).

#### Réponse 2

Mettre `if: always()` sur tous les steps de
nettoyage n'est pas toujours une bonne pratique.
`always()` s'exécute même si le workflow a été
annulé manuellement. Si un utilisateur annule
volontairement un workflow, il ne souhaite
probablement pas que des steps de nettoyage
continuent à tourner. De plus, un `always()` mal
placé peut masquer des erreurs en donnant un faux
sentiment de "tout s'est bien passé" dans les logs.

Il est préférable d'utiliser `if: always()` de
manière ciblée sur les steps véritablement critiques
(upload de rapports, libération de ressources), et
d'utiliser `if: failure()` quand le nettoyage n'est
nécessaire qu'en cas d'échec. Chaque utilisation de
`always()` devrait être justifiée.

#### Réponse 3

On utilise la fonctionnalité `strategy.matrix` avec
le mot-clé `exclude`. La matrice définit les axes
`node-version: [18, 20]` et `os: [ubuntu-latest,
macos-latest]`, ce qui génère 4 combinaisons.
L'exclusion `{os: macos-latest, node-version: 18}`
retire une combinaison, laissant 3 jobs.

```yaml
strategy:
  matrix:
    node-version: [18, 20]
    os: [ubuntu-latest, macos-latest]
    exclude:
      - os: macos-latest
        node-version: 18
```

L'avantage de la matrice sur la duplication de jobs
est la maintenabilité : ajouter une version de Node
ou un OS se fait en une ligne, sans dupliquer la
configuration des steps.

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis la maîtrise
complète de la syntaxe YAML des workflows GitHub
Actions. Vous savez configurer des déclencheurs
précis et économes, structurer des jobs avec des
dépendances et des matrices, écrire des steps avec
des conditions et des actions, manipuler les
variables, secrets et contextes, et optimiser vos
pipelines avec le cache et les artefacts.

Reprenons les objectifs fixés en début de module :

1. **Configurer des déclencheurs précis** : vous
   maîtrisez `push`, `pull_request`, `schedule`,
   `workflow_dispatch`, `workflow_call` et
   `workflow_run` avec tous leurs filtres (partie 1).
2. **Structurer des jobs** : dépendances, matrices,
   conditions, environnements, permissions, services
   et concurrence n'ont plus de secret (partie 2).
3. **Écrire des steps** : commandes shell, actions,
   conditions et gestion des erreurs (partie 3).
4. **Manipuler variables, secrets et contextes** :
   vous savez faire circuler l'information dans un
   workflow avec les outputs et les fichiers
   GITHUB_* (partie 4).
5. **Cache et artefacts** : vous savez accélérer vos
   pipelines et partager des fichiers entre jobs
   (partie 5).
6. **Bonnes pratiques** : sécurité, performance et
   maintenabilité sont intégrées dans chaque aspect
   de votre configuration (transversal).

### Aller plus loin

La documentation officielle de GitHub Actions est
votre référence au quotidien. Elle couvre des
événements et des options que nous n'avons pas
abordés ici, comme les environnements de déploiement
avancés, les workflows composites inter-organisations,
ou les événements liés aux packages et aux registries.

Explorez aussi la Marketplace GitHub Actions : des
milliers d'actions communautaires existent pour des
tâches spécifiques (notifications Slack, déploiement
AWS, analyse de code, gestion de releases, etc.).

### Conseils pour la pratique professionnelle

Commencez toujours par un workflow simple et ajoutez
de la complexité progressivement. Relisez vos
workflows en PR comme vous reliriez du code
applicatif. Documentez les choix non évidents dans
des commentaires YAML. Mettez un `timeout-minutes` et
des `permissions` sur chaque job sans exception.
Et surtout, testez vos modifications de workflow dans
une branche dédiée avant de les merger dans `main`.

### Ressources complémentaires

- Documentation officielle GitHub Actions :
  https://docs.github.com/en/actions
- Référence de la syntaxe des workflows :
  https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions
- Marketplace des actions :
  https://github.com/marketplace?type=actions
- GitHub Actions Starter Workflows :
  https://github.com/actions/starter-workflows

### Mot de fin

Ce module était dense, et si vous avez travaillé les
exercices et le TP, vous avez désormais une base
solide. La syntaxe YAML des workflows est votre outil
principal pour tout ce qui suit dans ce cours : la
liaison entre workflows, la création d'actions
personnalisées, les runners auto-hébergés et le
pipeline complet de production. Chaque module à venir
s'appuiera directement sur ce que vous venez
d'apprendre. Vous êtes prêts pour la suite.
