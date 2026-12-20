---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2017
session: Principale
coefficient: 2.25
duree: 3h
pages: 4
---

# Exercice 1 : (2,25 Points)

Soit l'algorithme ci-dessous de la fonction **Rectangle** permettant de calculer, en utilisant la méthode des rectangles, l'aire résultante de la courbe de la fonction $f(x) = \dfrac{6}{1+x}$ sur un intervalle **[a,b]** subdivisé en **n** rectangles.

```
0)  DEF FN Rectangle (a, b : Réel ; n : Entier) : Réel
1)  h ← (b - a)/n
    S ← 0
    x ← a
    Pour i de 1 à n Faire
        S ← S + 6/(1+x)
        x ← x + h
    Fin Pour
2)  Rectangle ← S * h
3)  FIN Rectangle
```

**Travail demandé :**

Pour chacune des questions suivantes, valider chaque proposition par **V** si la réponse est correcte ou par **F** dans le cas contraire.

**1)** La fonction **Rectangle** permet de calculer l'aire résultante de la courbe de la fonction **f** sur un intervalle **[a,b]** selon la méthode des :

- [ ] rectangles à gauche
- [ ] rectangles du point milieu
- [ ] rectangles à droite

**2)** Pour les valeurs **a = 1**, **b = 5** et **n = 4**, le résultat retourné par la fonction **Rectangle** est :

- [ ] 5.5
- [ ] 7.7
- [ ] 10.12

**3)** Pour appliquer la méthode des trapèzes au lieu de la méthode des rectangles, on remplace l'instruction de calcul de la somme **S** par :

- [ ] S ← S + (6/(1+x) + 6/(1+x+h))/2
- [ ] S ← S + 6/(1+x+h)/ 2
- [ ] S ← S + (6/(1+x) - 6/(1+x+h))/2

# Exercice 2 : (2,75 points)

Soit **x** un réel de l'intervalle **]0, 1[**.

En binaire, **x** s'écrit sur **n** chiffres après la virgule comme suit : **0.c₁c₂c₃c₄c₅...cₙ₋₁cₙ** avec **cᵢ** un chiffre binaire (**0** ou **1**).

Pour déterminer les chiffres **cᵢ** après la virgule de l'équivalent binaire du réel **x**, on suit le procédé suivant :

1. calculer **c₁** en multipliant **x** par 2,
   - si **2 \* x < 1**, alors **c₁** est égal à **zéro** et on remplace **x** par **2 \* x**
   - si **2 \* x ≥ 1**, alors **c₁** est égal à **1** et on remplace **x** par **2 \* x − 1**
2. répéter **n** fois l'étape 1 jusqu'à calculer **cₙ**.

**Exemple 1 :**

Pour **x = 0.825** et **n = 5**, l'équivalent binaire de **x** est 0.c₁c₂c₃c₄c₅ et se calcule comme suit :

- 2 \* 0.825 = 1.65 d'où c₁ = 1 et on remplace x par 0.65 (1.65 – 1)
- 2 \* 0.65 = 1.3 d'où c₂ = 1 et on remplace x par 0.3 (1.3 – 1)
- 2 \* 0.3 = 0.6 d'où c₃ = 0 et on remplace x par 0.6 (2\*0.3)
- 2 \* 0.6 = 1.2 d'où c₄ = 1 et on remplace x par 0.2 (1.2 – 1)
- 2 \* 0.2 = 0.4 d'où c₅ = 0

D'où l'équivalent binaire à **5** chiffres après la virgule de **0.825** est **0.11010**

**Exemple 2 :**

Pour **x = 0.625** et **n = 4**, l'équivalent binaire de **x** est 0.c₁c₂c₃c₄ et se calcule comme suit :

- 2 \* 0.625 = 1.25 d'où c₁ = 1 et on remplace x par 0.25 (1.25 -1)
- 2 \* 0. 25 = 0.5 d'où c₂ = 0 et on remplace x par 0.5 (0.25\*2)
- 2 \* 0.5 = 1.0 d'où c₃ = 1 et on remplace x par 0 (1.0 - 1)
- 2 \* 0 = 0 d'où c₄ = 0

D'où l'équivalent binaire à **4** chiffres après la virgule de **0.625** est **0.1010**

**Travail demandé :**

Ecrire un algorithme d'une fonction qui retourne la représentation binaire, sur **n** chiffres après la virgule, d'un réel **x** de l'intervalle **]0, 1[**.

**NB :**

- **x** et **n** sont passés en paramètres et ils sont déjà saisis dans le module appelant.
- Chaque algorithme proposé doit être accompagné d'un tableau de déclaration des objets ayant la forme suivante :

  | Objet | Type / Nature | Rôle |
  |---|---|---|
  | | | |

# Exercice 3 : (5 points)

Pour **A** et **B** deux entiers strictement positifs, on définit la relation suivante :

**Si (A! \* B! mod (A+B) = A) OU (A! \* B! mod (A+B) = B)**

**alors (A+B) est un nombre premier**

*(Avec A! et B! sont respectivement la factorielle de A et celle de B)*

**Exemples :**

| A | B | A+B | A! | B! | A! \* B! | A! \* B! mod (A+B) | A+B |
|---|---|---|---|---|---|---|---|
| 2 | 3 | 5 | 2 | 6 | 12 | 12 mod 5 = 2 (= A) | 2+3 = 5 est premier |
| 7 | 4 | 11 | 5040 | 24 | 120960 | 120960 mod 11 = 4 (= B) | 7+4 = 11 est premier |
| 5 | 2 | 7 | 120 | 2 | 240 | 240 mod 7 = 2 (= B) | 5+2 = 7 est premier |

**Travail demandé :**

En disposant d'un fichier texte nommé **"Source.txt"** contenant dans chaque ligne un couple de deux valeurs séparées par un espace représentant respectivement les valeurs de deux entiers **A** et **B**, écrire un algorithme d'un module, qui à partir du fichier **"Source.txt"**, permet :

1. de générer un nouveau fichier texte **"Resultat.txt"** contenant dans chaque ligne, les valeurs du couple **A** et **B**, vérifiant la relation définie précédemment, sous la forme d'un nombre complexe comme suit : **"A+i\*B"**
2. d'afficher le contenu du fichier **"Resultat.txt"**

**Exemple :**

Pour le contenu du fichier **"Source.txt"** suivant :

```
2 3
4 5
7 4
6 3
5 2
```

Le fichier **"Resultat.txt"** aura le contenu suivant :

```
2+i*3
7+i*4
5+i*2
```

# Problème : (10 points)

On se propose de réaliser un moteur de recherche local permettant de trouver, sur un ordinateur, tous les fichiers textes contenant un ensemble de mots saisis par l'utilisateur.

Pour cela, on dispose d'un fichier texte nommé **"Chemin.txt"** situé sur la racine du disque **C** et contenant les chemins d'accès des fichiers textes du disque local de l'ordinateur à raison d'un chemin par ligne, sachant que :

- un chemin d'accès est composé d'au maximum **80 caractères**
- le nombre maximum de fichiers texte est égal à **100**

Le procédé de recherche consiste à :

- saisir dans un tableau **TM** les **N** mots (**0 < N < 11**) à rechercher. Un mot est formé uniquement par des lettres,
- remplir une matrice **M** par le nombre de lignes, contenant le mot à rechercher, dans chaque fichier tels que :

  **M[i,j] = nombre de lignes du fichier G contenant le mot à rechercher TM[j]**

  Où **G** représente le fichier dont son chemin est indiqué dans la ligne numéro **i** du fichier **"Chemin.txt"**

- afficher tous les mots à rechercher suivis par les chemins des fichiers qui les contiennent s'ils existent séparés par un espace.

**Exemple :**

Pour :

- le fichier **"Chemin.txt"** suivant :

  ```
  C:\bac2017\matieres.txt
  C:\bac2017\programs.txt
  C:\divers\textes\web.txt
  C:\revision.txt
  C:\Application\Exercice.txt
  ```

- **N = 4** et le tableau **TM** suivant :

  | Informatique | Algorithme | Html | Php |
  |---|---|---|---|
  | **1** | **2** | **3** | **4** |

Si la recherche des nombres d'occurrences des mots clés donne la matrice **M** suivante :

| | | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| | **1** | 0 | **1** | 0 | 0 |
| | **2** | **1** | 0 | 0 | 0 |
| | **3** | 0 | 0 | 0 | **4** |
| | **4** | 0 | 0 | 0 | 0 |
| | **5** | 0 | 0 | 0 | **10** |

Alors le programme affichera :

```
Informatique :  C:\bac2017\Programs.txt
Algorithme :    C:\bac2017\Matieres.txt
Html :
Php:            C:\divers\textes\Web.txt    C:\Application\Exercice.txt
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

**Session principale Baccalauréat 2017**

## Exercice N°1 : (2.25 points = 9\*0.25)

Pour chacune des questions suivantes, valider chaque proposition par **V** si la réponse est correcte ou par **F** dans le cas contraire.

**1)** La fonction **Rectangle** permet de calculer la valeur de l'aire par la fonction f selon la méthode de :

- **V** rectangles à gauche
- **F** rectangles du point milieu
- **F** rectangles à droite

**2)** Pour les valeurs **a = 1**, **b = 5** et **n = 4**, le résultat retourné par la fonction **Rectangle** est :

- **F** 5.5
- **V** 7.7
- **F** 10.12

**3)** Pour appliquer la méthode de trapèzes au lieu de la méthode de rectangles, on remplace l'instruction de calcul de la somme **S** par :

- **V** S ← S + (6/(1+x) + 6/(1+x+h))/2
- **F** S ← S + 6/(1+x+h)/ 2
- **F** S ← S + (6/(1+x) - 6/(1+x+h))/2

## Exercice N°2 : (2.75 points)

```
0)  Def Fn Nom (x : Réel ; n : octet) : chaîne
1)  R←"0."
    Pour i de 1 à n Faire
        x← 2 * x
        Si x < 1 Alors R ← R + "0"
            Sinon R ← R + "1"
                x ← x – 1
        Fin Si
    Fin Pour
2)  Nom ← R
3)  Fin Nom
```

**Tableau des déclarations des objets locaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| R | Chaîne de caractères | Contenir l'équivalent binaire du réel x |
| i | Octet | Compteur |

## Exercice N°3 : (5 points)

```
0)  DEF PROC Exercice3 (Var FSource, FResult:Text)
1)  Associer (FSource, "C:\Source.txt"), Associer (FResult, "C:\Result.txt"), Ouvrir (FSource),
    Recréer (FResult)
    Tant que Non (Fin_Fichier (FSource)) Faire
                        Lire_nl (FSource, A, B)
                        Si (FN Fact(A) * FN Fact(B) mod (A+B) dans [A, B])
                        Alors Écrire_nl (FResult, A, "+i*", B)
                              Écrire (A, "+i*", B)
                        Fin Si
    Fin Tant que
2)  Fermer (FSource), Fermer (FResult)
3)  Fin Exercice3
```

| Objet | Type / Nature | Rôle |
|---|---|---|
| A | Entier | La première valeur |
| B | Entier | La deuxième valeur |
| Fact | Fonction | Calcul de la factorielle d'un entier |

```
0)  DEF FN Fact (N:Entier) : EntierLong
1)  F ← 1
    Pour i de 1 à N Faire
        F ← F * i
    Fin Pour
2)  Fact ← F
3)  Fin Fact
```

| Objet | Type / Nature | Rôle |
|---|---|---|
| i | Entier | Compteur |
| F | EntierLong | Sauvegarde la factorielle |

## Problème : (10 points)

**Analyse du programme principal :**

```
Résultat = Proc Afficher (M, TM, N, nl, F)
N, TM = Proc Remplir (TM, N)
M, nl, F = Associer (F,"Chemin.txt"),
        Proc FormerMatrice(M, TM, N, nl, F)
```

**Tableau de déclaration des nouveaux types**

| Type |
|---|
| Mot = tableau de 10 Chaînes de caractères |
| Matrice = tableau de 100 x 10 Octets |

**Tableau de déclaration des objets globaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| TM | Mot | Contenir les mots à chercher |
| M | Matrice | Contenir la fréquence de chaque mot |
| F | Texte | Fichier contenant des chemins de fichiers textes |
| N | Octet | Nombre de mots du tableau TM |
| nl | Octet | Nombre de lignes du fichier F |
| FormerMatrice | Procédure | Remplir la matrice M |
| Afficher | Procédure | Afficher les mots suivis par les chemins qui les contiennent |
| Remplir | Procédure | Saisir N et remplir le tableau TM par N mots |

**Algorithme de la Procédure Afficher :**

```
❶ Def Proc Afficher (M : Matrice ; TM : Mot ; N, nl : Octet ; Var F : Texte)
❶ Pour j de 1 à N Faire
        Ecrire (TM[j]," : ")
        Ouvrir(F)
        Pour i de 1 à nl Faire
            Lire_nl(F, ch)
            Si M[i,j] > 0 Alors écrire(ch, " ")
            Fin Si
        Fin Pour
    Fin Pour
❷ Fin Affichage
```

**Tableau de déclaration des objets locaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| i, j | Octet | Compteur |
| ch | Chaîne de caractères | Contenu de la ligne i du fichier F |

**Algorithme de la procédure Remplir :**

```
❶ Def Proc Remplir (Var TM : Mot ; Var N : Octet)
❶ Répéter
        Ecrire ("Donner le nombre de mots à chercher : ")
        Lire(N)
    Jusqu'à N dans [1.. 10]
❷Pour i de 1 à N Faire
        Répéter
            Ecrire ("Donner le mot n° ",i," : ")
            Lire(TM[i])
        Jusqu'à (Long(TM[i])>0) et (Fn Alpha(TM[i])=vrai)
    Fin Pour
❸Fin Remplir
```

**Tableau de déclaration des objets locaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| i | Octet | Compteur |
| Alpha | Fonction | Vérifier qu'une chaîne est formée uniquement par des lettres |

**Algorithme de la fonction Alpha :**

```
❶ Def FN Alpha (ch : Chaîne) : booléen
❶ i←0
    Répéter
        i←i+1
    Jusqu'à (NON (Majus (ch[i]) Dans ["A".."Z"])) ou (i=Long (ch))
❷ Alpha←Majus (ch[i]) Dans ["A".."Z"]
❸ Fin Alpha
```

**Tableau de déclaration des objets locaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| i | Octet | Compteur |

**Algorithme de la procédure FormerMatrice**

```
❶ Def Proc FormerMatrice (Var M : Matrice ; TM : Mot ; N : Octet ; Var nl : Octet ; Var F :Texte)
❶ Ouvrir(F), nl← 0
    Tant que Non (Fin_Fichier(F)) Faire
        Lire_nl (F, Ch)
        Associer (G, Ch)
        nl← nl+1
        Pour c de 1 à N Faire
            Ouvrir(G)
            nb ← 0
            Tant que Non (Fin_Fichier(G)) Faire
                Lire_nl (G, Lig)
                Si Pos (TM[c], lig) > 0 Alors nb←nb+1
                Fin Si
            Fin Tant que
            M[nl, c] ← nb
        Fin Pour
        Fermer(G)
    Fin Tant que
    Fermer(F)
❷Fin FormerMatrice
```

**Tableau de déclaration des objets locaux**

| Objet | Type / Nature | Rôle |
|---|---|---|
| c | Octet | Compteur de colonne |
| Ch | Chaîne de caractères | Stocker un chemin d'un fichier |
| G | Texte | Fichier texte correspondant au chemin Ch |
| Lig | Chaîne de caractères | Le contenu d'une ligne du fichier F |
| nb | Octet | Le nombre de ligne du fichier G contenant le mot n° C du tableau TM |
