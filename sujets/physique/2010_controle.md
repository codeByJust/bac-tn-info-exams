---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2010
session: Contrôle
---

# Chimie : (5 points)

Sous la hotte d'un laboratoire, on obtient le cuivre métallique par l'électrolyse d'une solution aqueuse de bromure de cuivre II $(Cu^{2+} + 2Br^-)$. La **figure 1** représente le schéma **incomplet** du dispositif d'électrolyse.

> [Figure 1 : électrolyseur — cathode (graphite) à gauche et anode (graphite) à droite plongeant dans la solution $(Br^- , Cu^{2+})$.]

**1)** En vue d'avoir le schéma complet du dispositif d'électrolyse, recopier la **figure 1** et la compléter à l'aide des composants suivants : ampèremètre (A), générateur (G), interrupteur (K) et voltmètre (V).

**2)** On ferme l'interrupteur K, l'électrolyse est réalisée sous une tension E avec une intensité constante I. Au bout d'une durée $\Delta t$, on constate que la cathode se recouvre d'un dépôt de cuivre métallique et au voisinage de l'anode, il se forme le gaz dibrome $Br_2$.

- a- Sur le schéma du dispositif d'électrolyse précédent, indiquer par des flèches, le sens de déplacement des anions et celui des cations lorsque l'interrupteur K est fermé.
- b- Écrire les demi-équations correspondant aux transformations se produisant aux deux électrodes.
- c- Préciser l'électrode siège d'une oxydation et celle siège d'une réduction.

**3)** L'équation de la réaction chimique qui se produit au cours de l'électrolyse est :

$$2Br^- + Cu^{2+} \longrightarrow Br_2 + Cu \quad (1)$$

La réaction chimique ayant lieu est-elle spontanée ou imposée ? Justifier.

**4)** Au bout de la durée $\Delta t$, la masse du cuivre déposé est $m = 63{,}5\cdot10^{-2}\ g$. Quel est le volume de dibrome $Br_2$ libéré au voisinage de l'anode ?

**On donne :**

- la masse molaire atomique du cuivre : $M = 63{,}5\ g\cdot mol^{-1}$ ;
- le volume molaire : $V_M = 24\ L\cdot mol^{-1}$.

# Physique : (15 points)

## Exercice 1 (5 points)

Un circuit électrique comporte, placés en série, un générateur de tension idéal de force électromotrice E, un interrupteur K, un conducteur ohmique de résistance $R_0 = 50\ \Omega$, une bobine d'inductance L et de résistance r. L'origine des temps est l'instant de fermeture de l'interrupteur K. À l'aide d'un oscilloscope, on visualise simultanément la tension aux bornes du générateur et celle aux bornes du conducteur ohmique $u_{R_0}(t)$. Les courbes obtenues sont $\mathscr{C}_1$ et $\mathscr{C}_2$, comme l'indique **la figure 2**.

> [Figure 2 : Tensions (V) en fonction de $t(ms)$ — $\mathscr{C}_2$ : droite horizontale à 6 V ; $\mathscr{C}_1$ : exponentielle croissante de 0 vers l'asymptote 5 V ; la demi-droite $(\Delta)$ est tangente à $\mathscr{C}_1$ à l'instant de date $t = 0$.]

**1)** Le schéma du montage électrique précédent est représenté ci-contre. Recopier ce schéma et le compléter en indiquant les branchements à l'oscilloscope.

> [Figure (schéma) : générateur E, interrupteur K, résistor $R_0$ et bobine (L, r) en série.]

**2)**

- a- Laquelle des deux courbes $\mathscr{C}_1$ et $\mathscr{C}_2$ correspond à la tension aux bornes du générateur. Justifier.
- b- En déduire la valeur de la force électromotrice E.

**3)**

- a- Montrer, qu'en régime permanent, la valeur de l'intensité du courant électrique qui s'établit dans le circuit est $I_0 = 0{,}1\ A$.
- b- Déterminer alors la valeur de la résistance r de la bobine.

**4)** Déterminer graphiquement la valeur de la constante de temps $\tau$ du dipôle RL, sachant que l'intensité i du courant parcourant ce dipôle est $i = I_0\left(1 - e^{-t/\tau}\right)$ avec $\tau = \dfrac{L}{R}$ et $R = R_0 + r$. Vérifier que la valeur de l'inductance L est égale à 0,6 H.

**5)** Calculer l'énergie magnétique $E_m$ emmagasinée dans la bobine en régime permanent.

## Exercice 2 (7 points)

Un filtre électrique comprend en série : un résistor de résistance $R_0$ réglable, un condensateur de capacité C, une bobine d'inductance L et de résistance r. Ce filtre est alimenté par une tension sinusoïdale de valeur maximale $U_{Em}$ constante, de fréquence N réglable et d'expression $u_E(t) = U_{Em}\sin(2\pi Nt)$.

La tension de sortie $u_s(t)$ est la tension aux bornes du résistor : $u_s(t) = U_{Sm}\sin(2\pi Nt + \varphi)$.

## A- Étude théorique

**1)**

- a- Le filtre considéré est-il actif ou passif ? Justifier.
- b- Schématiser le circuit. Choisir un sens positif pour le courant électrique et représenter les tensions aux bornes des différents dipôles du circuit.

**2)** Montrer que l'équation différentielle régissant les variations de $u_s(t)$ est :

$$\left(1 + \frac{r}{R_0}\right)u_s(t) + \frac{L}{R_0}\,\frac{du_s(t)}{dt} + \frac{1}{R_0C}\int u_s(t)\,dt = u_E(t)$$

**3)**

- a- Faire la construction de Fresnel relative à l'équation différentielle précédente.
- b- En exploitant cette construction de Fresnel, montrer que la transmittance T du filtre étudié est donnée par l'expression :

$$T = \frac{R_0}{R}\cdot\frac{1}{\sqrt{1 + \left(\dfrac{2\pi NL}{R} - \dfrac{1}{2\pi NRC}\right)^2}} \quad \text{avec } R = R_0 + r$$

  On rappelle que $T = \dfrac{U_{Sm}}{U_{Em}}$.

- c- Écrire, en fonction de r et $R_0$, l'expression de la transmittance maximale $T_0$ du filtre. En déduire que le filtre considéré est un atténuateur de tension.

## B- Étude expérimentale

Pour une tension $U_{Em}$ donnée, on fait varier la fréquence N du générateur. Pour chaque valeur de N, on mesure la tension maximale $U_{Sm}$ et par la suite on détermine la valeur de la transmittance T du filtre. La courbe de **la figure 3** traduit la variation de T en fonction de N.

> [Figure 3 : T en fonction de $N(Hz)$ de 0 à ~1400 — courbe en cloche avec maximum $T_0 \approx 0{,}85$ vers $N_0 = 1000\ Hz$.]

**1)** À partir du graphe, déduire la valeur de :

- a- la transmittance maximale $T_0$ du filtre,
- b- la fréquence propre $N_0$ du filtre,
- c- la largeur $\Delta N$ de la bande passante. Préciser en le justifiant, si le filtre est passe bas, passe haut ou passe bande.

**2)** Pour $N = N_0$, le circuit est en état de résonance d'intensité.

- a- Sachant que l'impédance du filtre est $Z = 500\ \Omega$, montrer que la valeur de la résistance $R_0$ est 425 Ω.
- b- Sachant que $L = 0{,}8\ H$, déterminer la valeur de la capacité C du condensateur.
- c- Le facteur de qualité Q du filtre, est donné par : $Q = \dfrac{N_0}{\Delta N}$. Calculer Q.
- d- Choisir et recopier la proposition correcte parmi celles données ci-dessous :

  Un filtre passe bande est d'autant plus sélectif si :
  - sa bande passante est nettement grande devant sa fréquence propre,
  - son facteur de qualité est nettement supérieur à 1.

**3)** On applique à l'entrée du filtre un signal (S) dont la valeur de la fréquence est $N = 800\ Hz$.

- a- Justifier que le signal (S) n'est pas transmis.
- b- Doit-on augmenter ou diminuer la résistance $R_0$ pour qu'il y ait transmission du signal. Justifier.

## Exercice 3 : Étude d'un document scientifique (3 points)

## Voir grâce aux ondes sonores

> «… La sécurité de la navigation, en temps de paix comme en temps de guerre, pose des problèmes de signalisation et de sondage qui ne peuvent être résolus qu'en recourant à des ondes de genres ondes acoustiques. On doit en effet passer par le milieu marin, en recourant à l'écho, pour déceler la présence d'obstacles (icebergs, navires, roches, …) ou pour exécuter des sondages ; or, dans ce cas, les ondes hertziennes ne peuvent pas convenir parce qu'elles sont trop vite absorbées, l'eau de mer étant très bonne conductrice. C'est donc aux ondes acoustiques, qui s'absorbent beaucoup moins vite, qu'on doit recourir…Paul Langevin a donné des renseignements…qui ont permis de résoudre la question de l'application des ondes acoustiques. Dans l'eau, quelle que soit la fréquence, ces ondes se transmettent à la vitesse du son, soit 1480 m.s⁻¹, c'est-à-dire, environ, cinq fois plus vite que dans l'air. Le calcul montre que l'énergie émise est réduite au tiers de sa valeur au bout de 30 km à la fréquence N de 40 kHz, et à 5 km si N = 100 kHz… »
>
> **Revue générale des sciences pures et appliquées 1924 (Tome 35)**
>
> *Sondage : exploration en profondeur*
> *Ondes acoustiques : ondes sonores*
> *Paul Langevin : physicien français (1872-1946), il a mis au point, le « sonar », appareil destiné à détecter les sous-marins en utilisant la réflexion des ondes ultrasonores sur ces objets.*

**Questions :**

**1)** D'après le texte, quel type d'onde utilise-t-on pour détecter des obstacles dans le milieu marin.

**2)** Quelle propriété de l'eau de mer empêche la propagation des ondes hertziennes ?

**3)** La vitesse de propagation de l'onde acoustique dépend-elle de sa fréquence ou de la nature du milieu de propagation ? Justifier.

**4)** Pour augmenter la portée d'une onde acoustique doit-on augmenter ou diminuer sa fréquence ? Justifier.
