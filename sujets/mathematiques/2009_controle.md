---
subject: Mathématiques
section: Sciences de l'informatique
year: 2009
session: Contrôle
---

# Exercice 1 (4 points)

On considère les matrices

$$A = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 2 & 3 \\ 1 & 3 & 6 \end{pmatrix} \quad \text{et} \quad B = \begin{pmatrix} 3 & -2 & 1 \\ -3 & 3 & -1 \\ 1 & -1 & 0 \end{pmatrix}$$

**1)**

- a) Calculer $A \times B$.
- b) En déduire que $A$ est inversible et donner $A^{-1}$.

**2)**

- a) Soit $M(x) = \begin{pmatrix} 1 & 1 & 1 \\ 1 & x & 3 \\ 1 & 3 & 6 \end{pmatrix}$ où $x$ est un réel. Calculer le déterminant de $M(x)$.
- b) Donner les valeurs de $x$ pour lesquelles la matrice $M(x)$ n'est pas inversible.

**3)** Résoudre dans $\mathbb{R}^3$ le système

$$(S) : \begin{cases} x + y + z = 1 \\ x + 2y + 3z = 3 \\ x + 3y + 6z = 6 \end{cases}$$

# Exercice 2 (4 points)

**1)**

- a) Résoudre dans $\mathbb{C}$ l'équation $(E) : z^2 - 4z + 5 = 0$.
- b) Soient les points $A$ et $B$ d'affixes respectives $z_1 = 2 + i$ et $z_2 = 2 - i$.

  Placer $A$ et $B$ dans le plan complexe rapporté à un repère orthonormé $(O, \vec{u}, \vec{v})$.
- c) Montrer que le point $O$ est le centre du cercle circonscrit au triangle $OAB$.

**2)** On considère un nombre complexe $z$ tel que $|z| = 1$.

- a) Montrer que $z\bar{z} = 1$.
- b) On pose $w = \dfrac{1}{1 - z}$. Montrer que $w$ est un imaginaire pur.

# Exercice 3 (4 points)

On considère la suite $(u_n)$ définie sur $\mathbb{N}$ par

$$\begin{cases} u_0 = 2 \\ u_{n+1} = \dfrac{u_n}{1 + u_n}, \text{ pour tout } n \in \mathbb{N}. \end{cases}$$

**1)**

- a) Calculer $u_1$ et $u_2$.
- b) Montrer par récurrence que, pour tout $n \in \mathbb{N}$, $u_n = \dfrac{2}{2n + 1}$.

**2)** On considère la suite $(v_n)$ définie sur $\mathbb{N}$ par

$$\begin{cases} v_0 = 1 \\ v_{n+1} = \dfrac{v_n}{1 + v_n}, \text{ pour tout } n \in \mathbb{N}. \end{cases}$$

- a) Montrer par récurrence que, pour tout $n \in \mathbb{N}$, $v_n = \dfrac{1}{n + 1}$.
- b) Calculer $\lim\limits_{n \to +\infty} v_n$.
- c) Montrer que $u_n = 2v_n$ pour tout $n \in \mathbb{N}$.

# Exercice 4 (4 points)

Soit la fonction $f$ définie sur $\mathbb{R}$ par $f(x) = (1 - x)e^x$ et on désigne par $(\mathscr{C})$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**1)**

- a) Calculer $\lim\limits_{x \to -\infty} f(x)$ et $\lim\limits_{x \to +\infty} f(x)$.
- b) Montrer que pour tout $x \in \mathbb{R}$, $f'(x) = (2 - x)e^x$.
- c) Dresser le tableau de variation de $f$.

**2)**

- a) Montrer que pour tout $x \leq 0$, on a $f(x) \geq 0$ et que pour tout $x \geq 2$, on a $f(x) \leq 0$.
- b) Calculer l'aire de la partie du plan limitée par la courbe $(\mathscr{C})$, l'axe des abscisses et la droite d'équation $x = 2$.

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
