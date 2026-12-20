---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2018
session: Contrôle
coefficient: 2.25
duree: 3h
pages: 5
---

# Exercice 1 : (3 points)

Dans un contexte informatique et pour chacune des propositions données ci-dessous, mettre dans chaque case, la lettre **V** si la proposition est correcte ou la lettre **F** dans le cas contraire.

**a)** Un module est dit récursif, s'il comporte dans son corps :

- [ ] au plus un appel à lui même
- [ ] au moins deux appels à lui même
- [ ] un ou plusieurs appels à lui-même

**b)** Une fonction récursive doit comporter :

- [ ] un appel récursif en changeant au moins la valeur d'un paramètre
- [ ] une condition d'arrêt de l'appel récursif
- [ ] des variables locales

**c)** Lors de l'exécution d'un traitement récursif :

- [ ] le dernier appel doit être traité en premier
- [ ] le premier appel doit être traité en premier
- [ ] le dernier appel doit être traité en dernier

**d)** Un traitement récurrent dépend :

- [ ] toujours d'un seul traitement précédent
- [ ] de zéro traitement précédent
- [ ] d'un ou de plusieurs traitement(s) précédent(s)

# Exercice 2 : (4,5 points)

Soient les deux fonctions **f** et **g** définies comme suit :

- $f(x) = x \quad avec \ x \in \mathbb{R}$
- $g(x) = cos(x) \quad avec \ x \in \mathbb{R}$

**1-** Ecrire un algorithme d'une fonction **Calcul (epsilon)** permettant de calculer une valeur approchée, à epsilon près, de **p** tel que **cos(p) = p**.

**2-** Soit le graphique suivant représentant les courbes des deux fonctions **f** et **g** et de la droite **x = p**.

> [Figure 1 : courbes de f(x) = x (droite) et g(x) = cos(x) ; les deux courbes se coupent au point d'abscisse p (point fixe) ; la droite x = p (pointillés) ; la surface hachurée est délimitée par les deux courbes, l'axe des ordonnées et la droite x = p.]

Ecrire un algorithme d'une fonction **Surface (epsilon)** qui permet de calculer une valeur approchée, à epsilon près, de l'aire délimitée par les deux courbes des deux fonctions **f** et **g**, l'axe des ordonnés et la droite **x = p** (l'aire hachurée dans *Figure 1*).

# Exercice 3 : (4 points)

On se propose de trier un tableau **T** de **n** entiers (avec **n** dans **[5..20]**), en utilisant le **tri par insertion dichotomique** qui repose sur le même principe du tri par insertion, mais utilise la recherche dichotomique pour déterminer la position d'insertion.

On rappelle que le principe de tri par insertion consiste à rechercher, séquentiellement pour chaque élément d'un tableau, sa position d'insertion dans la portion du tableau qui le précède, de décaler si c'est nécessaire et de l'insérer pour que cette portion du tableau reste triée et ce en commençant de l'élément numéro 2 jusqu'au dernier.

**1-** Soit l'algorithme incomplet de la fonction récursive **Dichotomie** ci-dessous permettant de retourner la position d'insertion d'un entier **k** dans la portion triée dans l'ordre croissant et délimitée par les indices **g** et **d** d'un tableau **T** d'entiers :

```
0) DEF FN Dichotomie (T : Tab ; g, d, k : Octet) : Octet
1) .......................................................
   Si g>d  Alors Dichotomie ← g
   Sinon Si T[mil] = k  Alors Dichotomie ← mil
   Sinon Si T[mil] > k  Alors .....................................
   Sinon Si T[mil] < k  Alors .....................................
   FinSi
2) Fin Dichotomie
```

**a)** Réécrire l'algorithme de la fonction **Dichotomie** et le compléter en plaçant les instructions ci-après aux bons endroits.

- *Dichotomie ← Dichotomie (T, g, mil-1, k)*
- *mil ← (g+d) DIV 2*
- *Dichotomie ← Dichotomie (T, mil+1, d, k)*

**b)** Dresser le tableau de déclaration du nouveau type **Tab**.

**c)** Dresser le tableau de déclaration des variables locales de la fonction **Dichotomie**.

**2-** En utilisant la fonction **Dichotomie** définie précédemment, écrire un algorithme d'un module qui permet de trier un tableau **T** de **n** entiers dans l'ordre croissant en appliquant la méthode de **tri par insertion dichotomique**.

# Exercice 4 : (4 points)

Soit un circuit série formé par un générateur de tension constante, un interrupteur **K**, une bobine d'inductance **L** et de résistance interne **r** et un résistor de résistance **R₀**.

Afin de vérifier l'expression $i = I_0\left(1 - e^{-\frac{t}{\tau}}\right)$ qui détermine la valeur de l'intensité **i** à un instant **t**, un expérimentateur a stocké dans un fichier d'enregistrements **F_intens.dat** situé sur la racine du disque **C**, les mesures effectuées de l'intensité du courant **i** à plusieurs instants **t**. Chaque enregistrement est formé de deux champs, le premier comporte la valeur de **t** et le deuxième comporte la valeur de **i**.

On se propose d'écrire un programme qui permet de vérifier le degré de réussite de l'expérience et ce en comparant les valeurs expérimentales de **i** avec celles calculées théoriquement en utilisant la formule précédente. L'expérience sera dite réussie si la différence entre la valeur expérimentale et la valeur théorique ne dépasse pas **10⁻³** dans **90%** des mesures.

**Travail demandé :**

**1-** Ecrire une instruction d'assignation du fichier **F_intens.dat** à une variable logique **F**.

**2-** Donner une déclaration pour le type du fichier **F** ainsi que pour tout nouveau type nécessaire à sa déclaration.

**3-** Ecrire l'algorithme d'un module qui permet de remplir le fichier **F_intens.dat** par les valeurs expérimentales. La saisie se termine en répondant par **"N"** à la question **" Voulez vous saisir les valeurs d'une expérience (O/N) ? "**.

**4-** Ecrire l'algorithme d'un module qui permet de vérifier si l'expérience est réussie ou non.

On donne **E=6V, L=300mH, r=10Ω** et **R0=140Ω** avec **R=R0 + r, τ = L/R** et $I_0 = \dfrac{E}{R}$

**NB :**

- En remplaçant **E**, **L**, **R₀** et **r** par leurs valeurs, l'expression de l'intensité devient :

  $i = \left(1 - e^{-\frac{t}{2}}\right)/25$.

- Pour calculer l'exponentiel **eˣ**, on utilise la fonction prédéfinie **exp(x)**.

# Exercice 5 : (4.5 points)

Dans une base **B**, un nombre est dit distinct s'il est composé par des chiffres distincts.

**Exemple :**

Dans la base **B = 2**, il y a trois nombres distincts qui sont : **0, 1 et 10**

**1-** Donner tous les nombres distincts dans la base **3**.

**2-** On présente ci-dessous l'algorithme d'une procédure **Nbre_Distincts** qui permet d'afficher tous les nombres distincts d'une base **B**.

```
0)  Def Proc Nbre_Distincts (B : Octet)
1)  Pour K de 0 à Fn Max(B) Faire
        R ← Fn Convert(K, B)
        Si Fn Distinct(R) Alors Ecrire(R)
        Fin Si
    Fin Pour
2)  Fin Nbre_Distincts
```

**Tableau de déclaration des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| K | Entier | Compteur |
| R | Chaîne | Contenir l'équivalent dans la base **B** du nombre décimal **K** |
| Max | Fonction | Retourner l'équivalent décimal du nombre maximal formé par des chiffres distincts dans la base **B** |
| Convert | Fonction | Retourner l'équivalent dans la base **B** du nombre décimal **K** |
| Distinct | Fonction | Retourner la valeur **Vrai** si les chiffres du nombre représenté par la chaîne **R** sont distincts |

**a)** Développer un algorithme pour le module **Convert**.

**b)** Développer un algorithme pour le module **Distinct**.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Algorithmique et programmation**

**Session de contrôle**

**Correction**

## Exercice 1 (3 points = 0,25 * 12)

**a)** Un module est dit récursif, s'il comporte dans son corps :

- **F** au plus un appel à lui même
- **F** au moins deux appels à lui même
- **V** un ou plusieurs appels à lui-même

**b)** Une fonction récursive doit comporter :

- **V** un appel récursif en changeant au moins la valeur d'un paramètre
- **V** une condition d'arrêt de l'appel récursif
- **F** des variables locales

**c)** Lors de l'exécution d'un traitement récursif :

- **V** le dernier appel doit être traité en premier
- **F** le premier appel doit être traité en premier
- **F** le dernier appel doit être traité en dernier

**d)** Un traitement récurrent dépend :

- **F** toujours d'un seul traitement précédent
- **F** de zéro traitement précédent
- **V** d'un ou de plusieurs traitement(s) précédent(s)

## Exercice 2 (4,5 points)

**1. L'algorithme de la fonction Calcul :**

```
0)  Def Fn Calcul (epsilon:Réel) : Réel
1)  X←0
    Répéter
        Xprec←X
        X←Cos(Xprec)
    Jusqu'à (Abs(X-Xprec) ≤ epsilon)
2)  Calcul←X
3)  Fin Calcul
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| X | Réel | Contenir le cosinus d'un réel |
| Xprec | Réel | Contenir la valeur précédente de X |

**2. L'algorithme de la fonction Surface :**

```
0)  Def Fn Surface (epsilon:Réel) : Réel
1)  n←1 , P←Fn Calcul(epsilon), S←Fn Sur(0,p,n)
    Répéter
        n←n+1
        As←S
        S←Fn Sur(0,P,n)
    Jusqu'à (Abs(S-As) ≤ epsilon)
2)  Surface ←S
3)  Fin Surface
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| n | Entier | Le nombre des subdivisions |
| S | Réel | Contenir la valeur de la surface |
| As | Réel | Sauvegarder la valeur précédente de la surface |
| P | Réel | Contenir une valeur approchée à epsilon près de P tel que cos(P)=P |
| Calcul | Fonction | Déterminer une valeur approchée à epsilon près de P tel que cos(P)=P |
| Sur | Fonction | Calculer une valeur approchée de la surface |

**L'algorithme de la fonction Sur**

```
0)  Def Fn Sur (a,b:Réel ; n:Entier) : Réel
1)  h←(b-a)/n, x←a, s←(cos(a)-a + cos(b)-b)/2
    Pour i de 1 à n-1 Faire
        x←x+h
        s←s+cos(x)-x
    Fin Pour
2)  Sur←h*s
3)  Fin Sur
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| h | Réel | Contenir la valeur du diamètre |
| x | Réel | Contenir la valeur de l'abscisse |
| s | Réel | Contenir la somme des ordonnées |
| i | Entier | Compteur |

## Exercice 3 (4 points)

**1)-a) L'algorithme de la fonction dichotomie :**

```
0)  Def Fn Dichotomie (T:Tab ; g,d,k:Octet) : Octet
1)  Mil ← (g+d) DIV 2
    Si (g>d) Alors Dichotomie← g
        Sinon Si (T[mil]=k) Alors Dichotomie← mil
            Sinon Si (T[mil]>k) Alors Dichotomie ←Dichotomie (T, g, mil-1, k)
                Sinon Si (T[mil]< k) Alors Dichotomie ←Dichotomie (T, mil+1, d, k)
    FinSi
2)  Fin Dichotomie
```

**1)-b) Le tableau de déclarations du nouveau type :**

| Type |
|---|
| Tab= Tableau de 20 Entiers |

**1)-c) Le tableau de déclarations des objets locaux :**

| Objet | Type/Nature | Rôle |
|---|---|---|
| Mil | Octet | Contenir l'indice du milieu |

**2)**

```
0)  Def Proc TriInsertionDichotomique (Var T:Tab ; N:Octet)
1)  Pour i de 2 à N Faire
        X←T[i]
        P←Fn Dichotomie(T,1,i-1,X)
        Si (P< i) Alors
                    Proc Decalage(T,P,i-1)
                    T[P]←X
        Fin Si
    Fin Pour
2)  Fin TriInsertionDichotomie
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| i | Octet | Compteur |
| X | Octet | Sauvegarder la valeur de l'élément d'indice i |
| P | Octet | Contenir l'indice de la position d'insertion |
| Dichotomie | Fonction | Rechercher la position d'insertion |
| Decalage | Procédure | Décaler des éléments du vecteur T |

**L'algorithme de la procédure Decalage**

```
0)  Def Proc Decalage (Var T:Tab;deb,fin: Octet)
1)  Pour j de fin à deb (pas= - 1) Faire
        T[j+1] ←T[j]
    Fin Pour
2)  Fin Decalage
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| j | Octet | Compteur |

## Exercice 4 (4 points)

**1)** L'association au fichier "F_intens.dat" : Associer (F, "C:\F_intens.dat")

**2)** Le tableau de déclarations du nouveau type :

| Type |
|---|
| Mesure = Enregistrement<br>Temps : Entier long<br>Intensite : Réel<br>Fin Mesure<br>Valeurs = Fichier de Mesure |

*Nb : pour le champ Temps on acceptera tout type numérique.*

**3) L'algorithme de la procédure Remplir :**

```
0)  Def Proc Remplir (Var F:Valeurs)
1)  Recréer(F)
    Répéter
        Ecrire ("Saisir le temps "), Lire(E.Temps)
        Ecrire ("Saisir l'intensité relatif au temps saisi "), Lire(E.Intensite)
        Ecrire(F, E)
        Répéter
            Ecrire ("Voulez-vous saisir les valeurs d'une expérience (O/N) ? ")
            Lire(Rep)
        Jusqu'à Rep dans ["O", "N"]
    Jusqu'à Rep = "N"
2)  Fermer(F)
3)  Fin Remplir
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| E | Mesure | Contenir le temps et l'intensité d'une mesure |
| Rep | Caractère | Contenir la réponse de l'utilisateur |

**4) L'algorithme de la fonction Verifier :**

```
0)  Def Fn Verifier (Var F:Valeurs ) : Booléen
1)  Ouvrir(F), Nbr←0
    Tantque Non(Fin_Fichier(F)) Faire
        Lire(F, E)
        T ←E.Temps
        MesPrat←E.Intensite
        MesTh←(1-Exp(-T/2))/25
        Si Abs(MesPrat - MesTh)<0.001 Alors Nbr←Nbr+1
        FinSi
    Fin Tantque
2)  Verifier ← Nbr>(90*Taille_Fichier(F)/100)
3)  Fermer(F)
4)  Fin Verifier
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| E | Mesure | Contenir le temps et l'intensité d'une mesure |
| Nbr | Entier Long | Contenir le nombre des expériences dont la différence entre la valeur expérimentale et la valeur théorique ne dépasse pas 10⁻³ |
| T | Entier Long | Contenir le temps d'une mesure |
| MesPrat | Réel | Contenir la mesure pratique |
| MesTh | Réel | Contenir la mesure théorique |

## Exercice 5 (4.5 points)

**1)** Les nombres distincts dans la base 3 sont : **0, 1, 2, 10, 12, 20, 21, 102, 120, 201 et 210**

**2)** Développement des algorithmes des modules :

**a. La fonction Convert**

```
0)  Def Fn Convert (D:Entier ; B:Octet) : Chaîne
1)  R← ""
    Répéter
        Reste ← D mod B
        Si Reste<10 Alors R←Chr(48 + Reste) + R
            Sinon R←Chr(55 + Reste) + R
        Fin Si
        D←D div B
    Jusqu'à D = 0
2)  Convert←R
3)  Fin Convert
```

**Le tableau de déclarations des objets locaux**

| Objet | Type/Nature | Rôle |
|---|---|---|
| R | Chaîne | Contenir l'équivalent dans la base B du nombre décimal D |
| Reste | Octet | Contenir le reste de la division entière par B |

**b. La fonction Distinct**

```
0)  Def Fn Distinct (R : Chaîne) : Booléen
1)  Si Long[R] = 1 Alors Distinct ← Vrai
        Sinon Si Pos(R[1], SousChaîne(R,2,Long(R) -1))>0 Alors Distinct ← Faux
            Sinon Distinct ← Fn Distinct(SousChaîne(R,2,Long(R)-1))
    Fin Si
2)  Fin Distinct
```

## Barème

**N.B. :**

- On acceptera toute autre solution correcte.
- On n'accepte que les solutions sous forme d'algorithme.
- – **0.25** par erreur
- – **0.25** de la note attribuée au TDO si la colonne Rôle est omise ou erronée.

**Exercice n°1 : (3 points = 12 \* 0.25)**

On accepte les réponses V, F, Vrai, Faux

**1.** F-F-V **2.** V-V-F **3.** V-F-F **4.** F-F-V

**Exercice n°2 : (4.5 points)**

**a) Fonction calcul (epsilon) : (2 points)**

| Tâches | Points |
|---|---|
| Entête | 0.25 |
| Initialisation | 0.25 |
| Boucle + condition d'arrêt | 0.5= 0.25+0.25 |
| Modification de la valeur de x | 0.5 |
| Affectation du résultat au nom de la fonction | 0.25 |
| TDO | 0.25 |

**b) Fonction Surface (epsilon) (2.5 points)**

| Tâches | Points |
|---|---|
| Entête | 0.25 |
| Appel de la fonction calcul | 0.25 |
| Boucle + condition d'arrêt | 0.5 |
| Incrémentation du nombre d'intervalles | 0.25 |
| Calcul de la surface (initialisations + boucle + affectations) | 0.75 = 0.25 \* 3 |
| Affectation du résultat au nom de la fonction | 0.25 |
| TDO | 0.25 |

**Exercice n°3 : (4 points)**

**a)** Placement des instructions aux bons endroits : **(0.75 point = 0.25 \*3)**

**b)** TDNT Tab : **(0.25 point)**

**c)** TDOL : **(0.25 point)**

**d)** Module tri par insertion dichotomique : **(2.75 points)**

| Tâches | Points |
|---|---|
| Entête | 0.25 |
| Boucle | 0.25 |
| Sauvegarde de T[i] | 0.25 |
| Recherche de la position d'insertion (Appel de la fonction Dichotomie + paramètres) | 0.5= 0.25+0.25 |
| Décalage (boucle + affectation) | 0.75 = 0.5+ 0.25 |
| Affectation d'insertion de T[i] | 0.25 |
| TDO | 0.5 |

**Exercice n°4 : (4 points)**

**1.** Association : **(0.25 point)**

**2.** TDNT (enregistrement + fichier) : **(0.5 point= 0.25+0.25)**

**3.** Remplissage du fichier F_intensite.dat : **(1.25 points)**

| Tâches | Points |
|---|---|
| Création du fichier + Fermeture du fichier | 0.25 |
| Boucle + condition d'arrêt | 0.25 |
| Lecture du temps + Lecture de l'intensité | 0.25 |
| Ecriture dans le fichier | 0.25 |
| Lecture de la réponse (O/N) | 0.25 |

**4.** Vérification de la réussite de l'expérience : **(1.75points)**

| Tâches | Points |
|---|---|
| Ouverture du fichier + Fermeture du fichier | 0.25 |
| Initialisation du nombre d'expériences réussies | 0.25 |
| Parcours du fichier | 0.25 |
| Lecture des valeurs expérimentales : temps + intensité | 0.25 |
| Calcul théorique de l'intensité | 0.25 |
| Comparaison + incrémentation du nombre d'expériences réussies | 0.25 |
| Affectation du résultat de vérification du degré de réussite | 0.25 |

**NB : Les Entêtes +les TDO des deux questions 3°/ et 4°/ : 0.25 point**

**Exercice n°5 : (4,5 points)**

**1.** Nombres distincts dans la base 3 : **(1 point)**

**2.** Algorithme du module Convert : **(2.25 points)**

| Tâches | Points |
|---|---|
| Entête | 0.25 |
| Initialisation | 0.25 |
| Boucle + condition d'arrêt | 0.25 |
| Calcul du reste | 0.25 |
| Test par rapport à 10 | 0.25 |
| Affectation cas reste < 10 | 0.25 |
| Affectation cas reste >= 10 | 0.25 |
| Calcul du quotient | 0.25 |
| TDO | 0.25 |

**3.** Algorithme du module Distinct : **(1.25 points)**

| Tâches | Points |
|---|---|
| Entête | 0.25 |
| Parcours de la chaîne | 0.25 |
| Vérification de l'unicité de chaque caractère | 0.50 |
| Affectation du résultat au nom de la fonction | 0.25 |
