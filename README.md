# TP DevOps — Jenkins Multibranch Pipeline

**Réalisé par :** Saad TMIMI  
**Établissement :** EMSI — École Marocaine des Sciences de l'Ingénieur  
**Module :** DevOps  
**Année universitaire :** 2026–2027

---

## 1. Présentation du projet

Ce projet consiste à mettre en place un pipeline CI/CD avec Jenkins en utilisant le type **Multibranch Pipeline**.

L'objectif est d'automatiser la compilation, l'exécution des tests unitaires et la génération du package d'une application Java Maven, tout en permettant à Jenkins de détecter et de construire automatiquement les différentes branches du dépôt GitHub.

## 2. Technologies utilisées

- **Java 17** : langage de programmation.
- **Maven 3.9.11** : gestion des dépendances et automatisation du build.
- **JUnit 5** : tests unitaires.
- **Git et GitHub** : gestion du code source et des branches.
- **Jenkins 2.528.2** : automatisation du pipeline CI/CD.
- **Docker** : environnement d'exécution de Jenkins.
- **Eclipse Enterprise** : environnement de développement.

## 3. Structure du projet

```text
MultiBranchPipeLine-TMIMI-SAAD/
│
├── docs/
│   └── screenshots/
│       ├── 01-multibranch-overview.png
│       ├── 02-branch-indexing.png
│       ├── 03-main-build.png
│       ├── 04-develop-build.png
│       ├── 05-console-output.png
│       ├── 06-multibranch-configuration.png
│       ├── 07-github-repository.png
│       └── 08-eclipse-maven-test.png
│
├── src/
│   ├── main/java/
│   └── test/java/
│
├── Jenkinsfile
├── pom.xml
├── .gitignore
└── README.md
```

## 4. Gestion des branches Git

Le dépôt GitHub contient deux branches :

- **main** : branche principale du projet.
- **develop** : branche de développement.

Jenkins analyse automatiquement le dépôt GitHub et recherche les branches contenant un fichier `Jenkinsfile`.

## 5. Configuration du Jenkins Multibranch Pipeline

Un job de type **Multibranch Pipeline** a été créé dans Jenkins.

Les paramètres principaux sont :

- **Nom du job :** MultiBranchPipeLine-TMIMI-SAAD
- **Source :** Git
- **Repository URL :** https://github.com/kaonashi021/MultiBranchPipeLine-TMIMI-SAAD.git
- **Credentials :** Aucun (dépôt public)
- **Branch Discovery :** Discover branches
- **Script Path :** Jenkinsfile
- **Scan périodique :** activé avec un intervalle d'une minute.

Jenkins a détecté les branches `main` et `develop` et a trouvé le fichier `Jenkinsfile` dans chacune d'elles.

## 6. Étapes du pipeline

Le pipeline est défini dans le fichier `Jenkinsfile` et comporte quatre étapes principales :

| Étape | Commande | Description |
|---|---|---|
| Checkout | `checkout scm` | Récupération du code source |
| Build | `mvn clean compile` | Nettoyage et compilation |
| Test | `mvn test` | Exécution des tests unitaires |
| Package | `mvn package` | Génération du package JAR |

À la fin de l'exécution, Jenkins affiche un message de succès ou d'échec selon le résultat du pipeline.

## 7. Résultats et captures d'écran

### 7.1 Vue générale du Multibranch Pipeline

Jenkins affiche les deux branches détectées et leurs constructions.

![Vue générale du Multibranch Pipeline](docs/screenshots/01-multibranch-overview.png)

### 7.2 Détection des branches

Le journal d'indexation confirme la détection des branches `main` et `develop`, ainsi que la présence du fichier `Jenkinsfile`.

![Journal de détection des branches](docs/screenshots/02-branch-indexing.png)

### 7.3 Exécution de la branche main

La première construction de la branche `main` s'est terminée avec succès.

![Résultat du build main](docs/screenshots/03-main-build.png)

### 7.4 Exécution de la branche develop

La première construction de la branche `develop` s'est également terminée avec succès.

![Résultat du build develop](docs/screenshots/04-develop-build.png)

### 7.5 Console Output

La console permet de suivre les différentes étapes d'exécution du pipeline et de vérifier le résultat final.

![Console Output Jenkins](docs/screenshots/05-console-output.png)

### 7.6 Configuration du Multibranch Pipeline

Cette capture présente la configuration de la source Git et le chemin du fichier Jenkinsfile.

![Configuration Jenkins](docs/screenshots/06-multibranch-configuration.png)

### 7.7 Dépôt GitHub

Le dépôt contient le code source, le fichier Jenkinsfile et les autres fichiers nécessaires au projet.

![Dépôt GitHub](docs/screenshots/07-github-repository.png)

### 7.8 Vérification Maven dans Eclipse

Le projet a également été testé localement avec Maven dans Eclipse.

Résultat : **5 tests exécutés, 0 échec, 0 erreur.**

![Résultat Maven dans Eclipse](docs/screenshots/08-eclipse-maven-test.png)

## 8. Conclusion

Ce TP a permis de mettre en pratique l'intégration continue avec Jenkins à travers un Multibranch Pipeline.

La détection automatique des branches `main` et `develop` a été réalisée avec succès. Les deux pipelines ont été exécutés sans erreur.

Ce travail a permis de mieux comprendre l'intégration entre GitHub, Maven et Jenkins, ainsi que l'automatisation des étapes de compilation, de test et de packaging d'une application Java.