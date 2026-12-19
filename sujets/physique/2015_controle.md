---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2015
session: Contrôle
---

# Chimie (5 points)

On réalise un circuit électrique constitué d'un générateur de tension G, d'un électrolyseur à électrodes A et B inattaquables en graphite et d'un interrupteur K. L'électrolyseur contient initialement une solution aqueuse (S) de dibromure de cuivre II $(CuBr_2)$ de concentration molaire $C = 0{,}2\ mol\cdot L^{-1}$ et de volume $V = 200\ mL$. Le schéma du montage est donné par la **figure 1**.

> [Figure 1 : électrolyseur — générateur de tension G avec interrupteur K ; deux électrodes A et B en graphite plongeant dans la solution $(CuBr_2)$.]

À la fermeture du circuit et après une certaine durée $\Delta t$ d'électrolyse, une masse $m = 508\ mg$ de cuivre se dépose sur l'une des deux électrodes.

Les couples redox mis en jeu sont : $Cu^{2+}/Cu$ et $Br_2/Br^-$.

**1-**

- a- Justifier que l'électrode B est le siège du dépôt de cuivre.
- b- Écrire l'équation de la transformation chimique qui a lieu au niveau de cette électrode.
- c- En déduire l'équation bilan de la transformation chimique qui a lieu dans l'électrolyseur sachant qu'au niveau de l'électrode A, il y a formation de dibrome $(Br_2)$.

**2-**

- a- Déterminer la quantité de matière $n(Cu)$ de cuivre déposé à la fin de l'électrolyse.
- b- En déduire la quantité de matière $n(Br_2)$ formé.
- c- Déterminer la nouvelle concentration de la solution (S) en ions $Cu^{2+}$.

**3-** On remplace l'électrode A par une lame de cuivre (Cu) et on refait l'électrolyse.

- a- Préciser la modification que subit la lame de cuivre lors de cette électrolyse.
- b- Donner le nom d'une telle électrolyse.

**Donnée : $M(Cu) = 63{,}5\ g\cdot mol^{-1}$.**

# Physique (15 points)

## Exercice 1 (6 points)

## Partie I

On réalise le circuit de la **figure 2**, constitué d'un condensateur de capacité C, préalablement chargé, et d'une bobine d'inductance L et de résistance r supposée négligeable. À un instant $t = 0$, on ferme le circuit.

> [Figure 2 : circuit LC — condensateur C et bobine L reliés par un interrupteur K, intensité i.]

**1-**

- a- Montrer que l'équation différentielle régissant la variation de la tension $u_C(t)$ aux bornes du condensateur est :

$$\frac{d^2u_C(t)}{dt^2} + \frac{1}{LC}\,u_C(t) = 0$$

- b- Vérifier que : $u_C(t) = U_{Cm}\sin(\omega_0 t + \varphi)$ est solution de cette équation différentielle pour une expression de $\omega_0$ que l'on précisera.
- c- En déduire l'expression de la période propre $T_0$ des oscillations de $u_C(t)$.

**2-** L'évolution de la tension $u_C(t)$ aux bornes du condensateur est donnée par le chronogramme de la **figure 3**.

> [Figure 3 : $u_C(V)$ en fonction de $t(ms)$ de 0 à ~2,4 — sinusoïde d'amplitude ~6 V décroissant progressivement, période ~0,8 ms.]

- a- Justifier que le circuit est le siège d'oscillations libres et amorties. Préciser la cause de cet amortissement.
- b- Déterminer la valeur de la pseudo-période T des oscillations de $u_C(t)$.
- c- Calculer la valeur de la capacité C du condensateur. On supposera que la valeur de la pseudo-période T est pratiquement égale à celle de la période propre $T_0$ de l'oscillateur.

  **On donne : $L = 0{,}8\ H$.**

## Partie II

On associe en série la bobine, le condensateur C et un conducteur ohmique de résistance $R_0$ avec un dipôle (D). On obtient ainsi le montage schématisé sur la **figure 4**. L'amplificateur opérationnel utilisé est supposé idéal. $R_2$ est un conducteur ohmique de résistance réglable.

> [Figure 4 : oscillateur — bobine (L, r), condensateur C et résistor $R_0$ en série entre le point E et la masse M ; dipôle (D) : entrée inverseuse à travers le résistor $R_1$ (intensité $i_1$), entrée non inverseuse au point N relié par $R_1$ à la sortie S (intensité $i'_1$), résistor $R_2$ (intensité $i_2$, tension $u_2$) entre N et M.]

**1-**

- a- Justifier que $i = i_1$.
- b- Montrer que $i_1 = -i'_1$.

**2-**

- a- Exprimer la tension $u_2$ en fonction de $R_2$ et $i_2$ puis en fonction de $R_2$ et i.
- b- Justifier l'appellation de (D) comme étant un dipôle à résistance négative.

**3-** Pour une valeur convenable de $R_2$, l'évolution de la tension $u_C(t)$ est donnée par le chronogramme de la **figure 5**.

> [Figure 5 : $u_C(V)$ en fonction de $t(ms)$ de 0 à ~2,4 — sinusoïde d'amplitude constante ~6 V, période ~0,8 ms.]

- a- Préciser la nature des oscillations (amorties ou non amorties).
- b- Indiquer l'utilité du dipôle (D) inséré dans le circuit. En déduire le type d'oscillations de $u_C(t)$.
- c- Justifier l'origine de l'énergie fournie par le dipôle (D) pour assurer les oscillations de $u_C(t)$ représentées sur la **figure 5**.

## Exercice 2 (6 points)

On réalise le quadripôle de la **figure 6**, constitué d'une bobine d'inductance L et de résistance r, d'un condensateur de capacité C et d'un conducteur ohmique de résistance R. Un générateur basse fréquence, délivrant une tension sinusoïdale $u_E(t)$, de fréquence N réglable et d'amplitude $U_{Em}$ constante, est branché à l'entrée du quadripôle. Pour différentes valeurs de la fréquence N du GBF, on détermine la transmittance $T = \dfrac{U_{Sm}}{U_{Em}}$ du quadripôle, avec $U_{Sm}$ l'amplitude de la tension de sortie $u_S(t)$.

> [Figure 6 : quadripôle — entrée $u_E(t)$, bobine (L, r) et condensateur C en série ; tension de sortie $u_S(t)$ aux bornes du résistor R.]

Les résultats de mesures permettent de tracer la courbe $T = f(N)$ donnée par la **figure 7**.

> [Figure 7 : $T$ en fonction de $N(Hz)$ de 0 à ~300 — courbe en cloche avec maximum $T \approx 0{,}85$ vers $N_0 \approx 225\ Hz$.]

**1-**

- a- Montrer que le quadripôle étudié est un filtre électrique.
- b- Préciser la valeur de la transmittance maximale $T_0$ du filtre.

**2-**

- a- Donner la condition sur T, pour qu'un filtre électrique soit passant.
- b- Déterminer les fréquences de coupure, basse $N_b$ et haute $N_h$, du filtre ainsi que sa fréquence propre $N_0$.
- c- En déduire la nature du filtre (passe-bas, passe-haut ou passe-bande).
- d- Déterminer la bande passante du filtre.

**3-**

- a- Calculer le facteur de qualité Q du filtre, sachant que : $\Delta N = \dfrac{N_0}{Q}$, avec $\Delta N$ la largeur de la bande passante du filtre.
- b- Proposer une méthode pratique permettant de rendre le filtre étudié plus sélectif.
- c- Calculer l'inductance L de la bobine sachant que $R = 80\ \Omega$ et $r = 20\ \Omega$.
- d- En déduire la valeur de la capacité C du condensateur.

**4-** On remplace le conducteur ohmique de résistance R par un autre conducteur ohmique de résistance $R' > R$. Préciser, en le justifiant, si une telle modification a un effet sur :

- a- la valeur de la fréquence propre $N_0$ du circuit,
- b- la valeur du facteur de qualité Q du filtre,
- c- la largeur de la bande passante du filtre.

## Exercice 3 (3 points) — Étude d'un document scientifique

## Le Bluetooth

> Le Bluetooth est une technologie de réseau personnel sans fils et de faible portée, permettant de relier des appareils entre eux sans liaison filaire. Contrairement à la technologie IrDa (liaison infrarouge), les appareils Bluetooth ne nécessitent pas d'une ligne de vue directe pour communiquer, ce qui rend plus souple son utilisation et permet notamment une communication d'une pièce à une autre, sur de petits espaces. L'objectif de Bluetooth est de permettre de transmettre des données entre des équipements possédant un circuit radio, sur un rayon de l'ordre d'une dizaine de mètres et avec une faible consommation électrique. La technologie Bluetooth est de plus en plus utilisée dans les téléphones portables, afin de leur permettre de communiquer avec des ordinateurs et surtout avec des dispositifs mains-libres tels que des oreillettes Bluetooth. Les oreillettes Bluetooth permettent de faire office de casque audio perfectionné intégrant des fonctionnalités de commande à distance.
>
> **D'après : www.enceinte-bluetooth.org**

**Questions :**

**1-** Préciser le principe de la technologie Bluetooth.

**2-** Relever du texte les avantages de la technologie Bluetooth.

**3-** Comparer les technologies Bluetooth et IrDa, au niveau du mode de transmission des données.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « 2015_Controle_corrige »,
> épreuve sciences physiques 2015, session de contrôle, section Sciences de l'informatique).
> Barème et rédaction d'origine conservés, y compris les coquilles d'impression.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1-a** L'électrode B est reliée au pôle (−) du générateur. B est la cathode. Les ions $Cu^{2+}$ se dirigent vers l'électrode B.

**1-b**

$Cu^{2+} + 2e^- \longrightarrow Cu$

**1-c**

$2Br^- \longrightarrow Br_2 + 2e^-$

$Cu^{2+} + 2e^- \longrightarrow Cu$

$Cu^{2+} + 2Br^- \longrightarrow Cu + Br_2$

**2-a** $n(Cu)_{dép} = \frac{m}{M(Cu)} = 8.10^{-3}\,mol$.

**2-b** $n(Br_2) = n(Cu)_{dép} = 8.10^{-3}\,mol$.

**2-c** $n(Cu^{2+}) = CV - n(Cu)_{dép} = 3{,}2. 10^{-2}\,mol$.    $[Cu^{2+}] = \frac{n(Cu^{2+})}{V} = 16.10^{-2}\,mol.L^{-1}$.

**3-a** La lame de cuivre subit une oxydation. Elle s'amincit.

**3-b** Electrolyse à anode soluble.

## Physique (15 points)

**Exercice 1 (6 points)**

**I-1-a** D'après la loi des mailles on a :

$u_C(t) + u_L(t) = 0$, avec $u_C(t) = \frac{q}{C}$, $u_L(t) = L\frac{di}{dt}$. $u_C(t) + LC\frac{d^2u_C}{dt^2} = 0$ d'où $\frac{d^2u_C}{dt^2} + \frac{1}{LC}u_C(t) = 0$.

**1-b** $u_C(t) = U_{Cm}\sin(\omega_0t + \Phi)$.

$\frac{d^2u_C}{dt^2} = -\omega_0^2U_{Cm}\sin(\omega_0t + \varphi) = -\omega_0^2.u_C(t)$.

$\frac{d^2u_C}{dt^2} + \frac{1}{LC}u_C(t) = \left(\omega_0^2 + \frac{1}{LC}\right)u_C(t) = 0$. Avec $u_C(t) \neq 0 \Rightarrow \omega_0^2 = \frac{1}{LC}$.

**1-c** $T_0 = \frac{2\pi}{\omega_0}$, avec $\omega_0^2 = \frac{1}{LC}$ ; $T_0 = 2\pi\sqrt{LC}$.

**2-a** Le circuit ne renferme pas de générateur et l'amplitude de $u_C(t)$ n'est pas constante. Ainsi, les oscillations de $u_C(t)$ sont libres et amorties. La cause de la décroissance de l'amplitude de $u_C(t)$ est la résistance de la bobine ($r \neq 0$).

**2-b** $T = 0{,}8\,ms$.

**2-c** $T_0^2 = 4\pi^2LC \Rightarrow C = \frac{T_0^2}{4\pi^2L} = 20{,}2\,nF$.

**II-1-a** Loi des nœuds appliquée en E, $i = i_1 + i^-$, avec $i^- = 0$, car l'AOP est idéal, on a : $i = i_1$.

**1-b** Dans la maille (SENS) on peut écrire : $u_1 + \varepsilon + u'_1 = 0$ avec $\varepsilon = 0$, car AOP est idéal

$\Rightarrow u_1 = -u'_1$. $R_1i_1 = -R_1i'_1 \Rightarrow i_1 = -i'_1$.

**2-a** $u_2 = R_2i_2$, au point N on a : $i'_1 = i_2 + i_1 = i_2$, car $i_1 = 0$. Par la suite $u_2 = R_2i_2 = R_2i'_1 = -R_2i$.

**2-b** $U_{EM} = (-R_2).i \Rightarrow$ Ainsi, le dipôle (D) est un dipôle à résistance négative.

**3-a** Les oscillations sont non amorties.

**3-b** Le dipôle (D) sert à entretenir les oscillations de $u_C(t)$ : les oscillations sont dites entretenues.

**3-c** L'origine de l'énergie du dipôle (D) est la tension de polarisation de l'amplificateur opérationnel.

**Exercice 2 (6 points)**

**1-a** La transmittance T du quadripôle dépend de la fréquence N, le quadripôle étudié est un filtre électrique.

**1-b** $T_0 = 0{,}84$

**2-a** $T \geq \frac{T_0}{\sqrt2}$ ,

**2-b** $N_b = 200\,Hz$ ; $N_h = 250\,Hz$ et $N_0 = 225\,Hz$.

**2-c** Pour $T = \frac{T_0}{\sqrt2}$, le filtre étudié est caractérisé par deux fréquences de coupures $\Rightarrow$ il s'agit d'un filtre passe- bande.

**2-d** $BP = [200\,,\,250\,Hz]$.

**3-a** $\Delta N = \frac{N_0}{Q} \Rightarrow Q = \frac{N_0}{\Delta N} = 4{,}5$.

**3-b** Pour rendre le filtre plus sélectif, il faut diminuer la valeur de la résistance R.

**3-c** $Q = \frac{L\omega_0}{(R+r)} = \frac{2\pi N_0L}{(R+r)}$ d'où $L = \frac{Q(R+r)}{2\pi N_0} = 0{,}318\,H$.

**3-d** $LC\omega_0^2 = 1$. Par la suite, $4\pi^2N_0^2LC = 1$. D'où, $C = 1{,}57\,\mu F$.

**4-a** Pas d'effet sur $N_0$ ; car $N_0 = f(L, C)$

**b-** Il y a effet sur Q ; Q est inversement proportionnel à la résistance totale

**c-** La largeur de la bande passante augmente car $\Delta N = N_0/Q$.

**Exercice 3 (3 points)**

**1-** C'est la transmission de données sans fil et de faible portée

**2-** Les avantages de la technologie Bluetooth. Elle ne nécessite pas une ligne de vue directe pour communiquer. Transmission des données avec une faible consommation.

**3-** La technologie IrDa nécessite une vue directe pour communiquer cependant la technologie Bluetooth ne nécessite pas une ligne de vue directe pour assurer la transmission de données.
