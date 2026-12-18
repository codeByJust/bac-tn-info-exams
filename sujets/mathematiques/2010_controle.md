---
subject: Mathématiques
section: Sciences de l'informatique
year: 2010
session: Contrôle
---

> **Note de transcription :** la première version de ce fichier contenait un sujet erroné
> (celui d'un autre examen). Il a été retranscrit intégralement depuis le PDF sujet officiel
> « Examen du Baccalauréat — Session de Juin 2010, session de contrôle, section Sciences de
> l'informatique, épreuve de Mathématiques (durée 3h, coefficient 3) ».

# Exercice 1 (4 points)

*Pour chacune des questions suivantes une seule des trois réponses proposées est exacte.
Le candidat indiquera sur sa copie le numéro de la question et la lettre correspondante à la
réponse choisie. Aucune justification n'est demandée.*

**1)** L'équation (E) : $21x + 4y = 25$, admet dans $\mathbb{Z} \times \mathbb{Z}$

- a) une infinité de solutions.  b) une seule solution.  c) zéro solution.

**2)** Pour tout entier naturel non nul $n$, $\text{PGCD}(2n, 2n + 1)$ est égal à

- a) $1$.  b) $2n$.  c) $2n + 1$.

**3)** Soit $n$ un entier naturel et $A = 1 + 3^{2n}$.
Le reste de la division euclidienne de $A$ par $4$ est

- a) $0$.  b) $1$.  c) $2$.

**4)** L'entier $9^{2010} + 4$ est divisible par

- a) $3$.  b) $4$.  c) $5$.

# Exercice 2 (5 points)

On considère, dans l'ensemble $\mathbb{C}$ des nombres complexes, l'équation

$$(E) : z^2 - (1 - 3i)z - (4 + 3i) = 0.$$

**1)**

- a) Calculer $(3 + i)^2$.
- b) Résoudre l'équation $(E)$.

**2)** Le plan complexe est rapporté à un repère orthonormé $(O, \vec{u}, \vec{v})$. On considère
les points $A$, $B$ et $C$ d'affixes respectives $2 - i$, $-1 - 2i$ et $1 - 3i$.

- a) Placer les points $A$, $B$ et $C$ dans le repère $(O, \vec{u}, \vec{v})$.
- b) Montrer que OACB est un carré.

# Exercice 3 (5 points)

On considère la suite $(u_n)$ définie sur $\mathbb{N}$ par

$$\begin{cases} u_0 = 2 \\ u_{n+1} = \dfrac{1}{2}u_n + 3, \text{ pour tout } n \in \mathbb{N}. \end{cases}$$

**1)**

- a) Montrer par récurrence que pour tout $n \in \mathbb{N}$, $u_n < 6$.
- b) Montrer que la suite $(u_n)$ est croissante.
- c) En déduire que $(u_n)$ est convergente et trouver sa limite.

**2)** Soit la suite $(v_n)$ définie sur $\mathbb{N}$ par $v_n = u_n - 6$.

- a) Montrer que $(v_n)$ est une suite géométrique dont on précisera la raison et le premier
  terme $v_0$.
- b) Exprimer $v_n$ puis $u_n$ en fonction de $n$.
- c) Retrouver la limite de $(u_n)$.

# Exercice 4 (6 points)

Dans le graphique ci-contre, $(\mathscr{C})$ désigne la courbe représentative dans un repère
orthonormé d'une fonction $f$ définie et dérivable sur $\mathbb{R}$. On suppose que :

- l'axe des abscisses est une asymptote à $(\mathscr{C})$ au voisinage de $+\infty$ ;
- $(\mathscr{C})$ admet une branche parabolique de direction l'axe des ordonnées au voisinage
  de $-\infty$ ;
- la droite $(T)$ d'équation $y = e$ est la tangente à $(\mathscr{C})$ au point d'abscisse $-1$.

> [Graphique : repère orthonormé, graduations de $-4$ à $4$ sur l'axe des abscisses et de $-4$
> à $4$ sur l'axe des ordonnées ; la courbe $(\mathscr{C})$ monte de $-\infty$, coupe l'axe des
> abscisses en $-2$, passe par un maximum au point $(-1, e)$ où la tangente horizontale $(T)$
> d'équation $y = e$ est tracée (trait horizontal), puis décroît en s'approchant de l'axe des
> abscisses vers $+\infty$.]

**1)** Donner par lecture graphique :

- a) $f(-2)$, $f(0)$ et $f'(-1)$. ($f'$ désigne la fonction dérivée de $f$).
- b) $\lim\limits_{x \to +\infty} f(x)$, $\lim\limits_{x \to -\infty} f(x)$ et
  $\lim\limits_{x \to -\infty} \dfrac{f(x)}{x}$.
- c) Le signe de $f(x)$ suivant les valeurs de $x$.

**2)** On suppose dans la suite que pour tout réel $x$, $f(x) = (x + 2)e^{-x}$.

- a) Calculer $f'(x)$ et vérifier que $f(x) = e^{-x} - f'(x)$.
- b) En déduire une primitive $F$ de la fonction $f$ sur $\mathbb{R}$.
- c) Calculer l'aire du domaine limité par la courbe $(\mathscr{C})$, les deux axes des
  coordonnées et la droite d'équation $x = -2$.


---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « CORRIGE » — session de
> contrôle 2010, Mathématiques, Sciences de l'informatique). Rédaction d'origine conservée, y
> compris les coquilles d'impression. Les figures sont décrites en `> [Figure-N : ...]` ou
> reproduites en tableau GFM.
> Note de transcription : le document source structure chaque exercice en « Contenu », « Aptitudes
> visées » et « Corrigé » et rend les symboles ℕ et ℝ par « IN » et « IR » ; ils sont restitués ici.

## Exercice 1 (4 points)

**Contenu :** Arithmétique : Congruence dans Z, solutions d'une équation du type $ax+by = c$
où a, b et c sont des entiers relatifs, calcul du PGCD, calcul du reste de la division
euclidienne dans Z, divisibilité dans Z.

**Aptitudes visées :** Résoudre dans Z², une équation du type ax + by = c, déterminer le pgcd de
deux entiers, décider de la divisibilité d'un nombre par un autre.

**Corrigé :**

| Question | (1) | (2) | (3) | (4) |
|---|:---:|:---:|:---:|:---:|
| Réponse | a | a | c | c |

## Exercice 2 (5 points)

**Contenu :** Nombres complexes : Equation complexe du second degré, nature d'un
quadrilatère.

**Aptitudes visées :** Résoudre une équation complexe du second degré, interpréter
géométriquement les affixes de points pour : déterminer la nature d'un quadrilatère
(caractéristiques d'un carré).

**Corrigé :**

### 1) a)

Il s'agit d'un développement utilisant une identité remarquable : $(3+i)^2 = 9-1+6i = 8+6i$

### 1) b)

Il s'agit d'une équation complexe du second : $(E) : z^2-(1-3i)z-(4+3i) = 0$

Le discriminant est : $\Delta = \left(-(1-3i)\right)^2-4\times 1\times\left(-(4+3i)\right) = -8-6i+16+12i = 8+6i = (3+i)^2$

Donc les solutions sont $z' = \dfrac{1-3i+3+i}{2} = 2-i$ et $z' = \dfrac{1-3i-3-i}{2} = -1-2i$.

$S_{\mathbb{C}} = \{\ 2-i\ ;\ -1-2i\ \}$.

### 2) a)

$z_A = 2-i$, $z_B = -1-2i$ et $z_C = 1-3i$

> [Figure-1 : repère orthonormé $(O,\vec{u},\vec{v})$ avec pointillés de grille ; points
> $O(0\,;\,0)$, $A(2\,;\,-1)$, $B(-1\,;\,-2)$ et $C(1\,;\,-3)$ marqués (points bleus) ; le
> quadrilatère $OACB$ est grisé en gris.]

### 2) b)

b- $\mathrm{aff}(\overrightarrow{OA}) = z_A = 2-i$ et $\mathrm{aff}(\overrightarrow{BC}) = z_C-z_B = 1-3i+1+2i = 2-i = \mathrm{aff}(\overrightarrow{OA})$

donc $\overrightarrow{OA} = \overrightarrow{BC}$ d'où OACB est parallélogramme.

$OA = |z_A| = |2-i| = \sqrt{5}$ et $OB = |z_B| = |-1-2i| = \sqrt{5}$ donc $OA = OB$ ainsi OACB est un losange.

$\overrightarrow{OA}\begin{pmatrix} 2 \\ -1 \end{pmatrix}$ et $\overrightarrow{OB}\begin{pmatrix} -1 \\ -2 \end{pmatrix}$, $2\times(-1)+(-1)\times(-2) = -2+2 = 0$ donc $\overrightarrow{OA} \perp \overrightarrow{OB}$ et par suite OACB est un
carré.

## Exercice 3 (5 points)

**Contenu :** suites réelles, raisonnement par récurrence, suite géométrique, convergence d'une
suite, limite d'une suite.

**Aptitudes visées :** Montrer une proposition par récurrence, montrer qu'une suite est
convergente, reconnaitre une suite géométrique et ses propriétés, déterminer la limite d'une
suite.

**Corrigé :**

On considère la suite $(u_n)$ définie sur $\mathbb{N}$ par : $\begin{cases} u_0 = 2 \\ u_{n+1} = \dfrac{1}{2}u_n+3 \end{cases}$ pour tout $n \in \mathbb{N}$

### 1) a)

Utilisation du principe de raisonnement par récurrence :

* Pour $n = 0$ : $u_0 = 2 < 6$
* Soit $n \in \mathbb{N}$, supposons que $u_n < 6$ et démontrons que $u_{n+1} < 6$

$u_n < 6 \Leftrightarrow \dfrac{1}{2}u_n < 3 \Leftrightarrow \dfrac{1}{2}u_n+3 < 6$ d'où $u_{n+1} < 6$

D'où la conclusion.

### 1) b)

Sens de variation de la suite : pour tout $n \in \mathbb{N}$ on a :

$u_{n+1}-u_n = \dfrac{1}{2}u_n+3-u_n = -\dfrac{1}{2}u_n+3 = -\dfrac{1}{2}(u_n-6)$

or $u_n < 6$ donc $u_{n+1}-u_n \geq 0$ et par suite $(u_n)$ est croissante.

### 1) c)

On a : $\begin{cases} (u_n)\ \text{est croissante} \\ (u_n)\ \text{est majorée par } 6 \end{cases}$ donc $(u_n)$ est convergente

$u_{n+1} = \dfrac{1}{2}u_n+3$ donc $\lim\limits_{n \to +\infty} u_{n+1} = \lim\limits_{n \to +\infty} \left(\dfrac{1}{2}u_n+3\right) \Leftrightarrow \ell = \dfrac{1}{2}\ell+3$ d'où $\ell = 6$

### 2)

Soit la suite $(v_n)$ définie sur $\mathbb{N}$ par : $v_n = u_n-6$

### 2) a)

Pour tout $n \in \mathbb{N}$ on a : $v_{n+1} = u_{n+1}-6 = \dfrac{1}{2}u_n+3-6 = \dfrac{1}{2}u_n-3 = \dfrac{1}{2}(u_n-6) = \dfrac{1}{2}v_n$

ainsi $(v_n)$ est une suite géométrique de raison $q = \dfrac{1}{2}$ et de premier terme

$v_0 = u_0-6 = 2-6 = -4$

### 2) b)

$v_n = v_0 q^n = -4\left(\dfrac{1}{2}\right)^n$. D'autre part $v_n = u_n-6 \Leftrightarrow u_n = v_n+6 = -4\left(\dfrac{1}{2}\right)^n+6$

### 2) c)

$\lim\limits_{n \to +\infty} v_n = \lim\limits_{n \to +\infty} -4\left(\dfrac{1}{2}\right)^n = 0$ et puisque pour tout $n \in \mathbb{N}$, $u_n = v_n+6$ donc $\lim\limits_{n \to +\infty} u_n = 6$

## Exercice 4 (6 points)

**Contenu :** Etude de fonctions (lecture d'une courbe), fonction exponentielle, dérivabilité,
primitive d'une fonction, calcul d'une intégrale en utilisant une primitive.

**Aptitudes visées :** lire graphiquement une courbe pour déterminer : les limites, le signe d'une
fonction, calculer la dérivée d'une fonction, trouver une primitive puis calculer une aire.

> [Figure-2 : repère orthonormé avec pointillés de grille ; la droite $(T) : y = e$ (label
> « (T) : y = e ») ; la courbe $C$ (label $C$) : part de $-\infty$ au voisinage de $-\infty$
> (branche parabolique de direction l'axe des ordonnées), coupe l'axe des abscisses en $-2$,
> atteint son maximum en $(-1\,;\,e)$ où la tangente $(T)$ est horizontale (pointillé vertical
> vers $-1$), passe par $(0\,;\,2)$ (flèche verticale le long de l'axe des ordonnées) puis
> décroît en s'approchant de l'axe des abscisses (asymptote) au voisinage de $+\infty$ ; la
> partie du plan limitée par $C$, l'axe des abscisses, l'axe des ordonnées et la droite
> $x = -2$ est grisée.]

### 1) a)

* $f(-2) = 0$ et $f(0) = 2$ : lecture graphique immédiate sur la courbe $C$.
* $f'(-1) = 0$ : lecture graphique de la pente de la tangente $(T)$ (tangente horizontale)

### 1) b)

* $\lim\limits_{x \to +\infty} f(x) = 0$ puisque l'axe des abscisses est une asymptote à la courbe $C$ de $f$ au
  voisinage de $+\infty$
* $\lim\limits_{x \to -\infty} f(x) = -\infty$ et $\lim\limits_{x \to -\infty} \dfrac{f(x)}{x} = +\infty$ puisque $C$ admet une branche infinie parabolique de
  direction celle de l'axe des ordonnées au voisinage de $-\infty$

### 1) c)

D'après la position de la courbe $C$ par rapport à l'axe des abscisses on a :

* $f(x) \leq 0$ si $x \in\ ]-\infty,\ -2]$
* $f(x) \geq 0$ si $x \in [-2,\ +\infty[$
* $f(x) = 0$ ssi $x = -2$

### 2)

$f(x) = (x+2)e^{-x}$

### 2) a)

$f$ est dérivable sur $\mathbb{R}$ et pour tout réel $x$, $f'(x) = e^{-x}+(x+2)\times\left(-e^{-x}\right) = e^{-x}-(x+2)e^{-x}$

$f'(x) = e^{-x}-(x+2)e^{-x} = e^{-x}-f(x)$ donc $f(x) = e^{-x}-f'(x)$

### 2) b)

$f$ est continue sur $\mathbb{R}$ donc elle admet une primitive $F$ sur $\mathbb{R}$,

or d'après a) $f(x) = e^{-x}-f'(x)$ ce qui donne :

$F(x) = -e^{-x}-f(x) = -e^{-x}-(x+2)e^{-x} = (-x-3)e^{-x}$.

### 2) c)

Soit $A$ l'aire du domaine limité par la courbe $C$, les deux axes des coordonnées et la
droite d'équation $x = -2$.

$A = \displaystyle\int_{-2}^0 |f(x)|\,dx = \int_{-2}^0 f(x)\,dx$ car $f(x) \geq 0$ sur $[-2;0]$

$= \left[F(x)\right]_{-2}^0 = F(0)-F(-2) = -3-\left(-e^2\right) = e^2-3$ u.a
