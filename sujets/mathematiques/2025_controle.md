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

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Correction : Examen du
> baccalauréat 2025, Session de contrôle »). Barème et rédaction d'origine conservés, y compris
> les coquilles d'impression. Les figures sont décrites en `> [Figure-N : ...]`.

## Exercice 1 (5 points)

**1) a)** $(8-4i)^2 = 8^2 - 2\times 8\times(4i) + (4i)^2 = 64 - 64i - 16 = 48 - 64i$

**b)** $\Delta = b^2 - 4ac = 4^2 - 4(1)(-8+16i) = 16 - 4(-8+16i) = 16 + 32 - 64i = 48 - 64i = (8-4i)^2$.

Une racine carrée de $\Delta$ est $\delta = 8-4i$. Les solutions de l'équation $(E)$ sont :

$$z_1 = \frac{-b-\delta}{2a} = \frac{-4-(8-4i)}{2} = \frac{-4-8+4i}{2} = \frac{-12+4i}{2} = -6+2i$$

$$z_2 = \frac{-b+\delta}{2a} = \frac{-4+(8-4i)}{2} = \frac{4-4i}{2} = 2-2i$$

> **$S_{\mathbb{C}} = \{-6+2i \;,\; 2-2i\}$.**

**2) a)** $(-2)^3 + 6(-2)^2 + 16i(-2) - 16 + 32i = -8 + 24 - 16 - 32i + 32i = 16 - 16 = 0$.

Donc, $-2$ est une solution de $(E')$.

**b)** $(z+2)(z^2+4z-8+16i) = (z^3+4z^2-8z+16iz) + (2z^2+8z-16+32i) = z^3 + (4+2)z^2 + (-8+8)z + 16iz - 16 + 32i = z^3 + 6z^2 + 16iz - 16 + 32i$

**c)** L'équation $(E') \iff (z+2)(z^2+4z-8+16i) = 0$.

- $z+2 = 0 \iff z = -2$.
- $z^2+4z-8+16i = 0 \iff z = -6+2i$ ou $z = 2-2i$.

> **$S_{\mathbb{C}} = \{-2, -6+2i \;,\; 2-2i\}$.**

**3) a)** $\overrightarrow{AB} = z_B - z_A = (4+2i) - (2-2i) = 2+4i$ et $\overrightarrow{AC} = z_C - z_A = (-6+2i) - (2-2i) = -8+4i$. Donc :

$(z_B - z_A)(\overline{z_C - z_A}) = (2+4i)(\overline{-8+4i}) = (2+4i)(-8-4i) = 2(-8) + 2(-4i) + 4i(-8) + 4i(-4i) = -16 - 8i - 32i - 16i^2 = -16 - 40i + 16 = -40i \in i\mathbb{R}$, donc les vecteurs $\overrightarrow{AB}$ et $\overrightarrow{AC}$ sont orthogonaux.

> **Le triangle ABC est rectangle en A.**

**b)** K est le milieu du segment $[BD]$ : $z_K = \dfrac{z_B+z_D}{2} \implies 2z_K = z_B + z_D \implies z_D = 2z_K - z_B = 2(-2) - (4+2i) = -4-4-2i = -8-2i$

> **$z_D = -8-2i$.**

**c)** $\overrightarrow{AB} = 2+4i$ et $\overrightarrow{DC} = z_C - z_D = (-6+2i) - (-8-2i) = 2+4i = \overrightarrow{AB}$

$\overrightarrow{AB} = \overrightarrow{DC}$, donc ABCD est un parallélogramme. De plus $\overrightarrow{AB} \perp \overrightarrow{AC}$.

$$\text{Aire}(ABCD) = AB \times AC = |z_B - z_A| \times |z_C - z_A| = |2+4i| \times |-8+4i| = \sqrt{20} \times \sqrt{80} = 40$$

> **Aire$(ABCD) = 40$**

## Exercice 2 (4 points)

**1)** $\text{Card}(\Omega) = C_6^2 = 15$. Le nombre de cas favorables à l'événement A (PGCD $= 1$) :

$$\text{Card}(A) = 2\ (2{,}3) + 2\ (2{,}9) + 2\ (4{,}3) + 2\ (4{,}9) = 8$$

donc : $p(A) = \dfrac{\text{Card}(A)}{\text{Card}(\Omega)} = \dfrac{8}{15}$

**2) a)** L'événement $\{X = 2\}$ correspond à tirer deux boules dont le PGCD est 2. Les cas favorables sont : $(2,2)$ et $(2,4)$.

- Nombre de façons de tirer $(2,2)$ : $C_2^2 = 1$.
- Nombre de façons de tirer une boule 2 et une boule 4 : $C_2^1 \times C_2^1 = 2 \times 2 = 4$.

Le nombre de cas favorables à $\{X = 2\}$ est $1 + 4 = 5$.

donc : $p(X = 2) = \dfrac{5}{15} = \dfrac{1}{3}$

**b)** Les valeurs possibles pour X sont les PGCD possibles : 1, 2, 3, 4.

- $p(X = 1) = p(A) = \dfrac{8}{15}$.
- $p(X = 2) = \dfrac{1}{3} = \dfrac{5}{15}$.
- $\{X = 3\}$ : correspond $(3{,}9)$. Il y a $C_1^1 \times C_1^1 = 1$ façon de tirer $(3{,}9)$. Donc $p(X = 3) = \dfrac{1}{15}$.
- $\{X = 4\}$ : correspond à $(4,4)$. Il y a $C_2^2 = 1$ façon de tirer $(4,4)$. Donc $p(X = 4) = \dfrac{1}{15}$.

Le tableau complété est :

| $x_i$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $p(X = x_i)$ | $\frac{8}{15}$ | $\frac{5}{15} = \frac{1}{3}$ | $\frac{1}{15}$ | $\frac{1}{15}$ |

**3) a)** La probabilité de succès est $p = p(A) = \frac{8}{15}$. La probabilité d'échec est $q = 1 - p = 1 - \frac{8}{15} = \frac{7}{15}$. Donc, la probabilité $p_n$ est :

$$p_n = 1 - P(\text{aucun succès}) = 1 - q^n = 1 - \left(\frac{7}{15}\right)^n$$

**b)** $p_{n+1} - p_n = \left(1 - \left(\frac{7}{15}\right)^{n+1}\right) - \left(1 - \left(\frac{7}{15}\right)^{n}\right) = -\left(\frac{7}{15}\right)^{n+1} + \left(\frac{7}{15}\right)^{n} = \left(\frac{7}{15}\right)^{n}\left(1 - \frac{7}{15}\right) = \left(\frac{7}{15}\right)^{n}\left(\frac{8}{15}\right) \geq 0$

$p_{n+1} - p_n \geq 0 \implies p_{n+1} \geq p_n$.

**c)** $\displaystyle\lim_{n\to+\infty} p_n = \lim_{n\to+\infty}\left(1 - \left(\frac{7}{15}\right)^{n}\right) = 1 - 0 = 1$. Car $-1 < \frac{7}{15} < 1$, par suite $\displaystyle\lim_{n\to+\infty}\left(\frac{7}{15}\right)^{n} = 0$.

**d)** $1 - \left(\frac{7}{15}\right)^{n} \geq 0{,}999 \iff -\left(\frac{7}{15}\right)^{n} \geq 0{,}999 - 1 \iff -\left(\frac{7}{15}\right)^{n} \geq -0{,}001 \iff \left(\frac{7}{15}\right)^{n} \leq 0{,}001$.

$\ln\left(\left(\frac{7}{15}\right)^{n}\right) \leq \ln(0{,}001) \iff n\ln\left(\frac{7}{15}\right) \leq \ln(10^{-3}) \iff n\ln\left(\frac{7}{15}\right) \leq -3\ln(10) \iff n \geq \frac{-3\ln(10)}{\ln(7/15)} \approx 9.063$

Le plus petit entier satisfaisant cette condition est $n = 10$.

> **Le plus petit entier naturel n pour que $p_n \geq 0{,}999$ est 10.**

## Exercice 3 (5 points)

### Partie I

**1) a)** $\det(A) = \begin{vmatrix} 2 & 1 & 1 \ -1 & 0 & 1 \ 101 & 10 & -111 \end{vmatrix} = -40$

> **Puisque $\det(A) = -40 \neq 0$, la matrice A est inversible.**

**b)** $A \times B = \begin{pmatrix} 2 & 1 & 1 \ -1 & 0 & 1 \ 101 & 10 & -111 \end{pmatrix} \times \begin{pmatrix} 10 & -121 & -1 \ 10 & 323 & 3 \ 10 & -81 & -1 \end{pmatrix} = \begin{pmatrix} 40 & 0 & 0 \ 0 & 40 & 0 \ 0 & 0 & 40 \end{pmatrix} = 40 \times I_3$.

On a : $A \times B = 40 \cdot I_3 \implies A \times \left(\frac{1}{40}B\right) = I_3$

> **On en déduit que $A^{-1} = \frac{1}{40}B$.**

**2) a)** Le système (S) s'écrit $A \times X = Y$ avec :

$$A = \begin{pmatrix} 2 & 1 & 1 \ -1 & 0 & 1 \ 101 & 10 & -111 \end{pmatrix}, \quad X = \begin{pmatrix} x \ y \ z \end{pmatrix}, \quad Y = \begin{pmatrix} 9 \ 3 \ -353 \end{pmatrix}$$

**b)** $A \times X = Y \iff X = A^{-1}Y = \frac{1}{40}BY = \frac{1}{40}\begin{pmatrix} 10 & -121 & -1 \ 10 & 323 & 3 \ 10 & -81 & -1 \end{pmatrix} \times \begin{pmatrix} 9 \ 3 \ -353 \end{pmatrix} = \begin{pmatrix} 2 \ 0 \ 5 \end{pmatrix}$

$$X = \begin{pmatrix} x \ y \ z \end{pmatrix} = \begin{pmatrix} 2 \ 0 \ 5 \end{pmatrix}$$

> **La solution du système (S) est $(x, y, z) = (2, 0, 5)$.**

### Partie II

**1)** La décomposition en base 10 est :

$N = a \times 10^3 + b \times 10^2 + a \times 10^1 + c \times 10^0 = 1000a + 100b + 10a + c = 1010a + 100b + c$

**2) a)** $N = 1010a + 100b + c$. $N_1 = abca = 1000a + 100b + 10c + a = 1001a + 100b + 10c$.

La condition est $N_1 = N + 27$.

$$1001a + 100b + 10c = (1010a + 100b + c) + 27$$
$$1001a + 10c = 1010a + c + 27$$
$$9c - 9a = 27$$
$$c - a = 3 \implies -a + c = 3$$

**b)** $N_2 = caba = 1000c + 100a + 10b + a = 1000c + 101a + 10b$.

La condition est $N_2 = N + 3177$.

$$1000c + 101a + 10b = (1010a + 100b + c) + 3177$$
$$999c - 909a - 90b = 3177$$

Divisons toute l'équation par -9 pour simplifier :

$$\frac{-909a}{-9} + \frac{-90b}{-9} + \frac{999c}{-9} = \frac{3177}{-9}$$
$$101a + 10b - 111c = -353$$

**c)**

- **Condition 1 :** $a+b+a+c = 9 \implies \mathbf{2a + b + c = 9}$.
- **Condition 2 :** $\mathbf{-a + c = 3}$.
- **Condition 3 :** $\mathbf{101a + 10b - 111c = -353}$.

Le système formé par ces trois équations est : $\begin{cases} 2a + b + c = 9 \ -a + 0b + c = 3 \ 101a + 10b - 111c = -353 \end{cases}$. C'est exactement le système (S) avec les inconnues $(a, b, c)$ au lieu de $(x, y, z)$.

**d)** Puisque le triplet $(a, b, c)$ est la solution du système (S), d'après la question I.2.b), on a : $(a, b, c) = (2, 0, 5)$. L' entier N est donc $N = abac = 2025$.

> **L'entier N cherché est 2025.**

## Exercice 4 (6 points)

**1) a)** $\displaystyle\lim_{x\to 0^+} f(x) = \lim_{x\to 0^+}(\ln x - x^3\ln x) = -\infty - 0 = -\infty$.

La courbe $\mathscr{C}$ admet une asymptote verticale d'équation $x = 0$ (l'axe des ordonnées).

**b)** $\displaystyle\lim_{x\to+\infty} f(x) = \lim_{x\to+\infty}(1-x^3)\ln x = (-\infty)\times(+\infty) = -\infty$

**c)** $\dfrac{f(x)}{x} = \dfrac{(1-x^3)\ln x}{x} = \dfrac{\ln x}{x} - \dfrac{x^3\ln x}

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Correction : Examen du
> baccalauréat 2025, Session de contrôle »). Barème et rédaction d'origine conservés, y compris
> les coquilles d'impression. Les figures sont décrites en `> [Figure-N : ...]`.

## Exercice 1 (5 points)

**1) a)** $(8-4i)^2 = 8^2 - 2\times 8\times(4i) + (4i)^2 = 64 - 64i - 16 = 48 - 64i$

**b)** $\Delta = b^2 - 4ac = 4^2 - 4(1)(-8+16i) = 16 - 4(-8+16i) = 16 + 32 - 64i = 48 - 64i = (8-4i)^2$.

Une racine carrée de $\Delta$ est $\delta = 8-4i$. Les solutions de l'équation $(E)$ sont :

$$z_1 = \frac{-b-\delta}{2a} = \frac{-4-(8-4i)}{2} = \frac{-4-8+4i}{2} = \frac{-12+4i}{2} = -6+2i$$

$$z_2 = \frac{-b+\delta}{2a} = \frac{-4+(8-4i)}{2} = \frac{4-4i}{2} = 2-2i$$

> **$S_{\mathbb{C}} = \{-6+2i \;,\; 2-2i\}$.**

**2) a)** $(-2)^3 + 6(-2)^2 + 16i(-2) - 16 + 32i = -8 + 24 - 16 - 32i + 32i = 16 - 16 = 0$.

Donc, $-2$ est une solution de $(E')$.

**b)** $(z+2)(z^2+4z-8+16i) = (z^3+4z^2-8z+16iz) + (2z^2+8z-16+32i) = z^3 + (4+2)z^2 + (-8+8)z + 16iz - 16 + 32i = z^3 + 6z^2 + 16iz - 16 + 32i$

**c)** L'équation $(E') \iff (z+2)(z^2+4z-8+16i) = 0$.

- $z+2 = 0 \iff z = -2$.
- $z^2+4z-8+16i = 0 \iff z = -6+2i$ ou $z = 2-2i$.

> **$S_{\mathbb{C}} = \{-2, -6+2i \;,\; 2-2i\}$.**

**3) a)** $\overrightarrow{AB} = z_B - z_A = (4+2i) - (2-2i) = 2+4i$ et $\overrightarrow{AC} = z_C - z_A = (-6+2i) - (2-2i) = -8+4i$. Donc :

$(z_B - z_A)(\overline{z_C - z_A}) = (2+4i)(\overline{-8+4i}) = (2+4i)(-8-4i) = 2(-8) + 2(-4i) + 4i(-8) + 4i(-4i) = -16 - 8i - 32i - 16i^2 = -16 - 40i + 16 = -40i \in i\mathbb{R}$, donc les vecteurs $\overrightarrow{AB}$ et $\overrightarrow{AC}$ sont orthogonaux.

> **Le triangle ABC est rectangle en A.**

**b)** K est le milieu du segment $[BD]$ : $z_K = \dfrac{z_B+z_D}{2} \implies 2z_K = z_B + z_D \implies z_D = 2z_K - z_B = 2(-2) - (4+2i) = -4-4-2i = -8-2i$

> **$z_D = -8-2i$.**

**c)** $\overrightarrow{AB} = 2+4i$ et $\overrightarrow{DC} = z_C - z_D = (-6+2i) - (-8-2i) = 2+4i = \overrightarrow{AB}$

$\overrightarrow{AB} = \overrightarrow{DC}$, donc ABCD est un parallélogramme. De plus $\overrightarrow{AB} \perp \overrightarrow{AC}$.

$$\text{Aire}(ABCD) = AB \times AC = |z_B - z_A| \times |z_C - z_A| = |2+4i| \times |-8+4i| = \sqrt{20} \times \sqrt{80} = 40$$

> **Aire$(ABCD) = 40$**

## Exercice 2 (4 points)

**1)** $\text{Card}(\Omega) = C_6^2 = 15$. Le nombre de cas favorables à l'événement A (PGCD $= 1$) :

$$\text{Card}(A) = 2\ (2{,}3) + 2\ (2{,}9) + 2\ (4{,}3) + 2\ (4{,}9) = 8$$

donc : $p(A) = \dfrac{\text{Card}(A)}{\text{Card}(\Omega)} = \dfrac{8}{15}$

**2) a)** L'événement $\{X = 2\}$ correspond à tirer deux boules dont le PGCD est 2. Les cas favorables sont : $(2,2)$ et $(2,4)$.

- Nombre de façons de tirer $(2,2)$ : $C_2^2 = 1$.
- Nombre de façons de tirer une boule 2 et une boule 4 : $C_2^1 \times C_2^1 = 2 \times 2 = 4$.

Le nombre de cas favorables à $\{X = 2\}$ est $1 + 4 = 5$.

donc : $p(X = 2) = \dfrac{5}{15} = \dfrac{1}{3}$

**b)** Les valeurs possibles pour X sont les PGCD possibles : 1, 2, 3, 4.

- $p(X = 1) = p(A) = \dfrac{8}{15}$.
- $p(X = 2) = \dfrac{1}{3} = \dfrac{5}{15}$.
- $\{X = 3\}$ : correspond $(3{,}9)$. Il y a $C_1^1 \times C_1^1 = 1$ façon de tirer $(3{,}9)$. Donc $p(X = 3) = \dfrac{1}{15}$.
- $\{X = 4\}$ : correspond à $(4,4)$. Il y a $C_2^2 = 1$ façon de tirer $(4,4)$. Donc $p(X = 4) = \dfrac{1}{15}$.

Le tableau complété est :

| $x_i$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $p(X = x_i)$ | $\frac{8}{15}$ | $\frac{5}{15} = \frac{1}{3}$ | $\frac{1}{15}$ | $\frac{1}{15}$ |

**3) a)** La probabilité de succès est $p = p(A) = \frac{8}{15}$. La probabilité d'échec est $q = 1 - p = 1 - \frac{8}{15} = \frac{7}{15}$. Donc, la probabilité $p_n$ est :

$$p_n = 1 - P(\text{aucun succès}) = 1 - q^n = 1 - \left(\frac{7}{15}\right)^n$$

**b)** $p_{n+1} - p_n = \left(1 - \left(\frac{7}{15}\right)^{n+1}\right) - \left(1 - \left(\frac{7}{15}\right)^{n}\right) = -\left(\frac{7}{15}\right)^{n+1} + \left(\frac{7}{15}\right)^{n} = \left(\frac{7}{15}\right)^{n}\left(1 - \frac{7}{15}\right) = \left(\frac{7}{15}\right)^{n}\left(\frac{8}{15}\right) \geq 0$

$p_{n+1} - p_n \geq 0 \implies p_{n+1} \geq p_n$.

**c)** $\displaystyle\lim_{n\to+\infty} p_n = \lim_{n\to+\infty}\left(1 - \left(\frac{7}{15}\right)^{n}\right) = 1 - 0 = 1$. Car $-1 < \frac{7}{15} < 1$, par suite $\displaystyle\lim_{n\to+\infty}\left(\frac{7}{15}\right)^{n} = 0$.

**d)** $1 - \left(\frac{7}{15}\right)^{n} \geq 0{,}999 \iff -\left(\frac{7}{15}\right)^{n} \geq 0{,}999 - 1 \iff -\left(\frac{7}{15}\right)^{n} \geq -0{,}001 \iff \left(\frac{7}{15}\right)^{n} \leq 0{,}001$.

$\ln\left(\left(\frac{7}{15}\right)^{n}\right) \leq \ln(0{,}001) \iff n\ln\left(\frac{7}{15}\right) \leq \ln(10^{-3}) \iff n\ln\left(\frac{7}{15}\right) \leq -3\ln(10) \iff n \geq \frac{-3\ln(10)}{\ln(7/15)} \approx 9.063$

Le plus petit entier satisfaisant cette condition est $n = 10$.

> **Le plus petit entier naturel n pour que $p_n \geq 0{,}999$ est 10.**

## Exercice 3 (5 points)

### Partie I

**1) a)** $\det(A) = \begin{vmatrix} 2 & 1 & 1 \\ -1 & 0 & 1 \\ 101 & 10 & -111 \end{vmatrix} = -40$

> **Puisque $\det(A) = -40 \neq 0$, la matrice A est inversible.**

**b)** $A \times B = \begin{pmatrix} 2 & 1 & 1 \\ -1 & 0 & 1 \\ 101 & 10 & -111 \end{pmatrix} \times \begin{pmatrix} 10 & -121 & -1 \\ 10 & 323 & 3 \\ 10 & -81 & -1 \end{pmatrix} = \begin{pmatrix} 40 & 0 & 0 \\ 0 & 40 & 0 \\ 0 & 0 & 40 \end{pmatrix} = 40 \times I_3$.

On a : $A \times B = 40 \cdot I_3 \implies A \times \left(\frac{1}{40}B\right) = I_3$

> **On en déduit que $A^{-1} = \frac{1}{40}B$.**

**2) a)** Le système (S) s'écrit $A \times X = Y$ avec :

$$A = \begin{pmatrix} 2 & 1 & 1 \\ -1 & 0 & 1 \\ 101 & 10 & -111 \end{pmatrix}, \quad X = \begin{pmatrix} x \\ y \\ z \end{pmatrix}, \quad Y = \begin{pmatrix} 9 \\ 3 \\ -353 \end{pmatrix}$$

**b)** $A \times X = Y \iff X = A^{-1}Y = \frac{1}{40}BY = \frac{1}{40}\begin{pmatrix} 10 & -121 & -1 \\ 10 & 323 & 3 \\ 10 & -81 & -1 \end{pmatrix} \times \begin{pmatrix} 9 \\ 3 \\ -353 \end{pmatrix} = \begin{pmatrix} 2 \\ 0 \\ 5 \end{pmatrix}$

$$X = \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 2 \\ 0 \\ 5 \end{pmatrix}$$

> **La solution du système (S) est $(x, y, z) = (2, 0, 5)$.**

### Partie II

**1)** La décomposition en base 10 est :

$N = a \times 10^3 + b \times 10^2 + a \times 10^1 + c \times 10^0 = 1000a + 100b + 10a + c = 1010a + 100b + c$

**2) a)** $N = 1010a + 100b + c$. $N_1 = abca = 1000a + 100b + 10c + a = 1001a + 100b + 10c$.

La condition est $N_1 = N + 27$.

$$1001a + 100b + 10c = (1010a + 100b + c) + 27$$
$$1001a + 10c = 1010a + c + 27$$
$$9c - 9a = 27$$
$$c - a = 3 \implies -a + c = 3$$

**b)** $N_2 = caba = 1000c + 100a + 10b + a = 1000c + 101a + 10b$.

La condition est $N_2 = N + 3177$.

$$1000c + 101a + 10b = (1010a + 100b + c) + 3177$$
$$999c - 909a - 90b = 3177$$

Divisons toute l'équation par -9 pour simplifier :

$$\frac{-909a}{-9} + \frac{-90b}{-9} + \frac{999c}{-9} = \frac{3177}{-9}$$
$$101a + 10b - 111c = -353$$

**c)**

- **Condition 1 :** $a+b+a+c = 9 \implies \mathbf{2a + b + c = 9}$.
- **Condition 2 :** $\mathbf{-a + c = 3}$.
- **Condition 3 :** $\mathbf{101a + 10b - 111c = -353}$.

Le système formé par ces trois équations est : $\begin{cases} 2a + b + c = 9 \\ -a + 0b + c = 3 \\ 101a + 10b - 111c = -353 \end{cases}$. C'est exactement le système (S) avec les inconnues $(a, b, c)$ au lieu de $(x, y, z)$.

**d)** Puisque le triplet $(a, b, c)$ est la solution du système (S), d'après la question I.2.b), on a : $(a, b, c) = (2, 0, 5)$. L' entier N est donc $N = abac = 2025$.

> **L'entier N cherché est 2025.**

## Exercice 4 (6 points)

**1) a)** $\displaystyle\lim_{x\to 0^+} f(x) = \lim_{x\to 0^+}(\ln x - x^3\ln x) = -\infty - 0 = -\infty$.

La courbe $\mathscr{C}$ admet une asymptote verticale d'équation $x = 0$ (l'axe des ordonnées).

**b)** $\displaystyle\lim_{x\to+\infty} f(x) = \lim_{x\to+\infty}(1-x^3)\ln x = (-\infty)\times(+\infty) = -\infty$

**c)** $\dfrac{f(x)}{x} = \dfrac{(1-x^3)\ln x}{x} = \dfrac{\ln x}{x} - \dfrac{x^3\ln x}{x} = \left(\dfrac{1}{x} - x^2\right)\ln x$

$$\lim_{x\to+\infty}\dfrac{f(x)}{x} = \lim_{x\to+\infty}\left(\dfrac{\ln x}{x} - x^2\ln x\right) = 0 - (+\infty) = -\infty$$

La courbe $\mathscr{C}$ admet une branche parabolique de direction (Oy) au voisinage de $+\infty$.

**2) a)** $f$ est dérivable sur $]0, +\infty[$,

$$f'(x) = (-3x^2)(\ln x) + (1-x^3)\left(\dfrac{1}{x}\right) = -3x^2\ln x + \dfrac{1-x^3}{x} = -3x^2\ln x - \dfrac{x^3-1}{x} = -\left(3x^2\ln x + \dfrac{x^3-1}{x}\right)$$

**b)** Sur l'intervalle $]0, +\infty[$ :

- $\ln x > 0 \iff x > 1$. • $\ln x < 0 \iff 0 < x < 1$. • $\ln x = 0 \iff x = 1$.
- $x^3 - 1 = (x-1)(x^2+x+1) > 0 \iff x > 1$ car $x^2+x+1 > 0$, $\forall x \in \mathbb{R}$.
- $x^3 - 1 = (x-1)(x^2+x+1) < 0 \iff x < 1 \iff 0 < x < 1$.
- $x^3 - 1 = 0 \iff x = 1$. Les expressions $x^3 - 1$ et $\ln x$ sont donc de même signe sur $]0, +\infty[$.

**c)** $f'(x) = -\left(3x^2\ln x + \dfrac{x^3-1}{x}\right) = -x^2\left(3\ln x + \dfrac{x^3-1}{x^3}\right)$.

- Si $x \in ]0, 1[$, $\ln x < 0$ et $x^3 - 1 < 0$. Alors $f'(x) > 0$.
- Si $x = 1$, $f'(1) = -3(1)^2\ln(1) - \frac{1^3-1}{1} = 0 + 0 = 0$.
- Si $x \in ]1, +\infty[$, $\ln x > 0$ et $x^3 - 1 > 0$. Alors $f'(x) < 0$.

**Conclusion :**

| $x$ | 0 | 1 | $+\infty$ |
|---|---|---|---|
| $f'(x)$ | ‖ | $+$ $0$ $-$ | |

**d)** $f(1) = (1 - 1^3)\ln(1) = 0$.

Tableau de variations :

| $x$ | 0 | | 1 | | $+\infty$ |
|---|---|---|---|---|---|
| $f'(x)$ | ‖ | $+$ | $0$ | $-$ | |
| $f(x)$ | ‖ | $\nearrow$ | $0$ | $\searrow$ | |
| | ‖ $-\infty$ | | | | $-\infty$ |

**3)** Voir graphique ci-dessous.

> [Figure-1 : repère orthonormé, unité 1. La courbe $(\mathscr{C})$ (en bleu) est définie sur $]0,+\infty[$ : elle part de $-\infty$ près de l'asymptote verticale $x = 0$ (droite rouge verticale en pointillé, notée $x=0$), croît jusqu'au maximum en $(1, 0)$ où elle coupe l'axe des abscisses avec une tangente horizontale (flèche rouge horizontale au point $(1,0)$), puis décroît vers $-\infty$ en passant par $(2, -2)$ environ et en descendant très raide vers $+\infty$. Graduations de 1 à 4 sur Ox, de $-5$ à $1$ sur Oy.]

**4) a)** Soit ● $u(x) = \ln x \implies u'(x) = \frac{1}{x}$ ● $v'(x) = 1 - x^3 \implies v(x) = x - \frac{x^4}{4}$

$$I = \int_1^e (1-x^3)\ln x\,dx = \left[\left(x - \frac{x^4}{4}\right)\ln x\right]_1^e - \int_1^e \frac{1}{x}\left(x - \frac{x^4}{4}\right)dx = \left(e - \frac{e^4}{4}\right)\ln e - \int_1^e\left(1 - \frac{x^3}{4}\right)dx =$$

$$\left(e - \frac{e^4}{4}\right)\times 1 - \left[x - \frac{1}{4}\frac{x^4}{4}\right]_1^e = e - \frac{e^4}{4} - \left(\left(e - \frac{e^4}{16}\right) - \left(1 - \frac{1}{16}\right)\right) = e - \frac{e^4}{4} - e - \frac{e^4}{16} - \frac{15}{16}$$

$$= e - \frac{e^4}{4} - e + \frac{e^4}{16} + \frac{15}{16} = \frac{-4e^4}{16} + \frac{e^4}{16} + \frac{15}{16} = \boxed{\dfrac{15}{16} - \dfrac{3}{16}e^4}$$

**b)** $\mathscr{A} = \int_1^e |f(x)|\,dx = \int_1^e -f(x)\,dx = -\int_1^e f(x)\,dx = -\left(\dfrac{15}{16} - \dfrac{3}{16}e^4\right) = \dfrac{3}{16}e^4 - \dfrac{15}{16}$ u.a.
