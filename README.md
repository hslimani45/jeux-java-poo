# Jeux en Java

Projet de programmation orientée objet réalisé en groupe de trois en L2 Informatique à l’Université d’Orléans.

L’application permet de jouer au Morpion et au Puissance 4 en console, à deux ou contre l’ordinateur avec deux niveaux de difficulté. Le jeu de Nim est également disponible.

Les jeux reposent sur une classe abstraite commune `Partie`. Le code suit une architecture MVC qui sépare les règles du jeu, l’affichage et le déroulement des parties.

## Lancement

Java (JDK), sans dépendance externe.

Depuis la racine du dépôt :

```bash
mkdir -p out
javac -encoding UTF-8 -d out main/*.java modele/*.java vue/*.java controleur/*.java
java -cp out main.Main
```
