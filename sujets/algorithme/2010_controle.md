---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2010
session: Contrôle
coefficient: 2.25
duree: 3h
pages: 3
---

# Partie I : (10 points)

# Exercice 1 : (3 points)

Soit l'algorithme de la fonction **f** suivante :

```
0) Fonction f (n:entier ; T: TAB) :.................
1) i ← 2
   f ← vrai
   Répéter
      Si T[i-1] > T[i]
      Alors
         f ← faux
      Sinon
         i ← i + 1
      Finsi
   Jusqu'à (NON (f)) ou (i = n + 1)
2) Fin f
```

Avec **TAB** un type utilisateur représentant un tableau de **20** réels et **T** un tableau de **n** éléments.

## Questions :

**1)** Donner le type de la fonction **f**
**2)** Soit le tableau **U** suivant :

| U | 2 | 3.5 | ...... | 19.9 | 29 |
|---|---|---|---|---|---|
| | 1 | 2 | 3 | 4 | 5 |

et soit l'appel de la fonction **f** dans un programme :

```
Si f(n,U) Alors écrire ("les valeurs sont correctes")
   Sinon écrire ("les valeurs ne sont pas correctes")
FinSi
```

Proposer une valeur à mettre dans la 3ᵉᵐᵉ case du tableau **U**, pour que le programme appelant affiche le message **"les valeurs sont correctes"**.
**3)** Quel est le rôle de cette fonction ?

# Exercice 2 : (3 points)

Un entier **n** (**n ≥ 10**) est divisible par **25**, si le nombre formé par ses deux derniers chiffres les plus à droites est égal à **00** ou **25** ou **50** ou **75**.

**Exemple :** 679775 est divisible par **25** car le nombre formé par ces deux derniers chiffres est égal à **75**.

Ecrire une analyse d'une fonction qui vérifie si un entier **n** est divisible par **25** en utilisant le principe décrit précédemment.

# Exercice 3 : (4 points)

Ecrire l'algorithme d'un module permettant de calculer et d'afficher la valeur approchée de **π** à **10⁻⁴** près en utilisant la formule suivante :

$$\pi = \frac{2}{1!} + \frac{(1!) \ 2^2}{3!} + \frac{(2!) \ 2^3}{5!} + \frac{(3!) \ 2^4}{7!} + \ldots = \sum_{n=0}^{\infty} \frac{2^{n+1} (n!)^2}{(2n+1)!}$$

Avec **n! = 1 \* 2 \* 3 \* 4 \* ... \* n**

Le calcul s'arrête lorsque la différence entre deux termes consécutifs devient inférieure ou égale à **10⁻⁴**

# Partie II : (10 points)

On se propose d'écrire un programme permettant de :

- remplir une matrice carrée **M** de taille (**n x n**) selon le principe décrit ci-dessous. **n** est un entier donné (**5 ≤ n ≤ 10**)
- remplir, à partir de **M**, un fichier texte nommé **diagonal.txt** situé sur la racine du disque dur **C** :
- déterminer et afficher toutes les lignes de ce fichier qui contiennent **au moins quatre chiffres différents**

Le remplissage de la matrice **M** et du fichier **diagonal.txt** est décrit ci-dessous :

**1)** le remplissage de la matrice **M**, doit tenir compte des règles suivantes :

- La première ligne de la matrice **M** est remplie, **d'une façon aléatoire (au hasard)**, par des chiffres de 1 à 9.
- A partir de la deuxième ligne de la matrice **M**, un élément quelconque **M[l,c]** est déterminé en faisant la somme des éléments de la ligne **(l-1)**, en commençant à partir de l'élément **M[l-1,c]**
- Le nombre de cases remplies pour une ligne **l** est : **n – l + 1**.

## Exemple : (voir la figure ci-contre)

**M [2, 1]** = 2 + 5 + 1 + 8 + 3 + 1 = 20 — **M [3, 4]** = 12 + 4 = 16

| M | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| **1** | 2 | 5 | 1 | 8 | 3 | 1 |
| **2** | 20 | 18 | 13 | 12 | 4 | |
| **3** | 67 | 47 | 29 | 16 | | |
| **4** | 159 | 92 | 45 | | | |
| **5** | 296 | 137 | | | | |
| **6** | 433 | | | | | |

**2)** Chaque ligne du fichier **diagonal.txt** contiendra les éléments de **M** se trouvant sur une diagonale droite, en commençant par celle à gauche et de haut en bas, de telle sorte que :

- La ligne N°1 du fichier contient **M [1, 1]** c'est à dire **2**
- La ligne N°2 du fichier contient **M [1, 2]** suivi de **M [2, 1]** c'est-à-dire **520**
- La ligne N°3 du fichier contient **M [1, 3]** suivi de **M [2, 2]** suivi de **M [3, 1]** c'est-à-dire **11867**
- ........

Pour l'exemple précédent, le contenu du fichier **diagonal.txt** sera comme suit :

```
2
520
11867
81347159
3122992296
141645137433
```

et les lignes qui seront affichées sont :

```
11867
81347159
3122992296
141645137433
```

En effet :

- La ligne numéro 1 n'est pas affichée car elle ne contient qu'un seul chiffre.
- La ligne numéro 2 n'est pas affichée car on ne trouve que 3 chiffres distincts.
- Les lignes numéro 3, 4, 5 et 6 seront affichées car elles contiennent chacune au moins 4 chiffres distincts.

## Travail demandé

**1.** Analyser le problème en le décomposant en modules et déduire l'algorithme du programme principal qui permet de réaliser le traitement décrit précédemment.
**2.** Analyser chacun des modules envisagés précédemment et en déduire les algorithmes correspondants.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Correction Session de contrôle**

## Partie I

**Exercice1 :**

**1)** Booléen
**2)** On accepte toute valeur v telle que 3.5 <v<19.9
**3)** Cette fonction permet de vérifier si un tableau est trié ou non

**Exercice 2 :**

```
Fonction VERIF (n : entier) : booléen
Résultat = Verif ← R
R= [vrai] Si du ∉ ["00","25","50","75"] Alors R ← faux
        FinSi
du ← ch[long(ch)-1] + ch[long(ch)]
ch= Convch (n,ch)
```

**TDO**

| Objet | Type / Nature | Rôle |
|---|---|---|
| R | Booléen | Permet de déterminer le résultat retourné par la fonction |
| Ch,du | chaîne | Permet de convertir l'entier n en une chaîne |

**Exercice3 :**

```
0)  Début fonction CalculPi : réel
1)  i← 0 ; pi2 ←2
    répéter
        pi1 ← pi2
        i ← i+1
        pi2 ← pi2+(puis(i+1) * carré(fact(i)) ) / fact(2*i+1)
    jusqu'à abs(pi2 – pi1) ≤ 0.0001
2)  calculpi ← pi2
3)  Fin CalculPi
```

```
0)  Début Fonction puis (n:entier) : réel ;
1)  p:=1 ;
2)  Pour j de 1 à n faire
        p ← p*2
3)  Puis ←p
Fin Puis
```

## Partie II

**1°) Analyse du PP**

```
Résultat = Affichage
Affichage = Proc Affiche (diagonale)
diagonale = [Associer (diagonale, "c:\diagonal.txt")]Proc Remplir (n,m, diagonale)
(n,m)= Proc Remplissage(n,m)
Fin PP
```

**Tableau de déclaration des nouveaux types**

| Type |
|---|
| TypeMat = tableau [1..10,1..10] d'entiers |

**Tableau de déclaration des objets globaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| diagonale | Texte | Fichier texte contenant par ligne les éléments d'une diagonale droite |
| N | Entier | Taille de la matrice |
| M | TypeMat | Matrice de taille (nxn) |
| Affiche | Procédure | Procédure qui permet d'afficher les lignes contenant 4 chiffres distincts au moins |
| Remplir | Procédure | Procédure qui permet de remplir le fichier texte diagonal |
| Remplissage | Procédure | Procédure qui permet de saisir un entier n e de remplir la matrice m |

**Algorithme du PP**

```
0)  Début PP
1)  Proc Remplissage(n,m)
2)  Associer (diagonale, "c:\diagonal.txt")
    Proc Remplir (n,m, diagonale)
3)  Proc Affiche (diagonale)
4)  Fin PP
```

**2°) Analyse de la procédure REMPLISSAGE**

```
Procédure REMPLISSAGE (var n : entier ; var M : typemat)
Résultat = M
M= [] Pour c de 1 à n faire
        M[1,c] ← random(9)+1
    FinPour
    Pour l de 2 à n faire
        Pour c de 1 à n-l+1 faire
            S←0
            Pour cpt de c à n-l+2 faire
                s ← s+ M[l-1,cpt]
            FinPour
            M[l,c] ← s
        FinPour
    FinPour
N = [] Répéter
        N= donnée ("introduire la taille de la matrice")
    Jusqu'à n dans [5..10]
Fin Remplissage
```

**TDO de la procédure REMPLISSAGE**

| Objet | Type / Nature | Rôle |
|---|---|---|
| C,l,cpt | Variable/entier | Compteurs |
| S | Variable/entier | Variable intermédiaire, calcul de la somme |

**Algorithme de la procédure REMPLISSAGE**

```
0)  Procédure REMPLISSAGE (var n : entier ; var M : typemat)
1)  Répéter
        Ecrire ("introduire la taille de la matrice")
        Lire (n)
    Jusqu'à n dans [5..10]
2)  Pour c de 1 à n faire
        M[1,c] ← random(9)+1
    FinPour
    Pour l de 2 à n faire
        Pour c de 1 à n-l+1 faire
            S←0
            Pour cpt de c à n-l+2 faire
                s ← s+ M[l-1,cpt]
            FinPour
            M[l,c] ← s
        FinPour
    FinPour
3)  Fin Remplissage
```

**Analyse de la procédure REMPLIR**

```
Procédure REMPLIR (n :entier ; M :typeMat ; var diag : texte)
Résultat = diag
diag=[Recréer(diag)] Pour i de 1 à n faire
                    ch←''
                    k←i
                    Pour j de 1 à i faire
                        Convch(M[j,k],ch1)
                        ch ←ch+ ch1
                        k←k-1
                    FinPour
                    Ecrire_nl(diag,ch)
                FinPour
                Fermer(diag)
Fin remplir
```

**TDO de la procédure REMPLIR**

| Objet | Type / Nature | Rôle |
|---|---|---|
| i, j, k | Entiers | Compteurs |
| Ch | Chaîne | Permet de former le contenu d'une ligne du fichier diagonal.txt |
| nbch | Chaîne | Permet de transformer le contenu d'une case en une chaîne |

**Algorithme de la procédure REMPLIR**

```
0) Procédure REMPLIR (n :entier ; M :typeMat ; var diag : texte)
1) Recréer(diag)
    Pour i de 1 à n faire
        ch←''
        k←i
        Pour j de 1 à i faire
            Convch(M[j,k],nbch)
            ch ←ch+ nbch
        FinPour
        Ecrire_nl(diag,ch)
    FinPour
    Fermer(diag)
2) Fin remplir
```

**Analyse de la procédure AFFICHE**

```
Procédure AFFICHE (diag :texte)
Résultat = affichage
Affichage = [Ouvrir(diag)]   Tant que non (fin_fichier(diag)) faire
                                Lire_nl (diag, ch)
                                Si FN DISTINCTS(ch) alors écrire (ch)
                            Finsi
                        Fin Tant que
                        Fermer(diag)
Fin affichage
```

**TDO de la procédure AFFICHE**

| Objet | Type / Nature | Rôle |
|---|---|---|
| Ch | Chaîne | Permet de lire le contenu d'une ligne du fichier diagonal.txt |
| Distincts | Fonction | Permet de vérifier si une chaîne comporte au moins 4 chiffres distincts |

**Algorithme de la procédure AFFICHE**

```
0) Procédure affiche (diag :texte)
1) Ouvrir(diag)
    Tant que non (fin_fichier(diag)) faire
        Lire_nl (diag, ch)
        Si FN DISTINCTS(ch) alors écrire (ch)
        Finsi
    Fin Tant que
    Fermer(diag)
2) Fin affichage
```

**Analyse de la fonction DISTINCTS**

```
Fonction DISTINCTS (ch :chaîne) : booléen
Résultat = distincts ←verif
Verif = [verif ← vrai] Si long(chdist) < 4 alors verif ← faux
        FinSi
Chdist = [i ←0 ; chdist ←ch[1]] répéter
                    i ← i+1
                    [ j←0] répéter
                            j ← j+1
                        jusqu'à (ch[i] = chdist[j]) ou (j = long(chdist))
                        Si ch[i] ≠ chdist[j] alors chdist ← chdist + ch[i]
                    FinSi
                Jusqu'à (i=long(ch)) ou (long(chdist)=4)
FinDistincts
```

**TDO de la fonction Distincts**

| Objet | Type / Nature | Rôle |
|---|---|---|
| i,j | Entiers | Compteurs |
| Chdist | Chaîne | C'est une chaîne qui contiendra les chiffres distincts de ch |
| verif | logique | Variable intermédiaire |

**Algorithme de la fonction distincts**

```
0) Fonction DISTINCTS (ch :chaîne) : booléen
1) i ←0 ; chdist ←ch[1]
    Répéter
            i ← i+1
            J←0
            Répéter
                    j ← j+1
            Jusqu'à (ch[i] = chdist[j]) ou (j = long(chdist))
                Si ch[i] ≠ chdist[j] alors chdist ← chdist + ch[i]
            FinSi
    Jusqu'à (i=long(ch)) ou (long(chdist)=4)
2) verif ← vrai
    Si long(chdist) < 4 alors verif ← faux
    FinSi
3) distincts ← verif
3) FinDistincts
```
