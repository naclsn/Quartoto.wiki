# Organisation principale

![Computer code map](https://raw.githubusercontent.com/PictElm/Quartoto/master/images/codeMap_computer.png)

---

## Analyse d'une rangée

Fonction :
```C#
static int CountFeature(int i, int j, String direction, int featureOffset, bool featureSwitch)
```

Cette fonction a pour rôle de compter le nombre de pièce ayant une telle caractéristique sur la rangée (ligne, colonne ou diagonales) précisée :
* si `direction == "Line"`, la rangée observée est la ligne `j`,
* si `direction == "Column"`, la rangée observée est la colonne `i`,
* si `direction == "Diagonal", la rangée observée est la diagonale (`i` et `j` ne sont pas utilisés),
* si `direction == "Antidiagonal", la rangée observée est l'antidiagonale (`i` et `j` non utilisés).

Le paramètre `featureOffset` permet de préciser quelle caractéristique doit être observée : si il vaut 3, on regarde le 3<sup>ème</sup> bit (depuis le bit de pois faible).

Le paramètre `featureSwitch` est utiliser pour indiquer si on compte les occurrences de `1` ou de `0`.

##### Premier exemples d'utilisation:
```C#
CountFeature(0, 0, "Diagonal", 3, false);

```
Compte le nombre de `1` en bit `3` sur la diagonale, ce qui est équivalent à dire :
> compte le nombre de grande pièce sur la diagonale.

##### Second exemples d'utilisation:
```C#
CountFeature(0, 2, "Line", 1, true);
```
Compte le nombre de `0` en bit `1` sur la ligne `2` (qui est donc la troisième !), ce qui est équivalent à dire :
> compte le nombre de pièce pas de couleur 1 sur troisième ligne.

---

## Placer une pièce

Fonction :
```C#
static int[] ComputerChooseTile(int pieceToPlace, int randomThreshold=100)
```

Équivalent pour l'ordinateur de la fonction utilisée par le joueur [ici](https://github.com/PictElm/Quartoto/wiki/Game#Placer-une-pièce).

Cette fonction tire un nombre aléatoire entre 0 et 99 inclus, puis compare ce nombre au paramètre `randomThreshold` : si ce dernier est strictement plus grand, le mode aléatoire est utilisé.

Le mode aléatoire de cette fonction sélectionne des cases jusqu'à trouver une case libre, puis en retourne les coordonnées.


---

## Choisir une pièce

Fonction :
```C#
static int ComputerChoosePiece(int randomThreshold=100)
```

Équivalent pour l'ordinateur de la fonction utilisée par le joueur [ici](https://github.com/PictElm/Quartoto/wiki/Game#Choisir-une-pièce).

Cette fonction tire un nombre aléatoire entre 0 et 99 inclus, puis compare ce nombre au paramètre `randomThreshold` : si ce dernier est strictement plus grand, le mode aléatoire est utilisé.

Le mode aléatoire de cette fonction retourne l'indice d'une pièce au hasard dans la pioche. Si l'option **Quarto!** est disponible, elle est prise en compte comme une pièce de la pioche et peut être tirer également.

