# Affichage

![Display code map](https://raw.githubusercontent.com/PictElm/Quartoto/master/images/codeMap_display.png)

---

## Affichage du jeux

Fonction :
```C#
static void DisplayGame(int pieceToPlace=EMPTY, int selectedPiece=-1, params int[] selectedTile);
```

Successivement :
1. nettoie la console,
0. affiche le [titre](https://github.com/PictElm/Quartoto/wiki/Display#Affichage-du-titre),
0. affiche le [plateau](https://github.com/PictElm/Quartoto/wiki/Display#Affichage-du-plateau),
0. affiche la [pioche](https://github.com/PictElm/Quartoto/wiki/Display#Affichage-de-la-pioche).

---

## `Print` et `Println`

```C#
static void Print(Object c, ConsoleColor bg=MAIN_BG, ConsoleColor fg=MAIN_FG);
static void Println(Object c=null, ConsoleColor bg=MAIN_BG, ConsoleColor fg=MAIN_FG);
```

Ces fonction on pour tache d'afficher l'objet passer en paramètre, avec pour couleur de fond `bg` et pour couleur de police `fg`. La couleur de la console n'est modifiée que si nécessaire (si la couleur d'affichage de l'objet précédent est la même que celle du nouveau, la couleur de la console n'est pas modifiée inutilement).
La fonction `Println` ajout automatiquement un retour à la ligne.

---

## Affichage du titre

Fonction :
```C#
static void DisplayTitle(String comment="");
```

Affiche le ~~zouli~~ titre en haut de chaque page du jeux, ainsi que le commentaire qui contient ordinairement le nom du joueur actuel.

---

## Détail d'une pièce

Fonction :
```C#
static String[] DetailPiece(int piece);
```

Chaque pièce est, pour la partie affichage, représentée par un tableau de chaîne de caractères de taille `TILE_SIZE` (depuis [ici](https://github.com/PictElm/Quartoto/wiki/Main#Chargement-du-jeux)).
Ainsi l'affichage d'une pièce correspond à :
* la sélection de la couleur avec le drapeaux correspondant (depuis [ici](https://github.com/PictElm/Quartoto/wiki/Main#format-du-plateau)),
* l'affichage _ligne par ligne_ de la pièce.

La fonction `DetailPiece` revoie une copie des détails de la pièce passée en paramètre, chargé dans le tableau `piecesTextures` (depuis [ici](https://github.com/PictElm/Quartoto/wiki/Display#Chargement)).

---

## Affichage du plateau

Fonction :
```C#
static String[] DisplayGrid(int pieceToPlace=EMPTY, params int[] highlighted);
```

La fonction d'affichage du plateau contient la logique nécessaire à l'affichage _ligne par ligne_ du plateau en attribuant la bonne couleur à la bonne case.
Pour ce faire, on construit d'abord deux tableaux :
1. pour stocker les détails de la pièce aux coordonnées `i`, `j`,
0. pour stocker la couleur à l'affichage de la pièce aux coordonnées `i`, `j`.

Suite à quoi une tête de lecture classique affiche caractères dans l'ordre, en incuant les caractères séparateur `SEP_VE` (vertical), `SEP_HZ` (horizontal) et `SEP_CX` (de croisement) :
```C#
for (int j = 0; j < SIZE; j++) { /* Pour chaque ligne du tableau (incrément dans le sens des colonnes). */
    // Affichage d'une ligne de caractères.
    for (int k = 0; k < TILE_SIZE; k++) { /* Pour chaque ligne de détail de pièce. */
        // Ajoute les indice de début de ligne.
        Print((k == 0 ? (char)('a' + j) : ' ') + " ");

        for (int i = 0; i < SIZE; i++) { /* Pour chaque colonne du tableau. */
            Print(SEP_VE); // Affiche les séparateurs verticaux dans la couleur principale.
            Print(lines[i, j][k], colors[i, j]); // Affiche la ligne de detail `k` de la pièce aux coordonnées `i`, `j`.
        }
    }
}
```

Le paramètre `pieceToPlace` permet de préciser une pièce à afficher sur le coté de la grille (affichage réalisé lorsque `j == 1`.

Le paramètre `highlighted` permet de précisée des coordonnes pour lesquelles la couleur de fond doit être modifiée. Cette fonctionnalités est utilisée pour indiquer la position du curseur à l'utilisateur lors du placement de la pièce.

---

## Affichage de la pioche

Fonction:
```C#
static void DisplayPiecesLeft(int pieceToPlace=EMPTY, int highlighted=-1);
```

Cette fonction s'appui également sur la fonction `DetailPiece` pour afficher les pièce restantes (la pioche) au bas de la page. De même, on stock d'abord les détails et les couleurs associées avant d'afficher ligne par ligne en changeant de couleur à chaque fois que nécessaire.

Le paramètre `pieceToPlace` est nécessaire pour préciser quelle pièce ne doit pas être affichée : la pièce en question étant la pièce "en transit" (que le joueur à choisis pour le suivant), elle est encore techiquement dans la pioche (puisque pas encore sur le plateau) mais elle est dans la main du suivant et sera donc afficher au coté de la grille ([là](https://github.com/PictElm/Quartoto/wiki/Display#Affichage-du-plateau)).

Le paramètre `highlighted` permet de précisée la pièce pour lesquelles la couleur de fond doit être modifiée. Cette fonctionnalités est utilisée pour indiquer la position du curseur à l'utilisateur lors du choix de la pièce.

---

## Chargement

Fonction :
```C#
static void LoadGraphics();
```

Charge les détails des pièces depuis le ficher `pieces.txt`.
Les détails de chaque pièces sont stockés dans le tableau `piecesTextures`. Comme les pièce sont représenté (du point de vu du jeux) comme étant des entier de `0` à `SIZE * SIZE` (depuis [ici](https://github.com/PictElm/Quartoto/wiki/Main#Format-du-plateau)), chaque pièce est également l'indice de ses détails dans ce tableau.

Dans ce fichier, chaque ligne représente une pièce. Cet pièce est alors découpée horizontalement et chaque ligne est séparée par des `,` (virgule).
Ainsi lors du chargement :

` ▄▄ ,█  █,█  █, ▀▀ `

devient

```
 ▄▄ 
█  █
█  █
 ▀▀ 
```

L’intérêt de cette mécanique de chargement réside dans :
* Alléger l’exécutable.
* Charger les pièce dans l'ordre.
* Permettre des modification.
* Ajouter une souplesse :

Si,  pour une raison quelconque, vous décidiez de faire un Quarto sur un plateau de 8 par 8, vous auriez à:
1. modifier la valeur de `SIZE` dans le fichier `config.txt`,
0. ajouter le nombre de pièces nécessaire dans le fichier `pieces.txt`, rangées par ordre de caractéristiques puisque chaque pièce doit être sont propre indice dans le tableau `piecesTextures` (non, c'est pas si simple).
