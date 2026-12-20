---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2013
session: Contrôle
coefficient: 2.25
duree: 3h
pages: 3
---

# Exercice 1 (2,5 points)

Soit l'algorithme de la fonction **Inconnue** suivante :

```
0) DEF FN Inconnue (A, B : Entier) : .............
1) Si A = B Alors Inconnue ← A
   Sinon Si A > B Alors Inconnue ← FN Inconnue (A-B, B) * A DIV (A-B)
   Sinon Inconnue ← FN Inconnue (A, B-A) * B DIV (B-A)
   FinSi
2) Fin Inconnue
```

**Travail demandé :**

**1-** Déterminer le type de retour de la fonction **Inconnue**.
**2-** Donner la trace d'exécution ainsi que les résultats retournés par la fonction **Inconnue** pour les valeurs de **A** et **B** suivantes :

- **A = 6** et **B = 15**
- **A = 8** et **B = 3**

**3-** Déduire le rôle de la fonction **Inconnue**.

# Exercice 2 (4 points)

Tout entier strictement positif peut s'écrire sous la forme d'une somme de puissances de **2**, où les exposants sont distincts.

**Exemples :**

- **9 = 2⁰ + 2³**
- **15 = 2⁰ + 2¹ + 2² + 2³**
- **156 = 2² + 2³ + 2⁴ + 2⁷**

**Travail demandé :**

**1-** Donner la décomposition en une somme de puissances de **2** distinctes pour les nombres **31** et **56**.
**2-** Ecrire un algorithme d'un module qui permet d'afficher la décomposition d'un entier **N**, en une somme de puissances de **2** distinctes.

# Exercice 3 (3,5 points)

Etant donnés **n** un entier strictement positif et $C_n^p$ définie comme suit :

$$C_n^p \begin{cases} C_n^0 = 1 \\ C_n^n = 1 \\ C_n^p = C_{n-1}^p + C_{n-1}^{p-1} \end{cases}$$

On se propose d'approcher la valeur de **S** définie par la formule suivante :

$$S = 1 + 2 \cdot \frac{1}{3\,C_2^1} + 2^2 \cdot \frac{1}{5\,C_4^2} + 2^3 \cdot \frac{1}{7\,C_6^3} + \cdots$$

**Travail demandé :**

**1-** En utilisant la définition donnée ci-dessus, écrire un algorithme d'une fonction nommée **Combinaison** permettant de calculer $C_n^p$.
**2-** Utiliser la fonction **Combinaison** afin d'écrire un algorithme d'un module qui permet de déterminer une valeur approchée de **S** à **epsilon** près.

# Problème (10 points)

Pour permettre la diffusion d'une émission payante, une chaîne télévisée transmet périodiquement aux récepteurs des abonnés, un fichier texte nommé **"F_Code.txt"**, généré selon le procédé suivant :

**1-** On remplit aléatoirement une matrice carrée **M** de dimension **NxN** par des lettres majuscules.

**2-** A partir de la matrice **M**, on génère un fichier texte nommé **"F_Inter.txt"** en parcourant la matrice **M** sous une forme circulaire où chaque ligne du fichier contient la concaténation des valeurs des cases du même niveau en commençant de la case du coin haut à gauche, comme le montre l'exemple ci-après.

**3-** On remplit le fichier **"F_Code.txt"** de la manière suivante :

**a-** La première ligne contient l'équivalent de **N** en binaire.
**b-** Chacune des autres lignes contient les conversions en hexadécimal des codes **ASCII** des caractères d'une ligne du fichier **"F_Inter.txt"**, séparés par le caractère **"#"**.

## Exemple :

A partir de la matrice **M** de dimension **5x5** suivante :

| M | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **1** | B | B | A | K | G |
| **2** | F | G | M | E | R |
| **3** | X | V | G | T | E |
| **4** | A | Z | E | R | D |
| **5** | A | S | S | E | K |

Le fichier **"F_Inter.txt"** aura le contenu suivant :

```
BBAKGREDKESSAAAXF
GMETREZV
G
```

Le fichier **"F_Code.txt"** généré sera représenté comme suit :

```
101
42#42#41#4B#47#52#45#44#4B#45#53#53#41#41#58#46#
47#4D#45#54#52#45#5A#56#
47#
```

**Travail demandé :**

**1-** Analyser le problème en le décomposant en modules.
**2-** Analyser chacun des modules envisagés.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**CORRIGÉ**

## Exercice 1 (2,5 points = 0,25 + 2 + 0,25)

**1-** Déterminer le type de retour de la fonction **Inconnue**.

*Entier*

**2-** Donner la trace d'exécution ainsi que les résultats retournés par la fonction **Inconnue** pour les valeurs de A et B suivantes :

- **A = 6 et B = 15**

| | Inconnue |
|---|---|
| A < B | Inconnue (6, 9) * 15 Div 9 |
| A < B | Inconnue (6, 3) * 9 Div 3 |
| A > B | Inconnue (3, 3) * 6 Div 3 |
| A = B | 3 |

*Le résultat retourné par la fonction est égal à 3 \* 6 Div 3 \* 9 Div 3 \* 15 Div 9= 30*

- **Pour A = 8 et B = 3**

| | Inconnue |
|---|---|
| A > B | Inconnue (5, 3) * 8 Div 5 |
| A > B | Inconnue (2, 3)\*5 Div 2 |
| A < B | Inconnue (2, 1)\* 3 Div 1 |
| A > B | Inconnue (1, 1)\*2 Div 1 |
| A = B | 1 |

*Le résultat retourné par la fonction est égal à 1 \*2 Div 1\* 3 Div 1\* 5 Div 2\*8 Div 5=24*

**3-** Déduire le rôle de la fonction **Inconnue**.

*La fonction Inconnue retourne le PPCM de deux entiers A et B*

## Exercice 2 (4 points = 1 + 3)

**1-** Donner la décomposition en une somme de puissances de 2 distinctes pour les nombres 31 et 56.

- 31 = 2⁰ + 2¹ + 2² + 2³ + 2⁴
- 56 = 2³ + 2⁴ + 2⁵

**2-** Ecrire un algorithme d'un module qui permet d'afficher la décomposition d'un entier N, en une somme de puissances de 2 distinctes.

```
0)  DEF PROC Affiche_puissance (N : entier )
1)  P ← 0
    Ch ← ""
    Tantque (N> 0) Faire
        Si N mod 2=1
            Alors convch(P,PP)
            Ch ←Ch+"2^"+PP+"+"
        Fin si
        P ←P+1
        N ←N Div 2
    FinTanque
2)  Efface(Ch,long(Ch),1)
3)  Ecrire(Ch)
4)  Fin Affiche_puissance
```

## Exercice 3 (3,5 points = 1.25 + 2,25)

**1-** En utilisant la définition donnée ci-dessus, écrire un algorithme d'une fonction nommée **Combinaison** permettant de calculer Cₙᵖ.

**Algorithme de la fonction combinaison :**

```
0)  DEF FN Combinaison ( n, p : entier) : Entier long
1)  Si (p = 0) ou (n = p) Alors Combinaison ← 1
    Sinon Combinaison ← Combinaison(n-1,p) + Combinaison(n-1,p-1)
    FinSi
2)  Fin FN Combinaison
```

**2-** Utiliser la fonction **Combinaison** afin d'écrire un algorithme d'un module qui permet de déterminer une valeur approchée de S à **epsilon** près.

**Algorithme de la fonction Approchée_S :**

```
0)  DEF FN Approchée_S (epsilon : réel) : Réel
1)  S ← 1
    I ← 0
    puis ← 1
    Répéter
        I ← i+1
        S_pred ← S
        puis ← puis * 2
        S ← S + puis * 1/((2 * i+1) * FN combinaison(2*i,i))
    Jusqu'à ABS (S_pred-S) ≤ epsilon
2)  Approchée_S ← S
3)  Fin Approchée_S
```

## Problème (10 points)

**1- Analyse du programme principal :**

```
Résultat = fc
fc = Associer(fc,"c:\fcode.txt")
        Proc Former_fcode(fc,fint,N)
fint = Associer(fint,"c:\fint.txt")
        Proc Former_finter(fint,M,N)
(M,N) = Proc Remplissage(M,N)
```

**T.D.N.T.**

| Type |
|---|
| Tab = Tableau de 20 x 20 de caractères |

**T.D.O.G**

| Objet | Type |
|---|---|
| fc | Fichier texte |
| fint | Fichier texte |
| M | Tab |
| N | Entier |
| Remplissage | Procédure |
| Former_finter | Procédure |
| Former_fcode | Procédure |

**2- Analyse des modules :**

**Analyse de la procédure Remplissage :**

```
DEF PROC Remplissage(Var M : Tab ; Var N :Entier)
Résultat = M,N
M = [ N= donnée ]
        Pour i de 1 à N faire
            Pour j de 1 à N faire
                M[i,j] ← CHR(Aléatoire(26) +65)
            FinPour
        FinPour
Fin Remplissage
```

**Analyse de la procédure Former_finter :**

```
DEF PROC Former_finter(Var fint : text, M : Tab, N : Entier)
Résultat = fint
fint = [i ← 1, j ← N]
        Répéter
            Ch ←""
            Pour k de i à j Faire
                Ch ← Ch + M[i,k]
            FinPour
            Pour K de i+1 à j Faire
                Ch ← Ch + M[k,j]
            FinPour
            Pour k de j-1 à i Pas -1 Faire
                Ch ← Ch + M[j,k]
            Fin Pour
            Pour k de j-1 à i+1 Pas -1 Faire
                Ch ← Ch + M[k,i]
            FinPour
            Ecrire_nl(Finter, Ch)
            i ← i+1
            j ← j-1
        Jusqu'à i>j
Fin Former_finter
```

**T.D.O.L**

| Objet | Type |
|---|---|
| i | Entier |
| J | Entier |
| k | Entier |
| Ch | Chaîne |

**Analyse de la procédure Former_fcode :**

```
DEF PROC Former_fcode(Var fcode , finter : text)
Résultat = fcode
fcode = [Ouvrir(fcode),Ouvrir(finter), Ecrire_nl(fcode,FN Conv_base(n,2))]
        Tantque Non(FinFichier(finter)) faire
            Lire_nl(finter,ch1)
            Ch2 ← ""
            Pour i de 1 à Long(ch1) faire
                ch2 ← ch2 + FN Conv_base(Ord(ch1[i]),16) + "#"
            FinPour
            Ecrire_nl(fcode,ch2)
        FinTantque
    Fermer(fcode), fermer(finter)
Fin Former_fcode
```

**T.D.O.L**

| Objet | Type |
|---|---|
| Conv_base | fonction |
| i | Entier |
| ch1 | Chaîne |
| ch2 | Chaîne |

**Analyse de la fonction Conv_base :**

```
DEF FN Conv_base(N,B: Entier) : Chaîne
Résultat = Conv_base ←Ch
Ch = [Ch ← ""]
    Répéter
        R ← N Mod B
        Si R ≥ 10 Alors Ch_R ← Chr(55+R)
        Sinon Convch (R, Ch_R)
        FinSi
        Ch ← Ch_R + Ch
        N ← N Div B
    Jusqu'à N = 0
Fin Conv_base
```

**T.D.O.L**

| Objet | Type |
|---|---|
| Ch, Ch_R | Chaîne |
| R | Entier |
