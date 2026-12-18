---
subject: Mathématiques
section: Sciences de l'informatique
year: 2022
session: Principale
---

# Exercice 1 (5 points)

**1)** On considère dans $\mathbb{C}$ l'équation $(E) : z^2 - (4 - 3i)z + 1 - 7i = 0$.

- a) Vérifier que $(2 + i)^2 = 3 + 4i$.
- b) Résoudre $(E)$.

**2)** Le plan complexe est rapporté à un repère orthonormé direct $(O, \vec{u}, \vec{v})$. On considère les points $A$, $B$ et $C$ d'affixes respectives $z_A = 3 - i$, $z_B = 1 - 2i$ et $z_C = 1 + 3i$.

On désigne par $(\mathscr{C})$ le cercle de diamètre $[BC]$.

- a) Calculer $(z_A - z_B)\overline{(z_A - z_C)}$.
- b) En déduire que $A$ appartient à $(\mathscr{C})$.

Dans la suite de l'exercice, $M$ désigne un point du cercle $(\mathscr{C})$ différent de $B$ et $C$.

**3)** On pose : $z_M = x + iy$ avec $x$ et $y$ deux réels.

On note $\Omega$ le centre de $(\mathscr{C})$.

- a) Vérifier que $z_\Omega = 1 + \dfrac{1}{2}i$ et calculer $\Omega A$.
- b) Montrer que $(x - 1)^2 + \left(y - \dfrac{1}{2}\right)^2 = \dfrac{25}{4}$.

**4)** Soit $H$ le projeté orthogonal du point $M$ sur la droite $(BC)$ et on désigne par $S$ l'aire du triangle $MBC$.

- a) Justifier que $z_H = 1 + iy$.
- b) Montrer que $S = \dfrac{5}{2}|x - 1|$.
- c) Déterminer les affixes des points $M$ pour lesquels $S = 5$.

# Exercice 2 (5 points)

**1)** On considère dans $\mathbb{Z} \times \mathbb{Z}$ l'équation $(E') : 3x - 4y = 7$.

- a) Vérifier que $(1, -1)$ est une solution de $(E')$.
- b) Déterminer les couples $(x, y)$ de $\mathbb{Z} \times \mathbb{Z}$ solutions de $(E')$.

**2)** Pour tout $n \in \mathbb{N}$, on considère les nombres $a_n = 4n^2 + 8n - 3$ et $b_n = 3n^2 + 6n - 4$.

On pose $d_n = \text{PGCD}(a_n, b_n)$.

- a) Vérifier que pour tout $n \in \mathbb{N}$, $a_n = 4(n^2 + 2n - 1) + 1$ et $b_n = 3(n^2 + 2n - 1) - 1$ et montrer que pour tout $n \in \mathbb{N}$, $(a_n, b_n)$ est une solution de $(E')$.
- b) Montrer que $d_n = 1$ ou $d_n = 7$.

**3)**

- a) Vérifier que pour tout $n \in \mathbb{N}$, $a_n - b_n = (n + 1)^2$ et justifier que $d_n$ divise $(n + 1)^2$.
- b) Recopier et compléter le tableau suivant.

| Reste de la division euclidienne de $n$ par 7 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Reste de la division euclidienne de $(n+1)^2$ par 7 |  |  |  |  |  |  |  |

**4)**

- a) Montrer que si $d_n = 7$ alors $n \equiv 6\ [7]$.
- b) Montrer que si $n \equiv 6\ [7]$ alors $a_n$ et $b_n$ sont divisibles par $7$.
- c) Déterminer $d_n$ suivant les valeurs de $n$.

# Exercice 3 (4 points)

On considère la suite $(U_n)$ définie sur $\mathbb{N}$ par :

$$\begin{cases} U_0 = 1 \\ U_{n+1} = e^{-n}U_n \quad ;\ n \in \mathbb{N}. \end{cases}$$

**1)**

- a) Calculer $U_1$ et $U_2$.
- b) Montrer par récurrence, que pour tout $n \in \mathbb{N}$, $U_n > 0$.
- c) Justifier que pour tout $n \in \mathbb{N}$, $e^{-n} \leq 1$ et montrer que $(U_n)$ est décroissante.
- d) Montrer que la suite $(U_n)$ est convergente.

**2)** Soit $(V_n)$ la suite définie sur $\mathbb{N}$ par $V_n = \ln(U_n)$.

- a) Montrer que pour tout $n \in \mathbb{N}$, $V_{n+1} - V_n = -n$.
- b) Montrer que pour tout $n \in \mathbb{N}$, $V_n = \dfrac{-n(n-1)}{2}$.

**3)**

- a) Donner l'expression de $U_n$ en fonction de $n$.
- b) Déterminer $\lim\limits_{n \to +\infty} U_n$.

# Exercice 4 (6 points)

On donne dans l'annexe jointe, la courbe $(C)$ dans un repère orthonormé $(O, \vec{i}, \vec{j})$ de la fonction $g$ définie sur $\mathbb{R}$ par : $g(x) = 2e^x - 1$.

**1)** En utilisant le graphique, déterminer $g(-\ln 2)$ et donner le signe de $g$ sur $\mathbb{R}$.

**2)** On donne la fonction $f$ définie sur $\mathbb{R}$ par $f(x) = 2e^x(e^x - 1)$ et on note $(\Gamma)$ sa courbe représentative dans le repère $(O, \vec{i}, \vec{j})$.

- a) Déterminer $\lim\limits_{x \to -\infty} f(x)$ et interpréter graphiquement ce résultat.
- b) Déterminer $\lim\limits_{x \to +\infty} f(x)$ et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x}$ et interpréter graphiquement ce résultat.

**3)**

- a) Montrer que $f'(x) = 2e^x g(x)$ pour tout réel $x$.
- b) Vérifier que $f(-\ln 2) = -\dfrac{1}{2}$ et donner le tableau de variation de $f$.

**4)**

- a) Montrer que $f(x) - g(x) = 2\left[(e^x - 1)^2 - \dfrac{1}{2}\right]$ pour tout réel $x$ et en déduire que $(C)$

  et $(\Gamma)$ se coupent aux points : $A\left(\ln\dfrac{2 - \sqrt{2}}{2},\ 1 - \sqrt{2}\right)$ et $B\left(\ln\dfrac{2 + \sqrt{2}}{2},\ 1 + \sqrt{2}\right)$.

- b) Déterminer $f(0)$ et donner le signe de $f$ sur $\mathbb{R}$.
- c) Tracer la courbe $(\Gamma)$.

**5)** Soit $I$ l'aire du domaine $D$ du plan limité par la courbe $(\Gamma)$, l'axe $(O, \vec{i})$ et les droites d'équations $x = -\ln 2$ et $x = 0$.

- a) Montrer que $f(x) = \dfrac{1}{2}\left(f'(x) - g'(x)\right)$ pour tout réel $x$.
- b) Montrer que $I = \dfrac{1}{4}$.
- c) Pour tout réel $\alpha < -\ln 2$, on note $I_\alpha$ l'aire du domaine $D_\alpha$ du plan limité par la courbe $(\Gamma)$, l'axe $(O, \vec{i})$ et les droites d'équations $x = \alpha$ et $x = -\ln 2$.

  Montrer que $I_\alpha = \dfrac{1}{2}\left(f(\alpha) - g(\alpha)\right) + \dfrac{1}{4}$.

- d) En déduire que $I_\alpha = I$ si et seulement si $\alpha = \ln\dfrac{2 - \sqrt{2}}{2}$.
- e) Hachurer les domaines $D$ et $D_\alpha$ pour $\alpha = \ln\dfrac{2 - \sqrt{2}}{2}$.

## Annexe (page 4/4) — à rendre avec la copie

[Graphique Annexe : repère orthonormé $(O, \vec{i}, \vec{j})$ sur quadrillage pointillé, gradué de $-3$ à $2$ sur l'axe des abscisses et de $-1$ à $3$ sur l'axe des ordonnées ; courbe $(C)$ de $g(x) = 2e^x - 1$ tracée (exponentielle croissante, coupant l'axe des abscisses au point d'abscisse $-\ln 2 \approx -0{,}7$, ordonnée à l'origine $1$) ; les points $A$ (environ $(-1{,}2\,;\ -0{,}6)$) et $B$ (environ $(0{,}35\,;\ 2{,}4)$) sont placés sur $(C)$ ; à compléter : tracer la courbe $(\Gamma)$ de $f$ et hachurer les domaines $D$ et $D_\alpha$.]
---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source: PDF). Barème et rédaction d'origine
conservés, y compris les coquilles d'impression. Les figures (courbes, tableaux de variation
graphiques) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

## Exercice 1 (5 points)

### 1) a)

$(2 + i)^2 = 4 + 4i - 1 = 3 + 4i$

### 1) b)

$\Delta = \left[-(4 - 3i)\right]^2 - 4 \times 1 \times (1 - 7i) = 3 + 4i = (2 + i)^2$

D'où $z_1 = \dfrac{(4 - 3i) + (2 + i)}{2} = 1 - 2i$ et $z_2 = \dfrac{(4 - 3i) + (2 + i)}{2} = 3 - i$

Par suite $S_{\mathbb{C}} = \{z_1 ; z_2\}$.

### 2) a)

$z_A - z_B = (3 - i - 1 + 2i) = 2 + i$ et $\overline{z_A - z_C} = \overline{(3 - i - 1 - 3i)} = \overline{2 - i} = 2 + i$

Par suite $(z_A - z_B) \times \overline{(z_A - z_C)} = 10i$

### 2) b)

On a $(z_A - z_B) \times \overline{(z_A - z_C)} = 10i \in \mathbb{R}^*$, donc les vecteurs $\overrightarrow{BA}$ et $\overrightarrow{CA}$ sont orthogonaux.

Donc $ABC$ est un triangle rectangle en $A$, d'où $A$ appartient au cercle de diamètre $[BC]$

Par suite $A$ appartient au cercle $\zeta$

### 3) a)

On a : $\Omega$ le centre du cercle de diamètre $[BC]$, donc $\Omega$ est le milieu de $[BC]$.

D'où $z_\Omega = \dfrac{z_B + z_C}{2} = 1 + \dfrac{1}{2}i$

Par suite $\Omega A = |z_A - z_\Omega| = \left|2 - \dfrac{3}{2}i\right| = \sqrt{4 + \dfrac{9}{4}} = \dfrac{5}{2}$

### 3) b)

$\zeta$ est le cercle de diamètre $[BC]$ donc il est de rayon $\Omega A = \dfrac{5}{2}$

On a : $M \in \zeta$ donc $\Omega M = \dfrac{5}{2}$

$\left|z_M - z_\Omega\right| = \dfrac{5}{2} \Leftrightarrow \left|(x - 1) + \left(y - \dfrac{1}{2}\right)i\right| = \dfrac{5}{2} \Leftrightarrow \sqrt{(x-1)^2 + \left(y - \dfrac{1}{2}\right)^2} = \dfrac{5}{2} \Leftrightarrow (x-1)^2 + \left(y - \dfrac{1}{2}\right)^2 = \dfrac{25}{4}$

### 4) a)

$\text{Aff}(\overrightarrow{BC}) = z_C - z_B = 5i$ donc $(BC)$ est parallèle à l'axe $\left(O, \vec{v}\right)$.

On a : $H \in (BC)$ donc $\operatorname{Re}(z_H) = \operatorname{Re}(z_B) = \operatorname{Re}(z_C) = 1$

$H$ est le projeté orthogonal du point $M$ sur la droite $(BC)$, donc $(MH) \perp (O; \vec{v})$

Par suite $(MH) \parallel (O; \vec{u})$ donc $\operatorname{Im}(z_H) = \operatorname{Im}(z_M) = y$ Ainsi $z_H = 1 + iy$

### 4) b)

$HM$ est une hauteur du triangle $MBC$, $S = \dfrac{MH \times BC}{2}$

On a : $HM = |z_M - z_H| = |x + iy - 1 - iy| = |x - 1|$ et $BC = 5$

Par suite $S = \dfrac{5}{2}|x - 1|$.

$S = 5 \Leftrightarrow \dfrac{5}{2}|x - 1| = 5 \Leftrightarrow |x - 1| = 2 \Leftrightarrow x = 3$ ou $x = -1$

Or on a $(x - 1)^2 + \left(y - \dfrac{1}{2}\right)^2 = \dfrac{25}{4}$ donc $(2)^2 + \left(y - \dfrac{1}{2}\right)^2 = \dfrac{25}{4} \Leftrightarrow \left(y - \dfrac{1}{2}\right)^2 = \dfrac{9}{4} \Leftrightarrow y = 2$ ou $y = -1$

Par suite $z_M \in \left\{3 + 2i; 3 - i; -1 + 2i; -1 - i\right\}$.

## Exercice 2 (5 points)

### 1) a)

On a : $3 \times 1 - 4 \times (-1) = 3 + 4 = 7$ donc $(1 ; -1)$ est une solution de $(E')$.

### 1) b)

On a : $3$ et $4$ sont premiers entre eux donc $(E')$ admet des solutions.

Comme $(1 ; -1)$ est une solution de $(E')$ alors $3x - 4y = 3 \times 1 - 4 \times (-1) \Leftrightarrow 3(x - 1) = 4(y + 1)$

$4$ divise $3(x-1)$ et $4 \wedge 3 = 1$ donc d'après Gauss on a : $4$ divise $(x-1)$ donc $x-1 = 4k$ avec $k \in \mathbb{Z}$

Par suite $x = 1 + 4k$ avec $k \in \mathbb{Z}$

$3(1 + 4k - 1) = 4(y + 1)$ d'où $y = 3k - 1$ avec $k \in \mathbb{Z}$

On a : $3(4k + 1) - 4(3k - 1) = 12k + 3 - 12k + 4 = 7$

Par suite $S_{\mathbb{Z} \times \mathbb{Z}} = \{(1 + 4k ; 3k - 1) ; k \in \mathbb{Z}\}$.

### 2) a)

$a_n = 4n^2 + 8n - 3 = 4n^2 + 8n - 4 + 1 = 4(n^2 + 2n - 1) + 1$

$b_n = 3n^2 + 6n - 4 = 3n^2 + 6n - 3 - 1 = 3(n^2 + 2n - 1) - 1$

Donc $a_n = 4k_0 + 1$ et $b_n = 3k_0 - 1$ avec $k_0 = n^2 + 2n - 1$ ou $n \in \mathbb{N}$.

Par suite $(a_n ; b_n)$ est une solution de $(E')$.

### 2) b)

On a : $(a_n ; b_n)$ est une solution de $(E')$ donc $3a_n - 4b_n = 7$

$d_n$ divise $a_n$ et $d_n$ divise $b_n$ donc $d_n$ divise $3a_n - 4b_n$ d'où $d_n$ divise $7$

$d_n \in D_7 = \{-7 ; -1 ; 1 ; 7\}$, or $d_n > 0$ donc $d_n = 1$ ou $d_n = 7$

### 3) a)

$a_n - b_n = 4n^2 + 8n - 3 - 3n^2 - 6n + 4 = (n + 1)^2$

### 3) b)

| Reste de la division de $n$ par 7 | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Reste de la division de $(n + 1)^2$ par 7 | 1 | 4 | 2 | 2 | 4 | 1 | 0 |

### 4) a)

$d_n$ divise $a_n$ et $d_n$ divise $b_n$ donc $d_n$ divise $(a_n - b_n)$ d'où $d_n$ divise $(n + 1)^2$

Donc si $d_n = 7$ alors $7$ divise $(n + 1)^2$ d'où $(n+1)^2 \equiv 0\,[7]$ par suite $n \equiv 6\,[7]$

### 4) b)

$n \equiv 6\,[7] \Rightarrow n^2 \equiv 1\,[7] \Rightarrow 4n^2 \equiv 4\,[7]$

D'autre part $8n - 3 \equiv 3\,[7]$ donc $a_n \equiv 0\,[7]$

$3n^2 \equiv 3\,[7]$ et $6n - 4 \equiv 4\,[7]$ donc $b_n \equiv 0\,[7]$

Par suite si $n \equiv 6\,[7]$ alors $a_n$ et $b_n$ sont divisibles par $7$.

### 4) c)

On a : $d_n = 1$ ou $a_n = 7$

Si $n \equiv 6\,[7]$ alors $a_n$ et $b_n$ sont divisibles par $7$ donc $d_n$ divise $7$ par suite $d_n = 7$.

$n \equiv 6\,[7] \Leftrightarrow d_n = 7$

Si non alors $d_n = 1$.

## Exercice 3 (4 points)

### 1) a)

$u_1 = e^{-0}u_0 = 1$ et $u_2 = e^{-1}u_1 = e^{-1} \times 1 = e^{-1} = \dfrac{1}{e}$

### 1) b)

On a : $u_0 = 1 > 0$

Soit $n \in \mathbb{N}$. On suppose que $u_n > 0$ et montrons que $u_{n+1} > 0$

On a : $u_n > 0$ et $e^{-n} > 0$ donc $u_{n+1} = e^{-n}u_n > 0$

Par suite pour tout $n \in \mathbb{N}$, $u_n > 0$.

### 1) c)

On a : $n \geq 0 \Leftrightarrow -n \leq 0 \Leftrightarrow e^{-n} \leq 1$ et on a $u_n > 0$ donc $u_{n+1} = u_n \times e^{-n} \leq u_n$

Par suite $(u_n)$ est une suite décroissante.

### 1) d)

On a : $(u_n)$ est une suite décroissante et minorée par $0$ donc elle est convergente.

### 2) a)

Pour tout $n \in \mathbb{N}$, on a : $v_{n+1} - v_n = \ln(u_{n+1}) - \ln(u_n) = \ln\left(\dfrac{u_{n+1}}{u_n}\right) = \ln(e^{-n}) = -n$

### 2) b)

Pour $n = 0$, on a $v_0 = \ln(u_0) = 0 = \dfrac{-0 \times (0 - 1)}{2}$

Soit $n \in \mathbb{N}$. On suppose que $v_n = \dfrac{-n \times (n - 1)}{2}$ montrons que $v_{n+1} = \dfrac{-(n + 1) \times n}{2}$

On a : $v_{n+1} = -n + v_n = -n + \dfrac{-n(n-1)}{2} = \dfrac{-2n - n^2 + n}{2} = \dfrac{-n(n+1)}{2}$

Par suite pour tout $n \in \mathbb{N}$, on a : $v_n = \dfrac{-n \times (n-1)}{2}$.

### 3) a)

Pour tout $n \in \mathbb{N}$, on a : $v_n = \ln(u_n) \Leftrightarrow u_n = e^{v_n} = e^{\frac{-n(n-1)}{2}}$

### 3) b)

On a $\lim\limits_{n \to +\infty} \dfrac{-n(n-1)}{2} = -\infty$ donc $\lim\limits_{n \to +\infty} e^{\frac{-n(n-1)}{2}} = 0$, par suite $\lim\limits_{n \to +\infty} u_n = 0$.

## Exercice 4 (6 points)

### 1)

On a : $g(-\ln 2) = 0$ et $g$ est strictement croissante sur $\mathbb{R}$.

Si $x \leq -\ln 2$ alors $g(x) \leq g(-\ln 2) = 0$

Si $x \geq -\ln 2$ alors $g(x) \geq g(-\ln 2) = 0$

### 2) a)

$\lim\limits_{x \to -\infty} f(x) = \lim\limits_{x \to -\infty} 2e^x(e^x - 1) = 0$ car $\lim\limits_{x \to -\infty} e^x = 0$.

Donc $(\Gamma)$ admet une asymptote horizontale d'équation $y = 0$.

### 2) b)

$\lim\limits_{x \to +\infty} f(x) = \lim\limits_{x \to +\infty} 2e^x(e^x - 1) = +\infty$ car $\lim\limits_{x \to +\infty} e^x = +\infty$.

$\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to +\infty} 2\dfrac{e^x}{x}(e^x - 1) = +\infty$ car $\lim\limits_{x \to +\infty} \dfrac{e^x}{x} = +\infty$.

Donc $(\Gamma)$ admet une branche infinie parabolique de direction celle de $\left(O, \vec{j}\right)$ au voisinage de $(+\infty)$.

### 3) a)

Pour tout $x \in \mathbb{R}$, on a : $f'(x) = 2e^x(e^x - 1) + 2e^x(e^x) = 2e^x\left(2e^x - 1\right) = 2e^x g(x)$

### 3) b)

$f(-\ln 2) = 2\left(\dfrac{1}{e^{\ln 2}}\right) \times \left(\dfrac{1}{e^{\ln 2}} - 1\right) = 2\left(\dfrac{1}{2}\right) \times \left(\dfrac{1}{2} - 1\right) = -\dfrac{1}{2}$.

Le signe de $f'(x)$ est celui de $g(x)$.

| $x$ | $-\infty$ | | $-\ln 2$ | | $0$ | | $+\infty$ |
|---|---|---|---|---|---|---|---|
| $f'(x)$ | | $-$ | $0$ | | $+$ | | |
| $f$ | $0$ | $\searrow$ | $-\dfrac{1}{2}$ | $\nearrow$ | | | $+\infty$ |

> [Figure-1 : tableau de variation de $f$ tracé : la courbe part de $0$ en $-\infty$, décroît (flèche noire pointillée orange vers le bas) jusqu'au minimum $-\frac{1}{2}$ atteint en $x = -\ln 2$, puis croît (flèche noire avec croix vertes « +++++ ») en passant par l'origine (point cerclé de rouge en $O$) et tend vers $+\infty$.]

### 4) a)

Pour tout $x \in \mathbb{R}$, on a : $f(x) - g(x) = 2e^x\left(e^x - 1\right) - 2e^x + 1 = 2\left(e^{2x} - 2e^x + 1\right) - 1$

$= 2\left(e^x - 1\right)^2 - 1 = 2\left[(e^x - 1)^2 - \dfrac{1}{2}\right].$

$f(x) - g(x) = 0 \Leftrightarrow (e^x - 1)^2 = \dfrac{1}{2} \Leftrightarrow e^x - 1 = \dfrac{1}{\sqrt{2}}$ ou $e^x - 1 = -\dfrac{1}{\sqrt{2}} \Leftrightarrow e^x = \dfrac{2 + \sqrt{2}}{2}$ ou $e^x = \dfrac{2 - \sqrt{2}}{2}$

Par suite $f(x) = g(x) \Leftrightarrow x = \ln\left(\dfrac{2 + \sqrt{2}}{2}\right)$ ou $x = \ln\left(\dfrac{2 - \sqrt{2}}{2}\right)$

D'autre part on a : $g\left(\ln\left(\dfrac{2 + \sqrt{2}}{2}\right)\right) = 2 \times \dfrac{2 + \sqrt{2}}{2} - 1 = 1 + \sqrt{2}$.

$g\left(\ln\left(\dfrac{2 - \sqrt{2}}{2}\right)\right) = 2 \times \dfrac{2 - \sqrt{2}}{2} - 1 = 1 - \sqrt{2}$.

Donc les courbe $(C)$ et $(\Gamma)$ se coupent aux points $A\left(\ln\dfrac{2 - \sqrt{2}}{2}; 1 - \sqrt{2}\right)$ et $B\left(\ln\dfrac{2 + \sqrt{2}}{2}; 1 + \sqrt{2}\right)$

### 4) b)

$f(0) = 2e^0\left(e^0 - 1\right) = 0$

| $x$ | $-\infty$ | | $0$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f(x)$ | | $-$ | $0$ | $+$ | |

### 4) c)

> [Figure-2 : tracé de la courbe $(\Gamma)$ de $f$ (en bleu) et de $(C)$ de $g$ (en gris) dans le repère $(O, \vec{i}, \vec{j})$, gradué de $-5$ à $1$ sur Ox et de $-1$ à $5$ sur Oy. $(\Gamma)$ admet l'axe des abscisses comme asymptote en $-\infty$, reste négative jusqu'à l'origine où $f(0)=0$, puis croît très vite ; $(C)$ (gris) passe par $(0,1)$ et par $D$ ; les domaines $D$ et $D_\alpha$ sont hachurés.]

### 5) a)

Pour tout $x \in \mathbb{R}$, on a : $\dfrac{1}{2}\left[f'(x) - g'(x)\right] = \dfrac{1}{2}\left[2e^x\left(2e^x - 1\right) - 2e^x\right] = \dfrac{1}{2}\left(4e^{2x} - 4e^x\right)$

Par suite $\dfrac{1}{2}\left[f'(x) - g'(x)\right] = 2\left(e^{2x} - e^x\right) = f(x)$

### 5) b)

$I = \int_{-\ln 2}^{0} |f(x)|\,\mathrm{d}x = -\int_{-\ln 2}^{0} f(x)\,\mathrm{d}x = -\dfrac{1}{2}\int_{-\ln 2}^{0}\left[f'(x) - g'(x)\right]\mathrm{d}x = -\dfrac{1}{2}\left[f(x) - g(x)\right]_{-\ln 2}^{0}.$

Par suite $I = -\dfrac{1}{2}\left[f(0) - g(0)\right] + \dfrac{1}{2}\left[f(-\ln 2) - g(-\ln 2)\right] = \dfrac{1}{4}.$

### 5) c)

$I_\alpha = \int_{\alpha}^{-\ln 2}|f(x)|\,\mathrm{d}x = \int_{\alpha}^{-\ln 2} f(x)\,\mathrm{d}x = \dfrac{1}{2}\int_{-\ln 2}^{\alpha}\left[f'(x) - g'(x)\right]\mathrm{d}x = \dfrac{1}{2}\left[f(x) - g(x)\right]_{-\ln 2}^{\alpha}.$

Par suite $I = \dfrac{1}{2}\left[f(\alpha) - g(\alpha)\right] - \dfrac{1}{2}\left[f(-\ln 2) - g(-\ln 2)\right] = \dfrac{1}{2}\left[f(\alpha) - g(\alpha)\right] + \dfrac{1}{4}.$

### 5) d)

$I_\alpha = I \Leftrightarrow \dfrac{1}{2}\left[f(\alpha) - g(\alpha)\right] + \dfrac{1}{4} = \dfrac{1}{4} \Leftrightarrow f(\alpha) = g(\alpha) \Leftrightarrow \alpha = \ln\dfrac{2 + \sqrt{2}}{2}$ ou $\alpha = \ln\dfrac{2 - \sqrt{2}}{2}.$

Comme on a $(\alpha < 0)$ alors $\alpha = \ln\dfrac{2 - \sqrt{2}}{2}$

### 5) e)

La partie hachurée est sur la figure de la courbe.