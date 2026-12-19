---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2015
session: Principale
---

# Chimie (5 points)

On réalise la pile électrochimique (P) dont le schéma est donné par la **figure 1**, avec $[Zn^{2+}] = 0{,}10\ mol\cdot L^{-1}$ et $[Cu^{2+}] = 0{,}10\ mol\cdot L^{-1}$.

> [Figure 1 : pile Daniell — lame Cu dans $(Cu^{2+})$, lame Zn dans $(Zn^{2+})$, les deux compartiments reliés par un pont salin ; circuit extérieur avec interrupteur K, résistor R et ampèremètre (A).]

Les deux compartiments de la pile ont le même volume $V = 50\ mL$. La mesure de la **fem** initiale $E_i$ de la pile (P) donne $E_i = -1{,}10\ V$. À un instant $t = 0$, on ferme le circuit.

**1-** Donner le symbole de la pile (P).

**2-**

- a- Préciser les couples redox mis en jeu.
- b- Écrire l'équation chimique associée à (P).

**3-**

- a- Préciser la polarité de la pile (P).
- b- En déduire le sens de circulation du courant dans le circuit extérieur de la pile (P) à travers un conducteur ohmique de résistance R.

**4-**

- a- Écrire les équations des transformations chimiques qui ont lieu au niveau des électrodes de la pile (P).
- b- En déduire l'équation bilan de la réaction spontanée qui a lieu lorsque la pile débite.

**5-** Après une certaine durée de fonctionnement, on ouvre le circuit. La nouvelle concentration de la pile en ions $Cu^{2+}$ est égale à $0{,}07\ mol\cdot L^{-1}$.

- a- En déduire la nouvelle concentration de la pile (P) en ions $Zn^{2+}$.
- b- Calculer la masse $m$ de cuivre déposé au cours de cette transformation.

**Donnée : $M(Cu) = 63{,}5\ g\cdot mol^{-1}$.**

*On supposera que durant le fonctionnement de la pile, les volumes des solutions restent constants et qu'aucune des deux électrodes ne disparait complètement.*

# Physique (15 points)

## Exercice 1 (6 points)

On réalise le montage série de la **figure 2**, constitué d'une bobine B d'inductance L et de résistance r, d'un conducteur ohmique de résistance $R_0 = 100\ \Omega$, d'un générateur de tension de **fem** $E = 5\ V$ et d'un interrupteur K.

> [Figure 2 : circuit série — générateur de tension de **fem** E, interrupteur K, bobine (L, r) et résistor $R_0$, intensité i.]

**1-** Montrer que l'équation différentielle régissant la variation de l'intensité $i(t)$ du courant électrique est de la forme :

$$\frac{di}{dt} + \frac{1}{\tau}\,i = \frac{E}{L} \quad \text{, avec } \tau = \frac{L}{R_0 + r}$$

**2-** Vérifier que : $i(t) = A\left(1 - e^{-\frac{t}{\tau}}\right)$ est solution de cette équation différentielle pour une expression de A que l'on précisera.

**3-** Déterminer l'expression de l'intensité maximale $I_0$ du courant qui circule dans le circuit.

**4-** À un instant $t = 0$, on ferme le circuit. Un oscilloscope permet de suivre l'évolution de la tension $u_B(t)$ aux bornes de la bobine. Le chronogramme de la **figure 3** donne la variation de la tension $u_B(t)$, avec $(\Delta)$ la tangente à la courbe $u_B(t)$ à l'instant $t = 0$.

> [Figure 3 : $u_B(V)$ en fonction de $t(ms)$ de 0 à 80 — exponentielle décroissante de 5 V vers l'asymptote 1 V ; tangente $(\Delta)$ en pointillés passant par ~2,7 V à $t \approx 15\ ms$.]

- a- Déterminer la valeur de la constante de temps $\tau$ du dipôle RL, en précisant la méthode utilisée.
- b- Évaluer la durée du régime transitoire et la comparer à la valeur de $\tau$.
- c- Préciser la valeur de la tension aux bornes de la bobine et celle aux bornes du résistor, aux instants $t_1 = 16\ ms$ et $t_2 = 70\ ms$.
- d- En déduire la valeur de l'intensité maximale $I_0$ du courant qui circule dans le circuit.
- e- Déterminer la valeur de la résistance r et celle de l'inductance L de la bobine.

## Exercice 2 (6 points)

## Partie I

On considère le montage de la **figure 4**, constitué d'un amplificateur opérationnel supposé idéal et de deux conducteurs ohmiques de résistances $R_1$ et $R_2$. La tension de polarisation de l'amplificateur est $\pm U_{Sat}$.

> [Figure 4 : ampli-op — entrée inverseuse $(-)$ reliée au point d'entrée $u_E(t)$ avec l'intensité i et la tension différentielle $\varepsilon$ ; entrée non inverseuse $(+)$ reliée au point A, milieu du pont $R_1$ (entre A et la sortie S) et $R_2$ (entre A et la masse M) ; tension de sortie $u_S(t)$.]

**1-**

- a₁- Montrer, par application de la loi des mailles, que :

$$\varepsilon = \frac{R_2}{R_1+R_2}\,u_S(t) - u_E(t)$$

- a₂- Justifier que pour $\varepsilon > 0$, on a : $u_E(t) < \dfrac{R_2}{R_1+R_2}\,U_{Sat}$.
- a₃- Justifier que pour $\varepsilon < 0$, on a : $u_E(t) > -\dfrac{R_2}{R_1+R_2}\,U_{Sat}$.

**2-** En déduire qu'il s'agit d'un comparateur à deux seuils de basculement.

## Partie II

À l'amplificateur opérationnel et les conducteurs ohmiques $R_1$ et $R_2$ du montage de la **figure 4**, on associe un condensateur de capacité C et un conducteur ohmique de résistance R. On obtient ainsi le montage de la **figure 5**.

> [Figure 5 : multivibrateur astable — condensateur C entre le point d'entrée (entrée inverseuse) et la masse ; résistor R entre la sortie S et l'entrée inverseuse ; entrée non inverseuse reliée au point A, milieu du pont $R_1$ (entre A et la sortie $u_S$) et $R_2$ (entre A et la masse M) ; tensions $\varepsilon$, $u_S(t)$.]

Un oscilloscope, convenablement branché, donne l'évolution des tensions $u_E(t)$ et $u_S(t)$. Après une certaine durée de fonctionnement, on obtient les oscillogrammes $\mathscr{C}_1$ et $\mathscr{C}_2$ de la **figure 6**.

> [Figure 6 : tension en fonction du temps — $\mathscr{C}_1$ : créneaux entre ±5 V ; $\mathscr{C}_2$ : exponentielles alternées entre les seuils de basculement ; instants $t_1$ et $t_2$ marqués ; échelle : 5 V et 1 ms.]

**1-**

- a- Justifier que $\mathscr{C}_1$ correspond à la tension de sortie $u_S(t)$.
- b- Préciser ce qui se passe au niveau de la tension de sortie du montage de la **figure 5**, aux instants $t_1$ et $t_2$ mentionnés sur la **figure 6**.

**2-** Par exploitation des oscillogrammes de la **figure 6** :

- a- préciser les valeurs des seuils de basculement bas $u_{BH}$ et haut $u_{HB}$ du multivibrateur,
- b- donner les valeurs des tensions des niveaux bas $E_B$ et haut $E_H$ du multivibrateur, lors de son fonctionnement,
- c- donner la durée $T_1$ du niveau haut et la durée $T_2$ du niveau bas du multivibrateur,
- d- en déduire la valeur du rapport cyclique $\delta = \dfrac{T_1}{T}$, avec $T = T_1 + T_2$,
- e- déterminer la valeur de la résistance R du conducteur ohmique sachant que :

$$T_1 = T_2 = RC\log\left(1 + \frac{R_2}{R_1}\right) \quad \text{, avec } R_2 = 4R_1 \text{ et } C = 0{,}1\ \mu F$$

## Exercice 3 (3 points) — Étude d'un document scientifique

## Le son

> Les physiologistes s'accordent à dire que l'oreille humaine moyenne ne perçoit les sons que dans une plage de fréquences située entre 16 Hz et 20 kHz. Cette plage de fréquences est appelée le spectre sonore audible. La sensibilité de l'oreille humaine diminue progressivement aux fréquences extrêmes et varie selon les individus. En effet, la perception des aigues diminue notamment avec l'âge et celle des graves se confond, finalement, avec celle des vibrations, on ne peut désigner de limite absolue. En dessous de 10 Hz, les vibrations du milieu sont appelées infrasons, au dessus de 20 kHz, on parle d'ultrasons et à partir de 1 GHz, c'est l'hyperperson. En gros, les sons graves correspondent à une fréquence faible. Par contre, le son aigu correspond à une fréquence élevée. Le son est dit plus "aigu" quand son spectre est centré sur les hautes fréquences.
>
> **D'après : Guichetdusavoir.org**

**Questions :**

**1-** Donner le domaine des fréquences audibles pour l'être humain.

**2-** Préciser les fréquences qui caractérisent un son aigu et celles qui caractérisent un son grave.

**3-** Justifier que l'ultrason est une vibration non audible.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « 2015_Principale_corrige »,
> épreuve sciences physiques 2015, session principale, section Sciences de l'informatique).
> Barème et rédaction d'origine conservés, y compris les coquilles d'impression.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1-** $Cu | Cu^{2+} (0{,}1 mol.L^{-1}) || Zn^{2+} (0{,}1 mol.L^{-1}) | Zn$

**2-a-** $Cu^{2+}/Cu$      et      $Zn^{2+}/Zn$

**2-b-** $Cu + Zn^{2+} \rightleftharpoons Cu^{2+} + Zn$

**3-a-** $E_i = V_{BD} - V_{BG} < 0 \Rightarrow V_{BD} < V_{BG}$, donc la lame de Cu (+) et la lame de Zn (−).

**3-b-** Dans le circuit extérieur de la pile, le courant circule de la lame de cuivre vers la lame de zinc.

**4-a-** Au niveau de la lame de cuivre : $Cu^{2+} + 2e^- \longrightarrow Cu$

Au niveau de la lame de zinc : $Zn \longrightarrow Zn^{2+} + 2e^-$

**4-b-** L'équation bilan de la transformation spontanée : $Zn + Cu^{2+} \longrightarrow Zn^{2+} + Cu$

**5-a-** Les deux solutions ont le même volume V=50mL. D'autre part, d'après l'équation bilan, il y a autant d'ions $Zn^{2+}$ qui apparaissent que d'ions $Cu^{2+}$ qui disparaissent.

Ainsi, $[Zn^{2+}] = [Zn^{2+}]_0 + \frac{n(Zn^{2+})_{formé}}{V} = 0{,}13\,mol.L^{-1}$.

**5-b-** $m(Cu) = n(Cu).M(Cu) = ([Cu^{2+}]_0 - [Cu^{2+}]).V.M(Cu)$.      $m(Cu) = 95{,}25. 10^{-3}\,g$.

**Commentaires :**

Un dispositif qui permet d'obtenir du courant électrique grâce à une réaction chimique spontanée est une "pile électrochimique"

Une pile électrochimique débite un courant parce qu'elle est le siège d'une réaction d'oxydoréduction spontanée.

La force électromotrice E d'une pile est la différence de potentiel électrique, en circuit ouvert, entre la borne de droite de la pile et sa borne de gauche. Soit: $E = V_{BD} - V_{BG}$

## Physique (15 points)

**Exercice 1 (6 points)**

**1-** D'après la loi des mailles on a : $E - u_B - u_{R_0} = 0 \Rightarrow u_B + u_{R_0} = E$ (1)

> [Figure : circuit RL série : générateur $E$, bobine $(L, r)$ (tension $u_B$), résistor $R_0$ (tension $u_{R_0}$), intensité $i$ ; sens positif indiqué.]

$u_B = L\frac{di}{dt} + ri$ et $u_{R_0} = R_0i$

(1) devient $L\frac{di}{dt} + (R_0 + r)i = E$ (2)   $\Rightarrow \frac{di}{dt} + \left(\frac{R_0 + r}{L}\right)i = \frac{E}{L}$ (2)

$\frac{di}{dt} + \frac{1}{\tau}i = \frac{E}{L}$ avec $\tau = \frac{L}{R_0 + r}$

**2-** $i(t) = A(1 - e^{\frac{-t}{\tau}})$, $\frac{di}{dt} = \frac{A}{\tau}e^{\frac{-t}{\tau}}$.   $\frac{A}{\tau}e^{\frac{-t}{\tau}} + \frac{1}{\tau}.A(1 - e^{\frac{-t}{\tau}}) = \frac{E}{L} \Rightarrow A = \frac{\tau E}{L} = \frac{E}{R_0 + r}$

$i(t) = A(1 - e^{\frac{-t}{\tau}})$ est solution de l'équation différentielle (2) pour $A = \frac{E}{R_0 + r}$.

**3-** $1^{ère}$ méthode :

$i(t) = \frac{E}{R_0 + r}(1 - e^{\frac{-t}{\tau}})$    $I_0 = i(t \rightarrow \infty) = \frac{E}{R_0 + r}$

- $2^{ème}$ méthode : En régime permanent, $u_B(t) = rI_0 \Longleftrightarrow E = (R_0 + r)I_0 \Longleftrightarrow I_0 = E/(R_0 + r)$

**4-a-** Par la méthode de la tangente, $\tau = 12\,ms$.

**4-b-** Graphiquement, $\Delta t = 60\,ms$ ; $\Delta t \approx 5\tau$

**4-c-** $t_1 = 16\,ms$, $u_B(t_1) = 2V$, $E = 5\,V$ donc $u_{R_0} = 3\,V$. $t_2 = 70\,ms$, $u_B(t_2) = 1V$, $E = 5\,V$ donc $u_{R_0} = 4\,V$.

**4-d-**

$u_{R_0} = E - u_B(t_2) \Rightarrow R_0I_0$

En régime permanent on a : $u_B(t_2) = 1\,V \Rightarrow$    $I_0 = \frac{u_{R_0}}{R_0} = 40\,mA$.

**4-e-** En régime permanent $u_B(t_2) = rI_0 = 1V \Rightarrow r = 25\,\Omega$.

$\tau = \frac{L}{R_0 + r} \Rightarrow L = \tau(R_0 + r)$.     $L = 1{,}5\,H$

**Commentaire :**

Pour l'établissement de l'équation différentielle régissant l'évolution temporelle d'une grandeur électrique dans un circuit série, les éléments de réponse exigibles sont:

- Schéma du circuit série,
- Représentation du sens positif du courant,
- Représentation des tensions le long du circuit,
Écriture de l'équation traduisant la loi des mailles ($u = u_R + u_L$)
- Déduction de l'équation différentielle.

La réponse d'un dipôle RL en courant est constituée de deux régimes : un régime transitoire au cours duquel l'intensité augmente en exponentielle à partir de la valeur zéro en tendant vers la valeur

$I_0 = \frac{E}{R_{total}}$ et un régime permanent caractérisé par un courant continu d'intensité $I_0$.

La constante de temps $\tau$ est une grandeur caractéristique du dipôle RL, elle renseigne sur le retard avec lequel s'établit le régime permanent ou la rupture du courant dans le dipôle. $\tau$ ayant la dimension d'un temps, elle s'exprime en seconde.

Le régime permanent intervient dès que le régime transitoire est considéré comme terminé. En régime permanent:

les grandeurs physiques telles que la tension u sont indépendantes du temps $\frac{du}{dt} = 0$.

**Exercice 2 (6 points)**

**Partie I**

**1-a-1-** Dans la maille d'entrée $u_E(t) + \varepsilon - u_{R_2}(t) = 0 \Rightarrow \varepsilon = -u_E(t) + u_{R_2}(t)$

d'autre part $u_S(t) = (R_1 + R_2)i_2$

$i_2 = \frac{u_S}{(R_1 + R_2)}$   $u_{R_2}(t) = R_2i_2 = \frac{R_2}{(R_2 + R_1)}. u_S(t)$

$\Rightarrow$ (1) $\varepsilon = \frac{R_2}{(R_1 + R_2)}u_S(t) - u_E(t)$.

**1-a-2** $\varepsilon > 0$ alors $u_S(t) = + U_{sat}$, $\varepsilon = \frac{R_2}{(R_1 + R_2)}U_{sat}(t) - u_E(t) > 0 \Rightarrow u_E(t) < \frac{R_2}{(R_1 + R_2)}U_{sat}(t)$.

**1-a-3** $\varepsilon < 0$ alors $u_S(t) = - U_{sat}$, $\varepsilon = \frac{R_2}{(R_1 + R_2)}U_{sat}(t) - u_E(t) < 0 \Rightarrow u_E(t) > \frac{R_2}{(R_1 + R_2)}U_{sat}(t)$

**2-** $u_E(t) < \beta U_{sat}(t) \Rightarrow u_S(t) = U_{sat}$ avec $\beta = \frac{R_2}{(R_1 + R_2)}$ ; $u_E(t) > - \beta U_{sat}(t) \Rightarrow u_S(t) = - U_{sat}$

> [Figure : montage à A.O.P. : $u_E$ sur l'entrée $+$, $R_1$ entre la sortie $S$ et l'entrée $+$, $R_2$ entre l'entrée $+$ et la masse, sortie $u_S$.]

**Partie II**

**II-1-a-** C'est une tension caractérisée par deux états $\Rightarrow (C_1)$ correspond à $u_S(t)$.

**1-b** Basculement de la tension de sortie : - pour $t_1$ : du niveau haut vers le niveau bas ;
                                                    - pour $t_2$ : du niveau bas vers le niveau haut.

**2-a-** $U_{BH} = - 12\,V$, $U_{HB} = 12\,V$.

**2-b-** $E_H = 15\,V$ et $E_B = -15\,V$.

**2-c-** $T_1 = 2\,ms$ et $T_2 = 2\,ms$.

**2-d-** $\delta = \frac{T_1}{T} = 0{,}5$

$T_1 = RC.\log\left(1 + \frac{R_2}{R_1}\right) = 2\,ms$.

**2-e-**

$R = \frac{T_1}{C.\log(5)} = 12{,}4\,k\Omega$.

**Exercice 3 (3 points)**

**1-** Le domaine de fréquences audibles pour l'être humain : 16 Hz à 20 kHz

**2-** Le son aigu correspond à une fréquence élevée. Par contre, le son grave correspond à une fréquence faible.

**3-** Les fréquences correspondantes à l'ultra-son sont telles que :
N > 20 kHz. Donc elles n'appartiennent pas au domaine audible.
