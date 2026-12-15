---
subject: Mathématiques
section: Sciences de l'informatique
year: 2008
session: Contrôle
---

# Exercice 1 (4 points)

On considère le plan complexe muni d'un repère orthonormé $(O, \vec{u}, \vec{v})$.

**1)** On désigne par $A$, $B$, $C$ et $D$ les points d'affixes respectives $i$, $-i$, $1 - i$ et $1 + i$.

- a) Placer les points $A$, $B$, $C$ et $D$.
- b) Montrer que le quadrilatère $ABCD$ est un rectangle.

**2)** Pour tout point $M$ du plan d'affixe $z$ tel que $z = x + iy$ ($x$ et $y$ réels), on pose $f(z) = |z - i|^2 + |z + i|^2 + |z - (1 - i)|^2 + |z - (1 + i)|^2$.

- a) Montrer que $f(z) = 4(|z|^2 + |z - 1|^2 + 1)$.
- b) En déduire le minimum de $f$ et le point pour lequel ce minimum est atteint.

# Exercice 2 (5 points)

**1)** Soit $z = x + iy$ un nombre complexe. On considère l'équation $(E) : z^2 - 2\bar{z} + 1 = 0$.

- a) Montrer que $z$ solution de $(E)$ si et seulement si

  $$\begin{cases} x^2 - y^2 - 2x + 1 = 0, \\ 2xy + 2y = 0. \end{cases}$$

- b) Résoudre le système et en déduire les solutions de $(E)$.

**2)** Soit $f$ une fonction définie sur $\mathbb{R}$ par $f(x) = ax^3 + bx^2 + cx + d$ où $a$, $b$, $c$ et $d$ sont des réels tels que $f(-1) = 0$, $f(0) = 0$ et $f(1) = 0$.

- a) Montrer que $(x + 1)$, $x$ et $(x - 1)$ sont des facteurs de $f(x)$.
- b) En déduire l'expression de $f(x)$ en fonction de $a$.
- c) Calculer $f'(0)$ et $f'(1)$.

# Exercice 3 (3 points)

On considère la suite $(U_n)$ définie par $\begin{cases} U_0 = 0 \\ U_{n+1} = \dfrac{1}{2}U_n + \dfrac{1}{2}, \text{ pour tout } n \in \mathbb{N}. \end{cases}$

**1)**

- a) Calculer $U_1$ et $U_2$.
- b) Montrer par récurrence que, pour tout $n \in \mathbb{N}$, $U_n = 1 - \dfrac{1}{2^n}$.

**2)** On considère la suite $(V_n)$ définie par $\begin{cases} V_0 = 1 \\ V_{n+1} = \dfrac{V_n}{1 + V_n}, \text{ pour tout } n \in \mathbb{N}. \end{cases}$

- a) Calculer $V_1$ et $V_2$.
- b) Montrer par récurrence que, pour tout $n \in \mathbb{N}$, $V_n = \dfrac{1}{n + 1}$.
- c) En déduire $\lim\limits_{n \to +\infty} V_n$.

# Exercice 4 (4 points)

Soit la fonction $f$ définie sur $\mathbb{R}$ par $f(x) = (x - 1)e^x$ et on désigne par $(\mathscr{C})$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**1)**

- a) Calculer $\lim\limits_{x \to -\infty} f(x)$ et $\lim\limits_{x \to +\infty} f(x)$.
- b) Montrer que pour tout $x \in \mathbb{R}$, $f'(x) = (x + 1)e^x$.
- c) Dresser le tableau de variation de $f$.

**2)**

- a) Montrer que pour tout $x \leq 0$, on a $f(x) \leq 0$ et que pour tout $x \geq 2$, on a $f(x) \geq 0$.
- b) Calculer l'aire de la partie du plan limitée par la courbe $(\mathscr{C})$, l'axe des abscisses et les droites d'équations $x = 0$ et $x = 1$.

**3)** Tracer la courbe $(\mathscr{C})$.

# Exercice 5 (4 points)

Une urne contient 10 jetons indiscernables au toucher, dont 4 portent le numéro 0 et 6 portent le numéro 1. On tire successivement et sans remise 3 jetons.

**1)**

- a) Calculer la probabilité pour que le premier jeton tiré soit 0.
- b) Calculer la probabilité pour que le deuxième jeton tiré soit 0 sachant que le premier est 0.
- c) En déduire la probabilité pour que les trois jetons tirés soient 0.

**2)**

- a) Calculer la probabilité pour que les trois jetons tirés soient 1.
- b) Calculer la probabilité pour que parmi les trois jetons tirés il y en ait exactement deux 1 et un 0.
- c) En déduire la probabilité pour qu'il y ait au moins un 0 parmi les trois jetons tirés.
- d) Calculer la probabilité pour qu'il y ait exactement un 0 parmi les trois jetons tirés.
- e) Calculer la probabilité pour qu'il y ait exactement deux 0 parmi les trois jetons tirés.
- f) En déduire la probabilité pour qu'il y ait exactement trois 0 parmi les trois jetons tirés et comparer au résultat de 1) c).
