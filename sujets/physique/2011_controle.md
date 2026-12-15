---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2011
session: Contrôle
---

# Chimie (5 points)

On prépare une solution aqueuse (S) de permanganate de potassium $(KMnO_4)$ de volume $V_1 = 0{,}5\ L$ et de concentration molaire $C_1 = 1{,}40\cdot10^{-2}\ mol\cdot L^{-1}$.

**1-** Calculer la quantité de matière $n_1$ de $KMnO_4$ contenue dans (S).

**2-** Déterminer la masse de permanganate de potassium utilisée.

**3-** La solution de $KMnO_4$, fraichement préparée, est utilisée pour doser une solution aqueuse de sulfate de fer II $(FeSO_4)$ acidifiée, de volume $V_2 = 20\ mL$ et de concentration molaire $C_2$.

- a- Reproduire et compléter le schéma de la **figure 1**.

Durant cette réaction, les ions $Fe^{2+}$ se transforment en ions $Fe^{3+}$, tandis que les ions $MnO_4^-$ se transforment en ions $Mn^{2+}$, selon l'équation :

$$MnO_4^- + 8H_3O^+ + 5e^- \longrightarrow Mn^{2+} + 12H_2O$$

> [Figure 1 : dispositif de dosage — burette graduée (deux flèches indiquent des annotations à compléter : haut de la burette et robinet) au-dessus d'un erlenmeyer (deux flèches indiquent des annotations à compléter : le col de l'erlenmeyer et la solution contenue) posé sur un agitateur magnétique.]

- b- Écrire l'équation de transformation des ions $Fe^{2+}$ et dire s'il s'agit d'une oxydation ou d'une réduction.
- c- Écrire l'équation bilan de la réaction des ions $MnO_4^-$ avec les ions $Fe^{2+}$.

**4-** L'équivalence est obtenue par l'ajout, à la solution aqueuse de sulfate de fer II, d'un volume $V' = 14{,}3\ mL$ de (S).

- a- Préciser la méthode de repérage du point d'équivalence dans un tel dosage.
- b- Montrer qu'à l'équivalence on a : $C_1V' = \dfrac{C_2V_2}{5}$.
- c- Calculer la valeur de la concentration molaire $C_2$.

**5-** Déterminer la valeur de la masse m de $FeSO_4$ nécessaire à la préparation de la solution aqueuse de sulfate de fer II, de concentration molaire $C_2$ et de volume $V_2 = 20\ mL$.

**On donne : $M_{(KMnO_4)} = 158\ g\cdot mol^{-1}$ ; $M_{(FeSO_4)} = 152\ g\cdot mol^{-1}$.**

# Physique (15 points)

## Exercice n°1 (7 points)

**A-** Un conducteur ohmique de résistance $R = 320\ \Omega$ et un condensateur, de capacité C variable sont montés en série avec un générateur de **fem** $E = 6\ V$ (**figure 2**).

Un système d'acquisition approprié permet de suivre simultanément, l'évolution au cours du temps, des tensions $u_c(t)$ aux bornes du condensateur et $u_R(t)$ aux bornes du conducteur ohmique. La fermeture de l'interrupteur k, à l'instant $t = 0$, déclenche l'acquisition.

Pour $C = C_1$, on obtient les courbes (a) et (b) de la **figure 3 de la page 5/5 (feuille annexe)**.

> [Figure 2 : circuit série — générateur de tension E, interrupteur k, résistor R et condensateur C (variable), intensité i.]

**1-** Montrer, en respectant l'orientation du circuit, que l'équation différentielle régissant l'évolution de la tension instantanée $u_c(t)$ peut se mettre sous la forme :

$$\frac{du_c}{dt} + \frac{1}{\tau}\,u_c = \frac{E}{\tau}\,, \text{ avec } \tau = RC$$

**2-** Justifier que la courbe (b) correspond à $u_R(t)$.

**3-**

- a- Déterminer, graphiquement, la valeur de la constante de temps $\tau$.
- b- En déduire la valeur de la capacité $C_1$ du condensateur.

**B-** Avec le conducteur ohmique de résistance R et le condensateur de capacité C variable, on réalise un filtre RC (**figure 4**).

Pour $C = C_2$, un générateur basse fréquence impose à l'entrée du filtre une tension sinusoïdale : $u_E(t) = U_{Em}\sin(2\pi Nt)$, d'amplitude $U_{Em}$ constante et de fréquence N réglable.

La tension de sortie du filtre est : $u_S(t) = U_{Sm}\sin(2\pi Nt + \varphi)$.

> [Figure 4 : filtre RC — entrée $u_E(t)$ à travers le résistor R ; condensateur C (variable) en parallèle ; tension de sortie $u_S(t)$ aux bornes de C.]

**1-** Préciser la nature de ce filtre (passif ou actif).

**2-** L'équation différentielle vérifiée par la tension instantanée $u_s(t)$ est de la forme : $RC\dfrac{du_s}{dt} + u_s = u_E$.

Faire la construction de Fresnel relative à cette équation différentielle.

**3-** Montrer que la fonction de transfert T, de ce filtre, a pour expression : $T = \dfrac{1}{\sqrt{1 + (2\pi NRC)^2}}$.

**4-** Déterminer l'expression de la fréquence de coupure $N_C$ du filtre.

**C-** L'évolution du gain G du filtre, en fonction de la fréquence N, est donnée par la courbe de la **figure 5 de la page 5/5 (feuille annexe à rendre avec la copie)**.

**1-** Préciser la nature de ce filtre (passe-haut ou passe-bas).

**2-** Déterminer graphiquement la valeur de $N_C$.

**3-** En déduire la largeur de la bande passante du filtre.

**4-** On considère deux signaux sinusoïdaux de fréquences respectives $N_1 = 2\ kHz$ et $N_2 = 6\ kHz$. Préciser, en le justifiant, le signal pour lequel le filtre est non passant.

## Exercice n°2 (5 points)

On donne le schéma du montage simplifié d'un convertisseur numérique-analogique à réseau de résistances pondérées (R, 2R, 4R) et à trois bits (**figure 6**).

> [Figure 6 : convertisseur numérique-analogique à résistances pondérées — tension de référence $U_{r\acute ef}$ ; résistances $R_2 = R$, $R_1 = 2R$ et $R_0 = 4R$ traversées respectivement par les intensités $I_2$, $I_1$, $I_0$ vers les interrupteurs $k_2$, $k_1$, $k_0$ commandés par les variables logiques $a_2$, $a_1$, $a_0$ ; ampli-op avec entrée inverseuse $(-)$ et entrée non inverseuse $(+)$ à la masse ; résistance de contre-réaction R′ traversée par l'intensité i ; tension de sortie $u_s$.]

L'amplificateur opérationnel est supposé idéal, fonctionnant en régime linéaire avec une tension de polarisation $U_{Sat} = \pm 15\ V$.

La tension de référence du convertisseur est notée $U_{r\acute ef}$ et sa tension de sortie $u_s(t)$.

Les interrupteurs $k_j$ du convertisseur sont commandés par les variables logiques $a_j$ du signal transformé. Ainsi on a :

- pour $a_j = 0$, l'interrupteur $k_j$ est ouvert et par suite, le conducteur ohmique $R_j$ correspondant n'est parcouru par aucun courant ($I_j = 0$),
- pour $a_j = 1$, l'interrupteur $k_j$ est fermé et le conducteur ohmique $R_j$ correspondant est parcouru par un courant ($I_j \neq 0$).

**1-** Établir l'expression de l'intensité du courant $I_0$ qui traverse $R_0$, pour : $a_0 = 1$ et $a_1 = a_2 = 0$.

**2-** En déduire que l'expression de l'intensité du courant $I_1$ qui traverse $R_1$, pour : $a_0 = a_2 = 0$, peut se mettre sous la forme : $I_1 = -a_1\dfrac{U_{r\acute ef}}{R_1}$.

**3-**

- a- Montrer que l'intensité du courant électrique i, qui traverse le conducteur ohmique R′, pour $a_0 = a_1 = a_2 = 1$, a pour expression : $i = -\dfrac{U_{r\acute ef}}{4R}\left[4a_2 + 2a_1 + a_0\right]$.
- b- En déduire que l'expression de la tension de sortie $u_s(t)$ du convertisseur peut se mettre sous la forme : $u_s(t) = kN$, avec N l'équivalent décimal du mot binaire [N] et $k = \dfrac{R'}{4R}U_{r\acute ef}$.

**4-** Calculer la tension pleine échelle (P.E) du convertisseur et son quantum q.

**5-** Déterminer la tension de sortie analogique $u_s$ qui correspond à l'information numérique (101).

**On donne : $R = R' = 10\ k\Omega$ et $U_{r\acute ef} = 6\ V$.**

## Exercice n°3 (3 points) — « Étude d'un document scientifique »

## Transformateur et transport d'électricité

> Le transformateur est un convertisseur qui permet, à partir d'une tension sinusoidale, d'obtenir, en général, une autre tension sinusoïdale de même fréquence dont l'amplitude est différente. Il est composé d'un noyau ferromagnétique entouré de deux bobines métalliques. Lorsque la première bobine (le primaire) est traversée par un courant sinusoidal, le noyau est le siège d'un champ magnétique variable au cours du temps, ce qui fait apparaître aux bornes de la seconde bobine (le secondaire) une **fem induite**.
>
> L'utilisation industrielle principale des transformateurs est le transport de l'électricité. Ils servent à élever la tension pour le transport et à l'abaisser pour l'utilisation. Ce transport s'effectue avec des pertes importantes. En effet, les lignes de transport sont des fils électriques, donc des résistors. Les pertes de transport correspondent aux pertes par effet Joule. Pour limiter cette perte d'énergie, les compagnies d'électricité, assurent le transport de l'électricité sous haute tension.
>
> **D'après J.C Dumielle, Terminales C/E**

**Questions :**

**1-** Préciser, à partir du texte, les différents constituants d'un transformateur.

**2-** En se référant à la phrase soulignée dans le texte :

- a- Nommer le phénomène sur lequel est basé le principe de fonctionnement du transformateur.
- b- Expliquer pourquoi les transformateurs ne peuvent fonctionner qu'en courant alternatif.

**3-** Justifier l'intérêt du transport d'électricité à tension élevée.

---

## Feuille annexe (page 5/5)

**Figure 3** : Tension en V en fonction de t en ms de 0 à 6 — courbe (a) : exponentielle croissante de 0 vers l'asymptote 6 V ; courbe (b) : exponentielle décroissante de 6 V vers l'asymptote 0 V ; tangente en pointillés à (a) à $t = 0$.

**Figure 5** : $G(dB)$ en fonction de $N(kHz)$ (échelle logarithmique de ~0,5 à 10) — courbe plate à ~0 dB jusqu'à ~1 kHz puis décroissante : −2 dB vers ~4 kHz, −4 dB vers ~10 kHz (passe-bas) ; la portion rouge correspond à la courbe de réponse du filtre.
