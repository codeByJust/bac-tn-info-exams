---
subject: Bases de données
section: Sciences de l'informatique
year: 2011
session: Contrôle
coefficient: 1.5
duree: 2h
pages: 4
---

# Exercice 1 : (3 points)

Dans un contexte de base de données et en utilisant la liste des termes ci-dessous, compléter le tableau en inscrivant le terme correspondant à chaque définition :

> **Redondance des données** - **Sélection** - **Données structurées** - **Dépendance entre programmes et données** - **Alias** - **Non redondance des données** – **Projection** - **Indépendance entre programmes et données**.

| Terme | Définition |
|---|---|
| .......................... | Un nom attribué à une colonne ou à une table et qui est différent du nom d'origine. |
| .......................... | Les données sont décrites séparément des traitements exécutés sur ces données. |
| .......................... | Les données sont réparties en lignes et colonnes selon une structure bien définie. |
| .......................... | L'opération d'extraction d'un sous-ensemble des colonnes d'une table. |
| .......................... | Une même donnée ne sera pas répétée plusieurs fois dans la base de données. |
| .......................... | L'opération d'extraction d'un sous-ensemble des lignes d'une seule table. |

# Exercice 2 : (3 points)

Soit la base de données intitulée « **Gestion_projets** » permettant de gérer les projets des élèves d'une classe. Elle est décrite par la représentation textuelle simplifiée et incomplete suivante :

- **ELEVE (<u>NumElev</u>, Nom, Prenom, DateNais, Sexe)**
- **GROUPE (<u>NumGrp</u>, NomGrp)**
- **PROJET (<u>NumProj</u>, NomProj)**

On propose les contraintes suivantes :

- Un groupe est composé de plusieurs élèves et un élève appartient à un seul groupe.
- Un groupe réalise un seul projet et un projet est réalisé par un ou plusieurs groupes.
- Dans chaque groupe, un élève est désigné comme chef de groupe.

**1)** En tenant compte de ces 3 contraintes, apporter les modifications nécessaires à la structure de cette base de données en y ajoutant les clés étrangères.

**2)** Réécrire la structure de cette base de données en apportant les modifications nécessaires pour qu'un groupe puisse réaliser différents projets.

# Exercice 3 : (7 points)

Soit la base de données simplifiée intitulée « **PRONET** » permettant de gérer les abonnements **ADSL** d'un fournisseur de services Internet à travers ses différentes agences. Elle est décrite par la représentation textuelle simplifiée suivante :

- **CLIENT (<u>NumTelCl</u>, NumCIN, NomCl, AdrCl)**
- **AGENCE (<u>CodeAg</u>, NomAg, AdrAg, VilleAg, TelAg)**
- **CONNEXION (<u>CodeCnx</u>, LibCnx, DebitCnx, PrixCnx)**
- **ABONNEMENT (<u>NumAb</u>, NumTelCl#, CodeCnx#, CodeAg#, DateAb, PeriodeAb)**

**Description des colonnes des tables**

| Nom de la colonne | Description | Nom de la colonne | Description |
|---|---|---|---|
| NumTelCl | N° de téléphone du client | TelAg | N° de téléphone de l'agence |
| NumCIN | N° de la carte d'identité nationale du client | CodeCnx | Code de la connexion |
| NomCl | Nom et prénom du client | LibCnx | Libellé de la connexion |
| AdrCl | Adresse du client | DebitCnx | Débit de la connexion |
| CodeAg | Code de l'agence | PrixCnx | Prix de la connexion |
| NomAg | Nom de l'agence | NumAb | Numéro séquentiel de l'abonnement |
| AdrAg | Adresse de l'agence | DateAb | Date de l'abonnement |
| VilleAg | Ville de l'agence | PeriodeAb | Période de l'abonnement |

> **N.B. :**
>
> - Le champ **DebitCnx** est un entier exprimé en Kilo Octets (**KO**).
> - Le champ **PeriodeAb** est un entier exprimé en **nombre de mois**.

**Questions :**

Ecrire les requêtes SQL permettant :

**1)** de modifier la taille de la colonne **PrixCnx** de la table **CONNEXION** à **6 chiffres dont 3 décimales**.

**2)** de diminuer de **10%** les prix des connexions ayant un débit inférieur ou égal à **512 KO**.

**3)** d'afficher, selon l'ordre alphabétique décroissant, la liste des agences (**Nom, Adresse** et **N° Tel**) qui se trouvent dans la ville de **'Bizerte'**.

**4)** d'afficher la liste des clients (**N° Tél, N°CIN** et **Nom**) qui ont des abonnements de **6** mois.

**5)** d'afficher le nombre d'abonnements effectués par l'agence nommée **'ACTEL'**.

**6)** de supprimer toutes les connexions ayant un débit égal à **128 KO** ou **256 KO**.

**7)** d'ajouter la contrainte intitulée **PeriodeAn** permettant de vérifier que la période d'un abonnement est comprise entre **1** et **12** mois.

# Exercice 4 : (7 points)

Le chef d'un établissement scolaire désire implémenter une base de données pour gérer les activités scientifiques et culturelles programmées les vendredis après-midi.

Chaque activité est caractérisée par un code, un nom et elle est animée par un ou plusieurs enseignants dans une salle donnée.

Un enseignant anime une seule activité, il est caractérisé par un matricule, un nom, un prénom et une spécialité identifiée par un code et un libellé.

Chaque élève est inscrit à une seule activité, il est identifié par un numéro d'inscription et caractérisé par un nom, un prénom, une date de naissance et une classe.

Une salle est identifiée par un numéro unique et caractérisée par l'étage, le bloc et la capacité.

**Travail à faire :**

Afin de créer la structure de cette base de données, on vous demande :

**1.** d'établir la liste des colonnes (nom de colonne, description, type, taille et sujet),

**2.** de dresser la liste des tables,

**3.** de préciser les liens entre les tables,

**4.** d'en déduire la représentation textuelle de la structure de la base de données.
