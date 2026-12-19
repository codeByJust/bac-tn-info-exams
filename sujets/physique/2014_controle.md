---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2014
session: Contrôle
---

# Chimie (5 points)

On réalise le montage de la **figure 1**, constitué de deux lames métalliques, l'une en cuivre (Cu) et l'autre en argent (Ag). Les deux lames plongent dans une solution aqueuse de sulfate de cuivre II $(CuSO_4)$, de volume $V = 50\ mL$ et de concentration molaire $C = 10\cdot10^{-3}\ mol\cdot L^{-1}$. Un générateur G de **fem** E, impose une tension aux bornes des deux lames. À la fermeture du circuit, on constate le passage d'un courant électrique. Après une certaine durée d'électrolyse, la lame de cuivre devient plus épaisse, tandis que celle d'argent devient plus mince.

> [Figure 1 : électrolyseur — générateur G, interrupteur k et résistor R ; lame de cuivre (Cu) et lame d'argent (Ag) plongeant dans la solution $(Cu^{2+} + SO_4^{2-})$.]

**1-**

- a- Écrire l'équation de la transformation chimique qui a lieu, au niveau de chacune des deux lames, au cours de l'électrolyse.
- b- En déduire l'équation bilan de la réaction chimique qui a lieu.
- c- Justifier qu'il s'agit bien d'une réaction d'oxydoréduction.

**2-** Préciser le sens de circulation du courant dans le circuit et la polarité du générateur.

**3-** Au cours de l'électrolyse de la solution aqueuse de $CuSO_4$ et à un instant t, la masse de cuivre déposé est $m = 2{,}54\ mg$.

- a- Calculer la quantité de matière de cuivre déposé à cet instant t et déduire la quantité de matière d'argent ionisé en $Ag^+$.
- b- Déterminer, à cet instant, la nouvelle concentration de la solution aqueuse en ions $Cu^{2+}$.
- c- Déterminer la diminution en masse de la lame d'argent.

**4-** Prévoir la nature de la solution obtenue après une longue durée de fonctionnement.

*On suppose que durant l'électrolyse, le volume V de la solution aqueuse reste constant et que les deux lames ne disparaissent pas complètement.*

**On donne : $M(Ag) = 108{,}0\ g\cdot mol^{-1}$ et $M(Cu) = 63{,}5\ g\cdot mol^{-1}$.**

# Physique (15 points)

## Exercice 1 (7 points)

Le quadripôle schématisé sur la **figure 2** est constitué d'un amplificateur opérationnel, supposé idéal et polarisé à $\pm 15\ V$, de deux conducteurs ohmiques de résistances respectives $R_1$ et $R_2$ et d'un condensateur de capacité C. Les tensions d'entrée et de sortie de ce quadripôle sont notées, respectivement, $u_E(t)$ et $u_S(t)$. Avec un générateur basse fréquence, on applique à l'entrée du quadripôle une tension sinusoïdale $u_E(t) = U_{Em}\sin(2\pi Nt)$, d'amplitude constante $U_{Em}$ et de fréquence N réglable.

La tension de sortie du quadripôle est : $u_S(t) = U_{Sm}\sin(2\pi Nt + \varphi_S)$.

> [Figure 2 : filtre actif — entrée $u_E(t)$ à travers le résistor $R_1$ (intensité $i_1$) vers l'entrée inverseuse $(-)$ ; résistor $R_2$ (intensité $i_2$) et condensateur C (intensité $i_C$) en parallèle entre l'entrée inverseuse et la sortie S ; entrée non inverseuse $(+)$ à la masse ; tension de sortie $u_S(t)$.]

**Partie A**

**1-** Justifier qu'il s'agit d'un quadripôle linéaire.

**2-** Exprimer l'intensité du courant d'entrée $i_1$ :

- a- en fonction de $u_E(t)$ et de $R_1$,
- b- en fonction de C, $R_2$, $u_S(t)$ et $\dfrac{du_S(t)}{dt}$.

**3-** Montrer que l'équation différentielle régissant les variations de $u_S(t)$ est :

$$R_1C\,\frac{du_S(t)}{dt} + \frac{R_1}{R_2}\,u_S(t) = -u_E(t)$$

**4-**

- a- Établir l'expression de la transmittance T de ce quadripôle et montrer que :

$$T = \frac{R_2}{R_1}\cdot\frac{1}{\sqrt{1 + (2\pi NR_2C)^2}}$$

- b- Déterminer les limites de la transmittance T, pour les hautes et les basses fréquences.
- c- En déduire qu'il s'agit d'un filtre électrique.
- d- Préciser sa nature (passe-bas, passe-haut, passe-bande).
- e- Déterminer l'expression de la fréquence de coupure $N_c$ de ce filtre.

**Partie B**

L'étude expérimentale de ce filtre, permet de tracer la courbe de réponse $G = f(N)$ donnée par la **figure 3**, avec G le gain du filtre et N la fréquence du signal d'entrée.

> [Figure 3 : $G(dB)$ en fonction de $N(Hz)$ (échelle logarithmique) — courbe plate à ~+2 dB jusqu'à ~100 Hz, −2 dB vers ~10³ Hz, −6 dB vers ~3·10³ Hz (passe-bas actif).]

**1-** Par exploitation de la courbe de réponse $G = f(N)$, déterminer :

- a- la valeur du gain maximal $G_0$ de ce filtre,
- b- la fréquence de coupure $N_c$, en précisant la méthode utilisée,
- c- la largeur de la bande passante de ce filtre.

**2-** Calculer la valeur de la capacité C du condensateur et la valeur de la résistance $R_1$ du conducteur ohmique, sachant que $R_2 = 220\ \Omega$.

**3-** On considère deux signaux électriques $S_1$ et $S_2$ de fréquences respectives, $N_1 = 300\ Hz$ et $N_2 = 900\ Hz$.

- a- Préciser, en le justifiant, le signal pour lequel le filtre en question est passant.
- b- Proposer une méthode expérimentale permettant de rendre ce filtre passant pour les deux signaux électriques $S_1$ et $S_2$, tout en gardant la valeur de $G_0$ constante.

**4-** Tracer, sur le graphique de la **figure 3** (de la feuille annexe de la **page 5/5** à rendre avec la copie), l'allure de la courbe de réponse $G = f(N)$ de ce filtre lorsque $N_2$ devient sa fréquence de coupure.

## Exercice 2 (5 points)

Une lame vibrante L, de fréquence N réglable, excite la surface libre de l'eau d'une cuve à ondes. Cette excitation donne naissance à une onde mécanique progressive rectiligne qui se propage à la surface de l'eau avec une célérité v. Pour assurer l'immobilité apparente de la surface de l'eau dans la cuve à ondes, on utilise un stroboscope de fréquence $N_e$ réglable.

À un instant $t_1$ donné, et pour une fréquence $N_1$ de la lame L, l'immobilité apparente de la surface de l'eau est obtenue pour une fréquence maximale $N_e$ du stroboscope égale à **20 Hz**. La surface de l'eau à l'instant $t_1$ est schématisée, sans échelle, sur la **figure 4**. Les lignes de la **figure 4** représentent les lieux des points d'élongation maximale de la surface de l'eau. Les points A, B et C de la **figure 4** sont des points particuliers du milieu de propagation et situés sur le même prolongement.

> [Figure 4 : vibreur relié au point O ; rides rectilignes parallèles (crêtes) avec les points A, B et C alignés sur le prolongement de O ; la distance $d_0$ entre A et C est indiquée.]

**1-**

- a- Donner la valeur de la fréquence $N_1$ de la lame L.
- b- Préciser l'état de vibration de chacun des points B et C par rapport au point A.

**2-**

- a- Déterminer la valeur de la longueur d'onde $\lambda$ de l'onde qui se propage, sachant que la distance entre A et C est $d_0 = 3{,}6\ cm$.
- b- En déduire la valeur de la célérité v de l'onde qui se propage.

**3-** Confirmer l'état de vibration de chacun des points B et C par rapport au point A, en se basant sur la valeur de la longueur d'onde $\lambda$.

**4-**

- a- Écrire l'équation horaire d'un point M situé, au repos, à une distance d du point A, sachant que l'équation horaire de A est : $y_A(t) = 2\cdot10^{-3}\sin(40\pi t)$, en m, pour $t \geq 0$.
- b- Donner l'équation horaire de M pour $d = 2{,}7\ cm$ et son état de vibration par rapport au point A.

**5-**

- a- Montrer que la distance $d_1$ parcourue par l'onde à l'instant $t_1$ est : $d_1 = 4{,}25\lambda$.
- b- En déduire la valeur de $t_1$.

## Exercice 3 (3 points) — Étude d'un document scientifique

> On appelle transmission hertzienne de l'information, la propagation libre des ondes hertziennes qui vont elles-mêmes transporter l'information. L'intérêt principal de la transmission hertzienne pour la radio, la télévision ou le téléphone, est l'absence de support matériel et la possibilité de transmission à longue portée sans trop d'amortissement. Parmi les procédés utilisés pour cette fin, on cite la modulation d'amplitude MA. Quand un animateur parle dans un microphone, ce dernier transforme le son de la voix en une tension électrique de basse fréquence. Cette tension est appelée le signal modulant ou signal informatif. On se sert de cette tension pour moduler l'amplitude d'une tension haute fréquence appelée signal porteur, c'est-à-dire le support qui transporte l'information. À partir de cette tension haute fréquence dont l'amplitude variera au rythme du signal informatif, on va générer, en appliquant cette tension à une antenne, une onde électromagnétique haute fréquence appelée onde modulée.
>
> **D'après Cedric.dispax.free.fr**

**Questions :**

**1-** Relever du texte les avantages de la transmission hertzienne.

**2-** Préciser le rôle du microphone dans une chaîne de modulation d'amplitude.

**3-** Comparer le signal modulant et le signal modulé, au niveau de la fréquence.

**4-** Donner les caractéristiques de l'onde modulée (amplitude et fréquence).

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « 2014_Controle_corrige »,
> corrigé du sujet de physique chimie de la section sciences de l'informatique, examen du
> baccalauréat 2014, session de contrôle). Rédaction d'origine conservée, y compris les coquilles
> d'impression ; le barème de chaque question est indiqué en fin de ligne.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1-a-**

$Ag \longrightarrow Ag^+ + 1e^-$

$Cu^{2+} + 2e^- \longrightarrow Cu$
*(barème : 2x0,25)*

**1-b-** $Cu^{2+} + 2Ag \longrightarrow Cu + 2Ag^+$
*(barème : 0,25)*

**1-c-** Il y a transfert d'électrons, donc il s'agit bien d'une réaction d'oxydo-réduction
*(barème : 0,5)*

**2-** Il y a une réduction au niveau de la lame de cuivre, par la suite, à l'extérieur de l'électrolyseur, les électrons circulent de la lame de Ag vers la lame de Cu. Ainsi le courant circule de Cu vers Ag.
La lame de Ag est reliée au pôle positif du générateur.
*(barème : 2x0,5)*

**3-a-** $n_{Cu} = m(Cu) / M(Cu) = 4.10^{-5}$ mol.
D'après l'équation bilan, on a : $n(Cu) = n(Ag) / 2$. $n(Ag\ ionisé) = 8.10^{-5}$ mol
*(barème : 0,25 + 0,5)*

**3-b-** $n_0(Cu^{2+}) = C.V = 50.10^{-5}$ mol,
$n(Cu^{2+} restant) = n_0 - n_{dép} = 46.10^{-5}$ mol.
Par la suite $[Cu^{2+}] = n / V = 9{,}2. 10^{-3}$ mol.L⁻¹.
*(barème : 0,5x2)*

**3-c-** $\Delta m = n(Ag\ ionisé) \times M(Ag) = 8{,}64$ mg.
*(barème : 0,25x2)*

**4** Au bout d'un temps suffisamment long la solution tend vers une solution de sulfate d'argent.
*(barème : 0,5)*

## Physique (15 points)

**Exercice 1 (7 points)**

**A-1** À l'entrée du quadripôle on applique une tension sinusoïdale, on reçoit à la sortie une tension sinusoïdale de même fréquence que $u_E(t)$. Ainsi, le quadripôle est linéaire.
*(barème : 0,25)*

**2-a** $u_E(t) = R_1.i_1$, par la suite $i_1 = u_E(t) / R_1$ ;
*(barème : 0,25)*

**2-b** $i_1 = i_2 + i_C + i^-$, avec $i^- = 0$, d'autre part on a :

$u_S(t) + u_{R_2} = 0 \Rightarrow i_2 = -\frac{u_S(t)}{R_2}$.

$u_S(t) + u_C = 0 \Rightarrow i_C = -C\frac{du_S(t)}{dt}$.

$i_1 = i_2 + i_C = -\frac{u_S(t)}{R_2} - C\frac{du_S(t)}{dt}$.
*(barème : 0,25x3)*

**3**

$i_1 = i_2 + i_C$

$\frac{u_E(t)}{R_1} = -\frac{u_S(t)}{R_2} - C\frac{du_S(t)}{dt}$.

Par la suite : $R_1C\frac{du_S(t)}{dt} + \frac{R_1}{R_2}u_S(t) = -u_E(t)$.
*(barème : 0,25)*

**4-a**

Par exploitation de la construction de Fresnel on aurait :

> [Figure : construction de Fresnel : vecteur horizontal $(R_1/R_2)U_{Sm}$, vecteur vertical $R_1C\omega U_{Sm}$, résultante $U_{Em}$ ; angle $\Delta\varphi$ marqué entre la résultante et l'axe horizontal ; axe de référence $\varphi=0$ partant de l'origine $O$ vers la gauche.]

$(U_{Em})^2 = \left(\frac{R_1}{R_2}\right)^2 U_{Sm}^2 + (2\pi NR_1C)^2 U_{Sm}^2$.

Par la suite on a :

$T = \frac{1}{\sqrt{\left(\frac{R_1}{R_2}\right)^2 + (2\pi NR_1C)^2}} = \left(\frac{R_1}{R_2}\right).\frac{1}{\sqrt{1 + (2\pi NR_2C)^2}}$.
*(barème : 0,25x3)*

**4-b**

Lorsque N tend vers zéro, T tend vers $\left(\frac{R_2}{R_1}\right)$.

Lorsque N tend vers l'infini, T tend vers zéro.
*(barème : 0,25x2)*

**4-c** La valeur de la transmittance T du quadripôle dépend de la fréquence du signal d'entrée.
*(barème : 0,25)*

**4-d** Il s'agit d'un filtre passe-bas
*(barème : 0,25)*

**4-e** $T = \frac{T_0}{\sqrt2} \Rightarrow 2\pi R_2CN_C = 1$, par la suite $N_C = \frac{1}{2\pi R_2C}$.
*(barème : 0,25x2)*

**B-1-a** $G_0 = 2$ dB
*(barème : 0,25)*

**1-b** $N_C = 700$ Hz pour $G = G_0-3dB= -1dB$
*(barème : 0,25x2)*

**1-c** $\Delta N=700Hz$
*(barème : 0,25)*

**2** $N_C = \frac{1}{2\pi R_2C} \Rightarrow C = \frac{1}{2\pi R_2N_C} = 1\mu F$
*(barème : 0,25)*

$G_0 = 20.\log\left(\frac{R_2}{R_1}\right)$, par la suite $\frac{R_2}{R_1} = 10^{(G_0/20)}$.

$R_1 = 174{,}6\,\Omega$.
*(barème : 0,25x2)*

**3-a** Le filtre est passant pour $S_1$ car $N_1$ appartient à la bande passante.
*(barème : 0,25x2)*

**3-b** Il faut augmenter la valeur de $N_C$ et cela par diminution de la valeur de la capacité C.
*(barème : 0,5)*

**4** Les deux courbes ont la même valeur de $G_0$ des fréquences de coupure différentes.
*(barème : 0,5)*

**Exercice 2 (5 points)**

**1-a** $N_1 = N_e = 20$ Hz.
*(barème : 0,5)*

**1-b** Les points A et C ont la même élongation (situés sur les lieux des points dont l'élongation est maximale), ainsi ils vibrent en phase.
Le point B est caractérisé par son élongation minimale, ainsi il vibre en opposition de phase par rapport à A .
*(barème : 0,25x2)*

**2-a** $d_0 = 3\lambda$, par la suite $\lambda = 1{,}2$ cm.
*(barème : 0,25x2)*

**2-b** $\lambda = v.T$ , par conséquent $v = 0{,}24$ m.s⁻¹.
*(barème : 0,25x2)*

**3** B vibre en opposition de phase par rapport au point A car il est situé à une distance de $(2k+1)\lambda/2$ par rapport à A.
Par contre C est situé à un multiple de $\lambda$ par rapport à A, ainsi il vibre en phase par rapport au point A.
*(barème : 0,5x2)*

**4-a** $y_M(t) = 2.10^{-3}\sin(40\pi t - 2\pi d / \lambda)$ pour $t \geq d / v$.
*(barème : 0,5)*

**4-b** $y_M(t) = 2.10^{-3}\sin(40\pi t - \pi / 2)$ , car $d = (9/4)\lambda$.
Le point M vibre en quadrature retard de phase par rapport au point A.
*(barème : 0,5)*

**5-a** À l'instant $t_1$ le front d'onde est à la distance de $4{,}25\lambda$ de la source O, car le lieu des points d'élongation maximale observé est à $4\lambda$ de O.
*(barème : 0,5)*

**5-b** $d = vt_1$, par la suite $t_1 = 0{,}21$ s.
*(barème : 0,25x2)*

**Exercice 3 (3 points) « Document scientifique »**

**1** Absence de support matériel, possibilité de transmission à longue portée sans trop d'amortissement.
*(barème : 0,5x2)*

**2** Transformer le son de la voix en une tension électrique de basse fréquence.
*(barème : 0,5)*

**3** $N_{(porteuse)}$ très grande par rapport à la fréquence N de la tension modulante ;
*(barème : 0,5)*

**4** La fréquence est celle de la porteuse. L'enveloppe est celle du signal modulant
Ainsi, l'amplitude varie avec la fréquence du signal modulant
*(barème : 0,5x2)*
