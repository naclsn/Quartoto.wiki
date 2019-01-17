# Organisation principale

![Main code map](https://raw.githubusercontent.com/PictElm/Quartoto/master/images/codeMap_main.png)

---

## Format du plateau

Le plateau du jeu est stocké dans un tableau multidimensionnel d'entiers, et les pièces restantes dans un autre tableau simple :
```C#
// Stockage du plateau.
static int[,] grid;
// Stockage des pieces restante : la pioche.
static int[] piecesLefts;
```

Chaque pièce est représentée par un entier de façon à ce que chaque bit corresponde à une caractéristique. Le lien entre le bit, sa valeur et la caractéristique correspondante est fait à l'aide d'opération bit-à-bit avec les drapeaux :
```C#
// Drapeaux utilisées pour une partie normale (4x4).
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

L'usage de cette mécanique apporte plusieurs avantages stratégiques:
* La génération de la pioche (liste de toutes les pièces) correstpond  rempire la liste `piecesLefts` des entiers naturel de `0` à `SIZE * SIZE - 1` (nombre de case sur le plateau).
* Les tests logiques de fin de partie correspondent simplement à des tests logiques 'et' cummulatifs (voir [Fin de partie](https://github.com/PictElm/Quartoto/wiki/Main#Fin-de-partie))
* Le chargement des chaînes de caractères correspondant à l'affichage des chaque pièces est simplifié (voir [Affichage](https://github.com/PictElm/Quartoto/wiki/Display#Chargement))
* On peut étendre le principe du Quarto à un plateau de 2x2, 4x4, 8x8 ou même plus, en utilisant les `SIZE` premier bits.

Il est a noter que pour l'[affichage](https://github.com/PictElm/Quartoto/wiki/Display), seul le drapeau `FLAG_IS_COL1` est utiliser pour déterminer la couleur d'affichage. La forme des pièce est chargée depuis un fichier (ce qui permet effectivement d'étendre le principe à une autre taille de plateau en ajoutant les pièces manquantes).

---

## Chargement du jeu

Le chagement du jeu s'effectue depuis la fonction `Main`, dans les fonctions :
```C#
static void LoadConfig();
static void LoadGraphics();
static void Initialize();
```

La première fonction charge les constantes `SIZE` et `TILE_SIZE` depuis le fichier de configuration `config.txt`. Le premier paramètre est correspond à la taille du plateau et influence donc le nombre de pièce (ainsi que les bits pertinents), le second est exploiter dans la partie [affichage](https://github.com/PictElm/Quartoto/wiki/Display) ainsi que la deuxième fonction.

La fonction `Initialize` est détailler dans le fonctionnement d'une partie (voir [Début d'une partie](https://github.com/PictElm/Quartoto/wiki/Game#D%C3%A9but-dune-partie)).

---

## Fin de partie

Fonction associée : 
```C#
static bool IsFinished(int[] lastPlacePosXY, bool testForSquares=false);
```

La détection de la fin de partie s'effectue sur la ligne, la colonne et (s'il y a lieux) la(es) diagonale(s) sur laquelle la pièce vient d'être placer.
Cette détection fonctionne sur le principe d'un teste logique `&` cumulatif ; imaginons la situation suivant :

0010 | 1011 | 1110 | 0110
--- | --- | --- | ---

Ce tableau représente une rangée à tester (il peut s’agir d'une colonne, ligne ou diagonale) sur laquelle nous allons itéré notre test logique :
* initialisation de `flags = 1111 1111`,
* pour chaque pièce `piece` de la rangée : `flags&= ~piece << SIZE | piece`,
* à la fin `flags = 0000 0010` donc il y a un **Quarto**.

Explication :
La variable `flags` est découper en 2 paquet de `SIZE` bits :

le premier compte les `0` | le second compte les `1`
--- | ---

Prenons la première pièce : `0010`. Le test logique devient : `flags&= (1101 0000) | (0000 0010)`, ce qui revient à faire successivement (selon lois de De Morgan) :
1. `1111 1111 & 1101 0000 = 1101 0000`
0. `1111 1111 & 0000 0010 = 0000 0010`
0. `1101 0000 | 0000 0010 = 1101 0010`

Ainsi `flags = 1101 0010`.

Puis avec la seconde pièce : `1011` :
1. `1101 0010 & 0100 0000 = 0100 0000`
0. `1101 0010 & 0000 1011 = 0000 0010`
0. `0100 0000 | 0000 0010 = 0100 0010`

Ainsi `flags = 0100 0010`.

On observe donc rapidement que les deux premières pièces on en commun (en comptant à partir du bit de pois faible, à droite) :
* le bit 3 à 0 -> les deux pièces sont petites,
* le bit 2 à 1 -> les deux pièces sont carrées.

Mais plus rapidement encore : `flags != 0` <=> "les pièces ont au moins une caractéristique en commun".

En continuant le test, on obtient finalement `flags = 0000 0010` -> toute les pièces de la rangée sont carrées ! Et toujours `flags != 0` <=> "les pièces ont au moins une caractéristique en commun", donc il y a un **Quarto**.

Cet algorithme peut par être long à mettre en place et peut optimal ; pourtant, comme la manipulation bit-à-bit est le point fort d'un l'ordinateur, cet algorithme est très rapide et léger :
```C#
// Pour des raisons d'optimisation, la boucle se termine dès lors qu'il ne peut pas y avoir
// de caractéristique commune ; e.g.:  0011 ;  1100 ;  .. (le reste n'importe pas).
for (int k = 0; k < SIZE && flagsLine != 0; k++) {
    // Test cumulatif sur toute la ligne.
    if (flagsLine != 0 && grid[lastPlacePosXY[0], k] != EMPTY)
        flagsLine&= ~grid[lastPlacePosXY[0], k] << SIZE | grid[lastPlacePosXY[0], k];
    else flagsLine = 0;
}
```

La détection de la fin de partie ne s'effectue que sur la ligne, la colonne et (s'il y a lieux) la(es) diagonale(s) sur laquelle la pièce vient d'être placer. `lastPlacePosXY` correspond à la position de cette pièce.
