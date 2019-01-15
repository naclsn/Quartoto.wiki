# Organisation principale

![Main code map](https://raw.githubusercontent.com/PictElm/Quartoto/master/images/codeMap_main.png)

## Le format du plateau

Le plateau du jeux est stocker dans un tableaux multidimensionnels d'entier, et les pièce restant dans un autre tableaux simple :
```C#
// Stockage du plateau.
static int[,] grid;
// Stockage des pieces restante : la pioche.
static int[] piecesLefts;
```

Chaque pièce est représentée par un entier de façon à ce que chaque bit corresponde à une caractéristique. Le lien entre le bit, sa valeur et la caractéristique correspondante est fait à l'aide d'opération bit-à-bit avec les drapeaux :
```C#
// Drapeaux utilisées pour une partie normale (4x4, fonctionne en deçà mais pas en delà).
const int FLAG_IS_COL1 = 1;
const int FLAG_IS_SQRE = 2;
const int FLAG_IS_TALL = 4;
const int FLAG_IS_HOLE = 8;
```

Ainsi on peut tester si une pièce présente ou non une caractéristique. Prenons la pièce représentée par `int piece = 0101` ; ainsi :
```C#
bool isPieceOfColor1 = piece & FLAG_IS_COL1  != 0;
// `piece & FLAG_IS_COL1 == 1` -> oui, la pièce est de couleur 1.

bool isPieceSquare = piece & FLAG_IS_SQRE  != 0;
// `piece & FLAG_IS_SQRE == 0` -> non, la pièce est donc ronde.

bool isPieceTall = piece & FLAG_IS_TALL != 0;
// `piece & FLAG_IS_TALL == 4` -> oui, la pièce est une de grande taille.

bool isPieceHaveHole = piece & FLAG_IS_HOLE != 0;
// `piece & FLAG_IS_HOLE == 0` -> non, la pièce est donc plate.
```