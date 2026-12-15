---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2020
session: Principale
---

# Chimie (5 points)

## Partie A

On se propose de déterminer par conductimétrie la concentration molaire d'une solution $S$ de sulfate de cuivre $(CuSO_4)$. On dispose pour cela de la courbe d'étalonnage représentant la variation de la conductance en fonction de la concentration molaire de l'électrolyte : $G = f(C)$.

> [Figure (courbe d'étalonnage) : $G(mS)$ en fonction de $C(mol\cdot L^{-1})$ — droite passant par l'origine ; graduations 5 / 10 / 15 / 20 / 25 en ordonnée et 0,5 / 1 / 1,5 / 2 / 2,5 en abscisse.]

La mesure de la conductance d'un prélèvement de la solution $S$ donne $G = 20\ mS$.

**1-** Représenter le dispositif expérimental permettant de mesurer la conductance de la solution $S$.

**2-** Le (GBF) utilisé dans cette expérience délivre une tension sinusoïdale de valeur efficace $U = 2\ V$. Calculer l'intensité efficace $I$ du courant qui circule dans le circuit.

**3-** Déterminer la concentration molaire de la solution $S$.

## Partie B

On plonge dans la solution $S$ deux électrodes, une en cuivre impur, reliée à la borne $A$ d'un générateur de tension continue et l'autre en cuivre pur reliée à sa borne $B$. (**figure 1**)

> [Figure-1 : électrolyse — générateur (G) avec bornes A et B ; borne A reliée à une électrode en cuivre impur, borne B à une électrode en cuivre pur ; les deux électrodes plongent dans la solution de sulfate de cuivre ; après une durée de temps, l'électrode en cuivre impur s'amincit et il se forme un dépôt de cuivre pur sur la deuxième électrode.]

Après un certain temps, on remarque que l'électrode en cuivre impur s'amincit et il se forme un dépôt de cuivre pur sur la deuxième électrode.

**1-** Nommer la transformation et préciser la nature de la réaction.

**2-**

- a- Écrire l'équation de la transformation qui se déroule au bord de chaque électrode.
- b- Préciser, en le justifiant, le signe de chacune des deux bornes $A$ et $B$ du générateur.
- c- Déduire l'équation bilan de la réaction.
- d- Justifier que la couleur bleue de la solution $S$ persiste avec même nuance à la fin de la réaction.
- e- Préciser l'application industrielle de cette expérience.

**3-** Sachant que le générateur délivre un courant d'intensité $I = 5\ A$ et que la quantité de matière de cuivre déposé pendant une durée $t$ est donnée par la relation $n = \dfrac{I\cdot t}{2F}$ où $F = 96500\ C$ est la constante de Faraday :

- a- calculer la quantité de matière de cuivre déposé après une durée $t = 30\ min$ ;
- b- déduire la masse de cuivre purifié.

**On donne $M_{Cu} = 63{,}5\ g\cdot mol^{-1}$.**

# Physique (15 points)

## Exercice n°1 (6,5 points)

## Partie A

Un circuit électrique comporte en série un générateur de tension idéal de force électromotrice $E$, un condensateur de capacité $C = 8\ \mu F$, un résistor de résistance $R$ et un interrupteur $K$.

À l'instant $t = 0$, on ferme l'interrupteur et on visualise la tension $u_c(t)$ à l'aide d'un système d'acquisition approprié pour obtenir l'oscillogramme de la **figure 2**.

> [Figure-2 : $u_c(V)$ en fonction de $t(ms)$ — exponentielle croissante de 0 vers l'asymptote $8\ V$ ; tangente en pointillés ; graduations 2 / 4 / 6 / 8 en ordonnée et 40 / 80 / 120 / 160 / 200 / 240 ms en abscisse.]

**1-** Déterminer graphiquement :

- a- la **fem** $E$ du générateur ;
- b- la valeur de la constante du temps $\tau$.

**2-** Déduire la valeur de la résistance $R$.

**3-** Exprimer la tension $u_R$ aux bornes du résistor en fonction de $E$ et $u_c$. Calculer sa valeur à l'instant $t = 40\ ms$.

## Partie B

On reboucle l'entrée commune d'une porte CMOS à hystérésis par le dipôle (RC). On obtient le montage schématisé dans la **figure 3**.

> [Figure-3 : porte CMOS à hystérésis dont l'entrée est rebouclée par un résistor $R$ relié à la sortie $u_S$ ; un condensateur $C$ relie l'entrée à la masse ; $u_C$ est la tension aux bornes de $C$.]

À l'aide d'un système d'acquisition approprié on obtient les courbes de la **figure 4 de la feuille annexe**, traduisant l'évolution au cours du temps des tensions $u_c(t)$ et $u_s(t)$.

> [Figure-4 (annexe) : tension(V) en fonction de $t$ — $u_s(t)$ : créneaux entre 0 et 15 V ; $u_c(t)$ : charge exponentielle de 0 à 5,9 V puis décharge de 5,9 V à 3,9 V et cycles ultérieurs entre 3,9 V et 5,9 V ; durées $T_1$ (état haut) et $T_2$ (état bas) indiquées.]

**1-** En exploitant la **figure 4**, justifier que ce montage est un multivibrateur.

**2-** Déterminer graphiquement :

- a- la valeur de la tension du niveau haut $E_H$ et celle du niveau bas $E_B$ de la tension de sortie du multivibrateur ;
- b- les valeurs des tensions de basculement $U_{HB}$ et $U_{BH}$ du multivibrateur.

**3-** Sachant que la durée $\Delta t$ au bout de laquelle un condensateur, soumis initialement à une tension $U_{ic}$ atteint une tension de valeur $U_{fc}$ est donnée par l'expression :

$$\Delta t = \tau\,\ln\frac{U_{ic} - U_f}{U_{fc} - U_f} \quad \text{où } U_f \text{ représente la tension visée par } u_c$$

- a- Exprimer la durée $T_1$ de l'état haut en fonction de $\tau$, $U_{HB}$, $U_{BH}$ et $E_H$. Calculer sa valeur.
- b- Exprimer la durée $T_2$ de l'état bas en fonction de $\tau$, $U_{HB}$ et $U_{BH}$. Calculer sa valeur.
- c- Calculer la valeur du rapport cyclique $\delta$ de ce multivibrateur.
- d- Justifier qu'il s'agit d'un multivibrateur dissymétrique.

## Exercice n°2 (5,5 points)

Un vibreur muni d'une pointe $S$ affleure, au repos, la surface libre d'une nappe d'eau en un point $O$ situé au centre d'une cuve à ondes dont les bords sont tapissés avec de la mousse. Lorsqu'on met le vibreur en marche, le point $O$ effectue un mouvement sinusoïdal qui débute à l'instant $t = 0$ suivant la direction verticale $y'y$, de fréquence $N = 25\ Hz$ et d'amplitude $a = 2\ mm$. Une onde circulaire se propage à la surface de l'eau avec une célérité $v$.

**1-**

- a- Expliquer la raison pour laquelle les bords de la cuve à ondes sont tapissés avec de la mousse.
- b- Décrire ce que l'on observe à la surface de l'eau en lumière ordinaire.
- c- On éclaire la surface de l'eau avec un stroboscope de fréquence $N_e$ réglable. Indiquer sommairement ce que l'on observe pour :

  - $N_e = N$ ;
  - $N_e$ légèrement inférieure à $N$.

**2-** La **figure 5** est une représentation de la partie centrale de la cuve à ondes à un instant où toute la surface de l'eau est en vibration.

> [Figure-5 : onde circulaire centrée en $O$ ; la distance $d$ entre les milieux de deux crêtes consécutives est indiquée.]

- a- Déterminer, à partir de la **figure 5**, la longueur d'onde $\lambda$ sachant que la distance $d = 32\ mm$.
- b- Déduire la célérité $v$ de l'onde.

**3-** On représente sur la **figure 6 de la feuille annexe** la courbe d'évolution de l'élongation verticale $y_p$ en fonction du temps d'un point $P$ de la surface libre de l'eau tel que la distance $OP = 22\ mm$.

> [Figure-6 (annexe) : $y_p(mm)$ en fonction de $t(ms)$ — la courbe part de 0 à ~110 ms, descend vers −2 mm puis oscille sinusoïdalement entre −2 et +2 mm avec une période de ~40 ms.]

- a- Sans recours à aucun calcul, représenter dans le même système d'axes de la **figure 6** de la **feuille annexe**, la sinusoïde traduisant l'évolution de l'élongation verticale $y_s(t)$ de la source $S$.
- b- Déduire l'équation horaire du mouvement du point $S$.
- c- Déterminer le déphasage $\Delta\varphi = \varphi_p - \varphi_s$.
- d- Déduire l'équation horaire du mouvement du point $P$.

**4-** On remplace la pointe $S$ par une réglette, produisant une onde progressive plane à la surface de la nappe d'eau. Deux éléments plans en plexiglas, placés à une distance $D$ de la réglette, forment une fente $F$ de largeur $\ell$ comme l'indique la **figure 7 de la feuille annexe**.

> [Figure-7 (annexe) : rides rectilignes parallèles issues d'une réglette ; deux plaques forment une fente $F$ de largeur $\ell$ à une distance $D$ de la réglette.]

- a- Donner une condition sur la valeur de la largeur $\ell$ pour observer le phénomène de diffraction.
- b- Comparer la longueur de l'onde incidente $\lambda$ à celle de l'onde diffractée $\lambda'$.
- c- Représenter sur la **figure 7** de la **feuille annexe** la forme des rides diffractées pour $\ell = 2\ mm$.

## Exercice n°3 (3 points) — « Étude d'un document scientifique »

## Rôle des filtres électriques dans une enceinte acoustique

> Le maillon le plus important de votre chaîne Hi-Fi est certainement l'enceinte acoustique. Une enceinte acoustique est une boîte généralement en bois, composée de un ou plusieurs haut-parleurs. Son rôle est, à la fois, de servir de support pour les haut-parleurs et de les faire fonctionner correctement. Chaque haut-parleur est spécialisé dans la reproduction d'une bande de fréquence particulière. Par exemple une enceinte à trois voies est constituée d'un haut-parleur qui diffuse les basses fréquences nommé : Boomer, un haut-parleur qui diffuse des moyennes fréquences, nommé : Médium et un haut-parleur qui diffuse les hautes fréquences nommé : Tweeter.
>
> [Figure : filtre d'enceinte à trois voies — bobine $L_2$ vers le Tweeter ; bobine $L_1$ et condensateur $C_2$ vers le Médium ; condensateur $C_1$ vers le Boomer.]
>
> Pour sélectionner la bande fréquentielle adaptée à chaque haut-parleur, trois types de filtres électriques peuvent être utilisés :
>
> - un filtre **F1** qui s'oppose au passage des fréquences au-dessus de sa fréquence de coupure ;
> - un filtre **F2** qui s'oppose au passage des fréquences au-dessous de sa fréquence de coupure ;
> - un filtre **F3** qui ne laisse passer qu'une bande de fréquences limitées.
>
> Outre sa fréquence de coupure, un filtre est caractérisé par sa pente d'atténuation. Plus elle est élevée plus le filtre est sélectif ce qui permet d'éviter les interférences du son émis par les haut-parleurs.
>
> **SONOMAG : l'officiel du son et de la lumière.**

**Questions :**

**1-** Préciser la nature de chacun des filtres **F1**, **F2** et **F3** (passe bas, passe haut ou passe bande).

**2-** Attribuer à chacun des hauts parleurs (Boomer, Tweeter ou Medium), le filtre adapté parmi **F1**, **F2** et **F3**.

**3-**

- a- Expliquer l'influence de la pente d'atténuation sur la sélectivité d'un filtre.
- b- Indiquer l'effet de la sélectivité du filtre sur le son diffusé par une enceinte acoustique.
