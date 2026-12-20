---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2016
session: Principale
coefficient: 2.25
duree: 3h
pages: 5
---

# Exercice 1: (3,25 points)

Soient les déclarations suivantes :

**Tableau de déclaration des nouveaux types**

```
Type
    Date = Enregistrement
               jour : 1..31
               mois : 1..12
               annee : 2003..2010
           fin Date
    Eleve = Enregistrement
               nom : chaîne[15]
               moyenne : réel
               dat_nais : Date
           fin Eleve
    Feleve = fichier d'Eleve
```

**Tableau de déclaration des objets**

| Objet | Type/Nature |
|---|---|
| F_El | Feleve |
| E | Eleve |

**Travail à faire :**

**1-** On se propose d'ajouter dans le fichier **F_El** la liste des élèves présentée dans le tableau ci-dessous.
Compléter la deuxième colonne du tableau par :

- **V** dans le cas où les données relatives à l'élève ne présentent aucune anomalie.
- **F** dans le cas contraire, tout en justifiant la réponse dans la troisième colonne.

| Elève | V/F | Justification |
|---|---|---|
| "Mohamed", 17, "12/11/2000" | | |
| "Kefi", 14.5, "15/02/2003" | | |
| "Ali", 16, "16/13/2009" | | |

**2-** Remplir le tableau suivant par les séquences d'instructions algorithmiques, permettant de réaliser les traitements indiqués dans la première colonne, sachant que le fichier **F_El** est initialement ouvert et son pointeur est positionné sur le premier enregistrement :

| Traitement | Séquences d'instructions |
|---|---|
| Afficher le premier enregistrement du fichier **F_El**. | |
| Ajouter l'élève ("Tounsi", 14.5, "15/02/2004") à la fin du fichier **F_El**. | |
| Ajouter un point (1) à la moyenne du deuxième élève du fichier **F_El**. | |

# Exercice 2 : (3,75 points)

Soit **M** une matrice carrée d'ordre **N** (avec **4 ≤ N ≤ 10**), représentant une grille de jeu dans laquelle deux joueurs marquent des cases, à tour de rôle. Chaque case de cette matrice peut contenir soit **0**, soit **1**, soit **2**.

- **0** : indique que cette case n'a pas été marquée.
- **1** : indique que cette case est marquée par le premier joueur.
- **2** : indique que cette case est marquée par le deuxième joueur.

Le jeu s'arrête :

- lorsqu'un joueur marque quatre (**4**) cases consécutives dans le sens horizontal ou dans le sens vertical. Ce joueur sera déclaré gagnant.
- lorsque toutes les cases sont marquées sans qu'aucun joueur n'arrive à assembler quatre (**4**) cases consécutives dans le sens horizontal ou dans le sens vertical. Dans ce cas, la partie est considérée nulle.

**Exemple :** Pour la matrice **M** d'ordre **6** suivante :

| | | | | | | |
|---|---|---|---|---|---|---|
| | 0 | 0 | 1 | 0 | 0 | 0 |
| | 0 | 0 | **2** | 0 | 0 | 0 |
| | 0 | 1 | **2** | 1 | 0 | 0 |
| | 0 | 2 | **2** | 1 | 0 | 0 |
| | 1 | 2 | **2** | 2 | 1 | 0 |
| | 1 | 2 | 1 | 1 | 2 | 0 |

Le **2ᵉᵐᵉ** joueur est gagnant car il a marqué quatre cases consécutives dans le sens vertical.

**Travail à faire :**

Ecrire un algorithme d'un module intitulé **"Gagnant"** qui, à partir d'une matrice **M** d'ordre **N** et représentant une grille de jeu marquée par deux joueurs, affiche le résultat du jeu (premier joueur gagnant ou deuxième joueur gagnant ou partie nulle).

**NB : M** et **N** sont déjà saisis au niveau du programme appelant.

# Exercice 3 : (4,5 points)

Un **RIB** est un code d'identification bancaire délivré par une banque à un titulaire de compte bancaire. Il est composé de 4 champs :

- **CB** (code de la banque) : 2 chiffres
- **CA** (code de l'agence) : 3 chiffres
- **NC** (numéro du compte) : 13 chiffres
- **CR** (clé RIB) : 2 chiffres

```
┌──┬───┬───────────────┬──┐
│XX│XXX│XXXXXXXXXXXXX  │XX│
└──┴───┴───────────────┴──┘
  CB  CA        NC          CR
```

Pour calculer la clé RIB, on procède comme suit :

- Multiplier **N** par **100**, sachant que **N** est un nombre de **18** chiffres obtenu suite à la concaténation des chiffres des champs **CB**, **CA** et **NC**.
- Calculer le reste de la division entière du nombre ainsi obtenu par **97**.
- Soustraire de **97**, le reste obtenu dans l'étape précédente. Le résultat de cette soustraction représente la clé de contrôle dite clé RIB, qui ne peut prendre qu'une valeur entre **01** et **97**.

Un RIB est valide lorsque la clé figurant dans le RIB est égale à celle calculée en utilisant la méthode de calcul décrite ci-dessus.

**Exemple :**

Pour le RIB suivant : **10 | 407 | 0240067532481 | 20**

- **N** est égal à **104070240067532481**
  **N \* 100** est égal à **10407024006753248100**
- Le reste de la division entière de **N** par **97** est égal à **77**
- **97 – 77 = 20** qui représente la clé de contrôle dite clé RIB.
  D'où, le RIB est valide puisque la clé de contrôle calculée est égale à la clé figurant dans le RIB.

**Travail à faire :**

Ecrire une analyse d'un module intitulé **"TRIB"** qui, à partir d'un fichier **"RIB.txt"** contenant des codes RIB, à raison d'un code par ligne, permet de :

- Remplir un fichier **"RIB_valide.txt"** par les RIB valides du fichier **"RIB.txt"**.
- Trier le fichier **"RIB_valide.txt"** selon l'ordre croissant du code de la banque.

**NB :**

- Le candidat n'est pas appelé à remplir le fichier **"RIB.txt"**.
- Le fichier **"RIB_valide.txt"** sera enregistré sur la racine du disque **C**.
- Le candidat peut utiliser une fonction intitulée **Mod97(CH)** ayant comme paramètre une chaîne de caractères **CH** représentant une valeur numérique très grande **N** et qui permet de retourner le reste de la division entière de **N** par **97**. Le candidat n'est pas appelé à développer cette fonction.

# Exercice 4 : (8,5 points)

Le **codage de Fibonacci** est un code binaire, utilisant des termes de la suite de Fibonacci et servant essentiellement dans la compression de données.

Pour déterminer le code de **Fibonacci** d'un entier **K** strictement positif, on suit les étapes suivantes :

- ***Etape 1*** : Déterminer la liste des termes de la suite de Fibonacci inférieurs ou égaux à **K**, sachant que la suite de Fibonacci **U** est définie comme suit :

$$U \begin{cases} U_1 = 1, U_2 = 1 \\ U_n = U_{n-1} + U_{n-2} \text{ pour } n > 2 \end{cases}$$

- ***Etape 2*** : Décomposer l'entier **K** en une somme des termes de la suite de Fibonacci déjà calculés dans l'étape précédente, tout en commençant par utiliser le plus grand terme inférieur à **K** et sans prendre en considération le premier terme de la suite (**U₁**).
- ***Etape 3*** : Former un code binaire à partir de la liste des termes calculée dans l'étape **1** et sans prendre en considération le premier terme de la suite (**U₁**) : en concaténant le caractère **"1"** dans le cas où le terme a été utilisé dans la somme calculée au niveau de l'étape **2** et en concaténant le caractère **"0"** dans le cas contraire.
- ***Etape 4*** : Ajouter à la fin du code obtenu précédemment le caractère **"1"** pour obtenir le code de Fibonacci.

On se propose d'écrire un programme qui permet de saisir un entier **K** strictement positif et d'afficher le code de Fibonacci correspondant.

**Exemple :** Pour **K = 50**,

- ***Etape 1*** : La liste des termes de la suite de Fibonacci inférieurs ou égaux à 50 et sans prendre en considération le premier terme de la suite (**U₁**) est : **1, 2, 3, 5, 8, 13, 21 et 34**.
- ***Etape 2*** : La décomposition de **K** sera comme suit : **50 = 34 + 13 + 3**
- ***Etape 3*** : Etant donnée la liste des termes obtenue dans l'étape **1** et sans prendre en considération le premier terme de la suite (**U₁**) : **1, 2, 3, 5, 8, 13, 21 et 34**

  En concaténant le caractère **"0"** pour les termes **1, 2, 5, 8** et **21** qui n'ont pas été utilisés dans la somme et en concaténant le caractère **"1"** pour les termes **3, 13** et **34** qui ont été utilisés dans la somme, le code binaire formé est : **00100101**

- ***Etape 4*** : En ajoutant à la fin du code binaire obtenu précédemment le caractère **"1"**, le code de Fibonacci est : **001001011**

**Travail à faire :**

**1-** Analyser le problème en le décomposant en modules.
**2-** Analyser chacun des modules envisagés.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Corrigé**

## Exercice 1: (3 + 3.5 = 6.5 points)

**1-**

| Elève | V/F | Justification | Nombre de points |
|---|---|---|---|
| "Mohamed",17,"12/11/2000" | F | Valeur incompatible avec le type Date. | 1 |
| "Kefi", 14.5, "15/02/2003" | F | Valeur incompatible avec le type Date. | 1 |
| "Ali", 16, "16/13/2009" | F | Valeur incompatible avec le type Date. | 1 |

| Elève | V/F | Justification | Nombre de points |
|---|---|---|---|
| "Mohamed",17,"12/11/2000" | F | L'année doit être comprise entre 2003 et 2010. | 1 |
| "Kefi", 14.5, "15/02/2003" | V | | 1 |
| "Ali", 16, "16/13/2009" | F | Le mois doit être compris entre 1 et 12 | 1 |

**2-**

| Traitement | Séquences d'instructions | Nombre de points |
|---|---|---|
| Afficher le premier enregistrement du fichier **F_El**. | Lire (F_El, el)<br>Ecrire(el.nom,el.moyenne,el.date_nais.jour,"/",el.date_nais.mois,"/",el.date_nais.annee) | 0.25<br>0.25 |
| Ajouter l'élève ("Tounsi", 14.5, "15/02/2004") à la fin du fichier **F_El**. | Pointer (F_El,Taille_fichier(F_El))<br>e.nom ← "Tounsi"<br>e.moyenne ← 14.5<br>e.date_nais.jour ← 15<br>e.date_nais.mois ← 2<br>e.date_nais.annee ← 2004<br>Ecrire (F_El, e) | 0.25<br>0.25<br>0.25<br>0.25<br>0.25<br>0.25<br>0.25 |
| Ajouter un point à la moyenne du deuxième élève du fichier **F_El**. | Pointer (F_El, 1)<br>Lire (F_El,e)<br>e.moyenne ← e.moyenne + 1<br>Pointer (F_El, 1)<br>Ecrire (F_El, e) | 0.25<br>0.25<br>0.25<br>0.25<br>0.25 |

## Exercice 2 : (7.5 points)

```
0)  DEF PROC Gagnant (M:Tab ; N:Entier)
1)  Si FN trouve(M,N)=2 Alors Ecrire("Joueur 2 gagnant")
        Sinon Si FN trouve(M,N)=1 Alors Ecrire("Joueur 1 gagnant")
            Sinon Ecrire("Partie nulle")
    FinSi
2)  Fin PROC Gagnant
```

```
0)  DEF FN trouve (M:Tab ; N:Entier): Entier
1)  T ← 0
    SI FN Horiz_verti(M,N,1) ≠ 0 Alors T ←FN Horiz_verti(M,N,1)
    FinSi
    SI FN Horiz_verti(M,N,2) ≠ 0 Alors T ← FN Horiz_verti(M,N,2)
    FinSi
2)  Trouve ← T
3)  Fin FN Trouve
```

```
0)  DEF FN Horiz_verti (M:Tab; N,joueur: Entier): Entier
1)  J_G ← 0
    i ←0
    Répéter
        i ←i+1
        j ←0
        Répéter
            j ←j+1
            Si (M[i,j]=joueur) ET (M[i,j+1]=joueur) ET (M[i,j+2]=joueur) ET (M[i,j+3]=joueur)
                Alors J_G ← joueur
            FinSi
            SI (M[j,i]=joueur) ET (M[j+1,i]=joueur) ET (M[j+2,i]=joueur) ET (M[j+3,i]=joueur)
                Alors J_G ← joueur
            FinSi
        Jusqu'à (J_G=joueur) ou (j=N-3)
    Jusqu'à (J_G=joueur) ou (i=N)
2)  Horiz_verti ← J_G
3)  Fin FN Horiz_verti
```

**Barème :**

| Traitement | Nombre de points |
|---|---|
| Test + affichage du résultat | (0.25+0.25)*3 |
| Vérification horizontale (parcours + test) | 1+1 |
| Vérification verticale (parcours + test) | 1+1 |
| Retour du résultat de la vérification | 0.75+0.75 |
| Entêtes des modules | 0.5 |

## Exercice 3 : (9 points)

```
DEF PROC RIB (Var f, f_v : Texte)
Résultat = f_v
f_v = PROC Remplir_RIB_valide(f,f_v)
      PROC Tri(f_v)
Fin PROC RIB
```

```
DEF PROC Remplir_RIB_valide (Var f,f_v : texte)
Résultat = f_v
f_v = [Associer (f_v, "c:\RIB_valide.txt"),
      Recréer (f_v), Ouvrir (f), Ouvrir (f_v) ]
      Tantque Non Fin_fichier (f) Faire
            Lire_nl (f,R)
            cle ← Sous_chaîne(R,19,2)
            valeur (cle,cl,e);
            code ← Sous_chaîne(R,1,18)+"00"
            cr ← 97 – FN Mod97(code)
            SI cr = cl Alors Ecrire_nl (f_v,R)
            FinSI
      FinTantque
      Fermer (f)
      Fermer (f_v)
Fin PROC Remplir_RIB_valide
```

**Tableau de déclaration des objets locaux**

| Objet | Type / Nature |
|---|---|
| R, cle, code | Chaîne de caractères |
| Cl, e, n, cr | Entier |
| Mod97 | Fonction |

```
DEF PROC Tri (var f_v:texte)
Résultat = f_v
F_v = [Ouvrir (f_v), N ←0 ]
      {transfert dans un tableau}
      Tantque Non Fin_fichier (f_v) Faire
            N ← N+1
            Lire_nl (f_v, T[N])
      Fin Tantque
      Pour i de 1 à N-1 Faire
            ind ← i
            cbi← Sous_chaîne(t[i],1,2)
            Pour j de 2 à N Faire  {tri du tableau}
                  cbj ← Sous_chaîne (t[j],1,2)
                  SI cbi > cbj Alors ind←j
                  FinSi
            FinPour
            temp←t[i]
            t[i]←t[ind]
            t[ind]←temp
      FinPour
      Ouvrir (f_v)  {transfert dans le fichier}
      Pour i de 1 à N Faire
            Ecrire_nl (f_v,t[i])
      Finpour
      Fermer (f_v)
Fin PROC Tri
```

**Tableau de déclaration des objets locaux**

| Objet | Type / Nature |
|---|---|
| cbi, cbj, temp | Chaîne de caractères |
| N, i, ind, j | Entier |
| T | Tableau de 100 chaîne [20] |

**Barème :**

| Traitement | Nombre de points |
|---|---|
| Remplissage du fichier "RIB_valide.txt": | |
| - Association + Création + Ouverture + Fermeture des fichiers | 0.25\*5 |
| - Parcours du fichier "RIB.txt" + Lecture d'une ligne | 1 + 0.5 |
| - Calcul de la clé | 1 |
| - Test + Ecriture | 0.5+0.5 |
| Tri du fichier "RIB_Valide.txt" : | |
| - Transfert dans un tableau | 1 |
| - Tri du tableau | 1 |
| - Transfert des éléments du tableau trié dans le fichier | 1 |
| Entêtes des modules | 0.5 |
| TDOL | 0.75 |

## Exercice 4 : (17 points)

**1) Analyse du programme principal :**

```
Nom : Codage_Fibo
Résultat = PROC Affiche_code(M,n)
(M,n) = PROC Terme_fib(k,n,M)
        PROC Coeff_termé(k,n,M)
K = PROC Saisie(k)
Fin Codage_Fibo
```

**Tableau de déclaration des nouveaux types**

| Type |
|---|
| Tab = Matrice de 2 lignes et de 100 colonnes d'entiers |

**Tableau de déclaration des objets globaux**

| Objet | Type / Nature |
|---|---|
| M | Tab |
| K, n | Entier |
| Affiche_code | Procédure |
| Terme_Fibo | Procédure |
| Coeff_termé | Procédure |
| Saisie | Procédure |

**2) Analyse des modules envisagés**

```
DEF PROC affiche_code(M:Tab;n:entier)
Résultat = Ecrire(ch)
ch = [ ch←""
      Pour i de 2 à n Faire
            Convch(M[2,i],c)
            ch ← ch + c
      Fin Pour
      ch←ch + "1"
Fin PROC affiche_code
```

**Tableau de déclaration des objets locaux**

| Objet | Type / Nature |
|---|---|
| Ch | Chaîne de caractères |
| i | Entier |
| c | Caractère |

```
DEF PROC terme_fib(k:entier ; var n:entier;var M:tab)
Résultat = M,n
(M,n) = [M[1,1]←1, M[1,2]←1, n ←2]
        Tantque M[1,n]+ M[1,n-1] <= k Faire
            n←n+1
            M[1,n] ← M[1,n-1]+ M[1,n-2]
        Fin Tantque
Fin PROC terme_fib
```

```
DEF PROC coeff_terme(k,n:entier ; var M:tab)
Résultat = M
M= [ s←0]
    Si M[1,n]=k alors n ←n-1
    Finsi
    Pour i de n à 2 pas -1 Faire
        SI (s + M[1,i]) ≤k Alors
            s← s + M[1,i]
            M[2,i]←1
        Sinon  M[2,i]←0
        FinSI
    FinPour
Fin PROC coeff_terme
```

**Tableau de déclaration des objets locaux**

| Objet | Type / Nature |
|---|---|
| i, s | Entier |

```
DEF PROC Saisie(var k:entier)
Résultat = k
k= [ ]
    Répéter
        k=donnée
    Jusqu'à k >0
Fin PROC Saisie
```

**Barème :**

| Traitement | Nombre de points |
|---|---|
| Décomposition | 1 |
| Appels + cohérence des paramètres | 0.5 + 0.5 |
| Saisie de k avec respect des contraintes | 1.5 = 0.5 + 1 |
| Détermination des termes de Fibonacci | |
| - Initialisation | 0.75 |
| - Parcours | 1 |
| - Calcul du nouveau terme | 1 |
| - Incrémentation du compteur | 0.25 |
| Décomposition de K en une somme des termes de la suite de Fibonacci | |
| - Initialisation | 0.5 |
| - Parcours | 1.5 |
| - Test | 1 |
| - Calcul de somme | 1 |
| Détermination du code de Fibonacci + Affichage | |
| - Initialisation | 0.5 |
| - Parcours | 1 |
| - Test (0 ou 1) | 0.5 |
| - Concaténation | 0.5 |
| - Ajout du caractère "1" | 0.5 |
| - Affichage | 1 |
| TDNT + TDOG + TDOL | 0.5 + 1 + 1 |
