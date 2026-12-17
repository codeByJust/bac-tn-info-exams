---
subject: Mathématiques
section: Sciences de l'informatique
year: 2019
session: Principale
---

# Exercice 1 : (6,5 points)

Soit la fonction $f$ définie sur $[0, +\infty[$ par $f(x) = \ln(1 + x^2)$ et $(C)$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**1)** Calculer $\lim\limits_{x \to +\infty} f(x)$ et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x}$. Interpréter graphiquement les résultats.

**2)**

- a) Calculer $f'(x)$, pour tout $x \geq 0$.
- b) Montrer que pour tout $x \geq 0$, $f''(x) = \dfrac{2(1 - x^2)}{(1 + x^2)^2}$.
- c) Déduire que le point $A(1, \ln 2)$ est un point d'inflexion de la courbe $(C)$.

**3)** Dans l'annexe ci-jointe, on donne le repère $(O, \vec{i}, \vec{j})$, la courbe $(C)$ et les points $A$, $E(0, \ln 2 - 1)$ et $K(1 - \ln 2, 0)$.

- a) Soit $T$ la tangente à $(C)$ au point $A$. Montrer qu'une équation de $T$ est $y = x - 1 + \ln 2$.
- b) Montrer que $T$ coupe l'axe des ordonnées au point $E$ et l'axe des abscisses en $K$.
- c) Tracer la tangente $T$ dans le repère $(O, \vec{i}, \vec{j})$.

**4)** Soit $L$ l'aire du triangle $OKE$ et $S$ l'aire de la partie du plan limitée par la courbe $(C)$, la droite $T$ et les droites d'équations $x = 0$ et $x = 1$.

- a) Montrer que $L = \dfrac{(1 - \ln 2)^2}{2}$.
- b) Montrer que pour tout $x \in [0, 1]$, $\ln(1 + x^2) \leq \ln(1 + x)$.
- c) Montrer que pour tout $x \geq 0$, $\dfrac{x}{1 + x} = 1 - \dfrac{1}{1 + x}$.
- d) En déduire que $\displaystyle\int_0^1 \ln(1 + x)\,dx = 2\ln 2 - 1$.
- e) Montrer que $\dfrac{(1 - \ln 2)^2}{2} \leq S \leq \ln 2 - \dfrac{1}{2}$.

# Exercice 2 : (4 points)

**1)** Pour tout $\alpha \in \mathbb{R}$, on considère la matrice

$$M_\alpha = \begin{pmatrix} \alpha & 2 & 2 \\ -2\alpha & -4 & 0 \\ 1 & 1 & -1 \end{pmatrix}.$$

- a) Montrer que le déterminant de $M_\alpha$ est égal à $-4\alpha + 8$.
- b) Pour quelle valeur de $\alpha$, $M_\alpha$ est-elle non inversible ?

**2)** Dans cette question, on prend $\alpha = 2$ et on note $C = M_2$.

Résoudre dans $\mathbb{R}^3$, le système $(S) : C\begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 4 \\ -4 \\ -4 \end{pmatrix}$.

**3)** Dans cette question, on prend $\alpha = -2$ et on note $A = M_{-2}$ et $B = \begin{pmatrix} 1 & 1 & 2 \\ 1 & 0 & 2 \\ 2 & 1 & 0 \end{pmatrix}$.

- a) Montrer que $A \times B = 4I_3$ où $I_3$ est la matrice unité d'ordre 3.
- b) En déduire $A^{-1}$ la matrice inverse de $A$.
- c) Résoudre alors dans $\mathbb{R}^3$, le système $(S') : A\begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 4 \\ -4 \\ -4 \end{pmatrix}$.

# Exercice 3 : (4 points)

On considère la suite $(u_n)$ définie sur $\mathbb{N}$ par

$$\begin{cases} u_0 = 1, \\ u_{n+1} = \sqrt{1 + u_n} - 1. \end{cases}$$

**1)**

- a) Montrer par récurrence que pour tout entier naturel $n$, $0 \leq u_n \leq 1$.
- b) Montrer que pour tout entier naturel $n$, $u_{n+1} - u_n = \sqrt{1 + u_n}\left(1 - \sqrt{1 + u_n}\right)$.

  En déduire que la suite $(u_n)$ est décroissante.

- c) Montrer que la suite $(u_n)$ est convergente et calculer sa limite.

**2)** On considère la suite $(v_n)$ définie sur $\mathbb{N}$ par $v_n = \ln\left(1 + u_n\right)$.

- a) Montrer que $(v_n)$ est une suite géométrique de raison $\dfrac{1}{2}$ et de premier terme $v_0 = \ln 2$.
- b) Déterminer $v_n$ puis $u_n$ en fonction de $n$.

# Exercice 4 : (5,5 points)

**1)**

- a) Vérifier que $(2 - 2i)^2 = -8i$.
- b) Résoudre dans $\mathbb{C}$ l'équation $z^2 - (2 + 8i)z - 15 + 10i = 0$.

**2)** Le plan complexe $P$ est rapporté à un repère orthonormé direct.

On considère les points $A$, $B$ et $C$ d'affixes respectives $z_A = 2 + 3i$, $z_B = -1$ et $z_C = 5i$.

- a) Calculer $(z_B - z_A)\overline{(z_C - z_A)}$.
- b) En déduire que le triangle $ABC$ est rectangle en $A$.

**3)** Soit $x$ et $y$ deux entiers tels que $y \neq 0$.

Dans le plan $P$, on considère les points $M$ et $N$ d'affixes respectives $x$ et $iy$. On se propose de déterminer les affixes des points $M$ et $N$ tels que $AMN$ est rectangle en $A$.

- a) Montrer que $(z_M - z_A)\overline{(z_N - z_A)} = (-2x - 3y + 13) + i(-xy + 3x + 2y)$.
- b) Montrer que $(-2x - 3y + 13) + i(-xy + 3x + 2y) \neq 0$.
- c) Montrer que le triangle $AMN$ est rectangle en $A$ si et seulement si $2x + 3y = 13$.

**4)** Soit dans $\mathbb{Z} \times \mathbb{Z}$ l'équation $(E) : 2x + 3y = 13$.

- a) En utilisant la question 2), donner une solution particulière de l'équation $(E)$.
- b) Résoudre dans $\mathbb{Z} \times \mathbb{Z}$ l'équation $(E)$.
- c) Trouver les affixes des points $M$ et $N$ tels que $AMN$ est rectangle en $A$ et $-4 \leq x \leq 4$.

## Annexe (page 4/4) — à rendre avec la copie

[Graphique Annexe : repère orthonormé $(O, \vec{i}, \vec{j})$ sur quadrillage pointillé, gradué de $-1$ à $3$ environ sur chaque axe ; la courbe $(C)$ de $f(x) = \ln(1 + x^2)$ est tracée : croissante sur $[0, +\infty[$, passant par l'origine $O$ avec une tangente horizontale, par le point $A(1, \ln 2)$, coupant l'axe des abscisses uniquement en $O$ ; le point $K(1 - \ln 2, 0)$ est placé sur l'axe des abscisses, entre $O$ et $1$ ; le point $E(0, \ln 2 - 1)$ est placé sur l'axe des ordonnées, légèrement au-dessous de $O$ ; à compléter : tracer la tangente $T : y = x - 1 + \ln 2$.]

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source: PDF). Barème et rédaction d'origine
conservés, y compris les coquilles d'impression. Les figures (courbes, tableaux de variation
graphiques) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

## Exercice 1 (6,5 points)

### 1)

$\lim\limits_{x \to +\infty} f(x) = \lim\limits_{x \to +\infty} \ln(1+x^2) = +\infty$ car $\lim\limits_{x \to +\infty} (1+x^2) = +\infty$ et $\lim\limits_{x \to +\infty} \ln(x) = +\infty$

$$\lim_{x \to +\infty} \frac{f(x)}{x} = \lim_{x \to +\infty} \frac{\ln(1+x^2)}{x} = \lim_{x \to +\infty} \frac{\ln\left(x^2\left(1+\dfrac{1}{x^2}\right)\right)}{x} = \lim_{x \to +\infty} \frac{\ln(x^2)}{x} + \frac{\ln\left(1+\dfrac{1}{x^2}\right)}{x}$$

$$= \lim_{x \to +\infty} 2\frac{\ln(x)}{x} + \frac{\ln\left(1+\dfrac{1}{x^2}\right)}{x} = 0$$

Donc (C) admet une branche parabolique de direction l'axe des abscisses au voisinage de $+\infty$

### 2) a)

Pour tout réel $x \geq 0$ ; $f'(x) = \dfrac{2x}{1+x^2}$

### 2) b)

Pour tout réel $x \geq 0$ ; $f''(x) = \dfrac{2(1+x^2) - 2x(2x)}{(1+x^2)^2} = \dfrac{2+2x^2-4x^2}{(1+x^2)^2} = \dfrac{2(1-x^2)}{(1+x^2)^2}$

### 2) c)

Pour tout réel $x \geq 0$ on a : $f''(x) = 0$ sig $2(1-x^2) = 0$ sig $1-x^2 = 0$ sig $x = 1$.

| $x$ | $0$  $1$  $+\infty$ |
|---|---|
| Signe de $f''(x)$ | **+**  **0**  **−** |

$f''$ s'annule en 1 en changeant de signe donc $I(1, \ln 2)$ est un point d'inflexion de (C).

### 3) a)

La tangente à (C) au point $I$ a pour équation : $T : y = f'(1)(x-1) + f(1)$ donc $T : y = 1(x-1) + \ln 2$ donc $T : y = x - 1 + \ln 2$

### 3) b)

$M(x,y) \in (O, \vec{i}) \cap T$ éq $\begin{cases} y = 0 \\ y = x - 1 + \ln 2 \end{cases}$ éq $\begin{cases} y = 0 \\ x = 1 - \ln 2 \end{cases}$ d'où $K(1-\ln 2, 0)$ est le point d'intersection de $T$ et l'axe des abscisses.

$M(x,y) \in (O, \vec{j}) \cap T$ éq $\begin{cases} x = 0 \\ y = x - 1 + \ln 2 \end{cases}$ éq $\begin{cases} x = 0 \\ y = -1 + \ln 2 \end{cases}$ d'où $E(0, -1+\ln 2)$ est le point d'intersection de $T$ et l'axe des ordonnées.

### 3) c)

> [Figure-1 : repère orthonormé avec la courbe $(C)$ de $f(x) = \ln(1+x^2)$ tracée en gras (croissante, passant par $O$ avec une tangente horizontale, par $I(1,\ln 2)$), la tangente $T : y = x - 1 + \ln 2$ tracée en trait fin coupant l'axe des abscisses en $K(1-\ln 2, 0)$ et l'axe des ordonnées en $E(0, \ln 2 - 1)$ ; la région délimitée par $(C)$, $T$ et les axes (triangle $OKE$ et zone entre courbe et tangente sur $[0,1]$) est hachurée en vert.]

### 4) a)

le triangle OKE est rectangle en O donc $L = \dfrac{OE \times OK}{2} = \dfrac{(1-\ln 2)|\ln 2 - 1|}{2} = \dfrac{(1-\ln 2)^2}{2}$

### 4) b)

Pour tout $x \in [0,1]$, $0 \leq x^2 \leq x$ donc $0 < 1 + x^2 \leq 1 + x$

D'où $\ln(1+x^2) \leq \ln(1+x)$ (car la fonction ln est croissante)

### 4) c)

Pour tout réel $x \geq 0$, $\dfrac{x}{1+x} = \dfrac{x+1-1}{1+x} = \dfrac{x+1}{1+x} - \dfrac{1}{1+x} = 1 - \dfrac{1}{1+x}$

### 4) d)

On pose $u(x) = \ln(1+x)$  $u'(x) = \dfrac{1}{1+x}$

$v'(x) = 1$  $v(x) = x$

Donc $\displaystyle\int_0^1 \ln(1+x)\,dx = \left[x \ln(1+x)\right]_0^1 - \int_0^1 \frac{x}{1+x}\,dx = \ln 2 - \int_0^1 \left(1 - \frac{1}{1+x}\right) dx$

$= \ln 2 - \left[x - \ln(1+x)\right]_0^1$

$= 2\ln 2 - 1$

### 4) e)

La courbe C étant au dessus de T sur l'intervalle $[0,1]$

donc $S = \displaystyle\int_0^1 \ln(1+x^2) - (x - 1 + \ln 2)\,dx$

D'autre part : pour tout $x \in [0,1]$

$\ln(1+x^2) \leq \ln(1+x)$ donc $\ln(1+x^2) - (x - 1 + \ln 2) \leq \ln(1+x) - (x - 1 + \ln 2)$

or les fonctions $x \mapsto \ln(1+x^2) - (x - 1 + \ln 2)$ et $x \mapsto \ln(1+x) - (x - 1 + \ln 2)$ sont continues sur $[0,1]$ donc $\displaystyle\int_0^1 \ln(1+x^2) - (x - 1 + \ln 2)\,dx \leq \int_0^1 \ln(1+x) - (x - 1 + \ln 2)\,dx$

donc $S \leq \displaystyle\int_0^1 \ln(1+x)\,dx - \left[\dfrac{1}{2}x^2 - x + x\ln 2\right]_0^1$

d'où $S \leq (2\ln 2 - 1) - \left(\dfrac{1}{2} - 1 + \ln 2\right)$ et par suite $S \leq \ln 2 - \dfrac{1}{2}$

On remarque graphiquement que $L \leq S$ donc $\dfrac{(1-\ln 2)^2}{2} \leq S \leq \ln 2 - \dfrac{1}{2}$

## Exercice 2 (4 points)

### 1) a)

$\text{dét}(M_\alpha) = \alpha \begin{vmatrix} -4 & 0 \\ 1 & -1 \end{vmatrix} - (-2\alpha)\begin{vmatrix} 2 & 2 \\ 1 & -1 \end{vmatrix} + 1\begin{vmatrix} 2 & 2 \\ -4 & 0 \end{vmatrix} = \alpha(4-0) + 2\alpha(-2-2) + (0+8)$

$= 4\alpha - 8\alpha + 8 = -4\alpha + 8$

### 1) b)

$M_\alpha$ n'est pas inversible si $\text{dét}(M_\alpha) = 0$ c'est-à-dire pour $\alpha = 2$

### 3) (système $(S)$ avec $C = M_2$)

$$C\begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 4 \\ -4 \\ -4 \end{pmatrix} \text{éq} \begin{pmatrix} 2 & 2 & 2 \\ -4 & -4 & 0 \\ 1 & 1 & -1 \end{pmatrix}\begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 4 \\ -4 \\ -4 \end{pmatrix} \text{éq} \begin{cases} 2x + 2y + 2z = 4 \\ -4x - 4y = -4 \\ x + y - z = -4 \end{cases} \text{éq} \begin{cases} x + y + z = 2 \\ x + y = 1 \\ x + y - z = -4 \end{cases}$$

D'après (1)-(2) on obtient $z = 1$ et d'après (2)-(3) on obtient $z = 5$ ce qui est impossible Donc $S_{\mathbb{R}^3} = \varnothing$

### 4) a)

$$A \times B = \begin{pmatrix} -2 & 2 & 2 \\ 4 & -4 & 0 \\ 1 & 1 & -1 \end{pmatrix}\begin{pmatrix} 1 & 1 & 2 \\ 1 & 0 & 2 \\ 2 & 1 & 0 \end{pmatrix} = \begin{pmatrix} -2{\times}1 + 2{\times}1 + 2{\times}2 & -2{\times}1 + 2{\times}0 + 2{\times}1 & (-2){\times}2 + 2{\times}2 + 2{\times}0 \\ 4{\times}1 + (-4){\times}1 + 0{\times}2 & 4{\times}1 + (-4){\times}0 + 0{\times}1 & 4{\times}2 + (-4){\times}2 + 0{\times}0 \\ 1{\times}1 + 1{\times}1 + (-1){\times}2 & 1{\times}1 + 1{\times}0 + (-1){\times}1 & 1{\times}2 + 1{\times}2 + (-1){\times}0 \end{pmatrix}$$

$$= \begin{pmatrix} 4 & 0 & 0 \\ 0 & 4 & 0 \\ 0 & 0 & 4 \end{pmatrix} = 4I$$

### 4) b)

$A \times B = 4I$ donc $A \times \dfrac{1}{4}B = I$ et par suite $A^{-1} = \dfrac{1}{4}B = \begin{pmatrix} \dfrac{1}{4} & \dfrac{1}{4} & \dfrac{1}{2} \\[2mm] \dfrac{1}{4} & 0 & \dfrac{1}{2} \\[2mm] \dfrac{1}{2} & \dfrac{1}{4} & 0 \end{pmatrix}$

### 4) c)

$$A\begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 4 \\ -4 \\ -4 \end{pmatrix} \text{éq} \cdot A^{-1} \times A\begin{pmatrix} x \\ y \\ z \end{pmatrix} = A^{-1}\begin{pmatrix} 4 \\ -4 \\ -4 \end{pmatrix} \text{éq} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \frac{1}{4}B\begin{pmatrix} 4 \\ -4 \\ -4 \end{pmatrix}$$

$$\text{éq} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} \dfrac{1}{4} & \dfrac{1}{4} & \dfrac{1}{2} \\[2mm] \dfrac{1}{4} & 0 & \dfrac{1}{2} \\[2mm] \dfrac{1}{2} & \dfrac{1}{4} & 0 \end{pmatrix} \times \begin{pmatrix} 4 \\ -4 \\ -4 \end{pmatrix} \text{éq} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} \dfrac{1}{4}{\times}4 + \dfrac{1}{4}{\times}(-4) + \dfrac{1}{2}{\times}(-4) \\[1mm] \dfrac{1}{4}{\times}4 + 0{\times}(-4) + \dfrac{1}{2}{\times}(-4) \\[1mm] \dfrac{1}{2}{\times}4 + \dfrac{1}{4}{\times}(-4) + 0{\times}(-4) \end{pmatrix} = \begin{pmatrix} -2 \\ -1 \\ 1 \end{pmatrix} \quad \text{d'où } S_{\mathbb{R}^3} = \left\{(-2, -1, 1)\right\}$$

## Exercice 3 (4 points)

### 1) a)

Pour $n = 0$, $0 \leq u_0 = 1 \leq 1$ vrai

Soit $n \geq 0$ supposons que $0 \leq u_n \leq 1$ et montrons que $0 \leq u_{n+1} \leq 1$.

On a $0 \leq u_n \leq 1$ donc $1 \leq 1 + u_n \leq 2$ d'où $1 \leq \sqrt{1+u_n} \leq \sqrt{2}$ et par suite $1 - 1 \leq \sqrt{1+u_n} - 1 \leq \sqrt{2} - 1$ d'où

$0 \leq u_{n+1} \leq \sqrt{2} - 1 \leq 1$

Conclusion : Pour tout entier naturel n : $0 \leq u_n \leq 1$

### 1) b)

Pour tout entier naturel n : $u_{n+1} - u_n = \sqrt{1+u_n} - 1 - u_n = \sqrt{1+u_n}\left(1 - \sqrt{1+u_n}\right)$

On a : $u_n \geq 0$ donc $\sqrt{1+u_n} \geq 1$ d'où $1 - \sqrt{1+u_n} \leq 0$ et par suite $u_{n+1} \leq u_n$

Ainsi la suite $(u_n)$ est décroissante.

### 1) c)

$(u_n)$ est décroissante et minorée par 0 donc elle converge vers un réel $l \in [0,1]$

On a : $u_{n+1} = f(u_n)$ avec $f(x) = \sqrt{1+x} - 1$

$(u_n)$ converge vers $l \in [0,1]$

$f$ est continue sur $[-1, +\infty[$ et en particulier en $l$

donc $l$ est solution de l'équation $f(l) = l$

$f(l) = l$ éq $\sqrt{1+l} - 1 = l$ éq $\sqrt{1+l} = l + 1$ éq $\sqrt{1+l}(1 - \sqrt{1+l}) = 0$ éq $\sqrt{1+l} = 1$ éq $1 + l = 0$ éq $l = 0$

### 2) a)

Pour tout entier naturel n, $v_{n+1} = \ln(1 + u_{n+1}) = \ln\left(\sqrt{1+u_n}\right) = \dfrac{1}{2}\ln(1+u_n) = \dfrac{1}{2}v_n$

Donc $(v_n)$ est géométrique de raison $\dfrac{1}{2}$ et de premier terme $v_0 = \ln(1+u_0) = \ln 2$

### 2) b)

Pour tout entier naturel n, $v_n = \left(\dfrac{1}{2}\right)^n \ln 2 = \dfrac{\ln 2}{2^n}$

On a $v_n = \ln(1+u_n)$ éq $1 + u_n = e^{v_n}$ éq $u_n = e^{\frac{\ln 2}{2^n}} - 1$

## Exercice 4 (5,5 points)

### 1) a)

$(2 - 2i)^2 = 4 - 4 - 8i = -8i$

### 1) b)

$\Delta = (2+8i)^2 + 60 - 40i = -8i = (2-2i)^2$

donc $z' = \dfrac{2+8i - 2 + 2i}{2} = 5i$ et $z'' = \dfrac{2+8i + 2 - 2i}{2} = 2 + 3i$

$S_{\mathbb{C}} = \{5i, 2+3i\}$

### 2) a)

$(z_B - z_A)\overline{(z_C - z_A)} = (-3-3i)(-2-2i) = 6 + 6i + 6i - 6 = 12i$

### 2) b)

$(z_B - z_A)\overline{(z_C - z_A)}$ est imaginaire pur donc les vecteurs $\overrightarrow{AB}$ et $\overrightarrow{AC}$ sont orthogonaux par suite le triangle ABC est rectangle en A.

### 3) a)

$(z_M - z_A)\overline{(z_N - z_A)} = (x - 2 - 3i)(-iy - 2 + 3i) = (-2x - 3y + 13) + i(-xy + 3x + 2y)$

### 3) b)

Les points A, M et N sont deux à deux distincts donc $(-2x-3y+13) + i(-xy+3x+2y) \neq 0$

Deuxième méthode :

Supposons qu'il existe un couple de réels $(x, y)$ tel que

$(-2x-3y+13) + i(-xy+3x+2y) = 0$

$(-2x-3y+13) + i(-xy+3x+2y) = 0 \cdot \text{éq} \begin{cases} -2x - 3y + 13 = 0 \\ -xy + 3x + 2y = 0 \end{cases} \text{éq} \begin{cases} y = \dfrac{13-2x}{3} \\ 3x + y(2-x) = 0 \end{cases} \quad (**)$

L'équation (**) devient $3x + \dfrac{13-2x}{3}(2-x) = 0$ ou encore $2x^2 - 8x + 26 = 0$ qui a pour discriminant $\Delta < 0$, donc x n'existe pas.

Conclusion : $(-2x-3y+13) + i(-xy+3x+2y) \neq 0$

### 3) c)

AMN est rectangle en A si et seulement si $(z_M - z_A)\overline{(z_N - z_A)}$ est imaginaire pur

ce qui équivaut à $-2x - 3y + 13 = 0$ (on a : $-xy + 3x + 2y \neq 0$ d'après b))

### 4) a)

Le triangle ABC est rectangle en A donc pour $x = -1$ et $y = 5$ le couple $(-1,5)$ est une solution de (E).

### 4) b)

On a $2x + 3y = 13$ éq $2x + 3y = 2 \times (-1) + 3 \times 5$ éq $2(x+1) = 3(5-y)$ (*)

donc 2 divise $3(5-y)$ or $2 \wedge 3 = 1$ donc d'après le lemme de Gauss, 2 divise $(5-y)$

donc $5 - y = 2k$ ; $k \in \mathbb{Z}$ d'où $y = 5 - 2k$.

D'après (*) on a $2(x+1) = 3(2k)$ sig $x = 3k - 1$ ; $k \in \mathbb{Z}$

Réciproquement, pour $(x, y) = (-1+3k, 5-2k)$ on a $2(-1+3k) + 3(5-2k) = 13$

Donc $S_{\mathbb{Z}^2} = \left\{(-1+3k, 5-2k) ; \text{avec } k \in \mathbb{Z}\right\}$.

**Ou bien directement** : comme $(-1,5)$ est une solution particulière de (E) alors l'ensemble des solutions de (E) est : $S_{\mathbb{Z}^2} = \left\{(-3k-1, 5+2k) \text{ avec } k \in \mathbb{Z}\right\}$

### 4) c)

AMN est rectangle en A si et seulement si $2x + 3y = 13$ éq $(x, y) = (-1+3k, 5-2k)$ ; ($k \in \mathbb{Z}$)

si de plus $-4 \leq x \leq 4$ alors $-4 \leq -1 + 3k \leq 4$ sig $-1 \leq k \leq \dfrac{5}{3}$, donc $k \in \{-1, 0, 1\}$

Par suite $(x, y) \in \left\{(-4,7), (-1,5), (2,3)\right\}$

Ainsi AMN est rectangle en A (et $-4 \leq x \leq 4$) pour :

$[M(-4)$ et $N(7i)]$, pour $[M(-1)$ et $N(5i)]$ et pour $[M(2)$ et $N(3i)]$
