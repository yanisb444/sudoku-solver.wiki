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