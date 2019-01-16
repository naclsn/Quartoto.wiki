# Partie

![Main code map](https://raw.githubusercontent.com/PictElm/Quartoto/master/images/codeMap_main.png)

---

## Début d'une partie

Le début de la chaque partie se trouve dans la fonction `Main`.

#### Le premier joueur est choisis au hasard parmi `name1` et `name2` :

Avant le lancement de la première partie, l'utilisateur doit indiquer si il joue contre l'ordinateur ou non. Dans le second cas, il rentre le nom des deux joueurs.
Dans tous les cas les variables `name1` et `name2` contiennent le nom des participants.
```C#
// Choix aléatoire du premier joueur à commencer.
rng = new Random();
if (0 < rng.Next(2)) {
    String tmp = name1;
    name1 = name2;
    name2 = tmp;
}
```

#### Fonction d'initialisation de la table de jeux :
```C#
static void Initialize();
```

Cette fonction s'occupe de :
1. faire table rase (toute les cases du plateau `grid` initialisées à `EMPTY`),
0. remettre toute les pièces dans la pioche (`piecesLefts` initialisée avec la liste des entiers de `0` à `SIZE * SIZE` exclus).

---

## Fin d'une partie

&Agrave; la fin d'une partie, le nom du gagnant est retourner dans la chaine `winner` :
```C#
// Fait une partie.
String winner = PlayGame(out turnCounter, name1, name2);
```
(Voir [ci dessous](https://github.com/PictElm/Quartoto/wiki/Game#Ordre-dun-tour) pour la fonction `PlayGame`.)

#### De manière générale,
les nom sont inversés si nécessaire de façon à ce que le perdant commence la prochaine partie :
```C#
// Au prochain tour, le perdant commance.
name1 = winner == name1 ? name2 : name1;
name2 = winner;
```

Le programme demande ensuite si le(s) participant(s) souhait(ent) faire une nouvelle partie.

#### Pour une partie contre l'ordinateur, 
le paramètre `turnCounter` nous donne le nombre de tous nécessaire pour battre ou perdre contre l'IA. Cette donée permet d'adapter la difficulter de manière progressive et adaptée :
```C#
threshold += 100 / turnCounter * (winner == "Ordinateur" ? 1 : -1);
if (threshold < 0)
    threshold = 0;
if (100 < threshold)
    threshold = 100;
```
.. où `threshold` correspond au taux (en pour-cents) d'erreur de l'ordinateur.

Ainsi :
* si le joueur à rapidement gagner contre l'IA, il est indispensable d'adapter la difficulté rapidement,
* si l'ordinateur met longtemps à défaire le joueur, c'est que l'IA a un niveaux proche de celui du joueur donc peut d'adaptation est nécessaire.
Pour obtenir ces comportements, on fait varier le taux d'erreur avec `1 / turnCounter`.

---

## Ordre d'un tour

Fonction :
```C#
static String PlayGame(out int turnCounter, String player1, String player2 = "Ordinateur")
```

Chaque tour s'organise en :
1. Mettre à jour le nom du joueur `currentPlayer`.
0. Le joueur (ou l'ordinateur) choisit une case sur laquelle placer la pièce de la pioche indiquée par `storedPieceIndex`.
0. On stock dans une variable s'il y a un **Quarto!** (voir la [fin de partie](https://github.com/PictElm/Quartoto/wiki/Main#Fin-de-partie)).
0. On récupère si il y avais un **Quarto!** au 1/2 tous précédent (puis qu'il est encore valide selon les règles).
0. Le joueur (ou l'ordinateur) choisit une pièce dans la pioche ou l'option **Quarto!**.
0. Le véritable calcul de la fin de partie a lieux ici.
0. &Eacute;change le rôle des joueurs et relance un tours si la partie n'est pas finit.
0. Si la pertie est finit, retourne le nom du joueur gagnant s'il y en a un, `"Arbitre"` sinon.

#### Notes supplémentaires :

"1/2 tours précédent" désigne le tours précédent de la boucle principale (celle ci dessus) qui correspond donc au moment ou le joueur précédent à jouer.

Au premier tours (`storedPieceIndex = -1`), on passe la phase de placement de pièce (étape 2) puisque, selon les règles, le premier joueur choisis une pièce pour l'autre.

Lors de l'étape 3, on stocke s'il y a un **Quarto!** dans une variable `wasQuarto` qui pourra donc être utilisée au 1/2 tours d'après (lors de l'étape 4 du 1/2 tours d'après).

Durant le "véritable calcul de la fin de partie", on prend en compte si le joueur à ou non utiliser l'option **Quarto!** ainsi que la présence ou non d'un **Quarto** sur le plateau datant de ce 1/2 tours ci ou du précédent :

x | A utilisée l'option | N'a pas utilisée l'option
--- | --- | ---
Il y a un **Quarto!** | Le joueur gagne la partie | La partie continue
Il n'y a pas **Quarto!** | Le joueur perd et l'adversaire gagne | La  partie continue

---

## Placer une pièce

Fonction :
```C#
static int[] ChooseTile(int pieceToPlace);
```

Cette fonction (et son équivalent pout l'[ordinateur](https://github.com/PictElm/Quartoto/wiki/Computer#Placer-une-pi%C3%A8ce)) retourne un tableau de 2 entiers : `new int { x, y }`. Ces coordonnées représente la case ciblée où il veut placer sa pièce.

On utilise alors `Console.ReadKey(true).Key` pour récupérer la touche entrée par l'utilisateur (`true` permet de désactiver l'affichage de la touche).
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