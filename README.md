# Lab 7 — Analyse de la qualité avec SonarQube

Copie de consultation du [projet publié](https://github.com/KOSYSH/mon-app-qualite). Les captures proviennent de la démonstration de ce projet.

## Démarrer SonarQube

**Figure 01 — Configuration du conteneur SonarQube.** La configuration Compose lance SonarQube sur le port 9000.

![Configuration du conteneur SonarQube](captures/01-compose.png)

**Figure 02 — Conteneur et statut SonarQube dans le terminal de VS Code.** Sur ce poste, Podman Compose démarre le conteneur. SonarQube répond avec le statut `UP`.

![Conteneur et statut SonarQube dans le terminal de VS Code](captures/02-demarrage.png)

**Figure 03 — Page de connexion de SonarQube.** L’interface SonarQube est accessible en local.

![Page de connexion de SonarQube](captures/03-connexion.png)

**Figure 04 — Projet Mon Application Qualité dans SonarQube.** Le projet `mon-app-qualite` reçoit les résultats de l’analyse.

![Projet Mon Application Qualité dans SonarQube](captures/04-projet.png)

**Figure 05 — Jeton de projet dans SonarQube.** La page Security recense `token-ci-pipeline` comme jeton de projet. Le tableau permet de vérifier l’entrée sans afficher la valeur du jeton.

![Jeton de projet dans SonarQube](captures/05-jeton.png)

## Préparer et analyser l’application Java

**Figure 06 — Sources et tests du projet Maven.** Le projet Maven sépare le code Java et les tests dans deux dossiers.

![Sources et tests du projet Maven](captures/06-projet-java.png)

**Figure 07 — Configuration de SonarScanner.** SonarScanner utilise la clé du projet et les dossiers des sources, des tests et des classes compilées.

![Configuration de SonarScanner](captures/06-configuration.png)

**Figure 08 — Maven et SonarScanner dans VS Code.** Java, Maven et SonarScanner sont disponibles.

![Maven et SonarScanner dans VS Code](captures/07-outils.png)

**Figure 09 — Compilation et test Java dans VS Code.** Maven compile l’application, exécute le test et produit le rapport JaCoCo.

![Compilation et test Java dans VS Code](captures/08-compilation.png)

**Figure 10 — Analyse locale réussie dans VS Code.** Le scanner envoie le rapport à SonarQube et affiche le lien du projet.

![Analyse locale réussie dans VS Code](captures/09-analyse-locale.png)

**Figure 11 — Indicateurs avant les défauts dans SonarQube.** Avant les modifications volontaires, le seuil de qualité est validé et le nouveau code compte zéro problème.

![Indicateurs avant les défauts dans SonarQube](captures/10-indicateurs.png)

**Figure 12 — Conditions du seuil de qualité Sonar way.** Le seuil de qualité Sonar way vérifie les problèmes, la couverture et les duplications sur le nouveau code.

![Conditions du seuil de qualité Sonar way](captures/11-quality-gate.png)

## Exécuter l’analyse dans GitHub Actions

**Figure 13 — Configuration du workflow SonarQube sur GitHub.** Le workflow compile le projet et lance SonarQube. Sur GitHub Actions, le runner utilise son propre jeton d’analyse. Le workflow prévoit aussi le secret `SONAR_TOKEN` pour une instance configurée.

![Configuration du workflow SonarQube sur GitHub](captures/12-workflow.png)

**Figure 14 — Analyse SonarQube exécutée dans GitHub Actions.** Le journal du runner confirme que le scanner a envoyé le rapport.

![Analyse SonarQube exécutée dans GitHub Actions](captures/13-actions.png)

## Introduire les défauts demandés

**Figure 15 — Exemples de défauts ajoutés dans App.java.** Le code ajoute une division par zéro, un mot de passe fictif en clair et des variables inutilisées.

![Exemples de défauts ajoutés dans App.java](captures/14-exemples-java.png)

**Figure 16 — Problèmes détectés dans le code Java.** Le profil Java par défaut signale le mot de passe fictif en clair.

![Problèmes détectés dans le code Java](captures/14-problemes.png)

**Figure 17 — Indicateurs SonarQube après les défauts.** Le seuil de qualité échoue et la couverture passe de 77,8 % à 25,0 %.

![Indicateurs SonarQube après les défauts](captures/15-apres-defauts.png)

**Figure 18 — Exécution GitHub Actions après le push des défauts.** Le push du code modifié déclenche une nouvelle analyse dans GitHub Actions.

![Exécution GitHub Actions après le push des défauts](captures/16-actions-defauts.png)
