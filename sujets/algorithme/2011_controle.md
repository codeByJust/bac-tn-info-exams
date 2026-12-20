---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2011
session: Contrôle
coefficient: 2.25
duree: 3h
pages: 3
---

# Première partie : (10 points)

# Exercice n°1 : (3 points)

Soient les algorithmes suivants qui permettent de réaliser des traitements sur des chiffres d'affaires (**CA**), saisis par l'utilisateur.

| Version 1 | Version 2 |
|---|---|
| 0) DEBUT Version1<br>1) COMPTEUR ← X<br>&nbsp;&nbsp;&nbsp;&nbsp;SOMME ← 0<br>&nbsp;&nbsp;&nbsp;&nbsp;Tant Que COMPTEUR < 4 Faire<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire("Saisir le chiffre d'affaires : ")<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Lire(CA)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;COMPTEUR ← COMPTEUR + 1<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SOMME ← SOMME + CA<br>&nbsp;&nbsp;&nbsp;&nbsp;Fin Tant Que<br>2) Ecrire ("Somme des chiffres d'affaires : ", SOMME)<br>3) Fin Version1 | 0) DEBUT Version2<br>1) SOMME ← 0<br>2) Pour COMPTEUR de 0 à 3 Faire<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire("Saisir le chiffre d'affaires : ")<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Lire(CA)<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SOMME ← SOMME + CA<br>&nbsp;&nbsp;&nbsp;&nbsp;Fin Pour<br>3) Ecrire ("Somme des chiffres d'affaires : ", SOMME)<br>4) Fin Version2 |

Pour chacune des questions suivantes, valider les propositions par **V** si la réponse est correcte ou par **F** dans le cas contraire.

**1-** *Dans la version n°1*, quelle(s) est (sont) la (les) valeur(s) de la variable **X** qui permet(tent) l'exécution de la boucle Tant Que ?

- [ ] 0
- [ ] 3
- [ ] 4
- [ ] 5

**2-** *Dans la version n°1*, quelle(s) est (sont) la(les) valeur(s) de la variable **X** qui permet(tent) de saisir exactement **10** chiffres d'affaires (**CA**) ?

- [ ] – 6
- [ ] – 4
- [ ] 6
- [ ] 10

**3-** *Dans la version n°2*, que contiendra la variable **SOMME** à la fin de l'exécution de cet algorithme si l'utilisateur saisit dans l'ordre, les valeurs **0**, **10**, **20** puis **30** ?

- [ ] 0
- [ ] 30
- [ ] 40
- [ ] 60

# Exercice n°2 : (3,5 points)

Soit la suite **U** définie par :

$$\begin{cases} U_0 = 1 + \dfrac{1}{m} \text{ (avec } m, \text{ un entier strictement positif)} \\ U_n = 1 + \dfrac{1}{U_{n-1}} \text{ pour tout entier naturel } n \geq 1 \end{cases}$$

**1)** Ecrire **l'algorithme** d'une fonction intitulée **Calc_Suite** qui permet de calculer le **nᵉᵐᵉ** terme de cette suite pour un entier **m**. (**m** et **n** sont deux entiers saisis dans le programme appelant)
**2)** Quel est l'ordre de récurrence de cette fonction ? Justifier la réponse.

# Exercice n°3 : (3,5 points)

Si **ℓ** et **c** désignent respectivement une ligne et une colonne d'une matrice d'entiers notée **Mat**, de dimension **M x N**, on dit qu'**une ligne ℓ est symétrique**, si :

Pour tout élément de cette ligne : **Mat[ℓ, c] = Mat[ℓ, N – c + 1]**

Ecrire **l'analyse** d'un module intitulé **Nb_Lig_Sym** permettant de déterminer le **nombre de lignes symétriques** dans la matrice **Mat**.

# Deuxième partie : (10 points)

Dans le cadre de la réalisation d'un projet scientifique, deux chercheurs résidants dans deux pays différents, s'échangent des données sur Internet. Pour assurer la confidentialité de leur projet, les messages échangés sont cryptés.

Le message initial se compose au maximum de **50** lignes et chaque ligne contient **50** caractères au maximum. Ce message est stocké dans un fichier texte intitulé **« TxtInit.txt »** sur la racine du lecteur **C**.

En supposant que ce texte est déjà saisi, on se propose de créer un deuxième fichier texte intitulé **« TxtCryp.txt »** contenant le message qui sera crypté de la manière suivante :

**1ᵉʳᵉ étape :**
Remplir une matrice d'entiers **MC** par les codes **ASCII** (en base 10) des caractères du message initial. Chaque ligne de la matrice contiendra les codes **ASCII** des caractères d'une ligne du fichier **« TxtInit.txt »**. Le nombre de lignes de la matrice **MC** est égal au nombre de lignes du fichier **« TxtInit.txt »** et le nombre de colonnes de la matrice **MC** est égal à la longueur (**long_max**) de la plus longue ligne du fichier.
Pour les lignes ayant une longueur inférieure à **long_max**, on complète les cases restées vides par le code **ASCII** du caractère **espace** (qui est égal à **32**).

**2ᵉᵐᵉ étape :**
Convertir, dans la même matrice, tous les éléments de **MC** en base **8**.

**3ᵉᵐᵉ étape :**
Stocker dans **« TxtCryp.txt »**, les colonnes de la matrice **MC**, de la colonne la plus à gauche à la colonne la plus à droite. Chaque colonne de la matrice **MC** occupera une ligne et les éléments de cette ligne seront séparés par le caractère **espace**.

## Exemple :

Si le fichier **« TxtInit.txt »** contient le texte suivant :

```
Bonjour
Test1
Merci
```

alors les étapes de détermination du fichier **« TxtCryp.txt »** seront les suivantes :

**1ᵉʳᵉ étape :** A partir du fichier **« TxtInit.txt »** précédent, on obtient la matrice **MC** suivante :

| MC | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| **1** | 66 | 111 | 110 | 106 | 110 | 117 | 114 |
| **2** | 84 | 101 | 115 | 116 | 49 | 32 | 32 |
| **3** | 77 | 101 | 114 | 99 | 105 | 32 | 32 |

Où **66** est le code **ASCII** de **« B »**, **111** celui de **« o »**, ... et **32** le code **ASCII** du caractère **espace**.

**2ᵉᵐᵉ étape :** Après la conversion en base 8, on obtient la matrice **MC** suivante :

| MC | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| **1** | 102 | 157 | 156 | 152 | 156 | 165 | 162 |
| **2** | 124 | 145 | 163 | 164 | 61 | 40 | 40 |
| **3** | 115 | 145 | 162 | 143 | 151 | 40 | 40 |

> [Figure-1 : cercle autour de la valeur 162 (case MC[1,7]) avec une flèche pointant vers l'annotation "162 est la conversion en base 8 de (114)₁₀"]

**3ᵉᵐᵉ étape :** A partir de la matrice **MC** précédente, on obtient le fichier **« TxtCryp.txt »** suivant :

```
102 124 115
157 145 145
156 163 162
152 164 143
156 61 151
165 40 40
162 40 40
```

> [Figure-2 : cercle autour de la ligne "152 164 143" du fichier avec une flèche pointant vers l'annotation "La ligne n°4 du fichier « TxtCryp.txt » correspond à la colonne n°4 de la matrice MC"]

**Travail demandé :**

**1.** Analyser le problème en le décomposant en modules et en déduire l'algorithme du programme principal.
**2.** Analyser chacun des modules envisagés précédemment et en déduire les algorithmes correspondants.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Correction Epreuve de contrôle - Session de juin 2011**

## Première partie : (10 points)

## Exercice n°1 : (3 points)

**1-** On rappelle que pour que la boucle **tantque** soit exécutée, la condition doit être vérifiée. Dans notre cas, la valeur de COMPTEUR doit être inférieure à 4.

- **V** 0
- **V** 3
- **F** 4
- **F** 5

**2-** Pour que le traitement s'exécute exactement 10 fois et compte tenu que l'avancement dans le compteur se fait par un pas=1, la valeur de X est déterminée de la manière suivante :

Nombre de répétitions = (Valeur finale – valeur initiale) + 1

10 = 3 – X + 1

X = 3 + 1 – 10 = -6

- **V** -6
- **F** -4
- **F** 6
- **F** 10

**3-** La trace du programme révèle les valeurs suivantes :

| Somme | Compteur | CA |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 10 |
| 10 | 2 | 20 |
| 30 | 3 | 30 |
| 60 | 4 | |

- **F** 0
- **F** 30
- **F** 40
- **V** 60

## Exercice n°2 : (3,5 points)

Dans cet exercice il est demandé **l'algorithme** d'une fonction.

D'après la définition de la suite, on déduit qu'elle est définie selon 2 cas :

1) **Cas 1, n=0**, le résultat (U) est égal à **1 + 1/m**, puisque la valeur du résultat est fixée, il s'agit d'un **cas d'arrêt** du traitement récursif.
2) **Cas 2, n≥1**, le résultat (U) est égal à **1 + 1/U(n-1)**, puisque la valeur du résultat n'est pas fixée et est définie en fonction de **U(n-1)**, il ne s'agit pas d'un cas d'arrêt du traitement. De plus, comme le résultat est défini en fonction du terme précédent, on en déduit qu'il s'agit de la définition de l'étape **d'avancement** dans le traitement récursif

On obtient alors l'algorithme suivant pour **la fonction Calc-Suite** :

**1. Calcul du nᵉᵐᵉ terme de U**

**Solution récursive**

```
0/  DEFFN Calc_Suite (n , m: entier) : réel
1/  Si n = 0 Alors Calc_Suite ← 1 + 1/m
    Sinon Calc_Suite ← 1+ 1/ FN Calc_Suite(n-1,m)
    Finsi
2/  FIN Calc_Suite
```

**Solution itérative**

```
0/  DEFFN Calc_Suite (n , m: entier) : réel
1/  s ← 1 + 1/m
    Pour i de 1 à n faire
        s ←1 + 1/s
    FinPour
2/  Calc_Suite ← s
3/  FIN Calc_Suite
```

**2.** L'ordre de récurrence de la fonction est égal à **1** car le terme Uₙ est **défini à partir du terme Uₙ₋₁**.

## Exercice n°3 : (3,5 points)

**Analyse de la fonction Nb_Lig_Sym** permettant de déterminer le nombre de lignes symétriques de la matrice Mat :

```
DEFFN Nb_Lig_Sym (Mat : matrice; m, n : entier) : entier
Résultat = Nb_Lig_Sym ← nb
nb = [nb ← 0]
        Pour L de 1 à m Faire
            Si FN Sym (Mat,L,n)
            Alors nb ← nb+1
            FinSi
        FinPour
Fin Nb_Lig_Sym
```

**TDO Locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| nb | Entier | Nombre de lignes symétriques |
| L | Entier | Compteur |
| Sym | Fonction/Booléen | Fonction permettant de vérifier la symétrie d'une ligne |

```
DEFFN Sym (Mat : matrice ; lig, n : entier) : Booléen
Résultat = Sym ← valid
Valid = [i ← 1, valid ← (Mat[lig,i]=Mat[lig,n])]
        Tant que (i<=n Div 2) Et valid Faire
            i ← i+1
            valid ← (Mat[lig,i]=Mat[lig,n-i+1])
        FinTant que
Fin Sym
```

**TDO Locaux**

| Objet | Type/Nature |
|---|---|
| i | Entier |
| valid | Booléen/logique |

## Deuxième partie : (10 points)

**Analyse du programme principal**

```
DEBUT Cryptage
Résultat = TR
TR = Proc Conv_nbr_txt (TR, MC₀, lig, Long_Max)
MC₀ = Proc Conv_Oct (MC_D, lig, Long_Max)
MC_D = Proc Remplir (TD, MC_D, lig, Long_Max)
TD = Assigner (TD, "C:\txtinit.txt")
lig ← FN Nb_ligne (TD)
Long_Max ← FN Plus_long (TD)
Fin Cryptage
```

**Tableau de déclaration des nouveaux types**

| Type |
|---|
| Matrice = Matrice [1..50, 1..50] d'entiers |

**Tableau de déclaration des objets globaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| TD | Texte | Texte à crypter (supposé déjà saisi) |
| TR | Texte | Texte résultant (texte crypté) |
| MC | Matrice | Matrice contenant les codes ascii des caractères de T, puis convertis de la base 10 vers la base 8 |
| Col | Octet | Nombre de colonnes de MCD (nombre de caractères dans la ligne la plus longue de T) |
| Lig | Octet | Nombre de lignes de MCD (nombre de lignes dans T) |
| Plus_long | Fonction | Fonction qui retourne la valeur de Col |
| Nb_ligne | Fonction | Fonction qui retourne la valeur de Lig |
| Conv_Oct | Procédure | Procédure qui convertit les éléments de MCD en octal |
| Conv_nbr_txt | Procédure | Procédure qui remplit le fichier texte TR à partir de MCD |
| Remplir | Procédure | Procédure qui remplit la matrice MC à partir du fichier texte T |

**Analyse de la procédure Remplir**

**Rôle du module :** Remplissage à partir du fichier texte TD de la matrice M, qui contiendra, soit le code ASCII du caractère à traiter M[L, c] ← Ord(ph[c]) soit un espace (M[L,c] ← Ord(" ")).

```
DEFPROC Remplir (Var TD : Texte ; Var M : Matrice ; Lig, Long_Max : Octet)
Résultat = M
M = [ L ← 0, Ouvrir (TD) ]
    Tant que (Non Fin_fichier(TD)) Faire
        L ← L + 1
        Lire (TD, ph)
        Pour c De 1 à Long_Max Faire
            Si (c ≤ Long (ph)) Alors M[L, c] ← Ord(ph[c])
            Sinon M[L,c] ← Ord(" ")
            FinSi
        FinPour
    FinTant que
Fin Remplir
```

*Annotations du corrigé :*

- Traitement de toutes les lignes du fichier
- Toutes les lignes ont la même longueur Long-Max
- Traitement des premiers caractères c de chaque ligne L de TD. Astuce : on utilise les mêmes compteurs pour la matrice M.
- Traitement des derniers caractères (si nécessaire) : Ajout des espaces pour obtenir des lignes de même longueur.

**Tableau de déclaration des objets locaux**

| Objet | Type/Nat | Rôle |
|---|---|---|
| L | Octet | Compteur pour les lignes |
| c | Octet | Compteur pour les colonnes |
| ph | Chaîne | Variable contenant chaque ligne lue du fichier |

**Analyse de la procédure Conv_nbr_txt**

**Rôle du module :** Remplissage à partir de la matrice M, du fichier texte TR.

```
DEFPROC Conv_nbr_txt ( Var TR : Texte ; MC : Matrice ; lig, Long_Max : Octet)
Résultat = TR
TR = [Assigner (TR, "C:/txtcryp.txt"), Recréer (TR)]
    Pour c De 1 à Long_Max Faire
        Ph ← ""
        Pour L De 1 à lig Faire
            Convch (MC [L,c], ch)
            Ph ← ph + ch + " "
        FinPour
        Ecrire_nl (TR, ph)
    FinPour
Fin Conv_nbr_txt
```

*Annotations du corrigé :*

- Traitement de toutes les colonnes de la matrice M (parcours vertical de M)
- Traitement de toutes les lignes de la matrice M (parcours horizontal de M)
- Conversion de chaque élément de la matrice en caractère.
- Rangement de chaque résultat intermédiaire ch, dans la variable Ph et séparation des résultats intermédiaires par un espace.

**Tableau de déclaration des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| L | Octet | Compteur pour les lignes |
| c | Octet | Compteur pour les colonnes |
| ph | Chaîne | Variable contenant chaque ligne lue du fichier |
| ch | Chaîne | Variable contenant la conversion d'un élément de la matrice en chaîne |

**Analyse de la procédure Conv_Oct**

**Rôle du module :** Conversion (cryptage) du contenu de la matrice M. Le cryptage consiste à convertir en base 8 Conv10_8 (M[L,c]) chaque caractère de la matrice et le ranger dans la même case.

```
DEFPROC Conv_Oct (Var M : Matrice ; Lig, Long_Max : Octet)
Résultat = M
M = [ ]
    Pour L De 1 à lig Faire
        Pour c De 1 à Long_Max Faire
            M[L,c] ← FN Conv10_8 (M[L,c])
        FinPour
    FinPour
Fin Conv_Oct
```

*Annotations du corrigé :*

- Traitement de toutes les lignes de la matrice M (parcours horizontal de M)
- Traitement de toutes les colonnes de la matrice (parcours vertical de M)
- Conversion de chaque élément de la matrice en base 8.

**Tableau de déclaration des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| L | Octet | Compteur pour les lignes |
| c | Octet | Compteur pour les colonnes |
| Conv10_8 | Fonction | Fonction qui retourne la conversion d'entier de la base 10 vers la base 8 |

**Analyse de la fonction Conv10_8**

**Rôle du module :** Conversion d'un entier d en base 8

```
Def FN Conv10_8 (d : Entier) : Entier
Résultat = Conv10_8 ← Res
Res = Valeur (ch, Res, e)
Ch = [Ch ← ""]
    Répéter
        R ← d MOD 8
        Convch (R, Ch1)
        d ← d div 8
        Ch ← Ch1 + Ch
    Jusqu'à (d = 0)
Fin Conv10_8
```

**Tableau de déclaration des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| R | Entier | Variable pour stocker le reste de la division |
| Res | Entier | Variable pour stocker le résultat de la fonction |
| e | Entier | Valeur de l'erreur |
| Ch1 | Chaîne | Variable pour stocker la conversion de R en chaîne |
| Ch | Chaîne | Chaîne résultat de la conversion |

**Analyse de la fonction Plus_long**

**Rôle du module :** Parcours du fichier texte T et détermination de la ligne la plus longue (Max).

```
DEFFN Plus_long (Var T : Texte) : Octet
Résultat = Plus_long ← Max
Max = [Ouvrir(T)
        Lire(T, ph)
        Max ← Long(ph)
        Tant que (Non Fin_fichier (T)) Faire
            Lire (T, ph)
            Si (Long (ph) > Max ) Alors
                Max ← Long (ph)
            Finsi
        FinTant que
Fin plus_long
```

*Annotations du corrigé :*

- Parcours de toutes les lignes du fichier texte T.
- Recherche de la longueur de phrase la plus longue et conservation de cette valeur dans la variable Max.

**Tableau de déclaration des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| Max | Octet | Variable temporaire pour stocker le résultat |
| Ph | Chaîne | Variable pour stocker chaque ligne lue à partir du texte |

**Analyse de la fonction Nb_ligne**

**Rôle du module :** Parcours du fichier texte TD et détermination de son nombre de lignes (N).

```
DEFFN Nb_ligne (Var TD : Texte) : Octet
Résultat = Nb_ligne ← N
N = [N ← 0, Ouvrir (TD)]
    Tant que (Non Fin_fichier (TD)) Faire
        Lire_nl (TD)
        N ← N + 1
    FinTant que
Fin Nb_ligne
```

*Annotations du corrigé :*

- Parcours de toutes les lignes du fichier texte TD.
- Détermination du nombre de lignes du fichier TD et conservation de cette valeur dans la variable N.

**Tableau de déclaration des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| N | Octet | Variable temporaire pour stocker le résultat |

**Algorithme du programme principal**

```
0)  Début cryptage
1)  Assigner (T, "C:\txtinit.txt")
2)  Lig ← FN Nb_ligne (T)
3)  Col ← FN Plus_long (T)
4)  Proc Remplir (T, MC, lig, col)
    Proc Conv_Oct (MC, lig, col)
5)  Assigner (TR, "C:/txtcryp.txt"), Recréer (TR)
    Proc Conv_nbr_txt (TR, MC, col, lig)
6)  Fermer (T), Fermer (TR)
7)  Fin cryptage
```

**Algorithme de la procédure Remplir**

```
0) DEFPROC Remplir (Var T : Texte ; Var M : Matrice ; Lig, Col : Octet)
1) L ← 0, Ouvrir (T)
    Tant que (Non Chercher_fin_fichier(T)) Faire
        L ← L + 1
        Lire (T, ph)
        Pour c De 1 à col Faire
            Si (c ≤ Long (ph)) Alors M[L,c] ← Ord(ph[c])
            Sinon M[L,c] ← Ord(" ")
            FinSi
        FinPour
    FinTant que
2) Fin Remplir
```

**Algorithme de la procédure Conv_nbr_txt**

```
0) DefProc Conv_nbr_txt (Var TR : Texte ; MC : Matrice ; col, lig : Octet)
1) Ajouter (TR)
    Pour L De 1 à lig Faire
        Ph ← ""
        Pour c De 1 à col Faire
            Convch (MC[L,c], ch)
            Ph ← ph + ch
        Finpour
        Ecrire_nl (TR, ph)
    Finpour
2) Fin Conv_nbr_txt
```

**Algorithme de la procédure Conv_Oct**

```
0) DEFPROC Conv_Oct (Var M : Matrice ; Lig, Col : Octet)
1) Pour L De 1 à lig Faire
        Pour c De 1 à col Faire
            M[L,c] ← FN Conv10_8 (M[L,c])
        FinPour
    FinPour
2) Fin Conv_Oct
```

**Algorithme de la fonction Conv10_8**

```
0) Def FN Conv10_8 (d : Entier) : Entier
1) Ch← ""
    Répéter
        R← d MOD 8
        Convch (R, Ch1)
        d← d div 8
        Ch ← Ch1 + Ch
    Jusqu'à (d = 0)
2) Valeur (ch, Res, e)
3) Conv10_8 ← Res
4) Fin Conv10_8
```

**Algorithme de la fonction Nb_ligne**

```
0) Def FN Nb_ligne (Var T : Texte) : Octet
1) N← 0, Ouvrir (T)
    Tant que (Non Fin_fichier (T)) Faire
        Lire_nl (T)
        N ← N + 1
    FinTant que
2) Nb_ligne ← N
3) Fin Nb_ligne
```

**Algorithme de la fonction plus_long**

```
0) Def FN Plus_long (Var T : Texte) : Octet
1) Ouvrir (T)
    Lire (T, ph)
    Max ← Long (ph)
    Tant que (Non Fin_fichier (T)) Faire
        Lire (T, ph)
        Si (Long (ph) > Max ) Alors
            Max ← Long (ph)
        Finsi
    FinTant que
2) Plus_long ← Max
3) Fin plus_long
```
