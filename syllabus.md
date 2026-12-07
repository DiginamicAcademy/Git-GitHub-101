# Syllabus : Git et GitHub 101

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Git et GitHub 101 |
| Titres RNCP visés | RNCP37873, TP - Concepteur développeur d'applications, niveau 6, certificateur MINISTERE DU TRAVAIL ET DES SOLIDARITES<br>RNCP37674, TP - Développeur web et web mobile, niveau 5, certificateur MINISTERE DU TRAVAIL ET DES SOLIDARITES<br>RNCP40573, Expert en informatique et systèmes d'information, niveau 7, certificateur 3W ACADEMY |
| Blocs optionnels visés | Aucun |
| Durée | 3 h 30 (0,5 jour) |
| Mode de déroulement | Mixte : présentiel, distanciel ou les deux |
| Encadrement | Formateur ou formatrice |
| Version du cours | v1.0.2 |
| Mise à jour | 7 décembre 2026 |

## 2. Public visé

Le module s'adresse aux apprenants inscrits dans un parcours de formation préparant l'un des titres professionnels suivants :

- RNCP37873, TP - Concepteur développeur d'applications, niveau 6, MINISTERE DU TRAVAIL ET DES SOLIDARITES ;
- RNCP37674, TP - Développeur web et web mobile, niveau 5, MINISTERE DU TRAVAIL ET DES SOLIDARITES ;
- RNCP40573, Expert en informatique et systèmes d'information, niveau 7, 3W ACADEMY.

Aucun bloc optionnel n'est visé : le module concerne l'ensemble des apprenants de ces parcours.

## 3. Prérequis

- Être à l'aise avec un terminal (bash, zsh ou PowerShell).
- Disposer d'un éditeur de texte (Visual Studio Code ou autre).
- Disposer des droits nécessaires pour installer un logiciel sur sa machine.
- Disposer d'une adresse e-mail pour créer un compte GitHub gratuit.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce module, l'apprenant sait :

1. Expliquer ce qu'est un gestionnaire de versions distribué, et la différence entre Git et GitHub.
2. Installer et configurer Git sur Windows, macOS ou Linux.
3. Créer un dépôt, enregistrer des modifications en commits et consulter l'historique.
4. Créer des branches, les fusionner et résoudre un conflit.
5. Relier un dépôt local à GitHub, pousser, récupérer et cloner.
6. Proposer une modification par pull request et la faire relire.

### Contribution au bloc

Le module travaille les compétences suivantes.

**RNCP37873, TP - Concepteur développeur d'applications (niveau 6, MINISTERE DU TRAVAIL ET DES SOLIDARITES), bloc BC01 "Développer une application sécurisée"**

- Installer et configurer son environnement de travail en fonction du projet.
- Contribuer à la gestion d'un projet informatique.

**RNCP37674, TP - Développeur web et web mobile (niveau 5, MINISTERE DU TRAVAIL ET DES SOLIDARITES), bloc BC01 "Développer la partie front-end d'une application web ou web mobile sécurisée"**

- Installer et configurer son environnement de travail en fonction du projet web ou web mobile.

Le titre RNCP40573, Expert en informatique et systèmes d'information, figure parmi les titres visés ; aucune compétence de ses blocs n'est travaillée par ce module.

## 5. Programme

Le module se déroule sur une demi-journée, le matin, de 9h00 à 12h30, soit 3 h 30. La pause déjeuner s'étend de 12h30 à 13h30. Chaque séquence s'appuie sur la précédente ; les exercices se font sur la machine de l'apprenant, dans le dépôt `exo-git` créé au chapitre 03.

| Horaire | Durée | Séquence | Contenu et modalité |
|---|---|---|---|
| 9h00 - 9h10 | 10 min | Accueil | Vérification des prérequis et de l'accès à un compte GitHub, création du compte si nécessaire ; présentation du parcours. |
| 9h10 - 9h25 | 15 min | 01. Pourquoi Git ? | Gestion de versions, modèle distribué, vocabulaire, Git et GitHub ; questions de vérification des acquis. |
| 9h25 - 9h50 | 25 min | 02. Installer et configurer Git | Installation sur Windows, macOS ou Linux ; identité, branche par défaut, comportement de `git pull`, éditeur, fins de ligne ; vérification de la configuration. Démonstration et mise en pratique. |
| 9h50 - 10h30 | 40 min | 03. Premiers commits | Les trois zones, `init`, `status`, `add`, `commit`, `log`, `diff`, `.gitignore`, annulation ; exercice `exo-git`. |
| 10h30 - 10h45 | 15 min | Pause | |
| 10h45 - 11h25 | 40 min | 04. Branches et fusions | `branch`, `switch`, `merge`, avance rapide et commit de fusion, résolution de conflit ; exercice sur `exo-git`. |
| 11h25 - 11h55 | 30 min | 05. Travailler avec GitHub | Compte et authentification à deux facteurs, accès HTTPS ou SSH, GitHub CLI, `remote`, `push`, `fetch`, `pull`, `clone` ; exercice de publication et de clonage. |
| 11h55 - 12h20 | 25 min | 06. Collaborer avec les pull requests | GitHub Flow, pull request, relecture, méthodes de fusion, fork ; exercice ticket et pull request, possiblement en binôme. |
| 12h20 - 12h30 | 10 min | Synthèse | Aide-mémoire, ressources et questions. |
| | **3 h 30** | | |

## 6. Méthodes pédagogiques

- Alternance d'apports courts, de démonstrations et d'exercices sur machine à chaque chapitre.
- Progression cumulative : chaque chapitre réutilise le dépôt `exo-git` laissé par le précédent.
- Exercices corrigés dans le support et questions de vérification des acquis.
- Chapitre 06 réalisable seul ou en binôme, pour mettre en pratique la relecture et la collaboration.
- Aide-mémoire regroupant les commandes du cours, utilisable pendant et après la formation.
- La formation est animée par un formateur ou une formatrice ; elle peut se dérouler en présentiel, en distanciel ou en mode mixte.

## 7. Moyens

- Support de cours en Markdown : six chapitres, un aide-mémoire et des diapositives.
- Une machine avec droits d'installation, un terminal, un éditeur de texte et une connexion internet.
- Un compte GitHub gratuit, créé si nécessaire pendant la formation.
- La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. En présentiel, le formateur ou la formatrice intervient sur place ; en distanciel, il ou elle accompagne à distance.
- Versions de référence du cours : Git 2.56, Git for Windows 2.56 et GitHub CLI 2.x, vérifiées le 7 octobre 2026.

## 8. Modalités d'évaluation

L'évaluation est formative. Elle repose sur la réalisation des exercices des chapitres 02 à 06 et sur l'analyse de leurs corrections, ainsi que sur les questions de vérification des acquis du chapitre 01.

Les productions attendues sont un dépôt `exo-git` avec des commits, des branches fusionnées et un conflit résolu, un dépôt publié sur GitHub puis cloné, et une pull request relue et fusionnée.

## 9. Accessibilité

Les supports sont des fichiers Markdown et des diapositives, consultables hors ligne ; les commandes sont fournies en texte copiable. Les exercices se déroulent sur la machine de l'apprenant.

La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. Les besoins d'adaptation (rythme, supports, assistance) sont examinés avec l'organisme de formation.

## 10. Ressources

### Chapitres et travaux pratiques

**Chapitre 01, Pourquoi Git ?**
Résumé : le chapitre expose le problème du versionnement sans outil, le modèle distribué de Git, le vocabulaire (dépôt, commit, branche, HEAD, remote, fusion, pull request) et la distinction entre Git et GitHub.
Portée pédagogique : il fonde l'objectif 1, "Expliquer ce qu'est un gestionnaire de versions distribué, et la différence entre Git et GitHub", en donnant les notions que les chapitres suivants mettent en pratique.

**Chapitre 02, Installer et configurer Git**
Résumé : installation de Git sous Windows, macOS et Linux, puis configuration de l'identité, de la branche par défaut, du comportement de `git pull`, de l'éditeur et des fins de ligne, avec vérification des réglages.
Portée pédagogique : il réalise l'objectif 2, "Installer et configurer Git sur Windows, macOS ou Linux", et prépare un environnement de travail conforme aux exercices.

**Chapitre 03, Premiers commits**
Résumé : les trois zones de Git, la création d'un dépôt, le cycle `status`, `add`, `commit`, les commandes `log` et `diff`, le fichier `.gitignore` et les annulations ; le chapitre se termine par l'exercice du dépôt `exo-git`.
Portée pédagogique : il couvre l'objectif 3, "Créer un dépôt, enregistrer des modifications en commits et consulter l'historique", et fournit le dépôt de travail réutilisé par la suite.

**Chapitre 04, Branches et fusions**
Résumé : création et changement de branche, fusion avec avance rapide ou commit de fusion, lecture des marqueurs de conflit et résolution d'un conflit ; l'exercice prolonge `exo-git`.
Portée pédagogique : il réalise l'objectif 4, "Créer des branches, les fusionner et résoudre un conflit".

**Chapitre 05, Travailler avec GitHub**
Résumé : création du compte et authentification à deux facteurs, accès HTTPS ou SSH, GitHub CLI, déclaration d'un dépôt distant, `push`, `fetch`, `pull` et `clone` ; l'exercice publie puis clone `exo-git`.
Portée pédagogique : il réalise l'objectif 5, "Relier un dépôt local à GitHub, pousser, récupérer et cloner".

**Chapitre 06, Collaborer avec les pull requests**
Résumé : GitHub Flow, ouverture d'une pull request, relecture, méthodes de fusion, protection de la branche principale et fork ; l'exercice associe un ticket, une branche et une pull request.
Portée pédagogique : il réalise l'objectif 6, "Proposer une modification par pull request et la faire relire", et remet en situation l'objectif 5.

**Travaux pratiques, le dépôt `exo-git`**
Résumé : les exercices des chapitres 03 à 06 construisent un dépôt `exo-git` avec un fichier `notes.md`, y enregistrent des commits, créent et fusionnent des branches, provoquent et résolvent un conflit, publient le dépôt sur GitHub, le clonent et ouvrent une pull request relue puis fusionnée.
Portée pédagogique : ils mettent en pratique les objectifs 3 à 6 dans un projet continu, avec des corrections détaillées dans le support.

**Aide-mémoire**
Résumé : une page regroupe les commandes de configuration, de commits, d'annulation, de branches, de dépôts distants et de GitHub CLI.
Portée pédagogique : il sert de référence pendant les exercices et après la formation, en consolidant les objectifs 2 à 5.

**Diapositives**
Résumé : elles reprennent le parcours et les points clés des six chapitres pour l'animation de la formation.
Portée pédagogique : elles soutiennent la présentation des objectifs 1 à 6 et servent de support aux démonstrations.

### Références

- Support du cours : dépôt [Git-GitHub-101](https://github.com/DiginamicAcademy/Git-GitHub-101).
- Documentation de Git : [git-scm.com/docs](https://git-scm.com/docs).
- Pro Git, livre de référence en français : [git-scm.com/book/fr/v2](https://git-scm.com/book/fr/v2).
- Documentation de GitHub : [docs.github.com/fr](https://docs.github.com/fr).
- Manuel de la GitHub CLI : [cli.github.com/manual](https://cli.github.com/manual/).
- Modèles de `.gitignore` : [github.com/github/gitignore](https://github.com/github/gitignore).
- Changements prévus pour Git 3.0 : [git-scm.com/docs/BreakingChanges](https://git-scm.com/docs/BreakingChanges).
- Fiches France Compétences : [RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/), [RNCP37674](https://www.francecompetences.fr/recherche/rncp/37674/), [RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/).

## 11. Mise à jour

- Dernière mise à jour : 7 décembre 2026.
- Version du cours : v1.0.2.
- Référentiel RNCP consulté le 7 décembre 2026 : fiches [RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/), [RNCP37674](https://www.francecompetences.fr/recherche/rncp/37674/), [RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/).
