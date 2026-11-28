# Jeux Java – Morpion, Puissance 4 et Nim

Projet de POO réalisé en groupe de trois en L2 Informatique à l’Université d’Orléans.

Trois jeux en console, jouables à deux ou contre l’ordinateur avec deux niveaux de difficulté.

Le projet utilise une architecture MVC et les principes de la programmation orientée objet en Java (héritage, encapsulation et polymorphisme).

## Lancement

Avec un JDK, depuis la racine du dépôt :

```sh
mkdir -p out
javac -encoding UTF-8 -d out main/*.java modele/*.java vue/*.java controleur/*.java
java -cp out main.Main
```

Le menu permet de choisir le jeu et le mode de jeu.
