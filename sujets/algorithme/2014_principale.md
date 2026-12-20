---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2014
session: Principale
coefficient: 2.25
duree: 3h
pages: 4
---

# Exercice 1 : (2,25 points)

Soient les algorithmes et les tableaux des déclarations suivants :

```
0) Début Jeux
1) g1.balle ← vrai, g2.balle ← faux, g3.balle ← faux
2) N ← aléatoire(10) + 1
3) Pour i de 1 à N Faire
      Proc jeu1(g1, g2)
      Proc jeu2(g2, g3)
      Proc jeu1(g3, g1)
   Fin Pour
4) Si (g1.balle)
      Alors Ecrire ("Balle sous gobele 1")
   Sinon Si (g2.balle)
      Alors Ecrire ("Balle sous gobele 2")
   Sinon Ecrire ("Balle sous gobele 3")
   FinSi
5) Fin jeux
```

```
0) DEF PROC jeu1 (Var x, y : Gobelet)
1) b ← x.balle
   x.balle ← y.balle
   y.balle ← b
2) Fin jeu1
```

```
0) DEF PROC jeu2 (x, y : Gobelet)
1) b ← x.balle
   x.balle ← y.balle
   y.balle ← b
2) Fin jeu2
```

**T.D.N.T**

| Type |
|---|
| Gobelet = enregistrement<br>balle : booléen<br>couleur : chaîne [10]<br>Fin |

**T.D.O.G.**

| Objet | Type/Nature |
|---|---|
| g1, g2, g3 | Gobelet |
| n, i | Entier |
| jeu1, jeu2 | procedure |

**T.D.O.L. (jeu1)**

| Objet | Type/Nature |
|---|---|
| b | booléen |

**T.D.O.L. (jeu2)**

| Objet | Type/Nature |
|---|---|
| b | booléen |

**Travail demandé :**

Valider chacune des propositions suivantes en mettant dans la case correspondante la lettre **V** si elle est correcte ou la lettre **F** si elle est fausse.

**1-** Après exécution du programme **Jeux** ci-dessus pour **N=1**, le message affiché sera :

- [ ] "Balle sous gobele 1"
- [ ] "Balle sous gobele 2"
- [ ] "Balle sous gobele 3"

**2-** Soit **f** un fichier de booléens.

**a-** Pour remplir un champ de la variable **g3**, on peut utiliser l'instruction :

- [ ] Lire (g3.balle)
- [ ] Lire (g3.couleur)
- [ ] Lire (f, g3.balle)

**b-** Pour afficher le contenu de la variable **g1**, on peut utiliser l'instruction :

- [ ] Ecrire (g1)
- [ ] Ecrire (g1.balle, g1.couleur)
- [ ] Ecrire (f, g1.balle)

# Exercice 2 : (2,75 points)

Soit la suite **U** définie par :

$$U \begin{cases} U_0 \text{ est un entier positif pris au hasard (avec } 3 \leq U_0 < 40), \\ U_n = U_{n-1} \text{ Div } 2, \text{ si } U_{n-1} \text{ est pair, sinon } U_n = 3 * U_{n-1} + 1 \text{ (pour } n > 0). \end{cases}$$

Cette suite aboutit au cycle redondant formé par les trois termes **4, 2** et **1** à partir d'un certain rang.

**Exemple :**

Pour **U₀ = 3**

$$U_1=10 \quad U_2=5 \quad U_3=16 \quad U_4=8 \quad \boxed{U_5=4 \quad U_6=2 \quad U_7=1} \quad U_8=4 \quad U_9=2 \quad U_{10}=1 \quad U_{11}=4 \quad U_{12}=2 \quad U_{13}=1 \quad \cdots$$

Donc, la suite **U** entre dans le cycle redondant **4, 2** et **1** à partir du **6ᵉᵐᵉ** terme (rang = 6).

**Travail demandé :**

Ecrire un algorithme d'un module récursif, permettant de déterminer le rang à partir duquel la suite **U** aboutit au cycle redondant **4, 2** et **1**.

# Exercice 3 : (4 points)

On se propose de calculer le **Plus Grand Commun Diviseur (PGCD)** de **N** entiers positifs, déjà stockés dans la **1ᵉʳᵉ** ligne d'une matrice carrée **M**. Pour ce faire :

- remplir les cases des **(N-1)** autres lignes, de sorte que la valeur d'une case **M[L,C]** est égale au PGCD des contenus de **M[L-1,C]** et **M[L-1,C+1]**.
- la case **M[N , 1]** contiendra le PGCD des **N** entiers.

**Exemple :** pour **N = 4** :

```
1 | 60 | 48 | 16 | 34 | ←── La 1ère ligne déjà remplie
2 | 12 | 16 |  2 |    | ←── PGCD (16, 34)
3 |  4 |  2 |    |    |
4 |  2 |    |    |    | ←── PGCD (60, 48, 16, 34)
```

**Travail demandé :**

Ecrire un algorithme d'un module permettant de calculer le PGCD de **N** entiers positifs en utilisant le procédé décrit ci-dessus.

# Problème : (11 points)

Une molécule est un regroupement d'au moins deux atomes qui sont unis par des liens chimiques et elle est représentée par une formule chimique. Exemple : **H₂O**.

Une formule chimique est une succession de symboles d'atomes, suivi chacun par un entier représentant le nombre d'apparitions (**nbr**) de l'atome dans la molécule.

Chaque atome est symbolisé par la première lettre de son nom en majuscule, suivie éventuellement d'une deuxième lettre en minuscule pour distinguer des atomes ayant des initiales identiques. Ainsi, le **Fluor (F)** se distingue du **Fer (Fe)**, du **Fermium (Fm)** et du **Francium (Fr)**.

Le calcul de la masse molaire moléculaire d'une molécule, notée **M(Molécule)**, sera comme suit :

- pour chaque atome de la molécule, calculer le produit (**nbr x A(atome)**) où **A(atome)** est un réel représentant la masse atomique de l'atome,
- calculer la somme des produits obtenus.

*Exemple :*

*Pour la molécule dichromate de potassium (**K₂Cr₂O₇**) qui est constituée de 2 atomes de potassium (**K**), 2 atomes de chrome (**Cr**) et 7 atomes d'oxygène (**O**), sa masse molaire moléculaire **M(K₂Cr₂O₇)** est égale à 2\*A(K) + 2\*A(Cr) + 7\*A(O).*

*Puisque A(K) = 39,1 g/mol, A(Cr) = 52 g/mol et A(O) = 16 g/mol, alors M(K₂Cr₂O₇) sera égale à 2 \* 39,1 + 2\*52 + 7 \* 16 = 294,2 g/mol*

En disposant d'un fichier texte **"Molecules.txt"** dont chaque ligne contient le **nom** d'une molécule suivi de sa *formule chimique*, séparés par le caractère astérisque **"*"**, écrire un programme permettant de :

- remplir un fichier **"Atomes.dat"** par les données relatives à **N** atomes (**N ≤ 50**), où chacun est représenté par son **symbole** et sa **masse atomique**,
- stocker dans un fichier **"Resultats.dat"** le **nom** et la **masse molaire moléculaire** de chaque molécule figurant dans le fichier **"Molecules.txt"**.

**Travail demandé :**

**1-** Analyser le problème en le décomposant en modules.
**2-** Analyser chacun des modules envisagés.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Corrigé de l'épreuve d'Algorithme et de Programmation - SI**

## Exercice 1 : (2,25 pts = 0.25 x 9)

Valider chacune des propositions suivantes en mettant dans la case correspondante la lettre **V** si elle est correcte ou la lettre **F** sinon.

**1-** Après exécution du programme **Jeux** ci-dessus pour N=1, le message affiché sera :

- **F** "Balle sous gobelet 1"
- **V** "Balle sous gobelet 2"
- **F** "Balle sous gobelet 3"

**2-** Soit f un fichier de booléens.

**a-** Pour remplir un champ de la variable **g3**, on peut utiliser l'instruction :

- **F** Lire (g3.balle)
- **V** Lire (g3.couleur)
- **V** Lire (f, g3.balle)

**b-** Pour afficher le contenu de la variable **g1**, on peut utiliser l'instruction :

- **F** Ecrire (g1)
- **V** Ecrire (g1.balle, g1.couleur)
- **F** Ecrire (f, g1.balle)

## Exercice 2 : (2,75 points)

```
0)  DEF FN Rech_cycle (h, rang : entier ) : entier
1)  Si (h = 4) Alors Rech_cycle ← rang
    Sinon Si (h mod 2 = 0) Alors
        Rech_cycle ← FN Rech_cycle(h div 2, rang+1)
    Sinon Rech_cycle ← FN Rech_cycle(3*h+1, rang+1)
    FinSi
2)  Fin FN Rech_cycle
```

## Exercice 3 : (4 points)

```
0)  DEF FN calcul_pgcd (M : Mat ; N : entier): entier
1)  Pour i de 2 à N faire
        Pour j de 1 à N-i+1 faire
            M[i, j] ←FN pgcd (M[i-1, j], M[i-1, j+1])
        Fin Pour
    Fin Pour
2)  calcul_pgcd ←  M[N, 1]
3)  Fin calcul_pgcd
```

```
0)  DEF FN pgcd (a, b: entier) : entier
1)  Si (a = b) alors pgcd ← a
        Sinon si (a > b) alors pgcd ←  FN pgcd (a-b, b)
            Sinon pgcd ←FN pgcd (a, b-a)
    FinSi
2)  Fin pgcd
```

## Problème : (11 points)

**Analyse du programme principal :**

```
Nom : Calcul_M_Molaire
Résultat = fr
fr = [Assigner(fr, "C:\Resultats.dat")] PROC Stocker (fa, fr, fm)
fa = [Assigner(fa , "C:\Atomes.dat") ] PROC Remplir (fa)
fm= [Assigner( fm , "C:\Molecules.txt")]
Fin Calcul_M_Molaire
```

**T.D.N.T**

| Types |
|---|
| Atome_mol = Enregistrement<br>Nom : Chaîne<br>Masse : réel<br>Fin Atome_mol |
| Masse_atome_mol = Fichier d'Atome_mol |

**T.D.O.G.**

| Objet | Type/Nature |
|---|---|
| fa,fr | Masse_atome_mol |
| fm | Text |
| Stocker | Procédure |
| Remplir | Procédure |

**Analyse de la procédure Stocker :**

```
DEF PROC Stocker (var fma, R: Masse_atome_mol; var f:texte)
Resultat =R
R= [Ouvrir (fma), Ouvrir (f), Recréer (R)]
Tant que non(fin_fichier (f)) faire
    Lire_nl(f , ch)
    mm.nom←  Sous chaine(ch,1,pos("*",ch)-1)
    Efface (ch,1,pos("*",ch))
    mm.masse ←FN Calcul( ch , fma )
    Ecrire(R,mm)
FinTantque
Fermer(f)
Fermer(R)
Fermer(fma)
Fin Stocker
```

**T.D.O.L.**

| Objet | Type/Nature |
|---|---|
| Ch | Chaîne |
| mm | Atome_mol |
| Calcul | Fonction |

**Analyse de la fonction Calcul :**

```
Def Fn Calcul (ch : chaîne ; var fa : masse_atome_mol) : Réel
Resultat = Calcul ←  M
M = [M←0] Répéter
    Atome ←ch[1]
    Efface(ch,1,1)
    Si(ch[1] dans ["a".."z"]) ET (ch<>"") Alors
        atome←atome + ch[1]
        Efface(ch,1,1)
    Fin Si
    [nb ←  0] Tant que (ch[1] dans ["0".."9"]) et (ch<>"") Faire
            Valeur (ch[1], x, e)
            nb←  nb*10 + x
            Efface (ch,1,1)
    Fin tant que
    Si (nb=0) Alors
        nb←  1
    Fin.Si
    m ←m + nb * FN masse_at(fa,atome)
Jusqu'à (ch = "")
Fin Calcul
```

**T.D.O.L.**

| Objet | Type/Nature |
|---|---|
| m | Réel |
| nb ,x, e | Entier |
| atome | Chaîne[2] |
| masse_at | Fonction |

**Analyse de la fonction masse_at :**

```
DEF FN masse_at (var f : Masse_atome_mol ; nomAt : Chaîne) : réel
Résultat = masse_at ←  M
M = [Ouvrir(f) , Trouve ←  faux ]
Tant que (NON (Fin_fichier(f) ) ) et ( NON (Trouve)) Faire
    Lire (f, At)
    Si (At.nom = nomAt) Alors
        Trouve ←  vrai
        M ←At.masse
    FinSi
FinTantque
Fermer (f)
Fin masse_at
```

**TDOL**

| Objet | Type/Nature |
|---|---|
| M | Réel |
| Trouve | Booléen |
| At | Atome_mol |

**Analyse de la procédure Remplir :**

```
DEF PROC Remplir (var fma: Masse_atome_mol)
Resultat =fma
fma= [Recréer (fma)]
Pour i de 1 à N faire
    Avec atome faire
        Répéter
            nom = Donnée ("Nom atome : ")
        Jusqu'à ((Long(nom) =1) ET (nom[1] dans ["A".."Z"])) ou
            ((Long (nom)=2) ET (nom[1] DANS ["A".."Z"]) ET(nom[2] DANS ["a".."z"]))
        Répéter
            Masse = donnée ("Masse atome : ")
        Jusqu'à (Masse >0)
    Fin Avec
    Ecrire (fma,atome)
Fin pour
Fermer(fma)
N = Répéter
        N=donnée ("Nombre d'atomes : ")
    Jusqu'à N dans [1..50]
Fin Remplir
```

**T.D.O.L.**

| Objet | Type/Nature |
|---|---|
| N | Octet |
| atome | Atome_mol |
