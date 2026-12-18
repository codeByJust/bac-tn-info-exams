---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2022
session: Principale
---

# Chimie (5 points)

On réalise l'électrolyse d'une solution aqueuse de chlorure d'étain (II) $Sn\ell_2$ avec des électrodes inattaquables en graphite. On observe la formation d'un solide à la cathode et un dégagement de gaz verdâtre à l'anode. Les couples mis en jeu lors de cette électrolyse sont : $Sn^{2+}/Sn$ et $\ell_2/\ell^-$.

**1-**

- a- Préciser les deux entités chimiques initialement présentes en solution.
- b- Identifier le solide et le gaz obtenus lors de l'électrolyse.

**2-**

- a- Faire un schéma annoté du montage permettant de réaliser cette électrolyse, en précisant l'anode, la cathode ainsi que le sens de déplacement des porteurs de charges (ions et électrons).
- b- Écrire les équations des transformations s'effectuant au niveau des électrodes. En déduire l'équation chimique de la transformation qui se produit pendant cette électrolyse.
- c- Préciser s'il s'agit d'une réaction spontanée ou imposée. Justifier la réponse.
- d- Justifier l'appellation « électrodes inattaquables ».

**3-** L'intensité du courant traversant l'électrolyseur est de **0,80 A** et l'électrolyse dure **30 min**.

- a- Montrer que le nombre de moles d'électrons ayant réagi aux électrodes a pour expression : $n = \dfrac{I\cdot t}{N_A\cdot e}$, $I$ étant l'intensité du courant qui traverse l'électrolyseur, $t$ la durée de l'électrolyse, $e$ la charge élémentaire et $N_A$ le nombre d'Avogadro.
- b- Déterminer la masse du solide formé et le volume du gaz dégagé pris dans les conditions normales.

**On donne :**

- le volume molaire gazeux $V_m = 22{,}4\ L\cdot mol^{-1}$ ;
- la masse molaire $M(Sn) = 118{,}7\ g\cdot mol^{-1}$ ; $N_A = 6{,}02\cdot10^{23}\ mol^{-1}$ et $e = 1{,}6\cdot10^{-19}\ C$.

# Physique (15 points)

## Exercice n°1 : (5,5 points)

À l'aide d'un générateur idéal de tension de **fem** $E$, d'un interrupteur $K$, d'une bobine d'inductance $L = 0{,}06\ H$ et de résistance interne $r = 10\ \Omega$ et d'un conducteur ohmique de résistance $R_0$, montés en série, on réalise le circuit électrique schématisé sur la **figure-1**.

Un système d'acquisition, dont les branchements au montage électrique sont analogues à ceux d'un oscilloscope, permet de visualiser l'évolution, au cours du temps, de la tension $u_{R_0}(t)$ aux bornes du résistor.

> [Figure-1 : circuit série — générateur idéal de tension de **fem** $E$, interrupteur $K$, résistor $R_0$ et bobine $(L, r)$.]

À $t = 0$, on ferme l'interrupteur $K$ et on procède à l'acquisition. On obtient la courbe de la **figure-2**.

> [Figure-2 : $u_{R_0}(V)$ en fonction de $t(ms)$ — courbe croissante de 0 vers l'asymptote $5\ V$ ; portions $(AB)$ et $(BC)$ indiquées ; tangente $(\Delta)$ passant par $\approx 6\ V$ à $t \approx 1\ ms$.]

**1-**

- a- Justifier que la courbe d'évolution de la tension $u_{R_0}(t)$ aux bornes du résistor et celle de l'intensité $i(t)$ du courant, qui parcourt le circuit, ont la même allure.
- b- Indiquer, en le justifiant, parmi les deux portions $(AB)$ et $(BC)$ de la courbe, celle qui correspond au régime transitoire de l'établissement du courant.
- c- En déduire la durée $\Delta t$ au bout de laquelle le régime permanent s'établit dans le circuit.

**2-**

- a- Montrer que l'équation différentielle vérifiée par la tension $u_{R_0}(t)$ au cours du temps s'écrit :

$$\tau\,\frac{du_{R_0}}{dt} + u_{R_0} = \frac{R_0}{R_0+r}\,E \quad \text{avec} \quad \tau = \frac{L}{R_0+r}$$

- b- Déterminer graphiquement la valeur de la constante de temps $\tau$ du dipôle RL. Déduire la relation entre $\Delta t$ et $\tau$.
- c- Calculer la valeur de $R_0$.
- d- En exploitant l'équation différentielle en régime permanent, déterminer la valeur de $E$.
- e- Montrer que la résistance interne de la bobine s'écrit : $r = R_0\left(\dfrac{E}{U_{R_0}} - 1\right)$. Retrouver la valeur de $r$.

**3-** Sachant que la pente de la tangente $(\Delta)$ à la courbe $u_{R_0} = f(t)$ prise à l'instant $t = 0$, a pour expression : $P = \left(\dfrac{du_{R_0}}{dt}\right)_{t=0}$,

- a- montrer que l'inductance de la bobine s'écrit : $L = \dfrac{R_0\cdot E}{P}$ ;
- b- retrouver alors la valeur de $L$.

**4-** À l'ouverture du circuit, des étincelles de rupture apparaissent au niveau de l'interrupteur.

- a- Donner une explication à ce phénomène.
- b- Indiquer, sur un schéma, la modification qu'on doit apporter au circuit et qui permet d'éviter ce phénomène sans perturber l'établissement du courant dans le circuit considéré.

## Exercice n°2 : (6,5 points)

On réalise un multivibrateur astable par l'association d'un dipôle (RC) et d'un comparateur. Ce dernier est constitué d'un amplificateur opérationnel et de deux conducteurs ohmiques de résistances $R_1$ et $R_2$, comme le montre la **figure-3**. La tension de saturation de l'amplificateur opérationnel est $U_{sat} = 15\ V$.

> [Figure-3 : multivibrateur astable — condensateur $C$ entre le point $B$ (entrée inverseuse) et la masse ; résistor $R$ entre la sortie $S$ et $B$ ; comparateur : entrée non inverseuse $(+)$ reliée au point $A$, milieu du pont de résistors $R_2$ (entre $A$ et la sortie $u_S$) et $R_1$ (entre $A$ et la masse $M$) ; tension différentielle $\varepsilon$ ; tensions $u_C$ aux bornes de $C$ et $u_1$ aux bornes de $R_1$.]

**1-**

- a- Montrer que la tension $u_1$, aux bornes de $R_1$, a pour expression : $u_1 = \dfrac{R_1}{R_1+R_2}\,u_S$.
- b- Déduire que l'expression de la tension différentielle de l'amplificateur opérationnel s'écrit : $\varepsilon = \dfrac{R_1}{R_1+R_2}\,u_S - u_C$.
- c- L'amplificateur opérationnel fonctionne en régime saturé. Montrer que les expressions des tensions de basculement $U_{HB}$ du haut vers le bas et $U_{BH}$ du bas vers le haut s'écrivent respectivement :

$$U_{HB} = \frac{R_1}{R_1+R_2}\,U_{sat} \quad \text{et} \quad U_{BH} = -\frac{R_1}{R_1+R_2}\,U_{sat}$$

**2-** La durée $\Delta t$ nécessaire pour que $u_c(t)$ passe de sa valeur initiale $U_i$ à une valeur donnée $U_0$ est exprimée par la relation : $\Delta t = RC\log\dfrac{U_f - U_i}{U_f - U_0}$.

- a- On rappelle qu'au cours des phases de charge et de décharge les tensions finales $U_f$ visées sont respectivement $E_H = +U_{sat}$ et $E_B = -U_{sat}$. Montrer que les durées de l'état haut $T_1$ et de l'état bas $T_2$ du multivibrateur ont la même expression : $T_1 = T_2 = RC\log\left(1 + \dfrac{2R_1}{R_2}\right)$.
- b- En déduire l'expression de la période $T$ du multivibrateur.

**3-** On obtient les courbes de la **figure-4** traduisant l'évolution au cours du temps des tensions $u_C(t)$ et $u_S(t)$ du multivibrateur considéré.

> [Figure-4 : $u(t)$ en fonction de $t$ — **sensibilité horizontale : 2 ms/div** ; **sensibilité verticale : 5 V/div** ; courbe (1) : exponentielles entre les seuils de basculement ; courbe (2) : tension créneaux de l'état haut et de l'état bas.]

- a- Montrer que la courbe (2) correspond à la tension de sortie $u_S(t)$.
- b- Déterminer graphiquement les valeurs :

  - b₁- $E_H$ de l'état haut et $E_B$ de l'état bas de la tension de sortie du multivibrateur ;
  - b₂- des seuils de basculement $U_{HB}$ et $U_{BH}$ du multivibrateur ;
  - b₃- des durées $T_1$ et $T_2$ correspondant respectivement aux états haut et bas du multivibrateur.

- c- Déduire le rapport cyclique $\delta$ sachant que $\delta = \dfrac{T_1}{T_1+T_2}$.
- d- Déterminer la valeur de :

  - d₁- la résistance $R_2$. On donne $R_1 = 2\ k\Omega$ ;
  - d₂- la capacité $C$. On donne $R = 3{,}64\ k\Omega$.

## Exercice n°3 : (3 points) « Étude d'un document scientifique » — Production et propagation des sons

> La notion de son n'est pas attachée uniquement aux phénomènes aériens responsables de la sensation auditive, mais aussi à tous les autres phénomènes qui sont gouvernés par des principes physiques analogues. Une onde sonore correspond à la propagation des perturbations mécaniques dans un milieu élastique. Les perturbations trop « graves » (infrasons) ou trop « aiguës » (ultrasons) ne sont pas ainsi perçues par l'oreille humaine. La science qui étudie ces ondes mécaniques s'appelle l'acoustique.
>
> L'acoustique, se distingue de l'optique et des ondes radioélectriques par la nécessité d'un milieu mécanique de propagation.
>
> …Les domaines tels que la parole, la musique, l'enregistrement et la reproduction des sons, la téléphonie, l'amplification, l'audiologie, l'acoustique architecturale, le contrôle acoustique sont intimement liés à la sensation auditive. Mais le son est aussi un moyen de transport de l'information qui ne fait pas toujours référence à l'oreille humaine. La communication sous-marine, affectée par les propriétés complexes du milieu de transmission, est le domaine d'étude de prédilection de cet aspect du phénomène sonore.
>
> *(http://www.universalis.fr/encyclopedie/sons-production-et-propagation-des-sons)*

**Questions :**

En se référant au texte :

**1-** Définir l'infrason et l'ultrason.

**2-** Expliquer ce qui distingue une onde sonore des autres types d'ondes.

**3-** Indiquer trois domaines qui sont liés à la sensation auditive.

**4-** Citer un domaine d'application des ondes sonores ne faisant pas appel à la sensation auditive.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Corrigé de l'épreuve »,
> Épreuve : Sciences physiques, Section : Sciences de l'informatique, Session principale 2022,
> durée 3 h, coefficient 2). Barème et rédaction d'origine conservés, y compris les coquilles
> d'impression. Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1-a-** Les deux entités initialement présentes sont : $Sn^{2+}$ et $Cl^-$

**b-** Le solide obtenu est : $Sn$ \quad ; \quad Le gaz obtenu est : $Cl_2$

**2-a-**

> [Figure-1 : schéma du dispositif d'électrolyse. Un générateur (symbole de pile) est relié par le haut du circuit, avec des électrons $e^-$ qui circulent en sens inverse du courant : flèche des électrons de la cathode vers le générateur et du générateur vers l'anode. À gauche, l'électrode étiquetée « anode » ; à droite, l'électrode étiquetée « Cathode ». Dans la solution, deux flèches : $Sn^{2+} \rightarrow$ (vers la cathode) et $\leftarrow Cl^-$ (vers l'anode).]

**b-**

- **La transformation au niveau de la cathode est :** $Sn^{2+} + 2e^- \rightarrow Sn_{(sd)}$ \quad (1)
- **La transformation au niveau de l'anode est :** $2Cl^- \rightarrow Cl_{2(g)} + 2e^-$ \quad (2)
- **La transformation qui se produit :** $(1)+(2) \Rightarrow Sn^{2+} + 2Cl^- \rightarrow Sn_{(sd)} + Cl_{2(g)}$

**3-a-** On a : $Q = I.t$ et $Q = n.N_A.e$, donc : $n.N_A.e = I.t$, d'où : $n = \dfrac{I.t}{N_A.e}$

**b-**

- **masse du solide formé :**

D'après l'équation de la transformation (1) $Sn^{2+} + 2e^- \rightarrow Sn_{(sd)}$

on a : $n(Sn) = \dfrac{n}{2} = \dfrac{I.t}{2.N_A.e}$

or : $m(Sn) = n(Sn).M(Sn) \longrightarrow m(Sn) = \dfrac{I.t}{2.N_A.e}.M(Sn)$

A.N : $m(Sn) = \dfrac{0{,}8\times 30\times 60}{2\times 6{,}02.10^{23}\times 1{,}6.10^{-19}}\times 118{,}7$ \quad $\underline{m(Sn) = 0{,}89\ g}$

- **Volume du gaz dégagé :**

D'après l'équation de la transformation (2) $2Cl^- \rightarrow Cl_{2(g)} + 2e^-$

on a : $n(Cl_2) = \dfrac{n}{2}$

$V(Cl_2) = n(Cl_2).V_m \longrightarrow \underline{V(Cl_2) = \dfrac{I.t}{2.N_A.e}.V_m}$

A.N : $V(Cl_2) = \dfrac{0{,}8\times 30\times 60}{2\times 6{,}02.10^{23}\times 1{,}6.10^{-19}}\times 22{,}4$ \quad $\underline{V(Cl_2) = 0{,}17\ L.}$

## Physique (15 points)

**Exercice 1**

**1-a-** $u_{R_0}(t) = R_0.i(t) \rightarrow u_{R_0}(t)$ et $i(t)$ sont proportionnelles donc les courbes représentatives de l'évolution au cours du temps de $u_{R_0}$ et de $i$ ont la même allure.

**b-** Sur la portion $(AB)$, $u_{R_0}$ varie au cours du temps alors que sur la portion $(BC)$, $u_{R_0}$ est constante. On déduit alors que la portion $(AB)$ de la courbe $u_{R_0} = f(t)$ correspond au régime transitoire.

**c-** Graphiquement : $\Delta t = 5ms$.

**2-a-** D'après la loi des mailles :

$u_B + u_{R_0} - E = 0 \rightarrow u_B + u_{R_0} = E$

> [Figure-2 : circuit en série comportant un générateur de f.é.m. $E$ (flèche de tension orientée vers le haut), un interrupteur $K$, une bobine $(L,r)$ avec la flèche $u_B$ orientée vers la droite, et un conducteur ohmique $R_0$ avec la flèche $u_{R_0}$ orientée vers la droite ; le courant $i$ circule dans le sens horaire.]

$\left.\begin{array}{l}u_B = L.\dfrac{di}{dt}+r.i\\u_{R_0} = R_0.i\end{array}\right| \longrightarrow L.\dfrac{di}{dt}+(R_0+r).i = E$ \quad (1)

On a : $u_{R_0} = R_0.i \rightarrow i = \dfrac{u_{R_0}}{R_0}$ et $\dfrac{di}{dt} = \dfrac{1}{R_0}.\dfrac{du_{R_0}}{dt}$ ,

on remplace dans (1) $\rightarrow \dfrac{L}{R_0}.\dfrac{du_{R_0}}{dt}+(R_0+r).\dfrac{u_{R_0}}{R_0} = E$

$\rightarrow \dfrac{L}{(R_0+r)}.\dfrac{du_{R_0}}{dt}+u_{R_0} = \dfrac{R_0.E}{(R_0+r)}$ ou bien $\tau.\dfrac{du_{R_0}}{dt}+u_{R_0} = \dfrac{R_0.E}{(R_0+r)}$ avec $\tau = \dfrac{L}{(R_0+r)}$

**b-**

- **Constante de temps**

Graphiquement et en utilisant la méthode de la tangente à l'origine : $\tau = 1ms$

- **Relation entre $\Delta t$ et $\tau$**

On a : $\Delta t = 5ms$ et $\tau = 1ms$ donc $\Delta t = 5\tau$

**c- Calcul de la valeur de $R_0$**

En régime permanent on a :

$\tau = \dfrac{L}{R_0+r} \rightarrow R_0+r = \dfrac{L}{\tau}$ alors $\underline{R_0 = \dfrac{L}{\tau} - r}$.

A.N : $\underline{R_0 = \dfrac{0{,}06}{10^{-3}} - 10}$ et $\underline{R_0 = 50\Omega}$.

**d- Détermination de la valeur de E :**

En régime permanent : $u_{R_0} = U_{R_0} = constante \rightarrow \dfrac{du_{R_0}}{dt} = 0$.

On remplace dans l'équation différentielle $\tau.\dfrac{du_{R_0}}{dt}+u_{R_0} = \dfrac{R_0.E}{(R_0+r)} \rightarrow 0+U_{R_0} = \dfrac{R_0.E}{(R_0+r)}$

$U_{R_0} = \dfrac{R_0.E}{(R_0+r)}$ et $\underline{E = \dfrac{(R_0+r)}{R_0}.U_{R_0}}$.

Graphiquement : $U_{R_0} = 5V \rightarrow E = \dfrac{(50+10)}{50}.5$ alors $\underline{E = 6V}$.

**e- Retrouvons r et calculons sa valeur :**

$U_{R_0} = \dfrac{R_0.E}{(R_0+r)} \rightarrow (R_0+r) = \dfrac{R_0.E}{U_{R_0}} \rightarrow r = \dfrac{R_0.E}{U_{R_0}}-R_0$ donc $\underline{r = R_0.\left(\dfrac{E}{U_{R_0}}-1\right)}$

A.N : $r = 50\left(\dfrac{6}{5}-1\right)$ et $\underline{r = 10\Omega}$

**3-a-**

À $t = 0$, $u_{R_0} = 0 \xrightarrow{\text{éq.diff}} \tau.\left(\dfrac{du_{R_0}}{dt}\right)_{t=0}+0 = \dfrac{R_0.E}{(R_0+r)} \rightarrow \dfrac{L}{(R_0+r)}.P = \dfrac{R_0.E}{(R_0+r)}$

Où $P$ est la pente de la tangente à la courbe $u_{R_0}(t)$ à $t = 0$

**donc** $\underline{L = \dfrac{R_0.E}{P}}$

**b- Retrouvons la valeur de L :**

Graphiquement : $P = \dfrac{5-0}{10^{-3}-0}$ et $\underline{P = 5.10^3\ V.s^{-1}}$.

Donc : $L = \dfrac{50\times 6}{5.10^3}$ et $\underline{L = 60.10^{-3}\ H}$ ou $\underline{L = 0{,}06H}$.

**4-a- Explication des étincelles de rupture :**

À l'ouverture du circuit inductif, l'énergie magnétique $E_L = \dfrac{1}{2}Li^2$ qui était emmagasinée par la bobine va s'annuler brusquement car $i$ bascule vers zéro en ouvrant le circuit. Ceci se manifeste par l'apparition d'étincelles de rupture au niveau de l'interrupteur.

**b-**

Pour éviter ce phénomène on branche une diode, montée dans le sens bloquant, parallèlement au dipôle RL.

> [Figure-3 : même circuit que la Figure-2 (générateur $E$, interrupteur $K$, conducteur ohmique $R_0$, bobine $(L,r)$) avec, en plus, une diode montée en parallèle de l'ensemble $R_0$ + bobine, cathode vers la gauche (sens bloquant), le triangle de la diode pointant vers la droite.]

**Exercice 2**

**1-a-** La loi des nœuds en A : $i_2 = i_1 + i^+ = i_1$ avec $i^+ = 0$

La loi des mailles dans la maille (MASM)

$u_S = (R_1+R_2)\,i_1 \longrightarrow i_1 = \dfrac{u_S}{R_1+R_2}$

et on a : $u_1 = R_1.i_1$

donc $\underline{u_1 = \dfrac{R_1}{R_1+R_2}.u_S}$

**b-** La loi des mailles dans la maille (MABM) : $u_1 - \varepsilon = u_C \rightarrow \varepsilon = u_1 - u_C \rightarrow \varepsilon = \dfrac{R_1}{R_1+R_2}u_S - u_C$

**c- Expressions de $U_{BH}$ et $U_{HB}$**

- Si $\varepsilon > 0$ on a $u_S = U_{sat} \rightarrow \varepsilon = \dfrac{R_1}{R_1+R_2}U_{sat} - u_C > 0 \rightarrow u_C < \dfrac{R_1}{R_1+R_2}U_{sat} = U_{HB}$

Donc : $\underline{U_{HB} = \dfrac{R_1}{R_1+R_2}U_{sat}}$

- Si $\varepsilon < 0$, on a $u_S = -U_{sat} \rightarrow \varepsilon = -\dfrac{R_1}{R_1+R_2}U_{sat} - u_C < 0 \rightarrow u_C > -\dfrac{R_1}{R_1+R_2}U_{sat} = U_{BH}$

Donc $\underline{U_{BH} = -\dfrac{R_1}{R_1+R_2}U_{sat}}$

> [Figure-4 : schéma du multivibrateur astable à AOP. L'AOP a ses entrées $+$ (en bas) et $-$ (en haut) et sa sortie $S$ ; une résistance $R$ relie $S$ à l'entrée $-$ (nœud $B$), un condensateur $C$ est branché entre $B$ et la masse $M$ ; un pont diviseur $R_2$–$R_1$ relie $S$ à $M$, le point milieu $A$ attaquant l'entrée $+$ ; on note $u_C$, $u_1$, $u_2$, $i_2$, $u_S$, $i$ sur le schéma.]

**2-a- Expressions de $T_1$ et $T_2$**

- $T_1$ correspond à la durée de l'état haut.

Pendant la charge :

$U_i = U_{BH}$ ; $U_f = E_H = U_{sat}$ ; $U_0 = U_{HB}$. On remplace dans $\Delta t = RC.Log\left(\dfrac{U_f-U_i}{U_f-U_0}\right)$

On obtient : $\underline{T_1 = RC.Log\left(1+\dfrac{2R_1}{R_2}\right)}$

- $T_2$ correspond à la durée de l'état bas.

Pendant la décharge :

$U_i = U_{HB}$ ; $U_f = E_B = -U_{sat}$ et $U_0 = U_{BH}$ on remplace dans $\Delta t = RC.Log\left(\dfrac{U_f-U_i}{U_f-U_0}\right)$

$\underline{T_2 = RC.Log\left(1+\dfrac{2R_1}{R_2}\right)}$

**b- Période du multivibrateur T**

$\underline{T = T_1+T_2 = 2T_1} \rightarrow \underline{T = 2RC.Log\left(1+\dfrac{2R_1}{R_2}\right)}$

**3-a- montrons que la courbe (2) correspond à us :**

La tension $u_C(t)$ comprend une partie de charge et une partie de décharge.

Pour la courbe (1), $u_1(t)$ comprend une partie croissante et une partie décroissante.

Pour la courbe (2), $u_2(t)$ comprend une partie constante positive et une partie constante négative. Donc la courbe (1) correspond à $u_C(t)$ et la courbe (2) à $u_S(t)$.

**b-b₁- Détermination graphique de $E_H$ et $E_B$ :**

$E_H = 15\ V$ et $E_B = -15\ V$

**b₂- Détermination graphique de $U_{BH}$ et $U_{HB}$ :**

$U_{BH} = -7{,}5\ V$ et $U_{HB} = +7{,}5\ V$

**b₃- Détermination graphique de $T_1$ et $T_2$ :**

$T_1 = T_2 = 4\ ms$

**c- Le rapport cyclique :**

$\delta = \dfrac{T_1}{T} = \dfrac{T_1}{2T_1}$ \quad A.N : $\delta = \dfrac{4.10^{-3}}{8.10^{-3}}$ \quad et \quad $\underline{\delta = 50\ \%}$

**Exercice 3**

**1- Définition de l'ultrason :**

- Infrasons : perturbations trop « graves »
- ultrasons : perturbations trop « aiguës »

**2- Distinction entre les ondes sonores et les autres types d'onde :**

Le son est un mouvement ondulatoire **mécanique**.

**3- Domaines liés à la sensation auditive :**

La parole, la musique, l'enregistrement et la reproduction des sons, la téléphonie, l'amplification, l'audiologie, l'acoustique architecturale, le contrôle acoustique

**4- Domaine d'application des ondes sonores ne faisant pas appel à la sensation auditive :**

La communication sous-marine
