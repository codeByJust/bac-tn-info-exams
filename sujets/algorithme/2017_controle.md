---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2017
session: Contrôle
coefficient: 2.25
duree: 3h
pages: 4
---

# Exercice 1 : (3 points)

Soit le tableau de déclaration des nouveaux types suivant :

```
Type
    Personne = Enregistrement
                   id, age : entier
                   genre : caractère
               Fin Personne
    Tab1 = tableau de 100 Personne
    Tab2 = tableau de 200 Personne
```

Soient **H** et **F** deux tableaux contenant respectivement **n1** et **n2** enregistrements de type **Personne** et triés selon l'ordre croissant du champ **id**.

Et soit l'algorithme de la procédure **Traitement** suivant :

```
0)  Def Proc Traitement (n1,n2 : Octet ; H, F : Tab1 ; Var P : Tab2)
1)  k←0, i ← 0, j←0
    Répéter
        k←k+1
        i←i+1
        P[k] ← H[i]
        k←k+1
        j←j+1
        P[k] ← F[j]
    Jusqu'à (i=n1) ou (j=n2)
    Si (i=n1) Alors
        Pour c de j+1 à n2 Faire
            k←k+1
            P[k] ← F[c]
        FinPour
    Sinon
        Pour c de i+1 à n1 Faire
            k←k+1
            P[k] ← H[c]
        FinPour
    FinSi
2)  Fin Traitement
```

**Travail demandé :**

**1)** Donner le contenu du tableau **P** après exécution de la procédure **Traitement** pour **n1=4, n2=6** et les valeurs de **H** et **F** suivantes :

**H :**

| id = 123<br>age = 57<br>genre = "M" | id = 125<br>age = 22<br>genre = "M" | id = 363<br>age = 35<br>genre = "M" | id = 430<br>age = 33<br>genre = "M" |
|---|---|---|---|

**F :**

| id = 113<br>age = 57<br>genre = "F" | id = 115<br>age = 30<br>genre = "F" | id = 263<br>age = 18<br>genre = "F" | id = 380<br>age = 55<br>genre = "F" | id = 455<br>age = 23<br>genre = "F" | id = 663<br>age = 19<br>genre = "F" |
|---|---|---|---|---|---|

**2)** Déduire le rôle de la procédure **Traitement**.

**3)** Apporter les modifications nécessaires au contenu de la boucle **Répéter** pour obtenir le tableau **P** trié selon le champ **id**.

# Exercice 2 : (3 points)

Soient **a** et **n** deux entiers naturels non nuls et **F** une fonction définie de la façon suivante :

```
F(a,0) = 1
F(a,n) = F(a*a , n div 2)              Si n est pair
F(a,n) = a * F(a*a , (n-1) div 2)      Si n est impair
```

**1)** Donner la trace d'exécution de la fonction **F** pour chacun des cas suivants :

- **1ᵉʳ cas** : a = 2 et n = 2
- **2ᵉᵐᵉ cas** : a = 2 et n = 3

**2)** En déduire le rôle de la fonction **F**.

**3)** Ecrire un **algorithme récursif** de la fonction **F**.

# Exercice 3 : (4 points)

En mathématiques, la constante de **Brun (B)** des nombres premiers jumeaux est la somme de la série des inverses des nombres premiers distants de 2.

$$B = \left(\frac{1}{3}+\frac{1}{5}\right) + \left(\frac{1}{5}+\frac{1}{7}\right) + \left(\frac{1}{11}+\frac{1}{13}\right) + \left(\frac{1}{17}+\frac{1}{19}\right) + \left(\frac{1}{29}+\frac{1}{31}\right) + \cdots$$

On rappelle qu'un nombre est dit premier s'il est divisible uniquement par **1** et par lui-même. Par convention l'entier **1** n'est pas premier.

**Travail demandé :**

Ecrire un algorithme d'une fonction **Brun (epsilon)** permettant de calculer, à *epsilon* près, une valeur approchée de la constante de **Brun** définie précédemment (avec *epsilon* un réel passé en paramètres et dont la valeur est déjà saisie dans le module appelant).

**NB :** Chaque algorithme proposé doit être accompagné d'un tableau de déclaration des objets ayant la forme suivante :

| Objet | Type / Nature | Rôle |
|---|---|---|
| | | |

# Problème : (10 points)

La stéganographie est une méthode qui consiste à cacher un texte dans une image numérique bitmap. Cette méthode peut aider à échanger des messages secrets.

Dans une image **RVB**, chaque pixel est représenté par une chaîne de **6** chiffres hexadécimaux ; les deux premiers représentent l'intensité de la couleur **"Rouge"**, les deux suivants celle de la couleur **"Vert"** et les deux derniers représentent l'intensité de la couleur **"Bleu"**.

**Exemples :**

| Couleur | Rouge | Vert | Noir | Blanc | Orange | Bleu | Rose |
|---|---|---|---|---|---|---|---|
| Code RVB | "FF0000" | "00FF00" | "000000" | "FFFFFF" | "ED7F10" | "0000FF" | "FD6C9E" |

On se propose d'utiliser cette technique pour crypter un texte. Pour cela on dispose d'un fichier texte à crypter nommé **"source.txt"** situé sur la racine du disque **C** et comportant **N** lignes non vides (**1 ≤ N ≤ 40**) de longueur maximale **120** caractères chacune.

Le procédé de cryptage est décrit ci-dessous :

- générer une matrice carrée **M (40x40)** à partir du fichier **"source.txt"** comme suit :
  - initialiser les cases de la matrice par le code de la couleur blanche **"FFFFFF"**
  - remplir chaque ligne de la matrice **M** par une ligne du fichier **"source.txt"** de la manière suivante :
    - ajouter à la fin de la ligne, si c'est nécessaire, un ou deux espaces pour que sa longueur soit divisible par trois
    - subdiviser la ligne en blocs de trois caractères consécutifs et remplir chaque case de la matrice par la chaîne résultante de la concaténation des équivalents hexadécimaux du code **ASCII** des trois caractères de chaque bloc
- générer un fichier **"code.txt"** à partir de la matrice **M**, où chaque ligne du fichier correspond à la concaténation du contenu d'une colonne de la matrice.

**Exemple :**

Pour le fichier **"source.txt"** suivant :

```
BAC SI 2016
44 %
BAC SC 2016
60 %
```

On obtient la matrice **M** suivante :

| | | 1 | 2 | 3 | 4 | ... | 39 | 40 |
|---|---|---|---|---|---|---|---|---|
| | **1** | 424143 | 205349 | 203230 | 313620 | ... | FFFFFF | FFFFFF |
| | **2** | 343420 | 252020 | FFFFFF | FFFFFF | ... | FFFFFF | FFFFFF |
| | **3** | 424143 | 205343 | 203230 | 313620 | ... | FFFFFF | FFFFFF |
| | **4** | 363020 | 252020 | FFFFFF | FFFFFF | ... | FFFFFF | FFFFFF |
| | ... | FFFFFF | FFFFFF | FFFFFF | FFFFFF | ... | FFFFFF | FFFFFF |
| | **39** | FFFFFF | FFFFFF | FFFFFF | FFFFFF | ... | FFFFFF | FFFFFF |
| | **40** | FFFFFF | FFFFFF | FFFFFF | FFFFFF | ... | FFFFFF | FFFFFF |

**En effet :**

- la matrice **M** a été initialisée par le code de la couleur blanche **"FFFFFF"**
- la première ligne de la matrice **M** est remplie à partir de la première ligne du fichier **"source.txt"** comme suit :
  - étant donné que la longueur de la première ligne du fichier **"source.txt"** est non divisible par **3**, on ajoute un espace à la fin pour obtenir **4** groupements de **3** caractères consécutifs :

    `BAC | SI | 201 | 6(sp)`

  - le premier élément de la matrice **M[1,1]** est égal à **"424143"** car :
    - le code **ASCII** de **"B"** est **66** et son équivalent hexadécimal est **42**
    - le code **ASCII** de **"A"** est **65** et son équivalent hexadécimal est **41**
    - le code **ASCII** de **"C"** est **67** et son équivalent hexadécimal est **43**
    - la concaténation des **3** équivalents hexadécimaux donne **"424143"** d'où le contenu de **M[1,1] = "424143"**
  - le même procédé donne **M[1,2] = "205349"**, **M[1,3] = "203230"** et **M[1,4] = "313620"**
- les autres lignes de la matrice **M** sont remplies selon le même procédé.

D'où, en concaténant les valeurs de chaque colonne de la matrice **M** pour former une ligne du fichier, on obtient le fichier **"code.txt"** ci-dessous :

```
424143343420424143363020FFFFFF........................FFFFFFFFFFFF
205349252020205343252020FFFFFF........................FFFFFFFFFFFF
203230FFFFFF203230FFFFFFFFFFFF........................FFFFFFFFFFFF
313620FFFFFF313620FFFFFFFFFFFF........................FFFFFFFFFFFF
...................................................................
FFFFFFFFFFFF..............................FFFFFFFFFFFFFF
```

**Travail demandé :**

**1-** Analyser le problème en le décomposant en modules.

**2-** Ecrire un algorithme solution pour chaque module envisagé. Chaque algorithme proposé doit être accompagné d'un tableau de déclaration des objets ayant la forme suivante :

| Objet | Type / Nature | Rôle |
|---|---|---|
| | | |

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Corrigé : Algorithmique et Programmation**

**Section : Sciences de l'informatique**

**Session de contrôle 2017**

## Exercice 1 : (3 points)

**Question n°1 :**

| P | Id=123<br>Age=57<br>Genre=M | Id=113<br>Age=57<br>Genre=F | Id=125<br>Age=22<br>Genre=M | Id=115<br>Age=30<br>Genre=F | Id=363<br>Age=35<br>Genre=M | Id=263<br>Age=18<br>Genre=F | Id=430<br>Age=33<br>Genre=M | Id=380<br>Age=55<br>Genre=F | Id=455<br>Age=23<br>Genre=F | Id=663<br>Age=19<br>Genre=F |
|---|---|---|---|---|---|---|---|---|---|---|

**Question n°2 :**

Cette procédure permet de **fusionner** les deux tableaux H et F en **un tableau P** d'une manière **alternée** jusqu'à la fin du tableau ayant la plus petite taille ; **le reste des valeurs de l'autre tableau seront placées successivement à la fin de P**.

**Question n°3 :**

```
0)  Def Proc Traitement (n1, n2 : Octet ; H, F : Tab1 ; Var k : Octet ; Var P : Tab2)
1)  k←0, i ← 0, j←0
    Répéter
        k←k+1
        i ←i+1
        j ←j+1
        Si H[i].id < F[j].id Alors
                            P[k] ← H[i]
                            j ←j-1
        Sinon
                            P[k] ← F[j]
                            i←i-1
        Fin Si
    Jusqu'à (i=n1) ou (j=n2)
    Si (i=n1) Alors
        Pour c de j+1 à n2 Faire
            k←k+1
            P[k] ← F[c]
        FinPour
    Sinon
        Pour c de i+1 à n1 Faire
            k←k+1
            P[k] ← H[c]
        FinPour
    FinSi
2)  Fin Traitement
```

## Exercice 2 : (3 points)

**Question n°1 :**

F (2, 2) = F (4, 1) = 4 * F (16, 0) = 4 * 1 = 4

F (2, 3) = 2 * F (4, 1) = 2 * 4 * F (16, 0) = 2 * 4 * 1 = 8

**Question n°2 :**

Cette fonction retourne la **puissance d'ordre n d'un entier a (aⁿ)**.

**Question n° 3 :**

```
0)  Def FN F (a, n : Entier) : Entier Long
1)  Si n = 0 Alors F← 1
        Sinon Si n mod 2 = 0 Alors F ← FN F (a*a, n div 2)
            Sinon F ← a * FN F (a*a, (n-1) div 2)
    FinSi
2)  Fin F
```

## Exercice 3 : (4 points)

**L'algorithme de la fonction Brun :**

```
0)  Def FN Brun (Epsilon : Réel) : Réel
1)  B← 0, k← 1
    Répéter
        k←k+2
        Si (FN Premier(k)) et (FN Premier (k+2)) Alors
            B1←B
            B←B+1/k + 1/(k+2)
        FinSi
    Jusqu'à abs (B-B1) < Epsilon
2)  Brun ←B
3)  Fin Brun
```

**Tableau de déclaration des objets**

| Objet | Type / Nature | Rôle |
|---|---|---|
| K | Entier Long | Compteur d'entier impair |
| B, B1 | Réel | Calculer la constante de Brun |
| Premier | Fonction | Vérifier si un entier est premier |

**L'algorithme de la fonction Premier :**

```
0)  Def Fn Premier (N : Entier Long) : Booléen
1)  i←2
    TANTQUE (N mod i <>0) ET (i≤N div 2) FAIRE
        i←i+1
    FinTantque
2)  Premier ← (i> N div 2) ET (N>1)
3)  Fin Premier
```

**Tableau de déclaration des objets**

| Objet | Type / Nature | Rôle |
|---|---|---|
| i | Entier Long | Compteur d'entier impair |

## Problème : (10 points)

**Analyse du programme Principal :**

```
Résultat = G
G = Associer (G,"Code.txt"),
        Proc Resultat(M,G)
M = Proc FormationMatrice(F,M)
F = Associer (F,"Source.txt")
```

**Tableau de déclarations des nouveaux types**

| Type |
|---|
| Matrice = Tableau de 40 x 40 chaîne [6] |

**Tableau de déclarations des objets globaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| F | Texte | Fichier texte à crypter |
| G | Texte | Fichier crypté |
| M | Matrice | Matrice utilisée pour crypter F |
| Resultat | Procédure | Permet de générer le fichier crypté à partir de la matrice M |
| FormationMatrice | Procédure | Permet de remplir la matrice M à partir du fichier à crypter |

**Algorithme de la procédure FormationMatrice :**

```
0)  Def Proc FormationMatrice (Var F : Texte ; Var M : Matrice)
1)  Pour L de 1 à 40 Faire
        Pour C de 1 à 40 Faire
            M[L,C] ← "FFFFFF"
        FinPour
    FinPour
2)  Ouvrir(F), L ← 0
    Tant que Non (Fin-Fichier(F)) Faire
        Lire_nl(F,Lig)
        L←L+1
        Si Long(Lig) mod 3 = 1 Alors Lig←Lig+"  "
            Sinon Si Long(Lig) mod 3 = 2 Alors Lig←Lig+" "
        FinSi
        C←0
        Répéter
            C←C+1
            M[L,C] ← Fn Hexa(Ord(Lig[1])) + Fn Hexa(Ord(Lig[2])) + Fn Hexa(Ord(Lig[3]))
            Efface (Lig, 1, 3)
        Jusqu'à Long (Lig)=0
    FinTantque
3)  Fermer(F)
4)  Fin FormationMatrice
```

**Tableau de Déclarations des Objets Locaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| L | Octet | Compteur de lignes |
| C | Octet | Compteur de colonnes |
| Lig | Chaîne de caractères | Contient une ligne du fichier à crypter |
| Hexa | Fonction | Calculer l'équivalent hexadécimal d'un entier de deux chiffres |

**Algorithme de la fonction Hexa :**

```
0)  Def Fn Hexa(k : Octet) : Chaîne
1)  a ← k div 16
2)  b ← k mod 16
3)  Si a < 10 Alors Cha ← Chr (ORD ("0") + a)
        Sinon Cha ← Chr (ORD ("A") + a - 10)
    FinSi
4)  Si b < 10 Alors Chb ← Chr (ORD ("0") + b)
        Sinon Chb ← Chr (ORD ("A") + b - 10)
    FinSi
5)  Hexa ←Cha + Chb
6)  Fin Hexa
```

**Tableau de déclarations des objets locaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| a | Octet | Quotient de la division euclidienne d'un entier k Par 16 |
| b | Octet | Reste de la division euclidienne d'un entier k Par 16 |
| Cha | Caractère | Equivalent hexadécimal de a |
| Chb | Caractère | Equivalent hexadécimal de b |

**Algorithme de la procédure Résultat :**

```
1)  Def Proc Résultat (M : Matrice ; Var G : Texte)
2)  Recréer(G)
    Pour C de 1 à 40 Faire
        Lig←""
        Pour L de 1 à 40 Faire
            Lig←Lig+M[L,C]
        FinPour
        Ecrire_nl(G,Lig)
    FinPour
    Fermer(G)
3)  Fin Résultat
```

**Tableau de déclarations des objets locaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| L | Octet | Compteur de lignes |
| C | Octet | Compteur de colonnes |
| Lig | Chaîne de caractères | Contient la concaténation du contenu d'une colonne |
