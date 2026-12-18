---
subject: Mathématiques
section: Sciences de l'informatique
year: 2022
session: Contrôle
---

# Exercice 1 : (4 points)

**1)** On considère dans $\mathbb{C}$ l'équation $(E) : z^2 - (5 + i)z + 8 + 4i = 0$.

- a) Vérifier que $(1 - 3i)^2 = -8 - 6i$.
- b) Résoudre l'équation $(E)$.

**2)** Le plan complexe est rapporté à un repère orthonormé $(O, \vec{u}, \vec{v})$. On considère les points $A$, $B$ et $C$ d'affixes respectives $z_A = 1 + i$, $z_B = 2 + 2i$ et $z_C = 3 - i$.

- a) Placer les points $A$, $B$ et $C$.
- b) Calculer $(z_A - z_C)\overline{(z_A - z_B)}$.
- c) Montrer que le triangle $ABC$ est rectangle.

**3)** Soit $D$ le point d'affixe $z_D = 1 - 3i$.

- a) Vérifier que $Aff\left(\overrightarrow{DC}\right) = 2\,Aff\left(\overrightarrow{AB}\right)$.
- b) En déduire que $(AB) \,/\!/ (CD)$.
- c) Calculer $AB$ et $CD$.

**4)** Calculer l'aire du quadrilatère $ABCD$.

# Exercice 2 : (3,5 points)

On considère la matrice

$$M = \begin{pmatrix} \alpha & -1 & 1 \\ 2 & -2 & 1 \\ -2 & 1 & -2 \end{pmatrix}, \text{ où } \alpha \text{ est un nombre réel.}$$

**1)**

- a) Montrer que $\det(M) = 3\alpha - 4$.
- b) Pour quelle valeur de $\alpha$ la matrice $M$ n'est pas inversible ?

**2)** Dans la suite de l'exercice on prend $\alpha = 1$.

- a) Calculer $M^2$ puis vérifier que $M^2 + 2M = -I_3$.
- b) Montrer que $M^{-1} = -M - 2I_3$.

**3)** On considère le système : $(S) \begin{cases} x - y + z = 1 \\ 2x - 2y + z = 1 \\ -2x + y - 2z = -3 \end{cases}$

- a) Donner une écriture matricielle de $(S)$.
- b) Résoudre alors le système $(S)$.

# Exercice 3 : (4 points)

On considère dans $\mathbb{Z} \times \mathbb{Z}$ l'équation $(E') : 2x - y = 7$.

**1)**

- a) Vérifier que le couple $(3, -1)$ est une solution de $(E')$.
- b) Résoudre l'équation $(E')$.

**2)**

- a) Vérifier que $5^6 \equiv 1 \pmod{7}$.
- b) Déterminer suivant les valeurs de l'entier naturel $n$, les restes possibles de la division euclidienne de $5^n$ par $7$.

**3)** Pour tout entier naturel $n$, on pose $a_n = 5^n + 3$ et $b_n = 2 \times 5^n - 1$.

- a) Vérifier que pour tout entier naturel $n$, le couple $(a_n, b_n)$ est solution de $(E')$.
- b) En déduire que les valeurs possibles de $a_n \wedge b_n$ sont seulement $1$ et $7$.
- c) Montrer que $a_n \wedge b_n = 7$ si et seulement si $n \equiv 2 \pmod{6}$.

# Exercice 4 : (3 points)

Un centre spécialisé en jeux vidéo, nommé « Gamma », offre des formations permettant de développer les compétences des professionnels du domaine.

Le tableau ci-dessous donne les tarifs de la formation selon le nombre d'inscrits.

| $x$ : nombre d'inscrits | 1 | 5 | 10 | 15 | 20 |
|---|---|---|---|---|---|
| $y$ : prix en dinars | 2500 | 11500 | 21000 | 30000 | 36000 |

**Les valeurs demandées seront arrondies à $10^{-4}$ près.**

**1)**

- a) Déterminer le coefficient de corrélation $r$ du couple $(x, y)$ et interpréter ce résultat.
- b) Par la méthode des moindres carrées, donner une équation de la droite de régression de $y$ en $x$.

**2)** Une société de création des jeux vidéo qui compte $17$ ingénieurs cherche à les former dans le centre « Gamma ».

- a) Estimer le coût de formation des ingénieurs de cette société selon l'ajustement déterminé dans la première question.
- b) Les responsables de la société proposent un ajustement affine de $x$ en $y$ donné par : $x = 0{,}0006y - 1{,}0579$.

  Selon cet ajustement, la somme $30096{,}500$ dinars permet-elle de former les ingénieurs de la société ?

# Exercice 5 : (5,5 points)

Le tableau ci-contre donne les variations de la fonction $g$ définie sur $\left]0, +\infty\right[$ par :

$$g(x) = -4x\ln x$$

| $x$ | $0$ | | $\dfrac{1}{e}$ | | $+\infty$ |
|---|---|---|---|---|---|
| $g'(x)$ | | $+$ | $0$ | $-$ | |
| $g$ | $0$ | ↗ | $\dfrac{4}{e}$ | ↘ | $-\infty$ |

**1)** Calculer $g(1)$ et donner le signe de $g$ sur $\left]0, +\infty\right[$.

**2)** Soit $f$ la fonction définie sur $\left[0, +\infty\right[$ par :

$$\begin{cases} f(x) = x^2(1 - 2\ln x) & \text{si } x > 0 \\ f(0) = 0 \end{cases}$$

On désigne par $(C)$ la courbe représentative de $f$ dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

- a) Montrer que $f$ est dérivable à droite en $0$ et que $f'_d(0) = 0$. Interpréter graphiquement ce résultat.
- b) Déterminer $\lim\limits_{x \to +\infty} f(x)$ et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x}$ et interpréter graphiquement ce résultat.

**3)**

- a) Montrer que pour tout réel $x > 0$ on a : $f'(x) = g(x)$.
- b) Dresser le tableau de variation de $f$.

**4)**

- a) Montrer que le point $I\left(\dfrac{1}{e}, f\left(\dfrac{1}{e}\right)\right)$ est un point d'inflexion de $(C)$.
- b) Montrer que la droite $\Delta : y = \dfrac{4}{e}x - \dfrac{1}{e^2}$ est la tangente à $(C)$ au point $I$.

**5)**

- a) Vérifier que $f\left(\sqrt{e}\right) = 0$.
- b) Dans l'annexe ci-jointe, on a tracé la droite $\Delta$.

  Placer le point $I$ et tracer la courbe $(C)$.

**6)** Soit $\mathcal{A}$ l'aire du domaine limité par la courbe $(C)$, l'axe des abscisses et les droites d'équations $x = 1$ et $x = \sqrt{e}$.

Montrer à l'aide d'une intégration par parties que $\mathcal{A} = \dfrac{2}{9}e\sqrt{e} - \dfrac{5}{9}$.

## Annexe (page 4/4) — à rendre avec la copie

[Graphique Annexe : repère orthonormé $(O, \vec{i}, \vec{j})$ sur quadrillage pointillé, gradué de $-1$ à $2$ sur l'axe des abscisses et de $-2$ à $2$ sur l'axe des ordonnées ; la droite $\Delta : y = \dfrac{4}{e}x - \dfrac{1}{e^2}$ est tracée (pente $\approx 1{,}47$, ordonnée à l'origine $\approx -0{,}14$, coupant l'axe des abscisses près de $\approx 0{,}1$) ; le point $\dfrac{1}{e} \approx 0{,}37$ est marqué sur l'axe des abscisses ; à compléter : placer le point $I\left(\dfrac{1}{e}, \dfrac{3}{e^2}\right)$ et tracer la courbe $(C)$.]
---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source: PDF). Barème et rédaction d'origine
conservés, y compris les coquilles d'impression. Les figures (courbes, tableaux de variation
graphiques) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

## Exercice 1 (4 points)

### 1) a)

$(1 - 3i)^2 = 1^2 - 2 \times 1 \times 3i + (3i)^2 = 1 - 6i - 9 = -8 - 6i$

### 1) b)

$\Delta = [- (5 + i)]^2 - 4 \times 1 \times (8 + 4i) = 5^2 + 2 \times 5 \times i + (i)^2 - 32 - 16i$

$= 25 + 10i - 1 - 32 - 16i = -8 - 6i = (1 - 3i)^2$

Par suite $z_1 = \dfrac{(5+i) - (1-3i)}{2} = \dfrac{4+4i}{2} = 2 + 2i$ et $z_2 = \dfrac{(5+i) + (1-3i)}{2} = \dfrac{6-2i}{2} = 3 - i$

Ainsi $S_{\mathbb{C}} = \{(2 + 2i) ; (3 - i)\}$

### 2) a)

> [Figure-1 : repère orthonormé $(O, \vec{u}, \vec{v})$, gradué de $-3$ à $5$ sur Ox et de $-3$ à $2$ sur Oy. Les points $A(1;1)$, $B(2;2)$ et $C(3;-1)$ sont placés : $AB$ est tracé en vert, $AC$ en rouge, $BC$ en noir, et $D(1;-3)$ est marqué avec $AD$ en noir, $CD$ en bleu — le quadrilatère $ABCD$ apparaît.]

### 2) b)

$(z_A - z_C)\ \overline{(z_A - z_B)} = (1 + i - 3 + i)\ \overline{(1 + i - 2 - 2i)} = (-2 + 2i)(-1 + i) = -4i$

Donc $(z_A - z_C)\ \overline{(z_A - z_B)} = -4i$

### 2) c)

On a : $(z_A - z_C)\ \overline{(z_A - z_B)} = -4i \in i\,\mathbb{R}^*$ donc les vecteurs $\overrightarrow{CA}$ et $\overrightarrow{BA}$ sont orthogonaux

Par suite le triangle $ABC$ est rectangle en A.

### 3) a)

$\text{Aff}(\overrightarrow{DC}) = (z_C - z_D) = (3 - i - 1 + 3i) = (2 + 2i) = 2(1 + i)$

$\text{Aff}(\overrightarrow{AB}) = (z_B - z_A) = (2 + 2i - 1 - i) = (1 + i)$

Donc $\text{Aff}(\overrightarrow{DC}) = 2\,\text{Aff}(\overrightarrow{AB})$

### 3) b)

$\text{Aff}(\overrightarrow{DC}) = 2\,\text{Aff}(\overrightarrow{AB})$ donc $\overrightarrow{DC} = 2\,\overrightarrow{AB}$

D'où les vecteurs $\overrightarrow{DC}$ et $\overrightarrow{AB}$ sont colinéaires et par suite les droites $(DC)$ et $(AB)$ sont parallèles.

### 3) c)

$AB = |z_B - z_A| = |1 + i| = \sqrt{1^2 + 1^2} = \sqrt{2}$

$CD = 2\,AB = 2\sqrt{2}$

### 4)

$(AB)$ et $(CD)$ sont paralléles et $C \notin (AB)$ donc $ABCD$ est un trapéze

Or $ABC$ est un triangle rectangle en $A$ donc $[AC]$ est un hauteur du trapèze

$AC = |z_C - z_A| = |3 - i - 1 - i| = |2 - 2i| = \sqrt{2^2 + 2^2} = \sqrt{8} = 2\sqrt{2}$

D'où l'aire du trapèze $ABCD$ est : $S_{ABCD} = \dfrac{(AB+CD) \times AC}{2} = \dfrac{(\sqrt{2}+2\sqrt{2}) \times 2\sqrt{2}}{2} = 6$ (ua)

## Exercice 2 (3,5 points)

### 1) a)

$\det(M) = \begin{vmatrix} \alpha & -1 & 1 \\ 2 & -2 & 1 \\ -2 & 1 & -2 \end{vmatrix} = \alpha \times \begin{vmatrix} -2 & 1 \\ 1 & -2 \end{vmatrix} - 2 \times \begin{vmatrix} -1 & 1 \\ 1 & -2 \end{vmatrix} + (-2) \times \begin{vmatrix} -1 & 1 \\ -2 & 1 \end{vmatrix}$

$= \alpha \times [(-2) \times (-2) - 1 \times 1] - 2 \times [2 - 1] - 2 \times [-1 + 2]$

$= 3\alpha - 4$

Par suite $\det(M) = 3\alpha - 4$

### 1) b)

La matrice $M$ n'est pas inversible si seulement si $\det(M) = 0$ ssi $\alpha = \dfrac{4}{3}$

### 2) a)

$M^2 = M \times M = \begin{pmatrix} 1 & -1 & 1 \\ 2 & -2 & 1 \\ -2 & 1 & -2 \end{pmatrix} \times \begin{pmatrix} 1 & -1 & 1 \\ 2 & -2 & 1 \\ -2 & 1 & -2 \end{pmatrix}$

$= \begin{pmatrix} 1 \times 1 + (-1) \times 2 + 1 \times (-2) & 2 & -2 \\ -4 & 3 & -2 \\ -4 & 2 & 3 \end{pmatrix} = \begin{pmatrix} -3 & 2 & -2 \\ -4 & 3 & -2 \\ -4 & 2 & 3 \end{pmatrix}$

Or $2M = 2 \times \begin{pmatrix} 1 & -1 & 1 \\ 2 & -2 & 1 \\ -2 & 1 & -2 \end{pmatrix} = \begin{pmatrix} 2 & -2 & 2 \\ 4 & -4 & 2 \\ -4 & 2 & -4 \end{pmatrix}$

Donc $M^2 + 2M = \begin{pmatrix} -3 & 2 & -2 \\ -4 & 3 & -2 \\ -4 & 2 & 3 \end{pmatrix} + \begin{pmatrix} 2 & -2 & 2 \\ 4 & -4 & 2 \\ -4 & 2 & -4 \end{pmatrix} = \begin{pmatrix} -1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & -1 \end{pmatrix} = -I_3$

Par suite $M^2 + 2M = -I_3$

### 2) b)

$M^2 + 2M = -I_3 \Leftrightarrow -M^2 - 2M = I_3 \Leftrightarrow M \times (-M - 2I_3) = I_3$

Or $\alpha = 1 \neq \dfrac{4}{3}$ donc $M$ est inversible et sa matrice inverse $M^{-1} = -M - 2I_3$

### 3) a)

$(S) : \begin{cases} x - y + z = 1 \\ 2x - 2y + z = 1 \\ -2x + y - 2z = -3 \end{cases} \Leftrightarrow (S) : \begin{pmatrix} 1 & -1 & 1 \\ 2 & -2 & 1 \\ -2 & 1 & -2 \end{pmatrix} \times \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 1 \\ 1 \\ -3 \end{pmatrix}$

$\Leftrightarrow (S) : M \times X = R$ avec $X = \begin{pmatrix} x \\ y \\ z \end{pmatrix}$ et $R = \begin{pmatrix} 1 \\ 1 \\ -3 \end{pmatrix}$

### 3) b)

On a : $M^{-1} = -M - 2I_3 = \begin{pmatrix} -1 & 1 & -1 \\ -2 & 2 & -1 \\ 2 & -1 & 2 \end{pmatrix} - \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix} = \begin{pmatrix} -3 & 1 & -1 \\ -2 & 0 & -1 \\ 2 & -1 & 0 \end{pmatrix}$

$(S) : M \times X = R \Leftrightarrow (S) : X = M^{-1} \times R$

$\Leftrightarrow (S) : \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} -3 & 1 & -1 \\ -2 & 0 & -1 \\ 2 & -1 & 0 \end{pmatrix} \times \begin{pmatrix} 1 \\ 1 \\ -3 \end{pmatrix}$

$\Leftrightarrow (S) : \begin{cases} x = (-3) \times 1 + 1 \times 1 + (-1) \times (-3) \\ y = (-2) \times 1 + 0 \times 1 + (-1) \times (-3) \\ z = 2 \times 1 + (-1) \times 1 + 0 \times (-3) \end{cases}$

$\Leftrightarrow (S) : \begin{cases} x = 1 \\ y = 1 \\ z = 1 \end{cases}$

Ainsi $S_{\mathbb{R}^3} = \{(1; 1; 1)\}$

## Exercice 3 (4 points)

### 1) a)

$2 \times 3 - (-1) = 6 + 1 = 7$ donc $(3; -1)$ est une solution de $(E')$

### 1) b)

On a : $2 \wedge 1 = 1$ donc l'équation admet des solutions

Comme $(3; -1)$ est une solution de $(E')$ alors on a :

$2x - y = 2 \times 3 - (-1) \Leftrightarrow 2x - 2 \times 3 = y + 1 \Leftrightarrow 2(x - 3) = (y + 1)$

$2$ divise $(y + 1) \Rightarrow y + 1 = 2k$ avec $k \in \mathbb{Z} \Rightarrow y = 2k - 1$ avec $k \in \mathbb{Z}$

$2(x - 3) = (2k - 1 + 1) \Rightarrow 2 \times (x - 3) = 2k \Rightarrow x - 3 = k \Rightarrow x = k + 3$ avec $k \in \mathbb{Z}$

$2x - y = 2 \times (k + 3) - (2k - 1) = 2k + 6 - 2k + 1 = 7$

Par suite $S_{\mathbb{Z} \times \mathbb{Z}} = \{(3 + k; -1 + 2k)\ \text{avec}\ k \in \mathbb{Z}\}$

### 2) a)

$5^6 = 15625 = 7 \times 2232 + 1 \Rightarrow 5^6 \equiv 1\,(\mathrm{mod}\,7)$

### 2) b)

Si $n = 6q$ alors $5^{6q} = (5^6)^q \Rightarrow 5^6 \equiv 1\,(\mathrm{mod}\,7)$ alors $5^{6q} \equiv 1\,(\mathrm{mod}\,7)$

Si $n = 6q + 1$ alors $5^{6q+1} = 5^{6q} \times 5 \Rightarrow 5^{6q+1} \equiv 5\,(\mathrm{mod}\,7)$

Si $n = 6q + 2$ alors $5^{6q+2} = 5^{6q} \times 25 \Rightarrow 5^{6q+2} \equiv 25\,(\mathrm{mod}\,7) \Rightarrow 5^{6q+2} \equiv 4\,(\mathrm{mod}\,7)$

Si $n = 6q + 3$ alors $5^{6q+3} = 5^{6q} \times 125 \Rightarrow 5^{6q+3} \equiv 125\,(\mathrm{mod}\,7) \Rightarrow 5^{6q+3} \equiv 6\,(\mathrm{mod}\,7)$

Si $n = 6q + 4$ alors $5^{6q+4} = 5^{6q} \times 625 \Rightarrow 5^{6q+4} \equiv 625\,(\mathrm{mod}\,7) \Rightarrow 5^{6q+4} \equiv 2\,(\mathrm{mod}\,7)$

Si $n = 6q + 5$ alors $5^{6q+5} = 5^{6q+4} \times 5 \Rightarrow 5^{6q+5} \equiv 10\,(\mathrm{mod}\,7) \Rightarrow 5^{6q+5} \equiv 3\,(\mathrm{mod}\,7)$

### 3) a)

$a_n = 5^n + 3$ donc $a_n = k_0 + 3$ tel que $k_0 = 5^n$ ou $n \in \mathbb{N}$

$b_n = 2 \times 5^n - 1$ donc $b_n = 2k_0 - 1$ tel que $k_0 = 5^n$ ou $n \in \mathbb{N}$

D'où $(a_n; b_n)$ est une solution de $(E')$

### 3) b)

$(a_n; b_n)$ est une solution de $(E')$ donc $2a_n - b_n = 7$

$\left. \begin{array}{l} a_n \wedge b_n\ \text{divise}\ a_n \\ a_n \wedge b_n\ \text{divise}\ b_n \end{array} \right\} \Rightarrow a_n \wedge b_n\ \text{divise}\ 2a_n - b_n = 7$

$\Rightarrow a_n \wedge b_n \in D_7 = \{-7; -1; 1; 7\}$

Or $a_n \wedge b_n > 0$ donc $a_n \wedge b_n = 1$ ou $a_n \wedge b_n = 7$

### 3) c)

$(\Leftarrow)$ $n \equiv 2\,(\mathrm{mod}\,6) \Rightarrow 5^n \equiv 4\,(\mathrm{mod}\,7)$ donc $5^n + 3 \equiv 7\,(\mathrm{mod}\,7)$ et par suite $a_n \equiv 0\,(\mathrm{mod}\,7)$

$n \equiv 2\,(\mathrm{mod}\,6) \Rightarrow 5^n \equiv 4\,(\mathrm{mod}\,7)$ donc $2 \times 5^n - 1 \equiv 7\,(\mathrm{mod}\,7)$ et par suite $b_n \equiv 0\,(\mathrm{mod}\,7)$

$\left. \begin{array}{l} 7\ \text{divise}\ a_n \\ 7\ \text{divise}\ b_n \end{array} \right\} \Rightarrow 7\ \text{divise}\ a_n \wedge b_n\ \text{d'où}\ a_n \wedge b_n = 7$

$(\Rightarrow)$ $a_n \wedge b_n = 7 \Rightarrow 7\ \text{divise}\ a_n \Rightarrow a_n \equiv 0\,(\mathrm{mod}\,7) \Rightarrow 5^n + 3 \equiv 0\,(\mathrm{mod}\,7)$

$\Rightarrow 5^n \equiv -3\,(\mathrm{mod}\,7) \Rightarrow 5^n \equiv 4\,(\mathrm{mod}\,7)$

$\Rightarrow n = 6q + 2$ avec $q \in \mathbb{Z}$ { question 2) b }

$\Rightarrow n \equiv 2\,(\mathrm{mod}\,6)$

Ainsi $a_n \wedge b_n = 7 \Leftrightarrow n \equiv 2\,(\mathrm{mod}\,6)$

## Exercice 4 (3 points)

### 1) a)

$r_{(x,y)} = \dfrac{\operatorname{cov}(x,y)}{\delta(x) \times \delta(y)} = 0{,}9948$

On a : $r_{(x,y)}$ $0{,}9948 > 0{,}75$ donc il y a une forte corrélation.

### 1) b)

Soit $D$ la droite de régression de $y$ en $x$. On a : $D : y = ax + b$

avec $a = \dfrac{\operatorname{cov}(x,y)}{v(x)} = 1775{,}5633$ et $b = \overline{y} - a\,\overline{x} = 2089{,}2548$

Par suite $D : y = 1775{,}5633\,x + 2089{,}2548$

### 2) a)

Le cout de formation des 17 ingénieurs est $y = 17775{,}5633x_{17} + 2089{,}2548 = 37292{,}895$

### 2) b)

$x = 0{,}0006 \times 30096{,}500 - 1{,}0579 = 17$

La somme de $30096{,}500$ dinars permet de former les ingénieurs de la société selon cet ajustement.

## Exercice 5 (5,5 points)

### 1)

$g(1) = -4\ln(1) = 0$

| $x$ | $0$ | | $\dfrac{1}{e}$ | | $1$ | | $+\infty$ |
|---|---|---|---|---|---|---|---|
| $g'(x)$ | | $+$ | $0$ | | $-$ | | |
| $g$ | $0$ | $\nearrow$ | $\dfrac{4}{e}$ | $\searrow$ | | | $-\infty$ |

Par suite

| $x$ | $0$ | | $1$ | | $+\infty$ |
|---|---|---|---|---|---|
| $g(x)$ | | $+$ | $0$ | $-$ | |

> [Figure-1 : tableau de variation de $g$ — la courbe part de $0$ en $x=0$, croît (flèche noire avec « +++++ » verts) jusqu'au maximum $\frac{4}{e}$ atteint en $x=\frac{1}{e}$, puis décroît (flèche noire avec « +++ » verts, puis une tangente en pointillé orange) vers $-\infty$ ; un point cerclé de rouge marque $x=1$.]

### 2) a)

$\lim\limits_{x \to 0^+} \dfrac{f(x) - f(0)}{x - 0} = \lim\limits_{x \to 0^+} \dfrac{x^2(1 - 2\ln x)}{x} = \lim\limits_{x \to 0^+} x\left(1 - 2\ln x\right) = \lim\limits_{x \to 0^+} x - 2x\ln x = 0$

donc $f$ est dérivable à droite en $0$ et $f'_d(0) = 0$ et $(C)$ admet une demi – tangente horizentale à l'origine $O(0,0)$

### 2) b)

$\lim\limits_{x \to +\infty} f(x) = \lim\limits_{x \to +\infty} x^2(1 - 2\ln x) = -\infty$ et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to +\infty} \dfrac{x^2(1-2\ln x)}{x} = \lim\limits_{x \to +\infty} x(1 - 2\ln x) = -\infty$

Donc $(C)$ admet une branche parabolique de direction celle de l'axe $(O, \vec{j}\,)$ au voisinage de $(+\infty)$

### 3) a)

Pour tout réel $x > 0$ on a : $f'(x) = 2x(1 - 2\ln x) + x^2\left(-2\dfrac{1}{x}\right) = 2x - 4x\ln x - 2x$

$= -4x\ln x = g(x)$

### 3) b)

$f'(x)$ a le même signe que $g(x)$ sur $]0 ; +\infty[$

| $x$ | $0$ | | $1$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f'(x)$ | | $+$ | $0$ | $-$ | |
| $f(x)$ | $0$ | $\nearrow$ | $1$ | $\searrow$ | $-\infty$ |

> [Figure-2 : tableau de variation de $f$ — la courbe part de $0$ en $x=0$, croît (flèche noire) jusqu'au maximum $1$ atteint en $x=1$, puis décroît (flèche noire) vers $-\infty$.]

$f(1) = 1^2\,(1 - 2\ln 1) = 1$

### 4) a)

Pour tout réel $x > 0$ on a : $f'(x) = g(x)$

Donc $f'$ est dérivable sur $]0 ; +\infty[$ et que $f''(x) = g'(x)$

Par suite

| $x$ | $0$ | | $\dfrac{1}{e}$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f''(x)$ | | $+$ | $0$ | $-$ | |

$f''(x)$ s'annule est change de signe en $\dfrac{1}{e}$

Donc $I\left(\dfrac{1}{e}, f\left(\dfrac{1}{e}\right)\right)$ est un point d'inflexion de $(C)$

### 4) b)

$f\left(\dfrac{1}{e}\right) = \dfrac{1}{e^2}\left(1 - 2\ln\left(\dfrac{1}{e}\right)\right) = \dfrac{1}{e^2}(1 + 2) = \dfrac{3}{e^2}$ et $f'\left(\dfrac{1}{e}\right) = g\left(\dfrac{1}{e}\right) = \dfrac{4}{e}$

Donc $\Delta : y = f'\left(\dfrac{1}{e}\right)\left(x - \dfrac{1}{e}\right) + f\left(\dfrac{1}{e}\right) = \dfrac{4}{e}\left(x - \dfrac{1}{e}\right) + \dfrac{3}{e^2} = \dfrac{4}{e}x - \dfrac{4}{e^2} + \dfrac{3}{e^2} = \dfrac{4}{e}x - \dfrac{1}{e^2}$

D'où $\Delta : y = \dfrac{4}{e}x - \dfrac{1}{e^2}$

### 5) a)

$f\left(\sqrt{e}\right) = \dfrac{1}{e}\left(1 - 2\ln(\sqrt{e})\right) = \dfrac{1}{e}\left(1 - 2 \times \dfrac{1}{2}\right) = \dfrac{1}{e}(1 - 1) = 0$

### 5) b)

> [Figure-3 : courbe $(C)$ de $f$ tracée (en noir) dans le repère $(O,\vec{i},\vec{j})$ sur quadrillage pointillé violet : elle part de l'origine $O(0,0)$ avec une tangente horizontale, croît jusqu'au maximum $I$ (marqué à l'abscisse $\frac{1}{e}$ et à l'ordonnée $\frac{3}{e^2}$, souligné par une flèche rouge horizontale à la hauteur $1$), puis décroît et traverse l'axe des abscisses en $x = \sqrt{e}$ avant de plonger vers $-\infty$. La droite $\Delta$ (en bleu) est tracée. Les graduations de $-2$ à $3$ sur Ox et de $-2$ à $2$ sur Oy sont données ; le segment $[0,1]$ de Ox est repéré.]

> (Le corrigé officiel ne traite pas par écrit la question 5) b) du sujet, « Placer le point $I$ et tracer la courbe $(C)$ » : la réponse est apportée graphiquement, voir Figure-3.)

### 6)

> (Le corrigé officiel numérote cette partie « 5) b) » ; elle correspond à la question 6) du sujet.)

$A = \int_1^{\sqrt{e}} |f(x)|\,\mathrm{d}x\ \text{ua} = \int_1^{\sqrt{e}} f(x)\,\mathrm{d}x = \int_1^{\sqrt{e}} x^2(1 - 2\ln x)\,\mathrm{d}x$

On pose $\begin{cases} u(x) = 1 - 2\ln x & \Rightarrow u'(x) = -\dfrac{2}{x} \\ v'(x) = x^2 & \Rightarrow v(x) = \dfrac{x^3}{3} \end{cases}$

$A = \left[\dfrac{x^3}{3}(1 - 2\ln x)\right]_1^{\sqrt{e}} - \int_1^{\sqrt{e}} \dfrac{x^3}{3}\left(-\dfrac{2}{x}\right)\,\mathrm{d}x$

$= \left[\left(\dfrac{(\sqrt{e})^3}{3}(1 - 2\ln\sqrt{e}) - \dfrac{1^3}{3}(1 - 2\ln 1)\right)\right] + \int_1^{\sqrt{e}} \dfrac{2x^2}{3}\,\mathrm{d}x = \left[0 - \dfrac{1}{3}\right] + \left[\dfrac{2x^3}{9}\right]_1^{\sqrt{e}} = -\dfrac{1}{3} + \dfrac{2(\sqrt{e})^3}{9} - \dfrac{2}{9}$

Par suite $A = \left(\dfrac{2}{9}e\sqrt{e} - \dfrac{5}{9}\right)$ (ua)