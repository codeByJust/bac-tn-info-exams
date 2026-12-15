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
