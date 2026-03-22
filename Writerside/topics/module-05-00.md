# Module 5 :  Créer des actions personnalisées

## Introduction

Vous avez désormais écrit plusieurs workflows GitHub Actions.
Vous maîtrisez les déclencheurs, les jobs, les steps, les
variables et le partage de données entre workflows. Mais avez-vous
remarqué quelque chose d'agaçant ? Plus vos workflows se
multiplient, plus certains blocs de steps reviennent encore et
encore. Installation de Node.js, configuration du cache,
lancement du linter... Ces mêmes cinq ou six lignes YAML se
retrouvent copiées-collées dans trois, quatre, parfois dix
fichiers différents.

Ce copier-coller pose un vrai problème. Le jour où vous devez
changer la version de Node.js ou modifier la stratégie de cache,
vous devez retrouver et mettre à jour chaque occurrence. Vous en
oublierez forcément une. Et ce workflow oublié, c'est celui qui
plantera en production un vendredi soir.

Ce problème n'est pas nouveau. En programmation, on le résout
depuis des décennies avec les fonctions : on isole un bloc de
logique réutilisable, on lui donne un nom, des paramètres, et on
l'appelle partout où on en a besoin. GitHub Actions propose
exactement le même mécanisme : les **actions personnalisées**.

Pensez aux actions comme à des briques LEGO. Chaque brique a une
forme précise, des connecteurs standardisés (les inputs et
outputs), et peut s'assembler avec n'importe quelle autre brique.
Quand vous utilisez `actions/checkout@v6` ou
`actions/setup-node@v6`, vous utilisez déjà des briques créées
par d'autres. Dans ce module, vous allez apprendre à fabriquer
vos propres briques.

Dans la réalité professionnelle, les équipes qui maîtrisent la
création d'actions personnalisées gagnent un temps considérable.
Elles construisent une bibliothèque interne d'actions adaptées à
leurs besoins : une action pour configurer l'environnement du
projet, une autre pour notifier l'équipe sur Slack, une troisième
pour valider les conventions de nommage des branches. Ces actions
deviennent un patrimoine technique partagé, documenté et
versionné, qui accélère chaque nouveau projet.

GitHub propose trois types d'actions personnalisées, chacun
adapté à un niveau de complexité différent. Les actions
**composites** assemblent des steps existants sans écrire de code,
les actions **JavaScript** permettent une logique programmatique
riche, et les actions **Docker** encapsulent un environnement
complet. Vous découvrirez ces trois approches et saurez choisir
la bonne selon votre contexte.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Identifier les trois types d'actions personnalisées et leurs
  cas d'usage respectifs
- Créer une action composite réutilisable avec inputs, outputs
  et gestion du cache
- Créer une action JavaScript simple utilisant le toolkit
  `@actions/core`
- Créer une action Docker encapsulant un outil spécifique
- Intégrer vos actions personnalisées dans des workflows
  existants
- Choisir le type d'action le plus adapté à un besoin donné
