# V0.1 PROCEDURE
### LUN. 28 févr. 
Ecriture des deux premières fonctions : *Gestion de l'entrée utilisateur*

> **[Sans aide]**

1. Traitement des lignes une par une : 
Pour chaque ligne : test de conformité / ajout a la grille globale

2. Test pour chaque ligne
Longueur conforme ? **(9)**
Pour chaque élément de *ligne* : TYPE conforme ? **(int)**
- [ ] Ajouter test si conforme à la grille (`ligne[n]!=grille[k][n]` ?)

>**[Difficultés rencontrées]**

`ligne = list(input(f'Entrez la ligne N°{k + 1} (les cases videos = 0) :'))`
- Que l'entrée utilisateur dans `new_sudoku()` soit bien une liste de nombre

`break if test_line_sudoku(ligne):`
- Que la boucle `while True:` continue tant que la ligne entrée n'est pas conforme aux tests

> **[Pour prochaine version]**

Regarder des programmes déjà existants pour s'en inspirer --> comprendre les différentes étapes

Comment vérifient-ils les règles ? 
Comment présentent-ils la grille ? 
Style d'affichage ?
Modules externes ?


# V0.2 PROCEDURE
### SAM. 5 mars
Comparaison avec versions existantes : *Découverte du module NumPy*

> **[Sources]**

1. AskPython : [voir ici](https://www.askpython.com/python/examples/sudoku-solver-in-python)

[**Numpy**](https://pythongeeks.org/numpy-in-python/) permet de créer un tableau pour diviser la grille de 9x9 en sous-grilles de 3x3

2. One Step! Code : [voir ici](https://onestepcode.com/sudoku-solver-python/)


>**[Difficultés rencontrées]**

`import numpy as np` **`line 1`**
- Comprendre le fonctionnement du module **NumPy** 

`def __init__(self, grille, tailleGrille):` **`line 4`**
- Rappel methodo class (parametres) : utilisé pour simplifier l'organisation des fonctions

`lines = puzzle_str.replace(' ', '').replace('\n', '')` **`line 22`**
- TypeError : replace function works only for int() type

> **[Pour prochaine version]**

Comprendre comment résoudre la grille --> la parcourir avec des boucles ?
Fonctions récursives dans la classe ?

Aborder l'affichage utilisateur --> besoin d'un menu ?


# V0.3 PROCEDURE
### MAR. 29 Mars
Début du système de résolution : *Fonctions de reconnaissance de présence d'un entier*

> **[Sources]**

1. TutorialPoints : [voir ici](https://www.tutorialspoint.com/Sudoku-Solving-algorithms)

Utilisation des algorithmes de base : Retranscription en Python
`IsPresentInRow()`; `IsPresentInCol()`; `IsPresentInGrid()`

> **[Pour prochaine version]**

* Continuer système de résolution
* À la fin : entrée grille utilisateur
