# Mi-validation DevOps — AutoLoc API

Pipeline Jenkins (CI/CD) défini dans le `Jenkinsfile` à la racine du dépôt.

## Étapes du pipeline

| Étape | Commande |
|---|---|
| Checkout | `checkout scm` (récupère le code depuis le dépôt Git configuré dans le job) |
| Build | `mvn -B -DskipTests clean package` |
| Tests | `mvn -B test` (base H2 en mémoire, rapports JUnit publiés) |
| Docker Build | `docker build -t <user>/autoloc-api:<build> -t <user>/autoloc-api:latest .` (`<user>` = utilisateur Docker Hub du credential) |
| Docker Push | `docker login` puis `docker push` vers Docker Hub |

Un webhook GitHub (`githubPush()`) peut déclencher le pipeline à chaque push.

## Pré-requis Jenkins

- Outils (Administrer Jenkins → Tools) : **Maven3** et **JDK17**
- Credential **`dockerhub-mouhaned`** (Username with password : utilisateur Docker Hub de Mouhaned + access token `dckr_pat_...` Read & Write)
- L'utilisateur `jenkins` doit appartenir au groupe `docker`
- Job de type **Pipeline** → *Pipeline script from SCM* → Git → URL du dépôt, branche `main`, Script Path `Jenkinsfile`

## Corrections apportées au projet

- `pom.xml` : conflits de merge Git résolus, `java.version` 17, ajout de H2 (scope test)
- `application.properties` : conflit résolu, identifiants MySQL lus depuis `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`
- Suppression du package `tn.esprit.autoloc.autolocapi` (ancienne copie : deuxième classe main + entités JPA en double)
- Ajout de `src/test/resources/application.properties` (H2) pour que les tests passent sans MySQL
- Ajout de `Jenkinsfile`, `Dockerfile`, `.dockerignore`
