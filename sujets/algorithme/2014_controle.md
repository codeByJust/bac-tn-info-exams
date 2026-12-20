---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2014
session: Contrôle
coefficient: 2.25
duree: 3h
pages: 3
---

# Exercice 1 : (2 points)

Soit le tableau de déclaration suivant :

| Objet | Type/Nature |
|---|---|
| F1 | Fichier d'entiers |
| F2 | Texte |
| x | Entier |

Dans le tableau ci-dessous, valider chacune des instructions suivantes, en complétant la deuxième colonne par **Valide** ou **Invalide** tout en justifiant la réponse, dans la troisième colonne, dans le cas où l'instruction est invalide.

| Instructions | Valide / Invalide | Justifications |
|---|---|---|
| Lire (F1) | | |
| Ecrire_nl (F2,x) | | |
| Pointer (F1,x) | | |
| x ← Taille_fichier (F2) | | |

# Exercice 2 : (3,5 points)

Une chaîne de caractères est dite palindrome si et seulement si on peut la lire de la même façon de droite à gauche comme de gauche à droite. Exemples : **RADAR**, **KAYAK**.

**Travail demandé :**

Ecrire un algorithme d'un module permettant de vérifier si une chaîne de caractères **CH**, est transformable en une chaîne palindrome ou non. Dans l'affirmative, afficher une transformation de **CH** en une chaîne palindrome sinon afficher le message *"transformation impossible"*.

*N.B : On suppose que la chaîne CH est déjà saisie et formée uniquement de lettres majuscules.*

**Exemples :**

- pour la chaîne **"ZIAZA"**, le module affichera la chaîne **"AZIZA"** ou la chaîne **"ZAIAZ"**.
- pour la chaîne **"TOUTE"**, le module affichera **"transformation impossible"**.

# Exercice 3 : (3,5 points)

Afin de calculer le coût de la réalisation d'un lac artificiel, un paysagiste a besoin de déterminer sa surface, qui est représentée par l'aire **S** délimitée par les courbes de deux fonctions **f** et **g** qui se croisent en deux points **A** et **B**, ayant respectivement les abscisses **-1** et **2/3**, comme le montre la figure (**Fig. 1**) ci-dessous.
Les deux fonctions **f** et **g** sont définies par :

- f(x) = x² + 2x + 1
- g(x) = -5 x² + 5

> [Figure-1 : repère orthonormé montrant la parabole Cf en pointillés (f(x) = x² + 2x + 1) tournée vers le haut et la parabole Cg en trait plein (g(x) = -5x² + 5) tournée vers le bas ; la zone entre les deux courbes, de A(-1) à B(2/3), est grisée ; points A et B marqués aux intersections]

**Fig. 1**

**Travail demandé :**

Ecrire un algorithme d'un module permettant de déterminer une valeur approchée de l'aire **S** délimitée par les deux courbes des deux fonctions **f** et **g** définies dans l'intervalle **[A, B]**.

# Problème : (11 points)

Une image représentée en niveaux de gris, est formée par des pixels codés chacun sur huit (8) bits et ayant chacun une valeur comprise entre 0 (noir) et 255 (blanc).
Le filtre médian est une technique de filtrage utilisée dans les traitements d'images bitmap.

**Exemple :**

> [Figure-2 : deux images en niveaux de gris d'une rose côte à côte : à gauche "Image à filtrer" contenant du bruit (points blancs et noirs parasites), à droite "Image filtrée" nette]

L'algorithme du filtre médian consiste à remplacer chaque valeur du pixel de l'image à filtrer par la valeur médiane des pixels voisins. Il s'agit d'un voisinage carré autour du pixel considéré.
Un voisinage est donc assimilable à une matrice carrée de taille impaire, exemple : voisinage 3x3, 5x5, 7x7, etc. (voir l'exemple ci-après)
*N.B. : Lorsqu'un pixel est proche du bord de l'image, certains pixels de son voisinage n'existent pas.*

En disposant d'un fichier **"ImageInit.txt"** contenant les codes binaires correspondants aux pixels d'une image à filtrer, on se propose d'écrire un programme permettant de remplir une matrice **MF**, par les valeurs, en décimal, des pixels de l'image filtrée par le principe du filtre médian (voisinage 3x3).
Sachant que :

**1.** Le fichier **"ImageInit.txt"** est constitué comme suit :

- la première ligne, contient la définition de l'image sous la forme **HxL** où **H** est le nombre de pixels en hauteur et **L** le nombre de pixels en largeur.
  Exemple : **"200x180"**
- chacune des **HxL** lignes suivantes, contient une succession de huit (8) bits représentant le code binaire d'un pixel de l'image.

**2.** L'image filtrée sera obtenue en procédant comme suit :

- remplir à partir du fichier **"ImageInit.txt"**, une matrice **M** de **H** lignes et **L** colonnes par les conversions en décimal des blocs de huit (8) bits représentant chacun le code d'un pixel.
- appliquer un filtre médian sur chaque élément **M[i,j]** de la matrice **M** afin de former une deuxième matrice **MF** et ce de la manière suivante :

  - placer les valeurs de la matrice **M** formant le voisinage 3x3 de **M[i,j]**, dans un tableau **T** (y compris le pixel lui-même).

    *N.B. : les éléments du voisinage qui sont en dehors de la matrice M, auront la valeur zéro dans le tableau T.*

  - trier par ordre croissant les éléments du tableau **T**.
  - placer la valeur située au milieu du tableau **T** trié (valeur médiane), dans la case **MF[i,j]** de la matrice **MF**.

**Exemple :**

**M**

| M | 1 | 2 | 3 | 4 | 5 | 6 | ... |
|---|---|---|---|---|---|---|---|
| **1** | 7 | 10 | 12 | 7 | 9 | 9 | ... |
| **2** | 12 | 8 | 7 | 11 | 9 | 10 | ... |
| **3** | 9 | 9 | 10 | 8 | 7 | 12 | ... |
| **4** | 10 | 9 | 9 | 6 | 10 | 9 | ... |
| **5** | 12 | 12 | 12 | 10 | 7 | 7 | ... |

**MF**

| MF | 1 | 2 | 3 | 4 | 5 | 6 | ... |
|---|---|---|---|---|---|---|---|
| **1** | ... | ... | ... | ... | ... | ... | ... |
| **2** | **8** | | | | | | |
| **3** | | | | | **9** | | |
| **4** | | | | | | | |
| **5** | | | | | | | |

**Pour le pixel M[2,1] :**

- Placement des valeurs du voisinage 3x3 y compris le pixel à traiter :

| T | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | 0 | 7 | 10 | 0 | 12 | 8 | 0 | 9 | 9 |

- Tri du tableau T pour déterminer la valeur médiane :

| T | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | 0 | 0 | 0 | 7 | **8** | 9 | 9 | 10 | 12 |

- Placement de la valeur médiane dans **MF[2,1]**

**Pour le pixel M[3,5] :**

- Placement des valeurs du voisinage 3x3 y compris le pixel à traiter :

| T | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | 11 | 9 | 10 | 8 | 7 | 12 | 6 | 10 | 9 |

- Tri du tableau T pour déterminer la valeur médiane :

| T | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | 6 | 7 | 8 | 9 | **9** | 10 | 10 | 11 | 12 |

- Placement de la valeur médiane dans **MF[3,5]**

**Travail demandé :**

**1)** Analyser ce problème en le décomposant en modules.
**2)** Analyser chacun des modules envisagés.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Corrigé de l'épreuve d'Algorithme et de Programmation - SI**

## Exercice 1 : (2 points)

| Instructions | Valide / Invalide | Justifications |
|---|---|---|
| Lire (F1) | *Invalide* | *La procédure **Lire** doit être appelée avec au moins deux paramètres, lorsqu'il s'agit d'une lecture à partir d'un fichier.* |
| Ecrire_nl (F2, x) | *Valide* | |
| Pointer (F1, x) | *Valide* | |
| x ← Taille_fichier (F2) | *Invalide* | *La fonction **Taille_fichier** n'est pas applicable sur un fichier texte.* |

## Exercice N°2 : (3,5 points)

```
0)  DEF PROC Transf_pal (ch:chaîne)
1)      ch1 ← ""
        Répéter
            c←ch[1]
            Efface (ch, 1, 1)
            p ← pos (c, ch)
            si p>0 Alors
                        Efface(ch,p,1)
                        ch1← c + ch1+c
                    sinon si long(ch1) mod 2 = 0 Alors
                        insère(c,ch1,long(ch1) div 2+1)
                    sinon
                        ch1 ←"Transformation impossible"
                        ch←""
            Fin Si
        Jusqu'à (Long (ch)=0)
2)  Ecrire (ch1)
3)  Fin Transf_pal
```

## Exercice 3 (3,5 points)

```
0)  DEF FN Valeur_approchee (n : entier) : Réel
1)  Somme ← 0
    h ← ((2/3-(-1))/n  ;  x ← -1+h/2
    Pour i de 1 à n Faire
        Somme ← Somme + h * Abs((g(x) - f(x))
        x ← x+h
    FinPour
2)  Valeur_approchee ← Somme
3)  Fin Valeur_approchee
```

```
0)  DEF FN g (x : réel) : réel
1)  g ← -5*x*x +5
2)  Fin g
```

```
0)  DEF FN f (x:réel) : réel
1)  f ← x*x+2*x+1
2)  Fin f
```

## Problème : (11 pts)

**Analyse du programme principal :**

```
Nom : Filtre_Image
Résultat = MF
MF= PROC Remplir_MF (MF, M, L, h)
(M,L,h) = PROC Remplir_M(MI,Fl,L, h)
FI = [Associer (FI, "C:\ImageInit.txt")]
Fin Filtre_Image
```

**T.D.N.T.**

| Type |
|---|
| Image = Tableau [1..200,1..200] de Octet |

**T.D.O.G.**

| Objet | Type/Nature |
|---|---|
| FI | Fichier texte |
| M, MF | Image |
| L,h | Octet |
| Remplir_MF | Procédure |
| Remplir_M | Procédure |

**Analyse de la procédure Remplir_MF**

```
DEF PROC Remplir_MF (Var MF: image ; MI: image; L, h:octet )
Résultat = MF
MF = Pour i de 1 à L Faire
        Pour j de 1 à h Faire
            k←0
            Pour cl de i-1 à i+1 faire
                Pour cc de j-1 à j+1 faire
                    k ←k+1
                    Si (cl>L) OU (cl<1) OU (cc>h) OU (cc<1)
                        Alors  T[k] ←0
                        Sinon   T[k] ←MI[cl, cc]
                    FinSi
                FinPour
            FinPour
            PROC Tri(T)
            MF[i,j] ←T[5]
        FinPour
    FinPour
Fin Remplir_MF
```

**T.D.N.T.**

| Type |
|---|
| Tab = Tableau [1..10] de Octet |

**T.D.O.L**

| Objet | Type/Nature |
|---|---|
| i, j, k, cl, cc | Octet |
| T | Tab |
| Tri | Procédure |

**Analyse de la procédure Tri**

```
DEF PROC Tri (Var T :Tab )
Résultat = T
T =[] Pour i de 1 à 8 Faire
        min←i
        Pour j de i+1 à 9 faire
            Si T[j] < T[min] alors min←j
        FinSi
        Si min<>i Alors
            aux←T[i]
            T[i] ←T[min]
            T[min] ←aux
        FinSi
    FinPour
FinPour

Fin Tri
```

**T.D.O.L**

| Objet | Type/Nature |
|---|---|
| i, j, aux, min | Octet |

**Analyse de la procédure Remplir_M**

```
DEF PROC Remplir_M (Var MI : image ; Var FI : texte ; Var L, h :Octet )
Résultat = MI, L, h
(MI, L, h) =  [ Ouvrir(FI),
        Lire_nl (FI, ch),
        p←Pos("x", ch),
        Ch1 ←sous_chaine(ch,1, p-1), valeur(ch1, h, e),
        Ch1 ← sous_chaine (ch, p+1, Long(ch)-p), valeur(ch1, L, e) ]

    Pour i de 1 à h Faire
        Pour j de 1 à L Faire
            Lire_nl (FI, ch)
            MI[i,j] ←FN Convert_Dec(ch)
        Fin pour
    Fin Pour
    Fermer(FI)
Fin RemplirMI
```

**T.D.O.L**

| Objet | Type/Nature |
|---|---|
| i,j,p,e,k | byte |
| ch,ch1 | Chaîne |
| Convert_Dec | Fonction |

**Analyse de la fonction Conver_Dec :**

```
DEF FN Convert_Dec(ch :Chaîne) : Octet
Resultat = Convert_Dec ← d
    d = [d←0] Pour i de 1 à 8 Faire
                valeur (ch[i], bit, e)
                d←d*2+bit
            FinPour
Fin Convert_Dec
```

**T.D.O.L**

| Objet | Type/Nature |
|---|---|
| d, bit, i, e | Octet |
