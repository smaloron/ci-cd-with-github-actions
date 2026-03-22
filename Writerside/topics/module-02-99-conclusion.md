# Conclusion

Ce module vous a fait passer de la théorie à la pratique. Vous avez
découvert les six briques fondamentales de GitHub Actions (workflow,
event, job, step, action, runner), appris à écrire un fichier YAML
structuré, et expérimenté l'interface de suivi des exécutions.

Reprenons les objectifs définis en introduction et identifions où
chacun a été traité :

- **Nommer et expliquer chaque composant** : la partie 1 a détaillé
  les six concepts avec des analogies et un diagramme de hiérarchie.
- **Écrire un fichier workflow YAML minimal** : la partie 2 a
  décortiqué la syntaxe ligne par ligne, depuis le `name` jusqu'aux
  steps.
- **Déclencher un workflow et observer son exécution** : la partie 3
  et le TP vous ont fait manipuler l'onglet Actions concrètement.
- **Lire et interpréter les logs** : la partie 3 a couvert la
  navigation dans les logs et le diagnostic d'erreurs.
- **Appliquer la démarche itérative** : la partie 3 a formalisé
  l'approche "commencer simple, itérer" que le TP a mise en
  application.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quel est l'emplacement obligatoire des fichiers
workflow dans un dépôt GitHub ?

- A. `.github/actions/`
- B. `.github/workflows/`
- C. `.workflows/`
- D. `github/workflows/`

**Question 2** : Par défaut, les jobs d'un workflow s'exécutent :

- A. Séquentiellement, dans l'ordre où ils sont déclarés
- B. En parallèle
- C. Un par un, avec 5 minutes de pause entre chaque
- D. Uniquement si le job précédent a réussi

**Question 3** : Quel mot-clé permet de forcer un job à attendre
la fin d'un autre job ?

- A. `depends-on`
- B. `wait-for`
- C. `after`
- D. `needs`

**Question 4** : Quelle est la différence entre `run` et `uses`
dans un step ?

- A. `run` appelle une action, `uses` exécute une commande shell
- B. `run` exécute une commande shell, `uses` appelle une action
- C. Les deux sont interchangeables
- D. `run` est pour Linux, `uses` est pour Windows

**Question 5** : Vous ajoutez un fichier workflow dans votre dépôt
mais il n'apparaît pas dans l'onglet Actions. Quelle est la cause
la plus probable ?

- A. Le fichier est trop volumineux
- B. Le nom du fichier contient des majuscules
- C. Le fichier n'est pas dans `.github/workflows/`
- D. GitHub Actions est désactivé par défaut

### Questions ouvertes

**Question 1** : Expliquez avec vos propres mots la différence
entre un job et un step. Donnez un exemple concret pour illustrer
chaque concept.

**Question 2** : Votre workflow contient trois jobs : `lint`,
`test`, et `deploy`. Vous voulez que `test` s'exécute après `lint`,
et que `deploy` s'exécute après `test`. Écrivez la structure YAML
correspondante (sans les steps).

**Question 3** : Un collègue propose d'écrire directement un
workflow complet avec 15 steps sans jamais le tester
intermédiairemeent. Expliquez pourquoi cette approche est risquée
et décrivez la démarche que vous recommanderiez à la place.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

Les fichiers workflow doivent obligatoirement se trouver dans le
répertoire `.github/workflows/` à la racine du dépôt. Le point
devant `github` est important (répertoire caché Unix) et le `s`
à la fin de `workflows` est obligatoire.

#### Réponse 2 : **B**

Par défaut, tous les jobs d'un workflow s'exécutent en parallèle.
C'est un choix de performance : GitHub lance autant de runners que
de jobs pour minimiser la durée totale. Pour imposer un ordre, il
faut utiliser le mot-clé `needs`.

#### Réponse 3 : **D**

Le mot-clé `needs` permet de déclarer une dépendance entre jobs.
Par exemple, `needs: lint` signifie "ce job ne démarre que lorsque
le job `lint` a réussi". On peut aussi déclarer plusieurs
dépendances : `needs: [lint, test]`.

#### Réponse 4 : **B**

`run` exécute une commande shell directement sur le runner (comme
si vous tapiez la commande dans un terminal). `uses` appelle une
action GitHub Actions, qui est un bloc réutilisable encapsulant
une logique plus complexe. Par exemple, `uses: actions/checkout@v6`
clone le dépôt, ce qui demanderait plusieurs commandes `run`.

#### Réponse 5 : **C**

La cause la plus fréquente est un mauvais emplacement du fichier.
GitHub ne détecte les workflows que dans `.github/workflows/`.
Les erreurs courantes : oublier le point devant `github`, oublier
le `s` de `workflows`, ou placer le fichier dans un sous-répertoire.

### Réponses aux questions ouvertes

#### Réponse 1

Un **job** est un ensemble d'étapes qui s'exécutent sur un même
runner (une même machine virtuelle). C'est le niveau intermédiaire
de l'organisation. Par exemple, le job `test` rassemble toutes les
étapes liées à l'exécution des tests.

Un **step** est une tâche unitaire au sein d'un job. C'est le
grain le plus fin. Par exemple, dans le job `test`, on pourrait
avoir les steps : "récupérer le code", "installer Node.js",
"installer les dépendances", "lancer Jest".

La différence clé : les jobs peuvent s'exécuter en parallèle sur
des machines différentes, tandis que les steps d'un même job
s'exécutent séquentiellement sur la même machine et partagent le
même système de fichiers.

#### Réponse 2

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]

  test:
    needs: lint
    runs-on: ubuntu-latest
    steps: [...]

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps: [...]
```

Le mot-clé `needs` établit la chaîne de dépendances. `test` attend
que `lint` réussisse, et `deploy` attend que `test` réussisse. Si
`lint` échoue, ni `test` ni `deploy` ne s'exécutent.

#### Réponse 3

Écrire un workflow de 15 steps d'un seul coup est risqué pour
plusieurs raisons. Si le workflow échoue, il est difficile
d'identifier la cause : est-ce un problème de syntaxe YAML, une
action mal configurée, une commande incorrecte, ou un problème
d'environnement ? Chaque possibilité multiplie le temps de
diagnostic.

La démarche recommandée est itérative :

1. Commencer par un workflow avec un seul step `echo "OK"`
2. Vérifier qu'il s'exécute
3. Ajouter le checkout et vérifier que le code est récupéré
4. Ajouter l'installation des outils, vérifier
5. Ajouter les commandes métier une par une

À chaque ajout, on pousse et on vérifie. Si quelque chose casse,
on sait exactement que c'est le dernier ajout qui est en cause.
Cette approche prend quelques minutes de plus au total, mais elle
élimine les sessions de débogage de 30 minutes sur un YAML de
100 lignes où l'on ne sait pas par où commencer.

## Conclusion du module

### Ce que vous avez appris

Vous maîtrisez maintenant les fondamentaux de GitHub Actions. Vous
savez ce qu'est un workflow, comment il est déclenché par des
événements, comment les jobs et les steps organisent le travail,
et comment les actions et les runners fournissent les outils et
l'environnement d'exécution.

Vous savez écrire un fichier YAML valide, le placer au bon endroit
dans votre dépôt, et le tester en le poussant sur GitHub. Vous
savez lire les logs d'exécution, identifier un step en erreur, et
relancer un workflow qui a échoué.

Surtout, vous avez intégré une méthode de travail : commencer
simple, ajouter une brique, vérifier, itérer. Cette méthode vous
servira dans chaque module qui suit.

### Aller plus loin

Le module suivant va considérablement enrichir votre boîte à
outils. Vous découvrirez la syntaxe complète des déclencheurs
(cibler des branches, des chemins, des événements spécifiques),
les matrices de build, les variables et les secrets, le cache des
dépendances, et bien d'autres fonctionnalités qui transformeront
vos workflows simples en pipelines robustes.

Vous pouvez aussi explorer la Marketplace GitHub Actions pour
découvrir les actions disponibles. Tapez un mot-clé (node, python,
docker, lint) et parcourez les résultats pour vous familiariser
avec l'écosystème.

### Conseils pour la pratique professionnelle

En entreprise, le premier workflow que vous mettez en place sur un
projet est souvent le plus impactant. Même un simple pipeline lint
+ tests apporte une valeur immédiate : il détecte les régressions
avant qu'elles n'atteignent la branche principale.

Ne cherchez pas la perfection dès le départ. Un pipeline simple
qui fonctionne vaut mieux qu'un pipeline sophistiqué qui casse
régulièrement. Vous l'enrichirez au fil du temps, quand les besoins
de l'équipe évolueront.

Pensez aussi à documenter vos workflows. Un commentaire dans le
YAML qui explique *pourquoi* un step existe (pas *quoi* il fait)
aide énormément les collègues qui hériteront de votre pipeline.

### Ressources complémentaires

- Documentation officielle GitHub Actions :
  https://docs.github.com/en/actions
- Quickstart GitHub Actions :
  https://docs.github.com/en/actions/quickstart
- Marketplace des actions :
  https://github.com/marketplace?type=actions
- Syntaxe YAML (tutoriel) :
  https://learnxinyminutes.com/docs/yaml/
- Extension VS Code "GitHub Actions" :
  https://marketplace.visualstudio.com/items?itemName=github.vscode-github-actions

### Mot de fin

Vous venez de poser la première brique de votre compétence en
CI/CD. Ce n'est qu'un début, mais c'est la brique la plus
importante : celle qui vous permet de comprendre le reste. Chaque
module suivant s'appuiera sur ce que vous avez appris ici. Gardez
confiance dans la démarche itérative : en CI/CD comme en
développement, on avance pas à pas.
