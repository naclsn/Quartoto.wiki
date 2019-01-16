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

Cette fonction (et son équivalent pout l'[ordinateur](https://github.com/PictElm/Quartoto/wiki/Computer#Placer-une-pi%C3%A8ce)) retourne un tableau de 2 entiers : `new int { x, y };`. Ces coordonnées représente la case ciblée où il veut placer sa pièce.

On utilise alors `Console.ReadKey(true).Key` pour récupérer la touche entrée par l'utilisateur (`true` permet de ne pas l'afficher en même temps).
On peut alors comparer cette valeur à :
* `ConsoleKey.RightArrow` pour le déplacement à droite (`x++`),
* `ConsoleKey.LeftArrow` pour le déplacement à gauche (`x--`),
* `ConsoleKey.DownArrow` pour le déplacement en bas (`y++`),
* `ConsoleKey.UpArrow` pour le déplacement en haut (`x--`),
* `ConsoleKey.Enter` pour quitter la boucle et retourner les coordonnées.

La valeur de `x` et `y` n'est modifiée que si elle reste dans l'intervalle [`0`, `SIZE - 1`]. Si l'utilisateur appui sur entrer, la boucle ne ce termine que si la case aux coordonées `x`, `y` est vide (contient `EMPTY`).

&Agrave; chaque fois que l'utilisateur déplace le curseur, on fait appelle à la fonction d'[affichage](https://github.com/PictElm/Quartoto/wiki/Display#Affichage-du-jeux) du jeux avec les nouvelles coordonnées pour mettre a jours l'interface.

---

## Choisir une pièce

Fonction :
```C#
static int ChoosePiece();
```

Cette fonction (et son équivalent pout l'[ordinateur](https://github.com/PictElm/Quartoto/wiki/Computer#Choisir-une-pi%C3%A8ce)) retourne un indice dans la pioche. S'il y a au moins une pièce sur le plateau, l'option **Quarto!** correspond au premier indice hors du tableau des pièce restantes `piecesLefts`.

On utilise encore `Console.ReadKey(true).Key` :
* `ConsoleKey.RightArrow` et `ConsoleKey.DownArrow` pour le déplacement à droite (`cursor++`),
* `ConsoleKey.LeftArrow` et `ConsoleKey.UpArrow` pour le déplacement à gauche (`cursor--`),
* `ConsoleKey.Enter` pour quitter la boucle et retourner les coordonnées.

La valeur de `cursor` n'est modifiée que si elle reste dans l'intervalle [`0`, `edge - 1`]. La valeur de `edge` dépend de l'avencement dans la partie : s'il y a au moins une pièce sur le plateau, `edge = piecesLefts.Length + 1` puisque l'option **Quarto!** correspond au premier indice hors du tableau `piecesLefts`. (Sinon `edge = piecesLefts.Length`.)

&Agrave; chaque fois que l'utilisateur déplace le curseur, on fait appelle à la fonction d'[affichage](https://github.com/PictElm/Quartoto/wiki/Display#Affichage-du-jeux) du jeux avec le nouvel indice pour mettre a jours l'interface.