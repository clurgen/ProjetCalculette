# ProjetCalculette — calculatrice Java Swing

> Calculatrice graphique en Java (Swing) avec les quatre opérations, développée à partir d'une *user story*.

![Java](https://img.shields.io/badge/Java-Swing-ED8B00?logo=openjdk&logoColor=white)
![Eclipse](https://img.shields.io/badge/IDE-Eclipse-2C2255?logo=eclipseide&logoColor=white)

## Contexte

Exercice de formation (janvier 2020) accompagné d'un document « User Story Calculatrice ». [À COMPLÉTER : cadre exact — formation / école]

## Fonctionnalités

- Fenêtre `JFrame` avec grille de boutons (chiffres, opérateurs, égal).
- Addition, soustraction, multiplication, division (méthodes statiques) ; écouteurs d'événements dédiés pour chaque opérateur.
- Classe de test `TestCalculette` ; point d'entrée `Main`.

## Architecture

`src/com/objis/demoswing/` : `FenetreCalculette` (interface + logique), `Main`, `TestCalculette`.

## Lancement

Importer dans Eclipse (fichiers `.project`, `.classpath` fournis) et exécuter `Main`. Un JDK est requis.

## Ce que ce projet m'a appris

- Interfaces graphiques Swing et programmation événementielle en Java.
- Travailler à partir d'une *user story*.

## Pistes d'amélioration

- Séparer la logique de calcul de l'interface (MVC) pour la tester proprement.
- Gérer la division par zéro, les décimales, l'enchaînement d'opérations.
- Dépôt pédagogique : candidat à l'**archivage**.
