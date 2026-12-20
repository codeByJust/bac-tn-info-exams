---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2015
session: Principale
coefficient: 2.25
duree: 3h
pages: 4
---

# Exercice 1 (5,25 points)

Dans un contexte informatique et pour chacune des propositions données ci-dessous, mettre dans chaque case, la lettre **V** si la proposition est correcte, ou la lettre **F** dans le cas contraire.

**1)** Soit un fichier d'entiers, ayant comme nom logique **F**. On suppose que le pointeur est positionné sur le deuxième entier comme indiqué ci-dessous.

```
    15
▶   58
    98
    43
```

**N.B** : Toutes les instructions données dans a), b) et c) sont valides.

**a)** Le contenu de **X** après l'exécution de l'instruction **Lire(F , X)** est :

- [ ] 15
- [ ] 58
- [ ] 98

**b)** L'instruction **Pointer(F , 3)** permet de positionner le pointeur sur l'entier :

- [ ] 58
- [ ] 98
- [ ] 43

**c)** Le contenu de **Y** après l'exécution de l'instruction **Y ← Fin_fichier( F )** est :

- [ ] 43
- [ ] 4
- [ ] faux

**2)** Soit la suite **U** définie par:

$$U \begin{cases} U_0 = 1 \\ U_n = 2 * U_{n-1} + n \end{cases} \text{ (avec } n \text{ un entier supérieur ou égal à 1)}$$

**a)** **U** est une suite récurrente d'ordre :

- [ ] 1
- [ ] 2
- [ ] 5

**b)** Le **3ᵉᵐᵉ** terme de la suite **U** (**U₂**) est égal à :

- [ ] 5
- [ ] 8
- [ ] 9

**c)** L'algorithme permettant de calculer **Uₙ** (avec **n ≥ 1**) est :

```
Option A :
0) Def FN terme (n : entier) : entier
1) t[0] ← 1
2) Pour i de 1 à n faire
      t[i] ← 2*t[i-1]+n
   Fin pour
3) terme ← t[n]
4) Fin terme

Option B :
0) Def FN terme(n : entier) : entier
1) Si n=0 alors terme ← 1
   Sinon
      terme←2*FN terme(n-1)+n
   Fin si
2) Fin terme

Option C :
0) Def FN terme(n : entier) : entier
1) Up ← 1
2) Pour i de 2 à n faire
      Up ← 2*Up+i
   Fin pour
3) terme ← Up
4) Fin terme
```

- [ ] Option A
- [ ] Option B
- [ ] Option C

# Exercice 2 (3 points)

En arithmétique, un **auto-nombre** est un entier naturel **N** qui ne peut pas s'écrire sous la forme d'un nombre **M** ajouté à la somme des chiffres de **M**.

**Exemples :**

- Pour **N = 21**,
  **N n'est pas un auto-nombre**, puisqu'il peut être généré à partir de la somme d'un nombre **M** égal à **15** et les chiffres qui le constituent (**1** et **5**) c'est-à-dire **21 = 15 + 1 + 5**.
- Pour **N = 20**,
  **N est un auto-nombre** puisqu'il ne peut pas être généré à partir de la somme d'un nombre **M** et les chiffres qui le constituent.

**Travail demandé :**

Ecrire une **analyse** d'un module intitulé **Verif_auto_nombre**, permettant de **vérifier** si un entier naturel **N** strictement positif est un **auto-nombre**, sachant que **N** est déjà saisi dans l'analyse du programme principal.

# Exercice 3 (3 points)

La direction d'une association sportive veut construire un stade formé par une piste d'athlétisme et un terrain de football, tout en cherchant à **maximiser la surface** de ce dernier.
Le terrain de football est un rectangle de longueur **L**, de largeur **D** et de surface **S**.
La piste d'athlétisme est de longueur **P** et formée par les deux arêtes parallèles du terrain de football (de longueur **2 \* L**) et les deux demi-cercles de diamètre **D** (de longueur **π \* D**), comme le montre le schéma suivant :

> [Figure-1 : stade vu de dessus formé d'un terrain de football rectangulaire (longueur L, largeur D, surface grisée) entouré d'une piste d'athlétisme ovale ; flèches indiquant L (au-dessus) et D (à gauche), et une flèche pointant vers l'ovale étiquetée "Piste d'athlétisme"]

Puisque **S = L \* D** et **P = 2 \* L + π \* D** alors **S = L \* ( P – 2 \* L ) / π**

**Travail demandé :**

Etant donné que **L** varie de **0** à **P/2**, écrire un **algorithme** d'une fonction qui permet de déterminer, à **ε** près, la longueur optimale **Lopt** correspondante à la surface maximale **Smax** du terrain, sachant que **ε** et **P** sont déjà saisis dans l'algorithme du programme principal.

# Problème (8,75 points)

Un administrateur d'un site web veut assurer un maximum de sécurité pour les utilisateurs du site. Pour ceci il décide de réaliser une application qui évalue la force des mots de passe des différents utilisateurs du site, sachant qu'un mot de passe est une chaîne de caractères qui ne comporte pas d'espaces et de lettres accentuées.

La force d'un mot de passe varie, selon la valeur d'un score calculé, de **"Très faible"** jusqu'à **"Très fort"** :

- Si le score **< 20**, la force du mot de passe est **"Très faible"**
- Sinon si le score **< 40**, la force du mot de passe est **"Faible"**
- Sinon si le score **< 60**, la force du mot de passe est **"Moyen"**
- Sinon si le score **< 80**, la force du mot de passe est **"Fort"**
- Sinon la force du mot de passe est **"Très fort"**

Le score se calcule en additionnant des bonus et en retranchant des pénalités.

Les bonus attribués sont :

- Nombre total de caractères **\* 4**
- (Nombre total de caractères – nombre de lettres majuscules) **\* 2**
- (Nombre total de caractères – nombre de lettres minuscules) **\* 3**
- Nombre de caractères non alphabétiques **\* 5**

Les pénalités imposées sont :

- La longueur de la plus longue séquence de lettres minuscules **\* 2**
- La longueur de la plus longue séquence de lettres majuscules **\* 2**

**Exemple :**

Pour le mot de passe **"B@cSI_juin2015"**, le score se calcule comme suit :

La somme des bonus = **14\*4 + (14-3)\*2 + (14-5)\*3 + 6\*5 = 135**

Car :
- le nombre total de caractères = **14**
- le nombre de lettres majuscules = **3**
- le nombre de lettres minuscules = **5**
- le nombre de caractères non alphabétiques = **6**

La somme des pénalités = **4\*2 + 2\*2 = 12**

Car :
- la longueur de la plus longue séquence de lettres minuscules (**"juin"**) = **4**
- la longueur de la plus longue séquence de lettres majuscules (**"SI"**) = **2**

Le score final = **135 – 12 = 123** ; puisque **123 ≥ 80** alors le mot de passe est considéré comme **"Très fort"**.

En disposant d'un fichier texte **"Motspass.txt"**, situé sur la racine du disque **C**, dont chaque ligne contient un mot de passe, on se propose de :

- Générer un fichier d'enregistrements **"ForceMDP.dat"** où chaque enregistrement comporte le mot de passe lui-même, son score et sa force.
- Générer un fichier texte **"MDPfort.txt"** par la liste des mots de passe ayant une force égale à **"Très fort"** suivis de la liste des mots de passe ayant une force égale à **"Fort"** à raison d'un mot de passe par ligne, tout en séparant les deux listes par une ligne vide.

**N.B** : L'élève n'est pas appelé à remplir le fichier **"Motspass.txt"**.

**Travail demandé :**

**1-** Analyser le problème en le décomposant en modules.
**2-** Analyser chacun des modules envisagés.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Corrigé Session principale**

## Exercice 1 : (10,5 points : 0,5 x 15 + 1 x 3)

Dans un contexte informatique et pour chacune des propositions données ci-dessous, mettre dans chaque case, la lettre **V** si la proposition est correcte, ou la lettre **F** dans le cas contraire :

**1)** Soit un fichier d'entiers, ayant comme nom logique **F**. On suppose que le pointeur est positionné sur le deuxième entier comme indiqué ci-dessous.

```
    15
▶   58
    98
    43
```

**N.B** : Toutes les instructions données dans a), b) et c) sont validées.

**a)** Le contenu de X après l'exécution de l'instruction **Lire (F, X)** est :

- **F** 15
- **V** 58
- **F** 98

**b)** L'instruction **Pointer (F, 3)** permet de positionner le pointeur sur l'enregistrement ayant la valeur :

- **F** 58
- **F** 98
- **V** 43

**c)** Le contenu de Y après l'exécution de l'instruction **Y ← Fin_fichier (F)** est :

- **F** 43
- **F** 4
- **V** faux

**2)** Soit la suite U définie par :

$$U \begin{cases} U_0 = 1 \\ U_n = 2*U_{n-1} + n \end{cases} \text{ avec n un entier supérieur ou égal à 1}$$

**a)** U est une suite récurrente d'ordre :

- **V** 1
- **F** 2
- **F** 5

**b)** Le 3ᵉᵐᵉ terme de la suite U (U₂) est égal à :

- **F** 5
- **V** 8
- **F** 9

**c)** L'algorithme permettant de calculer le nᵉᵐᵉ terme de la suite U (avec n > 1) est :

**Option A : F**

```
0) Def fn terme (n : entier) : entier
1) t[0] ← 1
2) Pour i de 1 à n faire
      t[i] ← 2*t[i-1]+n
   Fin pour
3) terme ← t[n]
4) Fin terme
```

**Option B : V**

```
0) Def fn terme (n : entier) : entier
1) Si n=0 alors terme ← 1
   Sinon
      terme ← 2*terme(n-1)+n
   Fin si
2) Fin terme
```

**Option C : F**

```
0) Def fn terme (n : entier) : entier
1) Up ← 1
2) Pour i de 2 à n faire
      Up ← 2*Up+i
   Fin pour
3) terme ← Up
4) Fin terme
```

## Exercice 2 : (6 points)

```
DEF FN Verif_auto_nombre (N : entier) : Booléen
Résultat = Verif_auto_nombre ← n <> S+ i
(S, i) = [i ← 0]
    Répéter
        i ← i + 1
        M ← i
        S ← 0
        Répéter
            S ← S + M mod 10
            M ← M div 10
        Jusqu'à (M =0)
    Jusqu'à (n = i + S) ou (i = n-1)
```

**TDO**

| Objet | Type |
|---|---|
| i | Entier |
| M | Entier |
| S | Entier |

## Exercice 3 : (6 points)

```
0)  DEF FN Longueur_Max(epsilon, p:réel):réel
1)  Lopt ← 0
    Smax ← 0
    Répéter
        Lopt ← Lopt+epsilon
        S ← Smax
        Smax ← Lopt*(p-2*Lopt)/Pi
    Jusqu'à ((Smax - S) <= 0) ou (Lopt >=p/2)
2)  Longueur_Max ← Lopt - epsilon
3)  Fin FN Longueur_Max
```

## Problème : (17,5 points)

**Analyse du programme principal :**

```
Résultat = MDPF
MDPF =
    Associer (F_FORT,"c:\MDPFort.txt")
    Proc Generer_F_FORT (F_FORCE, F_FORT)
F_FORCE =
    Associer (F_FORCE,"c:\forceMDP.DAT")
    Proc Generer_F_FORCE (MP, F_FORCE)
MP =
    Associer (MP, "c:\Motspass.txt")
```

**Tableau de déclaration de nouveaux types**

| Type |
|---|
| ENRG = Enregistrement<br>Mpass, Force : chaîne de caractères<br>Score : entier<br>Fin ENRG |
| F = Fichier de ENRG |

**Tableau de déclaration des objets globaux**

| Objet | Type/Nature |
|---|---|
| F_FORCE | F |
| F_FORT | Texte |
| MP | Texte |
| Generer_F_FORT | Procédure |
| Generer_F_FORCE | Procédure |

**Analyse de la procédure Generer_F_FORT:**

```
Def Proc Generer_F_FORT (var F_FORCE : F; var F_FORT : Texte)
Résultat = F_FORT
F_FORT =
    [Ouvrir (F_FORCE), Ré créér (F_FORT)]
    Tantque non Fin_fichier (F_FORCE) Faire
        Lire (F_FORCE, e)
        Si e.force = "Très fort" Alors
            Ecrire_nl (F_FORT, e.Mpass)
        FinSI
    FinTantque
    Ecrire_nl (F_FORT)
    [Ouvrir (F_FORCE)]
    Tantque non Fin_fichier (F_FORCE) Faire
        Lire(F_FORCE, e)
        Si e.force = "Fort" Alors
            Ecrire_nl (F_FORT, e. Mpass)
        FinSI
    FinTantque
    Fermer (F_FORCE)
    Fermer (F_FORT)
```

**T.D.O.L**

| Objet | Type/Nature |
|---|---|
| e | ENRG |

**Analyse de la procédure Generer_F_FORCE :**

```
Def Proc Generer_F_FORCE (var MP : Texte ; var F_FORCE : F)
Résultat = F_FORCE
F_FORCE = [Recréer (F_FORCE), Ouvrir(MP)]
    Tantque non Fin_fichier (MP) Faire
        Lire_nl (MP, ch)
        r.Mpass ← ch
        Proc Nb_Min_Maj (ch, min, maj)
        r.score ← long (ch)*4 + (long (ch) – min) * 3 + (long (ch) - maj) * 2 + (long (ch) -
            (min + maj)) * 5 – FN SeqMax (ch, "a", "z") * 2 – FN SeqMax (ch, "A", "Z") * 2
        Si r.score < 20 Alors r.force ←"Très faible"
        Sinon Si r.score < 40 Alors r.force ← "Faible"
        Sinon Si r.score < 60 Alors r.force ← "Moyen"
        Sinon Si r.score < 80 Alors r.force ← "Fort"
        Sinon r.force ← "Très fort"
        FinSi
        Ecrire (F_FORCE, r)
    FinTantque
    Fermer (F_FORCE)
    Fermer (MP)
```

**T.D.O.L**

| Objet | Type/Nature |
|---|---|
| Ch | Chaîne |
| r | ENRG |
| min | Entier |
| max | Entier |
| SeqMax | Fonction |
| Nb_Min_Maj | Procédure |

**Analyse de la procédure Nb_Min_Maj:**

```
Def Proc Nb_Min_Maj (ch : Chaîne ; Var min, maj : Entier)
Résultat = min, maj
(min, maj) = [ min←0 ; maj←0]
    Pour i de 1 à long (ch) Faire
        Si ch [i] dans ["a".."z"] Alors
            min ← min+1
        FinSi
        Si ch [i] dans ["A".."Z"] Alors
            maj ← maj+1
        FinSi
    FinPour
```

**T.D.O.L**

| Objet | Type/Nature |
|---|---|
| i | Entier |

**Analyse de la fonction SeqMax:**

```
Def FN SeqMax (ch : Chaîne ; c1, c2 : Caractère) : Entier
Résultat = SeqMax ← Min
Min = [ncour ←0; npred ←0]
    Pour i de 1 à long (ch) Faire
        Si ch[i] dans [c1..c2] Alors
            ncour ← ncour+1
        Sinon
            Si npred < ncour Alors
                npred ← ncour
            FinSi
            Ncour ← 0
        FinSi
    FinPour
    Si npred < ncour Alors Min ← ncour
    Sinon Min ← npred
    FinSi
```

**T.D.O.L**

| Objet | Type/Nature |
|---|---|
| Min, ncour, npred, i | Entier |
