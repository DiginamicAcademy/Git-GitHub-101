# Syllabus — Git et GitHub 101

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Git et GitHub 101 |
| Titres RNCP visés | RNCP37873 — TP Concepteur développeur d'applications<br>RNCP37674 — TP Développeur web et web mobile<br>RNCP40573 — Expert en informatique et systèmes d'information |
| Blocs optionnels visés | Aucun |
| Durée | 3 h 30 (0,5 jour) |
| Version du cours | v1.0.0 |
| Mise à jour | 3 décembre 2026 |

## 2. Public visé

Le module s'adresse aux apprenants inscrits dans un parcours de formation préparant l'un des titres professionnels suivants :

- RNCP37873 — TP Concepteur développeur d'applications ;
- RNCP37674 — TP Développeur web et web mobile ;
- RNCP40573 — Expert en informatique et systèmes d'information.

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

Le module travaille les compétences suivantes, déclarées dans `RNCP.yaml` :

**RNCP37873 — TP Concepteur développeur d'applications, bloc BC01 « Développer une application sécurisée »**

- Installer et configurer son environnement de travail en fonction du projet.
- Contribuer à la gestion d'un projet informatique.

**RNCP37674 — TP Développeur web et web mobile, bloc BC01 « Développer la partie front-end d'une application web ou web mobile sécurisée »**

- Installer et configurer son environnement de travail en fonction du projet web ou web mobile.

## 5. Programme

Le module se déroule sur une demi-journée, soit 3 h 30. Chaque séquence s'appuie sur la précédente ; les exercices se font sur la machine de l'apprenant, dans le dépôt `exo-git` créé au chapitre 03.

| Horaire | Durée | Séquence | Contenu et modalité |
|---|---|---|---|
| 0 h 00 – 0 h 10 | 10 min | Accueil | Vérification des prérequis et de l'accès à un compte GitHub, création du compte si nécessaire ; présentation du parcours. |
| 0 h 10 – 0 h 25 | 15 min | 01 — Pourquoi Git ? | Gestion de versions, modèle distribué, vocabulaire, Git et GitHub ; questions de vérification des acquis. |
| 0 h 25 – 0 h 50 | 25 min | 02 — Installer et configurer Git | Installation sur Windows, macOS ou Linux ; identité, branche par défaut, comportement de `git pull`, éditeur, fins de ligne ; vérification de la configuration. Démonstration et mise en pratique. |
| 0 h 50 – 1 h 30 | 40 min | 03 — Premiers commits | Les trois zones, `init`, `status`, `add`, `commit`, `log`, `diff`, `.gitignore`, annulation ; exercice `exo-git`. |
| 1 h 30 – 1 h 45 | 15 min | Pause | |
| 1 h 45 – 2 h 25 | 40 min | 04 — Branches et fusions | `branch`, `switch`, `merge`, avance rapide et commit de fusion, résolution de conflit ; exercice sur `exo-git`. |
| 2 h 25 – 2 h 55 | 30 min | 05 — Travailler avec GitHub | Compte et authentification à deux facteurs, accès HTTPS ou SSH, GitHub CLI, `remote`, `push`, `fetch`, `pull`, `clone` ; exercice de publication et de clonage. |
| 2 h 55 – 3 h 20 | 25 min | 06 — Collaborer avec les pull requests | GitHub Flow, pull request, relecture, méthodes de fusion, fork ; exercice ticket et pull request, possiblement en binôme. |
| 3 h 20 – 3 h 30 | 10 min | Synthèse | Aide-mémoire, ressources et questions. |
| | **3 h 30** | | |

## 6. Méthodes pédagogiques

- Alternance d'apports courts, de démonstrations et d'exercices sur machine à chaque chapitre.
- Progression cumulative : chaque chapitre réutilise le dépôt `exo-git` laissé par le précédent.
- Exercices corrigés dans le support et questions de vérification des acquis.
- Chapitre 06 réalisable seul ou en binôme, pour mettre en pratique la relecture et la collaboration.
- Aide-mémoire regroupant les commandes du cours, utilisable pendant et après la formation.

## 7. Moyens

- Support de cours en Markdown : six chapitres, un aide-mémoire et des diapositives.
- Une machine avec droits d'installation, un terminal, un éditeur de texte et une connexion internet.
- Un compte GitHub gratuit, créé si nécessaire pendant la formation.
- Versions de référence du cours : Git 2.56, Git for Windows 2.56 et GitHub CLI 2.x, vérifiées le 7 octobre 2026.

## 8. Modalités d'évaluation

L'évaluation est formative. Elle repose sur la réalisation des exercices des chapitres 02 à 06 et sur l'analyse de leurs corrections, ainsi que sur les questions de vérification des acquis du chapitre 01.

Les productions attendues sont un dépôt `exo-git` avec des commits, des branches fusionnées et un conflit résolu, un dépôt publié sur GitHub puis cloné, et une pull request relue et fusionnée.

## 9. Accessibilité

Les supports sont des fichiers Markdown et des diapositives, consultables hors ligne ; les commandes sont fournies en texte copiable. Les exercices se déroulent sur la machine de l'apprenant. Les besoins d'adaptation (rythme, supports, assistance) sont examinés avec l'organisme de formation.

## 10. Ressources

- Support du cours : chapitres 01 à 06, aide-mémoire et diapositives du dépôt [Git-GitHub-101](https://github.com/DiginamicAcademy/Git-GitHub-101).
- Documentation de Git : [git-scm.com/docs](https://git-scm.com/docs)
- Pro Git, livre de référence en français : [git-scm.com/book/fr/v2](https://git-scm.com/book/fr/v2)
- Documentation de GitHub : [docs.github.com/fr](https://docs.github.com/fr)
- Manuel de la GitHub CLI : [cli.github.com/manual](https://cli.github.com/manual/)
- Modèles de `.gitignore` : [github.com/github/gitignore](https://github.com/github/gitignore)
- Changements prévus pour Git 3.0 : [git-scm.com/docs/BreakingChanges](https://git-scm.com/docs/BreakingChanges)
- Fiches France Compétences : [RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/), [RNCP37674](https://www.francecompetences.fr/recherche/rncp/37674/), [RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/)

## 11. Mise à jour

Documents générés le 3 décembre 2026 à partir de la version v1.0.0 du cours « Git et GitHub 101 », dépôt [DiginamicAcademy/Git-GitHub-101](https://github.com/DiginamicAcademy/Git-GitHub-101). Les versions de référence du cours ont été vérifiées le 7 octobre 2026.
