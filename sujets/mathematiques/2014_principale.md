---
subject: Mathématiques
section: Sciences de l'informatique
year: 2014
session: Principale
---

# Exercice 1 (4 points)

Répondre par vrai ou faux en justifiant la réponse.

**1)** Si $(x, y)$ est une solution dans $\mathbb{Z} \times \mathbb{Z}$ de l'équation $5x - 6y = 6$ alors $x$ est un multiple de 6.

**2)** L'équation $3x + 6y = 8$ admet des solutions dans $\mathbb{Z} \times \mathbb{Z}$.

**3)** Le reste de la division euclidienne de $3^{2014}$ par 5 est égal à 4.

**4)** Si $n \equiv 1\ [2]$ et $n \equiv 1\ [3]$ alors $n \equiv 1\ [6]$.

# Exercice 2 (6 points)

Soit $f$ la fonction définie sur $]0, +\infty[$ par $f(x) = (1 - \ln x)^2$.

On désigne par $(C)$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**1)**

- a) Calculer $\lim\limits_{x \to 0^+} f(x)$, $\lim\limits_{x \to +\infty} f(x)$ et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x}$.
- b) Interpréter graphiquement les résultats obtenus.

**2)**

- a) Montrer que pour tout $x \in \,]0, +\infty[$, $f'(x) = -\dfrac{2}{x}(1 - \ln x)$.
- b) Dresser le tableau de variations de $f$.
- c) Tracer la courbe $(C)$.

**3)** On désigne par $\mathscr{A}$ l'aire de la partie du plan limitée par la courbe $(C)$, l'axe des abscisses et les droites d'équations $x = 1$ et $x = e$.

- a) Montrer que la fonction $F : x \mapsto x\left(5 + \ln^2 x - 4\ln x\right)$ est une primitive de $f$ sur $]0, +\infty[$.
- b) Calculer alors $\mathscr{A}$.

**4)** Soit $g$ la restriction de $f$ à l'intervalle $]0, e]$.

- a) Montrer que $g$ est une bijection de $]0, e]$ sur un intervalle $J$ que l'on déterminera.
- b) Tracer, dans le repère $(O, \vec{i}, \vec{j})$, la courbe $(C')$ de la fonction $g^{-1}$ réciproque de $g$.
- c) Montrer que pour tout $x \in J$, $g^{-1}(x) = e^{1 - \sqrt{x}}$.

**5)** On se propose de calculer l'intégrale $I = \displaystyle\int_0^1 \dfrac{1}{e^{\sqrt{x}}}\,dx$.

- a) Exploiter le graphique pour établir que $\mathscr{A} = \left(\displaystyle\int_0^1 e^{1 - \sqrt{x}}\,dx\right) - 1$.
- b) Montrer alors que $\mathscr{A} = eI - 1$ et donner la valeur de $I$.

# Exercice 3 (5 points)

Le plan complexe est rapporté à un repère orthonormé $(O, \vec{u}, \vec{v})$.

**1)**

- a) Vérifier que $(1 - 5i)^2 = -24 - 10i$.
- b) Résoudre dans $\mathbb{C}$, l'équation $z^2 + (3 - i)z + 8 + i = 0$.

**2)** Soient $A$, $B$ et $C$ les points d'affixes respectives $z_A = -2 + 3i$, $z_B = -1 - 2i$ et $z_C = 4 - i$.

- a) Placer dans le plan les points $A$, $B$ et $C$.
- b) Montrer que le triangle $ABC$ est isocèle et rectangle.
- c) Déterminer l'affixe du point $D$ pour lequel $ABCD$ est un carré.

**3)** Soit $(\Gamma)$ l'ensemble des points $M$ d'affixe $z$ tels que $\left|z - 1 - i\right| = \sqrt{13}$.

- a) Déterminer l'ensemble $(\Gamma)$.
- b) Que représente l'ensemble $(\Gamma)$ pour le carré $ABCD$ ? Construire $(\Gamma)$.

# Exercice 4 (5 points)

Le tableau suivant donne (en milliards) le nombre d'abonnements au téléphone mobile, dans le monde :

| Année | 2006 | 2007 | 2008 | 2009 | 2010 | 2011 | 2012 | 2013 |
|---|---|---|---|---|---|---|---|---|
| Rang $(x_i)$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Effectif $(y_i)$ | 2,75 | 3,37 | 4,03 | 4,65 | 5,32 | 5,96 | 6,41 | 6,84 |

*(Source : International Telecommunication Union)*

**1)**

- a) Représenter dans un repère orthonormé, le nuage de points $M_i(x_i\ ;\ y_i)$.

  On prendra pour unité graphique 1,5 cm.

- b) Expliquer comment un ajustement affine est justifié.

**2)**

- a) Donner le coefficient de corrélation linéaire de $(x\ ;\ y)$. Interpréter ce résultat.
- b) Écrire l'équation de la droite de régression de $y$ en $x$ (les coefficients seront arrondis au centième).

**3)** On suppose que cette tendance se maintient.

- a) Estimer le nombre d'abonnements en 2014.
- b) En quelle année le nombre d'abonnements atteindra 10 milliards pour la première fois ?


---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Examen du baccalauréat —
> Session principale — Session de Juin 2014 — Section : Sciences de l'informatique — Épreuve :
> Mathématiques »). Rédaction d'origine conservée, y compris les coquilles d'impression.
> Les figures sont décrites en `> [Figure-N : ...]` ou reproduites en tableau GFM.

## Exercice 1 (4 points)

### 1)

Vrai

Soit $(x\ ,\ y)$ une solution dans $\mathbb{Z}\times\mathbb{Z}$ de l'équation $5x-6y = 6$.

On a : $5x-6y = 6 \Leftrightarrow 5x = 6+6y$

$\Leftrightarrow 5x = 6(1+y)$.

D'où 6 divise $5\,x$.

6 divise $5\,x$ et 6 et 5 sont premiers entre eux, d'après le théorème de Gauss 6 divise $x$.

### 2)

Faux.

Supposons que $(x,\ y)$ une solution dans $\mathbb{Z}\times\mathbb{Z}$ de l'équation $3x+6y = 8$.

$3x+6y = 8 \Rightarrow 3(x+2y) = 8$

$\Rightarrow 3$ divise $8$

Ce qui est absurde.

### 3)

Vrai

On a : $3 \equiv 3[5] \Rightarrow 3^2 \equiv 9[5] \equiv (-1)[5]$

$\Rightarrow \left(3^2\right)^{1007} \equiv (-1)^{1007}\ [5]$

$\Rightarrow 3^{2014} \equiv (-1)[5]$

$\Rightarrow 3^{2014} \equiv 4[5]$

D'où le reste de la division euclidienne de $3^{2014}$ par 5 est 4.

### 4)

Vrai

$n \equiv 1[2] \Rightarrow n-1 \equiv 0[2]$, d'où 2 divise $n-1$.

$n \equiv 1[3] \Rightarrow n-1 \equiv 0[3]$, d'où 3 divise $n-1$.

2 et 3 divisent $n-1$, d'où 6 divise $n-1$. Par conséquent $n-1 \equiv 0[6]$ et par suite $n \equiv 1[6]$.

## Exercice 2 (6 points)

$f(x) = (1-\ln x)^2$ ; $x \in\ ]0,\ +\infty[$.

$(C)$ la courbe représentative f de dans un repère orthonormé $(O,\vec{i},\vec{j})$.

### 1) a)

$\lim\limits_{x \to 0^+} f(x) = \lim\limits_{x \to 0^+} (1-\ln x)^2 = +\infty$ ; car $\lim\limits_{x \to 0^+} \ln x = -\infty$.

$\lim\limits_{x \to +\infty} f(x) = \lim\limits_{x \to +\infty} (1-\ln x)^2 = +\infty$ ; car $\lim\limits_{x \to +\infty} \ln x = +\infty$.

$\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to +\infty} \dfrac{(1-\ln x)^2}{x} = \lim\limits_{x \to +\infty} \dfrac{1-2\ln x+\ln^2 x}{x} = \lim\limits_{x \to +\infty} \dfrac{1}{x}-2\dfrac{\ln x}{x}+\left(\dfrac{\ln x}{\sqrt{x}}\right)^2 = 0$.

### 1) b)

$\lim\limits_{x \to 0^+} \ln x = -\infty$, d'où la droite d'équation $x = 0$ est une asymptote verticale pour la
courbe $(C)$.

$\lim\limits_{x \to +\infty} \ln x = +\infty$ et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = 0$, d'où la courbe $(C)$ de $f$ admet une branche parabolique
de direction l'axe des abscisses.

### 2) a)

$f(x) = (1-\ln x)^2$ ; $x \in\ ]0,\ +\infty[$.

La fonction $f$ est dérivable sur $]0,\ +\infty[$ et on a :

$f'(x) = 2\,(1-\ln x)'\,(1-\ln x) = 2\left(-\dfrac{1}{x}\right)(1-\ln x) = -\dfrac{2}{x}(1-\ln x)$.

### 2) b)

$f'(x) = 0 \Leftrightarrow -\dfrac{2}{x}(1-\ln x) = 0$

$\Leftrightarrow 1-\ln x = 0$

$\Leftrightarrow \ln x = 1$

$\Leftrightarrow x = e$

Le tableau de variations de $f$ :

| $x$ | $0$ | | $e$ | | $+\infty$ |
|---|:---:|:---:|:---:|:---:|:---:|
| $f'(x)$ | ∥ | $-$ | $0$ | $+$ | |
| $f$ | $+\infty$ | ↘ | $0$ | ↗ | $+\infty$ |

### 2) c)

Voir figure.

### 3)

A l'aire de la partie du plan limitée par la courbe $(C)$, l'axe des abscisses et les droites
d'équation $x = 1$ et $x = e$.

### 3) a)

$F(x) = x\left(5+\ln^2 x-4\ln x\right)$ ; $x \in\ ]0,\ +\infty[$.

$F'(x) = 5+\ln^2 x-4\ln x+x\left(2\dfrac{1}{x}\ln x-4\dfrac{1}{x}\right)$ ; $x \in\ ]0,\ +\infty[$.

$= 5+\ln^2 x-4\ln x+2\ln x-4$

$= 1-2\ln x+\ln^2 x$

$= (1-\ln x)^2$

$= f(x)$

D'où $F$ est une primitive de $f$ sur $]0,\ +\infty[$.

### 3) b)

$A = \displaystyle\int_1^e f(x)\,dx = \left[F(x)\right]_1^e = F(e)-F(1) = 2e-5$ unité d'aire.

### 4)

$g$ la restriction de $f$ à l'intervalle $]0,\ e]$.

### 4) a)

$f$ est continue et strictement décroissante sur $]0,\ e]$, d'où $g$ est continue et strictement
décroissante sur $]0,\ e]$. Par conséquent $g$ est une bijection de $]0,\ e]$ sur l'intervalle
$J = g\left(]0,\ e]\right) = [0,\ +\infty[$.

### 4) b)

> [Figure-1 : repère orthonormé $(O,\vec{i},\vec{j})$, axes gradués de $0$ à $5$ (abscisses) et de
> $0$ à $4$ (ordonnées), pointillés de grille aux entiers ; la courbe $(C)$ de $f$ en trait épais :
> asymptote verticale $x = 0$, décroît de $+\infty$ vers son minimum $(e\,;\,0)$ (point marqué,
> label $e$ sur l'axe des abscisses) puis croît lentement vers $+\infty$ ; la courbe $(C')$ de
> $g^{-1}$ en trait fin : part du point $(0\,;\,e)$ (point marqué, label $e$ sur l'axe des
> ordonnées), décroît vers $0$ au voisinage de $+\infty$ ; la droite $y = x$ (label « y = x ») ;
> $(C)$, $(C')$ et $y = x$ passent toutes par le point $(1\,;\,1)$ ; pointillés $x = 1$ (vertical)
> et $y = 1$ (horizontal) ; la partie $A$, hachurée de traits courts, est limitée par $(C)$,
> l'axe des abscisses, $x = 1$ et $x = e$ (label « A » sous l'axe, vers $1{,}5$) ; la partie
> $A'$, hachurée en quadrillage, est limitée par $(C')$, l'axe des ordonnées, $y = 1$ et $y = e$
> (label « A' » vers $(0{,}3\,;\,1{,}6)$).]

### 4) c)

Soient $x \in\ ]0,\ e]$ et $y \in [0,\ +\infty[$.

$y = g(x) \Leftrightarrow y = (1-\ln x)^2$

$\Leftrightarrow \sqrt{y} = 1-\ln x$

$\Leftrightarrow \ln x = 1-\sqrt{y}$

$\Leftrightarrow x = e^{1-\sqrt{y}}$.

D'où $g^{-1}(x) = e^{1-\sqrt{x}}$ ; pour tout $x \in [0,\ +\infty[$.

### 5)

On se propose de calculer l'intégrale $I = \displaystyle\int_0^1 \dfrac{1}{e^{\sqrt{x}}}\,dx$.

### 5) a)

Les courbes de $g$ et $g^{-1}$ sont symétriques par rapport à la première bissectrice.

Par symétrie, les deux parties du plan suivantes ont la même aire (voir figure):

i. La partie du plan limitée par la courbe $(C)$, l'axe des abscisses et les droites
   d'équation $x = 1$ et $x = e$.

ii. La partie du plan limitée par la courbe $(C')$, l'axe des ordonnées et les droites
    d'équation $y = 1$ et $y = e$.

A étant l'aire de la première partie (calculée précédemment).

On note $A'$ l'aire de la deuxième partie. $A'$ est aussi l'aire de la partie du plan limitée
par la courbe $(C')$, l'axe des abscisses et les droites d'équations $x = 0$ et $x = 1$, moins
l'aire du carré de côté 1.

D'où $A = A' = \left(\displaystyle\int_0^1 e^{1-\sqrt{x}}\,dx\right)-1$.

### 5) b)

$A = \left(\displaystyle\int_0^1 e^{1-\sqrt{x}}\,dx\right)-1 = \left(\displaystyle\int_0^1 e.e^{-\sqrt{x}}\,dx\right)-1 = \left(e\displaystyle\int_0^1 \dfrac{1}{e^{\sqrt{x}}}\,dx\right)-1 = e.I-1$.

$A = e.I-1$, d'autre part on a $A = 2e-5$.

$2e-5 = e.I-1 \Leftrightarrow e.I = 2e-4$

$\Leftrightarrow I = 2-\dfrac{4}{e}$.

## Exercice 3 (5 points)

### 1) a)

$(1-5i)^2 = 1-2\times 1\times 5i+(5i)^2 = 1-10i-25 = -24-10i$.

### 1) b)

On a dans $\mathbb{C}$ l'équation : $z^2+(3-i)z+8+i = 0$.

Calculons le discriminant $\Delta$ :

$\Delta = (3-i)^2-4(8+i) = 9-6i-1-32-4i = -24-10i = (1-5i)^2$.

D'où $1-5i$ est une racine carrée de $\Delta$.

D'où les racines de l'équation sont :

$z = \dfrac{-(3-i)-(1-5i)}{2} = -2+3i$ ; $z' = \dfrac{-(3-i)+(1-5i)}{2} = -1-2i$.

Ainsi $S_{\mathbb{C}} = \left\{-2+3i\ ;\ -1-2i\right\}$.

### 2)

A, B et C les points d'affixe respectives $z_A = -2+3i$, $z_B = -1-2i$ et $z_C = 4-i$.

### 2) a)

Voir la figure.

### 2) b)

Montrons que le triangle $ABC$ est isocèle rectangle.

$AB = \left|z_B-z_A\right| = \left|-1-2i-(-2+3i)\right| = \left|1-5i\right| = \sqrt{1^2+5^2} = \sqrt{26}$.

$AC = \left|z_C-z_A\right| = \left|4-i-(-2+3i)\right| = \left|6-4i\right| = \sqrt{6^2+(-4)^2} = \sqrt{52}$.

$BC = \left|z_C-z_B\right| = \left|4-i-(-1-2i)\right| = \left|5+i\right| = \sqrt{5^2+1^2} = \sqrt{26}$.

On a $AB = BC$, d'où le triangle $ABC$ est isocèle de sommet principal B.

$AB^2 = 26$ ; $AC^2 = 52$ et $BC^2 = 26$. D'où $AC^2 = AB^2+BC^2$.

Le triangle $ABC$ est alors rectangle en B.

Ainsi $ABC$ est un triangle isocèle rectangle en B.

### 2) c)

Soit $I$ le milieu du segment $[AC]$. On a $z_I = \dfrac{z_A+z_C}{2} = \dfrac{-2+3i+4-i}{2} = \dfrac{2+2i}{2} = 1+i$.

Soit $D$ le point pour lequel $ABCD$ est un carré.

$D$ est le symétrique de $B$ par rapport au point $I$, d'où $I$ est le milieu du segment$[BD]$.

$z_I = \dfrac{z_B+z_D}{2} = \dfrac{-1-2i+z_D}{2} \Leftrightarrow -1-2i+z_D = 2z_I$

$\Leftrightarrow z_D = 2z_I+1+2i = 2(1+i)+1+2i = 3+4i$

D'où $z_D = 3+4i$.

### 3)

$(\Gamma)$ l'ensemble des points $M$ d'affixe $z$ tels que $\left|z-1-i\right| = \sqrt{13}$.

### 3) a)

$M(x,y) \in (\Gamma) \Leftrightarrow \left|z-1-i\right| = \sqrt{13}$

$\Leftrightarrow \left|z-(1+i)\right| = \sqrt{13}$

$\Leftrightarrow \left|z-z_I\right| = \sqrt{13}$

$\Leftrightarrow IM = \sqrt{13}$

$\Leftrightarrow M$ appartient au cercle de centre $I$ et de rayon$\sqrt{13}$.

D'où $(\Gamma)$ est le cercle de centre $I$ et de rayon$\sqrt{13}$.

### 3) b)

On a $IA = IB = IC = ID$ puisque $I$ est le centre du carré.

$IA = \left|z_A-z_I\right| = \left|-2+3i-(1+i)\right| = \left|-3+2i\right| = \sqrt{(-3)^2+2^2} = \sqrt{13}$.

Ainsi $IA = IB = IC = ID = \sqrt{13}$.

D'où le cercle $(\Gamma)$ passe par les sommets du carré $ABCD$. $(\Gamma)$ est le cercle circonscrit
du carré.

> [Figure-2 : repère orthonormé $(O,\vec{u},\vec{v})$, axes gradués de $-3$ à $4$ (abscisses) et
> de $-2$ à $4$ (ordonnées), pointillés de grille aux entiers ; points $A(-2\,;\,3)$, $B(-1\,;\,-2)$,
> $C(4\,;\,-1)$ et $D(3\,;\,4)$ formant le carré $ABCD$ (côtés $[AB]$ et $[BC]$ en rouge foncé,
> $[AD]$ et $[DC]$ en orangé, diagonale $[AC]$ en noir) ; le triangle $ABC$ est grisé et le
> triangle $ACD$ en rose pâle ; angle droit marqué en $B$ ; le cercle $(\Gamma)$ de centre
> $I(1\,;\,1)$ (point marqué) et de rayon $\sqrt{13}$ passe par $A$, $B$, $C$ et $D$.]

## Exercice 4 (5 points)

Le tableau suivant donne (en milliards) le nombre d'abonnements au téléphone mobile
dans le monde.

| Année | 2006 | 2007 | 2008 | 2009 | 2010 | 2011 | 2012 | 2013 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Rang $(x_i)$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| Effectif $(y_i)$ | 2,75 | 3,37 | 4,03 | 4,65 | 5,32 | 5,96 | 6,41 | 6,84 |

### 1) a)

> [Figure-3 : repère orthonormé, axe des abscisses gradué de $0$ à $11$ (label $x$) et axe des
> ordonnées de $1$ à $7$ (label $y$), grille pointillée ; les huit points $M_i(x_i\,;\,y_i)$ :
> $(1\,;\,2{,}75)$, $(2\,;\,3{,}37)$, $(3\,;\,4{,}03)$, $(4\,;\,4{,}65)$, $(5\,;\,5{,}32)$,
> $(6\,;\,5{,}96)$, $(7\,;\,6{,}41)$ et $(8\,;\,6{,}84)$, sensiblement alignés ; une droite croissante
> est tracée à travers le nuage, d'environ $(0\,;\,2{,}2)$ à $(9{,}5\,;\,7{,}9)$.]

### 1) b)

La forme allongée du nuage des points permet d'envisager un ajustement affine.

### 2) a)

On calcule à l'aide de la calculatrice le coefficient de corrélation $r = 0{,}997673$.

> (Le corrigé officiel ne donne que la valeur de $r$ ; l'interprétation de ce résultat n'est pas
> rédigée.)

### 2) b)

On détermine les coefficients $a$ et $b$ à l'aide de la calculatrice :

$a = 0{,}598690 \simeq 0{,}6$ ; $b = 2{,}222142 \simeq 2{,}22$

L'équation de la droite de régression de $y$ en $x$ est : $y = 0{,}6\ x+2{,}22$.

### 3)

On suppose que cette tendance se maintient.

### 3) a)

Le rang de l'année 2014 est 9.

Une estimation (en milliards) du nombre d'abonnements en 2014 est :

$y = 0{,}6\times 9+2{,}22 = 7{,}62$.

### 3) b)

L'année pour laquelle le nombre d'abonnements atteindra 10 milliards pour la
première fois :

$0{,}6\ x+2{,}22 = 10 \Leftrightarrow 0{,}6\ x = 10-2{,}22$

$\Leftrightarrow 0{,}6\ x = 7{,}78$

$\Leftrightarrow x = \dfrac{7{,}78}{0{,}6} = 12{,}966 = 13$.

13 est le rang de l'année 2018.

2018 est l'année pour laquelle le nombre d'abonnements atteindra 10 milliards pour la
première fois.
