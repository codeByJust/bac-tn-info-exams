---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2009
session: Controle
coefficient: 2.25
duree: 3h
pages: 2
---

# Exercice 1 : (4 points)

Soient T un vecteur de n entiers, m un autre entier et f une fonction définie de la façon suivante :

```
1  f(m, n, T) = VRAI si (T[n] = m)
2             = f(m, n-1, T) sinon    pour tout n ≠ 0
3  f(m, 0, T) = FAUX
```

**Questions :**

1. Donner la trace d'exécution de la fonction f pour les cas suivants :

[Figure-1 : Tableau T de 4 entiers, indices 1 à 4 : 5, 7, 6, 3 ; avec m = 6 et n = 4.]

   - T : 5, 7, 6, 3 ; m = 6 et n = 4

[Figure-2 : Tableau T de 4 entiers, indices 1 à 4 : 5, 7, 6, 3 ; avec m = 1 et n = 4.]

   - T : 5, 7, 6, 3 ; m = 1 et n = 4

2. En déduire le rôle de la fonction f.
3. Ecrire un algorithme récursif de la fonction f.
4. Donner sous forme d'un algorithme la version itérative de la fonction f.

# Exercice 2 : (4 points)

On veut réaliser une pièce métallique ayant la forme de la figure ci-contre, composée d'un rectangle et de deux triangles équilatéraux (x et y sont exprimés en mètres).

[Figure-3 : Figure géométrique : un rectangle de longueur y flanqué de deux triangles équilatéraux de côté x (un à gauche, un à droite), formant une pièce métallique symétrique.]

En déterminant le périmètre P de la pièce en fonction de x et y et en choisissant P = 2m, nous aurons y = 1 - 2*x ce qui donne 0 < x < ½.

On peut conclure donc que l'aire S de la pièce est égale à S = ((√3 - 4) / 2)*x² + x.

**Question :**

On se propose de calculer une valeur approchée de x pour laquelle S est maximal.
Analyser et déduire l'algorithme d'un module qui permet de déterminer une valeur approchée de x à 10⁻² prés.

# Problème : (12 points)

Le but du problème est de déterminer une valeur approchée de l'intégrale I = ∫(de 1 à 2) e^(-x²) dx

On se propose d'utiliser deux méthodes et d'en dégager la différence entre les deux valeurs approchées trouvées.

On choisit dans les deux cas, un entier n tel que 100 < n < 1000. n sera le nombre de subdivisions qu'on va utiliser dans les deux méthodes.

**1) Méthode des trapèzes.**

On utilise la méthode des trapèzes pour déterminer une première valeur approchée I₁ de I.

**2) Méthode d'une subdivision aléatoire.**

On remplit un tableau V par n-1 réels distincts générés au hasard de l'intervalle [1, 2]. On utilisera la fonction prédéfinie RANDOM qui génère au hasard un réel entre 0 et 1 au sens strict. Ensuite, on trie le tableau V par ordre croissant en utilisant le tri par insertion. On aura formé ainsi une suite (xᵢ)₀ ≤ i ≤ n où x₀ = 1, xᵢ = V[i] et xₙ = 2.

On définit les sommes S₁ et S₂ par :

```
1  S₁ = Σ (i=0 à n-1) (x(i+1) − x(i)).f(x(i))  ;  S₂ = Σ (i=0 à n-1) (x(i+1) − x(i)).f(x(i+1))  avec f(x) = e^(−x²)
```

Une valeur approchée de I = ∫(de 1 à 2) e^(-x²) dx est :

```
1  I₂ = (S₁ + S₂) / 2
```

On se propose d'écrire un programme qui calcule ∫(de 1 à 2) e^(-x²) dx par les deux méthodes et affiche les deux valeurs approchées ainsi que la valeur absolue de leur différence.

**Questions :**

1. Analyser le problème en le décomposant en modules et déduire l'algorithme du programme principal qui permet de réaliser le traitement décrit précédemment.
2. Analyser chacun des modules envisagés précédemment et en déduire les algorithmes correspondants.
---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Correction Algorithmique et programmation**
**Session de contrôle 2009**

**Exercice 1 :**

***NB: On acceptera toute proposition équivalente.***

1. La trace d'exécution de la fonction f pour les cas suivants :

   ➢ T : `5 7 6 3` ; m = 6 et n = 4

   f(6,4,T) =f(6,3,T)=vrai

   ➢ T : `5 7 6 3` ; m =1 et n = 4

   f(1,4,T) =f(1,3,T)= f(1,2,T)= f(1,1,T)= f(1,0,T)= faux

   > Barème (encadré) : 1,5 pts = 2 x 0,75 ; 0,5 pour la trace ; 0,25 pour le Résultat

2. La fonction f permet de vérifier l'existence d'un entier m dans un tableau T de n entiers

3. Forme récursive de la fonction f **(1 pt)**

```
0) DEF FN f(m,n : entier ; T : vect) : booléen      0,25
1) Si n = 0 Alors
      f ← faux                                      0,25
   Sinon Si T[n]=m alors f ← vrai                    0,25
   Sinon f ← f(m,n-1,T)                              0,25
   FinSi
2) Fin f
```

4. Forme itérative de la fonction f **(1 pt)**

```
0) DEF FN f(m,n : entier ; T : vect) : booléen      0,25
1) f ← faux ; i← n+1
   Répéter
      [ i ← i- 1] Si T[i] = m Alors                  0,25
                     f ← vrai
                  FinSi
   Jusqu'à (f = vrai) ou (i=1)                       0,25
2) Fin f
```

**Exercice 2 :**

1) Analyse du module de calcul de la valeur de X: **( 2 pts)**

| LDE | Barème |
|---|---|
| DEF FN Piece: réel | 0,5 |
| Résultat = Piece ← X | 0,5 |
| X=[X←0, S2←0 ] | 0,25 |
| Répéter | |
| X←X+0,01 | 0,25 |
| S1←S2 | 0,25 |
| S2←(($\sqrt{3}$ -4)/2)\*X²+X | |
| Jusqu'à \|S2-S1\|<=0 | 0,25 |

NB: Il est possible de trouver une autre solution basée sur le calcul de la dérivée de S(x).
 *L'aire S de la pièce est égale à S = ($\sqrt{3}$ - 4) / 2)\*x² + x.*
 *L'aire S est maximale ⇒ la dérivée s'annule ⇒2\* ($\sqrt{3}$ - 4) / 2) \*x + 1 = 0*
 *⇒ x = -1/(2\* ($\sqrt{3}$ - 4) / 2))*

**Tableau de déclaration des objets globaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| x | réel | valeur du côté du triangle |

**Algorithme :**

```
0) DEF FN Piece :Réel
1) X←0, S2←0                                     2
2) Répéter
      X←X+0,01
      S1←S2
      S2←(($\sqrt{3}$ -4)/2)*X²+X
   Jusqu'à S2-S1<=0
3) Piece←X
4) Fin Piece
```

**Problème :**

**Analyse du programme principal**

Nom : calcul_integral

```
Résultat = écrire (''VI1 par la méthode des trapèzes : '',VI1,
                   ''VI2 par la méthode d'une subdivision aléatoire : '',VI2,
                   ''La valeur absolue de la différence est '', | VI1 – VI2 | )
VI1 ← FN TRAPEZES(n)
VI2← FN SUBDIVISIONS(n)
Répéter
   N= donnée(''introduire le nombre de subdivisions : '')
Jusqu'à n dans [101..999]
Fin calcul_integral
```

**Tableau de déclaration des objets globaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| VI1 | Réel | Valeur de l'intégral par la méthode des trapèzes |
| VI2 | Réel | Valeur de l'intégral par méthode d'une subdivision aléatoire |
| N | Entier | Nombre de subdivisions |
| TRAPEZES | Fonction | Fonction qui calcule selon la méthode des trapèzes, une valeur approchée de l'aire en question |
| SUBDIVISIONS | Fonction | Fonction qui calcule selon la méthode des subdivisions aléatoires, une valeur approchée de l'aire en question |

**Algorithme du programme principal**

```
0) Début calcul_integral
1) Répéter
      Ecrire(''introduire le nombre de subdivisions : '')
      Lire(n)
   Jusqu'à n dans [101..999]
2) VI1 ← FN TRAPEZES(n)
3) VI2← FN SUBDIVISIONS(n)
4) écrire (''VI1 par la méthode des trapèzes : '',VI1,''VI2 par méthode d'une subdivision aléatoire :
                                   '',VI2, ''La valeur absolue de la différence est '', | VI1 – VI2 | )
5) Fin calcul_integral
```

**Analyse de la fonction TRAPEZES**

```
DEF FN TRAPEZES (n : entier) : réel

Résultat = TRAPEZES ← VI
VI=[VI ← ((exp(-1) + exp(-4))/2)/n] Pour i de 1 à n-1 faire
                                     VI ← VI + (exp(-(1+i/n)²))/n
                                   FinPour
i = compteur
Fin TRAPEZES
```

**Tableau de déclaration des objets de la fonction TRAPEZES**

| Objet | Type/Nature | Rôle |
|---|---|---|
| VI | Réel | Valeur de l'intégral par la méthode des trapèzes |
| I | Entier | compteur |

**Algorithme de la fonction TRAPEZES**

```
0) DEF FN TRAPEZES (n : entier) : réel
1) VI ← ((exp(-1) + exp(-4))/2)/n
   Pour i de 1 à n-1 faire
      VI ← VI + (exp(-(1+i/n)²))/n
   FinPour
2) TRAPEZES ← VI
3) Fin TRAPEZES
```

**Analyse de la fonction SUBDIVISIONS**

```
DEF FN SUBDIVISIONS (n : entier) : réel
Résultat = SUBDIVISIONS ← VI
VI ← (S1+S2)/2
S1=[S1 ← 0] Pour i de 0 à n-1 faire
              S1 ← S1 + (V[i+1] –V[i]).exp(-(V[i])²)
            FinPour
S2=[S2 ← 0] Pour i de 0 à n-1 faire
              S2 ← S2 + (V[i+1] –V[i]).exp(-(V[i+1])²)
            FinPour
i = compteur
V = PROC REMPLISSAGE (n, V)
     PROC TRI (n, V)
Fin SUBDIVISIONS
```

**Commentaires**

- Détermination de la valeur de I2
- Détermination de la somme S1
- Détermination de la somme S2
- V est un tableau rempli aléatoirement puis trié par la méthode d'insertion.

**Tableau de déclaration des nouveaux types**

| Type |
|---|
| Vect = tableau de 999 réels |

**Tableau de déclaration des objets de la fonction SUBDIVISIONS**

| Objet | Type/Nature | Rôle |
|---|---|---|
| VI | Réel | Valeur de l'intégral par la méthode des subdivisions |
| S1 | Réel | Valeur de la somme S1 |
| S2 | Réel | Valeur de la somme S2 |
| i | Entier | Compteur |
| V | Vect | Tableau contenant les valeurs des xᵢ |
| Tri | Procédure | Une procédure qui permet de trier les éléments de V |
| Remplissage | Procédure | Une procédure qui permet de remplir le tableau V |

> [Figure-1 : page 5, la ligne « Tri » du tableau se poursuit par « par la méthode d'insertion » et la procédure Remplissage y figure aussi.]

**Algorithme de la fonction SUBDIVISIONS**

```
0) DEF FN SUBDIVISIONS (n:entier) : réel
1) PROC REMPLISSAGE(n,V)
2) PROC TRI(n,V)
3) S1 ← 0
   Pour i de 0 à n-1 faire
      S1 ← S1 + (V[i+1] –V[i]).exp(-(V[i])²)
   FinPour
4) S2 ← 0
   Pour i de 0 à n-1 faire
      S2 ← S2 + (V[i+1] –V[i]).exp(-(V[i+1])²)
   FinPour
5) VI ← (S1+S2)/2
6) SUBDIVISIONS ← VI
7) Fin SUBDIVISIONS
```

**Analyse de la procédure TRI**

```
DEF PROC TRI (n : entier ; Var T :Vect)

Résultat = T
T = [] Pour i de 1 à n faire
           Aux ←T[i]
           j←i
           Tant que (T[j-1] > aux) et (j>1) Faire
               T[j] ← T[j-1]
               j ← j-1
           Fin Tant que
           T[j] ← aux
       FinPour
i,j = compteurs
Fin TRI
```

**Commentaires**

- Application du tri par insertion sur un tableau T

**Tableau de déclaration des objets de la Procédure TRI**

| Objet | Type/Nature | Rôle |
|---|---|---|
| i | Entier | Compteur |
| j | Entier | Compteur |
| aux | Réel | Variable auxiliaire |

**Algorithme de la procédure TRI**

```
0) DEF PROC TRI (n : entier ; Var T :Vect)
1) Pour i de 1 à n faire
       Aux ←T[i]
       j←i
       Tant que (T[j-1] >aux) et (j>1) Faire
           T[j] ← T[j-1]
           j ← j-1
       Fin Tant que
       T[j] ← aux
   FinPour
2) Fin TRI
```

**Analyse de la procédure REMPLISSAGE**

```
DEF PROC REMPLISSAGE (n : entier ; Var T :Vect)
Résultat = T
T=[T[0] ← 1 ; T[n] ← 2]
Pour i de 1 à n-1 faire
    Répéter
        T[i] ← 1 + RANDOM
    Jusqu'à Vérif (i,T)
FinPour
i = compteur
Fin REMPLISSAGE
```

**Commentaires**

- Cette procédure permet de générer la suite (Xᵢ)₀<=i<=n où X₀ = 1, Xᵢ = V[i] et Xₙ = 2.
- Puisque la fonction RANDOM renvoie un réel compris entre 0 et 1 au sens strict, il faut prévoir de ranger dans T, les 2 valeurs (1 et 2) pour construire la suite Xᵢ
- La valeur obtenue au hasard (1+ random), ne sera considérée que si elle n'existe pas dans le tableau. (car selon l'énoncé, V contient n-1 réels distincts)

**Tableau de déclaration des objets de la Procédure REMPLISSAGE**

| Objet | Type/Nature | Rôle |
|---|---|---|
| i | Entier | Compteur |
| X | Réel | L'entier à déterminer au hasard |
| Vérif | Fonction | Fonction qui vérifie l'existence d'un élément dans les I premiers éléments de T |

**Algorithme de la procédure REMPLISSAGE**

```
0) DEF PROC REMPLISSAGE (n : entier ; Var T :Vect)
1) T[0] ← 1
   T[n]  ← 2
   Pour i de 1 à n-1 faire
       Répéter
           T[i] ← 1 + RANDOM
       Jusqu'à Vérif (i,T)
   FinPour
2)  Fin REMPLISSAGE
```

**Analyse de la fonction Vérif**

```
DEF FN VERIF ( j : entier ; T :Vect) : booléen
Résultat = Vérif ← V
V= [V ← Vrai, x ←T[j]] Répéter
                            Si x = T[j-1] alors V ← faux
                            Sinon j← j-1
                        FinSi
                      Jusqu'à (V=faux) ou (j=1)
Fin VERIF
```

**Commentaires**

- On aurait pu exploiter la fonction f de l'exercice 1
- Cette fonction vérifie que la valeur T[j] n'existe pas dans le tableau.

**Algorithme de la fonction Vérif**

```
0) DEF FN VERIF ( j : entier ; T :Vect) : booléen
1) V ← Vrai, x ←T[j]
   Répéter
       Si x = T[j-1] alors V ← faux
       Sinon j← j-1
       FinSi
   Jusqu'à (V=faux) ou (j=1)
2) Vérif ← V
3) Fin VERIF
```

**Barème du problème**

| | ANALYSES **( 8 pts)** | ALGO **(4 pts) / -0,25 par erreur** |
|---|---|---|
| PP | 1,5 pts = 0,5 cohérence + 1 modularité | 0,75 pt |
| Affichage de I₁, I₂ et \|I₁-I₂\| | 0,75 pts = 3 x 0,25 | 0,5 pt |
| Calcul de I₁ | 1 pt = 0,25 init + 0,25 boucle Pour + 0,25 VI ← Vi… + 0,25 Trapèzes ← VI | 0, 5 pt |
| Calcul de I₂ | 1,25 pt= 0,5 S₁+0,5 S₂+0,25 appels tri et remp | 0,5 pt |
| Tri de V | 1 pt = 0,25 boucle Pour + 0,25 init + 0,25 décalage +0,25 Insertion | 0,5 pt |
| Remplissage de V | 1pt = 0,5 remplissage + 0,5 Vérification | 1 pt = 0,5+0,5 |
| Saisie de N | 0,5pt=0,25 lecture+0,25 répéter et condition | 0,25 pt |
| Divers : - TDO - Paramètres et modes de passages | 0,5 pt 0,5 pt | |
