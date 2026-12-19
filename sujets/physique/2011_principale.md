---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2011
session: Principale
---

# Chimie (5 points)

On considère la pile électrochimique (P) schématisée par la **figure 1**.

> [Figure 1 : pile Daniell — lame de zinc plongeant dans une solution de sulfate de zinc $(ZnSO_4)$ ; lame de cuivre plongeant dans une solution de sulfate de cuivre $(CuSO_4)$ ; les deux compartiments reliés par un pont salin.]

Les solutions aqueuses de sulfate de cuivre et de sulfate de zinc ont la même concentration molaire $C = 0{,}1\ mol\cdot L^{-1}$ et le même volume $V = 50\ mL$.

**1-** Donner le nom et le symbole de la pile (P).

**2-** Écrire l'équation chimique associée à cette pile.

**3-** Lorsque la pile débite du courant électrique dans un circuit extérieur, la lame de zinc s'amincit progressivement et du cuivre métallique se dépose sur la lame de cuivre.

- a- Écrire l'équation de la transformation chimique qui a lieu au niveau de chacune des deux électrodes de la pile (P).
- b- En déduire l'équation bilan de la réaction chimique spontanée qui a lieu, dans la pile (P), au cours de son fonctionnement, et préciser sa polarité.

**4-** Après une certaine durée de fonctionnement, la lame de cuivre se recouvre d'une couche métallique de masse $m = 254\ mg$.

- a- Déterminer la quantité de matière $n_{Cu}$ de cuivre déposée.
- b- Calculer la nouvelle concentration molaire de la solution de sulfate de cuivre.

*On suppose que le volume de la solution, dans chaque compartiment de (P), reste inchangé.*

**5-** Pour réaliser l'affinage d'une lame de cuivre, on utilise une solution aqueuse de sulfate de cuivre, un générateur de tension continue et deux électrodes, dont l'une est en graphite et l'autre en cuivre (électrode à affiner).

- a- Faire le schéma du montage, en précisant la polarité du générateur.
- b- Donner l'intérêt pratique d'une telle électrolyse.

**On donne : $M(Cu) = 63{,}5\ g\cdot mol^{-1}$.**

# Physique (15 points)

## Exercice n°1 (7 points)

**A-** On réalise un circuit électrique série, constitué d'un générateur de tension de force électromotrice E, un interrupteur K, un conducteur ohmique de résistance R et une bobine d'inductance L et de résistance r (**figure 2**).

À un instant $t = 0$, on ferme le circuit.

> [Figure 2 : circuit série — générateur de tension E, interrupteur K, résistor R et bobine (L, r), intensité i.]

**1-** Exprimer, en fonction de l'intensité instantanée $i(t)$ du courant qui circule dans le circuit, les tensions instantanées $u_R(t)$ aux bornes du conducteur ohmique et $u_B(t)$ aux bornes de la bobine.

**2-** En respectant l'orientation du circuit, montrer que l'équation différentielle vérifiée par $i(t)$ peut se mettre sous la forme :

$$\frac{di}{dt} + \frac{1}{\tau}\,i = \frac{E}{L}\,, \text{ avec } \tau = \frac{L}{R+r}$$

**3-** Vérifier que : $i(t) = \dfrac{E}{R+r}\left(1 - e^{-\frac{t}{\tau}}\right)$ est solution de cette équation.

**4-** Déterminer, en régime permanent :

- a- l'expression de l'intensité $I_0$ du courant qui circule dans le circuit, en fonction de E, R et r,
- b- l'expression de la tension $U_{B_0}$ aux bornes de la bobine, en fonction de r et $I_0$.

**B-** À l'aide d'un oscilloscope à mémoire, convenablement réglé, on visualise simultanément l'évolution des tensions $u_R(t)$ et $u_B(t)$. On obtient les courbes (a) et (b) de la **figure 3**.

**1-** Montrer que la courbe (b) correspond à $u_B(t)$.

**2-** Par exploitation des courbes (a) et (b) de la **figure 3**, déterminer :

> [Figure 3 : tension (V) en fonction de temps (s) de 0 à 0,06 — courbe (a) : exponentielle croissante de 0 vers l'asymptote ~5 V ; courbe (b) : exponentielle décroissante de 6 V vers l'asymptote ~1 V ; tangente en pointillés à (b) à $t = 0$.]

- a- la valeur de l'intensité $I_0$, sachant que $R = 20\ \Omega$,
- b- la valeur de la tension $U_{B_0}$ et déduire celle de la résistance r,
- c- la constante de temps $\tau$ et déduire la valeur de l'inductance L.

**C-** On insère dans le circuit précédent (**figure 2**), un condensateur de capacité C et on remplace le générateur de tension par un générateur basse fréquence (GBF) délivrant une tension sinusoïdale $u(t) = U_m\sin(2\pi Nt)$, d'amplitude $U_m$ constante et de fréquence N réglable. Un oscilloscope bicourbe permet de visualiser simultanément, l'évolution au cours du temps des tensions $u(t)$ aux bornes du générateur et $u_R(t)$ aux bornes du conducteur ohmique.

Pour une fréquence $N_0$ du GBF, on obtient les courbes de la **figure 4**.

> [Figure 4 : tension (V) en fonction de $t$ en ms — deux sinusoïdes quasi en phase ; courbe (a′) : grande amplitude (~5 V) ; l'autre courbe : amplitude légèrement inférieure ; graduations 2 à 32 ms sur l'axe horizontal.]

**1-** Préciser, en le justifiant, le phénomène physique dont le circuit est le siège.

**2-** Montrer que la courbe (a′) correspond à $u(t)$.

**3-** Par exploitation des courbes de la **figure 4**, déterminer la valeur de :

- a- la fréquence $N_0$ du GBF,
- b- l'intensité efficace I du courant qui circule dans le circuit,
- c- la capacité C du condensateur. **On donne $L = 0{,}19\ H$.**

## Exercice n°2 (5 points)

On réalise le montage du filtre électrique schématisé par la **figure 5** et constitué de deux conducteurs ohmiques de résistances respectives $R_1$ et $R_2$, d'un amplificateur opérationnel supposé idéal et d'un condensateur de capacité C. Une tension électrique sinusoïdale : $u_E(t) = U_{Em}\sin(2\pi Nt)$, d'amplitude constante et de fréquence N réglable est appliquée à l'entrée du filtre. La tension de sortie est :

$$u_S(t) = U_{Sm}\sin(2\pi Nt + \varphi)$$

> [Figure 5 : filtre actif — entrée $u_E(t)$ à travers le résistor $R_2$ (intensité $i_2$) vers l'entrée inverseuse $(-)$ ; résistor $R_1$ (intensité $i_1$) et condensateur C (intensité $i_c$) en parallèle entre l'entrée inverseuse et la sortie S ; entrée non inverseuse $(+)$ à la masse ; tensions différentielle $\varepsilon$ et de sortie $u_S(t)$.]

**1-** Justifier qu'il s'agit d'un filtre actif.

**2-** La transmittance T de ce filtre a pour expression :

$$T = \frac{T_0}{\sqrt{1 + (2\pi NR_1C)^2}}\,, \text{ avec } T_0 = \frac{R_1}{R_2}$$

- a- Préciser le comportement de ce filtre pour les faibles et les hautes fréquences.
- b- En déduire la nature du filtre (passe-bas, passe-haut).
- c- Déterminer l'expression de sa fréquence de coupure $N_C$.

**3-** Pour une fréquence $N_1$ de la tension d'entrée et pour $R_2 = R_1$, les variations des tensions $u_E(t)$ et $u_S(t)$ au cours du temps sont données par les courbes (d) et (e) de la **figure 6**.

- a- Justifier que la courbe (d) correspond à $u_S(t)$.
- b- Déterminer la valeur de la fréquence $N_1$ et montrer qu'elle correspond à la fréquence de coupure $N_C$ du filtre (on prendra $\sqrt 2 \approx 1{,}4$).
- c- Calculer la valeur de la capacité C du condensateur. **On donne $R_1 = R_2 = 320\ \Omega$.**

> [Figure 6 : tension (V) en fonction de $t$ en ms — deux sinusoïdes déphasées ; courbe (e) : grande amplitude (~7 V) ; courbe (d) : amplitude ~5 V ; graduations 1 à 14 ms sur l'axe horizontal.]

## Exercice n°3 (3 points) — « Étude d'un document scientifique »

## Chauffage par induction

> Le principe du chauffage par induction repose sur des courants électriques induits au sein de la matière en vue de produire de la chaleur. Les composants de base d'un système de chauffage par induction sont : un générateur de courant alternatif, un inducteur et une pièce métallique (pièce à chauffer). Le générateur fait passer un courant alternatif à travers l'inducteur, ce qui génère un champ magnétique variable. Lorsque la pièce est placée dans l'inducteur, le champ magnétique donne naissance à des courants induits. Ces courants génèrent des quantités précises de chaleur localisée sans aucun contact physique entre l'inducteur et la pièce. La **figure 7** donne un exemple de système de chauffage par induction.
>
> **D'après : www.ambrell.com**

**Questions :**

**1-** Donner les constituants essentiels d'un système de chauffage par induction.

**2-** Préciser l'importance du générateur de courant alternatif dans la production d'un courant électrique au niveau de la pièce métallique.

**3-** En se basant sur la phrase soulignée, expliquer l'origine de l'énergie thermique.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « 2011_Principale_corrige »,
> « SCIENCES PHYSIQUES », section Sciences de l'Informatique, « session principale 2010-2011 »).
> Rédaction d'origine conservée, y compris les coquilles d'impression ; les commentaires de
> l'auteur du corrigé sont repris en notes.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1-** Il s'agit de la pile Daniell de symbole :
$Zn|Zn^{2+}(0{,}1mol.L^{-1}) || Cu^{2+}(0{,}1mol.L^{-1}) | Cu$

**2-** $Zn + Cu^{2+} \rightleftharpoons Zn^{2+} + Cu$

**3- a-** $Zn \longrightarrow Zn^{2+} + 2e^-$
$Cu^{2+} + 2e^- \longrightarrow Cu$

**b-** $Zn + Cu^{2+} \longrightarrow Zn^{2+} + Cu$
la demi-pile $Zn^{2+}/Zn$ est génératrice d'électrons, ainsi Cu est la borne positive de la pile et Zn la borne négative.

**4- a-** $n_{Cu} = m/M = 4.10^{-3}$ mol

**b-** $n_{0(Cu^{2+})} = CV = 5.10^{-3}$, $n_{(Cu^{2+})\ restant} = 10^{-3}$ mol, ce qui donne $[Cu^{2+}] = n_{(Cu)}/V = 2.10^{-2}$ mol.L⁻¹.

**5- a-**

> [Figure : dispositif d'affinage : lame de Cu à gauche, électrode de graphite à droite, générateur (borne $+$ à gauche, borne $-$ à droite), solution de sulfate de cuivre dans un bécher.]

**b-** L'affinage des métaux (purification).

**Commentaires :**

- La purification est la séparation de substances chimiques dans le but de neutraliser des substances.
- La double flèche est exigée pour l'écriture de l'équation chimique associée à cette pile

## Physique (15 points)

**Exercice n°1 (7 points)**

**A- 1-** $u_R(t) = Ri(t)$, $u_B(t) = L\frac{di(t)}{dt} + ri(t)$ .

**2-** [Figure : schéma du circuit RL : générateur $E$, interrupteur $K$, bobine $(L, r)$ (tension $u_B$) et conducteur ohmique $R$ (tension $u_R$), intensité $i$.]

La loi des mailles donne :

$u_B(t) + u_R(t) = E$, par la suite $L\frac{di}{dt} + (R+r)i = E$. Ce qui donne $\frac{di}{dt} + \frac{(R+r)}{L}i = \frac{E}{L}$.

Avec $\tau = \frac{L}{(R+r)}$ on a l'expression demandée.

**3-** On a : $i = \frac{E}{R+r}(1 - e^{\frac{-t}{\tau}})$ et $\frac{di}{dt} = \frac{E}{L}e^{\frac{-t}{\tau}}$. Ce qui permet de vérifier qu'on obtient bien : E/L.

**4- a-** En régime permanent on a : $i(t \rightarrow \infty) = I_0 = \frac{E}{R+r}$.

**b-** $u_B(t \rightarrow \infty) = U_{B_0} = rI_0$.

**B- 1-** À t = 0 le terme Ldi/dt est important par rapport à ri.

Cependant, en régime permanent la tension aux bornes de la bobine tend vers rI₀. Ainsi, la courbe (b) qui décroît pour tendre vers une valeur limite correspond à $u_B(t)$.

**2- a-** La courbe (a) donne $U_{R0} = RI_0 = 5$ V , par la suite on a : $I_0 = U_{R0} / R = 250$ mA.

**b-** $U_{B0} = 1$ V, par la suite $r = U_{B0} / I_0 = 4\,\Omega$.

**c-** La constante $\tau = 8$ ms, par la suite L = 0,192H.

**C- 1-** le circuit est le siège du phénomène de résonance d'intensité, car la tension u(t) et l'intensité i(t) sont en phase.

**2-** $U_m = (R + r) I_m$ et $U_{Rm} = R I_m$, ainsi la tension u(t) est caractérisée par l'amplitude la plus grande par rapport à $u_R(t)$, ce qui permet de dire que la courbe (a') correspond à u(t).

**3- a-** $N_0 = 80$ Hz,

**b-** $I = U/(R+r) = 147.5$ mA.

**c-** $T_0^2 = 4\pi^2LC$, ce qui donne : $C = \frac{T_0^2}{4\pi^2L} = 19{,}5\,\mu F$.

**Commentaires :**

Pour l'établissement de l'équation différentielle régissant l'évolution temporelle d'une grandeur électrique dans un circuit série, les éléments de réponse exigibles sont:

- Schéma du circuit série,
- Représentation du sens positif du courant,
- Représentation des tensions le long du circuit,
- Écriture de l'équation traduisant la loi des mailles ($u=u_R + u_B$)
- Déduction de l'équation différentielle.

La réponse d'un dipôle RL en courant est constituée de deux régimes : un régime transitoire au cours duquel l'intensité augmente en exponentielle à partir de la valeur zéro en tendant vers la valeur

**Exercice n°2 (5 points)**

**1-** Il renferme un composant actif (amplificateur opérationnel).

**2- a-** Pour les faibles fréquences on a T qui tend vers T₀, ainsi le filtre est passant. Pour les hautes fréquences on a T qui tend vers zéro, ainsi le filtre est non passant.

**b-** il s'agit d'un filtre passe-bas car il est passant pour les faibles fréquences et opaque pour les hautes fréquences.

**c-** À la fréquence de coupure on a : $T = \frac{T_0}{\sqrt2}$, par la suite on a : $N_C = \frac{1}{2\pi R_1 C}$.

**3- a-** $u_E(t)$ est caractérisée par une phase initiale nulle ce qui correspond à la courbe (e), par la suite la courbe (d) représente $u_S(t)$.

**b-** $N_1 = 100$ Hz, et pour cette fréquence on a aussi $U_{Sm}$ pratiquement égale à $\frac{U_{Em}}{\sqrt2}$, ce qui caractérise la fréquence de coupure.

**c-** On a $N_C = \frac{1}{2\pi R_1 C}$, par la suite $C = \frac{1}{2\pi N_C R_1} = 5\,\mu F$

**Exercice n°3 (3 points) : Etude d'un document scientifique**

**1-** Générateur, inducteur et la pièce à chauffer.

**2-** Production d'un champ magnétique variable.

**3-** C'est l'énergie qui résulte du passage d'un courant électrique dans un résistor, c'est l'effet joule.
