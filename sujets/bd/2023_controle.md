---
subject: Systèmes et Technologies de l'Informatique (STI) — Bases de données
section: Sciences de l'informatique
year: 2023
session: Contrôle
coefficient: 1.8
duree: 3h
pages: 12
---

# Exercice N°1 (2 points)

Pour chacune des questions ci-dessous, mettre une croix (**X**) dans la case correspondante à la réponse correcte.

**Important** : Pour chaque question, toute réponse comportant plus d'une croix est considérée erronée.

**1)** En HTML5, la liste à puces est définie par la paire de balises :

- ☐ `ul` et `li`
- ☐ `ol` et `li`
- ☐ `ul` et `ol`

**2)** Soit l'instruction HTML5 suivante :

```html
<............ = "mesStyles.css" rel = "stylesheet" type = "text/css" >
```

La balise et l'attribut permettant de compléter cette instruction et de la rendre correcte sont :

- ☐ `link` et `src`
- ☐ `link` et `href`
- ☐ `a` et `href`

**3)** En JavaScript, l'appel de la fonction **f1** non paramétrée, s'écrit :

- ☐ `function f1();`
- ☐ `call f1();`
- ☐ `f1();`

**4)** En JavaScript, l'instruction qui permet d'afficher le message « Bonjour » est :

- ☐ `echo("Bonjour");`
- ☐ `print("Bonjour");`
- ☐ `alert("Bonjour");`

**5)** En PHP, la fonction qui permet de retourner le nombre de lignes d'une requête de sélection est :

- ☐ `mysql_fetch_row()` {ou équivalent `mysqli_fetch_row()`}
- ☐ `mysql_affected_rows()` {ou équivalent `mysqli_affected_rows()`}
- ☐ `mysql_num_rows()` {ou équivalent `mysqli_num_rows()`}

**6)** En PHP, la fonction `isset($a)` permet de vérifier que la variable `$a` :

- ☐ est définie
- ☐ est de type booléen
- ☐ est de type set

**7)** La règle CSS permettant d'appliquer la couleur de fond bleu à tous les éléments **h6** est :

- ☐ `all.h6 { background-color : blue ; }`
- ☐ `h6 { background-color : blue ; }`
- ☐ `*h6 { background-color : blue ; }`

**8)** Soit la balise HTML5 suivante :

```html
<p class = "bloc" > mon paragraphe </p>
```

La règle CSS permettant d'aligner le paragraphe « mon paragraphe » au centre est :

- ☐ `bloc { text-align : center ; }`
- ☐ `#bloc { text-align : center ; }`
- ☐ `.bloc { text-align : center ; }`

# Exercice N°2 (3 points)

Compléter la colonne « Réponse » du tableau ci-dessous en écrivant le mot correspondant à chaque tirage, en respectant la casse.

**N.B.** : La casse est significative.

| N° | Tirage | Description | Réponse |
|---|---|---|---|
| 1 | MOPETRP | Une méthode du langage JavaScript affichant une boîte de dialogue avec une zone de saisie. | ................ |
| 2 | FEROTOU | Un élément HTML5 qui permet de représenter le pied de page. | ................ |
| 3 | GERLSNT | Une fonction du langage PHP qui permet de retourner la longueur d'une chaîne de caractères. | ................ |
| 4 | QEUIUNY | Une contrainte SQL qui permet d'imposer l'unicité des valeurs d'une colonne. | ................ |
| 5 | HTKCECQ | Une clause SQL qui permet de préciser une condition. | ................ |
| 6 | TRUNCMI | Une méthode du langage JavaScript qui permet de supprimer les espaces au début et à la fin d'une chaîne de caractères. | ................ |

# Exercice N°3 (7.5 points)

Afin de gérer la publication et l'évaluation des livres électroniques (ebook), on se propose de concevoir une base de données respectant les règles de gestion suivantes :

| Règles de gestion | |
|---|---|
| **R1** | Un ebook est rédigé par un seul auteur. |
| **R2** | Un auteur peut rédiger plusieurs ebook. |
| **R3** | Un évaluateur ne peut évaluer le même ebook qu'une seule fois. |
| **R4** | Un ebook peut être évalué par plusieurs évaluateurs. |

Ci-dessous, la représentation graphique de cette base de données conformément aux règles de gestion citées.

[Figure : représentation graphique de la base de données — quatre entités reliées par des cardinalités :
**Evaluateur** (idEval, nomPrenEval, telEval) —1(…)**∞**— **Evaluation** (idEval#, isbn#, dateEval, noteEval) —**∞**(…)1— **Ebook** (isbn, titre, datePub, url, prix, idAut#) —**∞**(…)1— **Auteur** (idAut, nomPrenAut, telAut, mailAut). Les cardinalités « ∞ » figurent côté Evaluation pour le lien avec Evaluateur, côté Evaluation pour le lien avec Ebook et côté Ebook pour le lien avec Auteur ; les « 1 » figurent côté Evaluateur, côté Ebook et côté Auteur.]

Les champs des tables de la base sont décrits dans les tableaux suivants :

| Champ | Description |
|---|---|
| idEval | Identifiant d'un évaluateur. |
| nomPrenEval | Nom et prénom d'un évaluateur. |
| telEval | Numéro de téléphone d'un évaluateur. |
| dateEval | Date d'évaluation d'un ebook. |
| noteEval | Note d'évaluation attribuée par un évaluateur à un ebook (de 1 à 5). |
| isbn | Identifiant d'un ebook. |
| titre | Titre d'un ebook. |
| datePub | Date de publication d'un ebook. |
| url | Lien de téléchargement d'un ebook. |
| prix | Prix de vente d'un ebook. |
| idAut | Identifiant d'un auteur. |
| nomPrenAut | Nom et prénom d'un auteur. |
| telAut | Numéro de téléphone d'un auteur. |
| mailAut | Adresse mail d'un auteur. |

**Important** : À chaque représentation textuelle demandée, indiquer les clés primaires et étrangères.

## Partie 1 : Interprétation de la représentation graphique

**1)** L'administrateur du site se propose de classifier les évaluateurs selon une spécialité (Exemples : informatique, mathématique, biologie, etc.).

Pour ce faire, il ajoute une nouvelle table nommée **Spécialité** composée des champs suivants :

- **idSpec** : identifiant d'une spécialité ;
- **libSpec** : libellé d'une spécialité ;
- **descSpec** : description d'une spécialité.

Il ajoute aussi une nouvelle règle de gestion **R5** : Un évaluateur admet une seule spécialité et une spécialité concerne plusieurs évaluateurs.

Donner la représentation textuelle de la nouvelle table **Spécialité** et de la table **Evaluateur** tout en y apportant les modifications nécessaires.

**2)** La règle de gestion **R1** devient : Un ebook peut être rédigé par plusieurs auteurs.

Donner la représentation textuelle de la table **Ebook** en y apportant les modifications nécessaires, ainsi que celle de toute nouvelle table indispensable.

**3)** L'administrateur du site constate qu'un auteur possède une seule adresse mail, or en réalité, un auteur possède plusieurs adresses mail et une adresse mail est propre à un seul auteur.

Pour remédier à cette situation, l'administrateur ajoute une nouvelle table nommée **Adresse**.

Proposer une représentation textuelle des tables **Auteur** et **Adresse**.

**4)** L'administrateur du site se propose de modifier la règle de gestion **R3** afin qu'un évaluateur puisse évaluer le même ebook plusieurs fois à des dates différentes.

Proposer une nouvelle représentation textuelle de la table **Evaluation** en y apportant les modifications nécessaires.

## Partie 2 : Programmation web

Ci-après, on présente deux éléments relatifs à un site web permettant la gestion des auteurs.

- **1er élément** : un aperçu d'une page nommée **ajoutAuteur.html**, contenant un formulaire pour l'ajout d'un auteur à la base de données. Sachant que :
  - la largeur des zones de saisie des champs **Identifiant** et **Téléphone** est égale à **120 px**,
  - la largeur des zones de saisie des champs **Nom-prénom** et **Mail** est égale à **250 px**,
  - le style de bordure de toutes les zones de saisie est **solid**.
- **2ème élément** : un contenu d'une feuille de style CSS, nommée **mesStyles.css**, liée à la page **ajoutAuteur.html** (les deux fichiers sont situés dans un même dossier).

[Figure : aperçu de la page **ajoutAuteur.html** — titre « Ajout d'un auteur » suivi de quatre champs de saisie : Identifiant (zone courte), Nom-prénom (zone large), Téléphone (zone courte), Mail (zone large), puis un bouton « Ajouter ».]

[Figure : contenu de la feuille **mesStyles.css** :

```css
.bordure     { border-style : solid ; }
.saisie      { width : 250px ;
               border-style : solid ; }
#saisieNom   { width : 250px ; }
#idAut, #tel { width : 120px ; }
```

]

### A. Pour chacune des situations suivantes répondre par **V** si la déclaration HTML5 proposée répond à la situation donnée, ou **F** dans le cas contraire.

**Important** : Toute case vide ou comportant une réponse autre que **V** ou **F** est considérée erronée.

**1)** Mettre en forme la zone de saisie relative au champ **Identifiant** conformément à l'aperçu.

- ☐ V — `<input type = "text" id = "idAut" name = "idAut" class = "bordure"/>`
- ☐ F — `<input type = "text" id = "idAut" name = "idAut" class = "saisie"/>`
- ☐ `<input type = "text" id = "idAut" name = "idAut"/>`

**2)** Mettre en forme la zone de saisie relative au champ **Nom-prénom** conformément à l'aperçu.

- ☐ `<input type = "text" id = "nomPren" name = "nomPren" class = "bordure"/>`
- ☐ `<input type = "text" id = "saisieNom" name = "nomPren" class = "bordure"/>`
- ☐ `<input type = "text" id = "nomPren" name = "nomPren" class = "saisie"/>`

**3)** Mettre en forme la zone de saisie relative au champ **Téléphone** conformément à l'aperçu.

- ☐ `<intput type = "tel" id = "telephone" name = "telephone" class = "bordure"/>`
- ☐ `<intput type = "tel" id = "telephone" name = "telephone" class = "saisie"/>`
- ☐ `<intput type = "tel" id = "telephone" name = "telephone"/>`

# Exercice N°4 (7.5 points)

Afin de gérer les séismes, l'Institut National de la Météorologie utilise une application nommée **SeismicSTAT** basée sur une base de données dont la représentation graphique est la suivante :

[Figure : représentation graphique de la base de données — quatre entités reliées par des cardinalités :
**Seisme** (dateSeisme, codeLieu#, magnitude) —**∞**(…)1— **LieuSeisme** (codeLieu, latitude, longitude, codeVille#) —**∞**(…)1— **Ville** (codeVille, nomVille, codePays#) —**∞**(…)1— **Pays** (codePays, nomPays). Les cardinalités « ∞ » figurent côté Seisme, côté LieuSeisme et côté Ville ; les « 1 » figurent côté LieuSeisme, côté Ville et côté Pays.]

Les champs des tables de la base sont décrits dans les tableaux suivants :

| Champ | Description |
|---|---|
| dateSeisme | Date d'un séisme. |
| magnitude | Magnitude d'un séisme. |
| codeLieu | Code d'un lieu. |
| latitude | Latitude d'un lieu. |
| longitude | Longitude d'un lieu. |
| codeVille | Code d'une ville. |
| nomVille | Nom d'une ville. |
| codePays | Code d'un pays. |
| nomPays | Nom d'un pays. |

## I- Interprétation des requêtes SQL

Pour chacune des requêtes SQL suivantes, choisir parmi les interprétations proposées celle qui correspond à la requête.

**1)** `SELECT nomVille, latitude, longitude FROM LieuSeisme L, Ville V WHERE L.codeVille = V.codeVille AND latitude > 34 ;`

Le système affiche :

- ☐ pour chaque ville, son nom, sa latitude et sa longitude, la latitude étant strictement supérieure à 34.
- ☐ pour chaque lieu, son nom, sa latitude et sa longitude, la latitude étant supérieure ou égale à 34.
- ☐ pour chaque ville, son nom, sa latitude et sa longitude, la latitude étant supérieure ou égale à 34.

**2)** `SELECT nomPays FROM Pays P, Ville V WHERE P.codePays = V.codePays AND nomVille = "Alicante" ;`

Le système affiche :

- ☐ les noms des pays dans lesquels se trouve la ville Alicante.
- ☐ le nom du pays dans lequel se trouve la ville Alicante.
- ☐ le nom de la ville Alicante.

**3)** `SELECT nomPays, COUNT(dateSeisme) FROM Pays P, Ville V, LieuSeisme L, Seisme S WHERE P.codePays = V.codePays AND V.codeVille = L.codeVille AND L.codeLieu = S.codeLieu GROUP BY nomPays ;`

Le système affiche :

- ☐ le nombre de séismes subis par le pays dont le nom est saisi par l'utilisateur.
- ☐ pour chaque pays, son nom suivi du nombre de ses villes.
- ☐ pour chaque pays, son nom suivi du nombre de séismes qu'il a subis.

**4)** Soit la requête SQL suivante :

```sql
SELECT codeVille, COUNT(S.codeLieu) FROM LieuSeisme L, Seisme S
WHERE L.codeLieu = S.codeLieu GROUP BY codeVille ;
```

En exécutant cette requête, le système affiche :

- ☐ pour chaque ville, son code suivi du nombre de séismes qu'elle a subi.
- ☐ les codes des villes, suivis du nombre total des lieux ayant subi un séisme.
- ☐ pour chaque ville, son code suivi du nombre total des séismes enregistrés dans le pays.

## II- Définition et Manipulation des données

### A. Écrire les requêtes SQL permettant de répondre aux questions suivantes :

**1)** Quels sont les séismes enregistrés dans la ville ayant le code **AFN324** ? On affichera les champs dateSeisme, codeLieu et magnitude.

**2)** Quels sont les séismes du pays ayant le code **IDN** ? On affichera les champs dateSeisme, magnitude, latitude, longitude et nomVille.

**3)** Quels sont les séismes dont la magnitude est strictement supérieure à **6.9** ? On affichera les champs dateSeisme, magnitude et nomVille. La liste sera triée dans l'ordre décroissant de la magnitude.

**4)** Quels sont les séismes enregistrés durant l'année **2022** ? On affichera les champs dateSeisme, magnitude, nomVille et codePays.

**5)** Quel est le nombre de séismes enregistrés pour chaque ville du pays ayant le code **IDN** ? On affichera le champ nomVille suivi du nombre de séismes.

**6)** Quels sont les séismes dont la magnitude est maximale ? On affichera les champs dateSeisme, magnitude, nomVille et codePays.

**7)** Quelles sont les villes ayant enregistré au moins **3** séismes dont la magnitude est strictement supérieure à **6** ? On affichera le champ codeVille suivi du nombre de séismes.

### B. Écrire les requêtes SQL permettant de répondre aux situations suivantes :

**1)** L'administrateur de la base de données se propose d'ajouter à la table **Seisme** un nouveau champ nommé **degat** de type chaîne de 100 caractères.

**2)** Afin d'alléger la base de données, l'administrateur se propose de supprimer les séismes dont la magnitude est strictement inférieure à **3.5** car ils ne sont pas ressentis.

**3)** L'administrateur se propose de corriger une erreur de saisie signalée. Il s'agit de la valeur de la longitude du lieu du séisme ayant le code **ZGP123**. La valeur correcte est **25.12** au lieu de **52.12**.

**4)** L'administrateur se propose d'ajouter une nouvelle ville nommée **Hatay**, ayant comme code **AFN223** et appartenant au pays dont le code est **TUR**.
