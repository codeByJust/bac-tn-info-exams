---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2023
session: Contrôle
---

# Chimie (5 points)

On considère les composés organiques : (A), (B), (C) et (D) dont les formules semi-développées sont consignées dans le tableau suivant :

| (A) | (B) | (C) | (D) |
|---|---|---|---|
| $CH_3-CH_2-CH_2-CH_2-OH$ | $\underset{\underset{O}{\|}}{CH_3-C-CH_3}$ | $CH_3-CH_2-\underset{\underset{OH}{\|}}{CH}-CH_3$ | $\underset{\underset{O}{\|}}{CH_3-CH_2-C-H}$ |

**1-** Compléter le tableau dans la **page annexe à rendre avec la copie** (fonction chimique et nom de chaque composé).

**2-** Dégager à partir du tableau précédent les isomères de position.

**3-** Les composés (A) et (C) subissent des oxydations ménagées par une solution aqueuse de permanganate de potassium $(K^+ + MnO_4^-)$ en milieu acide.

- L'un des composés (A) et (C), conduit à la formation d'un composé (E) qui rosit le réactif de Schiff et qui s'oxyde à son tour en un composé (F) qui rougit un papier pH.
- L'autre composé aboutit à la formation d'une cétone (G).

- a- Identifier entre les composés (A) et (C), celui qui, lors de son oxydation conduit à la formation du produit (E) et (F). Justifier la réponse.
- b- Donner la fonction chimique de chacun des produits (E) et (F).
- c- Écrire les formules semi-développées et donner les noms des composés (E) et (F).
- d- Proposer les deux tests permettant la mise en évidence de (G).
- e- Déduire la formule semi-développée du composé (G) et indiquer son nom.

**4-** On dose un volume $V_1 = 10\ mL$ d'une solution aqueuse contenant le composé (F) de concentration molaire $C_1$, additionné de quelques gouttes d'un indicateur coloré approprié, par une solution aqueuse d'hydroxyde de sodium $(Na^+ + OH^-)$ de concentration molaire $C_2 = 0{,}1\ mol\cdot L^{-1}$. L'équivalence acido-basique est obtenue par l'ajout d'un volume $V_2 = 20\ mL$ de la solution d'hydroxyde de sodium.

- a- Définir l'équivalence acido-basique.
- b- Déterminer la concentration molaire $C_1$ de la solution de (F).

# Physique (15 points)

## Exercice n°1 : (7 points) — Les parties A et B sont indépendantes

## Partie A

Avec un générateur de tension supposé idéal de **fem** $E$, un condensateur de capacité $C$ initialement déchargé, un conducteur ohmique de résistance $R = 1\ k\Omega$ et un interrupteur $K$, on réalise le montage de la **figure-1-** de la **page annexe**. À un instant de date $t = 0$, on ferme l'interrupteur $K$.

Un oscilloscope à mémoire permet de visualiser simultanément l'évolution, au cours du temps, de la tension $u(t)$ aux bornes du générateur sur la voie $Y_1$ et de la tension $u_c(t)$ aux bornes du condensateur sur la voie $Y_2$. On obtient les chronogrammes $\mathscr{C}_1$ et $\mathscr{C}_2$ de la **figure-2-**, $(\Delta)$ est la tangente à la courbe $\mathscr{C}_2$ à la date $t = 0$.

> [Figure-2- : $u(V)$ en fonction de $t(ms)$ — $\mathscr{C}_1$ : droite horizontale à $5\ V$ ; $\mathscr{C}_2$ : exponentielle croissante de 0 vers l'asymptote $5\ V$ ; tangente $(\Delta)$ passant par $\approx 5\ V$ à $t \approx 1\ ms$.]

**1-** Compléter le schéma de la **figure-1-** de la **page annexe** en y indiquant les branchements de l'oscilloscope permettant d'obtenir les chronogrammes de la **figure-2-**.

**2-**

- a- Identifier, en justifiant la réponse, parmi les deux courbes $\mathscr{C}_1$ et $\mathscr{C}_2$ celle qui correspond à la tension $u(t)$.
- b- Déduire la valeur de $E$.

**3-**

- a- Déterminer graphiquement la valeur de la constante de temps $\tau$ du dipôle RC.
- b- Déduire la valeur de la capacité $C$ du condensateur.

## Partie B

On réalise le filtre électrique (F) schématisé sur la **figure-3-** constitué par :

- un GBF délivrant une tension sinusoïdale $u_E(t) = 4\sin(2\pi N t)$ de fréquence $N$ réglable ;
- un condensateur de capacité $C$, une bobine d'inductance $L$ et de résistance interne $r = 10\ \Omega$ et un résistor de résistance $R = 53\ \Omega$.

La tension de sortie de ce filtre est de la forme : $u_S(t) = U_{Sm}\sin(2\pi N t + \varphi_S)$.

On rappelle qu'un filtre est passant lorsque le gain $G$ vérifie la condition : $G \geq G_0 - 3\ dB$ où $G_0$ est le gain maximal avec : $G = 20\log\dfrac{U_{Sm}}{U_{Em}}$.

La **figure-4-** représente la courbe d'évolution du gain $G$ en fonction de la fréquence $N$.

> [Figure-3- : circuit série RLC — GBF délivrant $u_E$, bobine $(L, r)$, condensateur $C$ et résistor $R$ ; tension de sortie $u_s$ prise aux bornes de $R$.]
>
> [Figure-4- : $G(dB)$ en fonction de $N(Hz)$ (échelle de 180 à 260 Hz) — courbe en cloche avec un maximum $G_0 \approx -1{,}5\ dB$ vers $N_0 \approx 225\ Hz$.]

**1-** En exploitant la courbe de la **figure-4-**, déterminer :

- a- a₁- le gain maximal $G_0$ du filtre ;

  a₂- les fréquences de coupure $N_1$ et $N_2$ avec $N_1 < N_2$.

- b- Préciser la nature (passe-bas, passe-haut ou passe-bande) du filtre.

**2-**

- a- Calculer la valeur du facteur de qualité $Q$ du filtre étudié, sachant qu'il s'exprime par : $Q = \dfrac{N_0}{\Delta N}$, $\Delta N$ est la largeur de la bande passante et $N_0$ est la fréquence propre.
- b- Pour $N = N_0$, déterminer la valeur de la tension maximale de sortie $U_{Sm_0}$.

**3-** On donne les expressions du facteur de qualité $Q = \dfrac{L\,2\pi N_0}{R + r}$ et du gain maximal $G_0 = 20\log\left(\dfrac{R}{R+r}\right)$.

- a- Déterminer les valeurs de l'inductance $L$ de la bobine et de sa résistance $r$.
- b- Déduire la valeur de la capacité $C$ du condensateur.

**4-** On règle la résistance du conducteur ohmique à une valeur $R' = 24\ \Omega$, sans changer les autres composants du circuit.

- a- Indiquer en le justifiant, si les grandeurs suivantes sont modifiées ou non :

  - la fréquence propre $N_0$ ;
  - la largeur $\Delta N$ de la bande passante.

- b- Dire, en le justifiant, si le filtre devient plus sélectif ou moins sélectif.

## Exercice n°2 : (5 points)

Une pointe verticale $S$ excite la surface libre d'un liquide contenu dans une cuve à onde en un point $O$ qui est l'origine d'un repère $(Oxy)$. Elle produit des vibrations verticales sinusoïdales, de fréquence $N$, d'amplitude $a = 3\ mm$ supposée constante et de phase initiale $\varphi_s$. L'élongation de la source a pour équation $y_s(t) = a\sin(2\pi N t + \varphi_s)$ pour $t \geq 0$. La source $S$ commence à vibrer à l'instant $t = 0$.

On néglige toute atténuation de l'amplitude et toute réflexion de l'onde au niveau des bords de la cuve à onde. La **figure-5-** ci-dessous représente l'aspect de la surface du liquide coupée par un plan vertical passant par $O$ à un instant $t_1 = 0{,}2\ s$.

> [Figure-5- : coupe verticale $y$ en fonction de $x$ — train d'ondes sinusoïdal d'amplitude 3 mm de part et d'autre de $O$ ; la distance $d$ entre les points $A$ et $B$ est indiquée.]

**1-** Décrire l'aspect de la surface du liquide en lumière ordinaire.

**2-** La distance qui sépare les points $A$ et $B$ selon la demi-droite $[Ox)$ est $d = 64\ mm$.

- a- Déterminer la longueur d'onde $\lambda$.
- b- Calculer la célérité $v$ de l'onde.
- c- En déduire la fréquence $N$ de vibration de la source $S$.

**3-** Écrire l'équation horaire $y_M(t, x)$ du mouvement d'un point $M$ de la demi-droite $[Ox)$ appartenant à la surface du liquide et situé à une distance $x$ du point $O$, lorsqu'il est atteint par l'onde.

**4-** Montrer que la phase initiale du mouvement de la source $S$ est $\varphi_s = 0$.

**5-** Déterminer sur la demi-droite $[Ox)$, les abscisses des points qui vibrent en opposition de phase avec la source à l'instant $t_1$.

## Exercice n°3 : (3 points) « Étude d'un document scientifique » — La modulation et la démodulation

> La modulation d'amplitude consiste à faire varier l'amplitude d'un signal de fréquence élevée en fonction d'un signal de basse fréquence. Ce dernier est celui qui contient l'information à transmettre (voix, par exemple, recueillie par un microphone), le premier étant le signal porteur (qu'on appelle porteuse).
>
> Le principe est simple : il repose sur la multiplication du signal porteur par le signal de basse fréquence (signal modulant) assujetti à un décalage (offset) judicieusement choisi.
>
> Si l'amplitude du signal modulant est supérieure au décalage, la valeur correspondante du taux de modulation $m$ est supérieure à 1. On parle de sur-modulation. Le signal résultant étant alors de la forme d'un « battements ».
>
> Une fois le signal reçu, il va falloir le démoduler pour pouvoir l'utiliser. La tension reçue va maintenant passer dans un filtre passe bande, dont les fréquences de coupures seront choisies autour des fréquences du son audible. Ainsi à la sortie du filtre, toutes les composantes de fréquence trop faible ou trop élevée seront supprimées et il ne restera que le signal à transmettre.
>
> On parle de modulation de fréquence par opposition à la modulation d'amplitude. En modulation de fréquence, l'information est portée par une modification de la fréquence de la porteuse, et non par une variation d'amplitude. La modulation de fréquence est plus fidèle que la modulation d'amplitude pour transmettre un message dans des conditions difficiles (atténuation et bruit importants).
>
> *(www.Wikipédia.fr)*

**Questions :**

En exploitant le texte :

**1-** Définir la modulation d'amplitude.

**2-** Donner la condition nécessaire pour éviter la sur-modulation.

**3-** Expliquer le rôle du filtre passe-bande.

**4-** Dégager l'avantage de la modulation de fréquence par rapport à la modulation d'amplitude.
