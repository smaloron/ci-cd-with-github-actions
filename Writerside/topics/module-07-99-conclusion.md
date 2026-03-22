# Conclusion

Au cours de ce module, vous avez construit un pipeline CI/CD
complet, étape par étape, en comprenant le rôle et la logique de
chaque maillon de la chaîne. Vous avez commencé par l'architecture
d'ensemble et le principe du fail fast, puis vous avez implémenté
chaque job : lint, tests avec services conteneurisés, build et
push vers GHCR, scan de sécurité Trivy, et déploiement
automatique via Docker Compose sur un runner auto-hébergé.

Ce n'est pas un exercice académique : le pipeline que vous avez
construit est directement applicable dans un contexte
professionnel. Les variantes que vous rencontrerez en entreprise
(registres différents, outils de scan alternatifs, orchestrateurs
plus complexes) suivent les mêmes principes fondamentaux.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Pourquoi le job de lint est-il placé en première
position dans le pipeline ?

A. Parce que le lint est alphabétiquement avant "test"
B. Parce que c'est la vérification la plus rapide et la moins
   coûteuse en ressources
C. Parce que GitHub Actions exige cet ordre
D. Parce que le lint a besoin des résultats des tests

**Question 2** : Quel paramètre de `docker/build-push-action`
permet d'accélérer les builds en stockant les couches Docker
entre les exécutions ?

- A. `speed-mode: fast`
- B. `layers: cached`
- C. `cache-from: type=gha` et `cache-to: type=gha,mode=max`
- D. `docker-cache: enabled`

**Question 3** : Pourquoi scanner l'image Docker par son digest
plutôt que par son tag ?

- A. Le digest est plus court et plus facile à lire
- B. Le tag pourrait pointer vers une image différente de celle
   qui vient d'être construite
- C. Trivy ne supporte pas les tags
- D. Le digest est obligatoire pour GHCR

**Question 4** : Que signifie `cancel-in-progress: false` sur
le job de déploiement ?

- A. Le déploiement ne peut jamais être annulé
- B. Si un nouveau déploiement est déclenché, il attend que le
   précédent se termine au lieu de l'annuler
- C. Le job ignore les erreurs et continue toujours
- D. Le déploiement s'exécute sans vérification de concurrence

**Question 5** : Quel est le rôle du health check
post-déploiement ?

- A. Vérifier que le runner auto-hébergé fonctionne
- B. Tester la connexion entre GitHub et le serveur
- C. Confirmer que l'application déployée répond correctement
- D. Valider le certificat SSL du serveur

### Questions ouvertes

**Question 1** : Expliquez le concept d'artefact immuable et
pourquoi il est important dans un pipeline CI/CD. Donnez un
exemple concret de problème qui peut survenir si ce principe
n'est pas respecté.

**Question 2** : Votre pipeline déploie automatiquement chaque
push sur `main`. Un collègue propose de supprimer l'approbation
manuelle sur l'environnement `production` pour gagner du temps.
Quels sont les arguments pour et contre cette proposition ?

**Question 3** : Décrivez les étapes que vous suivriez pour
diagnostiquer un pipeline qui échoue systématiquement au job de
scan Trivy, alors que l'image fonctionnait correctement la
semaine dernière.

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

Le lint est la vérification la plus rapide (quelques secondes)
et la moins coûteuse. Le principe du fail fast impose de placer
les vérifications légères en premier pour éviter de consommer
des ressources inutilement si le code ne respecte même pas les
conventions de base.

#### Réponse 2 : **C**

Les paramètres `cache-from: type=gha` et
`cache-to: type=gha,mode=max` activent le cache natif de GitHub
Actions pour les couches Docker. Le mode `max` cache toutes les
couches intermédiaires, pas seulement les couches finales.

#### Réponse 3 : **B**

Un tag (comme `main` ou `latest`) est un pointeur mouvant qui
peut être réassigné à une image différente. Le digest est un hash
SHA256 immuable qui identifie exactement le contenu de l'image.
Scanner par digest garantit que l'on valide exactement l'image
construite au step précédent.

#### Réponse 4 : **B**

Avec `cancel-in-progress: false`, si un nouveau job de
déploiement est déclenché alors qu'un autre est en cours, le
nouveau job attend. Avec `true`, le job en cours serait annulé,
ce qui pourrait laisser l'application dans un état incohérent.

#### Réponse 5 : **C**

Le health check envoie une requête HTTP à l'endpoint `/health`
de l'application après le déploiement. Si l'application ne
répond pas correctement (crash au démarrage, erreur de
configuration), le step échoue et le job est marqué comme raté,
alertant l'équipe.

### Réponses aux questions ouvertes

#### Réponse 1

Un artefact immuable est un livrable (ici, une image Docker)
qui est construit une seule fois et déployé partout sans
modification. Son identité est garantie par un digest SHA256.
Ce principe garantit que ce qui a été testé et scanné est
exactement ce qui tourne en production.

Si ce principe n'est pas respecté, par exemple en reconstruisant
l'image entre le scan et le déploiement, une dépendance pourrait
être mise à jour entre les deux builds. L'image scannée et
validée ne serait alors pas la même que celle déployée, rendant
le scan inutile. Pire, une nouvelle vulnérabilité ou un bug
pourrait être introduit silencieusement.

#### Réponse 2

Arguments pour supprimer l'approbation : gain de temps dans le
cycle de déploiement, réduction du délai entre le merge et la
mise en production, moins de friction pour les développeurs.
C'est l'approche du déploiement continu pur.

Arguments contre : l'approbation est un dernier filet de
sécurité humain. Elle permet de vérifier le contexte
(déploiement en fin de journée un vendredi, période de gel,
changement sensible). Elle protège contre les merges
accidentels. Elle est particulièrement importante quand le
pipeline ne couvre pas 100 % des scénarios de test.

Un compromis courait est de garder l'approbation pour la
production mais de la supprimer pour le staging, permettant de
tester en continu tout en gardant un contrôle humain avant la
production.

#### Réponse 3

Les étapes de diagnostic sont les suivantes. Commencer par lire
les logs du job Trivy dans l'onglet Actions pour identifier les
vulnérabilités détectées. Vérifier si les CVE signalées sont
nouvelles (publiées récemment) en consultant la base CVE.
Vérifier si l'image de base a été mise à jour récemment (une
nouvelle version de `node:20-alpine` pourrait embarquer des
packages différents). Tenter de reproduire le scan localement
avec `trivy image <nom-image>`. Si les vulnérabilités sont des
faux positifs ou non pertinentes, les ajouter au fichier
`.trivyignore` avec une justification documentée. Si elles sont
légitimes, mettre à jour l'image de base ou les dépendances
concernées.

## Conclusion du module

### Ce que vous avez appris

Vous maîtrisez désormais la construction d'un pipeline CI/CD
complet avec GitHub Actions. Concrètement, vous savez :

- Concevoir l'architecture d'un pipeline en appliquant le
  principe du fail fast
- Mettre en place un lint automatisé avec ESLint et Prettier
- Exécuter des tests avec des services conteneurisés
  (PostgreSQL, Redis, MongoDB)
- Construire et publier des images Docker sur GHCR avec des tags
  traçables
- Intégrer un scan de sécurité Trivy et exploiter les rapports
  SARIF
- Déployer automatiquement via Docker Compose sur un runner
  auto-hébergé
- Assembler toutes ces étapes en un workflow robuste avec des
  protections (concurrence, health check, timeouts, permissions
  minimales)

Ces compétences répondent directement aux objectifs du module :
vous pouvez expliquer chaque étape du pipeline, justifier son
ordre, et le mettre en oeuvre de manière autonome.

### Aller plus loin

Pour approfondir, vous pouvez explorer les pistes suivantes.
Le déploiement blue-green ou canary, qui permet de déployer
progressivement et de revenir en arrière sans interruption de
service. L'utilisation de Kubernetes au lieu de Docker Compose
pour les déploiements en production à grande échelle.
L'intégration de tests de performance (load testing) dans le
pipeline. La mise en place de notifications avancées (Slack,
PagerDuty) avec des informations contextuelles riches.

### Conseils pour la pratique professionnelle

Commencez toujours par un pipeline simple et ajoutez des étapes
progressivement. Un pipeline qui fait `lint + test + deploy` est
infiniment mieux que pas de pipeline du tout. N'attendez pas que
le pipeline soit "parfait" pour le mettre en place. Traitez vos
fichiers de workflow comme du code de première classe : reviews
en PR, commentaires aux endroits non évidents, nommage explicite.
Et surtout, faites confiance à votre pipeline : s'il est vert,
déployez.

### Ressources complémentaires

- Documentation officielle GitHub Actions :
  https://docs.github.com/en/actions
- Documentation Docker Build Push Action :
  https://github.com/docker/build-push-action
- Documentation Trivy :
  https://aquasecurity.github.io/trivy
- GitHub Container Registry :
  https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
- Bonnes pratiques Dockerfile :
  https://docs.docker.com/build/building/best-practices/

### Mot de fin

Vous avez parcouru un long chemin depuis le premier
`echo "Hello, GitHub Actions !"`. Vous êtes désormais capable de
mettre en place la CI/CD d'un projet professionnel, de l'analyse
statique au déploiement en production. C'est une compétence
recherchée et valorisée dans le métier de concepteur développeur
d'applications. Continuez à pratiquer, à expérimenter, et à
améliorer vos pipelines --- chaque projet est une occasion
d'affiner votre expertise.
