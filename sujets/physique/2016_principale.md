---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2016
session: Principale
---

# Chimie (5 points)

On réalise l'électrolyse d'une solution (S) de chlorure d'étain II $(Sn^{2+} + 2\,\ell^-)$, de concentration molaire $C = 0{,}20\ mol\cdot L^{-1}$ et de volume $V = 200\ mL$. Les deux électrodes de l'électrolyseur sont en graphite, comme le montre le schéma de la **figure 1**. Un générateur G impose aux bornes de l'électrolyseur une tension non nulle.

> [Figure 1 : électrolyseur — deux électrodes en graphite plongeant dans la solution $(Sn^{2+} + 2\,\ell^-)$.]

**1-** Lors de l'électrolyse de la solution (S), on constate la formation progressive d'un dépôt d'étain (Sn) au niveau de l'électrode reliée au pôle négatif du générateur et le dégagement du dichlore $(\ell_2)$ gazeux au niveau de l'électrode reliée au pôle positif du générateur. Un dispositif approprié permet de recueillir le gaz dégagé.

- a- Écrire l'équation de la transformation qui a lieu au niveau de l'électrode reliée au pôle négatif du générateur et préciser, s'il s'agit d'une oxydation ou d'une réduction.
- b- En déduire l'équation bilan de la réaction d'électrolyse, sachant que la transformation qui a lieu au niveau de l'électrode reliée au pôle positif du générateur est modélisée par :

$$2\,\ell^- \longrightarrow \ell_2 + 2e^-$$

- c- Préciser, s'il s'agit d'une réaction spontanée ou imposée. Justifier la réponse.

**2-** Après une certaine durée de fonctionnement, on arrête l'électrolyse. Le volume du gaz récupéré à cet instant est de **96 mL**.

- a- Calculer la quantité de matière du gaz récupéré.
- b- En déduire la masse d'étain déposé sur l'électrode reliée au pôle négatif du générateur G.
- c- Déterminer la nouvelle concentration de la solution électrolytique en ions $Sn^{2+}$.

**3-** L'étamage d'une plaque d'acier consiste à la recouvrir d'une couche fine d'étain. Pour effectuer cette opération, on réalise l'électrolyse d'une solution de sulfate d'étain $(Sn^{2+}, SO_4^{2-})$, avec deux électrodes, l'une en étain et l'autre en acier. Lors de cette électrolyse, l'électrode en étain est reliée au pôle positif du générateur G.

- a- Écrire l'équation bilan qui a lieu et nommer ce type d'électrolyse.
- b- Justifier que la concentration de la solution électrolytique en ions $Sn^{2+}$, lors de cette électrolyse, reste inchangée.

**Données : volume molaire gazeux $V_M = 24\ L\cdot mol^{-1}$ et $M(Sn) = 119\ g\cdot mol^{-1}$.**

# Physique (15 points)

## Exercice 1 (6 points)

On réalise le circuit série constitué d'un générateur basse fréquence (GBF), d'une bobine d'inductance L et de résistance r, d'un condensateur de capacité C et d'un conducteur ohmique de résistance $R = 100\ \Omega$. Le GBF délivre une tension sinusoïdale $u(t) = U_m\sin(2\pi Nt)$, d'amplitude constante $U_m$ et de fréquence N réglable. Un système d'acquisition permet d'enregistrer simultanément les tensions $u(t)$ aux bornes du générateur et $u_C(t)$ aux bornes du condensateur. Pour une valeur donnée de la fréquence N, on obtient les chronogrammes $\mathscr{C}_1$ et $\mathscr{C}_2$ de la **figure 2**.

> [Figure 2 : Tension (V) en fonction de $t(ms)$ — deux sinusoïdes déphasées ; $\mathscr{C}_2$ : grande amplitude (~24 V), zéros aux instants marqués 2 et 4 ms ; $\mathscr{C}_1$ : petite amplitude (~10 V), zéros aux instants marqués 4 et 6 ms ; graduations 10 / 20 en ordonnée.]

**1-**

- a- Donner la relation entre l'intensité $i(t)$ du courant électrique et la tension $u_C(t)$.
- b- Montrer que l'équation différentielle régissant l'évolution de $u_C(t)$ s'écrit :

$$LC\,\frac{d^2u_C(t)}{dt^2} + (R+r)\,C\,\frac{du_C(t)}{dt} + u_C(t) = U_m\sin(2\pi Nt) \quad (I)$$

**2-** L'équation différentielle (I) admet une solution de la forme : $u_C(t) = U_{Cm}\sin(2\pi Nt + \varphi_C)$.

- a- Justifier que la courbe $(\mathscr{C}_2)$ correspond à $u_C(t)$.
- b- Préciser la valeur de la fréquence N et celle de la tension maximale $U_{Cm}$.
- c- Déterminer la valeur de la phase initiale de la tension $u_C(t)$.
- d- Justifier que le circuit est le siège d'une résonance d'intensité.

**3-** Pour cette fréquence N, l'intensité maximale $I_m$ du courant électrique qui circule dans le circuit a pour valeur $I_m = 86{,}5\ mA$.

- a- Vérifier que la valeur de la capacité C du condensateur est égale à $2{,}2\ \mu F$.
- b- Calculer la valeur de l'inductance L de la bobine.
- c- Déterminer la valeur de la résistance totale du circuit et déduire celle de la résistance r.

**4-** Justifier que la puissance moyenne, absorbée par le circuit pour cette fréquence N, est maximale.

## Exercice 2 (3 points) — Étude d'un document scientifique

## Le filtrage

> Le filtrage constitue une opération fondamentale dans les techniques de transmission de l'information. La fonction la plus typique est la séparation de différents signaux qui utilisent le même canal de transmission. Tel est le cas pour la téléphonie, la télégraphie, la télévision, la radio, le radar ou le sonar. Sans l'utilisation de filtres, un poste de radio, par exemple, ne parviendrait pas à capter une émission parmi toutes celles qui occupent les ondes. De même, la transmission simultanée de plusieurs conversations téléphoniques par le même câble est possible parce qu'elles sont transposées par modulation dans des bandes de fréquences différentes et qu'elles peuvent être séparées par filtrage à la réception.
>
> Le filtrage permet aussi d'extraire le signal utile en éliminant les signaux parasites ou accessoires : bruit, signalisation et fréquence pilote. Le filtrage est une opération indispensable dans la plupart des manipulations de signaux : la modulation à bande latérale unique, l'échantillonnage, etc.
>
> **Traité d'électricité ; vol. 19 - Filtres électriques**

**Questions :**

**1-** Relever du texte l'intérêt pratique du filtrage.

**2-**

- a- Justifier la nécessité des filtres électriques dans le fonctionnement d'un poste radio.
- b- Préciser le type de filtre utilisé pour capter une émission radio donnée. Justifier.

**3-** Justifier le recours à la modulation dans des bandes de fréquences différentes lors de la transmission des signaux basse fréquence.

## Exercice 3 (6 points)

## Partie A

Un générateur basse fréquence, délivrant une tension sinusoïdale de fréquence N, alimente un haut-parleur H placé en face d'un microphone M, comme le montre le schéma de la **figure 3**.

> [Figure 3 : haut-parleur placé en face d'un microphone sur une règle graduée $M_1$—$M_2$.]

Le signal sonore capté par le microphone est transformé en une tension électrique $u_M(t)$.

Les tensions $u_H(t)$, aux bornes du haut-parleur, et $u_M(t)$, aux bornes du microphone, sont visualisées simultanément sur l'écran d'un oscilloscope. Pour une position $M_1$ du microphone, proche du haut-parleur, les tensions $u_H(t)$ et $u_M(t)$ sont en phase comme le montre la **figure 4a**. En déplaçant le microphone, à partir de $M_1$, les tensions visualisées se déphasent. Pour une nouvelle position $M_2$ du microphone telle que $M_1M_2 = 10{,}8\ cm$, les tensions $u_H(t)$ et $u_M(t)$ sont de nouveau et pour la première fois en phase comme le montre la **figure 4b**.

> [Figure 4a : deux sinusoïdes en phase $u_H(t)$ et $u_M(t)$ — échelle : 2 V et 50 µs.]
>
> [Figure 4b : deux sinusoïdes en phase $u_H(t)$ et $u_M(t)$, de même que sur la figure 4a — échelle : 2 V et 50 µs.]

**1-**

- a- Préciser, en le justifiant, la nature de l'onde émise par le haut-parleur (longitudinale ou transversale).
- b- Justifier la diminution de l'amplitude de $u_M(t)$, lors du déplacement $M_1M_2$ du microphone M.

**2-**

- a- Déterminer la valeur de la fréquence N du signal sonore émis par le haut-parleur ($1\ \mu s = 10^{-6}\ s$).
- b- Préciser la valeur de la longueur d'onde $\lambda$ et calculer la célérité $v$ de l'onde sonore.

## Partie B

Pour assurer la transmission d'un signal basse fréquence sur une grande distance, on fait recours à une modulation d'amplitude. Afin de simuler cette modulation au laboratoire, on utilise un multiplicateur, une tension modulante basse fréquence $u(t) = U_m\cos(2\pi Nt)$, une tension de décalage $U_0$ et une tension haute fréquence $u_p(t) = U_{Pm}\cos(2\pi N_Pt)$ appelée porteuse ; comme le montre le schéma de la **figure 5**.

> [Figure 5 : multiplicateur (X) — entrée 1 : $U_0 + u(t)$ ; entrée 2 : $u_p(t)$ ; sortie : $u_S(t)$.]

Pour les mêmes tensions $u(t)$ et $u_p(t)$ et pour deux valeurs différentes $U_{01}$ et $U_{02}$ de la tension de décalage, on obtient respectivement les oscillogrammes des **figures 6a et 6b**, relatifs à la tension modulée $u_S(t)$ d'amplitude $U_{Sm}$.

> [Figure 6a : onde modulée en amplitude d'enveloppe sinusoïdale — échelle : 2 V et 50 µs.]
>
> [Figure 6b : onde modulée en amplitude d'enveloppe sinusoïdale d'amplitude plus faible que la figure 6a — échelle : 2 V et 50 µs.]

**1-**

- a- Déterminer la fréquence $N_P$ de la porteuse et l'amplitude $U_m$ de la tension modulante $u(t)$.
- b- Déterminer, graphiquement, les valeurs des tensions de décalage $U_{01}$ et $U_{02}$.
- c- En déduire les taux de modulation $m_1$ et $m_2$ correspondants, respectivement, aux tensions de décalage $U_{01}$ et $U_{02}$.

**2-** Préciser, en le justifiant, parmi les oscillogrammes **6a** et **6b**, celui qui correspond à une bonne modulation.

**3-** On s'intéresse, pour les **figures 6a** et **6b**, au signal sur-modulé (mauvaise modulation).

- a- Préciser, s'il faut augmenter ou diminuer la valeur de la tension de décalage pour éviter la surmodulation.
- b- Déterminer la valeur limite $U_{0L}$ de la tension de décalage qui assure une bonne modulation d'amplitude.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « 2016_Principale_corrige »,
> session principale, section sciences de l'informatique). Barème et rédaction d'origine
> conservés, y compris les coquilles d'impression.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1-a-** $Sn^{2+} + 2e^- \rightarrow Sn$, Il s'agit d'une réduction

**b-** $Sn^{2+} + 2Cl^- \rightarrow Sn + Cl_2$

**c-** Il s'agit d'une réaction imposée. En effet le générateur impose une tension aux bornes de l'électrolyseur.

**2-a-** $n_{Cl_2} = \frac{V_{Cl_2}}{V_M}$

AN : $n_{Cl_2} = 4.10^{-3}\,mol$

**b-** D'après l'équation bilan : $n(Sn) = n(Cl_2)$. D'autre part, $m(Sn) = n(Sn). M(Sn)$

$AN : m(Sn) = 476\,mg$.

**c-** $(Sn^{2+})_{restant} = n(Sn^{2+})_{initiale} - n(Sn^{2+})_{réagit}$

$[Sn^{2+}] = [Sn^{2+}]_{initiale} - \frac{n(Sn^{2+})_{réagit}}{V}$

AN :

$[Sn^{2+}] = 0{,}18\,mol.L^{-1}$

**3-a-** $Sn^{2+} + Sn \rightarrow Sn + Sn^{2+}$ ; électrolyse à anode soluble.

**b-** D'après cette équation bilan, il y a autant d'ions $Sn^{2+}$ qui disparaissent que d'ions $Sn^{2+}$ qui apparaissent donc la concentration des ions $Sn^{2+}$ reste inchangée.

## Physique (15 points)

**Exercice 1 (6 points)**

**1-a-** La relation entre l'intensité du courant et la tension aux bornes du condensateur

$i(t) = C\frac{du_C(t)}{dt}$

**b-** D'après la loi des mailles :

> [Figure : circuit RLC série alimenté par un générateur de tension $u$ : condensateur $C$ (tension $u_C$), bobine $(L, r)$ (tension $u_B$), conducteur ohmique $R$ (tension $u_R$), intensité $i$ ; sens conventionnel du courant indiqué.]

On a : $u_R + u_B + u_C - u = 0$

Donc $u_R + u_B + u_C = u$  (E)

avec : $u_R = Ri = RC\frac{du_C}{dt}$, $u_B = ri + L\frac{di}{dt} = rC\frac{du_C}{dt} + LC\frac{d^2u_C}{dt^2}$

$RC\frac{du_C}{dt} + rC\frac{du_C}{dt} + LC\frac{d^2u_C}{dt^2} + u_C = U_m\sin(2\pi Nt)$

soit : $LC\frac{d^2u_C}{dt^2} + (R+r)C\frac{du_C}{dt} + u_C = U_m\sin(2\pi Nt)$

**2-a-** La courbe $\mathscr{C}_1$ est caractérisée par une phase initiale nulle. Donc, elle correspond à la tension excitatrice $u(t)$. ainsi la courbe $\mathscr{C}_2$ correspond à $u_C(t)$.

**b-** $T = 4.10^{-3}\,s$ ,

$N = \frac{1}{T} = 250\,Hz$

$U_{Cm} = 25\,V$

**c-**

$\Delta\varphi = \varphi_{u_C} - \varphi_u = -\omega\Delta t = -\frac{2\pi}{T}.\frac{T}{4} = -\frac{\pi}{2}\,rad$

**d-**

$\varphi_{u_C} - \varphi_u = -\frac{\pi}{2}$

$u_C$ est en quadrature retard par rapport à la tension excitatrice ceci indique que le circuit RLC est en état de résonance d'intensité en effet :

$\varphi_{u_C} - \varphi_u = -\frac{\pi}{2}$  or $\varphi_{u_C} = \varphi_i - \frac{\pi}{2}$

Par suite

$\varphi_i - \varphi_u = 0$

**3-a-**

$i(t) = C\frac{du_C(t)}{dt} \Rightarrow I_{max} = C\omega U_{Cmax}$

$C = \frac{I_{max}}{\omega U_{Cmax}} = \frac{I_{max}}{2\pi N U_{Cmax}}$

AN : $C=2{,}2.10^{-6}\,F$

**b-** Le circuit est en résonance d'intensité :

$LC\omega_0^2 = 1 \Rightarrow L = \frac{1}{4\pi^2N_0^2C}$

AN : $L = 1{,}84. 10^{-5}\,H$ , $L = 183\,mH$.

**c-** $U_m = Z I_m$ à la résonance d'intensité le circuit est purement résistif $Z=R_t= R+r$.

$R_t = \frac{U_m}{I_m}$ et $r = R_t - R$

$U_m$ est relevée à partir de la courbe $u(t)$ de la figure 2.

AN : $U_m=10\,V$ ; $R_t = 115{,}6\,\Omega$ ; $r = 15{,}6\,\Omega$

**d-** La puissance moyenne absorbée par le dipôle RLC est $P_{moy} = R.I^2$ , elle est proportionnelle au carré de l'intensité efficace dans le circuit. Donc la résonnance d'intensité et la résonance de puissance son simultanées. Pour cette fréquence N l'intensité est maximale donc la puissance moyenne absorbée est maximale auusi.

**Exercice 2 (3 points)**

**1)** « La séparation de différents signaux qui utilisent le même canal de transmission »

**2-a)** Les filtres sont nécessaires pour capter une émission parmi toutes celles qu'occupent les ondes.

**b)** Le filtre utiliser est le filtre passe bande sélectifs pour filtrer les fréquences indésirables.

**3)** Le recours à la modulation dans des bandes de fréquences différentes permet d'assurer la transmission simultanée de plusieurs signaux.

**Exercice 3 (6 points)**

**A-**

**1-a)** Il s'agit d'une onde longitudinale car le déplacement des particules est colinéaire à la direction de propagation.

**b)** La diminution de l'amplitude est le résultat du phénomène de dilution d'énergie ; l'énergie émise se réparti de sur un nombre de particules de plus en plus grand en s'éloignant de la source.

**2-a-** $T = 330\,\mu s$ ,

$N = \frac{1}{T}$

AN : $N = 3{,}03. 10^3\,Hz$

**b-** $\lambda = M_1M_2 = 10{,}8 . 10^{-2}\,m$

$v = \frac{\lambda}{T}$

AN : $v = 327\,m.s^{-1}$

**B-**

A la sortie du multiplieur on récupère un signal modulé

$u_s(t) = k.[u(t) + U_0]\,u_p(t) = kU_{pm}U_0[1 + m\cos(2\pi Nt)]\cos(2\pi N_pt)$

Où $m = \frac{U_m}{U_0}$ est taux de modulation.

L'amplitude modulé du signal modulé est

$U_{sm} = kU_{pm}U_0[1 + m\cos(2\pi Nt)]$

$avec\ U_{sm}(max) = kU_{pm}U_0(1 + m)$

$et\ U_{sm}(min) = kU_{pm}U_0(1 - m)$

**1-a)** $10. T_p = 300\,\mu s \Rightarrow T_p = 30\,\mu s$ et $N_p = 33. 10^3\,Hz$

$U_{sm}(max) - U_{sm}(min) = 2. kU_{pm}U_m$

$U_m = \frac{U_{sm}(max) - U_{sm}(min)}{2. kU_{pm}}$

AN : $U_{sm}(max) = 6V$ et $U_{sm}(min) = 2V$

Avec les valeurs typiques $k=0{,}1\,V^{-1}$ et $U_{pm}= 10V$

$U_m = 2\,V$

**b)**

$U_0 = \frac{U_{sm}(max) + U_{sm}(min)}{2. kU_{pm}}$

AN :

$U_{01} = 4\,V$

$U_{02} = 1\,V$

**c)**

$m_1 = \frac{U_m}{U_{01}}$ et $m_2 = \frac{U_m}{U_{02}}$

$AN : m_1 = 0{,}5$ et $m_2 = 2$

**2)** L'oscillogramme de la figure 6a correspond à une bonne modulation qui conserve l'intégrité du signal émis.

**3-a)** Pour éviter la sur-modulation il faut augmenter la tension de décalage en veillant à ne pas saturer la sortie du multiplieur

**b)** La valeur limite inférieure de la tension de décalage qui assure une bonne modulation d'amplitude est $U_{0L} = U_m = 2\,V$.
