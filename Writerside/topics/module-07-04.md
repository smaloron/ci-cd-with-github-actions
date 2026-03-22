# Scan de sécurité avec Trivy

## Introduction

Imaginez que vous envoyez un colis à un ami. Avant l'expédition,
le service de livraison passe le colis au scanner pour vérifier
qu'il ne contient rien de dangereux. Si un objet suspect est
détecté, le colis est retenu. C'est exactement le rôle du scan
de sécurité dans votre pipeline : vérifier que l'image Docker ne
contient pas de vulnérabilités connues avant de la déployer en
production.

Dans cette partie, vous allez intégrer Trivy, un scanner de
sécurité open source, dans votre pipeline CI/CD. Vous apprendrez
à bloquer un déploiement quand des failles critiques sont
détectées et à exploiter les rapports de sécurité directement
dans GitHub.

## Pourquoi scanner ses images Docker

Avez-vous déjà vérifié combien de dépendances votre application
utilise réellement ? Un projet Node.js typique embarque des
centaines de packages dans son `node_modules`. Chacun de ces
packages, ainsi que les bibliothèques système de l'image de base
(Debian, Alpine), peut contenir des vulnérabilités publiées dans
des bases de données comme CVE (Common Vulnerabilities and
Exposures).

Le problème, c'est que ces vulnérabilités sont invisibles au
quotidien. Votre application fonctionne parfaitement, les tests
passent, mais une bibliothèque embarquée contient une faille
permettant une exécution de code à distance. Sans scan
automatisé, vous ne le saurez probablement qu'après une attaque.

Trivy est un scanner qui analyse une image Docker couche par
couche. Il inspecte les packages système (apt, apk), les
dépendances applicatives (npm, pip, gem), et compare chaque
version trouvée à une base de données de vulnérabilités
régulièrement mise à jour. Il classe les résultats par sévérité :
CRITICAL, HIGH, MEDIUM, LOW et UNKNOWN.

```mermaid
flowchart TD
    I["Image Docker<br/>ghcr.io/org/app@sha256:..."]
    I --> L1["Couche OS<br/>(Debian, Alpine)"]
    I --> L2["Couche dépendances<br/>(node_modules)"]
    I --> L3["Couche application<br/>(code source)"]

    L1 --> T["Trivy"]
    L2 --> T
    L3 --> T

    T --> R["Rapport"]
    R --> C["CRITICAL: 0"]
    R --> H["HIGH: 2"]
    R --> M["MEDIUM: 5"]

    H --> D{"Seuil dépassé ?"}
    D -->|Oui| F["Pipeline bloqué"]
    D -->|Non| P["Pipeline continue"]
```

## Le job de scan dans le pipeline

Le scan s'exécute après le build et push, car il a besoin de
l'image publiée dans le registre. Il utilise le digest (et non le
tag) pour garantir qu'il scanne exactement l'image qui vient
d'être construite.

```yaml
  security:
    name: Scan de sécurité
    needs: build
    runs-on: ubuntu-latest
    permissions:
      security-events: write
    steps:
      - name: Checkout du code
        uses: actions/checkout@v6

      - name: Scanner l'image avec Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: >-
            ghcr.io/${{ github.repository
            }}@${{ needs.build.outputs.image_digest }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'

      - name: Uploader les résultats
        if: always()
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: 'trivy-results.sarif'
```

Analysons chaque paramètre du step Trivy :

- `image-ref` : la référence complète de l'image, avec le digest
  (`@sha256:...`) plutôt qu'un tag. C'est l'application directe
  du principe de l'artefact immuable.
- `format: 'sarif'` : le format SARIF (Static Analysis Results
  Interchange Format) est un standard reconnu par GitHub. Il
  permet d'afficher les résultats dans l'onglet Security du
  dépôt.
- `output` : le fichier où écrire le rapport.
- `severity: 'CRITICAL,HIGH'` : seules les vulnérabilités de
  niveau CRITICAL et HIGH sont prises en compte.
- `exit-code: '1'` : si au moins une vulnérabilité correspondant
  au filtre de sévérité est trouvée, le step retourne un code
  d'erreur 1, ce qui fait échouer le job et bloque le pipeline.

Le step d'upload SARIF utilise `if: always()` pour envoyer les
résultats à GitHub même si le scan a trouvé des vulnérabilités
(et donc échoué). Sans cela, le rapport ne serait jamais visible
dans l'onglet Security quand le scan échoue, ce qui est
précisément le moment où vous en avez le plus besoin.

### Exemple pratique {id="exemple-pratique-trivy-output"}

Voici un exemple de sortie Trivy dans les logs du workflow quand
des vulnérabilités sont détectées :

```text
ghcr.io/monorg/monapp@sha256:a1b2c3...
(debian 12.4)

Total: 3 (HIGH: 2, CRITICAL: 1)

+---------+------------------+----------+--------+
| Library | Vulnerability    | Severity | Status |
+---------+------------------+----------+--------+
| openssl | CVE-2024-XXXXX  | CRITICAL | fixed  |
| curl    | CVE-2024-YYYYY  | HIGH     | fixed  |
| zlib    | CVE-2024-ZZZZZ  | HIGH     | fixed  |
+---------+------------------+----------+--------+
```

La colonne "Status" indique si une version corrigée existe. Si le
statut est "fixed", cela signifie qu'une mise à jour de l'image
de base ou du package résoudrait le problème. Si le statut est
"not fixed", la vulnérabilité n'a pas encore de correctif
disponible.

Dans l'onglet Security du dépôt GitHub, les résultats SARIF
apparaissent sous forme d'alertes avec le détail de chaque
vulnérabilité, le score CVSS, et des recommandations de
correction.

### Exercice 1

Votre équipe décide que seules les vulnérabilités CRITICAL
doivent bloquer le pipeline. Les vulnérabilités HIGH doivent
être signalées dans le rapport, mais ne doivent pas empêcher le
déploiement. Comment modifiez-vous la configuration du step
Trivy ?

#### Correction exercice 1 {collapsible="true"}

Il faut distinguer deux configurations : le filtre de sévérité
pour le rapport et le filtre pour le blocage.

La solution la plus propre est d'utiliser deux steps Trivy
séparés :

```yaml
# Step 1 : rapport complet (ne bloque pas)
- name: Rapport de sécurité complet
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: >-
      ghcr.io/${{ github.repository
      }}@${{ needs.build.outputs.image_digest }}
    format: 'sarif'
    output: 'trivy-results.sarif'
    severity: 'CRITICAL,HIGH'
    exit-code: '0'

# Step 2 : vérification bloquante
- name: Vérifier les vulnérabilités critiques
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: >-
      ghcr.io/${{ github.repository
      }}@${{ needs.build.outputs.image_digest }}
    format: 'table'
    severity: 'CRITICAL'
    exit-code: '1'

# Step 3 : upload du rapport complet
- name: Uploader les résultats
  if: always()
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: 'trivy-results.sarif'
```

Le premier step génère le rapport SARIF complet (CRITICAL et
HIGH) avec `exit-code: '0'` pour ne jamais bloquer. Le deuxième
step vérifie uniquement les CRITICAL avec `exit-code: '1'` pour
bloquer si nécessaire. Le format `table` suffit pour ce step car
le rapport SARIF est déjà généré par le premier.

## Gérer les faux positifs et les exceptions

Dans la pratique, certaines vulnérabilités détectées par Trivy
ne sont pas exploitables dans votre contexte. Par exemple, une
faille dans un serveur SSH n'est pas pertinente si votre
conteneur n'expose pas SSH. Trivy permet de gérer ces cas avec
un fichier `.trivyignore`.

```text
# .trivyignore
# Faille SSH non pertinente (pas de serveur SSH)
CVE-2024-XXXXX

# En attente du correctif upstream, suivi dans
# le ticket JIRA PROJ-1234
CVE-2024-YYYYY
```

Chaque ligne contient un identifiant CVE à ignorer. Les
commentaires (lignes commençant par `#`) permettent de documenter
la raison de l'exception. C'est une bonne pratique essentielle :
une exception sans justification est une dette de sécurité
invisible.

Pour que Trivy prenne en compte ce fichier, ajoutez le paramètre
`trivyignores` :

```yaml
- name: Scanner l'image avec Trivy
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: >-
      ghcr.io/${{ github.repository
      }}@${{ needs.build.outputs.image_digest }}
    format: 'sarif'
    output: 'trivy-results.sarif'
    severity: 'CRITICAL,HIGH'
    exit-code: '1'
    trivyignores: '.trivyignore'
```

<warning>

Un fichier `.trivyignore` mal géré peut masquer de vraies
vulnérabilités. Révisez-le régulièrement et supprimez les
exceptions obsolètes. Chaque entrée doit être justifiée par un
commentaire.

</warning>

### Exercice 2

Votre pipeline utilise une image de base `node:20-alpine`. Vous
constatez que Trivy remonte systématiquement une vulnérabilité
HIGH sur le package `busybox` d'Alpine, pour laquelle aucun
correctif n'est disponible (`Status: not fixed`). Cette
vulnérabilité concerne une fonctionnalité de `busybox` que votre
application n'utilise pas.

Que faites-vous pour débloquer le pipeline sans compromettre la
sécurité ? Décrivez les étapes et les fichiers à modifier.

#### Correction exercice 2 {collapsible="true"}

La démarche en trois étapes :

**1. Documenter la décision** : créez ou mettez à jour le
fichier `.trivyignore` à la racine du dépôt :

```text
# .trivyignore
# Vulnérabilité busybox (CVE-2024-ZZZZZ)
# - Sévérité : HIGH
# - Statut : not fixed (pas de correctif Alpine)
# - Impact : fonctionnalité awk de busybox
# - Justification : notre conteneur n'utilise pas awk
# - Date d'ajout : 2026-03-15
# - Ticket de suivi : PROJ-567
CVE-2024-ZZZZZ
```

**2. Ajouter le paramètre dans le workflow** :

```yaml
- name: Scanner l'image avec Trivy
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: >-
      ghcr.io/${{ github.repository
      }}@${{ needs.build.outputs.image_digest }}
    trivyignores: '.trivyignore'
    format: 'sarif'
    output: 'trivy-results.sarif'
    severity: 'CRITICAL,HIGH'
    exit-code: '1'
```

**3. Planifier une revue** : ajoutez une tâche récurrente
(mensuelle) pour revoir le fichier `.trivyignore`. Si un
correctif est devenu disponible, retirez l'exception et mettez à
jour l'image de base.

## Exercice final

Vous êtes en charge de la sécurité d'un pipeline qui construit
trois images Docker (API, Worker, Frontend). Chaque image est
construite par un job séparé.

Écrivez un job `security` qui :

1. Scanne les trois images en utilisant une matrice
2. Bloque le pipeline si une vulnérabilité CRITICAL est trouvée
   sur l'une des images
3. Uploade un rapport SARIF distinct pour chaque image
4. Utilise le fichier `.trivyignore` du dépôt

Les outputs des trois jobs de build sont : `build-api.outputs.image_digest`,
`build-worker.outputs.image_digest` et
`build-frontend.outputs.image_digest`. Les noms d'images sont
respectivement `ghcr.io/org/api`, `ghcr.io/org/worker` et
`ghcr.io/org/frontend`.

### Correction exercice final {collapsible="true"}

```yaml
security:
  name: "Scan ${{ matrix.service }}"
  needs: [build-api, build-worker, build-frontend]
  runs-on: ubuntu-latest
  permissions:
    security-events: write
  strategy:
    matrix:
      include:
        - service: api
          image: ghcr.io/org/api
          digest: >-
            ${{ needs.build-api.outputs.image_digest
            }}
        - service: worker
          image: ghcr.io/org/worker
          digest: >-
            ${{ needs.build-worker.outputs
            .image_digest }}
        - service: frontend
          image: ghcr.io/org/frontend
          digest: >-
            ${{ needs.build-frontend.outputs
            .image_digest }}
    fail-fast: false
  steps:
    - name: Checkout du code
      uses: actions/checkout@v6

    - name: "Scanner ${{ matrix.service }}"
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: >-
          ${{ matrix.image }}@${{ matrix.digest }}
        format: 'sarif'
        output: >-
          trivy-${{ matrix.service }}.sarif
        severity: 'CRITICAL'
        exit-code: '1'
        trivyignores: '.trivyignore'

    - name: Uploader les résultats
      if: always()
      uses: github/codeql-action/upload-sarif@v3
      with:
        sarif_file: >-
          trivy-${{ matrix.service }}.sarif
        category: >-
          trivy-${{ matrix.service }}
```

**Points clés de cette correction** :

1. La matrice `include` associe chaque service à son image et
   son digest. C'est plus lisible qu'une matrice croisée.

2. `fail-fast: false` garantit que les trois scans s'exécutent
   même si l'un d'eux échoue. On veut le rapport complet de
   toutes les images, pas seulement la première en erreur.

3. Les fichiers SARIF ont des noms distincts
   (`trivy-api.sarif`, `trivy-worker.sarif`, etc.) et des
   catégories distinctes pour l'upload. Sans la `category`,
   GitHub écraserait les résultats précédents.

4. Le paramètre `category` dans `upload-sarif` est essentiel
   quand on uploade plusieurs fichiers SARIF dans le même
   workflow. Il permet à GitHub de distinguer les résultats
   dans l'onglet Security.

## Conclusion de la partie

Vous savez désormais intégrer un scan de sécurité automatisé dans
votre pipeline. Trivy analyse vos images couche par couche, et
le format SARIF s'intègre nativement dans l'onglet Security de
GitHub. Vous maîtrisez aussi la gestion des exceptions avec
`.trivyignore`, en comprenant l'importance de documenter et
revisiter ces exclusions. L'image est construite, scannée et
validée : il est temps de la déployer.
