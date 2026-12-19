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

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « 2010_Controle_corrige »,
> « EXAMEN DU BACCALAUREAT - SC.PHYSIQUES – Session de Contrôle 2010 », Section : Sciences de
> l'informatique). Rédaction d'origine conservée, y compris les coquilles d'impression ; les
> commentaires de l'auteur du corrigé sont repris en notes.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1-**

> [Figure 1 : dispositif d'électrolyse : ampèremètre (A), générateur (G) avec interrupteur (K), voltmètre (V) en dérivation ; cathode de graphite à gauche, anode de graphite à droite, plongeant dans la solution $(Br^- + Cu^{2+})$.]

L'électrolyse est une transformation réalisée par passage du courant.

**2- a-** $Br^-$ vers l'anode et $Cu^{2+}$ vers la cathode

**b-** $2Br^- \rightarrow Br_2 + 2e^-$
$Cu^{2+} + 2e^- \rightarrow Cu$

**c-** Anode : borne + : oxydation de $Br^-$
Cathode : borne - : réduction de $Cu^{2+}$

L'oxydation correspond à une perte d'électron ; la réduction correspond à un gain d'électrons

**3-** C'est une réaction imposée par le générateur.
Une réaction est dite imposée si elle se produit grâce à un apport continu d'énergie.

**4-** Le nombre de mole $n(Br_2) = n(Cu) = \frac{m}{M} = 10^{-2}$ mol $V(Br_2) = n(Br_2) V_M = 240$ mL

La quantité de matière n d'une espèce chimique dissoute dans une solution de concentration C et de volume V se déduit de la relation n = CV.
n s'exprime en mol, V en L et C en mol.L⁻¹

## Physique (15 points)

**Exercice 1 (5 points)**

**I-**

> [Figure : circuit RL avec générateur $E$, résistor $R_0$, bobine $(L, r)$, masse $M$ ; voie $Y_1$ aux bornes du générateur et voie $Y_2$ entre $R_0$ et la bobine.]

Il est conseillé de choisir un point commun entre l'une des deux bornes du résistor et du générateur qui sera la masse M pour pouvoir visualiser simultanément la tension aux bornes du générateur et celles aux bornes du conducteur ohmique.

**2- a-** $(C_2)$ correspond à la tension u aux bornes du générateur , u = E, car E = constante au cours du temps.
La courbe représentant la tension la plus grande correspond à celle du générateur vue que le circuit comporte en série un récepteur passif de résistance R = r + R₀ et une bobine d'inductance L.

**2- b-** E = 6V

**3- a-** la réponse d'un dipôle RL en courant est constituée de deux régimes : un régime transitoire au cours duquel l'intensité augmente en exponentielle à partir de la valeur zéro en tendant vers I₀ et un régime permanent caractérisé par un courant continu d'intensité
$I_0 = \frac{E}{r+R_0}$ et d'après le graphe : $rI_0 = 1V = u_r$ donc: $\frac{E - rI_0}{R_0} = I_0 = 0{,}1$ A

**3- b-** $r = \frac{u_r}{I_0} = \frac{1}{0{,}1} = 10\,\Omega$

**4-** $\tau = 10$ ms $= \frac{L}{R}$ et $R = r + R_0 = 60\,\Omega \Rightarrow L = R.\tau = 60.10.10^{-3} = 0{,}6$ H

**5-** $E_m = \frac{1}{2}LI_0^2 = \frac{1}{2}0{,}6.0{,}1^2 = 3$ mJ

**Exercice 2 (7 points)**

**A- Étude théorique :**

**1-a-** C'est un filtre passif vu la présence de la bobine inductive. Ces filtres se caractérisent par l'usage exclusif de composants passifs (résistor, condensateurs, bobines)

**1-b-**

> [Figure : circuit $E$, $N$, $S$ : bobine $(L, r)$ entre $E$ et $N$ (tension $u_B$), condensateur $C$ entre $N$ et $S$ (tension $u_C$), résistor $R_0$ entre $S$ et la masse $M$ (tension $u_S$) ; entrée $u_E$ entre $E$ et $M$.]

**2-** loi des mailles : $u_E(t) = u_B(t) + u_C(t) + u_{R_0}(t)$
Pour simplifier, on prendra : $u(t) = u$
$u_E(t) = L\frac{di}{dt} + r.i + \frac{q}{C} + R_0.i$   (Équation 1)

avec $u_{R_0} = R_0.i \Rightarrow i = \frac{u_{R_0}}{R_0} = \frac{u_S}{R_0}$   et   $q = \int i dt = \int\frac{u_S}{R_0} dt$

Remplaçons dans (Équation 1) :

$u_E = \frac{L}{R_0}.\frac{du_S}{dt} + \frac{r}{R_0}u_S + \frac{1}{C.R_0}\int\frac{u_S}{R_0}dt + u_S$

On obtient alors :

$\left(1 + \frac{r}{R_0}\right)u_S(t) + \frac{L}{R_0}.\frac{d\,u_S(t)}{dt} + \frac{1}{R_0C}\int u_S(t).dt = u_E(t)$

Pour établir l'équation différentielle régissant l'évolution temporelle d'une grandeur électrique (intensité de courant par exemple) du circuit série ; les éléments de réponse exigibles sont :

- Schéma du circuit série,
- Représentation du sens positif du courant,
- Représentation des tensions le long du circuit,
- Ecriture de l'équation traduisant la loi des mailles,
- Déduction de l'équation différentielle.

**3- a-** $u_E(t) = U_{Em}\sin(2\pi Nt)$ → Vecteur de Fresnel caractérisé par [$U_{Em}$, 0]

$\left(1 + \frac{r}{R_0}\right)u_S(t) = \left(1 + \frac{r}{R_0}\right)U_{Sm}\sin(2\pi Nt + \varphi)$. → Vecteur de Fresnel caractérisé par [$U_{Sm}$, φ]

$\frac{L}{R_0}.\frac{d\,u_S(t)}{dt}$ → Vecteur de Fresnel caractérisé par [$2\pi N\frac{L}{R_0}U_{Sm}$, $\varphi + \frac{\Pi}{2}$]

$\frac{1}{R_0C}\int u_S(t).dt$ → Vecteur de Fresnel caractérisé par [$\frac{1}{2\Pi N}\frac{1}{R_0C}U_{Sm}$, $\varphi - \frac{\Pi}{2}$]

> [Figure : diagramme de Fresnel : $O$ à l'origine sur l'axe des phases (pointillés) ; $\overline{OA}$ de norme $(1+\frac{r}{R_0})U_{Sm}$ ; $\overline{AB}$ de norme $2\pi N\frac{L}{R_0}U_{Sm}$ ; $\overline{BE}$ de norme $\frac{1}{2\Pi N}\frac{1}{R_0C}U_{Sm}$ ; $\overline{OE}$ de norme $U_{Em}$ sur l'axe ; angle $\varphi$ entre $\overline{OE}$ et $\overline{OA}$ ; « Origine des phases » indiquée à droite.]

**3- b-** $\|\overline{OE}\|^2 = \|\overline{OA}\|^2 + \|\overline{AB}\|^2 + \|\overline{BE}\|^2$

$U_{Em}^2 = \left[\left(1 + \frac{r}{R_0}\right)U_{Sm}\right]^2 + \left[2\pi N\frac{L}{R_0}U_{Sm}\right]^2 + \left[\frac{1}{2\Pi N}\frac{1}{R_0C}U_{Sm}\right]^2$

$T = \frac{U_{Sm}}{U_{Em}} = \frac{R_0}{R}.\frac{1}{\sqrt{1 + \left(\frac{2\pi NL}{R} - \frac{1}{2\pi NRC}\right)^2}}$

**3- c-** La transmittance maximale $\frac{2\pi NL}{R} - \frac{1}{2\pi NRC} = 0$ , $T_0 = \frac{R_0}{R} = \frac{R_0}{r + R_0} < 1$ (car elle est le produit de deux quantités inférieures à 1: $\frac{R_0}{R} = \frac{R_0}{r + R_0} < 1$ et $\frac{1}{\sqrt{1 + \left(\frac{2\pi NL}{R} - \frac{1}{2\pi NRC}\right)^2}} < 1$)

$T_0 < 1$ donc le filtre et atténuateur de tension.

**B- Étude expérimentale :**

**1-a-** $T_0 = 0{,}85s$

**1-b-** $N_0 = 1000$ Hz

**1-c-** $\Delta N \rightarrow \frac{T_0}{\sqrt2} \Rightarrow \Delta N = 100$ H  C'est un filtre passe bande car il est passant pour les signaux de fréquences comprises entre 950Hz et 1050Hz.

**2-a-** Pour $N = N_0$, on a $Z = R = R_0 + r = 500\,\Omega$

$T_0 = 0{,}85 = \frac{R_0}{r + R_0} \Rightarrow R_0 = R.T = 425\,\Omega$

**2-b-** à la résonance $L.2\Pi N = \frac{1}{C 2\Pi N} \Rightarrow C = \frac{1}{L4\Pi^2N^2} = 31{,}6.10^{-9}F$

**2-c-** $Q = \frac{N_0}{\Delta N} = \frac{1000}{100} = 10$

**2-d-** Un filtre passe-bande est d'autant plus sélectif que son facteur de qualité est nettement supérieur à 1.

**3-a-** Le filtre est passant pour les fréquences N telle que: $N_0 - \frac{\Delta N}{2} < N < N_0 + \frac{\Delta N}{2} \Rightarrow$ 950 Hz < N < 1050 Hz  Comme la fréquence 800Hz n'appartient pas à la bande passante donc le signal n'est pas transmis.

**3-b-** $Q = \frac{L2\Pi N}{R_0 + r} = \frac{N_0}{\Delta N} \Rightarrow \Delta N = \frac{R_0 + r}{L2\Pi N}N_0$   En ayant N constante, pour augmenter ΔN pour que la bande passante contienne N, il faut augmenter $R_0$.

**Exercice 3 : Étude d'un document scientifique (3 points)**

**1)** D'après le texte, le type d'onde utilisé pour détecter des obstacles dans le milieu marin est l'écho de l'onde acoustique.

**2)** Le phénomène d'absorption des ondes hertziennes par l'eau de mer empêche la propagation des ondes hertziennes.

**3)** La vitesse de propagation de l'onde acoustique dépend de la nature du milieu de propagation et non pas de la fréquence. En effet, dans l'eau, quelle que soit la fréquence, ces ondes se transmettent à la vitesse du son, soit 1480 m.s⁻¹, c'est-à-dire, environ, cinq fois plus vite que dans l'air.

**4)** Pour augmenter la portée d'une onde acoustique on doit diminuer sa fréquence. En effet, le calcul montre que l'énergie émise est réduite au tiers de sa valeur au bout de 30 km à la fréquence N de 40000 Hz, et à 5 km si N = 100000 Hz..
