---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2010
session: Principale
coefficient: 2.25
duree: 3h
pages: 3
---

# Partie I : (10 points)

# Exercice 1 : (2,5 points)

Soient les déclarations suivantes :

| Type |
|---|
| TEmploye = Enregistrement<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Mat : Chaîne[30]<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Age : Octet<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Genre : caractère<br>Fin TEmploye<br>FEmp = fichier de TEmploye<br>FEnt = fichier d'entiers |

| Objet | Type / Nature | Rôle |
|---|---|---|
| F | FEnt | Fichier d'entiers |
| F1 | FEmp | Fichiers des employés |
| F2 | Texte | Fichier texte |
| E | TEmploye | Enregistrement d'un employé |
| Ch | Chaîne | Chaîne de caractères |

En se basant sur les déclarations précédentes, dire pour chacune des instructions suivantes si elle est correcte ou non. Dans le cas où elle ne l'est pas, justifier votre réponse.

**a)** Lire (F1,E)
**b)** Ecrire(F, Ch)
**c)** Pointer (F2,4)
**d)** Ecrire(F1,E.Age)

# Exercice 2 : (4 points)

On considère une suite **U** définie par :

$$\begin{cases} U_1 = 1 \\ U_2 = 2 \\ \forall \ n \geq 3, \ U_n = U_{n-1} + k * U_{n-2} \text{ avec } k \text{ un entier donné } (k > 0) \end{cases}$$

**a)** Quel est l'ordre de récurrence de cette suite ? Justifiez votre réponse.
**b)** Ecrire une analyse d'une fonction qui vérifie si un entier **p** donné est un terme de la suite **U** ou non. Si **p** est un terme de la suite **U**, la fonction retourne le rang **r** de **p**, sinon, elle retourne **-1**.
**c)** En déduire l'algorithme correspondant de cette fonction.

# Exercice 3 : (3,5 points)

Ecrire une analyse d'une procédure intitulée **Convert_Bin_Hex** permettant de lire un nombre binaire puis de le convertir en hexadécimal, selon le principe suivant :

- *Regrouper les chiffres binaires par bloc de 4, en partant de la droite.*
- *Si nécessaire, compléter le dernier bloc obtenu, par des 0 à gauche, pour former un bloc de 4 chiffres binaires.*
- *Convertir chaque bloc en hexadécimal.*

**NB :** la conversion d'un bloc de **4** chiffres binaires en décimal est supposée faite par une fonction **conv_bloc**, que le candidat n'est pas appelé à écrire et dont l'entête est la suivante :

**DEF FN conv_bloc (bloc : entier) : chaine**

## Exemple :

La conversion du nombre binaire 1011101 en hexadécimal est : **(5D)₁₆**

En effet :

> [Figure-1 : le nombre binaire "01011101" est regroupé en deux blocs de 4 chiffres soulignés "0101" et "1101" ; deux flèches partent des blocs : la flèche gauche pointe vers "(0101)₂ = 1*2⁰ + 0*2¹ + 1*2² + 0*2³ = 5", la flèche droite pointe vers "(1101)₂ = 1*2⁰ + 0*2¹ + 1*2² + 1*2³ = 13 = D"]

Pour cet exemple : ***conv_bloc (1101)*** renvoie la valeur **"D"** et ***conv_bloc (0101)*** renvoie la valeur **"5"**

# Partie II : (10 points)

Pour augmenter l'audience de ses émissions, une chaîne de télévision a organisé un jeu qui consiste à demander à **n** téléspectateurs de rappeler le classement des quatre pays demi-finalistes de la dernière coupe du monde de football 2006.

Les quatre pays demi-finalistes sont :

- L'Allemagne, représentée par la lettre **"A"**
- L'Italie, représentée par la lettre **"I"**
- Le Portugal, représenté par la lettre **"P"**
- La France, représentée par la lettre **"F"**

Chaque téléspectateur est appelé à envoyer par **SMS**, sa proposition de classement en mettant les lettres représentant chacun des pays demi-finalistes selon leur classement à la fin de la coupe du monde 2006.
Ainsi, le texte d'un SMS n'est considéré valide que s'il contient une chaîne formée exactement des quatre lettres **"A"**, **"I"**, **"P"** et **"F"** et que chacune d'elles n'apparaît qu'une seule fois dans cette chaîne.

**N.B : le programme doit accepter les lettres majuscules et minuscules.**

## Exemples :

**a)** Si le téléspectateur envoie la chaîne **"PPIF"**, son SMS ne sera pas valide car il ne contient pas la lettre **"A"**.
**b)** Si le téléspectateur envoie la chaîne **"APAIF"**, son SMS ne sera pas valide car il contient plus de quatre lettres.
**c)** Si le téléspectateur envoie la chaîne **"iPaF"**, son SMS sera valide et sa proposition de classement est :

1. Italie (I)
2. Portugal (P)
3. Allemagne (A)
4. France (F)

On se propose d'écrire un programme qui permet de gérer ce jeu télévisé.
Pour cela ce programme devra permettre :

**1)** de saisir les textes des SMS des **n** téléspectateurs (**n ≤ 5000**) ainsi que leurs numéros de téléphone. Les textes des SMS valides ainsi que les numéros des téléphones correspondants seront sauvegardés dans un fichier **"C:\SMS.dat"**.

**N.B : Le candidat n'est pas appelé à contrôler la saisie des numéros de téléphone.**

**2)** de former à partir du fichier **"SMS.dat"**, un tableau d'enregistrements intitulé **Foot**. Chaque enregistrement de ce tableau doit contenir les informations suivantes :

- Le **numéro** de téléphone d'un participant
- Le **classement** proposé par ce participant, c'est-à-dire les 4 lettres qui constituent son SMS
- Le **score** de ce participant, qui est déterminé en fonction de la proposition du téléspectateur comparée à la chaîne gagnante. La chaîne gagnante étant **"IFAP"** puisque le classement à la fin de cette coupe du monde est le suivant :

  1. Italie (I)
  2. France (F)
  3. Allemagne (A)
  4. Portugal (P)

Le score est calculé de la façon suivante :

- **100** points si les quatre lettres sont à la bonne position
- **50** points si seulement deux lettres sont à la bonne position
- **25** points si seulement une seule lettre est à la bonne position
- **0** point si aucune lettre n'est à la bonne position.

**3)** de créer un tableau **NT** contenant les numéros de téléphone (sans redondance) des participants ayant le score le plus élevé.

**N.B : Un téléspectateur peut envoyer plus d'un SMS pour augmenter ses chances de gagner.**

**4)** d'afficher le nom et le prénom du (ou des) gagnant(s), sachant que le nom et le prénom d'un téléspectateur, correspondant à un numéro de téléphone donné, sont supposés obtenus à partir d'un fichier nommé **"abonnes.dat"** fourni par une société de télécommunication, et dont la structure est la suivante :

- numéro de téléphone,
- nom
- prénom

**N.B : Le candidat n'est pas appelé à saisir le contenu du fichier "abonnes.dat".**

## Travail demandé

**1.** Analyser le problème en le décomposant en modules et déduire l'algorithme du programme principal qui permet de réaliser le traitement décrit précédemment.
**2.** Analyser chacun des modules envisagés précédemment et en déduire les algorithmes correspondants.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression. Les figures (schémas, arbres, tableaux de
> traces) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

**Correction session principale**

## Partie I

## Exercice n°1 : (2,5 points)

- **Lire (F1, E)** : Cette instruction est correcte.
- **Ecrire(F, ch)** : Cette instruction n'est pas correcte car *Ch* est de type *chaîne*, *F* de type *fent; les types ne sont pas compatibles*.
- **Pointer (F2,4)** : Cette instruction n'est pas correcte car la fonction *pointer* permet d'accéder à l'enregistrement n°4 du fichier F2, or F2 est de type texte et l'accès à ce fichier est séquentiel.
- **Ecrire (F1,E.age)** : Cette instruction n'est pas correcte car l'instruction *Ecrire* permet d'écrire dans un fichier la *totalité d'un enregistrement*, or *E.age* est un *champ* d'enregistrement.

## Exercice n°2 : (4 points)

**a)** Uₙ est défini à partir de Uₙ₋₁ et Uₙ₋₂, l'ordre de récurrence est donc **2**.

**b) Analyse :**

```
Def FN Det-rang (p,k : entier) : entier
Résultat = det-rang ← r
r = [U1 ← 2, U2 ← 1]        (*u2 : Uₙ₋₂ et u1 : Uₙ₋₁*)
    Si (p < 0) alors r ← -1
    sinon
        Si (p=u2) alors r ← 1
        Sinon
            si (p=u1) alors r ← 2
            Sinon
                r ← -1
                cpt ← 2
                Repeter
                    Cpt ← cpt+1
                    Un ←u1 + k*u2
                    U2 ← u1
                    U1 ← Un
                Jusqu'à (Un >=p)
                Si Un=p alors
                    r← cpt
                finsi
            Finsi
        Finsi
Fin def Det-rang
```

**c) Algorithme :**

```
(0) Debut Det_Rang
(1) U1 = 2
(2) U2 = 1              (*u2 : Uₙ₋₂ et u1 : Uₙ₋₁*)
(3) Lire(p)
(4) repeter
        lire(k)
    jusqu'à (k>0)
(5) Si (p < 0) alors r ← -1
    sinon
        Si (p=u2) alors r ← 1
        Sinon
            si (p=u1) alors r ← 2
            Sinon
                r ← -1
                cpt ← 2
                Repeter
                    Cpt ← cpt+1
                    Un ←u1 + k*u2
                    U2 ← u1
                    U1 ← Un
                    Si Un=p alors
                        r← cpt
                    finsi
                Jusqu'à (Un >=p)
            Finsi
        Finsi
(6) Fin Det_Rang
```

## Exercice n°3 : (3,5 points)

```
DEF Proc Convert-Bin-Hex (var nbin : entier ; var nbhex :chaine)
Resultat = écrire("la conversion de ", nbin,"en hexadécimal est : ", nbhex)
Nbhex = traitement
Traitement = [convch(nbin,nbinch)
    nbhex ← ''
    Nbint ← fn ajout-zero(nbinch)          (* nbint : nombre binaire auquel on a rajouté des 0
    1 ← long(nbint)
    Nbt ←1 div 4]                          nbt : nombre de tranches de 4 chiffres dans nbint*)
    Pour cpt de 1 à nbt faire
        Nbat ← souschaine(nbint, l-4*cpt+1,4)
        Val(nbat,bloc,e)
        Nbhex ← fn conv_bloc(bloc) + nbhex
    Finpour
Nbin = valid_bin(nbin)
Fin conv-bin-hex
```

**Tableau de déclaration des objets**

| Nom | Type/nature | Rôle |
|---|---|---|
| nbin | Variable / entier long | Nombre binaire |
| Nbhex,nbat,nbinch,nbint | Variable / chaîne | Nombre hexadécimal et variables intermédiaires |
| Bloc,e,dif,cpt,nbt,l | Variable / entier | Variables intermédiaires |

```
DEF PROC valid_Bin (var nbin : entierlong)
Résultat = nbin
Nbin = []
    Répéter
        Nbin = Donnée("donner un nb binaire")
        str(nbin,nbinch)   cpt ←0  valid ← vrai
        Répéter
            Cpt←cpt+1 Si non (nbinch[cpt] dans ['0','1']) alors valid ← faux
        Jusqu'à (non valid ou (cpt = long(nbinch)))
    Jusqu'à valid
Fin Valid_Bin
```

**Tableau de déclaration des objets**

| Nom | Type/nature | Rôle |
|---|---|---|
| valid | Variable / logique | Variable intermédiaire |
| nbinch | Variable / chaine | Variable intermédiaire |
| cpt | Variable / entier | Variable intermédiaire |

```
DEF FN ajout-zero (nbinch :chaine) : chaine
Resultat = ajout-zero ← nbint
Nbint = [nbint ← nbinch
    Dif ← long(nbinch) mod 4]
    Pour cpt de 1 à (4-dif) faire
        Nbint ← '0' + nbint
    FinPour
Fin ajout-zero
```

**Tableau de déclaration des objets**

| Nom | Type/nature | Rôle |
|---|---|---|
| nbint | Variable / chaine | Variables intermédiaires |
| dif,cpt | Variable / entier | Variables intermédiaires |

## Partie II

**Analyse du programme principal**

```
Nom : Jeu
Resultat = Les-gagnants
Les-gagnants = proc afficher(nt, fabonne)
nt = proc remplir-nt(foot, nt, nb-nt)
foot = proc remplir-foot(foot, fsms, nbsms)
(fsms, nbsms) = proc remplir-fsms(fsms, n, nbsms)
N = proc valider-n(n)
Fin jeu
```

**Tableau de déclaration des objets globaux**

| Objet | Nature / Type | Rôle |
|---|---|---|
| Fabonne | Fichier / fichAbonne | Fichier contenant les abonnés des différents opérateurs téléphoniques (fichier considéré comme saisi) |
| Nbsms | Variable / entier | Nombre de SMS valides (taille du fichier fsms) |
| Foot | Variable / TabFoot | Vecteur de nbsms enregistrements contenant pour chaque SMS reçu, le n° tel, la proposition du joueur (validée), son score |
| Fsms | Fichier / fichSms | Fichier d'enregistrements contenant tous les SMS validés pour ce jeu. |
| N,nb_nt | Variable / entier | Nombre maximum de sms pouvant être reçus pour le jeu (n <= 5000)<br>Nb_Nt : Nombre d'éléments dans le tableau NT |
| nt | Variable / TabNt | Vecteur de Nb_Nt entier long, représentant les numéros des téléphones des gagnants sans redondance. |
| Procédure afficher | Procédure | Affichage du nom des gagnants |
| Remplir-nt | Procédure | Remplissage du tableau NT |
| Remplir-foot | Procédure | Remplissage du tableau foot |
| Remplir-fsms | Procédure | Remplissage du fichier fsms et détermination du nombre de sms valides (nbsms) |
| Valider-n | Procédure | Validation du nombre maximum de sms pouvant être pris en charge par le jeu |

**Tableau de déclaration des nouveaux types**

| Nom |
|---|
| RecFoot = enregistrement<br>Numtel : entier long<br>Clas : chaîne de 4 caractères<br>Score : entier<br>Fin tab<br>TabNT = tableau[1..5000] d'entier longs<br>TabFoot = tableau [1..5000] de type recFoot<br>RecSms = enregistrement<br>Numtel : entier long<br>Clas : chaîne de 4 caractères<br>Fin RecSms<br><br>RecAbonne = enregistrement<br>Numtel : entier long<br>Nom: chaîne<br>Prenom : chaîne<br>Fin RecAbonne |

| FichSms = Fichier de type RecSms |
|---|
| FichAbonne = Fichier de type RecAbonne |

**Algorithme du programme principal**

```
0) Début Jeu
1) Proc valider-n (n)
2) Proc remplir-fsms(fsms,n,nbsms)
3) Proc remplir-foot(foot,fsms)
4) Proc remplir-NT(foot,nt,nb-nt)
5) Proc afficher(nt,fabonne)
6) Fin jeu
```

| Analyse de la procédure valider-n | Algorithme de la procédure valider-n |
|---|---|
| Def proc valider-n (var n : entier) | 0) Début valider-n (var n : entier) |
| Resultat      = n | 1) Répéter |
| n= [] | n = donnée |
| Répéter | 2) Jusqu'à n dans [1..5000] |
| n = donnée | 3) Fin valider-n |
| Jusqu'à n dans [1..5000] | |
| Fin valider-n | |

| Analyse de la procédure remplir-Fsms | Algorithme de la procédure remplir-Fsms |
|---|---|
| Def proc remplir- Fsms<br>(var fsms : fichsms ; n : entier ; var nbsms :entier) | 0) Début Proc remplir- Fsms<br>(var fsms : fichsms ; n : entier ; var nbsms :entier) |
| Resultat      = fsms-rempli | 1) init(fsms) |
| Fsms-rempli =<br>&nbsp;&nbsp;[init(fsms)<br>&nbsp;&nbsp;Nbsms ← 0] | 1) Nbsms ← 0 |
| Pour cpt de 1 à n faire | 3) Pour cpt de 1 à n faire |
| &nbsp;&nbsp;Nt = donnée('n° de téléphone') | &nbsp;&nbsp;Lire(Nt) |
| &nbsp;&nbsp;Cl : donnée('Classement') | &nbsp;&nbsp;Lire(Cl) |
| &nbsp;&nbsp;Si (long(cl) =4) alors | &nbsp;&nbsp;Si (long(cl) =4) alors |
| &nbsp;&nbsp;Début | &nbsp;&nbsp;Début |
| &nbsp;&nbsp;&nbsp;&nbsp;Si fn(valid-choix(cl)) alors | &nbsp;&nbsp;&nbsp;&nbsp;Pour j de 1 à 4 faire |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nbsms ← nbsms+1 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;cl[j] ← majus(cl[j]) FinPour |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Avec enreg-sms faire | &nbsp;&nbsp;&nbsp;&nbsp;Si fn(valid-choix(cl)) alors |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Numtel ← nt | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nbsms ← nbsms +1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clas ← cl | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Avec enreg-sms faire |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Finavec | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Numtel ← nt |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire(fsms,enregsms) | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Clas ← cl |
| &nbsp;&nbsp;&nbsp;&nbsp;finsi | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Finavec |
| &nbsp;&nbsp;Finsi | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire(fsms,enregsms) |
| Finpour | &nbsp;&nbsp;&nbsp;&nbsp;Finsi |
| Fermer(fsms) | &nbsp;&nbsp;finSi |
| Fin remplir-fsms | &nbsp;&nbsp;Finpour<br>4) Fermer(fsms) |

**Tableau de déclaration des objets locaux**

| Nom | Type/nature | Rôle |
|---|---|---|
| Enregsms | Variable / Recsms | Enregistrement contenant la participation d'un joueur |
| Cpt,j | Variable / Entier | Compteur |
| Cl | Variable / chaine[4] | Classement d'un joueur |
| Nt | Variable / entierlong | Numéro de téléphone d'un joueur |

| Analyse de la procédure init | Algorithme de la procédure init |
|---|---|
| Def proc Init (var fsms : fichsms) | 0) Début Proc Init (var fsms : fichsms ) |
| Resultat    = fsms-ouvert | 1) Associer (fsms, "c:\sms.dat") |
| Fsms-ouvert = associer(fsms, "c:\sms.dat")<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recréer(fsms) | 2) Recréer(fsms) |
| Fin init | 3) Fin init |

| Analyse de la fonction valid-choix | Algorithme de la fonction valid-choix |
|---|---|
| Def fn valid-choix (var c:ch4) : logique | Début fn valid-choix (var c:ch4) : logique |
| Resultat    = valid-choix ← ch-valid | 0) ch-valid ← vrai |
| Ch-valid = [ch-valid ← vrai] | 1) Si ((pos('T',c) = 0) ou (pos('F',c) = 0) ou |
| Si ((pos('T',c) = 0) ou (pos('F',c) = 0) ou | &nbsp;&nbsp;(pos('A',c) = 0) ou (pos('P',c) = 0) ou |
| &nbsp;&nbsp;(pos('A',c) = 0) ou (pos('P',c) = 0) ou | &nbsp;&nbsp;(long(c) <> 4)) alors |
| &nbsp;&nbsp;(long(c) <> 4)) alors | &nbsp;&nbsp;ch-valid← faux |
| &nbsp;&nbsp;ch-valid← faux | Finsi |
| Finsi | 2) valid-choix ← ch-valid |
| Fin valid-choix | 3) Fin valid-choix |

**Tableau de déclaration des objets locaux**

| Nom | Type/nature | Rôle |
|---|---|---|
| Ch-valid | logique | Validation d'un classement |
| Cpt | Variable / entier | Compteur |

| Analyse de la procédure remplir-foot | Algorithme de la procédure remplir-foot |
|---|---|
| Def proc remplir-foot<br>(var foot:tab; fsms:fichsms ; nbsms :entier) | Début proc remplir-foot<br>(var foot:tabFoot; fsms:fichsms) |
| Resultat      = foot-formé | 0) ouvrir(fsms) cpt ←0 |
| Foot-formé =<br>&nbsp;&nbsp;[ouvrir(fsms),cpt←0] | 1) Tantque (non fdf(fsms)) faire |
| Tantque (non fdf(fsms)) faire | &nbsp;&nbsp;Lire(fsms,enreg_Sms) |
| &nbsp;&nbsp;Lire(fsms,enreg_Sms) | &nbsp;&nbsp;Avec enreg_sms faire |
| &nbsp;&nbsp;Avec enreg_sms faire | &nbsp;&nbsp;&nbsp;&nbsp;Cpt ← cpt+1 |
| &nbsp;&nbsp;&nbsp;&nbsp;Cpt ← cpt+1 | &nbsp;&nbsp;&nbsp;&nbsp;Foot[cpt].numtel ← enregSMS.numtel |
| &nbsp;&nbsp;&nbsp;&nbsp;Foot[cpt].numtel ← enregSMS.numtel | &nbsp;&nbsp;&nbsp;&nbsp;Foot[cpt].clas ← enregSMS.clas |
| &nbsp;&nbsp;&nbsp;&nbsp;Foot[cpt].clas ← enregSMS.clas | &nbsp;&nbsp;&nbsp;&nbsp;Foot[cpt].score ← fn calcul- |
| &nbsp;&nbsp;&nbsp;&nbsp;Foot[cpt].score ← fn calcul- | score(enregSMS.clas) |
| score(enregSMS.clas) | &nbsp;&nbsp;FinAvec |
| &nbsp;&nbsp;FinAvec | &nbsp;&nbsp;FinTantque |
| FinTantque | 2) Fermer(fsms) |
| Fermer(fsms) | 3) Fin Remplir-foot |
| Fin Remplir-foot | |

**Tableau de déclaration des objets locaux**

| Nom | Type/nature | Rôle |
|---|---|---|
| Enreg_SMS | Variable / recSMS | Enregistrement du fichier Fsms |
| Cpt | Variable / entier | Compteur |

| Analyse de la fonction calcul-score | Algorithme de la fonction calcul-score |
|---|---|
| Déf fn calcul-score (c:ch4) : entier | Début fn calcul-score (c:ch4) : entier |
| Resultat      = (calcul-score ← total) | 0) total ← 0 |
| total = [total ← 0] | 1) Pour i de 1 à 4 faire |
| &nbsp;&nbsp;Pour i de 1 à 4 faire | &nbsp;&nbsp;Si c[i] = sol[i] alors |
| &nbsp;&nbsp;&nbsp;&nbsp;Si c[i] = sol[i] alors | &nbsp;&nbsp;&nbsp;&nbsp;Total ← total + 25 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Total ← total + 25 | &nbsp;&nbsp;Finsi |
| &nbsp;&nbsp;Finsi | &nbsp;&nbsp;Finpour |
| &nbsp;&nbsp;Finpour | 2) calcul-score ← total |
| Fin calculer-score | 3) fn calculer-score |

**Tableau de déclaration des objets locaux**

| Nom | Type/nature | Rôle |
|---|---|---|
| Sol | Constante = 'IFAP' | Classement final de la coupe du monde |
| I | Variable / entier | Compteur |
| Total | Variable / entier | Variable contenant le calcul du score d'un joueur |

| Analyse de la procédure remplir-NT | Algorithme de la procédure remplir-NT |
|---|---|
| Def proc remplir-NT<br>(foot :tabFoot ; VAR nt :tabNT ;VAR nb-nt :entier) | Début proc remplir-NT<br>(foot :tabFoot ; VAR nt :tabNT ; VAR nb-nt :entier) |
| Resultat      = affichage | 0) max ← recherche-max(foot, nbsms) |
| affichage = [max ← recherche-max(foot, nbsms) | 1) nb-nt ← 0 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;nb-nt ← 0] | 2) pour cpt de 1 à nbsms faire |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pour cpt de 1 à nbsms faire | &nbsp;&nbsp;Si foot[cpt].score = max alors |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Si foot[cpt].score = max alors | &nbsp;&nbsp;&nbsp;&nbsp;Si non existe(foot[cpt].numtel,nt,nb-nt) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Si non existe(foot[cpt].numtel,nt,nb-nt) | &nbsp;&nbsp;&nbsp;&nbsp;alors |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;alors | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ajouter-nt(foot[cpt].numtel,nt,nb- |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ajouter-nt(foot[cpt].numtel,nt,nb-nt) | nt) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;finsi | &nbsp;&nbsp;&nbsp;&nbsp;finsi |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;finPour | &nbsp;&nbsp;finPour |
| Fin Remplir-NT | 3) Fin Remplir-NT |

**Tableau de déclaration des objets locaux**

| Nom | Type/nature | Rôle |
|---|---|---|
| Recherche-max | fonction | Recherche du score maximum dans le tableau foot. |
| Cpt,max | Variable / entier | Compteur, score maximum obtenu par les participants |
| Existe | Fonction | Recherche de l'existence d'un numéro de téléphone dans le tableau NT |
| Ajouter | Procédure | Ajout d'un nouveau numéro de téléphone dans le tableau NT. |

| Analyse de la fonction recherche-max | Algorithme de la fonction recherche-max |
|---|---|
| Def fn  recherche-max<br>(foot :tab; nbsms :entier) :entier | Début fn  recherche-max<br>(foot :tabFoot; nbsms :entier) :entier |
| Resultat      = recherche-max ← maxnt | 0) Maxnt ← foot[1].score |
| maxnt = [maxnt ← foot[1].score] | 1) pour cpt de 2 a nbsms faire |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pour cpt de 2 a nbsms faire | &nbsp;&nbsp;si foot[cpt].score > maxnt alors |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;si foot[cpt].score > maxnt alors | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxnt ← foot[cpt].score |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;maxnt ← foot[cpt].score | &nbsp;&nbsp;finsi |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;finsi | 2) Finpour |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;finpour | 3) recherche-max ← maxnt |
| Fin Recherche-max | 4) Fin recherche-max |

**Tableau de déclaration des objets locaux**

| Nom | Type/nature | Rôle |
|---|---|---|
| Max-nt | Variable / entier | Score maximum dans le tableau foot |
| Cpt | Variable / entier | Compteur |

| Analyse de la fonction existe | Algorithme de la fonction existe |
|---|---|
| Def fn  existe<br>(num : entierlong ; nt :tabnt ; nb-nt :entier) : logique | Début fn  existe<br>(num : entierlong ; nt :tabnt ; nb-nt :entier) : logique |
| Resultat     = existe ← trouve | 0) trouve ← faux |
| trouve = [trouve ← faux ; cpt←0] | 1) cpt←0 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;si nb_nt <>0 alors | 2) si nb_nt <>0 alors |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Répéter | &nbsp;&nbsp;&nbsp;&nbsp;Répéter |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cpt ← cpt +1 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cpt ← cpt +1 |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Si nt[cpt] = num alors trouve ← vrai | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Si nt[cpt] = num alors trouve ← vrai |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;finsi | &nbsp;&nbsp;&nbsp;&nbsp;finsi |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Jusqu'à ((trouve) ou (cpt=nb-nt)) | &nbsp;&nbsp;&nbsp;&nbsp;Jusqu'à ((trouve) ou (cpt=nb-nt)) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Existe ← trouve | &nbsp;&nbsp;&nbsp;&nbsp;Existe ← trouve |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sinon | &nbsp;&nbsp;Sinon |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Existe ← faux | &nbsp;&nbsp;&nbsp;&nbsp;Existe ← faux |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Finsi | &nbsp;&nbsp;finsi |
| Fin existe | 3) Fin existe |

**Tableau de déclaration des objets locaux**

| Nom | Type/nature | Rôle |
|---|---|---|
| Trouve | Variable / logique | Variable intermédiaire |
| Cpt | Variable / entier | Compteur |

| Analyse de la procédure ajouter-nt | Algorithme de la procédure ajouter-nt |
|---|---|
| Def proc  ajouter-nt<br>(num : entierlong ; var nt :tabnt ; var nb-nt :entier) | Début proc  ajouter-nt<br>(num : entierlong ; var nt :tabnt ; var nb-nt :entier) |
| Resultat      = (nt,nb-nt) | 0) nb-nt ← nb-nt +1 |
| (nt,nb-nt) = [nb-nt ← nb-nt +1] | 1) Nt[nb-nt] ← num |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nt[nb-nt] ← num | 2) Fin ajouter-nt |
| Fin ajouter-nt | |

| Analyse de la procédure Afficher | Analyse de la procedure Afficher |
|---|---|
| Def proc Afficher<br>(nt : Tabnt; fabonne : fichabonne) | Debut procédure Afficher<br>(nt : Tabnt; fabonne : fichabonne) |
| Resultat      = affichage | 0) associer(fabonne, "c:\abonnes.dat"), |
| affichage =<br>&nbsp;&nbsp;[associer(fabonne, "c:\abonnes.dat")] | 1) Pour cpt de 1 à nb-nt faire |
| &nbsp;&nbsp;Pour cpt de 1 à nb-nt faire | &nbsp;&nbsp;ouvrir(FAbbone) |
| &nbsp;&nbsp;&nbsp;&nbsp;ouvrir(FAbbone) | &nbsp;&nbsp;trait← faux |
| &nbsp;&nbsp;&nbsp;&nbsp;trait← faux | &nbsp;&nbsp;Tant que non ((trait) ou fin-fichier(fabonne)) faire |
| &nbsp;&nbsp;&nbsp;&nbsp;Tant que non ((trait) ou fin-fichier(fabonne)) faire | &nbsp;&nbsp;&nbsp;&nbsp;Lire (fabonne, enreg_fabonne) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Lire (fabonne, enreg_fabonne) | &nbsp;&nbsp;&nbsp;&nbsp;Si enreg_fabonne.numtel = |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Si enreg-fabonne.numtel = nt[cpt] alors | nt[cpt] alors |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire( enreg-fabonne.nom) | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire( enreg-fabonne.nom) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire(enreg-fabonne.prenom) | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ecrire(enreg- |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Trait ← vrai | fabonne.prenom) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Finsi | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Trait ← vrai |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Fintantque | &nbsp;&nbsp;&nbsp;&nbsp;Finsi |
| &nbsp;&nbsp;&nbsp;&nbsp;FinPour | &nbsp;&nbsp;Fintantque |
| &nbsp;&nbsp;&nbsp;&nbsp;Fermer(fabonne) | &nbsp;&nbsp;Finpour |
| fin afficher | 2) Fermer(fabonne)<br>3) fin afficher |

**Tableau de déclaration des objets locaux**

| Nom | Type/nature | Rôle |
|---|---|---|
| trait | Variable / logique | Variable intermédiaire |
| Cpt | Variable / entier | Compteur |
| Enreg-fabonne | Variable / recabonne | Enregistrement du fichier fabonne |
