---
subject: Mathématiques
section: Sciences de l'informatique
year: 2025
session: Contrôle
---

# Exercice 1 (5 points)

**1)** On considère dans $\mathbb{C}$ l'équation $(E) : z^2 + 4z - 8 + 16i = 0$.

- a) Vérifier que $(8 - 4i)^2 = 48 - 64i$.
- b) Résoudre l'équation $(E)$.

**2)** On considère dans $\mathbb{C}$ l'équation $(E') : z^3 + 6z^2 + 16iz - 16 + 32i = 0$.

- a) Vérifier que $(-2)$ est une solution de $(E')$.
- b) Montrer que pour tout $z \in \mathbb{C}$ on a : $z^3 + 6z^2 + 16iz - 16 + 32i = (z + 2)\left(z^2 + 4z - 8 + 16i\right)$.
- c) Résoudre alors l'équation $(E')$.

**3)** Dans le plan complexe muni d'un repère orthonormé $(O, \vec{u}, \vec{v})$, on donne les points $A$, $B$, $C$ et $K$ d'affixes respectives $z_A = 2 - 2i$, $z_B = 4 + 2i$, $z_C = -6 + 2i$ et $z_K = -2$.

- a) Calculer $(z_B - z_A)\overline{(z_C - z_A)}$. En déduire que le triangle $ABC$ est rectangle en $A$.
- b) Déterminer l'affixe du point $D$ symétrique de $B$ par rapport à $K$.
- c) Montrer que $ABCD$ est un parallélogramme et calculer son aire.

# Exercice 2 (4 points)

Une urne contient six boules indiscernables au toucher numérotées : $2, 2, 4, 4, 3, 9$.

Une épreuve consiste à tirer au hasard et simultanément deux boules de l'urne.

**1)** On considère l'événement $A$ : « obtenir deux boules dont les numéros sont premiers entre eux ».

Montrer que $p(A) = \dfrac{8}{15}$.

**2)** Soit $X$ la variable aléatoire qui à chaque tirage associe le **PGCD** des deux numéros portés par les boules tirées.

- a) Montrer que $p(X = 2) = \dfrac{1}{3}$.
- b) Compléter le tableau suivant, donnant la loi de probabilité de $X$ :

| $x_i$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $p(X = x_i)$ | $\dfrac{8}{15}$ | $\dfrac{1}{3}$ |  |  |

**3)** On répète l'épreuve précédente $n$ fois de suite ($n \geq 2$) en remettant à chaque fois les deux boules tirées dans l'urne.

Soit $p_n$ la probabilité que l'événement $A$ soit réalisé au moins une fois.

- a) Montrer que $p_n = 1 - \left(\dfrac{7}{15}\right)^n$.
- b) Montrer que pour tout $n \geq 2$, $p_{n+1} \geq p_n$.
- c) Calculer $\lim\limits_{n \to +\infty} p_n$.
- d) Déterminer le plus petit entier naturel $n$ tel que $p_n \geq 0{,}999$.

# Exercice 3 (5 points)

**I.** On considère les matrices

$$A = \begin{pmatrix} 2 & 1 & 1 \\ -1 & 0 & 1 \\ 101 & 10 & -111 \end{pmatrix} \quad \text{et} \quad B = \begin{pmatrix} 10 & -121 & -1 \\ 10 & 323 & 3 \\ 10 & -81 & -1 \end{pmatrix}.$$

**1)**

- a) Calculer le déterminant de la matrice $A$. En déduire que $A$ est inversible. (On notera $A^{-1}$ la matrice inverse de $A$)
- b) Calculer $A \times B$. En déduire que $A^{-1} = \dfrac{1}{40}B$.

**2)** On considère le système $(S)$ :

$$(S):\ \begin{cases} 2x + y + z = 9 \\ -x + z = 3 \\ 101x + 10y - 111z = -353 \end{cases} \quad \text{où } x, y \text{ et } z \text{ sont des réels.}$$

- a) Écrire le système $(S)$ sous forme matricielle.
- b) Résoudre alors le système $(S)$.

**II.** Un entier naturel $N$ de quatre chiffres s'écrit $N = abac$ (en base 10) où $c$ désigne le chiffre des unités, $a$ est à la fois le chiffre des dizaines et le chiffre des milliers et $b$ celui des centaines.

**1)** Vérifier que $N = 1010a + 100b + c$.

**2)** L'entier $N$ vérifie les trois conditions suivantes :

- **Condition 1 :** La somme des quatre chiffres de $N$ est égale à $9$.
- **Condition 2 :** Le nombre $N_1 = abca$ obtenu en intervertissant le chiffre des unités avec celui des dizaines est égal à $N$ augmenté de $27$.
- **Condition 3 :** Si on écrit les chiffres de $N$ à l'envers (c'est-à-dire $caba$), on obtient un entier $N_2$ égal à $N$ augmenté de $3177$.

- a) Montrer que la **condition 2** se traduit par la relation : $-a + c = 3$.
- b) Montrer que la **condition 3** se traduit par la relation : $101a + 10b - 111c = -353$.
- c) Montrer que le triplet $(a, b, c)$ est solution du système $(S)$.
- d) Déterminer alors l'entier $N$.

# Exercice 4 (6 points)

Soit $f$ la fonction définie sur $]0, +\infty[$ par $f(x) = \left(1 - x^3\right)\ln x$ et $\mathscr{E}$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**1)**

- a) Calculer $\lim\limits_{x \to 0^+} f(x)$. Interpréter graphiquement le résultat.
- b) Calculer $\lim\limits_{x \to +\infty} f(x)$.
- c) Vérifier que pour tout $x > 0$,

$$\dfrac{f(x)}{x} = \left(\dfrac{1}{x} - x^2\right)\ln x$$

  et calculer $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x}$. Interpréter graphiquement les résultats.

**2)**

- a) Montrer que pour tout $x > 0$, $f'(x) = -\left(3x^2\ln x + \dfrac{x^3 - 1}{x}\right)$.
- b) Montrer que $x^3 - 1$ et $\ln x$ ont le même signe sur $]0, +\infty[$.
- c) Déduire que le tableau de signe de $f'$ est le suivant :

| $x$ | $0$ | | $1$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f'(x)$ | ‖ | $+$ | $0$ | $-$ | |

- d) Dresser le tableau de variation de $f$.

**3)** Tracer la courbe $\mathscr{E}$.

**4)** Soit $\mathscr{A}$ l'aire, en unités d'aire, de la partie du plan limitée par la courbe $\mathscr{E}$, l'axe des abscisses et les droites d'équations $x = 1$ et $x = e$.

- a) À l'aide d'une intégration par parties, montrer que $\displaystyle\int_1^e f(x)\,dx = \dfrac{15}{16} - \dfrac{3}{16}e^4$.
- b) Déduire la valeur de $\mathscr{A}$.
