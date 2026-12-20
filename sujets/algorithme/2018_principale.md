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

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Algorithmique et programmation**

**Session principale (2018)**

**Correction**

**N.B. :**

- On n'acceptera pas toute solution sous forme d'analyse ou de traduction Pascal si on demande un algorithme.
- – **0.25** par erreur
- – **0.25** de la note attribuée à tous les TDO si la colonne Rôle est omise ou erronée.

## Exercice 1 (3 points = 0.25 * 12)

**1.** L'opération de décalage est utilisée dans :

- **F** le tri rapide
- **V** le tri insertion
- **V** le tri Shell

**2.** Le tri insertion est un cas particulier :

- **F** du tri sélection
- **F** du tri à bulle
- **V** du tri Shell

**3.** Le pas du tri Shell noté **P** est déterminé en utilisant la suite :

- **F** P₀=0, Pₙ=3+Pₙ₋₁
- **F** P₀=1, Pₙ=2\*Pₙ₋₁
- **V** P₀=1, Pₙ=3\*Pₙ₋₁+1

**4.** La fonction **Verif** permet de vérifier si les **N** entiers d'un tableau **T** sont triés en ordre croissant :

- **Cas 1 : V**
- **Cas 2 : V**
- **Cas 3 : F**

## Ex n°2 (3 points)

**a- L'algorithme de la fonction Fibo :**

```
0)  Def Fn Fibo(K:Entier) : Entier
1)  Si K<2 Alors Fibo ← 1
    Sinon Si k mod 2 = 0 Alors
              Fibo ← Carré(Fibo(K div 2 - 1)) + Carré(Fibo(K div 2))
          Sinon Fibo ← (2*Fibo(K div 2 + 1) - Fibo(K div 2)) * Fibo(K div 2)
    Fin Si
2)  Fin Fibo
```

**b- L'algorithme du module Fibo_Som :**

```
0)  Def Fn Fibo_Som(n:Entier) : Entier
1)  Fibo_Som ← Fn Fibo(n+2) - 1
2)  Fin Fibo_Som
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| Fibo | Fonction | Calculer un terme de la suite de Fibonacci |

## Exercice 3 (4 points)

**1.**
Inconnue(5,2) = **Vrai**
Inconnue(6,2) = **Faux**
Inconnue(7,2) = **Vrai**
Inconnue(9,2) = **Faux**

**2.** La fonction Inconnue retourne la valeur **Vrai** si l'entier **E** (avec **E > 2**) est **premier**, ou la valeur **Faux** dans le cas contraire.

**3. L'algorithme de la fonction Calcul :**

```
0)  Def Fn Calcul(Epsilon:Réel) : Réel
1)  R←4/3, i←1
    Répéter
        i←i+2
        Si Fn Inconnue(i,2) Alors Ar←R
            R←R*Carré(i)/(Carré(i)-1)
        Fin Si
    Jusqu'à (Abs(RacineCarré(6*R) - RacineCarré(6*Ar))<Epsilon)
2)  Calcul←RacineCarré(6*R)
3)  Fin Calcul
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| i | Entier | Compteur |
| R | Réel | Calculer π²/6 |
| Ar | Réel | Sauvegarder l'ancienne valeur de π²/6 |
| Inconnue | Fonction | Vérifier si i est premier |

## Problème (10 points)

**1) Le tableau de déclarations des nouveaux types :**

| Type |
|---|
| Matrice = Tableau de 5 x 5 Octets |
| Tab = Tableau de 10 Octets |

**2) L'algorithme de la procédure MiseAjour :**

```
0.  Def Proc MiseAjour(Var R:Tab; N: Octet)
1.  Pour i de 2*N à 2 (pas = -1) Faire
        Si R[i] > 9 Alors R[i-1]←R[i-1] + R[i] Div 10
                         R[i] ← R[i] mod 10
        Fin Si
    Fin Pour
2.  Fin MiseAjour
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| I | Entier | Compteur |

**3) Analyse du programme principal :**

```
❼ Résultat = Ecrire( A, " * ", B, " = ", P)
❶ A = Proc Saisie(A)
❷ B = Proc Saisie(B)
❻ P←Fn Result(R, 2*Long(CA))
❺ R= Proc Diag(M, Long(CA), R)
❹ M = Remplir(M,CA,CB)
❸ (CA,CB) = [Convch(A, CA), Convch(B, CB) ]
        Tantque (Long(CA) ≠ long(CB)) Faire
            Si Long(CA)< long(CB) Alors CA ← "0" + CA
                Sinon CB ← "0" + CB
        Fin Si
    Fin Tantque
```

**Le tableau de déclarations des objets globaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| A | Entier | Contenir l'entier A |
| B | Entier | Contenir l'entier B |
| CA | Chaîne[5] | Une chaîne contenant les chiffres de l'entier A |
| CB | Chaîne[5] | Une chaîne contenant les chiffres de l'entier B |
| P | Chaîne[10] | Contenir l'équivalent du produit de A par B |
| M | Matrice | Contenir les résultats des produits des chiffres de A et de B |
| R | Tab | Contenir les sommes des chiffres des diagonales |
| Saisie | Procédure | Saisir un entier |
| Result | Fonction | Concaténer les chiffres du tableau R |
| Diag | Procédure | Remplir et mettre à jour le tableau R à partir des diagonales |
| Remplir | Procédure | Remplir M par les résultats des produits des chiffres de A et de B |

**4) Les algorithmes des modules envisagés :**

**a) L'algorithme de la procédure Saisie :**

```
0)  Def Proc Saisie( Var K:Entier)
1)  Répéter
        Ecrire("Saisir un entier ")
        Lire(K)
    Jusqu'à (K≥10) et (K≤10000)
2)  Fin Saisie
```

**b) L'algorithme de la procédure Remplir :**

```
0)  Def Proc Remplir(Var M:Matrice ; Cha,Chb:Chaîne)
1)  Pour i de 1 à Long(Cha) Faire
        Pour j de 1 à Long(Chb) Faire
            M[i,j] ← (Ord(Cha[i]) - 48)*(Ord(Chb[j]) - 48)
        Fin Pour
    Fin Pour
2)  Fin Remplir
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| i | Octet | Compteur |
| j | Octet | Compteur |

**c) L'algorithme de la fonction Result**

```
0)  Def Fn Result (R:Tab ; K:Octet) : Chaîne
1)  Res← ""
    Pour i de K à 1 Faire
        Res← Chr(R[i] + 48) + Res
    Fin Pour
2)  Result←Res
3)  Fin Résultat
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| i | Octet | Compteur |
| Res | Chaîne | Former le résultat du produit de A et B |

## Barème

**Exercice 1 : (3 points = 12 \* 0.25)**

On accepte les réponses V, F, Vrai, Faux

**1.** F-V-V **2.** F-F-V **3.** F-F-V **4.** V-V-F

**Exercice n°2 : (3 points)**

**a) Fonction récursive Fibo (2.25 points)**

| Tâches | Points |
|---|---|
| Entête (Paramètres + type de la fonction) | 0.5 (=0.25+0.25) |
| Condition + traitement d'arrêt | 0.25+0.25 |
| Test si n est pair | 0.25 |
| Appel récursif cas où n est pair | 0.5 |
| Appel récursif cas où n est impair | 0.5 |

**b) Fonction Fibo_som (0.75 points)**

| Tâches | Points |
|---|---|
| Entête (Paramètres + type de la fonction) | 0.25 |
| Appel de la fonction fibo et affectation | 0.25 |
| TDO | 0.25 |

**Exercice n°3 : (4 points)**

**1.** Inconnue(5,2)=Vrai Inconnue(6,2)=Faux Inconnue(7,2)=Vrai Inconnue(9,2)=Faux

**(1 point = 4 \*0.25)**

**2.** Vérifier si un entier E est premier : **(0.5 point= 0.25+0.25)**

**3.** Calcul approché de π : Fonction calcul (epsilon) : **(2.5 points)**

| Tâches | Points |
|---|---|
| Entête | 0.25 |
| Initialisations | 0.25 |
| Boucle + condition d'arrêt | 0.5=0.25+0.25 |
| Test premier avec la fonction Inconnue | 0.25 |
| Calcul du nouveau terme + affectation | 0.5=0.25+0.25 |
| Incrémentation du compteur | 0.25 |
| Affectation du résultat au nom de la fonction | 0.25 |
| TDO | 0.25 |

**Problème : (10 points)**

**1.** TDNT Matrice et Tab: **(0.5 point = 0.25+0.25)**

**2.** Algorithme PROC MiseAjour (R,N) : **(1.50 point)**

| Tâches | Points |
|---|---|
| Entête | 0.25 |
| Boucle | 0.25 |
| Test | 0.25 |
| Affectations de mise à jour | 0.5 |
| TDO | 0.25 |

**3. Analyse du Problème : (2 points)**

| Tâches | Points |
|---|---|
| ➢ Modularité | 0.5 |
| ➢ Cohérence (appels + conformité des paramètres) | 1 = 0.5+0.5 |
| ➢ TDOG | 0.5 |

**4. Algorithmes des modules envisagés : (6 points)**

| Tâches | Points |
|---|---|
| ➢ TDOL | 1 |
| ➢ Saisie de A et de B : | **1 =** |
| - Lecture | 0.5 = 0.25 \* 2 |
| - Contrainte | 0.5 = 0.25 \* 2 |
| ➢ **Conversion** de A et B en chaînes et **ajustement** des longueurs | **1.25 =** |
| - Conversion de A et B en chaînes | 0.5 = 0.25 \* 2 |
| - Ajustement des longueurs (boucle + test + affectations) | 1 = 0.25 +0.25+0.25 |
| ➢ Remplissage de la matrice (Boucles + affectation) | 1 = 0.5 \* 2 |
| ➢ **Appel** du module Diag et **détermination** du produit à partir de R | **1.25 =** |
| - Appel du module Diag | 0.25 |
| - Détermination du produit | |
| ▪ Initialisation | 0.25 |
| ▪ Boucle | 0.5 |
| ▪ Affectation | 0.25 |
| ➢ Affichage du produit | 0.5 |
