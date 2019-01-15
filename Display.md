# Affichage

![Display code map](https://raw.githubusercontent.com/PictElm/Quartoto/master/images/codeMap_display.png)

---

## Affichage du titre

Fonction :
```C#
static void DisplayTitle(String comment="")
```

Affiche le ~~zouli~~ titre en haut de chaque page du jeux.

---

## Détail d'une pièce

Fonction :
```C#
static String[] DetailPiece(int piece)
```

Chaque pièce est, pour la partie affichage, représentée par un tableau de chaîne de caractères de taille `TILE_SIZE` (depuis [ici](https://github.com/PictElm/Quartoto/wiki/Main#Chargement-du-jeux)).
Ainsi l'affichage d'une pièce correspond à :
* la sélection de la couleur avec le drapeaux correspondant (depuis [ici](https://github.com/PictElm/Quartoto/wiki/Main#format-du-plateau)),
* l'affichage _ligne par ligne_ de la pièce.

La fonction `DetailPiece` revoie une copie des détails de la pièce passée en paramètre, chargé dans le tableau `piecesTextures` (depuis [ici](https://github.com/PictElm/Quartoto/wiki/Display#Chargement)).

---

## Affichage du plateau

---

## Affichage de la pioche

---

## Chargement

Fonction :
```C#
static void LoadGraphics()
```

