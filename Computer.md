# Organisation principale

![Computer code map](https://raw.githubusercontent.com/PictElm/Quartoto/master/images/codeMap_computer.png)

---

## Analyse d'une rangée

Fonction :
```C#
static int CountFeature(int i, int j, String direction, int featureOffset, bool featureSwitch);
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
static int[] ComputerChooseTile(int pieceToPlace, int randomThreshold=100);
```

Équivalent pour l'ordinateur de la fonction utilisée par le [joueur](https://github.com/PictElm/Quartoto/wiki/Game#Placer-une-pi%C3%A8ce).

Cette fonction tire un nombre aléatoire entre 0 et 99 inclus, puis compare ce nombre au paramètre `randomThreshold` : si ce dernier est strictement plus grand, le mode aléatoire est utilisé.

Le mode aléatoire de cette fonction sélectionne des cases jusqu'à trouver une case libre, puis en retourne les coordonnées.

En mode réfléchit, l'ordinateur parcourt toute les possibilités avec la pièce à placer `pieceToPlace` et essaie de trouver une ligne où 3 pièces partage une caractéristique avec la pièce à placer. Pour ce faire, on utilise la fonction d'[analyse de rangée](https://github.com/PictElm/Quartoto/wiki/Computer#Analyse-dune-rangée) en ne sélectionnant que les caractéristiques pertinent par rapport à la pièce à placer.
Si aucun alignement de 3 pièce n'est trouver, retourne `ComputerChooseTile(pieceToPlace)`, ce qui fait appelle au mode aléatoire.

---

## Choisir une pièce

Fonction :
```C#
static int ComputerChoosePiece(int randomThreshold=100);
```

Équivalent pour l'ordinateur de la fonction utilisée par le [joueur](https://github.com/PictElm/Quartoto/wiki/Game#Choisir-une-pi%C3%A8ce).

Cette fonction tire un nombre aléatoire entre 0 et 99 inclus, puis compare ce nombre au paramètre `randomThreshold` : si ce dernier est strictement plus grand, le mode aléatoire est utilisé.

Le mode aléatoire de cette fonction retourne l'indice d'une pièce au hasard dans la pioche. Si l'option **Quarto!** est disponible, elle est prise en compte comme une pièce de la pioche et peut être tirer également.

En mode réfléchit, l'ordinateur vérifie d'abord s'il y a un **Quarto!** sur le plateau, auquel cas il sélectionne l'option approprier pour finir la partie. Sinon, il regarde pour chaque pièce de la pioche si la pièce en question permettrait de faire un **Quarto!** : on utilise donc encore la fonction d'[analyse de rangée](https://github.com/PictElm/Quartoto/wiki/Computer#Analyse-dune-rangée) en ne sélectionnant que les caractéristiques pertinent par rapport à la pièce à tester. Si la pièce en cours de teste s'avère ne finir aucun **Quarto!**, son indice dans la pioche est retourner.
Si aucune pièce n'a été retourner à la fin de l'algorithme, retourne `ComputerChoosePiece()`, ce qui fait appelle au mode aléatoire.
