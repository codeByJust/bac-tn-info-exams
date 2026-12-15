---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2018
session: Principale
coefficient: 2.25
duree: 3h
pages: 5
---

# Exercice 1 : (3 points)

Dans un contexte informatique et pour chacune des propositions citées ci-dessous, mettre dans chaque case, la lettre **V** si la proposition est correcte ou la lettre **F** dans le cas contraire.

**1.** L'opération de décalage est utilisée dans :

- [ ] le tri rapide
- [ ] le tri insertion
- [ ] le tri Shell

**2.** Le tri insertion est un cas particulier :

- [ ] du tri sélection
- [ ] du tri à bulle
- [ ] du tri Shell

**3.** Le pas du tri Shell noté **P** est déterminé en utilisant la suite :

- [ ] P₀=0, Pₙ=3+Pₙ₋₁
- [ ] P₀=1, Pₙ=2\*Pₙ₋₁
- [ ] P₀=1, Pₙ=3\*Pₙ₋₁+1

**4.** La fonction **Verif** permet de vérifier si les **N** entiers d'un tableau **T** sont triés en ordre croissant :

**Cas 1 :**

```
0) Def FN Verif (T:Tab ;
       N:entier) : Booléen
1) Si (N=1) Alors Verif←Vrai
   Sinon
       Si (T[N]<T[N-1]) Alors
           Verif←Faux
       Sinon
           Verif←Fn Verif(T,N-1)
       Fin Si
2) Fin Verif
```

**Cas 2 :**

```
0) Def  FN Verif  (T:Tab ;
       N:entier) : Booléen
1) Si (N=1) Alors
       Verif←Vrai
   Sinon
       Verif←(T[N]≥T[N-1])
           ET Fn Verif(T,N-1)
   Fin Si
2) Fin Verif
```

**Cas 3 :**

```
0) Def FN Verif (T:Tab ;
       N:entier) : Booléen
1) Si (N=1) Alors Verif←Faux
   Sinon
       Si (T[N]<T[N-1]) Alors
           Verif←Vrai
       Sinon
           Verif←Fn Verif(T,N-1)
       Fin Si
2) Fin Verif
```

# Exercice 2 : (3 points)

La suite de **Fibonacci** peut être définie comme suit :

$$F \begin{cases} F_0 = 1 \\ F_1 = 1 \\ \text{Pour tout n pair, } F_n = (F_{p-1})^2 + (F_p)^2 \quad \text{avec n = 2*p} \\ \text{Pour tout n impair, } F_n = (2*F_{p+1} - F_p)*F_p \quad \text{avec n = 2 * p + 1} \end{cases}$$

**a)** Ecrire un algorithme d'une fonction récursive nommée **Fibo** qui permet de calculer le terme **Fₙ** de la suite de **Fibonacci**, en utilisant la suite **F** décrite précédemment.

**b)** La formule **S = Fₙ₊₂ − 1** permet de calculer la somme **S** des **n+1** premiers termes de la suite de **Fibonacci** (de **F₀** à **Fₙ**).

En utilisant cette formule et la fonction **Fibo**, écrire un algorithme d'une fonction nommée **Fibo_Som** qui permet de calculer la somme **S**.

# Exercice 3 : (4 points)

Soit l'algorithme de la fonction **Inconnue** suivant :

```
0) DEF FN Inconnue (E, k : entier) : booléen
1) SI (E < 2) OU (E mod k = 0) Alors Inconnue ← Faux
   Sinon Si k > Racine_carrée(E) Alors  Inconnue ← Vrai
   Sinon  Inconnue ← FN Inconnue (E, k+1)
   FinSi
2) Fin Inconnue
```

**1.** Déterminer la valeur retournée par la fonction **Inconnue** pour chacun des quatre appels suivants :

- Inconnue (5,2)
- Inconnue (6,2)
- Inconnue (7,2)
- Inconnue (9,2)

**2.** Déduire le rôle de cette fonction.

**3.** Ecrire un algorithme d'une fonction **Calcul (epsilon)** permettant de retourner une valeur approchée de **π** à epsilon près, en utilisant la formule de **Zéta Riemann** suivante :

$$\frac{\pi^2}{6} = \frac{2^2}{(2^2-1)} \cdot \frac{3^2}{(3^2-1)} \cdot \frac{5^2}{(5^2-1)} \cdot \frac{7^2}{(7^2-1)} \cdot \frac{11^2}{(11^2-1)} \cdot \frac{13^2}{(13^2-1)} \cdot \cdots \cdot \frac{P^2}{(P^2-1)}$$

Avec **P** un entier tel que **Inconnue (P, 2) = Vrai**

# Problème : (10 points)

On se propose de simuler la multiplication de deux entiers naturels **A** et **B** (avec **A et B** dans **[10, 10000]**), en utilisant la méthode du mathématicien **Ibn Al Banna** comme suit :

**a)** Former deux chaînes **CA** et **CB** contenant respectivement, les chiffres de l'entier **A** et les chiffres de l'entier **B**.

**b)** Ajuster la longueur des deux chaînes **CA** et **CB** en complétant par des zéros à gauche, si nécessaire, l'une des deux chaînes pour qu'elles soient de même longueur. **CA** et **CB** seront formées chacune de **n** chiffres et auront la forme suivante :

- **CA = "Aₙ ... A₄A₃A₂A₁"**
- **CB = "Bₙ ... B₄B₃B₂B₁"**

**c)** Générer une matrice carrée **M** de taille **nxn**, tel que :

**M[i,j] = le produit du ième chiffre de la chaîne CA par le jème chiffre de la chaîne CB**

**d)** La matrice **M** est supposée formée par **2xn** diagonales en plaçant le chiffre des dizaines dans la moitié supérieure de chaque case et le chiffre des unités dans la moitié inférieure de la même case, comme le montre la figure ci-après pour le cas où **n=3**.

Remplir chacune des cases d'un tableau **R** de taille **2xn** par la somme des chiffres d'une diagonale de la matrice **M** en commençant par la diagonale du coin inférieur droit jusqu'à celle du coin supérieur gauche.

> [Figure : matrice M (3x3) dont chaque case est divisée en deux moitiés — chiffre des dizaines (d) en haut et chiffre des unités (u) en bas — avec 6 diagonales ascendantes annotées de droite à gauche : 1ère, 2ème, 3ème diagonale à droite, 4ème, 5ème, 6ème diagonale à gauche ; le contenu du tableau R est présenté comme un quadrilatère divisé par les diagonales avec les cases S6, S5, S4, S3, S2, S1.]

Avec :

- **d** et **u** sont respectivement, le chiffre des dizaines et le chiffre des unités de chaque élément de la matrice.
- **Sᵢ** est la somme des chiffres de la diagonale n° **i**.

**e)** En commençant par la dernière case du tableau **R** et pour chaque élément **R[i]** supérieur ou égal à **10**, mettre à jour son contenu comme suit :

$$\begin{cases} R[i-1] = R[i-1] + R[i] \ Div \ 10 \\ R[i] = R[i] \ Mod \ 10 \end{cases}$$

**f)** Le résultat du produit des deux entiers **A** et **B** est obtenu en concaténant de gauche à droite les éléments du tableau **R** obtenus dans l'étape précédente.

**Exemple :** Pour **A = 7842** et **B = 35**.

**a)** Les deux chaînes **CA** et **CB** seront respectivement **"7842"** et **"35"**.

**b)** Après ajustement des longueurs des deux chaînes, on aura : **CA="7842"**, **CB="0035"** et **n = 4**.

**c)** La matrice carrée **M** sera :

> [Figure : matrice M (4x4) avec commentaires — le produit du 1er chiffre de CA (7) par le 1er chiffre de CB (0) est 0 ; le produit du 2ème chiffre de CA (8) par le 3ème chiffre de CB (3) est 24 ; le produit du 3ème chiffre de CA (4) par le 4ème chiffre de CB (5) est 20 ; contenu : ligne 1 : 0,0,21,35 ; ligne 2 : 0,0,24,40 ; ligne 3 : 0,0,12,20 ; ligne 4 : 0,0,6,10.]

**d)** Génération du tableau **R** :

En supposant que la matrice **M** est formée par **2xn** diagonales, son contenu sera représenté comme suit :

> [Figure : la même matrice M (4x4) avec les diagonales ascendantes barrées — contenu : ligne 1 : 0|0, 0|0, 2|1, 3|5 ; ligne 2 : 0|0, 0|0, 2|4, 4|0 ; ligne 3 : 0|0, 0|0, 1|2, 2|0 ; ligne 4 : 0|0, 0|0, 0|6, 1|0.]

Le contenu du tableau **R** est :

| 0 | 0 | 2 | 6 | 14 | 4 | 7 | 0 |
|---|---|---|---|---|---|---|---|

En effet, les sommes sont :

- S1 = 0
- S2 = 0+1+6 = 7
- S3 = 0+2+2+0+0 = 4
- S4 = 5+4+4+1+0+0+0 = 14
- S5 = 3+1+2+0+0+0+0 = 6
- S6 = 2+0+0+0+0 = 2
- S7 = 0+0+0 = 0
- S8 = 0

**e)** La mise à jour du tableau **R** donne :

| 0 | 0 | 2 | 7 | 4 | 4 | 7 | 0 |
|---|---|---|---|---|---|---|---|

**f)** La concaténation des éléments du tableau **R** donne le résultat : **00274470**

Ci après, on propose l'algorithme **Diag** d'un module permettant de remplir le tableau **R** par les sommes des diagonales de la matrice **M** et de le mettre à jour comme décrit précédemment dans les deux étapes **d)** et **e)** :

```
0)  Def Proc Diag (M: Matrice; N: Octet; Var R: Tab)
1)  Pour k de 2*N à N (Pas = -1) Faire
        i←N, j←k-i, R[k]←M[i,j] mod 10
        Tantque (j < N) Faire
            j←j+1
            R[k] ← R[k]+M[i,j] div 10 + M[i-1,j] mod 10
            i←i-1
        Fin Tantque
    Fin Pour
    Pour k de N à 1 (Pas = -1) Faire
        R[k]←M[k,1] div 10, i←k, j←1
        Tantque (i > 1) Faire
            i←i-1
            R[k]← R[k]+M[i,j] mod 10 + M[i,j+1] div 10
            j←j+1
        Fin Tantque
    Fin Pour
2)  Proc MiseAjour (R, N)
3)  Fin Diag
```

**Travail demandé :**

1. Proposer les déclarations des nouveaux types **Matrice** et **Tab** utilisés dans l'algorithme du module **Diag**.
2. Développer un algorithme pour la procédure **MiseAjour (R,N)** qui permet de mettre à jour le tableau **R** comme expliqué précédemment.
3. Analyser le problème en le décomposant en modules et en utilisant le module **Diag**.

   **NB :** Prévoir la saisie des entiers **A** et **B** (avec **A et B dans [10, 10000]**) et l'affichage du résultat.

4. Ecrire les algorithmes des modules envisagés.
