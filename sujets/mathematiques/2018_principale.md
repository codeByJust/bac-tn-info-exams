---
subject: Mathématiques
section: Sciences de l'informatique
year: 2018
session: Principale
---

# Exercice 1 (4 points)

**1)** Résoudre dans l'ensemble $\mathbb{C}$ des nombres complexes, l'équation

$$z^2 - (1 + i)z + i = 0$$

**2)**

- a) Montrer que pour tout $z$ non nul, $z + \dfrac{1}{z} = 1 \iff z^2 - z + 1 = 0$.
- b) Résoudre alors dans $\mathbb{C}$ les deux équations : $z + \dfrac{1}{z} = 1$ et $z + \dfrac{1}{z} = i$.

**3)** On considère le polynôme $P(z) = z^4 - (1 + i)z^3 + (2 + i)z^2 - (1 + i)z + 1$

- a) Vérifier que pour tout nombre complexe $z$ non nul, on a :

$$\dfrac{P(z)}{z^2} = \left(z + \dfrac{1}{z}\right)^2 - (1 + i)\left(z + \dfrac{1}{z}\right) + i$$

- b) Résoudre alors dans $\mathbb{C}$, en posant $Z = z + \dfrac{1}{z}$, l'équation $P(z) = 0$.

# Exercice 2 (4 points)

On considère les deux matrices suivantes :

$$A = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 1 & 1 \\ 1 & 1 & 1 \end{pmatrix} \quad \text{et} \quad B = I_3 + A, \text{ où } I_3 \text{ désigne la matrice unité d'ordre 3.}$$

**1)** Montrer que $A^2 = 3A$.

**2)**

- a) En développant, calculer les produits $(4I_3 - A) \times B$ et $B \times (4I_3 - A)$.
- b) En déduire que $B$ est inversible et déterminer $B^{-1}$.

**3)** On considère le système $(S)$ suivant :

$$(S):\ \begin{cases} 2x + y + z = 3 \\ x + 2y + z = -1 \\ x + y + 2z = 1 \end{cases} \text{ où } x, y \text{ et } z \text{ sont des nombres réels}$$

- a) Écrire $(S)$ sous la forme matricielle.
- b) Résoudre alors le système $(S)$.

# Exercice 3 (6 points)

On considère les deux suites d'entiers naturels $(x_n)$ et $(y_n)$ définies sur $\mathbb{N}$ par :

$$\begin{cases} x_0 = 5 & \text{et} & x_{n+1} = 3x_n - 2 \\ y_0 = 1 & \text{et} & y_{n+1} = 3y_n + 8 \end{cases}$$

**1)** On définit la suite $(u_n)$ par $u_n = x_n - 1$ pour tout $n \in \mathbb{N}$.

- a) Montrer que la suite $(u_n)$ est une suite géométrique dont on précisera le premier terme et la raison.
- b) En déduire que pour tout entier naturel $n$, $x_n = 4 \times 3^n + 1$.

**2)**

- a) Montrer que $PGCD(x_n, x_{n+1})$ divise $2$.
- b) En déduire que $PGCD(x_n, x_{n+1}) = 1$.

**3)**

- a) Montrer, par récurrence, que pour tout entier naturel $n$, $5x_n - 4y_n = 21$.
- b) En déduire l'expression de $y_n$ en fonction de $n$.
- c) Déterminer les valeurs possibles du $PGCD(x_n, y_n)$.

**4)**

- a) Donner, selon les valeurs de l'entier naturel $n$, le reste de la division euclidienne de $3^n$ par $7$.
- b) Montrer que si $n \equiv 5\ [6]$ alors $PGCD(x_n, y_n) = 7$.
- c) Déterminer $PGCD(x_{2018}, y_{2018})$.

# Exercice 4 (6 points)

Pour tout entier $n \in \mathbb{N}^*$, on considère la fonction $f_n : \mathbb{R} \to \mathbb{R}$ définie par $f_n(x) = e^{\frac{-x}{n}}$ et $C_n$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$ du plan.

**1)**

- a) Dresser le tableau des variations de $f_n$.
- b) Vérifier que toutes les courbes $C_n$ passent par le point $J(0, 1)$.
- c) Pour $n \in \mathbb{N}^*$, étudier la position relative de $C_n$ et $C_{n+1}$ sur chacun des intervalles $]-\infty, 0]$ et $[0, +\infty[$.

**2)** Dans la figure en annexe, on a construit les courbes $C_1$ et $C_3$ ainsi que la droite $\Delta : y = x$ dans le repère $(O, \vec{i}, \vec{j})$.

- a) Recopier puis compléter les phrases suivantes :
  - « la courbe tracée en trait interrompu est celle de ........... »
  - « la courbe tracée en trait continue est celle de ............. »
- b) Tracer alors dans le même repère la courbe $C_2$ de la fonction $f_2$.

**3)** On considère la fonction $g_n$ définie sur $[0, +\infty[$ par $g_n(x) = f_n(x) - x$.

- a) Étudier les variations de $g_n$.
- b) Montrer qu'il existe un seul réel $x_n \in \,]0, 1[$ tel que $g_n(x_n) = 0$.
- c) Vérifier que $x_n$ est l'abscisse du point d'intersection de la courbe $C_n$ de $f_n$ et la droite $\Delta$.
- d) Placer $x_1$, $x_2$ et $x_3$ sur l'axe des abscisses.

**4)**

- a) Montrer que $g_{n+1}(x_n) = e^{\frac{-x_n}{n+1}} - e^{\frac{-x_n}{n}}$.
- b) En déduire que $g_{n+1}(x_n) > g_{n+1}(x_{n+1})$, puis conclure que $(x_n)$ est croissante.
- c) Déduire que la suite $(x_n)$ est convergente et déterminer sa limite.

## Annexe (page 4/4) — à rendre avec la copie

[Graphique Annexe : repère orthonormé $(O, \vec{i}, \vec{j})$ sur quadrillage pointillé, gradué de $-7$ à $6$ sur l'axe des abscisses et de $-1$ à $9$ sur l'axe des ordonnées ; deux courbes tracées : l'une en trait continu (exponentielle décroissante $f_3$ : rapide croissance pour $x < -1$, passe par $(0, 1)$, décroît vers $0$ pour $x > 0$) et l'autre en trait interrompu, en deux branches : branche gauche décroissante vers $(0, 1)$ et branche droite croissante passant par l'origine (droite $y = x$ en tirets) ; les deux courbes passent par le point $J(0, 1)$ ; à compléter : tracer la courbe $C_2$ de $f_2$.]

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Correction de l'épreuve de
> mathématiques (bac Sciences de l'informatique) — Session principale 2018 »). Barème et rédaction
> d'origine conservés, y compris les coquilles d'impression. Les figures sont décrites en
> `> [Figure-N : ...]` ou reproduites en tableau GFM.

## Exercice 1 (4 points)

**1)** $z^2 - (1+i)z + i = 0$

$\Delta = (1+i)^2 - 4i = -2i = (1-i)^2$ donc $1-i$ est une racine carrée de $\Delta$.

$z_1 = \dfrac{1+i+1-i}{2} = 1$ \quad $z_2 = \dfrac{1+i-1+i}{2} = i$ \quad donc $S_{\mathbb{C}} = \{1,\,i\}$

**Autrement :**

$z_1 = 1$ est une solution apparente donc $z_1 = 1$, $z_2 = \dfrac{i}{1}$ est la deuxième solution

**2) a)** $z + \dfrac{1}{z} = 1 \iff \dfrac{z^2+1}{z} = 1 \iff z^2+1 = z \iff z^2 - z + 1 = 0$

**b)** $z + \dfrac{1}{z} = 1 \iff z^2 - z + 1 = 0$

$\Delta = 1 - 4 = -3 = (\sqrt{3}i)^2$ donc $\delta = i\sqrt{3}$ une racine carrée de $\Delta$

$z_1 = \dfrac{1}{2} - \dfrac{\sqrt{3}}{2}i$ \quad ; \quad $z_2 = \dfrac{1}{2} + \dfrac{\sqrt{3}}{2}i$ \quad $S_{\mathbb{C}} = \left\{\dfrac{1}{2} - \dfrac{\sqrt{3}}{2}i\,,\,\dfrac{1}{2} + \dfrac{\sqrt{3}}{2}i\right\}$

$z + \dfrac{1}{z} = i \iff z^2 + 1 = iz \iff z^2 - iz + 1 = 0$

$\Delta = (-i)^2 - 4 = -5 = (i\sqrt{5})^2$ donc $\delta = i\sqrt{5}$ une racine carrée de $\Delta$

$z_1 = \dfrac{i(1-\sqrt{5})}{2}$ \quad ; \quad $z_2 = \dfrac{i(1+\sqrt{5})}{2}$ \quad $S_{\mathbb{C}} = \left\{\dfrac{i(1-\sqrt{5})}{2}\,,\,\dfrac{i(1+\sqrt{5})}{2}\right\}$

**3) a)** $\left(z+\dfrac{1}{z}\right)^2 - (1+i)\left(z+\dfrac{1}{z}\right) + i = z^2 + \dfrac{1}{z^2} + 2 - (1+i)z - \dfrac{(1+i)}{z} + i$

$= \dfrac{z^4+1+2z^2-(1+i)z^3-(1+i)z+iz^2}{z^2}$

$= \dfrac{z^4-(1+i)z^3+(2+i)z^2-(1+i)z+1}{z^2} = \dfrac{p(z)}{z^2}$

**b)** $p(z) = 0$ , $z = 0$

$\dfrac{p(z)}{z^2} = 0 \iff \left(z+\dfrac{1}{z}\right)^2 - (1+i)\left(z+\dfrac{1}{z}\right) + i = 0$

On pose $Z = z+\dfrac{1}{z}$ ; $p(z) = 0 \iff Z^2 - (1+i)Z + i = 0$ et $Z = z+\dfrac{1}{z}$

$\iff Z = 1$ ou $Z = i$ et $Z = z+\dfrac{1}{z} \iff z+\dfrac{1}{z} = 1$ ou $z+\dfrac{1}{z} = i$

$\iff z = \dfrac{1}{2} - \dfrac{\sqrt{3}}{2}i$ ou $z = \dfrac{1}{2} + \dfrac{\sqrt{3}}{2}i$ ou $z = \left(\dfrac{1+\sqrt{5}}{2}\right)i$ ou $z = \left(\dfrac{1-\sqrt{5}}{2}\right)i$

$S_{\mathbb{C}} = \left\{\dfrac{1}{2} - \dfrac{\sqrt{3}}{2}i\,,\,\dfrac{1}{2} + \dfrac{\sqrt{3}}{2}i\,,\,\left(\dfrac{1-\sqrt{5}}{2}\right)i\,,\,\left(\dfrac{1+\sqrt{5}}{2}\right)i\right\}$

## Exercice 2 (4 points)

**1)** $A^2 = A\times A = \begin{pmatrix}1&1&1\\1&1&1\\1&1&1\end{pmatrix}\times\begin{pmatrix}1&1&1\\1&1&1\\1&1&1\end{pmatrix} = \begin{pmatrix}3&3&3\\3&3&3\\3&3&3\end{pmatrix} = 3A$

**2) a)** $\ast$) $(4I_3-A)\times B = (4I_3-A)(I_3+A) = 4I_3 + 4A - A - A^2 = 4I_3 + 3A - 3A + 4I_3 = 4I_3$

$\ast$) $B\times(4I_3-A) = (I_3+A)(4I_3-A) = 4I_3 - A + 4A - A^2 = 4I_3 + 3A - 3A + 4I_3$

**b)** On $B\times(4I_3-A) = 4I_3 \iff B\times\left(\dfrac{4I_3-A}{4}\right) = I_3 \iff B\times\left(I_3 - \dfrac{1}{4}A\right) = I_3$

donc $B$ est inversible et $B^{-1} = I_3 - \dfrac{1}{4}A$

**3) a)** $(s) : \begin{cases}2x+y+z=3\\x+2y+z=-1\\x+y+2z=1\end{cases} \iff \begin{pmatrix}2&1&1\\1&2&1\\1&1&2\end{pmatrix}\begin{pmatrix}x\\y\\z\end{pmatrix} = \begin{pmatrix}3\\-1\\1\end{pmatrix} \iff B\times\begin{pmatrix}x\\y\\z\end{pmatrix} = \begin{pmatrix}3\\-1\\1\end{pmatrix}$

**b)** $\begin{pmatrix}x\\y\\z\end{pmatrix} = B^{-1}\begin{pmatrix}3\\-1\\1\end{pmatrix} \iff x = \dfrac{9}{4}$ et $y = \dfrac{-7}{4}$ et $z = \dfrac{1}{4}$

$S_{\mathbb{R}^3} = \left\{\left(\dfrac{9}{4}\,,\,\dfrac{-7}{4}\,,\,\dfrac{1}{4}\right)\right\}$

## Exercice 3 (6 points)

**1) a)** $U_{n+1} = x_{n+1} - 1 = 3x_n - 2 - 1 = 3(x_n-1) = 3U_n$

$(U_n)$ est une suite géométrique de raison $q = 3$ et $1^{\text{er}}$ terme $U_0 = x_0 - 1 = 4$

**b)** $U_n = x_n - 1$ donc $x_n = U_n + 1 = 4\times 3^n + 1$

**2) a)** Soit $d = \operatorname{pgcd}(x_n, x_{n+1})$ donc $d$ divise $x_n$ et $x_{n+1}$ donc $d$ divise $3x_n - x_{n+1}$ donc $d$ divise $2$

**b)** $\operatorname{pgcd}(x_n, x_{n+1})$ divise $2$ donc $\operatorname{pgcd}(x_n, x_{n+1}) \in \{1,2\}$ Or $x_n = 4\times 3^n + 1$ est impair donc $\operatorname{pgcd}(x_n, x_{n+1}) = 1$

**3) a)** Pour $n = 0$ ; $5x_0 - 4y_0 = 21$

Soit $n \in \mathbb{N}$, supposons que $5x_n - 4y_n = 21$

Montrons que $5x_{n+1} - 4y_{n+1} = 21$

$5x_{n+1} - 4y_{n+1} = 5(3x_n-2) - 4(3y_n+8) = 15x_n - 10 - 12y_n - 32$

$= 3(5x_n - 4y_n) - 42 = 3\times 21 - 42 = 21$

**Conclusion :** pour tout $n \in \mathbb{N}$ $5x_n - 4y_n = 21$

**b)** On a $5x_n - 4y_n = 21$ donc $4y_n = 5x_n - 21$ donc $4y_n = 5(4\times 3^n+1) - 21$ donc $y_n = 5\times 3^n - 4$

**c)** Soit $d' = \operatorname{pgcd}(x_n, y_n)$ donc $d'$ divise $x_n$ et $y_n$ $d'$ divise $5x_n - 4y_n$ donc $d'$ divise $21$

$d' \in \{1,3,7,21\}$

**4) a)** Le reste de la division euclidienne de $3^n$ par $7$ est

$1$ si $n \equiv 0\,[6]$

$3$ si $n \equiv 1\,[6]$

$2$ si $n \equiv 2\,[6]$

$6$ si $n \equiv 3\,[6]$

$4$ si $n \equiv 4\,[6]$

$5$ si $n \equiv 5\,[6]$

**b)** si $n \equiv 5\,[6]$ alors $3^n \equiv 5\,[7]$ donc $4\times 3^n \equiv 6\,[7]$ donc $4\times 3^n + 1 \equiv 0\,[7]$ donc $x_n \equiv 0\,[7]$

si $n \equiv 5\,[6]$ alors $4\times 3^n \equiv 6\,[7]$ donc $5\times 3^n - 4 \equiv 0\,[7]$ donc $y_n \equiv 0\,[7]$

D'où $\operatorname{pgcd}(x_n, y_n) \in \{7,21\}$ or $x_n$ et $y_n$ ne sont pas divisibles par $3$ donc $\operatorname{pgcd}(x_n, y_n) = 7$

**c)** $2018 \equiv 2\,[6]$ car $2018 = 6\times 336 + 2$ alors $4\times 3^{2018} + 1 \equiv 4\times 2 + 1\,[7]$

donc $4\times 3^{2018} + 1 \equiv 2\,[7]$ donc $x_{2018} \equiv 2\,[7]$ donc $x_{2018}$ n'est pas divisible par $7$

$4\times 3^{2018} + 1 \equiv 1\,[3]$ et $x_{2018} = 4\times 3^{2018} + 1$ donc $x_{2018}$ n'est pas divisible par $3$

donc $\operatorname{pgcd}(x_{2018}, y_{2018}) \notin \{3,7,21\}$ or $\operatorname{pgcd}(x_{2018}, y_{2018}) \in \{1,3,7,21\}$

donc $\operatorname{pgcd}(x_{2018}, y_{2018}) = 1$

## Exercice 4 (6 points)

**1) a)** $f_n'(x) = -\dfrac{e^{-\frac{x}{n}}}{n}$ donc $f_n'(x) > 0$ pour tout réel $x$

$\lim\limits_{x \to +\infty} f_n(x) = 0$ \quad et \quad $\lim\limits_{x \to -\infty} f_n(x) = +\infty$

| $x$ | $-\infty$ | | $+\infty$ |
|---|---|---|---|
| $f'(x)$ | | $+$ | |
| $f(x)$ | $-\infty$ | ↗ | $+\infty$ |

> [Figure-1 : le corrigé imprime $f_n'(x) > 0$ et une fonction croissante de $-\infty$ à $+\infty$, alors que $f_n(x) = e^{-\frac{x}{n}}$ est décroissante ($f_n' < 0$) ; le tableau est reproduit tel quel.]

**b)** $f(0) = e^{-\frac{0}{n}} = 1$ donc $C_n$ passe par $J(0,1)$

**c)** $n+1 > n$ donc $\dfrac{1}{n} > \dfrac{1}{n+1}$ donc $-\dfrac{1}{n} < -\dfrac{1}{n+1}$

donc si $x \in [0,+\infty[$ alors $-\dfrac{x}{n} < -\dfrac{x}{n+1}$ et $f_n(x) < f_{n+1}(x)$ et $C_n$ est au dessous de $C_{n+1}$

donc si $x \in \left]-\infty,0\right]$ alors $-\dfrac{x}{n} > -\dfrac{x}{n+1}$ et $f_n(x) > f_{n+1}(x)$ et $C_n$ est au dessus de $C_{n+1}$

La courbe tracée en trait interrompu celle de $C_3$

La courbe tracée en trait continu celle de $C_1$

**3) a)** $g_n'(x) = -\dfrac{e^{-\frac{x}{n}}}{n} - 1$ pour tout réel positif $x$ donc $g_n'(x) < 0$

$\lim\limits_{x \to +\infty} g_n(x) = -\infty$ \quad et \quad $\lim\limits_{x \to -\infty} g_n(x) = \lim\limits_{x \to -\infty} e^{-\frac{x}{n}} - x = \lim\limits_{x \to -\infty} x\left(-\dfrac{1}{n}\dfrac{e^{-\frac{x}{n}}}{\left(-\dfrac{x}{n}\right)} - 1\right) = +\infty$

| $x$ | $-\infty$ | | $+\infty$ |
|---|---|---|---|
| $g_n'(x)$ | | $-$ | |
| $g_n(x)$ | $+\infty$ | ↘ | $-\infty$ |

**b)** D'après la question précédente $g_n$ est une bijection de $\mathbb{R}$ sur $\mathbb{R}$ donc l'équation $g_n(x) = 0$ admet une solution unique, soit $x_n$ cette solution. $g_n(0) = 1$ et $g_n(1) = e^{-\frac{1}{n}} - 1$ or $-\dfrac{1}{n} < 0$ donc $e^{-\frac{1}{n}} < 1$ donc $g_n(0)\times g_n(1) < 0$ et par suite $x_n \in \,]0,1[$.

**c)** $g_n(x_n) = 0$ donc $f_n(x_n) = x_n$ donc $x_n$ est l'abscisse du point d'intersection de la courbe $C_n$ et la droite $\Delta : y = x$

**d)** Voir figure.

**4) a)** $g_{n+1}(x_n) = e^{-\frac{x_n}{n+1}} - x_n - \left(e^{-\frac{x_n}{n}} - x_n\right) = e^{-\frac{x_n}{n+1}} - x_n - e^{-\frac{x_n}{n}} + x_n = e^{-\frac{x_n}{n+1}} - e^{-\frac{x_n}{n}}$

**b)** $\dfrac{x_n}{n+1} < \dfrac{x_n}{n}$ donc $-\dfrac{x_n}{n+1} > -\dfrac{x_n}{n}$ donc $e^{-\frac{x_n}{n+1}} > e^{-\frac{x_n}{n}}$ donc $e^{-\frac{x_n}{n+1}} - e^{-\frac{x_n}{n}} > 0$

or $g_{n+1}(x_{n+1}) = 0$ et $g_{n+1}(x_n) = e^{-\frac{x_n}{n+1}} - e^{-\frac{x_n}{n}}$ donc $g_{n+1}(x_n) > g_{n+1}(x_{n+1})$

or $g_n$ est strictement décroissante donc $x_n < x_{n+1}$ donc $(x_n)$ est croissante

**c)** $(x_n)$ est croissante et majorée par $1$ donc $(x_n)$ est convergente, soit $\alpha$ cette limite

$0 < x_n < 1$ donc $0 < \dfrac{x_n}{n} < \dfrac{1}{n}$ donc $-\dfrac{1}{n} < -\dfrac{x_n}{n} < 0$ donc $\lim\limits_{x \to +\infty} -\dfrac{x_n}{n} = 0$ donc $\lim\limits_{x \to +\infty} e^{-\frac{x_n}{n}} = 1$

or $g_n(x_n) = 0$ donc $\lim\limits_{x \to +\infty} g_n(x_n) = 0$ donc $\lim\limits_{x \to +\infty} e^{-\frac{x_n}{n}} - x_n = 1$ donc $\alpha = 1$

> [Figure-2 : graphique (page 4/4) dans un repère orthonormé quadrillé, gradué de $-8$ à $11$ en abscisses et de $-3$ à $10$ en ordonnées. Trois courbes décroissantes : $C_1$ (vert), $C_2$ (rouge), $C_3$ (bleu), toutes passant par $J(0,1)$ et d'autant plus « resserrées » vers l'axe des abscisses que $n$ augmente ; la droite $\Delta : y = x$ (grise) traverse le repère en diagonale. Les points d'intersection avec $\Delta$ sont marqués $x_1$, $x_2$, $x_3$ sur l'axe des abscisses, avec $x_1 < x_2 < x_3$.]
