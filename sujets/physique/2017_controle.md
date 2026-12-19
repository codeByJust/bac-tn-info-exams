---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2017
session: Contrôle
---

# Chimie (5 points)

La pile Daniell (P), schématisée sur la **figure 1**, est constituée de deux demi-piles A et B, reliées par un pont salin. La demi-pile A est constituée d'une lame de zinc qui plonge dans une solution aqueuse de sulfate de zinc de concentration molaire $C_1 = 0{,}50\ mol\cdot L^{-1}$ et de volume $V_1 = 100\ mL$.

La demi-pile B est constituée d'une lame de cuivre qui plonge dans une solution aqueuse de sulfate de cuivre de concentration molaire $C_2 = C_1$ et de volume $V_2 = V_1$.

Un voltmètre, placé aux bornes de la pile, indique une tension initiale $U_0 = V_{Cu} - V_{Zn} = 1{,}1\ V$.

> [Figure 1 : pile Daniell — lame de Zn plongeant dans une solution de $Zn^{2+}$ (demi-pile A) ; lame de Cu plongeant dans une solution de $Cu^{2+}$ (demi-pile B) ; les deux compartiments reliés par un pont salin.]

**1-**

- a- Nommer la tension $U_0$.
- b- En déduire la polarité de la pile (P).

**2-**

- a- Donner le symbole de (P).
- b- Écrire l'équation chimique associée à cette pile.
- c- Préciser le rôle du pont salin.

**3-** Lorsque la pile (P) débite du courant à travers un conducteur ohmique, il se forme progressivement un dépôt au niveau de l'une des deux électrodes.

- a- Préciser le sens du courant dans le circuit extérieur à la pile (P).
- b- Écrire les équations des transformations chimiques ayant lieu au niveau de chacune des deux lames.
- c- En déduire l'équation bilan de la réaction chimique qui a lieu lorsque la pile débite du courant.
- d- Préciser l'électrode au niveau de laquelle il y a formation du dépôt.
- e- Préciser le métal qui se dépose.

**4-** Après une certaine durée de fonctionnement, la concentration de la pile (P) en ions $Zn^{2+}$ atteint la valeur $[Zn^{2+}] = 0{,}70\ mol\cdot L^{-1}$.

- a- Préciser la nouvelle concentration de la pile en ions $Cu^{2+}$.
- b- Calculer la masse $m$ du métal déposé.

*On suppose que durant l'électrolyse aucune des deux lames ne disparaît et que les volumes des solutions demeurent constants. Donnée : $M(Cu) = 63{,}5\ g\cdot mol^{-1}$.*

# Physique (15 points)

## Exercice 1 (6,5 points)

## I-

Avec un générateur de courant, un condensateur de capacité C, un conducteur ohmique de résistance R et deux interrupteurs $K_1$ et $K_2$, on réalise le montage de la **figure 2**. Le générateur délivre un courant d'intensité constante $I_0 = 18\ \mu A$.

> [Figure 2 : générateur de courant $I_0$ en série avec l'interrupteur $K_1$ ; condensateur C en parallèle avec l'interrupteur $K_2$.]

**1-** Initialement, l'interrupteur $K_1$ étant ouvert, on ferme $K_2$. Justifier l'utilité d'une telle opération.

**2-** À un instant $t = 0$, on ouvre $K_2$ et on ferme $K_1$. Un système d'acquisition permet de suivre l'évolution temporelle de la tension $u_C(t)$ aux bornes du condensateur. Les résultats de mesures permettent d'obtenir la courbe de la **figure 3**.

> [Figure 3 : $u_c(V)$ en fonction de $t(s)$ de 0 à 10 — droite croissante passant par l'origine ; graduations 4 / 8 / 12 en ordonnée et 2 / 4 / 6 / 8 en abscisse ; la tension atteint ~14 V à $t = 10\ s$.]

- a- Donner une relation entre la charge instantanée $q(t)$ du condensateur et l'intensité du courant $I_0$.
- b- En déduire que $u_C = \dfrac{I_0\,t}{C}$.
- c- Déterminer, graphiquement, la valeur de la capacité C.
- d- Calculer la valeur de l'énergie $W_e$ emmagasinée dans le condensateur à l'instant $t_1 = 8\ s$.

## II-

On considère le montage constitué du même condensateur de capacité C, d'un conducteur ohmique de résistance $R = 1\ k\Omega$, d'un interrupteur K et d'un générateur de tension de **fem** E. Le schéma du montage est donné par la **figure 4**.

> [Figure 4 : circuit série — générateur de tension de **fem** E, interrupteur K, résistor R et condensateur C, intensité i.]

**1-** Montrer que l'équation différentielle régissant les variations de la tension $u_C(t)$ est de la forme :

$$\frac{du_C}{dt} + \frac{1}{\tau}\,u_C = \frac{E}{\tau} \quad \text{, avec } \tau = RC$$

**2-** Vérifier que $u_C = A\left(1 - e^{-\alpha t}\right)$ est solution de cette équation différentielle pour une condition sur les constantes A et $\alpha$ que l'on précisera.

**3-** On réalise le montage du circuit de la **figure 4**. À un instant $t = 0$, on ferme le circuit et on suit l'évolution au cours du temps de la tension $u_C(t)$. Cette évolution est donnée par la courbe de la **figure 5**. Par exploitation de cette courbe :

> [Figure 5 : $u_C(V)$ en fonction de $t(ms)$ de 0 à 70 — exponentielle croissante de 0 vers l'asymptote 6 V.]

- a- Préciser la valeur de E.
- b- Déterminer la valeur de $u_C(t)$ pour $t = \tau$.
- c- En déduire la valeur de la constante de temps $\tau$ et retrouver celle de C.

## Exercice 2 (5,5 points)

La chaîne simplifiée qui assure la transmission d'un signal basse fréquence par modulation d'amplitude est schématisée sur la **figure 6**. Ce signal correspond à une tension sinusoïdale.

Les tensions électriques $u_1(t)$, $u_2(t)$ et $U_0$ sont appliquées à l'entrée du multiplicateur X, comme l'indique le schéma de la **figure 6**.

> [Figure 6 : multiplicateur X — entrée 1 : $u_1(t)$ (porteuse) ; entrée 2 : $u_2(t) + U_0$ ; sortie : $u_3(t)$.]

À la sortie du multiplicateur, on obtient une tension $u_3(t)$.

**1-** Indiquer, parmi les tensions électriques $u_1(t)$, $u_2(t)$, $u_3(t)$ et $U_0$, celle qui correspond au signal modulé, au signal modulant, à la porteuse et à la tension de décalage.

**2-** Justifier le recours à la modulation d'amplitude d'un signal basse fréquence.

**3-** L'illustration de la modulation d'amplitude d'un signal basse fréquence nous donne l'oscillogramme du signal modulé schématisé sur la **figure 7**.

> [Figure 7 : onde modulée en amplitude — échelle : 3 V et 0,5 ms indiqués sur les axes.]

- a- Déterminer les valeurs des fréquences $N_P$ de la porteuse et N du signal modulant.
- b- Préciser la valeur maximale $U_{Smax}$ et la valeur minimale $U_{Smin}$ de l'amplitude du signal modulé.
- c- Calculer la valeur du taux de modulation $m$ dont l'expression est :

$$m = \frac{U_{Smax} - U_{Smin}}{U_{Smax} + U_{Smin}}$$

  En déduire la qualité de cette modulation.

- d- Déterminer la valeur de la tension de décalage et préciser son intérêt pratique, sachant que l'amplitude du signal modulant est $U_m = 2\ V$.

**4-** Le traitement du signal modulé est assuré par un montage constitué de trois étages (1), (2), (3) et dont le schéma est donné sur la **figure 8**.

> [Figure 8 : démodulateur — étage (1) : circuit LC accordé (bobine + condensateur $C_1$) relié à une antenne ; étage (2) : diode en série avec un résistor $R_2$ en parallèle avec le condensateur $C_2$ ; étage (3) : condensateur $C_3$ en série avec un résistor $R_3$.]

Les tensions (a), (b), (c) de la **figure 9**, représentent les tensions de sortie des trois étages du montage. Attribuer à chaque étage la tension de sortie correspondante. Justifier la réponse.

> [Figure 9 : trois oscillogrammes — (a) : onde modulée en amplitude ; (b) : signal créneau/onde modulée redressée ; (c) : sinusoïde basse fréquence.]

## Exercice 3 (3 points) — Document scientifique

## Bandes magnétiques et DVD

> Le signal numérique présente l'avantage d'être facilement et fidèlement reproductible. Par contre, le signal analogique est sensible aux parasites et peut s'altérer dans le temps. Une bande magnétique s'étire et se rétrécie provoquant des distorsions de l'enregistrement. Le signal se dégrade un peu avec le temps et à chaque lecture. Dans le cas d'un signal numérique, les contraintes liées à la température sont écartées puisque les informations sont stockées grâce à des systèmes électroniques composés de circuits logiques bloqués dans un état haut pour « 1 » et bas pour « 0 ». Lors de la transmission du signal, l'information peut être contrôlée. Le signal numérique est aussi facilement cryptable et cela permet d'améliorer la sécurité des transmissions. La courte durée de vie des technologies matérielles peut entraîner brutalement la perte de beaucoup d'informations. Pour les CD et DVD, les ordres de grandeur de durée de vie sont de quelques dizaines d'années. De plus le format de l'enregistrement sera aussi très dépendant de la durée d'existence des logiciels utilisés. Cependant, il est important de noter que l'analogique constitue toujours les points d'entrée (microphone…) et les points de sortie (haut parleur, capteurs…) notamment dans le domaine de l'audio.
>
> **culturesciencesphysique.ens-lyon.fr**

**Questions :**

**1-** Préciser, la nature du signal stocké, dans le cas d'une bande magnétique et le cas d'un DVD.

**2-** Donner les inconvénients du stockage d'un signal analogique.

**3-** Citer deux avantages relatifs à la transmission d'un signal numérisé.

**4-** Justifier le recours à la conversion numérique-analogique d'un signal pour qu'il soit perceptible par nos sens.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « 2017_Controle_corrige »,
> examen du baccalauréat 2017, session de contrôle, épreuve sciences physiques, section Sciences de
> l'informatique). Barème et rédaction d'origine conservés, y compris les coquilles d'impression.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1-a-** $U_0$ la fem de la pile

**b-** $U_0 = V_{Cu} - V_{Zn} > 0$ ; $Cu$ la borne $+$ et $Zn$ la borne $-$

**2-a-** $Zn|Zn^{2+}(C_1)\ ||Cu^{2+}(C_2)|Cu$

**b-** $Zn + Cu^{2+} \rightarrow Zn^{2+} + Cu$

**c-** Assurer la fermeture du circuit et la neutralité électrique des solutions

**3-a-** Le courant circule à l'extérieur de la pile de la lame de cuivre vers la lame de zinc

**b-**

$Zn \longrightarrow Zn^{2+} + 2e^-$

$Cu^{2+} + 2e^- \longrightarrow Cu$

**c-** $Zn + Cu^{2+} \longrightarrow Zn^{2+} + Cu$

**d-** électrode de cuivre

**e-** dépôt de cuivre

**4-a-**

On a: $n(Zn^{2+}) = n_{initial}(Zn^{2+}) + n_{formé}(Zn^{2+}) = [Zn^{2+}].V$ avec $n_{formé}(Zn^{2+}) = n_{disparu}(Cu^{2+})$

$\Rightarrow n_{disparu}(Cu^{2+}) = [Zn^{2+}].V - [Zn^{2+}]_{initial}.V = 2.10^{-2}\,mol$

$n_{restant}(Cu^{2+}) = [Cu^{2+}]_{initial}.V - n_{disparu}(Cu^{2+}) = 3.10^{-2}\,mol$

$\Rightarrow [Cu^{2+}]_{restant} = 0{,}3\,mol.L^{-1}$

**b-** $m(Cu)_{déposée} = n(Cu^{2+})_{disparu}.M(Cu) = 2.10^{-2}.63{,}5 = 1{,}27\,g$

## Physique (15 points)

**Exercice 1 (6,5 points)**

**I-1-** Pour assurer la décharge totale du condensateur

**2-a-** $I_0 = \frac{q}{t}$

**b-** $u_C = \frac{q}{C} = \frac{I_0t}{C}$

**c-** La pente de la droite étant $p = \frac{I_0}{C}$ $\Rightarrow C = \frac{I_0}{p} = 12\mu F$ avec $p = 1{,}5\,V.s^{-1}$

**d-** $W_e = \frac{1}{2}Cu_C^2$

A.N: $W_e = 0{,}5.12.10^{-6}.(12)^2 = 864\mu J$

**II-1**

Par application de la loi des mailles, on a :

$u_R + u_C - E = 0 \Rightarrow Ri + u_C = E$ avec $i = \frac{dq}{dt} = C\frac{du_C}{dt}$

$\Rightarrow \frac{du_C}{dt} + \frac{1}{RC}u_C = \frac{E}{RC}$

> [Figure : circuit série fermé par l'interrupteur $(K)$ : générateur de f.é.m. $E$, conducteur ohmique $R$ (tension $U_R$), condensateur $C$ (tension $U_C$), intensité $i$ orientée vers le haut à la sortie du générateur.]

**2-**

$u_C(t) = A(1 - e^{-\alpha t})$

$\frac{du_C}{dt} = \alpha Ae^{-\alpha t}$

$\Rightarrow \alpha Ae^{-\alpha t} + \frac{A}{RC} - \frac{A}{RC}e^{-\alpha t} = A\left(\alpha - \frac{1}{RC}\right)e^{-\alpha t} + \frac{A}{RC} = \frac{E}{RC}$

pour que $u_C$ soit une solution de l'équation différentielle, il faut que :

$\alpha - \frac{1}{RC} = 0 \Rightarrow \alpha = \frac{1}{RC} = \frac{1}{\tau}$ **et** $\frac{A}{RC} = \frac{E}{RC} \Rightarrow A = E$

**Conditions :** $A = E$ et $\alpha = 1/\tau$

**3-a-** $E=6V$

**b-** $u_C(t=\tau) = 0{,}63E = 3{,}8\,V$

**c-** graphiquement : $\tau = 12\,ms$

$C = \frac{\tau}{R} = 12\mu F$

**Exercice 2 (5,5)**

**1-** $u_1(t)$ : la porteuse ; $u_2(t)$ : signal modulant ; $u_3(t)$ : le signal modulé ; $U_0$= tension de décalage

**2-** assurer la transmission à grande distance

**3-a-** $T = 8\times0{,}5\,10^{-3} = 4.10^{-3}\,s$ ; $N = 250\,Hz$
$T_p = 0{,}2\,10^{-3}\,s$ , $N_p = 5kHz$

**b-** $U_{Smax} = 9V$, $U_{Smin} = 3V$

**c-** $m = \frac{9-3}{9+3} = 0{,}5$ il s'agit d'une bonne modulation

**d-**

$m = \frac{U_m}{U_0}$ , $U_0 = \frac{U_m}{m} = 4V$ ;

La tension de décalage permet d'observer la bande centrale dans le spectre de fréquence.

**4-** (1)-(b) : résonateur (récepteur)
(2)-(c) : détecteur d'enveloppe
(3)-(a) : filtre passe-haut pour éliminer $U_0$

**Exercice 3 (3 points)**

**1-** analogique pour la bande magnétique et numérique pour un DVD

**2-** sensible aux parasites et s'altère avec le temps

**3-** contrôlable et facilement cryptable

**4-** Seul l'analogique est perceptible par nos sens
