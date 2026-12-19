---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2010
session: Principale
---

# Chimie (5 points)

On considère la pile électrochimique de symbole :

$$Cu\,|\,Cu^{2+}\,(0{,}1\ mol\cdot L^{-1})\,\|\,Zn^{2+}\,(0{,}1\ mol\cdot L^{-1})\,|\,Zn$$

Les solutions utilisées ont le même volume $V = 100\ mL$ et elles sont reliées par un pont électrolytique. Les expériences sont réalisées à température constante $\theta = 25\,°C$.

**1-** Écrire l'équation de la réaction chimique associée à cette pile.

**2-** La mesure de la force électromotrice de cette pile donne $E = -1{,}1\ V$.

- a- Exprimer la force électromotrice E de cette pile en fonction des potentiels électriques de la borne de droite $V_{b.Zn}$ et de la borne de gauche $V_{b.Cu}$.
- b- Déduire laquelle des électrodes, de cuivre Cu ou de zinc Zn, est le pôle positif.

**3-** Cette pile débite un courant dans un circuit extérieur.

- a- Écrire l'équation bilan de la réaction qui se produit spontanément dans la pile.
- b- Préciser le rôle du pont salin.

**4-** Après une certaine durée $\Delta t$ de fonctionnement, il se forme un dépôt métallique de couleur rouge brique et de masse $m = 0{,}3175\ g$ sur l'une des deux électrodes de la pile.

- a- Préciser, en le justifiant, le métal déposé et l'électrode sur laquelle il se dépose.
- b- Après cette durée $\Delta t$, calculer la nouvelle valeur de la concentration molaire en ions $Zn^{2+}$, en supposant que les volumes des solutions des compartiments à gauche et à droite restent les mêmes et que les électrodes ne soient pas complètement consommées.

**On donne la masse molaire en $g\cdot mol^{-1}$ : $Cu = 63{,}5$.**

# Physique (15 points)

## Exercice 1 (6 points)

On considère le circuit représenté sur la **figure 1**, qui comporte :

- un générateur basses fréquences GBF qui délivre une tension sinusoidale : $u_e(t) = U_{Em}\sin(2\pi Nt)$ de fréquence N variable et d'amplitude $U_{Em} = 2\ V$ maintenue constante tout au long de l'expérience ;
- un conducteur ohmique de résistance R réglable ;
- un condensateur de capacité $C = 10^{-6}\ F$.

> [Figure 1 : circuit — GBF délivrant $u_e$, résistor R réglable et condensateur C en série ; tension de sortie $u_s$ aux bornes de C.]

On fait varier la fréquence N du GBF et on mesure à chaque fois la valeur maximale $U_{Sm}$ de la tension aux bornes du condensateur notée $u_s(t)$. Les mesures permettent d'obtenir les courbes $\mathscr{C}_1$ et $\mathscr{C}_2$ de la **figure 2** :

> [Figure 2 : $G(dB)$ en fonction de $N(Hz)$ (échelle logarithmique de 10 à $10^3$ et au-delà) — deux courbes plates à 0 dB puis décroissantes : $\mathscr{C}_1$ passe à −10 dB vers ~1,2 kHz ; $\mathscr{C}_2$ passe à −10 dB vers ~4,5 kHz.]

**1-** Rappeler l'expression du gain G(dB) en fonction de la transmittance $T = \dfrac{U_{Sm}}{U_{Em}}$.

**2-** Déterminer à partir de la courbe $\mathscr{C}_2$ :

- a- la valeur maximale $U_{Sm}$ de la tension aux bornes du condensateur pour $N = 2\ kHz$ ;
- b- la fréquence de coupure $N_c$ du filtre ;
- c- l'intervalle de fréquences pour lequel le filtre est passant. En déduire la nature du filtre.

**3-**

- a- Établir l'équation différentielle reliant la tension $u_s(t)$ aux bornes du condensateur, sa dérivée première $\dfrac{du_s}{dt}$, $u_e(t)$ et la constante de temps $\tau = RC$.
- b- Par construction de Fresnel, établir l'expression de la transmittance T en fonction de N et $\tau$.
- c- Déduire l'expression du gain G(dB) en fonction de N et $\tau$.

**4-**

- a- Établir l'expression générale de la fréquence de coupure $N_c$ du filtre à −3dB, en fonction de $\tau$.
- b- Déterminer à partir de la courbe $\mathscr{C}_1$ la valeur de la fréquence de coupure $N'_c$.
- c- Déduire les valeurs des résistances $R_1$ et $R_2$ prises par R sachant que $R_1$ est inférieure à $R_2$.

## Exercice 2 (6 points)

**A-** Le circuit de la **figure 3** est constitué d'un amplificateur opérationnel supposé parfait et polarisé par une tension électrique symétrique $\pm U_{sat}$ et de deux résistors de résistances $R_1$ et $R_2$.

> [Figure 3 : ampli-op — entrée $u_E$ vers le point E relié à l'entrée inverseuse $(-)$ ; entrée non inverseuse $(+)$ reliée au point A, milieu du pont $R_1$ (entre A et la masse M, tensions $u_1$, intensité $i_1$) et $R_2$ (entre A et la sortie S, intensité $i_2$, tension $u_2$) ; tension différentielle $\varepsilon$ ; tension de sortie $u_S$.]

**1-** Montrer que l'expression de la tension $u_1$, aux bornes de $R_1$, s'écrit : $u_1 = \dfrac{R_1}{R_1+R_2}u_S$.

**2-** En appliquant la loi des mailles à la maille EAME de la **figure 3**, montrer que l'expression de la tension différentielle $\varepsilon$ de l'amplificateur opérationnel est :

$$\varepsilon = \frac{R_1}{R_1+R_2}u_S - u_E$$

**3-** L'amplificateur fonctionne en régime saturé. Si $\varepsilon$ est positif alors $u_s = +U_{sat}$ et si $\varepsilon$ est négatif alors $u_s = -U_{sat}$.

- a- Déduire les expressions des tensions de basculement du haut vers le bas $U_{HB}$ et du bas vers le haut $U_{BH}$ en fonction de $U_{sat}$, $R_1$ et $R_2$.
- b- Nommer ce montage et préciser son rôle.

**B-** On associe au circuit précédent un condensateur de capacité C et un résistor de résistance R comme l'indique la **figure 4**. On visualise sur l'écran d'un oscilloscope les tensions $u_c(t)$ aux bornes du condensateur et $u_s(t)$ à la sortie du circuit (**figure 5**).

Les deux voies de l'oscilloscope ont la même sensibilité verticale 5V/div et le même balayage horizontal 50µs/div.

> [Figure 4 : multivibrateur — entrée E à travers le résistor R (intensité i, tension $u_R$) vers la sortie S ; condensateur C entre l'entrée et la masse M ; tensions $u_C$ et $u_S$.]
>
> [Figure 5 : tension en fonction du temps — $u_s(t)$ : créneaux ; $u_c(t)$ : exponentielles alternées entre les seuils de basculement ; pointillés horizontaux marquant les niveaux.]

**1-** Montrer que la tension $u_c$ vérifie l'équation différentielle :

$$RC\frac{du_c}{dt} + u_c = u_s$$

**2-** En exploitant la **figure 5**, déterminer les valeurs de $U_{HB}$, $U_{sat}$ et la période T de la tension $u_s(t)$.

**3-** Sachant que $R_1 = R = 10\ k\Omega$ et que $U_{HB}$ a la même expression qu'à la question **A-3-a**, calculer $R_2$ et C.

**On rappelle que la période T a pour expression $T = 2RC.\ln\left(1 + 2\dfrac{R_1}{R_2}\right)$ avec Ln = Log.**

## Exercice 3 (3 points) : Étude d'un document scientifique

## PROTECTION DES CIRCUITS INDUCTIFS

> Lors de l'ouverture d'un interrupteur placé dans un circuit inductif (comportant une bobine), parcouru par un courant intense, un arc électrique s'établit entre les deux pôles qui sont écartés l'un de l'autre. Il en est de même avec des circuits parcourus par des courants peu intenses mais qui font l'objet de communications rapides (électronique). Cet arc dit étincelle de rupture est la conséquence du phénomène d'auto-induction : l'annulation du courant dans un circuit se traduit par l'induction d'une force électromotrice d'autant plus grande :
>
> - que le courant interrompu est plus intense,
> - que l'interruption est plus rapide.
>
> Il peut en résulter une surtension importante entre les pôles des appareils de coupure. En général, il est indispensable de remédier à cet inconvénient afin d'éviter tout danger pour le manipulateur (risque d'électrocution) et pour le matériel. Cette protection peut être assurée par une diode.
>
> **Physique appliquée. NATHAN TECHNIQUE.**

**Questions :**

**1-** Dans quel type de circuit se produit l'étincelle de rupture ?

**2-** Quel est le phénomène physique responsable de cette étincelle ?

**3-** Quels sont les facteurs qui ont une influence sur la valeur de la force électromotrice d'auto-induction ?

**4-** Citer un inconvénient de l'étincelle de rupture et le danger qui en résulte.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « 2010_Principale_corrige »,
> « Sciences Physiques », Section : Sc. Info., « Session principale 2010 », « Corrigé et
> consignes »). Rédaction d'origine conservée, y compris les coquilles d'impression ; les
> commentaires de l'auteur du corrigé sont repris en notes.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

> **Conseils aux candidats** (texte du document) : lire attentivement l'énoncé de tout l'exercice à résoudre ; comprendre le phénomène étudié puis se lancer dans l'élaboration de la réponse ; une meilleure réflexive est demandée au début de la lecture de l'énoncé pour une bonne application des lois, des théorèmes, des définitions… Toute application numérique doit être précédée d'une expression littérale.

## Chimie (5 points)

**1-** L'équation de la réaction chimique associée à cette pile.
$Zn^{2+} + Cu \rightleftharpoons Cu^{2+} + Zn$

Pour écrire l'équation de la réaction chimique associée à une pile à partir de son symbole, il est indispensable de noter à l'extrême gauche le symbole de la forme réduite du métal utilisé (le Cu dans notre cas) avec la forme oxydante du métal utilisé de droite ($Zn^{2+}$) ; après une double flèche ; on note le symbole de l'ion de la solution de gauche avec du symbole du métal de droite.

**2- a-** $E = V_{bZn} - V_{bCu}$

la fem est la différence de potentiel E mesurée entre les potentiels d'électrode des couples de droite et de gauche. Si E est positive (négative); l'électrode placé à droite (à gauche) représente la borne positive (négative)

**b-** $E = V_{bZn} - V_{bCu} = - 1{,}1$ V < 0 ; donc l'électrode en Cu est la borne positive.

**3- a-** $Cu^{2+} + Zn \rightarrow Zn^{2+} + Cu$

**b-** Le rôle du pont salin : assurer l'électronneutralité des deux compartiments et fermer le circuit. On accepte aussi la réponse suivante : le pont salin assure le contact électrique entre les solutions aqueuses contenues dans les deux compartiments de la pile.

**4- a-** Solution 1- D'après le 3-a-, le métal déposé est le cuivre et il se dépose sur l'électrode en cuivre d'après 2-b-.

Solution 2- le dépôt est de couleur rouille, c'est le cuivre et il se dépose sur l'électrode en cuivre d'après 2-b-.

**b-** D'après le 3-a-, la concentration ions zinc va augmenter:

$[Zn^{2+}]_{final} = [Zn^{2+}]_{initial} + x$

$x = \frac{nombre\ de\ moles\ de\ zinc\ oxydé}{volume\ de\ la\ solution} = \frac{nombre\ de\ moles\ d'ion\ cuivre\ réduit}{volume\ de\ la\ solution} = \frac{n}{V}$

avec V = 100 mL et n = $\frac{0{,}375}{63{,}5}$ = 0,005 mol ➡ x = 0,05 mol.L⁻¹

et $[Zn^{2+}]_{final} = [Zn^{2+}]_{initial} + x = 0{,}1 + 0{,}05 = 0{,}15$ mol.L⁻¹

## Physique (15 points)

**Exercice 1 (6 points)**

**1-** $G = 20 Log T = 20 Log\left(\frac{U_{Sm}}{U_{Em}}\right)$ ; G est une grandeur sans dimension qui s'exprime en dB

**2- a-** $G = - 0{,}50$ dB $= 20 Log\left(\frac{U_{Sm}}{U_{Em}}\right)$ avec $U_{Em} = 2$ V ➡ $U_{Sm}$ = 1,9 V ; on projette sur l'axe des ordonnées (l'axe des gains), le point d'abscisse $2\,10^3$ Hz de la courbe $C_1$ pour en déduire la valeur $U_{Sm}$ = 1,9 V

**b-** filtre passe bas de fréquence de coupure haute, Nc = 5 kHz ;

le filtre électrique est un quadripôle qui ne transmet que des signaux de fréquence(s) comprise(s) dans un certain domaine ; le filtre passe bas est caractérisé par la fréquence de coupure haute

**c-** filtre passant pour des fréquences N : N < Nc = 5 kHz

C'est un filtre passe bas passif car les composants réalisant ce filtre sont passifs: résistance R et condensateur de capacité C. Ce filtre est caractérisé par T inférieure ou égale à1 et un gain négative.

**3- a-** D'après la loi des mailles : $u_S = -Ri - u_E = \frac{q}{C}$ avec $q = C.u_S$ et $i = \frac{dq}{dt} = C\frac{du_S}{dt}$

donc : $u_S = -RC\frac{du_S}{dt} - u_E$ d'où : $u_S + RC\frac{du_S}{dt} + u_E = 0$

et $RC = \tau$ d'où : $u_S + \tau\frac{du_S}{dt} + u_E = 0$

L'application de la loi des mailles exige un bon choix de la maille étudiée, cette loi exprime que la somme algébrique des tensions rencontrées est nulle.

Une maille est un parcours fermé défini en énumérant, successivement différents « nœuds » d'un circuit électrique, l'énumération commençant et finissant par le même nœud.

**3- b-** Construction de Fresnel (voir figure ci-contre)

> [Figure : construction de Fresnel : vecteur horizontal $U_{Sm}$, vecteur vertical $\tau\omega U_{Sm}$, résultante $U_{Em}$.]

$U_{Em}^2 = U_{Sm}^2 + (\tau\omega U_{Sm})^2$ d'où : $U_{Em}^2 = U_{Sm}^2[1 + (\tau\omega)^2]$

Et on aura : $T = \frac{U_{Sm}}{U_{Em}} = \frac{1}{\sqrt{1 + \omega^2\tau^2}}$

**3- c-** $G = 20 Log T = 20 Log\left(\frac{U_{Sm}}{U_{Em}}\right) = 20 Log\frac{1}{\sqrt{1 + \omega^2\tau^2}}$

En ayant : $RC = \tau$ et $\omega = 2\Pi N$, on aura : $G = -10 Log(1 + 4\Pi^2N^2\tau^2)$

**4- a-** En ayant : $RC = \tau$ et $\omega = 2\Pi N$, on aura : $G = -10 Log(1 + 4\Pi^2N^2R^2C^2)$

La bande passante à -3 dB est telle que $G \geq G_0 -3$ dB = -3 dB car $G_0 = 0$

Donc : $G = -10 Log(1 + 4\Pi^2N^2R^2C^2) \geq -3$

Alors : $N \leq N_c = \frac{1}{2\Pi RC}$ et à la limite $N_1 = \frac{1}{2\Pi R_1C}$

d'où : $R_{c1} = \frac{1}{2\Pi C N_{C1}}$

La bande passante (-3 dB) d'un filtre est l'intervalle des fréquences [$N_b$, $N_h$] pour les quelles $G \geq G_0 - 3$

**4- b-** $N_C' = 7.10^2$ Hz

**4- c-** $N_C = 7.10^3$ Hz ⇒ $R_{C1} = \frac{1}{2\Pi C N_C} = 22{,}7\,\Omega$, $N_C' = 7.10^2$ Hz ⇒ $R_{C2} = \frac{1}{2\Pi C N_C'} = 227\,\Omega$

**Exercice 2 (6 points)**

**Partie A**

**1-** $u_S = u_2 + u_1 = R_2.i_2 + R_1.i_1$ avec $i_1 = i_2 + i^- \cong i_2$ car $i^- = 0$

Alors: $u_S = (R_2 + R_1)i_1$  et  ayant : $u_1 = R_1.i_1$

Donc : $\frac{u_1}{u_S} = \frac{R_1}{R_1+R_2}$ et par suite $u_1 = \frac{R_1}{R_1+R_2}u_S$

Remarque : on définit le gain d'un quadripôle comme étant le rapport d'une grandeur obtenue à la sortie sur la même grandeur obtenue à l'entrée.

**2-** $u_E = -\varepsilon + R_1.i_1 = -\varepsilon + \frac{R_1}{R_1+R_2}u_S \Rightarrow \varepsilon = \frac{R_1}{R_1+R_2}u_S - u_E$

**3- a-** $u_S = U_{sat}$ si $\varepsilon > 0 \Rightarrow U_{HB} = \frac{R_1}{R_1+R_2}U_{sat}$

$u_S = -U_{sat}$ si $\varepsilon < 0 \Rightarrow U_{BH} = -\frac{R_1}{R_1+R_2}U_{sat}$

**3- b-** Le système bascule autour de $\varepsilon = 0$.

C'est un montage comparateur à deux seuils; il permet de comparer de comparer $u_E$ aux deux tensions de référence $U_{HB}$ et $U_{BH}$ à chaque fois que $u_E$ franchit l'un de ces seuils alors $u_S$ bascule de la valeur $U_{sat}$ à la valeur $-U_{sat}$ et inversement

**Partie B**

**1-** $u_C = -R.i + u_S$ avec $u_C = \frac{q}{C}$ donc $q = C u_C$ et $i = \frac{dq}{dt} = C\frac{du_C}{dt}$

$u_C = -R.C\frac{du_C}{dt} + u_S \Rightarrow u_S = u_C + R.C\frac{du_C}{dt}$

**2-** $U_{HB} = 5$ V ; $U_{BH} = -5$ V ; $U_{sat} = 15$ V; T = 225 µs

**3-** $U_{HB} = \frac{R_1}{R_1+R_2}U_{sat}$ avec $U_{HB} = 5$ V, $U_{sat} = 15$ V et $R_1 = 10\,k\Omega \Rightarrow R_2 = 20\,k\Omega$

$C = \frac{T}{2RLn\left(1 + 2\frac{R_1}{R_2}\right)} = 16\,\eta F$

**Exercice 3 (3 points) : Etude d'un document scientifique**

**1-** L'étincelle de rupture se produit dans un interrupteur placé dans un circuit inductif (comportant une bobine), parcouru par un courant intense.
Il en est de même avec des circuits parcourus par des courants peu intenses mais qui font l'objet de communications rapides (électronique).

**2-** Le phénomène physique responsable de cette étincelle est d'auto-induction

**3-** La fem d'auto-induction est d'autant plus grande :

- que le courant interrompu est plus intense,
- que l'interruption est plus rapide.

**4-** Il peut en résulter une surtension importante entre les pôles des appareils de coupure et un danger pour le manipulateur (risque d'électrocution).
