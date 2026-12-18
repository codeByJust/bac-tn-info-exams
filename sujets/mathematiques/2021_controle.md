---
subject: Mathématiques
section: Sciences de l'informatique
year: 2021
session: Contrôle
---

# Exercice N°1 : (4 points)

**1)** On considère dans $\mathbb{C}$ l'équation $(E) : z^2 - \left(\sqrt{3} + 3i\right)z - 2 + 2i\sqrt{3} = 0$.

- a) Vérifier que $\left(\sqrt{3} - i\right)^2 = 2 - 2i\sqrt{3}$.
- b) Résoudre l'équation $(E)$.

**2)** Dans le plan complexe muni d'un repère orthonormé direct $(O, \vec{u}, \vec{v})$, on considère les points $A$, $B$ et $C$ d'affixes respectives $z_A = 2i$, $z_B = \sqrt{3} + i$ et $z_C = z_A + z_B$.

- a) Calculer $\overline{z_C}(z_B - z_A)$ et en déduire que $(OC) \perp (AB)$.
- b) Montrer que les points $A$ et $B$ appartiennent au cercle $\Gamma$ de centre $O$ et de rayon $2$.
- c) Dans l'annexe ci-jointe figure 1, placer le point $A$ et construire les points $B$ et $C$.
- d) Montrer que $OACB$ est un losange.

**3)** Soit $F$ l'ensemble des points $M$ d'affixe $z$ tel que $|z - 2i| = \left|z - \sqrt{3} - i\right|$.

Montrer que $F$ est la droite $(OC)$.

# Exercice N° 2 : (5 points)

On considère la suite $(u_n)$ définie sur $\mathbb{N}$ par

$$\begin{cases} u_0 = 0, \\ u_{n+1} = \dfrac{1}{2}u_n - 1, \text{ pour tout } n \in \mathbb{N}. \end{cases}$$

**1)**

- a) Vérifier que pour tout $n \in \mathbb{N}$, $u_{n+1} + 2 = \dfrac{1}{2}(u_n + 2)$.
- b) Montrer par récurrence que pour tout $n \in \mathbb{N}$, $u_n > -2$.
- c) Montrer que la suite $(u_n)$ est décroissante.
- d) Déduire que la suite $(u_n)$ est convergente et calculer sa limite.

**2)** Soit la suite $(v_n)$ définie sur $\mathbb{N}$ par : $v_n = \ln(u_n + 2)$.

- a) Démontrer que $(v_n)$ est une suite arithmétique de raison $r = \ln\left(\dfrac{1}{2}\right)$.
- b) Exprimer $v_n$ en fonction de $n$.
- c) Montrer que pour tout $n \in \mathbb{N}$, $u_n = 2\left(\dfrac{1}{2}\right)^n - 2$.
- d) A partir de quelle valeur de $n$, $u_n \leq -1{,}99$ ?

# Exercice N°3 : (5 points)

**1)** On considère dans $\mathbb{Z} \times \mathbb{Z}$ l'équation $(E) : 5x - 3y = 1$.

- a) Vérifier que le couple $(2, 3)$ est solution de l'équation $(E)$.
- b) Résoudre l'équation $(E)$.

**2)** Soit $S$ l'ensemble des entiers relatifs $n$ vérifiant : $\begin{cases} n \equiv 1\,[5], \\ n \equiv 2\,[3]. \end{cases}$

- a) Vérifier que $2021$ est un élément de $S$.
- b) Soit $n$ un élément de $S$ et $(p, q)$ le couple d'entiers relatifs vérifiant $\begin{cases} n = 5p + 1, \\ n = 3q + 2. \end{cases}$

  Montrer que le couple $(p, q)$ est solution de l'équation $(E)$.

- c) Déduire que si $n$ est un élément de $S$ alors $n \equiv 11\,[15]$.

**3)**

- a) Montrer que $2021^{2021} \equiv 1\,[5]$.
- b) Justifier que $2021^2 \equiv 1\,[3]$ et déduire que $2021^{2021} \equiv 2\,[3]$.
- c) Déterminer le reste de la division euclidienne de $2021^{2021}$ par $15$.

# Exercice N°4 : (6 points)

Soit $f$ la fonction définie sur $\mathbb{R}$ par $f(x) = e^x - \dfrac{1}{2}x^2$ et on désigne par $(C)$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**1)**

- a) Déterminer $\lim\limits_{x \to -\infty} f(x)$ et $\lim\limits_{x \to -\infty} \dfrac{f(x)}{x}$. Interpréter graphiquement le résultat.
- b) Montrer que $\lim\limits_{x \to +\infty} f(x) = +\infty$ et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = +\infty$. Interpréter graphiquement le résultat.

**2)**

- a) Montrer que pour tout $x \in \mathbb{R}$, $f''(x) = e^x - 1$. ($f''$ est la dérivée seconde de la fonction $f$).
- b) Etudier le sens de variation de $f'$ et en déduire que pour tout $x \in \mathbb{R}$, $f'(x) \geq 1$.
- c) Dresser le tableau de variation de la fonction $f$.
- d) Montrer que l'équation $f(x) = 0$ admet dans $\mathbb{R}$ une unique solution $\alpha$ et que $-1 < \alpha < -0{,}8$.

**3)**

- a) Montrer que le point $K(0, 1)$ est un point d'inflexion de la courbe $(C)$.
- b) Montrer que la droite $T : y = x + 1$ est la tangente à $(C)$ au point $K$.

**4)** Soit $g$ la fonction définie sur $\mathbb{R}$ par $g(x) = f(x) - (x + 1)$.

- a) Montrer que pour tout $x \in \mathbb{R}$, $g'(x) \geq 0$.
- b) Calculer $g(0)$ et en déduire le signe de $g$.
- c) Déterminer la position relative de $(C)$ et $T$.
- d) Dans l'annexe ci-jointe figure 2, tracer $T$ et $(C)$.

**5)** On désigne par $A$ l'aire, en unité d'aire, de la partie du plan limitée par la courbe $(C)$, l'axe des abscisses et les droites d'équations $x = \alpha$ et $x = 0$.

Montrer que $A = \dfrac{1}{6}\alpha^3 - \dfrac{1}{2}\alpha^2 + 1$.

## Annexe (page 4/4) — à rendre avec la copie

**Figure 1** — [Graphique : repère orthonormé $(O, \vec{u}, \vec{v})$ vide, gradué de $-2$ à $4$ sur l'axe des abscisses et de $-2$ à $3$ sur l'axe des ordonnées ; à compléter : placer $A(0, 2)$, construire $B(\sqrt{3}, 1)$ et $C(\sqrt{3}, 3)$.]

**Figure 2** — [Graphique : repère orthonormé $(O, \vec{i}, \vec{j})$ vide, gradué de $-3$ à $4$ sur l'axe des abscisses et de $-4$ à $4$ sur l'axe des ordonnées ; à compléter : tracer la tangente $T : y = x + 1$ et la courbe $(C)$.]
---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source: PDF). Barème et rédaction d'origine
conservés, y compris les coquilles d'impression. Les figures (courbes, tableaux de variation
graphiques) sont décrites en `> [Figure-N : description]` ou reproduites en tableau GFM.

## Exercice 1 (4 points)

### 1) a)

$(\sqrt{3}-i)^2 = \sqrt{3}^2 - 2 \times \sqrt{3} \times i + i^2 = 3 - 2\sqrt{3}\,i - 1 = 2 - 2i\sqrt{3}$

Donc $(\sqrt{3}-i)^2 = 2 - 2i\sqrt{3}$

### 1) b)

$\Delta = \left[-(\sqrt{3}+3i)\right]^2 - 4 \times 1 \times (-2 + 2i\sqrt{3})$

$= (\sqrt{3}+3i)^2 + 8 - 8i\sqrt{3} = 3 + 6i\sqrt{3} - 9 + 8 - 8i\sqrt{3}$

$= 2 - 2i\sqrt{3} = (\sqrt{3}-i)^2$

Donc $\delta = \sqrt{3} - i$ une racine carrée de $\Delta$

D'où $Z_1 = \dfrac{(\sqrt{3}+3i)-(\sqrt{3}-i)}{2}$ et $Z_2 = \dfrac{(\sqrt{3}+3i)+(\sqrt{3}-i)}{2}$

$= \dfrac{\sqrt{3}+3i-\sqrt{3}+i}{2}$ $= \dfrac{\sqrt{3}+3i+\sqrt{3}-i}{2}$

$= 2i$ $= \sqrt{3} + i$

Ainsi $S_{\mathbb{C}} = \{(2i) ; (\sqrt{3}+i)\}$

### 2) a)

$\overline{Z_C} \times (Z_B - Z_A) = \overline{(2i + \sqrt{3} + i)} \times (\sqrt{3} + i - 2i)$

$= \overline{(\sqrt{3} + 3i)} \times (\sqrt{3} - i) = (\sqrt{3} - 3i) \times (\sqrt{3} - i)$

$= 3 - \sqrt{3}i - 3\sqrt{3}i - 3 = -4i\sqrt{3}$

> (Le corrigé officiel donne ce calcul sans rédiger la conclusion « $(OC) \perp (AB)$ » : le produit obtenu est imaginaire pur.)

### 2) b)

$OA = |Z_A - Z_O| = |2i| = 2$

$OB = |Z_B - Z_O| = |\sqrt{3}+i| = \sqrt{\sqrt{3}^2 + 1^2} = \sqrt{4} = 2$

Donc $OA = OB = 2$

D'où les points A et B appartiennent au cercle $\Gamma$ de centre O et de rayon 2.

### 2) c)

$Z_A = 2i$ donc $A \in (O, \vec{v})$

$Z_B = \sqrt{3} + i$ donc $Im(Z_B) = 1$, d'où $B \in \Delta : y = 1$

Or $B \in \Gamma$ donc $B \in \Delta \cap \Gamma$ avec $R\acute{e}(Z_B) > 0$

$Z_C = Z_A + Z_B = 2i + \sqrt{3} + i = \sqrt{3} + 3i$

$R\acute{e}(Z_C) = R\acute{e}(Z_B)$ et $Im(Z_C) = 3$

> [Figure-1 : annexe à rendre, « Figure 1 » — repère orthonormé $(O,\vec{u},\vec{v})$ gradué de $-2$ à $4$ sur Ox et de $-2$ à $3$ sur Oy. Le cercle $\Gamma$ de centre $O$ et de rayon $2$ est tracé en vert ; $A(0;2)$ est marqué en rouge sur l'axe des ordonnées, $B(\sqrt{3};1)$ en bleu, $C(\sqrt{3};3)$ en vert. Les segments $OA$, $OB$, $OC$ sont tracés (bleu et orange), ainsi que $AB$, $BC$ et $CA$ en orange ; le quadrilatère $OACB$ apparaît.]

### 2) d)

$Z_C = Z_A + Z_B$ alors $\overrightarrow{OC} = \overrightarrow{OA} + \overrightarrow{OB}$

Donc $OACB$ est un parallélogramme

Or $OA = OB$ d'où $OACB$ est un losange

### 3)

$|Z - 2i| = |Z - \sqrt{3} - i| \Leftrightarrow |Z_M - Z_A| = |Z_M - Z_B|$

$\Leftrightarrow AM = BM \Leftrightarrow F$ est la médiatrice du segment $[AB]$

Or $OACB$ est un losange donc $(OC)$ est la médiatrice du segment $[AB]$

## Exercice 2 (5 points)

### 1) a)

Pour tout $n \in \mathbb{N}$ on a : $U_{n+1} + 2 = \dfrac{1}{2}U_n - 1 + 2 = \dfrac{1}{2}U_n + 1 = \dfrac{1}{2}(U_n + 2)$

Pour tout $n \in \mathbb{N}$ on a : $U_{n+1} + 2 = \dfrac{1}{2}(U_n + 2)$

### 1) b)

On a : $U_0 = 0$ alors $U_0 > -2$

Soit $n \in \mathbb{N}$ supposons que $U_n > -2$ et montrons que $U_{n+1} > -2$

On a : $U_n > -2$ alors $\dfrac{1}{2}U_n > -1$ donc $\dfrac{1}{2}U_n - 1 > -2$ d'où $U_{n+1} > -2$

Ainsi pour tout $n \in \mathbb{N}$ on a : $U_n > -2$

### 1) c)

Pour tout $n \in \mathbb{N}$ on a : $U_{n+1} - U_n = \dfrac{1}{2}U_n - 1 - U_n$

$= \dfrac{U_n - 2 - 2U_n}{2} = \dfrac{-2 - U_n}{2}$

Or On a : $U_n > -2 \Rightarrow -U_n < 2 \Rightarrow -2 - U_n < 0$ d'où $U_{n+1} - U_n < 0$

Ainsi la suite $(U_n)$ est décroissante.

### 1) d)

La suite $(U_n)$ est décroissante et minorée par $(-2)$

Donc elle est convergente ver une limite finie $l$ tel que $l \geq -2$

Soit $f$ la fonction définie par $f(x) = \dfrac{1}{2}x - 1$

$f$ est une fonction polynôme donc elle est continue sur $\mathbb{R}$ donc $f$ est continue en $l$

Donc $l$ est une solution de l'équation $f(x) = x$

$f(x) = x \Leftrightarrow \dfrac{1}{2}x - 1 = x \Leftrightarrow x - 2 = 2x \Leftrightarrow -2 = 2x - x \Leftrightarrow -2 = x$

Donc $l = -2$ Ainsi $\lim\limits_{n \to +\infty} U_n = -2$

### 2) a)

Pour tout $n \in \mathbb{N}$ on a :

$V_{n+1} = Ln(U_{n+1} + 2) = Ln\left(\dfrac{1}{2}U_n - 1 + 2\right) = Ln\left(\dfrac{1}{2}U_n + 1\right) = Ln\left(\dfrac{U_n+2}{2}\right)$

$= Ln(U_n + 2) - Ln(2) = V_n + Ln\left(\dfrac{1}{2}\right)$

Donc $(V_n)$ est suite arithmétique de raison $r = Ln\left(\dfrac{1}{2}\right)$

### 2) b)

On a : $(V_n)$ est suite arithmétique de raison $r = Ln\left(\dfrac{1}{2}\right)$ $V_n = V_0 + n\,r$

Or $(V_n)$ est de raison $r = Ln\left(\dfrac{1}{2}\right)$ et premier terme $V_0 = Ln(2)$

Donc pur tout $n \in \mathbb{N}$ on a : $V_n = Ln(2) + n\,Ln\left(\dfrac{1}{2}\right)$

$= -Ln\left(\dfrac{1}{2}\right) + n\,Ln\left(\dfrac{1}{2}\right)$

$= (n - 1)\,Ln\left(\dfrac{1}{2}\right)$

### 2) c)

On a : $V_n = Ln(U_n + 2) \Leftrightarrow Ln(U_n + 2) = (n-1)\,Ln\left(\dfrac{1}{2}\right)$

$\Leftrightarrow Ln(U_n + 2) = Ln\left[\left(\dfrac{1}{2}\right)^{n-1}\right] \Leftrightarrow U_n + 2 = \left(\dfrac{1}{2}\right)^{n-1} \Leftrightarrow U_n = \left(\dfrac{1}{2}\right)^{n-1} - 2$

Ainsi pour tout $n \in \mathbb{N}$, on a : $U_n = 2\left(\dfrac{1}{2}\right)^n - 2$

### 2) d)

$U_n \leq -1{,}99 \Rightarrow 2\left(\dfrac{1}{2}\right)^n - 2 \leq -1{,}99$

$\Rightarrow 2\left(\dfrac{1}{2}\right)^n \leq 2 - 1{,}99 \Rightarrow 2\left(\dfrac{1}{2}\right)^n \leq 0{,}01$

$\Rightarrow \left(\dfrac{1}{2}\right)^n \leq 0{,}005 \Rightarrow Ln\left[\left(\dfrac{1}{2}\right)^n\right] \leq Ln(0{,}005)$

$\Rightarrow n\,Ln\left(\dfrac{1}{2}\right) \leq Ln(0{,}005) \Rightarrow n \geq \dfrac{Ln(0{,}005)}{Ln(0{,}5)}$

$\Rightarrow n \geq 7{,}6438561\ ....$

A partir de $n = 8$, $U_n \leq -1{,}99$

## Exercice 3 (5 points)

### 1) a)

$5 \times 2 - 3 \times 3 = 10 - 9 = 1$

Donc le couple $(2, 3)$ est solution de l'équation (E).

### 1) b)

On a : $5 \wedge 3 = 1$ donc l'équation (E) admet des solutions

$(x, y)$ est une solution de l'équation (E)

$\Leftrightarrow 5x - 3y = 10 \Leftrightarrow 5x - 3y = 5 \times 2 - 3 \times 3$

$\Leftrightarrow 5x - 5 \times 2 = 3y - 3 \times 3 \Leftrightarrow 5(x-2) = 3(y-3)$

$\left. \begin{array}{l} 3\ divise\ 5\,(x-2) \\ 5 \wedge 3 = 1 \end{array} \right\} \xrightarrow{\textit{Lemme de Gauss}} 3\ divise\ (x-2)$

$\Rightarrow$ il existe un entier relatif $k$ tel que $x - 2 = 3k$

$\Rightarrow x = 3k + 2$ avec $k \in \mathbb{Z}$

Or $5(x-2) = 3(y-3)$ alors $5 \times 3k = 3(y-3)$ donc $5k = y - 3$

Donc $y = 5k + 3$

$5 \times (3k+2) - 3(5k+3) = 15k + 10 - 15k - 9 = 1$

Ainsi $S_{\mathbb{Z} \times \mathbb{Z}} = \{(3k+2;\ 5k+3)\ avec\ k \in \mathbb{Z}\}$

### 2) a)

On a : $2021 = 5 \times 404 + 1$ donc $2021 \equiv 1\,[5]$

On a $2021 = 3 \times 673 + 2$ donc $2021 \equiv 2\,[3]$

D'où $2021$ est un élément de $S$.

### 2) b)

Le couple $(p, q)$ vérifie $\begin{cases} n = 5p + 1 \\ n = 3q + 2 \end{cases}$ ou $n$ est un élément de $S$.

$5p + 1 = 3q + 2 \Leftrightarrow 5p - 3q = 1$

Donc le couple $(p, q)$ est solution de l'équation (E).

### 2) c)

$n$ est un élément de $S$ alors $\begin{cases} n \equiv 1\,[5] \\ n \equiv 2\,[3] \end{cases}$

Donc il existe un couple $(p, q)$ vérifie $\begin{cases} n = 5p + 1 \\ n = 3q + 2 \end{cases}$

Donc le couple $(p, q)$ est solution de l'équation (E)

D'où $p = 3k + 2$ et $q = 5k + 3$ avec $k \in \mathbb{Z}$

Donc $n = 5p + 1 = 5(3k+2) + 1 = 15k + 10 + 1 = 15k + 11$

Ainsi $n \equiv 11\,[15]$

### 3) a)

On a : $2021 \equiv 1\,[5]$ donc $2021^{2021} \equiv 1^{2021}\,[5]$

D'où $2021^{2021} \equiv 1\,[5]$

### 3) b)

On a $2021 \equiv 2\,[3]$ donc $2021^2 \equiv 4\,[3]$

D'où $2021^2 \equiv 1\,[3]$

$2021^{2021} \equiv 2021^{2 \times 1010 + 1}\,[3]$ donc $2021^{2021} \equiv (2021^2)^{1010} \times 2021^1\,[3]$

donc $2021^{2021} \equiv 1^{1010} \times 2\,[3]$

d'où $2021^{2021} \equiv 2\,[3]$

### 3) c)

On a $2021^{2021} \equiv 1\,[5]$ et $2021^{2021} \equiv 2\,[3]$

Donc $2021^{2021}$ est un élément de $S$

Donc $2021^{2021} \equiv 11\,[15]$

D'où le reste de la division euclidienne de $2021^{2021}$ est $11$

## Exercice 4 (6 points)

### 1) a)

$\lim\limits_{x \to -\infty} f(x) = \lim\limits_{x \to -\infty} e^x - \dfrac{1}{2}x^2 = -\infty$ (car $\lim\limits_{x \to -\infty} e^x = 0$)

$\lim\limits_{x \to -\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to -\infty} \dfrac{e^x - \frac{1}{2}x^2}{x} = \lim\limits_{x \to -\infty} \dfrac{e^x}{x} - \dfrac{x}{2} = +\infty$ (car $\lim\limits_{x \to -\infty} \dfrac{e^x}{x} = 0$)

La courbe $(C)$ admet une branche parabolique de direction celle de l'axe des ordonnées au voisinage de $(-\infty)$

### 1) b)

$\lim\limits_{x \to +\infty} f(x) = \lim\limits_{x \to +\infty} e^x - \dfrac{1}{2}x^2 = \lim\limits_{x \to +\infty} x^2\left(\dfrac{e^x}{x^2} - \dfrac{1}{2}\right) = +\infty$ (car $\lim\limits_{x \to +\infty} \dfrac{e^x}{x^2} = +\infty$)

$\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to +\infty} \dfrac{e^x - \frac{1}{2}x^2}{x} = \lim\limits_{x \to +\infty} \dfrac{e^x}{x} - \dfrac{x}{2} = \lim\limits_{x \to +\infty} x\left(\dfrac{e^x}{x^2} - \dfrac{1}{2}\right) = +\infty$

La courbe $(C)$ admet une branche parabolique de direction celle de l'axe des ordonnées au voisinage de $(+\infty)$

### 2) a)

Pour tout $x \in \mathbb{R}$ on a : $f'(x) = e^x - x$

Pour tout $x \in \mathbb{R}$ on a : $f''(x) = e^x - 1$

### 2) b)

$e^x - 1 \geq 0 \Leftrightarrow e^x \geq 1$

$\Leftrightarrow x \geq 0$

| $x$ | $-\infty$ | | $0$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f''(x)$ | | $-$ | $0$ | $+$ | |
| $f'$ | | $\searrow$ | $1$ | $\nearrow$ | |

$f'$ admet un minimum absolu en 0 égale a 1

Donc pour tout $x \in \mathbb{R}$ on a : $f'(x) \geq 1$

### 2) c)

| $x$ | $-\infty$ | | $+\infty$ |
|---|---|---|---|
| $f'(x)$ | | $+$ | |
| $f$ | $-\infty$ | $\nearrow$ | $+\infty$ |

### 2) d)

On a $f$ est continue et strictement croissante sur $\mathbb{R}$

Donc $f$ réalise une bijection de $\mathbb{R}$ sur $f(\mathbb{R}) = ]-\infty; +\infty[$

Or $0 \in ]-\infty ; +\infty[$ donc l'équation $f(x) = 0$ admet dans $\mathbb{R}$ une unique solution $\alpha$.

On a : $f(-1) = e^{-1} - \dfrac{1}{2} = \dfrac{1}{e} - \dfrac{1}{2} < 0$

On a : $f(-0{,}8) = e^{-0{,}8} - \dfrac{1}{2} \times (-0{,}8)^2 > 0$

Donc $-1 < \alpha < -0{,}8$

### 3) a)

La dérivée seconde s'annule et change de signe en 0 et $f(0) = 1$

Donc le point $K(0,1)$ est un point d'inflexion de la courbe $(C)$

### 3) b)

Une équation de la tangente à $(C)$ au point $K$ est : $y = f'(0)(x-0) + f(0)$

Or $f(0) = 1$ et $f'(0) = 1$, donc $T : y = x + 1$ est la tangente à $(C)$ au point $K$.

### 4) a)

Pour tout $\mathbb{R}$, $g'(x) = f'(x) - 1$

Pour tout $x \in \mathbb{R}$, $g'(x) \geq 0$ car $f'(x) \geq 1$

D'où la fonction $g$ est croissante

### 4) b)

$g(0) = f(0) - (0 + 1) = 1 - 1 = 0$

$g$ est croissante sur $\mathbb{R}$

- si $x < 0$ alors $g(x) < g(0)$ donc $g(x) < 0$
- si $0 \leq x$ alors $g(0) \leq g(x)$ donc $0 \leq g(x)$

| $x$ | $-\infty$ | | $0$ | | $+\infty$ |
|---|---|---|---|---|---|
| $g(x)$ | | $-$ | $0$ | $+$ | |

### 4) c)

| $x$ | $-\infty$ | | $0$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f(x) - y = g(x)$ | | $-$ | $0$ | $+$ | |
| Position | | $T\,/\,(C)$ | $T \cap (C)$ | $(C)\,/\,T$ | |

> [Figure-2 : schéma de position relative — les branches partent de la valeur nulle en $x=0$ (point cerclé) : branche gauche étiquetée $T\,/\,(C)$, point $T \cap (C)$, branche droite $(C)\,/\,T$.]

### 4) d)

> [Figure-3 : tracé (réponse à la question 4) d) du sujet) dans le repère $(O,\vec{i},\vec{j})$ gradué de $-5$ à $4$ sur Ox et de $-4$ à $5$ sur Oy : la tangente $T : y = x+1$ (droite noire) et la courbe $(C)$ de $f$ (étiquetée $(C)$) ; les deux courbes se touchent en $K(0;1)$ (point d'inflexion, marqué par une pointe noire), avec $(C)$ au-dessus de $T$ pour $x > 0$ et en dessous pour $x < 0$ ; $(C)$ descend très vite vers $-\infty$ à gauche et monte très vite à droite.]

> (Le corrigé officiel ne comporte pas de section numérotée pour la question 4) d) du sujet : la réponse est apportée graphiquement, voir Figure-3.)

### 5)

$A = \int_{\alpha}^{0} |f(x)|\ dx = \int_{\alpha}^{0} f(x)\ dx = \int_{\alpha}^{0} e^x - \dfrac{1}{2}x^2\ dx$

$= \left[e^x - \dfrac{1}{6}x^3\right]_{\alpha}^{0} = (e^0 - 0) - \left(e^\alpha - \dfrac{1}{6}\alpha^3\right) = 1 - e^\alpha + \dfrac{1}{6}\alpha^3$

Or $f(\alpha) = 0 \Rightarrow e^\alpha = \dfrac{1}{2}\alpha^2$

Donc $A = \dfrac{1}{6}\alpha^3 - \dfrac{1}{2}\alpha^2 + 1$ (ua)