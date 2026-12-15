---
subject: Mathématiques
section: Sciences de l'informatique
year: 2010
session: Contrôle
---

# Exercice 1 (5 points)

**1)** Soient les matrices

$$A = \begin{pmatrix} 1 & 1 & 1 \\ 3 & 2 & 1 \\ 5 & 3 & 1 \end{pmatrix} \quad \text{et} \quad B = \begin{pmatrix} -1 & -2 & 1 \\ 2 & 2 & -1 \\ -1 & -1 & 0 \end{pmatrix}$$

- a) Calculer $A \times B$.
- b) En déduire que la matrice $A$ est inversible et donner $A^{-1}$.
- c) Résoudre dans $\mathbb{R}^3$ le système

  $$(S) : \begin{cases} x + y + z = 1 \\ 3x + 2y + z = 1 \\ 5x + 3y + z = 1 \end{cases}$$

**2)** On considère la fonction $f$ définie sur $\mathbb{R}$ par $f(x) = x + 2 + \dfrac{1}{x - 1}$ (où $x \neq 1$).

- a) Calculer le déterminant de la matrice

  $$M = \begin{pmatrix} f(x) & 1 \\ 1 & x - 1 \end{pmatrix}$$

- b) En déduire le signe de $f(x)$ pour tout réel $x$ différent de 1.

# Exercice 2 (6 points)

Soit $z$ un nombre complexe non nul.

**1)** On considère les points $A$, $B$ et $C$ d'affixes respectives $z$, $iz$ et $z^2$.

- a) Placer les points $A$, $B$ et $C$ pour $z = 2$.
- b) Montrer que si $A$ et $B$ sont symétriques par rapport à l'axe des réels alors $z$ est réel ou $z$ est imaginaire pur.
- c) Montrer que si $z$ est imaginaire pur alors les points $A$, $B$ et $C$ sont alignés.

**2)**

- a) Résoudre dans $\mathbb{C}$ l'équation $z^2 - 4z + 5 = 0$.
- b) On considère les points $M$ et $N$ d'affixes respectives $z$ et $z^2$.

  Montrer que si $M$ et $N$ sont symétriques par rapport à l'axe des réels alors $z$ est solution de l'équation $z^2 - 4z + 5 = 0$.

# Exercice 3 (4 points)

On considère la suite $U$ définie sur $\mathbb{N}$ par

$$\begin{cases} U_0 = 1 \\ U_{n+1} = \dfrac{1}{2}U_n + \dfrac{1}{2}, \text{ pour tout } n \in \mathbb{N}. \end{cases}$$

**1)**

- a) Calculer $U_1$ et $U_2$.
- b) Montrer par récurrence que, pour tout $n \in \mathbb{N}$, $U_n = 2 - \dfrac{1}{2^n}$.

**2)** On considère la suite $V$ définie sur $\mathbb{N}$ par

$$\begin{cases} V_0 = 1 \\ V_{n+1} = \dfrac{V_n}{1 + V_n}, \text{ pour tout } n \in \mathbb{N}. \end{cases}$$

- a) Calculer $V_1$ et $V_2$.
- b) Montrer par récurrence que, pour tout $n \in \mathbb{N}$, $V_n = \dfrac{1}{n + 1}$.
- c) En déduire $\lim\limits_{n \to +\infty} V_n$.

# Exercice 4 (5 points)

Soit $f$ la fonction définie sur $[0, +\infty[$ par $f(x) = xe^{-x}$ et on désigne par $(C)$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**1)**

- a) Calculer $\lim\limits_{x \to +\infty} f(x)$.
- b) Montrer que pour tout $x \in [0, +\infty[$, $f'(x) = (1 - x)e^{-x}$.
- c) Dresser le tableau de variation de $f$.

**2)**

- a) Soit $F$ la fonction définie sur $[0, +\infty[$ par $F(x) = -e^{-x}(x + 1)$. Montrer que $F$ est une primitive de $f$ sur $[0, +\infty[$.
- b) En déduire l'aire de la partie du plan limitée par la courbe $(C)$, l'axe des abscisses et les droites d'équations $x = 0$ et $x = 1$.
