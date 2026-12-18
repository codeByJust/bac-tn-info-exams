---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2021
session: Principale
---

# Chimie (5 points)

On dispose d'une solution aqueuse $(S_0)$ de chlorure de calcium $(CaCl_2)$ de concentration molaire $C_0$ inconnue.

À partir de la solution $(S_0)$ on prélève un volume $V_0 = 10\ mL$ qu'on dilue par ajout d'eau distillée afin d'obtenir une nouvelle solution $(S_1)$ de concentration molaire $C_1$ et de volume $V_1 = 200\ mL$.

Un générateur de basses fréquences (GBF) impose une tension alternative sinusoïdale à une cellule conductimétrique constituée de deux électrodes planes et identiques en platine maintenues parallèles à une distance fixe et qui plongent dans la solution $(S_1)$ comme l'indique la **figure-1**.

> [Figure-1 : cellule conductimétrique — GBF, ampèremètre (A), voltmètre (V) branché aux bornes de deux électrodes planes parallèles plongeant dans la solution $(S_1)$.]

Le voltmètre et l'ampèremètre indiquent respectivement une tension efficace $U_1 = 4\ V$ et une intensité efficace $I_1 = 12\ mA$.

**1-** Les portions de la solution électrolytique considérée se comportent comme des conducteurs ohmiques qui obéissent à la loi d'Ohm $U = R\cdot I$.

- a- Définir la conductance $G$ d'une portion de solution électrolytique.
- b- Préciser les facteurs ayant une influence sur la valeur de la conductance d'une portion de solution électrolytique.
- c- Déterminer l'expression de la conductance $G$ en fonction de $U$ et $I$.
- d- Calculer la valeur de la conductance $G_1$ de la solution $(S_1)$.

**2-** On mesure dans les mêmes conditions expérimentales, la conductance $G$ pour différentes valeurs de la concentration molaire $C$ d'une solution aqueuse de chlorure de calcium.

Les résultats des mesures ont permis de tracer la courbe de la **figure-2** traduisant les variations de la conductance $G$ en fonction de la concentration molaire $C$.

> [Figure-2 : $G(10^{-3}S)$ en fonction de $C(10^{-3}\,mol\cdot L^{-1})$ — droite passant par l'origine de pente 0,6 ; graduations 1,5 / 3 / 4,5 / 6 en ordonnée et 2,5 / 5 / 7,5 / 10 en abscisse.]

- a- Nommer la courbe $G = f(C)$.
- b- Déterminer graphiquement la concentration molaire $C_1$ de la solution $(S_1)$.
- c- Donner l'expression de la concentration $C_0$ en fonction de $C_1$, $V_1$ et $V_0$ puis vérifier que sa valeur est $0{,}1\ mol\cdot L^{-1}$.

**3-** Pour un volume $V = 100\ mL$ de la solution $(S_0)$, calculer la quantité de matière $n$ de chlorure de calcium $(CaCl_2)$ dissout et sa masse $m$.

**On donne la masse molaire moléculaire du chlorure de calcium $(CaCl_2)$ $M = 111\ g\cdot mol^{-1}$.**

# Physique (15 points)

## Exercice 1 : (7 points)

Le circuit de la **figure-3** est constitué d'un générateur idéal de tension, de force électromotrice $E$ et de résistance interne supposée nulle, d'un conducteur ohmique de résistance $R$, d'une bobine d'inductance $L = 0{,}2\ H$ et de résistance $r$, d'un interrupteur $K$ et d'un ampèremètre de résistance négligeable.

> [Figure-3 : circuit série — générateur idéal de tension de **fem** $E$, interrupteur $K$, résistor $R$, bobine $(L, r)$ et ampèremètre (A).]

À un instant choisi comme origine des dates, on ferme l'interrupteur $K$.

**1-**

- a- Montrer que la tension $u_R$ aux bornes du conducteur ohmique vérifie l'équation différentielle suivante :

$$L\frac{du_R}{dt} + (R + r)\,u_R = RE$$

- b- La solution de l'équation différentielle précédente est de la forme : $u_R(t) = RI_p\left(1 - e^{-\frac{t}{\tau}}\right)$.

  - b₁- Vérifier que $\tau = \dfrac{L}{R+r}$ et que $I_p = \dfrac{E}{R+r}$.
  - b₂- Nommer $\tau$ et donner son unité.

**2-** En utilisant un oscilloscope à mémoire convenablement branché au circuit précédent, on visualise simultanément l'évolution, au cours du temps, de la tension $u_R(t)$ aux bornes du conducteur ohmique sur la **voie A** et de la tension $u_B(t)$ aux bornes de la bobine, et ce en appuyant sur le bouton **INV** de la **voie B**. On obtient les courbes $(C_1)$ et $(C_2)$ de la **figure-4**.

> [Figure-4 : Tension(V) en fonction de $t(ms)$ — courbe $(C_1)$ croissante de 0 vers l'asymptote $8\ V$ ; courbe $(C_2)$ décroissante de $10\ V$ vers l'asymptote $2\ V$ ; les deux courbes se coupent vers $t \approx 5\ ms$ ; tangente en pointillés à $(C_1)$ à $t = 0$.]

- a- Compléter le schéma de **la figure-5 dans la page annexe, à remettre avec la copie**, en précisant les branchements de l'oscilloscope permettant de visualiser les tensions $u_R(t)$ sur la **voie A** et $u_B(t)$ sur la **voie B**.
- b- Montrer que la courbe $(C_1)$ correspond à $u_R(t)$.
- c- Préciser le phénomène responsable du retard de l'établissement du courant dans le circuit.

**3-** En exploitant les courbes de la **figure-4**, déterminer :

- a- la valeur de $E$ ;
- b- la valeur de $\tau$ ;
- c- la valeur de la tension $u_R$ à l'instant de date $t = \tau$.

**4-** On désigne par $t_1$ la date de l'instant où les tensions $u_R(t)$ et $u_B(t)$ prennent la même valeur.

- a- a₁- Déterminer $t_1$ et la comparer à $\tau$.

  a₂- Sachant que la tension $u_B(t)$ admet pour expression $u_B(t) = \left(r + Re^{-\frac{t}{\tau}}\right)I_p$, montrer que :

  $$r = \left(1 - \frac{2}{e}\right)R$$

- b- Déterminer alors les valeurs de $R$ et $r$.
- c- En déduire la valeur affichée par l'ampèremètre en régime permanent.

## Exercice 2 : (5,5 points)

On considère le circuit représenté sur la **figure-6** qui comporte :

- un générateur de basses fréquences (GBF) délivrant une tension sinusoïdale $u_E(t) = U_{Em}\sin 2\pi Nt$ de fréquence $N$ variable et d'amplitude $U_{Em} = 4\ V$ maintenue constante ;
- un conducteur ohmique de résistance $R$ ;
- un condensateur de capacité $C = 0{,}5\ \mu F$.

On désigne par $u_S(t)$ la tension de sortie du filtre : $u_S(t) = U_{Sm}\sin(2\pi Nt + \varphi_S)$.

> [Figure-6 : circuit série — GBF délivrant $u_E$, résistor $R$ et condensateur $C$ ; la tension de sortie $u_s(t)$ est prise aux bornes de $C$.]

**1-**

- a- Définir un filtre électrique.
- b- Vérifier en le justifiant que le circuit de la **figure-6** constitue un filtre et préciser s'il s'agit d'un filtre passif ou actif.

**2-** Établir l'équation différentielle régissant les variations de la tension $u_S(t)$.

**3-** La transmittance $T$ de ce filtre s'écrit : $T = \dfrac{1}{\sqrt{1 + (2\pi NRC)^2}}$.

- a- Préciser le comportement de ce filtre pour les faibles et pour les hautes fréquences.
- b- En déduire sa nature (passe-haut ou passe-bas).

**4-**

- a- Donner l'expression du gain $G$ du filtre en fonction de la transmittance $T$. Et puis en fonction de $N$, $R$ et $C$.
- b- Rappeler la condition que doit satisfaire $G$ pour que le filtre soit passant.
- c- En déduire que la fréquence de coupure de ce filtre s'écrit : $N_c = \dfrac{1}{2\pi RC}$.

**5-** Une étude expérimentale a permis de tracer la courbe d'évolution du gain $G$ en fonction de la fréquence $N$ donnée par la **figure-7 de la page annexe**.

> [Figure-7 (annexe) : $G(dB)$ en fonction de $N(Hz)$ (échelle logarithmique de 50 à ~5000) — courbe décroissante plate à 0 dB jusqu'à ~100 Hz, $-3\ dB$ vers ~500 Hz puis chutant vers $-10\ dB$ vers ~5000 Hz (passe-bas).]

- a- Déterminer graphiquement la valeur de la fréquence de coupure $N_c$.
- b- En déduire la valeur de la résistance $R$.
- c- Déterminer la valeur maximale $U_{Sm}$ de $u_S(t)$ pour la fréquence $N = 500\ Hz$.

**6-** On considère deux signaux $(S_1)$ et $(S_2)$ de fréquences respectives $N_1 = 900\ Hz$ et $N_2 = 2000\ Hz$.

- a- Préciser, en le justifiant, parmi $(S_1)$ et $(S_2)$ le signal qui peut être transmis par le filtre.
- b- On permute les dipôles résistor et condensateur dans le circuit de la **figure-6** précédente.

  - Préciser la nature du filtre ainsi obtenu.
  - Tracer sur **la figure-7 de la page annexe** l'**allure** de la courbe de réponse $G = f(N)$ de ce filtre.

## Exercice 3 : (2,5 points) « Étude d'un document scientifique » — Qu'est-ce qu'une onde ?

> Le vent, en passant sur un champ très vaste de céréales, fait naître une onde qui se propage à travers tout le champ. Il y a deux mouvements tout à fait différents impliqués, celui de l'onde qui se propage à travers tout le champ et celui des plantes séparées qui subissent seulement des petites oscillations dans la direction de propagation de l'onde.
>
> Nous avons tous vu des ondes qui se répandent en cercles de plus en plus larges quand on jette une pierre dans un lac. Le mouvement de l'onde est très différent de celui des particules d'eau. Les particules se relèvent et s'abaissent. Un bouchon de liège flottant sur l'eau le montre clairement, car il se relève et s'abaisse à l'imitation du mouvement réel de l'eau, au lieu d'être emporté par l'onde.
>
> **L'évolution des idées en physique : Albert Einstein et Léopold Infeld © Flammarion**

**Questions :**

**1-** L'onde créée par le vent dans un champ de blé est dite progressive.

- a- Expliquer pourquoi cette onde est progressive.
- b- Préciser le milieu de propagation de cette onde.

**2-** Dire, en le justifiant, si l'onde est transversale ou longitudinale lorsqu'elle se propage :

- dans un champ de blé ;
- à la surface de l'eau.

**3-** Indiquer si la propagation d'une onde mécanique s'effectue sans ou avec transport de matière. Citer un passage du texte qui le montre.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Corrigé »,
> Matière : Sciences physiques, Section : Sciences de l'informatique, Session principale 2021).
> En gras : les mots soulignés dans le corrigé original. Coquilles d'impression conservées.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5 points)

**1. a.** La conductance d'une portion de solution électrolytique est **une grandeur qui traduit la capacité de cette portion entre deux plaques à laisser passer le courant.** Elle se note **G** et s'exprime en **siemens (S)**. Elle est égale à l'inverse de sa résistance.

**b.** Ces facteurs sont :

- la nature de l'électrolyte
- sa concentration
- les dimensions de la portion de la solution électrolytique **ou la constante de la cellule conductimétrique.**

**c.** Loi d'Ohm pour un conducteur Ohmique :

$U = R.I \iff I = (1/R).U = G.U$

$G = 1/R = I/U$

**d.** $G_1 = I_1/U_1 = 12.10^{-3}/4 = 3\ mS$

**2. a.** Courbe d'étalonnage de la cellule

**b.** D'après la courbe d'étalonnage si $G_1 = 3\ mS$ alors $C_1 = 5.10^{-3}\text{mol.L}^{-1}$.

**c.** La solution $(S_1)$ est obtenue par dilution (ajout d'un volume d'eau) d'un volume $V_0$, or la dilution conserve le nombre de moles de $(CaCl_2)$ donc : $n_0(CaCl_2) = n_1(CaCl_2)$

$C_0.V_0 = C_1.V_1$ donc $C_0 = (C_1.V_1)/V_0$

$C_0 = (5.10^{-3}\times 200)/10 = 0{,}1\ \text{mol.L}^{-1}$.

**3.** $C_0 = n/V_0 \iff n = C_0.V = 0{,}1\times 0{,}1 = 10^{-2}\text{mol}$.

**n = m / M** $\iff$ $m = n\times M = 10^{-2}\times 111 = 1{,}11g$

## Physique (15 points)

**Exercice 1**

**1.** Appliquons la loi des mailles :

$u_B(t)+u_R-E = 0 \Rightarrow$

$L\dfrac{di}{dt}+ri+Ri-E = 0$

$L\dfrac{di}{dt}+(R+r)i-E = 0$

Or $i = \dfrac{u_R}{R}$ donc $\dfrac{di}{dt} = \dfrac{1}{R}.\dfrac{du_R}{dt}$

$L\dfrac{du_R}{dt}+(R+r)u_R = R.E$

> [Figure : circuit série fermé comportant un générateur de f.é.m. $E$ (flèche orientée vers la droite), un interrupteur $K$, une bobine avec la flèche $u_B(t)$ orientée vers le haut et un conducteur ohmique avec la flèche $u_R(t)$ orientée vers le haut ; un ampèremètre en bas du circuit ; le courant $i$ circule dans le sens horaire.]

**b₁.** $u_R = R.I_p(1-e^{-\frac{t}{\tau}}) \rightarrow \dfrac{du_R}{dt} = \dfrac{R I_p}{\tau}e^{-\frac{t}{\tau}}$

D'après l'équation différentielle : $\dfrac{L.R.I_p}{\tau}e^{-\frac{t}{\tau}}+(R+r)RI_p(1-e^{-\frac{t}{\tau}}) = R.E$

$I_p e^{-\frac{t}{\tau}}\left[\dfrac{L}{\tau}-(R+r)\right]+(R+r)I_p = E$

**Cette équation n'admet une solution que si :**

$\begin{cases}\dfrac{L}{\tau}-(R+r) = 0 & \boxed{\tau = \dfrac{L}{R+r}}\\[2mm] (R+r)I_p = E & \boxed{I_p = \dfrac{E}{R+r}}\end{cases}$

**b₂.** $\tau$ : c'est la constante de temps et s'exprime en secondes (s)

**2. a.**

> [Figure-5 : montage expérimental : générateur $E$, interrupteur $K$, conducteur ohmique $R$ et bobine $(L,r)$ en série avec un ampèremètre $A$ ; un oscilloscope (écran quadrillé avec réglages Vole A / Vole B) est branché en parallèle sur l'ensemble $R$ + bobine.]

**b.** À t = 0, on a $u_R(t) = 0$ donc $(C_1)$ correspond à $u_R(t)$.

**c.** Le phénomène responsable du retard de l'établissement du courant dans le circuit est le phénomène d'auto-induction.

**3.**

**a.** $\forall\, t$ on a $u_B(t)+u_R(t) = E \Rightarrow u_B(0)+u_R(0) = E$

**Comme** $u_R(0) = 0$ **donc** $u_B(0) = E \Rightarrow \boxed{E = 10V}$

**b.** L'abscisse de l'intersection de la tangente à $(C_1)$ pour $t = 0$ avec l'asymptote horizontale $u_R = U_{Rmax}$ donne $\boxed{\tau = 4ms}$

**c.** D'après la courbe, pour $t = \tau$ on a : $\boxed{u_R(t = \tau) = 5V}$

**4.**

**a.**

**a₁.** Lorsque $u_R(t) = u_B(t)$, on a $u_R(t) = 5\ V$ ; alors $t_1 = 4\ ms$ donc on a $t_1 = \tau$

**a₂.** $u_B(t) = (r+Re^{-\frac{t}{\tau}})I_p$ ; or pour $t = \tau$, on a $u_B = \dfrac{E}{2}$

Et en régime permanent l'équation différentielle devient :

$(R+r)I_p = E \Rightarrow I_p = \dfrac{E}{R+r}$

Donc $\dfrac{E}{2} = (r+Re^{-1})I_p \Rightarrow \dfrac{E}{2} = \left(r+\dfrac{R}{e}\right)\dfrac{E}{R+r}$

$(R+r) = 2\left(r+\dfrac{R}{e}\right) \Rightarrow R+r = 2r+\dfrac{2R}{e} \Rightarrow r = R-\dfrac{2R}{e}$

D'où : $r = (1-\dfrac{2}{e})R$

**b.** On a montré précédemment que : $\boxed{\tau = \dfrac{L}{R+r}}$ donc : $R+r = L/\tau \Rightarrow r = L/\tau - R$

$\ast\ r = (1-\dfrac{2}{e})R \Rightarrow \dfrac{L}{\tau}-R = (1-\dfrac{2}{e})R \Rightarrow R(1-\dfrac{2}{e}+1) = \dfrac{L}{\tau}$

$R(2-\dfrac{2}{e}) = \dfrac{L}{\tau}$

$2.R\left(\dfrac{e-1}{e}\right) = \dfrac{L}{\tau}$

$\Rightarrow R = \dfrac{L}{\tau}\dfrac{e}{2(e-1)}$

**A.N** $\boxed{R = 39{,}55\Omega}$

$\ast\ r = \dfrac{L}{\tau}-R$ \quad **A.N** $\boxed{r = 10.45\Omega}$

**c.** En régime permanent l'ampèremètre indique $I_p = \dfrac{E}{R+r} = 0{,}20A$

**Exercice 2**

**1.**

**a.** Un filtre électrique est quadripôle qui ne laisse passer que des signaux de fréquences dans un domaine donné (**bien déterminé**).

**b.** $u_S(t)$ est de même nature que $u_E(t)$ (sinusoïdale).
C'est un filtre passif puisqu'il ne contient pas de dipôle actif (**ou constitué uniquement de dipôles passifs**).

**2.** Appliquons la loi des mailles :

$u_S+u_R-u_E = 0$

$u_S+Ri = u_E$

or : $i = \dfrac{dq}{dt} = C\dfrac{du_C}{dt} = C\dfrac{du_S}{dt}$

alors : $u_S+RC\dfrac{du_S}{dt} = u_E$

> [Figure : quadripôle RC série : un GBF délivre $u_E$, la résistance $R$ (flèche $u_R$ orientée vers la gauche) est en série avec un condensateur $C$, la tension $u_S(t)$ est prise aux bornes de $C$.]

**3. a.** $T = \dfrac{1}{\sqrt{1+(2\pi NRC)^2}}$

- Si $N\rightarrow 0$ alors $T\rightarrow 1$
- Si $N\rightarrow \infty$ alors $T\rightarrow 0$

**b.** Il s'agit d'un filtre passe bas.

**4. a.** $G = 20\log T = 20\log\left(\dfrac{1}{\sqrt{1+(2\pi NRC)^2}}\right) = -10\log(1+(2\pi NRC)^2)$.

**b.** Le filtre est passant si : $G \geq G_0-3dB$

**c.** Le filtre est passant si : $G \geq G_0-3dB$ ; or $G_0 = 0$ donc le filtre est passant pour $G \geq -3Db$, donc : $-10\log(1+(2\pi NRC)^2) \geq -3$, d'où : $\log(1+(2\pi NRC)^2) \leq 0.3$

$1+(2\pi NRC)^2 \leq (10^{0.3} = 1{,}99 \simeq 2)$

Pour $N = N_c$ : $(2\pi N_c RC)^2 = 1$

$2\pi N_c RC = 1 \Rightarrow N_c = \dfrac{1}{2\pi RC}$

**5.**

**a.** D'après la courbe pour $G = -3\ dB$, on a : $N_c = 1000\ Hz$ (**méthode de la tangente ou avec gain**).

**b.** $N_c = \dfrac{1}{2\pi RC}$ donc $R = \dfrac{1}{2\pi N_c C}$ \quad **A.N** $R = 318{,}31\Omega$

**c.** Pour $N = 500\ Hz$ on a $G = -1$ or $T = 10^{\frac{G}{20}} = \dfrac{U_{Sm}}{U_{Em}}$ donc $U_{Sm} = 10^{\frac{G}{20}}U_{Em} \approx 3{,}56V$

**6.**

**a.** Puisque le filtre est passe bas, alors seuls les signaux dont la fréquence est inférieure ou égale à $N_c$ seront transmis. Donc seul $(S_1)$ est transmis.

**b.** Le filtre est passe haut

> [Figure : graphe $G(dB)$ en fonction de $N(Hz)$ sur papier semi-log (échelle de 50 à 10000 Hz, de 0 à -6 dB) : une courbe décroissante (passe bas) et une courbe croissante (passe haut) se croisant à $-3\ dB$ pour $N_c = 1000\ Hz$, marqué en pointillés.]

**Exercice 3**

**1. a.** L'onde est progressive car elle se propage dans un milieu vaste (**ou ouvert**).

**b.** C'est le champ de blé.

**2.**

- Dans le champ de blé, l'onde est longitudinale car sa direction de propagation est confondue avec celle de déplacement des épis.
- À la surface de l'eau, l'onde est transversale car sa direction de propagation est perpendiculaire à celle de déplacement des particules de l'eau.

**3.** La propagation d'une onde s'effectue sans transport de matière.

« Les particules se relèvent et s'abaissent. Un bouchon de liège flottant sur l'eau le montre clairement, car il se relève et s'abaisse à limitation du mouvement réel de l'eau, au lieu d'être emporté par l'onde. »
