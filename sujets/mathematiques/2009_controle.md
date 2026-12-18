---
subject: Mathématiques
section: Sciences de l'informatique
year: 2009
session: Contrôle
---

# Exercice 1 (4 points)

L'espace est rapporté à un repère orthonormé $(O, \vec{i}, \vec{j}, \vec{k})$.

On considère les points $A(-2, -1, 3)$, $B(1, -1, 4)$ et $C(3, 0, 1)$ et la droite $\Delta$ dont une représentation paramétrique est :

$$\begin{cases} x = 3 - 2\alpha \\ y = -\alpha \\ z = 1 + 3\alpha \end{cases} \quad , \alpha \in \mathbb{R}.$$

**1)** Montrer que les points $A$, $B$ et $C$ définissent un plan qu'on notera $P$.

**2)** Répondre par vrai ou faux en justifiant à chaque fois la réponse.

- a) Le point $A$ appartient à la droite $\Delta$.
- b) $\vec{BC}$ est un vecteur directeur de $\Delta$.
- c) La droite $\Delta$ est parallèle au plan $P$.
- d) Les droites $\Delta$ et $(AB)$ sont orthogonales.

# Exercice 2 (4 points)

A tout nombre complexe $z$ non nul, on associe le nombre complexe $u = \dfrac{z - i}{z}$.

**1)** Calculer $u$ sachant que $z = 1 - i$.

**2)** Calculer $z$ sachant que $u = 2i$.

**3)** Déterminer l'ensemble des points $M$ d'affixe $z$ tels que : $|u| = 1$.

**4)** Déterminer les nombres complexes $z$ vérifiant : $\dfrac{z - i}{z} = -iz$.

# Exercice 3 (4 points)

On considère la suite $(u_n)$ définie sur $\mathbb{N}$ par : $u_0 = 6$ et pour tout $n \in \mathbb{N}$, $u_{n+1} = \dfrac{1}{3}u_n + 2$.

**1)**

- a) Montrer par récurrence que pour tout $n \in \mathbb{N}$, $u_n > 3$.
- b) Montrer que la suite $(u_n)$ est décroissante ; en déduire qu'elle est convergente.
- c) Déterminer alors la limite de $u_n$ lorsque $n$ tend vers $+\infty$.

**2)** On considère la suite $(v_n)$ définie sur $\mathbb{N}$ par : $v_n = \ln(u_n - 3)$. (ln désigne la fonction logarithme népérien).

- a) Montrer que $(v_n)$ est une suite arithmétique de raison $r = -\ln 3$.
- b) Exprimer $v_n$ puis $u_n$ en fonction de $n$.
- c) Retrouver alors la limite de $u_n$ lorsque $n$ tend vers $+\infty$.

# Exercice 4 (5 points)

Soit $f$ une fonction définie et dérivable sur $\mathbb{R}$ dont le tableau de variation est le suivant :

| $x$ | $-\infty$ |  | $1$ |  | $+\infty$ |
|---|---|---|---|---|---|
| $f'(x)$ |  | $+$ | $0$ | $-$ |  |
| $f(x)$ | $-\infty$ | $\nearrow$ | $2$ | $\searrow$ | $0$ |

On note par $(\mathscr{C})$ la courbe représentative de $f$ dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

On suppose que la courbe $(\mathscr{C})$ passe par l'origine du repère et que $f'(0) = 2e$ ($e$ est le nombre réel tel que $\ln(e) = 1$).

**1)** Donner sans justification :

- a) Un extremum de $f$.
- b) Une équation cartésienne d'une asymptote à $(\mathscr{C})$.
- c) Une équation cartésienne de la tangente à $(\mathscr{C})$ au point d'abscisse $0$.

**2)** On suppose dans la suite que $f(x) = 2x e^{1 - x}$, $x \in \mathbb{R}$.

- a) Montrer que $(\mathscr{C})$ admet une branche parabolique au voisinage de $-\infty$ et donner sa direction.
- b) Montrer que le point de $(\mathscr{C})$ d'abscisse $2$ est un point d'inflexion.
- c) Construire $(\mathscr{C})$.
- d) A l'aide d'une intégration par parties, calculer l'intégrale $I = \int_0^1 x e^{1 - x}\,dx$.

  En déduire l'aire de la partie du plan limitée par $(\mathscr{C})$, les axes du repère et la droite d'équation $x = 1$.

# Exercice 5 (3 points)

**1)** On considère dans $\mathbb{Z} \times \mathbb{Z}$ l'équation $(E) : 4x + 5y = 7$.

- a) Vérifier que $(-2, 3)$ est une solution de $(E)$.
- b) Résoudre l'équation $(E)$.

**2)** Dans l'espace muni d'un repère $(O, \vec{i}, \vec{j}, \vec{k})$, on considère les plans $P$ et $Q$ d'équations respectives : $x + 6y - z - 8 = 0$ et $3x - y + z + 1 = 0$.

- a) Montrer que $P$ et $Q$ sont sécants suivant une droite $D$.
- b) Déterminer l'ensemble $\mathscr{F}$ des points de $D$ dont les coordonnées sont des entiers.


---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Section : Sciences de
> l'informatique — Session de contrôle 2009 — Matière : Mathématiques (Corrigé) »). Rédaction
> d'origine conservée, y compris les coquilles d'impression. Les figures sont décrites en
> `> [Figure-N : ...]` ou reproduites en tableau GFM.
> Note de transcription : le document source structure chaque exercice en « Contenu », « Aptitudes
> visées » et « Corrigé », et compose les justifications de l'exercice 1 en quatre colonnes. Ses
> polices symboliques sont corrompues : ℕ, ℝ, ℤ, ∈, ≠, ×, ⇔, ℓ, les signes et certains opérateurs y
> sont remplacés par des glyphes erronés. Ces symboles sont restitués d'après le contexte et les
> résultats annoncés.

## Exercice 1 (4 points) (QCM)

**Contenu :** Géométrie dans l'espace : alignement, positions relatives.

**Aptitudes visées :** Décider de l'alignement de trois points de l'espace, de la colinéarité et de
l'orthogonalité de deux vecteurs,

**Corrigé :**

### 1)

$\overrightarrow{AB} \begin{pmatrix} 3 \\ 0 \\ 1 \end{pmatrix}$ $\overrightarrow{AC} \begin{pmatrix} 5 \\ 1 \\ 2 \end{pmatrix}$ $\dfrac{3}{5} \neq \dfrac{0}{1}$

d'où A, B et C ne sont pas alignés donc définissent un plan P

### 2)

**a)** Faux

$\begin{cases} -2 = 3 - 2a \Leftrightarrow a = \dfrac{5}{2} \\ -1 = -a \Leftrightarrow a = 1 \\ 3 = 1 + 3a \end{cases}$

**b)** Vrai

$\vec{u}_D \begin{pmatrix} -2 \\ -1 \\ 3 \end{pmatrix}$, $\overrightarrow{BC} \begin{pmatrix} 2 \\ 1 \\ -3 \end{pmatrix}$, $\vec{u}_D = -\overrightarrow{BC}$

**c)** Vrai $\overrightarrow{BC}$ est directeur de $\Delta$

**d)** Faux $\vec{u}_D \cdot \overrightarrow{AB} = -6 + 0 + 3 \neq 0$

## Exercice 2 (4 points)

**Contenu :** Nombres complexes.

**Aptitudes visées :** Représenter un point connaissant son affixe, déterminer le module d'un
nombre complexe, résoudre une équation du second degré à coefficients complexes.

**Corrigé :**

### 1)

$u = \dfrac{1 - 2i}{1 - i} = \dfrac{3 - i}{2}$

### 2)

$u = 2i \Leftrightarrow 2i = \dfrac{z - i}{z}$ ( $z \neq 0$ ) $\Leftrightarrow z = \dfrac{i}{1 - 2i} \Rightarrow -\dfrac{2}{5} + \dfrac{i}{5} = \dfrac{1}{5}(-2 + i)$

### 3)

**1ª Méthode :** $|u| = 1 \Leftrightarrow (|z - i| = |z|$ et $z \neq 0)$ $\Leftrightarrow AM = MO$ avec $A(i)$ et $M(z)$

D'où l'ensemble des points M est la médiatrice de $[AO]$

**2ª Méthode :** On pose $z = x + iy$, $x \in \mathbb{R}$, $y \in \mathbb{R}$

$|z - i|^2 = |z|^2 \Leftrightarrow x^2 + (y - 1)^2 = x^2 + y^2 \Leftrightarrow -2y + 1 = 0$ d'où

$\{M(z)\ /\ |u| = 1\}$ est la droite D : $2y - 1 = 0$

### 4)

Pour $z \neq 0$ on a :

$\dfrac{z - i}{z} = -iz \Leftrightarrow \left(iz^2 + z - i = 0\right) \Leftrightarrow \left(z^2 - iz - 1 = 0\right)$, $\Delta = 3$ et $z = \dfrac{\sqrt{3} + i}{2}$ ou $z = \dfrac{-\sqrt{3} + i}{2}$

## Exercice 3 (4 points)

**Contenu :** Suites réelles.

**Aptitudes visées :** Etudier les variations d'une suite, étudier la convergence d'une suite,
déterminer la limite d'une suite convergente.

**Corrigé :**

### 1)

**a)** $u_0 = 6 > 3$. Soit $n \in \mathbb{N}$, supposons que $u_n > 3$ et montrons que $u_{n+1} > 3$

On a $u_{n+1} - 3 = \dfrac{1}{3}(u_n - 3) > 0$ d'où $\forall\ n \in \mathbb{N}$, $u_n > 3$

**b)** $u_{n+1} - u_n = -\dfrac{2}{3}(u_n - 3) < 0$ *d'où* $(u_n)$ est décroissante.

$(u_n)$ est décroissante et minorée par 3 donc elle est convergente.

**c)** $u_{n+1} = f(u_n)$ où $f : x \mapsto \dfrac{1}{3}x + 2$ qui est continue en $\ell$ alors $f(\ell) = \ell \Leftrightarrow \ell = 3$

### 2)

**a)** $v_{n+1} = \ln(u_{n+1} - 3) = \ln\left(\dfrac{1}{3}(u_n - 3)\right) = -\ln 3 + v_n$

d'où $(v_n)$ est une suite arithmétique de raison $r = -\ln 3$ et de 1ᵉʳ terme $v_0 = \ln(u_0 - 3) = \ln 3$

**b)** $v_n = v_0 + n\, r = (1 - n)\ln 3$

$v_n = \ln(u_n - 3) \Leftrightarrow e^{v_n} = u_n - 3 \Leftrightarrow u_n = e^{(1 - n)\ln 3} + 3 \Leftrightarrow u_n = 3^{(1 - n)} + 3$

**c)** $\lim\limits_{+\infty} u_n = \lim\limits_{+\infty} e^{(1 - n)\ln 3} + 3 = 3$ car $\lim\limits_{+\infty} e^{(1 - n)\ln 3} = 0$

## Exercice 4 (5 points)

**Contenu :** Fonctions numériques d'une variable réelle.

**Aptitudes visées :** Exploiter un tableau de variation pour : donner un extrémum, une équation
d'une asymptote et une équation d'une tangente - Reconnaître un point d'inflexion - Tracer la
courbe d'une fonction - Calculer une aire plane.

**Corrigé :**

### 1)

**a)** f admet un maximum en 1 de valeur 2

**b)** $\lim\limits_{+\infty} f(x) = 0$ d'où D : $y = 0$ est une asymptote à $(\mathscr{C})$ au voisinage de $+\infty$

**c)** T : $y = f'(0)(x - 0) + f(0)$ d'où T : $y = 2ex$

### 2)

**a)** $\lim\limits_{-\infty} f(x) = -\infty$ ; $\lim\limits_{+\infty} \dfrac{f(x)}{x} = \lim\limits_{+\infty} \dfrac{2e}{e^x} = +\infty$,

$(\mathscr{C})$ admet une branche parabolique de direction celle de $\left(O, \vec{j}\right)$

**b)** f est deux fois dérivable sur ℝ, $f'(x) = 2e^{(1 - x)} - 2xe^{(1 - x)}$,

$f''(x) = -2e^{(1 - x)} - \left(2e^{(1 - x)} - 2xe^{(1 - x)}\right) = (-4 + 2x)e^{(1 - x)}$, $f''(x) = 0 \Leftrightarrow x = 2$

$f''$ s'annule en changeant de signe au point d'abscisse 2 d'où le point $\left(2, f(2)\right)$ est
un point d'inflexion pour $(\mathscr{C})$

**c)** Voir courbe.

> [Figure-1 : courbe $(\mathscr{C})$ de $f$ dans un repère orthonormé — elle monte depuis $-\infty$,
> passe par l'origine, atteint un maximum au point d'abscisse 1 (tangente horizontale marquée),
> puis décroît vers $+\infty$ en s'approchant de l'axe des abscisses ; la droite verticale $x = 1$
> est tracée et la partie du plan limitée par $(\mathscr{C})$, les axes du repère et cette droite
> est hachurée.]

**d)** $u = x \Rightarrow u' = 1$, $v' = e^{(1 - x)} \Rightarrow v = -e^{(1 - x)}$

$I = \left[-xe^{(1 - x)}\right]_0^1 + \int_0^1 e^{(1 - x)}dx = -2 + e$

$A = 2I = (2e - 4)\ u.a$

## Exercice 5 (3 points)

**Contenu :** Arithmétique – Géométrie dans l'espace.

**Aptitudes visées :**

- Connaître et utiliser les propriétés de la divisibilité dans Z, calculer le pgcd de deux
  entiers, reconnaitre que deux entiers sont premiers entre eux, résoudre dans Z², des équations
  du type : ax+by=c.
- Déterminer la position relative de deux plans.

**Corrigé :**

### 1)

**a)** $4 \times (-2) + 5 \times 3 = -8 + 15 = 7$

**b)** $(-2, 3)$ est une solution particulière d'où $S_{\mathbb{Z}^2} = \left\{ (-2 - 5k,\ 3 + 4k)\ /\ k \in \mathbb{Z} \right\}$

### 2)

**a)** $\vec{n}_P \begin{pmatrix} 1 \\ 6 \\ -1 \end{pmatrix}$ ; $\vec{n}_Q \begin{pmatrix} 3 \\ -1 \\ 1 \end{pmatrix}$ ; $\dfrac{1}{3} \neq \dfrac{6}{-1}$ ;

$\vec{n}_P$ et $\vec{n}_Q$ ne sont pas colinéaires donc P et Q sont sécants en une droite D.

**b)** Un point M de coordonnées entières (x, y, z) appartient à D si et seulement si

$$\begin{cases} x + 6y - z - 8 = 0 \\ 3x - y + z + 1 = 0 \end{cases} \xrightarrow{\ \oplus\ } 4x + 5y - 7 = 0 \Leftrightarrow 4x + 5y = 7$$ donc $x - (-2) = -5k$ et $y - 3 = 4k$, $k \in \mathbb{Z}$

On remplace dans l'équation de P, on trouve $19k - z + 8 = 0 \Leftrightarrow z = 19k + 8$

d'où $\mathscr{F} = \left\{ (x = -2 - 5k,\ y = 3 + 4k,\ z = 8 + 19k)\ /\ k \in \mathbb{Z} \right\}$
