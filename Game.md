# Partie

![Main code map](https://raw.githubusercontent.com/PictElm/Quartoto/master/images/codeMap_main.png)

---

## Début d'une partie

---

## Ordre d'un tour

---

## Placer une pièce

Fonction :
```C#
static int[] ChooseTile(int pieceToPlace);
```

Cette fonction (et son équivalent pout l'[ordinateur](https://github.com/PictElm/Quartoto/wiki/Computer#Placer-une-pi%C3%A8ce))

A chaque fois que l'utilisateur déplace le curseur, on fait appelle à la fonction d'[affichage](https://github.com/PictElm/Quartoto/wiki/Display#Affichage-du-jeux) du jeux avec les nouvelles coordonnées.

---

## Choisir une pièce

Fonction :
```C#
static int ChoosePiece();
```

A chaque fois que l'utilisateur déplace le curseur, on fait appelle à la fonction d'[affichage](https://github.com/PictElm/Quartoto/wiki/Display#Affichage-du-jeux) du jeux avec le nouvel indice.