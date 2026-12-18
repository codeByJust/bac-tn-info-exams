---
subject: Mathématiques
section: Sciences de l'informatique
year: 2019
session: Contrôle
---

# Exercice 1 : (4,5 points)

**1)**

- a) Montrer que les racines carrées de $7 - 24i$ sont $4 - 3i$ et $(-4) + 3i$.
- b) Résoudre dans $\mathbb{C}$ l'équation $(E) : z^2 + (2 - 5i)z - 7 + i = 0$.

Dans le plan complexe rapporté à un repère orthonormé direct, on considère les points $A$, $B$ et $M$ d'affixes respectives $z_1 = 1 + i$, $z_2 = -3 + 4i$ et $z_3 = \alpha - i\alpha$, où $\alpha$ est un réel non nul.

**2)**

- a) Montrer que $\overline{z_1}z_3 = -2i\alpha$ et déduire la nature du triangle $AOM$.
- b) Montrer que $\overline{(z_1 - z_2)}(z_1 - z_3) = 1 - 7\alpha + i(\alpha + 7)$.

Déterminer le réel $\alpha$ pour lequel les points $A$, $B$ et $M$ sont alignés.

# Exercice 2 : (4,5 points)

**1)** Montrer que $5^5 \equiv 1\,[11]$ et en déduire que $5^{2019} \equiv 9\,[11]$.

**2)** On considère dans $\mathbb{Z} \times \mathbb{Z}$ l'équation $(E) : 5x - 3y = 11$.

- a) Vérifier que $(1, -2)$ est une solution de l'équation $(E)$.
- b) Résoudre l'équation $(E)$.

**3)** Soit $(a, b)$ une solution de $(E)$ et $d = \text{P.G.C.D.}(a, b)$.

Montrer que les valeurs possibles de $d$ sont $1$ et $11$.

**4)** Soit $n = 3 \times 16^{2019} + 1$.

- a) Déterminer le reste de la division euclidienne de $n$ par $11$.
- b) Déterminer alors $\text{P.G.C.D.}\left(3 \times 16^{2019} + 1\ ;\ 5 \times 16^{2019} - 2\right)$.

# Exercice 3 : (6,5 points)

**1)** On donne ci-dessous le tableau de variation de la fonction $g$ définie sur $\mathbb{R}$ par $g(x) = xe^{x-1} - 1$.

| $x$ | $-\infty$ | | $-1$ | | $+\infty$ |
|---|---|---|---|---|---|
| $g'(x)$ | | $-$ | $\phi$ | $+$ | |
| $g(x)$ | $-1$ | ↘ | $g(-1)$ | ↗ | $+\infty$ |

- a) Calculer $g(1)$.
- b) Déduire le signe de $g(x)$.

Dans la suite, on considère la fonction $f$ définie sur $\mathbb{R}$ par $f(x) = (x - 1)e^{x-1} - x$.

On désigne par $(C)$ sa courbe représentative dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**2)**

- a) Calculer $\lim\limits_{x \to -\infty} f(x)$.
- b) Montrer que la droite $\Delta : y = -x$ est une asymptote à $(C)$ au voisinage de $-\infty$.
- c) Étudier la position relative de la courbe $(C)$ et la droite $\Delta$.

**3)** Montrer que $\lim\limits_{x \to +\infty} f(x) = +\infty$ et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = +\infty$.

Interpréter graphiquement les résultats.

**4)**

- a) Montrer que pour tout $x \in \mathbb{R}$, $f'(x) = g(x)$.
- b) Dresser le tableau de variation de $f$.
- c) Montrer que l'équation $f(x) = 0$ admet dans $\mathbb{R}$ exactement deux solutions $\alpha$ et $\beta$ (on prendra $\alpha < \beta$).
- d) Justifier que $\alpha \in \,]-0{,}4\,;\ -0{,}3[$ et $\beta \in \,]1{,}8\,;\ 1{,}9[$.

**5)** Dans l'annexe ci-jointe, on donne le repère $(O, \vec{i}, \vec{j})$, la droite $\Delta$ et les réels $\alpha$ et $\beta$.

Tracer la courbe $(C)$ dans le repère $(O, \vec{i}, \vec{j})$.

**6)** Soit un réel $\lambda < -1$ et $A(\lambda)$ l'aire de la partie du plan limitée par la courbe $(C)$, la droite $\Delta$ et les droites d'équations $x = \lambda$ et $x = -1$.

- a) A l'aide d'une intégration par parties, montrer que $A(\lambda) = (\lambda - 2)e^{\lambda - 1} + 3e^{-2}$.
- b) Trouver $\lim\limits_{\lambda \to -\infty} A(\lambda)$.

# Exercice 4 : (4,5 points)

Pour les réseaux informatiques, le terme de bande passante est synonyme de taux de transfert de données.

Le tableau suivant donne l'évolution en Tunisie, entre les années 2011 et 2015, du nombre d'abonnés au réseau internet par 1000 habitants et la largeur de la bande passante internationale d'internet (en Gb/S) :

| Année $(t_i)$ | 2011 | 2012 | 2013 | 2014 | 2015 |
|---|---|---|---|---|---|
| Nombre d'abonnés au réseau internet $(x_i$ par 1000 habitants$)$ | 80 | 103 | 128 | 154 | 159 |
| Largeur de la bande internationale d'internet $(y_i$ en Gb/S$)$ | 60 | 82,5 | 90 | 130 | 180 |

*(Source : Ministère des Technologies de l'information et de communication)*

On pose $x = (x_i)$, $y = (y_i)$ et $t = (t_i)$.

**1)**

- a) Donner le coefficient de corrélation linéaire de la série $(t, x)$.
- b) Déterminer une équation de la droite de régression de $x$ en $t$.
- c) Donner une prévision de la valeur $x_i$ pour l'année $t_i = 2020$.

**2)** On envisage un ajustement exponentiel de la série $(x, y)$. Pour cela on pose $z = \ln(y)$.

Le tableau suivant donne les valeurs de $x$ et $z$ arrondies à $10^{-3}$ près :

| $x_i$ | 80 | 103 | 128 | 154 | 159 |
|---|---|---|---|---|---|
| $z_i = \ln(y_i)$ | 4,094 | 4,413 | 4,5 | 4,868 | 5,193 |

- a) Donner le coefficient de corrélation linéaire de la série $(x, z)$.
- b) En déduire qu'un ajustement affine de la série $(x, z)$ par la méthode des moindres carrés est justifié.
- c) Déterminer une équation de la droite de régression de $z$ en $x$.
- d) Établir la relation $y = Ae^{Bx}$ où $A$ et $B$ sont deux réels que l'on déterminera.

**3)** Donner une prévision de la largeur de la bande passante internationale $y_i$ pour l'année $t_i = 2020$.

## Annexe (page 4/4) — à rendre avec la copie

[Graphique Annexe : repère orthonormé $(O, \vec{i}, \vec{j})$ sur quadrillage pointillé, gradué de $-3$ à $4$ sur l'axe des abscisses et de $-2$ à $3$ sur l'axe des ordonnées ; la droite $\Delta : y = -x$ est tracée (deuxième bissectrice, passant par l'origine $O$) ; le réel $\alpha \approx -0{,}35$ est marqué sur l'axe des abscisses (point placé entre $-0{,}4$ et $-0{,}3$) ; le réel $\beta \approx 1{,}85$ est marqué sur l'axe des abscisses (point placé entre $1{,}8$ et $1{,}9$) ; à compléter : tracer la courbe $(C)$.]

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF, session contrôle 2019).
> Barème et rédaction d'origine conservés, y compris les coquilles d'impression. Les figures
> sont décrites en `> [Figure-N : ...]` ou reproduites en tableau GFM.

## Exercice 1 (4,5 points)

**1) a)** On a : $(4-3i)^2 = 4^2 - 2\times 4\times 3i + (3i)^2 = 16 - 24i - 9 = 7 - 24i$

et $(-4+3i)^2 = (-4)^2 + 2\times(-4)\times 3i + (3i)^2 = 16 - 24i - 9 = 7 - 24i$ et comme un nombre
complexe non nul possède exactement deux racines carrées alors les racines carrées de $7 - 24i$
sont $4 - 3i$ et $-4 + 3i$.

**b)** $\Delta = (2-5i)^2 - 4(-7+i) = 4 - 20i + 25 + 28 - 4i = 7 - 24i = (4-3i)^2$

Donc $z' = \dfrac{-2+5i-4+3i}{2} = -3+4i$ et $z'' = \dfrac{-2+5i+4-3i}{2} = 1+i$ d'où
$S_{\mathbb{C}} = \{1+i,\,-3+4i\}$

**2) a)** $\overline{z_1}z_3 = (1-i)(\alpha - i\alpha) = \alpha - i\alpha - i\alpha - \alpha = -2i\alpha$ avec $\alpha \in \mathbb{R}^*$

$\overline{z_1}z_3 = \overline{(z_A - z_O)}(z_M - z_O)$ est imaginaire pur donc les vecteurs $\overrightarrow{OA}$ et $\overrightarrow{OM}$ sont orthogonaux et par suite le triangle $AOM$ est rectangle en $O$.

**b)** $\overline{(z_1-z_2)}(z_1-z_3) = \left[\overline{1+i-(-3+4i)}\right]\left[1+i-(\alpha-i\alpha)\right] = (4+3i)\left[(1-\alpha)+i(1+\alpha)\right]$

$= 4(1-\alpha) + 4i(1+\alpha) + 3i(1-\alpha) - 3(1+\alpha) = 4 - 4\alpha + 4i + 4i\alpha + 3i - 3i\alpha - 3 - 3\alpha$

$= 1 - 7\alpha + i(\alpha + 7)$

**c)** On a : $\overline{(z_1-z_2)}(z_1-z_3) = \overline{(z_A-z_B)}(z_A-z_M)$

$A$, $B$ et $M$ sont alignés sig les vecteurs $\overrightarrow{AB}$ et $\overrightarrow{AM}$ sont colinéaires sig $\overline{(z_1-z_2)}(z_1-z_3) \in \mathbb{R}$ sig $\alpha + 7 = 0$ sig $\alpha = -7$

## Exercice 2 (4,5 points)

**1)** $5^5 = 3125 = 11\times 284 + 1$ donc $5^5 \equiv 1\,[11]$ ou bien
$\left.\begin{array}{l} 5^2 = 25 \equiv 3\,[11] \\ 5^3 = 125 \equiv 4\,[11] \end{array}\right\}$ donc $5^5 \equiv 12\,[11]$

d'où $5^5 \equiv 1\,[11]$

On a : $2019 = 5\times 403 + 4$ donc $5^{2019} = (5^5)^{403}\times 5^4$

On a : $\left.\begin{array}{l} 5^4 = 625 \equiv 9\,[11] \\ (5^5)^{403} \equiv 1\,[11] \end{array}\right\}$ donc $5^{2019} \equiv 9\,[11]$

**2) a)** $5\times 1 - 3(-2) = 5 + 6 = 11$ d'où $(1,-2)$ est solution de $(E)$.

**b)** On a $5x - 3y = 11$ éq $5x - 3y = 5\times 1 - 3(-2)$ éq $5(x-1) = 3(y+2)$ $(\ast\ast)$ donc $5$
divise $3(y+2)$ or $5\wedge 3 = 1$ donc d'après le lemme de Gauss $5$ divise $(y+2)$

par suite $y + 2 = 5k$ avec $k \in \mathbb{Z}$ donc $y = 5k - 2$ ; $(k \in \mathbb{Z})$

d'après $(\ast\ast)$ : $5(x-1) = 3(5k)$ donc $x = 3k + 1$ ; $(k \in \mathbb{Z})$

Réciproquement, pour $x = 3k+1$ et $y = 5k-2$, on a $5(3k+1) - 3(5k-2) = 5 + 6 = 11$

D'où $S_{\mathbb{Z}^2} = \{(3k+1\,,\,5k-2) \text{ avec } k \in \mathbb{Z}\}$

**Ou bien directement :** comme $(1,-2)$ est solution de $(E)$ alors l'ensemble des solutions
de $(E)$ est : $S_{\mathbb{Z}^2} = \{(3k+1\,,\,5k-2) \text{ avec } k \in \mathbb{Z}\}$

**3)** $d = \operatorname{pgcd}(a,b)$ donc ($d$ divise $a$) et ($d$ divise $b$)

par suite $d$ divise $(5a-3b)$ d'où $d$ divise $11$

or $d > 0$, donc $d = 1$ ou $d = 11$.

**4) a)** On a :

$16 \equiv 5\,[11]$ donc $16^{2019} \equiv 5^{2019}\,[11]$ comme $5^{2019} \equiv 9\,[11]$

alors $16^{2019} \equiv 9\,[11]$ d'où $3\times 16^{2019} + 1 \equiv 28\,[11]$

par suite $3\times 16^{2019} + 1 \equiv 6\,[11]$

Et comme $0 \leq 6 \leq 10$ alors, $6$ est le reste de la division euclidienne de $n$ par $11$.

**b)** On vérifie que $(3\times 16^{2019}+1\,;\,5\times 16^{2019}-2)$ est une solution de $(E)$

d'après **3)**, $\operatorname{pgcd}(3\times 16^{2019}+1\,;\,5\times 16^{2019}-2) = 1$ ou $\operatorname{pgcd}(3\times 16^{2019}+1\,;\,5\times 16^{2019}-2) = 11$

or $11$ ne divise pas $(3\times 16^{2019}+1)$ et c'est d'après **4) a)** donc $\operatorname{pgcd}(a,b) = 1$.

## Exercice 3 (6,5 points)

**1) a)** $g(1) = 1e^0 - 1 = 1 - 1 = 0$

**b)**

| $x$ | $-\infty$ | | $1$ | | $+\infty$ |
|---|---|---|---|---|---|
| $g(x)$ | | $-$ | $0$ | $+$ | |

**2) a)** $\lim\limits_{x \to -\infty} f(x) = \lim\limits_{x \to -\infty} (x-1)e^{x-1} - x$

On pose $X = x - 1$ donc $x = X + 1$ et comme $x \to -\infty$ alors $X \to -\infty$

Donc $\lim\limits_{x \to -\infty} f(x) = \lim\limits_{X \to -\infty} Xe^X - X - 1 = +\infty$ car $\lim\limits_{X \to -\infty} Xe^X = 0$

**b)** $\lim\limits_{x \to -\infty} f(x) - (-x) = \lim\limits_{x \to -\infty} (x-1)e^{x-1} - x - (-x) = \lim\limits_{x \to -\infty} (x-1)e^{x-1} = \lim\limits_{X \to -\infty} Xe^X = 0$ avec $X = x-1$

donc la droite $\Delta$ d'équation $y = -x$ est asymptote à $(C)$ au $V(-\infty)$

**c)** $f(x) - (-x) = (x-1)e^{x-1}$ est du signe de $(x-1)$

ainsi : sur $\left]-\infty,1\right[$, $(C)$ est au dessous de $\Delta$

sur $\left]1,+\infty\right[$, $(C)$ est au dessus de $\Delta$

$(C)$ rencontre $\Delta$ au point de coordonnées $(1,-1)$

**3)** $\lim\limits_{x \to +\infty} f(x) = \lim\limits_{x \to +\infty} (x-1)e^{x-1} - x = \lim\limits_{x \to +\infty} (x-1)\left(e^{x-1} - \dfrac{x}{x-1}\right) = \lim\limits_{x \to +\infty} (x-1)\left(e^{x-1} - \dfrac{x-1+1}{x-1}\right)$

$= \lim\limits_{x \to +\infty} (x-1)\left(e^{x-1} - 1 - \dfrac{1}{x-1}\right) = +\infty$

Et $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to +\infty} \dfrac{(x-1)e^{x-1} - x}{x} = \lim\limits_{x \to +\infty} \dfrac{x-1}{x}e^{x-1} - 1 = \lim\limits_{x \to +\infty} \left(1-\dfrac{1}{x}\right)e^{x-1} - 1 = +\infty$ donc $(C)$ admet une branche parabolique de direction l'axe des ordonnées au $V(+\infty)$

**4) a)** Pour tout $x \in \mathbb{R}$, $f'(x) = e^{x-1} + (x-1)e^{x-1} - 1 = e^{x-1} + xe^{x-1} - e^{x-1} - 1 = xe^{x-1} - 1 = g(x)$

**b)**

| $x$ | $-\infty$ | | $1$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f'(x)$ | | $-$ | $0$ | $+$ | |
| $f(x)$ | $+\infty$ | ↘ | $-1$ | ↗ | $+\infty$ |

**c)** $\ast$ $f$ est continue et strictement décroissante sur $\left]-\infty,1\right]$ donc elle réalise une bijection de $\left]-\infty,1\right]$ sur $f\left(\left]-\infty,1\right]\right) = \left[-1,+\infty\right[$

or $0 \in \left[-1,+\infty\right[$ donc il existe un unique réel $\alpha \in \left]-\infty,1\right]$ tel que $f(\alpha) = 0$.

$\ast$ $f$ est continue et strictement croissante sur $\left[1,+\infty\right[$ donc elle réalise une bijection de $\left[1,+\infty\right[$ sur $f\left(\left[1,+\infty\right[\right) = \left[-1,+\infty\right[$

or $0 \in \left[-1,+\infty\right[$ donc il existe un unique réel $\beta \in \left[1,+\infty\right[$ tel que $f(\beta) = 0$

**d)** $f(-0{,}4)\times f(-0{,}3) = 0{,}055\times(-0{,}054) < 0$ donc $\alpha \in \left]-0{,}4\,;-0{,}3\right[$

$f(1{,}8)\times f(1{,}9) = -0{,}019\times 0{,}313 < 0$ donc $\beta \in \left]1{,}8\,;1{,}9\right[$

**5)** > [Figure-2 : tracé dans le repère orthonormé $(O,\vec{i},\vec{j})$ de la courbe $(C)$ : décroissante de $+\infty$ à gauche, minimum $-1$ en $x = 1$, puis croissante vers $+\infty$ ; la droite asymptote $\Delta : y = -x$ est tracée en pointillé (tangente visuelle en $-\infty$) ; les zéros $\alpha \approx -0{,}35$ et $\beta \approx 1{,}85$ sont marqués sur l'axe des abscisses.]

> [Le corrigé numérote cette question **5)** alors que le sujet la numérote **6)** (la figure est la question 5 du sujet).]

**5) a)** $A(\lambda) = \displaystyle\int_{\lambda}^{-1} \left|f(x) - (-x)\right|dx = \int_{\lambda}^{-1} (x-1)e^{x-1}dx$ car $(C)$ est au dessus de $\Delta$ sur $\left]-\infty,1\right]$

On pose $u(x) = x-1$ \quad $u'(x) = 1$

$v'(x) = e^{x-1}$ \quad $v(x) = e^{x-1}$

Les fonctions précédentes sont continues sur $[\lambda\,,\,-1]$

$A(\lambda) = \left[(x-1)e^{x-1}\right]_{\lambda}^{-1} - \displaystyle\int_{\lambda}^{-1} e^{x-1}dx = \left[(x-1)e^{x-1}\right]_{\lambda}^{-1} - \left[e^{x-1}\right]_{\lambda}^{-1} = (\lambda-2)e^{\lambda-1} + 3e^{-2}$ (ua)

**b)** $\lim\limits_{\lambda \to -\infty} A(\lambda) = \lim\limits_{\lambda \to -\infty} (\lambda-2)e^{\lambda-1} + 3e^{-2} = \lim\limits_{\lambda \to -\infty} \underbrace{(\lambda-1)e^{\lambda-1}}_{\to 0} - \underbrace{e^{\lambda-1}}_{\to 0} + 3e^{-2} = 3e^{-2}$ (ua)

## Exercice 4 (4,5 points)

**1) a)** A l'aide de la calculatrice on obtient : $r = 0{,}9839$

**b)** $\Delta : x = 20{,}9t - 41946{,}9$

**c)** Pour $t_i = 2020$ on obtient $x_i = 271{,}1 = 271$ abonnés.

**2) a)** $r = 0{,}9541$

**b)** $r > 0{,}75$ donc on a une forte corrélation entre $x$ et $z$ et l'ajustement affine est justifié.

**c)** $\Delta' : z = 0{,}012x + 3{,}106$

**d)** $z = \ln(y) = 0{,}012x + 3{,}106$ donc $y = e^{0{,}012x+3{,}106} = e^{3{,}106}e^{0{,}012x}$

On pose $A = e^{3{,}106} = 22{,}332$ et $B = 0{,}012$

**3)** Pour $t = 2020$ on a $x = 271$ et $y \simeq 277{,}1$ Gb/S.
