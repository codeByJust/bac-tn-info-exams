---
subject: Sciences physiques
section: Sciences de l'informatique
year: 2019
session: Principale
---

# Chimie (5 points)

Une bague en cuivre, préalablement décapée, est plongée dans un électrolyseur contenant un volume $V_0 = 100\ mL$ d'une solution aqueuse $(S_0)$ de nitrate d'argent $(Ag^+ + NO_3^-)$. La bague est reliée, par un fil conducteur, à l'une des bornes d'un générateur $(G)$ de tension, l'autre borne est reliée à une lame en graphite immergée dans la solution $(S_0)$ comme le montre la **figure-1**.

> [Figure-1 : électrolyseur — générateur (G) avec interrupteur K et ampèremètre ; bague en cuivre reliée à la borne gauche plongeant dans la solution $(S_0)$ de nitrate d'argent ; lame en graphite reliée à l'autre borne.]

À la fermeture de l'interrupteur $K$, une électrolyse débute. Le bilan de cette électrolyse se traduit par la réaction d'équation :

$$4\,Ag^+ + 6\,H_2O \longrightarrow 4\,Ag_{(sd)} + O_{2\,(g)} + 4\,H_3O^+$$

**1-** Dire, en le justifiant, si la réaction d'électrolyse est « spontanée » ou « imposée ».

**2-** En exploitant l'équation bilan de la réaction :

- a- préciser la nature (acide ou basique) du mélange contenu dans l'électrolyseur ;
- b- écrire l'équation de la transformation ayant lieu au niveau de chaque électrode. Indiquer, pour chacune d'elles, s'il s'agit d'une oxydation ou d'une réduction ;
- c- dire, en le justifiant, si la bague en cuivre constitue l'anode ou la cathode pour cette électrolyse.

**3-** Après une certaine durée, on arrête l'électrolyse. La bague est recouverte d'une fine couche d'argent de masse $m$. On dose la quantité de matière des ions hydronium $H_3O^+$, dans un volume $V = 10\ mL$ du mélange contenu dans l'électrolyseur, avec une solution aqueuse d'hydroxyde de sodium $(Na^+ + OH^-)$ de concentration molaire $C_B = 0{,}01\ mol\cdot L^{-1}$ et en présence de quelques gouttes d'un indicateur coloré (le bleu de bromothymol). Le volume de la solution d'hydroxyde de sodium ajouté pour atteindre l'équivalence acido-basique est $V_{\acute e q} = 12{,}4\ mL$.

- a- Compléter le schéma du dispositif de dosage de la **page 5/5** (annexe).
- b- Préciser le rôle joué par l'indicateur coloré lors du dosage.
- c- Écrire l'équation de la réaction du dosage.
- d- Calculer la quantité de matière $n_{H_3O^+}$ des ions hydronium $H_3O^+$ dans le volume $V$.

**4-** Montrer que la masse d'argent déposée sur la bague est $m = 134\ mg$.

**Donnée : $M_{Ag} = 108\ g\cdot mol^{-1}$.**

# Physique (15 points)

## Exercice n°1 (4,5 points)

Le circuit électrique de la **figure-2** est constitué d'un générateur idéal de tension, de force électromotrice $E$, d'un conducteur ohmique de résistance $R = 10\ \Omega$, d'un condensateur de capacité $C$ initialement déchargé, d'une lampe à incandescence et d'un commutateur $K$ à deux positions **(1)** et **(2)**.

> [Figure-2 : circuit — générateur idéal de tension de **fem** $E$ en haut ; résistor $R$ et condensateur $C$ en série au milieu, reliés au commutateur K à deux positions (1) et (2) ; lampe à incandescence (L) en bas.]

À l'instant de date $t = 0\,s$, on place le commutateur $K$ sur la position **(1)**. Un système d'acquisition permet de suivre l'évolution temporelle de la tension $u_R(t)$ aux bornes du conducteur ohmique. La courbe traduisant cette évolution est donnée par la **figure-3**.

> [Figure-3 : $u_R(V)$ en fonction de $t(ms)$ — exponentielle décroissante de 5 V vers 0 ; le domaine (A) s'étend de 0 à ~10 ms, le domaine (B) de ~10 ms à 15 ms où la tension est quasi nulle.]

**1-** Reproduire et compléter le tableau ci-dessous par ce qui convient de la liste {croit – décroit – demeure constante – Transitoire – Permanent} :

| | Domaine (A) | Domaine (B) |
|---|---|---|
| Évolution de $u_R(t)$ : | $u_R(t)$ ………… au cours du temps. | $u_R(t)$ ………… au cours du temps. |
| Évolution de la tension $u_C(t)$ aux bornes du condensateur : | $u_C(t)$ ………… au cours du temps. | $u_C(t)$ ………… au cours du temps. |
| Régime d'évolution : | ………………………… | ………………………… |

**2-**

- a- Montrer que l'équation différentielle régissant les variations de la tension $u_R(t)$ aux bornes du conducteur ohmique s'écrit sous la forme :

$$\frac{du_R(t)}{dt} + \frac{1}{\tau}\,u_R(t) = 0 \quad \text{avec } \tau = RC$$

- b- Vérifier que $u_R(t) = A\,e^{-\alpha t}$ est une solution de cette équation différentielle avec $A$ et $\alpha$ des constantes à exprimer en fonction de $E$ et $\tau$.

**3-**

- a- Déterminer, en exploitant la courbe de la **figure-3**, la valeur de **fem** $E$ du générateur et la constante de temps $\tau$.

  **Donnée : Le régime correspondant au domaine (B) est atteint au bout d'une durée $\Delta t = 5\tau$.**

- b- Déduire la valeur de la capacité $C$ du condensateur.

**4-** Le condensateur étant complètement chargé, on bascule le commutateur en position **(2)** ; la lampe s'allume avec un éclat vif.

- a- Dire, en le justifiant, si la tension $u_c(t)$ augmente ou diminue au cours du temps.
- b- Décrire l'évolution de l'intensité de l'éclat de la lampe.

## Exercice n°2 (7,5 points)

Afin d'assurer la transmission, à grande distance, d'un signal sonore audible, on réalise le montage de la **figure-4**.

> [Figure-4 : chaîne de modulation — haut-parleur (HP) émettant vers le microphone (M) ; la tension $u(t)$ sort de M et entre dans le système électronique (D) qui superpose une tension constante $U_0$ ; la sortie $E_1$ porte $u_{E_1}(t)$ ; un générateur délivre la tension porteuse $u_P(t)$ à l'entrée $E_2$ du multiplicateur $(X)$ ; la sortie S porte la tension $u_S(t)$.]

Le haut-parleur (HP) émet un signal sonore sinusoïdal basse-fréquence. Le microphone (M) convertit le signal sonore en un signal électrique sinusoïdal $u(t)$ de même fréquence $N$. Le système électronique (D) permet de superposer à $u(t)$ une tension constante positive $U_0$. La somme des tensions $U_0$ et $u(t)$ est appliquée à l'entrée $E_1$ d'un multiplicateur convenablement polarisé. À l'entrée $E_2$, on applique une tension électrique $u_P(t)$ de fréquence $N_P$. À la sortie $S$, on obtient une tension électrique $u_S(t)$ telle que :

$$u_S(t) = k\,[U_0 + u(t)]\,u_P(t) \quad \text{avec } k \text{ une constante qui dépend du multiplicateur}$$

**1-** Les tensions $u(t)$ et $u_P(t)$ ont pour expressions $u(t) = U_m\cos(2\pi Nt)$ et $u_P(t) = U_{Pm}\cos(2\pi N_P t)$ avec $U_m$ et $U_{Pm}$ les amplitudes des deux signaux.

- a- Montrer que la tension de sortie s'écrit sous la forme : $u_S(t) = U_{Sm}(t)\cos(2\pi N_P t)$ avec $U_{Sm}(t) = kU_0U_{Pm}\,[1 + m\cos(2\pi Nt)]$ l'amplitude de $u_S(t)$ et $m$ le taux de modulation.
- b- Dire, en le justifiant, si la tension de sortie est modulée en amplitude ou en fréquence.
- c- Exprimer les valeurs maximale $(U_{Sm})_{max}$ et minimale $(U_{Sm})_{min}$ de l'amplitude de la tension de sortie en fonction de $k$, $U_0$, $U_{Pm}$ et $m$.
- d- En déduire que le taux de modulation peut se mettre sous la forme :

$$m = \frac{(U_{Sm})_{max} - (U_{Sm})_{min}}{(U_{Sm})_{max} + (U_{Sm})_{min}}$$

**2-** En visualisant la tension de sortie $u_S(t)$ à l'aide d'un oscilloscope numérique, on obtient l'oscillogramme de la **figure-5**.

> [Figure-5 : onde modulée en amplitude — sensibilité verticale 2 V/div, sensibilité horizontale 0,5 ms/div ; l'enveloppe oscille lentement entre deux valeurs.]

- a- Déterminer, graphiquement, les valeurs de $N$, $N_P$, $(U_{Sm})_{max}$ et $(U_{Sm})_{min}$.
- b- Calculer la valeur du taux de modulation $m$ et préciser s'il s'agit d'une bonne ou d'une mauvaise modulation.
- c- Calculer les valeurs de $U_0$ et $U_{Pm}$ sachant que $U_m = 2\ V$ et $k = 0{,}25\ V^{-1}$.

**3-** La tension de sortie peut s'écrire sous la forme d'une somme de trois fonctions sinusoïdales de fréquences $N_1 = (N_P - N)$, $N_2 = N_P$ et $N_3 = (N_P + N)$ ; telle que :

$$u_S(t) = \frac{1}{2}\,m\,A\cos(2\pi N_1 t) + A\cos(2\pi N_P t) + \frac{1}{2}\,m\,A\cos(2\pi N_3 t) \quad \text{avec } A = k\,U_0\,U_{Pm}$$

Afin de retrouver les valeurs de $N_P$, $N$, $U_0$ et $U_{Pm}$, on réalise l'analyse en fréquences du signal de sortie $u_S(t)$. On obtient le diagramme de la **figure-6**.

> [Figure-6 : spectre en fréquences — Tension(V) en fonction de Fréquence (kHz) de 15 à 17 ; raies à ~15,5 kHz (1 V), 16 kHz (4 V) et 16,5 kHz (1 V).]

- a- Déterminer, graphiquement, les valeurs de $N_P$, $N$ et $A$.
- b- Retrouver les valeurs de $m$, $U_0$ et $U_{Pm}$.

## Exercice n°3 (3 points) — Étude d'un document scientifique

## Condensateur de filtrage des lignes téléphoniques

> Un filtre est un circuit dont le signal de sortie dépend de la fréquence du signal d'entrée. Il permet de privilégier certaines fréquences d'un signal. Le filtrage est une forme de traitement de signaux obtenu en envoyant le signal à travers un ensemble de circuits électroniques qui modifient son spectre de fréquences et/ou sa phase. Il peut s'agir soit :
>
> - d'atténuer des signaux parasites indésirables ;
> - d'isoler dans un signal complexe la ou les bandes de fréquences utiles.
>
> Lors d'un appel téléphonique, l'utilisateur crée, par l'intermédiaire du microphone, un signal électrique de fréquence comprise entre 300 et 4000 Hz (fréquences sonores audibles). Une ligne téléphonique transporte ces signaux mais, à cause de parasitages (ondes électromagnétiques …), on retrouve également sur la ligne des signaux supplémentaires de hautes fréquences. Or, pour l'autre utilisateur (en réception), seuls les signaux de fréquences audibles sont nécessaires. Les signaux parasites peuvent éventuellement dégrader la qualité de la communication. L'opérateur téléphonique a donc à l'époque ajouté un filtre que l'on nomme passe-bas afin d'éliminer les signaux parasites. En pratique, cela est réalisé par un condensateur placé dans les prises téléphoniques.
>
> **Reproduit et adapté à partir de : http://www4.ac-nancy-metz.fr/cpge-pmf-epinal/Cours_TD_SII/Elec/cours_filtrage.pdf**

**Questions :**

**1-** Relever du texte deux fonctions que peut assurer un filtre électrique.

**2-** Préciser, en se référant au texte, les origines des signaux électriques que peut transporter une ligne téléphonique.

**3-**

- a- Choisir parmi les termes ci-dessous, celui qui décrit le filtre utilisé pour éliminer les signaux parasitaires dans les lignes téléphoniques.

  **Liste des termes : « passe-bas » ; « passe-bande » et « passe-haut ».**

- b- Donner le schéma électrique de ce filtre et indiquer le branchement d'un oscilloscope bi-courbe permettant de visualiser le signal d'entrée sur la voie $Y_1$ et le signal de sortie sur la voie $Y_2$.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Corrigé Épreuve sciences
> physiques : Sciences de l'informatique 2019 »). Coquilles d'impression conservées.
> Les figures et schémas sont décrits en `> [Figure-N : ...]`.

## Chimie (5pts.)

**1-** La réaction est imposée par le générateur, Il s'agit d'une réaction forcée.

**2-a-** La réaction produit des ions hydronium ($H_3O^+$) d'où on peut conclure que le mélange dans l'électrolyseur a un caractère acide.

**2-b-**

Au niveau de la bague en cuivre, il y a un gain d'électron, c'est une réduction. La demi équation électronique s'écrit : $Ag^+ + e^- \rightarrow Ag_{(sd)}$.

Au niveau de la lame de graphite, il se produit une perte d'électrons, il s'agit d'une oxydation.
La demi équation électronique s'écrit : $6H_2O \rightarrow O_{2(g)} + 4H_3O^+ + 4e^-$.

**2-c-** La bague est le siège d'une réduction, elle constitue la cathode.

**3-a-** Le dispositif annoté du dosage acidobasique est le suivant :

> [Figure : dispositif de dosage. Une burette graduée contenant la solution de $(Na^+ + OH^-)$ surplombe un erlenmeyer posé sur un support ; l'erlenmeyer contient 10 mL du mélange à doser ; étiquettes « Burette graduée », « Solution de $(Na^+ + OH^-)$ », « Erlenmeyer », « 10 mL du mélange ».]

**3-b-** Le B.B.T. est un indicateur coloré, il nous permet de repérer le point d'équivalence acidobasique. À l'équivalence il vire au vert.

**3-c-** L'équation bilan de la réaction de dosage s'écrit : $H_3O^+ + OH^- \rightarrow 2H_2O$ ; il s'agit d'une réaction totale.

**3-d-** À l'équivalence acidobasique, les réactifs mis en présence sont dans les proportions stœchiométriques. On écrit alors : $n_{ac} = n_{be} = C_b.V_{be} = 0{,}01\times 12{,}4.10^{-3} = 12{,}4.10^{-5}\text{mol}$.

**4-** La masse d'argent déposée est donnée par la relation suivante :

$m_{Ag} = (n_{Ag})_{VO}.M_{Ag}$ avec $(n_{Ag})_{VO} = (H_3O^+)_{VO} = 10(nH_3O^+)_V$

D'où : $m_{Ag} = 10.12{,}4.10^{-5}.108 = 0{,}134g = 134mg$.

## Physique (15 points)

**Exercice 1 (4,5pts.)**

**1-** Tableau à remplir avec les termes adéquats.

| | Domaine (A) | Domaine (B) |
|---|---|---|
| Evolution de $u_R(t)$ : | $u_R(t)$ **décroît** au cours du temps. | $u_R(t)$ **demeure constante** au cours du temps. |
| Evolution de la tension $u_C(t)$ aux bornes du condensateur : | $u_C(t)$ **croît** au cours du temps. | $u_C(t)$ **demeure constante** au cours du temps. |
| Régime d'évolution : | **Transitoire** | **Permanent** |

**2- a-** Après avoir représenté le circuit avec les flèches tension et orienté, on applique la loi des mailles. On écrit :

$u_C(t)+u_R(t)-E = 0 \rightarrow \dfrac{du_C(t)}{dt}+\dfrac{du_R(t)}{dt} = 0 \rightarrow \dfrac{u_R(t)}{RC}+\dfrac{du_R(t)}{dt} = 0$

On a $\tau = RC$ d'où on obtient :

$\dfrac{du_R(t)}{dt}+\dfrac{u_R(t)}{\tau} = 0$

**2-b-** On remplace dans l'équation différentielle $u_R(t)$ par $Ae^{-\alpha t}$, on obtient :

$\dfrac{du_R(t)}{dt} = -A\alpha e^{-\alpha t} \rightarrow -A\alpha e^{-\alpha t}+\dfrac{A}{\tau}e^{-\alpha t} = 0 \rightarrow \alpha = \dfrac{1}{\tau} = \dfrac{1}{RC}$

A $t = 0\ s$ ; $u_C = 0$ et $u_R = E \rightarrow A = E$.

**3-a-** Graphiquement on a : $E = u_R(0) = 5V$ et $\tau = 2ms = 2.10^{-3}s$.

**3-b-**

$C = \dfrac{\tau}{R} = \dfrac{2.10^{-3}}{10} = 200\ \mu F$

**4-a-** La tension $u_C(t)$ aux bornes du condensateur décroît au cours du temps car le condensateur se décharge à travers la lampe et le résistor R.

**4-b-** L'éclat de la lampe diminue progressivement au cours du temps.

**Exercice 2 (7,5pts.)**

**1-a-** on a :

$u_S(t) = k[U_0+U_m\cos(2\pi Nt)].U_{Pm}\cos(2\pi N_p t) = k\ U_0.U_{Pm}\left[1+\dfrac{U_m}{U_0}\cos(2\pi Nt)\right].\cos(2\pi N_p t)$

$= k\ U_0.U_{Pm}\left[1+m\cos(2\pi Nt)\right].\cos(2\pi N_p t)$

**1-b-** D'après l'oscillogramme, l'amplitude de $u_S(t)$ varie au cours du temps, il s'agit d'une modulation d'amplitude.

**1-c-** $(U_{Sm})$ est maximale quand $\cos(2\pi Nt)$ est égale à 1, d'où :

$(U_{Sm})_{max} = kU_0U_{Pm}(1+m)$

$(U_{Sm})$ est minimale quand $\cos(2\pi Nt)$ est égale à -1, d'où :

$(U_{Sm})_{min} = kU_0U_{Pm}(1-m)$

**1-d-** on a :

$\left.\begin{array}{l}(U_{Sm})_{max}+(U_{Sm})_{min} = 2kU_0U_{Pm}\quad (1)\\(U_{Sm})_{max}-(U_{Sm})_{min} = 2mkU_0U_{Pm}\quad (2)\end{array}\right\}$ ; $\dfrac{(2)}{(1)} \Rightarrow m = \dfrac{(U_{Sm})_{max}-(U_{Sm})_{min}}{(U_{Sm})_{max}+(U_{Sm})_{min}}$

**2- a-** Graphiquement on a :

$T = 2{,}5.10^{-3}s$ on en déduit $N = 1/T = 400Hz$.

$T_p = T/40$ d'où $N_p = 16kHz$.

$(U_{Sm})_{max} = 6V$ et $(U_{Sm})_{min} = 2V$.

**2-b- Calculons m :**

$m = \dfrac{6-2}{6+2} = 0{,}5$ \quad ; $m < 1 \rightarrow$ Il s'agit d'une bonne modulation.

**2-c- on a :**

$U_0 = \dfrac{U_m}{m} = 4V$ \quad ; \quad $U_{Pm} = \dfrac{(U_{Sm})_{max}}{kU_0(1+m)} = 4V$

**3-a- on a :**

$N_p = N_2 = 16\ kHz$

$N_1 = (N_p-N) = 15{,}6\ kHz \rightarrow N = 0{,}4\ kHz = 400\ Hz$

$A = 4V$

**3-b-**

$\dfrac{1}{2}mA = 1V \rightarrow m = 0{,}5$

$U_0 = \dfrac{U_m}{m} = 4V$

$U_{Pm} = \dfrac{A}{kU_0} = \dfrac{4}{0{,}25\times 4} = 4V$

**Exercice 3 (3pts.)**

**1-** Un filtre électrique peut atténuer les signaux parasites et isoler des bandes de fréquences.

**2-** Les signaux électriques que peut transporter une ligne téléphonique sont dus aux ondes sonores et aux ondes électromagnétiques.

**3-a-** Le filtre utilisé pour éliminer les signaux parasites doit être un filtre passe-bas.

**3-b-** Le branchement à l'oscilloscope :

> [Figure : circuit RC série avec $u_E(t)$ appliquée à l'ensemble, la résistance $R$ puis le condensateur $C$ ; la voie $Y_1$ est branchée aux bornes de l'ensemble, la voie $Y_2$ aux bornes de $C$ ($u_S(t)$) ; masse $M$ commune.]
