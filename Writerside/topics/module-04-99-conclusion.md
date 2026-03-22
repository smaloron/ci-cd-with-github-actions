# Conclusion

Ce module vous a fait passer d'un pipeline monolithique à une
architecture de workflows liés, maintenables et réutilisables.
Vous avez découvert trois mécanismes fondamentaux pour connecter
vos workflows GitHub Actions : `workflow_call` pour la
réutilisabilité, `workflow_run` pour le chaînage indépendant, et
`repository_dispatch` pour les déclenchements externes. En
parallèle, vous avez appris à choisir le bon mécanisme de partage
de données selon le contexte : outputs entre steps et jobs,
artefacts pour les fichiers, et client_payload pour les données
externes.

Reprenons les objectifs annoncés en début de module. La première
partie sur `workflow_call` vous a montré comment créer un workflow
réutilisable avec des inputs, des secrets et des outputs, puis
l'appeler depuis un autre workflow (objectif 1). La deuxième partie
sur `workflow_run` vous a appris à chaîner deux workflows
indépendants en réagissant au résultat du premier (objectif 2). La
troisième partie a couvert le déclenchement externe via
`repository_dispatch` (objectif 3) et a fait la synthèse complète
des mécanismes de partage de données (objectif 4). Le TP final
vous a mis en situation de refactoriser un workflow monolithique
en plusieurs workflows liés (objectif 5).

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel déclencheur permet de créer un workflow
appelable par d'autres workflows ?

- A. `workflow_run`
- B. `repository_dispatch`
- C. `workflow_call`
- D. `workflow_dispatch`

**Question 2** : Avec `workflow_run`, le type `completed` signifie
que le workflow déclencheur :

- A. A réussi uniquement
- B. A échoué uniquement
- C. A été annulé
- D. S'est terminé, quel que soit le résultat

**Question 3** : Pour récupérer un artefact d'un workflow parent
dans un workflow déclenché par `workflow_run`, quel paramètre
supplémentaire faut-il fournir à `actions/download-artifact` ?

- A. `workflow-name`
- B. `parent-id`
- C. `run-id`
- D. `artifact-source`

**Question 4** : Quelle est la profondeur maximale d'appels
imbriqués avec `workflow_call` ?

- A. 2 niveaux
- B. 4 niveaux
- C. 8 niveaux
- D. Illimitée

**Question 5** : Pour déclencher un workflow via `repository_dispatch`
depuis un script externe, quel type de token est nécessaire ?

- A. Le `GITHUB_TOKEN` du workflow
- B. Un Personal Access Token avec permission `repo`
- C. Une clé SSH de déploiement
- D. Aucun token, l'API est publique

### Questions ouvertes

**Question 1** : Expliquez la différence fondamentale entre
`workflow_call` et `workflow_run` en termes de couplage entre
workflows. Dans quel cas privilégieriez-vous l'un plutôt que
l'autre ?

**Question 2** : Un collègue a créé un workflow CD déclenché par
`workflow_run` sur le workflow "CI", mais le CD se déclenche même
quand le CI échoue. Quel est le problème et comment le corriger ?

**Question 3** : Vous devez transmettre le tag d'une image Docker
depuis un job de build vers un job de déploiement dans le même
workflow. Décrivez les étapes nécessaires (quel mécanisme, dans
quel ordre, avec quelle syntaxe).

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`workflow_call` est le déclencheur qui transforme un workflow en
workflow réutilisable, appelable par d'autres workflows via le
mot-clé `uses` au niveau du job. `workflow_dispatch` sert au
déclenchement manuel, `workflow_run` au chaînage par événement,
et `repository_dispatch` au déclenchement externe.

#### Réponse 2 : **D**

Le type `completed` signifie que le workflow s'est terminé, qu'il
ait réussi, échoué ou été annulé. C'est pourquoi il faut
systématiquement ajouter une condition
`if: github.event.workflow_run.conclusion == 'success'` pour ne
réagir qu'aux exécutions réussies.

#### Réponse 3 : **C**

Le paramètre `run-id` permet de cibler les artefacts d'une
exécution spécifique. On le fournit avec la valeur
`${{ github.event.workflow_run.id }}` pour récupérer les artefacts
du workflow parent. Sans ce paramètre, l'action cherche les
artefacts dans l'exécution courante.

#### Réponse 4 : **B**

GitHub Actions limite la profondeur d'appels `workflow_call` à
4 niveaux. Un workflow A peut appeler B, qui appelle C, qui appelle
D, mais D ne peut pas appeler un cinquième workflow réutilisable.
De plus, les appels inter-dépôts sont limités à un seul niveau.

#### Réponse 5 : **B**

Le `GITHUB_TOKEN` automatique d'un workflow n'a pas la permission
de déclencher des `repository_dispatch`. Il faut un Personal
Access Token (PAT) avec la permission `repo` pour les dépôts
privés ou `public_repo` pour les dépôts publics. Une GitHub App
avec les bonnes permissions fonctionne aussi.

### Réponses aux questions ouvertes

#### Réponse 1

`workflow_call` crée une relation synchrone et fortement couplée :
le workflow appelant attend la fin du workflow réutilisable, partage
son contexte de sécurité, et reçoit directement les outputs. C'est
l'équivalent d'un appel de fonction.

`workflow_run` crée une relation asynchrone et faiblement couplée :
le workflow déclenché est une entité indépendante avec ses propres
permissions. Le workflow déclencheur ne sait même pas qu'un autre
workflow réagit à sa complétion. Le partage de données passe
obligatoirement par les artefacts.

On privilégie `workflow_call` quand on veut factoriser du code
commun au sein d'une même équipe et quand on a besoin de récupérer
les résultats immédiatement. On privilégie `workflow_run` quand les
workflows sont gérés par des équipes différentes, quand ils
nécessitent des permissions distinctes, ou quand on veut préserver
l'indépendance des deux pipelines.

#### Réponse 2

Le problème est que le type `completed` de `workflow_run` se
déclenche quel que soit le résultat du workflow parent (succès,
échec ou annulation). Le collègue n'a pas ajouté de condition pour
vérifier la conclusion.

La correction consiste à ajouter une condition `if` au job de
déploiement :

```yaml
jobs:
  deploy:
    if: >-
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps: [...]
```

Cette condition vérifie que le workflow CI a effectivement réussi
avant de lancer le déploiement.

#### Réponse 3

La transmission d'un tag Docker entre jobs passe par le mécanisme
d'outputs de job, en trois étapes :

Dans le job de build, un step écrit le tag dans `GITHUB_OUTPUT` :
`echo "tag=v1.2.3" >> "$GITHUB_OUTPUT"`. Ce step doit avoir un
`id` (par exemple `id: meta`).

Le job de build déclare un bloc `outputs` qui référence l'output
du step : `outputs: image_tag: ${{ steps.meta.outputs.tag }}`.

Le job de déploiement déclare `needs: build` et accède au tag via
`${{ needs.build.outputs.image_tag }}`.

```yaml
jobs:
  build:
    outputs:
      image_tag: ${{ steps.meta.outputs.tag }}
    steps:
      - id: meta
        run: echo "tag=v1.2.3" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    steps:
      - run: echo "${{ needs.build.outputs.image_tag }}"
```

## Conclusion du module

### Ce que vous avez appris

Ce module vous a donné les outils pour passer de workflows isolés
à une architecture de pipelines connectés. Vous maîtrisez
désormais trois mécanismes de liaison : `workflow_call` pour créer
des workflows réutilisables comme des fonctions, `workflow_run`
pour chaîner des workflows indépendants par événement, et
`repository_dispatch` pour ouvrir vos pipelines au monde extérieur.

Vous savez aussi naviguer dans l'ensemble des mécanismes de partage
de données : `GITHUB_OUTPUT` et `GITHUB_ENV` entre steps,
`outputs` de job entre jobs liés par `needs`, artefacts pour les
fichiers, cache pour les dépendances, et `client_payload` pour les
données externes.

Ces compétences correspondent directement à l'objectif terminal 3
du cours : "Lier des workflows entre eux et partager des
informations". Elles seront mises en pratique de manière intensive
dans le module 7, où vous construirez un pipeline complet de
production en combinant tous ces mécanismes.

### Aller plus loin

Pour approfondir les sujets de ce module, explorez les workflows
réutilisables dans des dépôts open source sur GitHub. De nombreuses
organisations publient leurs workflows partagés (cherchez des dépôts
nommés `.github` dans les organisations). La documentation officielle
de GitHub sur les workflows réutilisables contient des exemples
avancés, notamment sur la gestion des permissions et les appels
inter-organisations.

### Conseils pour la pratique professionnelle

En entreprise, commencez par identifier les duplications dans vos
workflows existants avant de vous lancer dans la création de
workflows réutilisables. Documentez chaque workflow réutilisable
avec un README qui liste ses inputs, outputs et secrets. Versionnez
vos workflows partagés avec des tags sémantiques pour éviter les
changements cassants. Enfin, nommez vos workflows de façon
explicite : le champ `name` est visible partout dans l'interface
GitHub et dans les événements `workflow_run`.

### Ressources complémentaires

- Documentation officielle sur les workflows réutilisables :
  https://docs.github.com/en/actions/sharing-automations/reusing-workflows
- Documentation sur les événements de workflow :
  https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows
- API REST GitHub pour repository_dispatch :
  https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event

### Mot de fin

Vous avez franchi une étape importante dans votre maîtrise de
GitHub Actions. Savoir lier des workflows et faire circuler les
données entre eux est ce qui transforme une collection de scripts
en un système d'automatisation cohérent. Le prochain module vous
apprendra à créer vos propres actions personnalisées, pour
capitaliser encore davantage sur le code commun de vos pipelines.
