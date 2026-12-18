---
subject: Mathématiques
section: Sciences de l'informatique
year: 2008
session: Contrôle
---

# Exercice 1 (4 points)

**1)** Le plan complexe est muni d'un repère orthonormé $(O, \vec{u}, \vec{v})$. On considère les points $A$ et $B$ d'affixes respectives $z_A = 1 + i$ et $z_B = -1 + i$.

- a) Montrer que le triangle $OAB$ est isocèle et rectangle.
- b) Déterminer l'affixe du point $C$ tel que $OACB$ est un carré.

**2)** On considère, dans l'ensemble $\mathbb{C}$ des nombres complexes, l'équation $(E) : z^2 + ibz - 2 = 0$ où $b$ est un nombre réel.

- a) Déterminer $b$ pour que $(1 + i)$ soit une solution de l'équation $(E)$.
- b) Pour la valeur de $b$ trouvée, déterminer la deuxième solution de l'équation $(E)$.

# Exercice 2 (6 points)

On considère une fonction $f$ définie, continue et dérivable sur $\mathbb{R} \setminus \{2\}$ et dont le tableau de variation est le suivant :

| $x$ | $-\infty$ |  | $-1$ |  | $2$ |  | $+\infty$ |
|---|---|---|---|---|---|---|---|
| $f'(x)$ |  | $-$ | $0$ | $+$ | ‖ | $+$ |  |
| $f$ | $1$ | $\searrow$ | $0$ | $\nearrow +\infty$ | ‖ | $-\infty \nearrow$ | $-3$ |

On note $\mathscr{C}$ la courbe représentative de $f$ dans un repère orthonormé.

**1)** Répondre par vrai ou faux sans justification.

- a) $0$ est un minimum local de $f$.
- b) La droite d'équation $x = 2$ est une asymptote à $\mathscr{C}$.
- c) La droite d'équation $y = -3$ est une asymptote à $\mathscr{C}$.
- d) La courbe $\mathscr{C}$ admet une asymptote oblique.

**2)** Déterminer le signe de $f'(x)$ pour $x \in\, ]-\infty, 2[\ \cup\ ]2, +\infty[$.

**3)** Soit la fonction $g$ définie par : $g(x) = \ln(|f(x)|)$.

- a) Montrer que $g$ est définie sur l'ensemble $\mathbb{R} \setminus \{-1, 2\}$.
- b) Donner le tableau de variation de $g$.
- c) Donner une allure de la courbe $\mathscr{C}'$ de $g$ dans un repère orthonormé.

# Exercice 3 (5 points)

Un graphe orienté $G$ de sommets ①, ②, ③ et ④ est défini par sa matrice

$$M = \begin{pmatrix} 0 & 0 & 1 & 1 \\ 1 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 1 & 0 \end{pmatrix}$$

**1)**

- a) Quel est le nombre d'arcs aboutissant au sommet ③ ?
- b) Quel est le nombre d'arcs issus du sommet ③ ?

**2)** Dessiner le graphe $G$.

**3)** Donner deux chemins de longueur 3 allant du sommet ② au sommet ①.

# Exercice 4 (5 points)

**1)** Soit dans $\mathbb{Z} \times \mathbb{Z}$ l'équation $(E) : 11x - 5y = 2$.

- a) Vérifier que $(2, 4)$ est une solution de $(E)$.
- b) Montrer que $(x, y)$ est solution de $(E)$ si et seulement si : $11(x - 2) = 5(y - 4)$.
- c) En déduire les solutions de $(E)$.

**2)** Soit $n$ un entier naturel non nul. On pose $a = 5n + 2$ et $b = 7n + 5$.

- a) Calculer $7a - 5b$ et en déduire que $PGCD(a, b) = 1$ ou $PGCD(a, b) = 11$.
- b) Déterminer, en utilisant 1), les entiers naturels non nuls $n$ tels que $PGCD(a, b) = 11$.


---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Corrigé (Mathématiques) —
> Section : Sciences de l'Information — Session de contrôle 2008 »). Rédaction d'origine conservée,
> y compris les coquilles d'impression. Les figures sont décrites en `> [Figure-N : ...]` ou
> reproduites en tableau GFM.
> Note de transcription : le document source structure chaque exercice en « Contenu » et « Aptitudes
> visées ». À la question 2) de l'exercice 2, le tableau est intitulé « f(x) » dans le document
> source alors que la question porte sur le signe de f'(x) ; il est reproduit tel quel et signalé.

## Exercice 1 (4 points)

**Contenu :** Nombres complexes

**Aptitudes visées :** Déterminer le module d'un nombre complexe, résoudre une équation du second
degré à coefficients complexes.

### 1) a)

$OA = OB = \sqrt{2} \Rightarrow OAB$ est isocèle rectangle en $A$.

### 1) b)

Pour que $OABC$ soit un carré il suffit que $\overrightarrow{OB} = \overrightarrow{AC}$

$\overrightarrow{OB} = \overrightarrow{AC} \Leftrightarrow z_{\overrightarrow{OB}} = z_{\overrightarrow{AC}} \Leftrightarrow -1 + i = z_C - (1 + i) \Leftrightarrow z_C = 2i$

### 2) a)

$(1 + i)$ est solution de $(E)$ $\Leftrightarrow (1 + i)^2 + ib(1 + i) - 2 = 0$ $\Leftrightarrow b = \dfrac{2 - 2i}{-(1 - i)} = -2$

### 2) b)

$z^2 - 2iz - 2 = 0$, $\Delta' = 1$

$S_{\mathbb{C}} = \{\, z_1 = 1 + i\ ;\ z_2 = -1 + i\, \}$

## Exercice 2 (6 points)

**Contenu :** Fonctions numériques d'une variable réelle.

**Aptitudes visées :** Exploiter un tableau de variation pour : donner des asymptotes; le signe
d'une fonction, des solutions d'une équation, tracer la courbe d'une fonction.

### 1)

**a)** Vrai **b)** Vrai **c)** Vrai **d)** Faux

### 2)

| $x$ | $-\infty$ |  | $2$ |  | $+\infty$ |
|---|---|---|---|---|---|
| $f(x)$ |  | $+$ | ‖ | $-$ |  |

> (Le corrigé officiel intitule ce tableau « f(x) » et donne le signe de $f(x)$, alors que la
> question porte sur le signe de $f'(x)$.)

### 3)

**a)** $D_g = \{\, x \in D_f\ /\ |f(x)| \neq 0\, \}$

Or $D_f = \mathbb{R} \setminus \{2\}$ et $f(x) = 0 \Leftrightarrow x = -1$

d'où $D_g = \mathbb{R} \setminus \{-1\ ;\ 2\}$

**b)**

| $x$ | $-\infty$ |  | $-1$ |  | $2$ |  | $+\infty$ |
|---|---|---|---|---|---|---|---|
| $g'(x)$ |  | $-$ |  | $+$ |  | $-$ |  |
| $g(x)$ | $0$ | $\searrow$ | $-\infty$ | $\nearrow$ | $+\infty$ ‖ $+\infty$ | $\searrow$ | $\ln 3$ |

**c)**

> [Figure-1 : allure de la courbe $\mathscr{C}'$ de $g$ dans un repère orthonormé — droites verticales
> d'équations $x = -1$ et $x = 2$ (asymptotes) et droite horizontale d'équation $y = \ln 3$ ; la
> courbe part de $0$ en $-\infty$, descend vers $-\infty$ au voisinage de $-1$, remonte de $-\infty$
> à $+\infty$ entre $-1$ et $2$ en coupant l'axe des abscisses, puis descend de $+\infty$ au
> voisinage de $2$ vers $\ln 3$ en $+\infty$.]

## Exercice 3 (5 points)

**Contenu :** Graphes orientés.

**Aptitudes visées :** Reconnaitre un graphe à partir de sa matrice associée, reconnaitre une
chaîne eulérienne.

### 1)

**a)** Trois arcs ; $\sum\limits_{i=1}^{4} a_{i3} = 3$ (arcs rentrants)

**b)** Un seul arc ; $\sum\limits_{j=1}^{4} a_{3j} = 1$ (arcs sortants)

### 2)

> [Figure-2 : dessin du graphe $G$ — sommets ① en haut à gauche, ② en haut à droite, ④ en bas à
> gauche et ③ en bas à droite, reliés par les sept arcs de la matrice $M$ (①→③, ①→④, ②→①, ②→③,
> ③→④, ④→①, ④→③).]

### 3)

(2) → (3) → (4) → (1)

(2) → (1) → (4) → (1)

## Exercice 4 (5 points)

**Contenu :** Arithmétique : résolution des équations du type : ax+by=c

**Aptitudes visées :** Connaître et utiliser les propriétés de la divisibilité dans ℤ, Calculer
le pgcd de deux entiers, reconnaitre que deux entiers sont premiers entre eux, résoudre dans ℤ²,
des équations du type : ax+by=c.

### 1)

**a)** $11 \times 2 - 5 \times 4 = 2$

**b)** $\begin{cases} 11x - 5y = 2 \\ 11 \times 2 - 5 \times 4 = 2 \end{cases} \Leftrightarrow 11(x - 2) = 5(y - 4)$

**c)** $11 \wedge 5 = 1$ donc $(x - 2) = 5k \Leftrightarrow x = 2 + 5k$ et $y = 4 + 11k$ ($k \in \mathbb{Z}$)

$S_{\mathbb{Z}^2} = \{\, (2 + 5k\ ,\ 4 + 11k)\ ,\ k \in \mathbb{Z}\, \}$

### 2)

**a)** $7a - 5b = 35n + 14 - 35n - 25 = -11$

$PGCD(a, b)$ divise $-11$ d'où $PGCD(a, b) = 1$ ou $PGCD(a, b) = 11$

**b)** $\begin{cases} 11\ \text{divise}\ a \\ 11\ \text{divise}\ b \end{cases}$ $\Leftrightarrow$ $\begin{cases} a = 11a' \\ b = 11b' \end{cases}$ ( $PGCD(a', b') = 1$ ) $\Leftrightarrow 5n + 2 = 11a'$ $\Leftrightarrow 11a' - 5n = 2$

d'après 1) $a' = 2 + 5k$, $n = 4 + 11k$, $k \in \mathbb{Z}$

$a = 11a' = 22 + 55k$, $b = 7n + 5 = 7(4 + 11k) + 5 = 77k + 33$, $k \in \mathbb{Z}$

$S_{\mathbb{Z}^2} = \{\, (22 + 55k\ ,\ 33 + 77k)\ ,\ k \in \mathbb{Z}\, \}$
