---
subject: Systèmes et Technologies de l'Informatique (STI) — Bases de données
section: Sciences de l'informatique
year: 2024
session: Principale
coefficient: 1.8
duree: 3h
pages: 14
---

# Exercice 1 : QCM (2 points)

*Énoncé de l'exercice N°1 : pages 1 et 2.*

Pour chacune des questions suivantes, relever la bonne réponse.

**1)** En se référant au code HTML ci-dessous :

```html
<a href="http://www.programming.info">Suivez le lien</a>
```

Le terme **href** est :

- ☐ un attribut.
- ☐ une valeur.
- ☐ un élément.

**2)** En se référant au code PHP ci-dessous :

```php
$X = (int)2.99 ;
```

La valeur de la variable **$X** est :

- ☐ NULL.
- ☐ 2.
- ☐ 3.

**3)** En langage PHP, pour afficher le nombre d'éléments du tableau **$A**, on utilise l'instruction :

- ☐ `echo(count($A));`
- ☐ `echo(num_rows($A));`
- ☐ `echo(array($A));`

**4)** En se référant au code CSS ci-dessous :

```css
#cercle {color: green;}
```

Le terme **#cercle** est :

- ☐ une propriété.
- ☐ une valeur.
- ☐ un sélecteur.

**5)** En langage CSS, pour faire pivoter un élément de 45 degrés, on utilise la déclaration :

- ☐ `translate : rotate(45deg) ;`
- ☐ `transform : rotate(45deg) ;`
- ☐ `rotate : transform(45deg) ;`

**6)** En langage JavaScript, l'exécution de l'instruction `alert("1" + "2")` affiche :

- ☐ 3.
- ☐ 12.
- ☐ une erreur.

**7)** En langage JavaScript, pour afficher l'année à 4 chiffres d'un objet Date **D**, on utilise l'instruction :

- ☐ `alert(D.getDate()) ;`
- ☐ `alert(D.setFullYear()) ;`
- ☐ `alert(D.getFullYear()) ;`

**8)** En langage JavaScript, l'exécution de l'instruction `parseFloat("12.5")` renvoie :

- ☐ 12.
- ☐ 12.5.
- ☐ NaN.

# Exercice 2 : Bases de données — HippicTeams (5 points)

*Énoncé de l'exercice N°2 : page 11 (annexe). HippicTeams est une association qui regroupe des amateurs de chevaux. Elle organise des compétitions hippiques mensuelles comportant plusieurs courses qui se déroulent au cours d'une même journée.*

En se référant à la représentation graphique de la base de données figurant à la page 11 et à la description des champs qui l'accompagne.

## 1ère Partie : Interprétation de la base de données

**1)** Mettre une croix (**X**) dans la colonne **"Vrai"** ou dans la colonne **"Faux"** :

| Proposition | Vrai | Faux |
|---|---|---|
| a. Un propriétaire peut posséder plusieurs chevaux. | | |
| b. Une course peut être associée à plusieurs compétitions. | | |
| c. Les courses d'une compétition peuvent se dérouler à des dates différentes. | | |
| d. Un cheval participe uniquement à une seule compétition. | | |
| e. Le rang d'un cheval, enregistré dans la table **Resultat**, correspond à son classement dans une course. | | |

**2)** Compléter le tableau ci-dessous :

| Contrainte d'intégrité | Type | Champ(s) |
|---|---|---|
| a. Chaque cheval est associé à un propriétaire. | ...... | ...... |
| b. ...... | Contrainte de domaine | rang |
| c. Un cheval ne peut avoir qu'un seul résultat par course. | ...... | ...... |

## 2ème Partie : Extension et modification de la base de données

> **Important :** en cas de nécessité d'ajout de nouvelles tables, indiquer les clés primaires et les clés étrangères.

**1)** La console de l'application gestionnaire du club permet de gérer la copropriété des chevaux : un cheval peut appartenir, à une date donnée, à un ou plusieurs propriétaires. Aussi, un propriétaire peut posséder un ou plusieurs chevaux.

Donner la représentation textuelle des tables **Proprietaire** et **Cheval** et proposer une nouvelle table permettant de gérer la copropriété des chevaux.

**2)** On ajoute la règle de gestion **R** : *Les courses d'une même compétition commencent à des horaires différents.*

Exemple d'insertion dans la table **Course** *(idCourse, heureCourse, distance, idComp)* :

```
C2 | 14:15 | 1600 | H23
C3 | 14:15 | 3200 | H23
```

Donner la représentation textuelle des tables **Course** et **Resultat** permettant de respecter la règle **R**.

# Exercice 3 : Bases de données — Gestion_Barrage (13 points)

*Énoncé de l'exercice N°3 : pages 12, 13 et 14 (annexes). Dans le cadre de la gestion des ressources hydrauliques, on dispose d'un site web qui diffuse les données des barrages des différentes régions de la Tunisie.*

## 1ère Partie : Gestion de la base de données

### I. Interprétation des requêtes

Extrait des tables **Vanne** *(idVan, etatVan, idBar)* :

| idVan | etatVan | idBar |
|---|---|---|
| 101 | 1 | 1 |
| 102 | 0 | 2 |
| 103 | 1 | 1 |
| 104 | 0 | 3 |

Extrait des tables **Capteur** *(idCapt, refCapt, idVan)* :

| idCapt | refCapt | idVan |
|---|---|---|
| 1 | CapteurDeFlux-500 | 101 |
| 2 | AquaSense-2000 | 102 |
| 3 | DeltaNiveau-2000 | 103 |
| 4 | SmartFlowMeter-600 | 104 |
| 5 | DébitMètre-800 | 102 |

**1)** Donner le résultat de la requête **R** suivante :

```sql
SELECT idVan, etatVan FROM Vanne
WHERE idVan IN (SELECT idVan FROM Capteur WHERE refCapt LIKE "D%") ;
```

**2)** En déduire le rôle de la requête **R**.

**3)** Écrire une requête SQL équivalente à la requête **R** sans utiliser **IN**.

### II. Manipulation des données et de la structure de la base

**A-** Écrire les requêtes SQL permettant :

**1)** d'afficher les identifiants des vannes ouvertes du barrage d'identifiant 5.

**2)** d'afficher les identifiants et les références des capteurs qui ont généré des alertes de degré critique et dont le statut n'est pas résolu.

**3)** d'afficher, pour chaque barrage, son identifiant, son nom ainsi que le nombre de vannes qu'il possède.

**4)** d'afficher, sans répétition, les identifiants et les noms des barrages susceptibles de subir une crue (niveau d'eau supérieur à 90% de la hauteur du barrage) pendant le mois en cours de l'année 2024.

**5)** d'afficher les identifiants, les références et la dernière date de mesure des capteurs dont la dernière mesure a été effectuée avant le 15 février 2024.

**B-** Écrire les requêtes SQL permettant :

**1)** de supprimer toutes les alertes ayant un statut **"R"**.

**2)** Un dysfonctionnement du capteur d'identifiant 4 a été constaté : diminuer de 2 unités les mesures enregistrées par ce capteur entre le 29 janvier 2024 et le 02 février 2024.

**3)** de créer la table **Categorie** définie comme suit : **idCat** entier et clé primaire, **nomCat** chaîne de 50 caractères maximum.

**4)** de restreindre le champ **nomCat** aux valeurs *"débit"*, *"pression"* et *"température"*.

**5)** d'assurer la relation entre les tables **Capteur** et **Categorie** en ajoutant le champ **idCat** comme clé étrangère dans la table **Capteur**.

## 2ème Partie : Programmation Web

### I. Analyse et interprétation du code HTML

*Basé sur la Figure3 de la page 13 (extrait du code de la page "index.html").*

**1)** La ligne N° 9 du code HTML est : `<body onclick = "demarrage()">`. Par quelle propriété d'événement faut-il remplacer **onclick** pour que la fonction **demarrage()** soit appelée dès le chargement de la page ?

**2)** La ligne N° 11 du code HTML est : `<img id="img" src="img/tunisie.bmp" alt="Carte Tunisie">`. Que représente le terme **img** de la valeur de l'attribut **src** ?

**3)** La ligne N° 12 du code HTML est : `<div class="zone" id="b1" onmouseover = "barrage(1)"></div>`. Quand est-ce que l'appel de la fonction **barrage(1)** se déclenche-t-il ?

**4)** La ligne N° 16 du code HTML est : `<form action="details.php" method="post" target="_blank">`. Quel est le rôle de l'expression **target="_blank"** ?

**5)** La ligne N° 17 du code HTML est : `<input type="text" name="info1" id="info1" hidden>`. Quel est le rôle de l'attribut **hidden** ?

### II. Analyse et interprétation du code CSS

*Basé sur les Figure3 de la page 13 et Figure5 de la page 14 (extrait du fichier "mesStyles.css").*

| Etiquette | Description | Proposition |
|---|---|---|
| ① | Valeur permettant d'afficher les éléments de la classe **carte** conformément à leurs positions spécifiées. | `none` / `inline-block` |
| ② | Déclaration permettant d'afficher les boîtes de la classe **zone** sous forme circulaire. | `border-radius : 50%` / `border-width : thin` |
| ③ | Déclaration permettant d'afficher en gras le contenu de l'élément ayant l'identifiant **"affichage"**. | `font-weight : bold` / `font-family : bold` |

### III. Analyse et interprétation du code JavaScript

*Basé sur la Figure4 de la page 13 (extrait du fichier "controles.js").*

**1)** Compléter le tableau ci-dessous :

| Variable | Portée (locale ou globale) |
|---|---|
| debut | |
| fin | |

**2)** Donner le rôle de chaque instruction suivante :

- Ligne N° 8 : `fin = lesBarrages.indexOf("#" , debut) ;`
- Ligne N° 12 : `unBarrage = lesBarrages.substr(debut , fin - debut) ;`
- Ligne N° 18 : `document.getElementById("info2").innerHTML = infoBarrage ;`

### IV. Analyse et interprétation du code PHP

*Basé sur la Figure6 de la page 14 (extrait du fichier "details.php"). Mettre une croix (**X**) dans la case de la bonne réponse.*

**1)** Quel est le comportement du script dans le cas où le fichier **"connexion.php"**, appelé à la ligne N° 2, est inexistant ?

- ☐ Une erreur est générée et le script s'arrête.
- ☐ Une erreur est générée et le script continue à s'exécuter.
- ☐ Le script s'exécute avec les paramètres de connexion par défaut.

**2)** Etant donné qu'au niveau de la ligne N° 7 la variable **$nomBarrage** peut contenir un nom de barrage comportant le caractère **'_'** (comme *"Sidi_Salem"*), quelle instruction faut-il ajouter à la ligne N° 8 pour remplacer chaque caractère **'_'** de la variable **$nomBarrage** par un espace ?

- ☐ `$nomBarrage = str_replace('_',' ',$nomBarrage) ;`
- ☐ `$nomBarrage = strcmp('_',' ') ;`
- ☐ `$nomBarrage = substr( $nomBarrage, strpos($nomBarrage,'_'), strlen($nomBarrage) );`

**3)** Quel est le comportement du script en cas d'erreur syntaxique dans la requête SQL de la ligne N° 9 ?

- ☐ Le script affiche le message *"Problème de connexion"* et s'arrête.
- ☐ Le script affiche le message *"Requête erronée"* et s'arrête.
- ☐ Le script affiche le message *"Barrage non existant"* et s'arrête.

**4)** Quel est le comportement du script si on modifie l'instruction de la ligne N° 13 comme indiqué ci-dessous ?

```php
{$message = $lig[0]." * ".$lig[1]." * ".$lig[2] ;}
```

- ☐ Le script génère une erreur de syntaxe et s'arrête.
- ☐ Le script génère une erreur de syntaxe puis affiche le message *"Barrage non existant"*.
- ☐ Le script ne modifie pas son comportement car il est possible d'accéder aux éléments du tableau résultat soit par leurs noms, soit par leurs indices.

---

# Annexe de l'exercice 2 — page 11 : Représentation graphique de la base de données

**HippicTeams** est une association qui regroupe des amateurs de chevaux. Elle organise des compétitions hippiques mensuelles comportant plusieurs courses qui se déroulent au cours d'une même journée.

> [Figure-MCD : schéma relationnel de la base "HippicTeams" : **Proprietaire** (idProp, nomProp, telProp) reliée 1→∞ à **Cheval** (idCheval, nomCheval, idProp#) ; **Cheval** reliée 1→∞ à **Resultat** (idCourse#, idCheval#, rang, temps) ; **Resultat** reliée ∞→1 à **Course** (idCourse, heureCourse, distance, idComp#) ; **Course** reliée ∞→1 à **Competition** (idComp, nomComp, date)]

Les champs des tables sont décrits comme suit :

| Champ | Description |
|---|---|
| idProp | Identifiant du propriétaire d'un cheval. |
| nomProp | Nom du propriétaire. |
| telProp | Numéro de téléphone du propriétaire. |
| idCheval | Identifiant d'un cheval. |
| nomCheval | Nom d'un cheval. |
| idComp | Identifiant d'une compétition. |
| nomComp | Nom d'une compétition. |
| date | Date de déroulement d'une compétition. |
| idCourse | Identifiant d'une course. |
| heureCourse | Heure de début d'une course. |
| distance | Distance à parcourir dans une course, exprimée en mètre. |
| rang | Classement d'un cheval dans une course (entier strictement positif). |
| temps | Temps réalisé par un cheval dans une course, exprimé en seconde. |

# Annexe de l'exercice 3 — page 12 : Énoncé et représentation textuelle

Dans le cadre de la gestion des ressources hydrauliques, on dispose d'un site web qui diffuse les données des barrages des différentes régions de la Tunisie. Ces informations sont disponibles sur une cartographie interactive (voir **Figure1** et **Figure2** de la page 13) qui permet d'afficher pour chaque barrage choisi son nom, sa superficie et éventuellement d'autres informations supplémentaires enregistrées dans la base de données **"Gestion_Barrage"**.

Généralement, un barrage est équipé de plusieurs vannes qui sont contrôlées par des capteurs permettant de collecter des informations telles que le débit, la pression et la température.

La base de données **"Gestion_Barrage"** est décrite par la représentation textuelle simplifiée ci-dessous :

> - **Barrage** (<u>idBar</u>, nomBar, volume, hauteur, superficie)
> - **NiveauEau** (<u>dateNiv, idBar#</u>, niveau)
> - **Vanne** (<u>idVan</u>, etatVan, idBar#)
> - **Capteur** (<u>idCapt</u>, refCapt, idVan#)
> - **Mesure** (<u>idMes</u>, valMes, dateMes, idCapt#)
> - **Alerte** (<u>idAlert</u>, degAlert, statAlert, idMes#)

Les champs des tables sont décrits dans le tableau suivant :

| Champ | Description et type |
|---|---|
| idBar | Identifiant d'un barrage, de type entier. |
| nomBar | Nom d'un barrage, de type chaîne de caractères. |
| volume | Capacité maximale d'un barrage exprimée en million m³, de type réel. |
| hauteur | Hauteur d'un barrage exprimée en mètre, de type réel. |
| superficie | Superficie d'un barrage exprimée en km², de type réel. |
| dateNiv | Date et heure de prélèvement du niveau d'eau d'un barrage. |
| niveau | Niveau d'eau exprimé en mètre, de type réel. |
| idVan | Identifiant d'une vanne, de type entier. |
| etatVan | Etat d'une vanne, de type entier (0 = fermé, 1 = ouvert). |
| idCapt | Identifiant d'un capteur, de type entier. |
| refCapt | Référence d'un capteur, de type chaîne de caractères. |
| idMes | Identifiant d'une mesure enregistrée par un capteur, de type entier. |
| valMes | Valeur de la mesure enregistrée par un capteur, de type réel. |
| dateMes | Date et heure d'une mesure enregistrée par un capteur. |
| idAlert | Identifiant d'une alerte déclenchée suite à une mesure, de type entier. |
| degAlert | Degré d'une alerte, de type entier (1 : avertissement, 2 : grave, 3 : critique). |
| statAlert | Statut d'une alerte, de type caractère ("R" : résolu, "A" : actif, "E" : en attente). |

# Annexe de l'exercice 3 — page 13 : Fig1, Fig2, Fig3 et Fig4

> [Figure-1 : mode création de la page "index.html" : une carte de la Tunisie avec deux zones cliquables b1 (nord) et b2, un champ masqué info1, une zone d'affichage info2 et un bouton "Plus de détails"]

> [Figure-2 : mode aperçu de la page "index.html" : au survol de la zone b1, un cadre jaune affiche "Sejnane 367"]

✓ Page **"index.html"** — Figure3 : extrait du code HTML :

```html
 3  <head>
 4      <meta content="text/html; charset=utf-8" http-equiv="Content-Type">
 5      <title>Carte des barrages de la Tunisie</title>
 6      <script src = "controles.js" ></script>
 7      <link href = "mesStyles.css" rel = "stylesheet" type = "text/css">
 8  </head>
 9  <body onclick = "demarrage()">
10      <div class="carte">
11          <img id = "img" src = "img/tunisie.bmp" alt = "Carte Tunisie" >
12          <div class = "zone" id = "b1" onmouseover = "barrage(1)" ></div>
13          <div class = "zone" id = "b2" onmouseover = "barrage(2)" ></div>
14      <!--  suite des barrages  -->
15      <div class = "formulaire" id = "details" >
16          <form action = "details.php" method = "post" target = "_blank">
17              <input type = "text" name = "info1" id = "info1" hidden  >
18              <input name = "Submit" type = "submit" id = "btn" value = "Plus de détails">
19          </form>
20      </div>
21      <div class = "formulaire" id = "affichage"><p id = "info2"></p></div>
22  </div>
23 </body>
```

✓ Page **"controles.js"** — Figure4 : extrait du code JavaScript :

```javascript
 1  lesBarrages = "Benmtir 103#Sejnane 367#Sidi_Salem 7950#Joumine 418#"
 2
 3  function extraireBarrage(y){
 4      let fin = -1   // Dans cet extrait "let" est équivalente à "var"
 5      i = 0
 6      let unBarrage = "Non disponible"
 7      do { debut = fin + 1
 8          fin = lesBarrages.indexOf("#" , debut)
 9          i = i+1
10       } while (i != y && fin != -1)
11      if(fin != -1)
12          unBarrage = lesBarrages.substr(debut , fin - debut )
13      return unBarrage }
14
15  function barrage(x){
16      infoBarrage = extraireBarrage(x)
17      document.getElementById("info1").value = infoBarrage
18      document.getElementById("info2").innerHTML = infoBarrage }
```

# Annexe de l'exercice 3 — page 14 : Fig5 et Fig6

✓ Page **"mesStyles.css"** — Figure5 : extrait du code CSS :

```css
img { width : 700px;}

.carte { position : relative;
         display : ...................... ; }        (1)

.zone { position  : absolute;
        ............................... ; }          (2)

.formulaire { position : absolute;}

#affichage { top: 165px;
             left: 490px;
             width: 185px;
             .............................. ; }      (3)

#details { top: 20px;
           left: 720px; }

#b1 { top: 85px;
      left: 265px;
      width: 20px;
      height: 20px;
      background-color: rgba(255, 180, 0, 0.5);}

#b2 { top: 60px;
      left: 340px;
      width: 20px;
      height: 20px;
      background-color: rgba(100, 180, 55, 0.5); }
```

✓ Page **"details.php"** — Figure6 : extrait du code PHP :

```php
 1  <?php
 2      require ("connexion.php");
 3    $connect = mysqli_connect($host,$user,$pass,$base) or die("Problème de connexion");
 4
 5    $barrage = $_POST["info1"];
 6    $posNom = strpos($barrage," ");
 7    $nomBarrage= substr($barrage , 0 , trim($posNom));
 8
 9    $ch="select * from barrage where nomBar = '$nomBarrage'";
10    $req = mysqli_query($connect,$ch) or die("Requête erronée");
11    $message="Barrage non existant";
12    if($lig = mysqli_fetch_array($req))
13        {$message = $lig["idBar"]." * ".$lig["nomBar"]." * ".$lig["volume"];}
14    echo($message);
```

**N.B. :**

- Le fichier **connexion.php** contient les paramètres d'accès à la base de données.
- L'instruction de la ligne 3 peut être exprimée comme suit :
  `mysql_connect($host,$user,$pass) or die("Problème de connexion");` suivie de `mysql_select_db($base);`
- L'instruction de la ligne 10 peut être exprimée comme suit :
  `$req = mysql_query($ch) or die("Requête erronée");`
- L'instruction de la ligne 12 peut être exprimée comme suit :
  `if($lig = mysql_fetch_array($req))`
