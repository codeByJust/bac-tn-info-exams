---
subject: Mathématiques
section: Sciences de l'informatique
year: 2011
session: Contrôle
---

# Exercice 1 (5 points)

Le plan complexe est rapporté à un repère orthonormé $(O, \vec{u}, \vec{v})$.

**1)** On désigne par $A$, $B$, $C$ et $D$ les points d'affixes respectives $-1$, $i$, $1 - 2i$ et $(1 - 2i)^2$.

- a) Placer les points $A$, $B$, $C$ et $D$.
- b) Montrer que le triangle $ABC$ est rectangle et que le triangle $ACD$ est isocèle.

**2)** Pour tout nombre complexe $z$, on désigne par $M$ et $N$ les points d'affixes respectives $z$ et $z^2$.

- a) Montrer que si $ABMN$ est un parallélogramme alors $z^2 - z + 1 + i = 0$.
- b) Montrer que pour une seule valeur de $z$ que l'on déterminera, $ABMN$ est un parallélogramme.

# Exercice 2 (5 points)

**1)** On considère la matrice

$$A = \begin{pmatrix} 3 & -1 & -1 \\ -1 & 1 & 0 \\ -1 & 0 & 1 \end{pmatrix}$$

Calculer le déterminant de $A$. En déduire que $A$ est inversible.

**2)** Soit la matrice

$$M_\alpha = \begin{pmatrix} 1 & \alpha & \alpha \\ 1 & 1 + \alpha & \alpha \\ 1 & \alpha & 1 + \alpha \end{pmatrix} \quad \text{où } \alpha \in \mathbb{R}$$

- a) Montrer que pour tout réel $\alpha$, $M_\alpha$ est inversible.
- b) Déterminer le réel $\alpha$ pour que la matrice $M_\alpha$ soit l'inverse de la matrice $A$.

**3)** Résoudre dans $\mathbb{R}^3$ le système :

$$(S) : \begin{cases} x + y + z = 1 \\ x + 2y + z = 0 \\ x + y + 2z = 2 \end{cases}$$

# Exercice 3 (4 points)

**1)** Soit $n$ un entier naturel, on pose $S_n = 1 + 4 + 4^2 + \dots + 4^n$

- a) Montrer que pour tout entier naturel $n$, $4^{n+1} - 3.S_n = 1$
- b) Résoudre dans $\mathbb{Z} \times \mathbb{Z}$, l'équation $256x - 85y = 1$

**2)** On suppose que le prix d'achat d'un ordinateur de bureau et celui d'un ordinateur portable sont des valeurs entières exprimées en dinars.

Sachant que le prix d'achat de 256 ordinateurs de bureau diminué de cinq dinars est égal au prix d'achat de 85 ordinateurs portables et que le prix d'un ordinateur de bureau est compris entre 400 dinars et 500 dinars. Déterminer le prix d'achat d'un ordinateur de bureau et celui d'un ordinateur portable.

# Exercice 4 (6 points)

On désigne par $f$ une fonction définie et dérivable sur $\mathbb{R}$ et par $\mathscr{C}$ sa courbe représentative dans le plan muni d'un repère orthonormé $(O, \vec{i}, \vec{j})$.

On donne ci-dessous la portion de $\mathscr{C}$ représentant la restriction de $f$ à $[-5, 9]$.

[Graphique dans le sujet : repère orthonormé gradué de $-5$ à $9$ sur l'axe des abscisses et de $-1$ à $7$ sur l'axe des ordonnées ; la portion de la courbe $\mathscr{C}$ est tracée : décroissante de la gauche (partant d'environ $(-5\,;\ 6{,}4)$), atteint son minimum au point d'abscisse 2 avec une tangente horizontale (flèche double marquée à environ $(2\,;\ 1)$), puis croît de plus en plus vite vers la droite ; la droite $(AB)$, d'environ un tiers de pente, passe par le point $A(3, 0)$ sur l'axe des abscisses et le point $B(6, 3)$ marqué d'une croix, et longe la courbe de près à partir d'environ $x = 5$ ; le vecteur unité $\vec{i}$ est horizontal de longueur 1 et le vecteur unité $\vec{j}$ vertical.]

On admet que la dérivée de $f$ garde un signe constant sur $[2, +\infty[$, que la droite $D : x = 2$ est un axe de symétrie de $\mathscr{C}$ et que la droite $(AB)$ est une asymptote à $\mathscr{C}$ au voisinage de $+\infty$.

**1)** En exploitant le graphique ci-dessus,

- a) dresser le tableau de variation de $f$.
- b) préciser le signe de $f(x)$ pour $x \in \mathbb{R}$.
- c) déterminer une équation de l'asymptote $(AB)$.

**2)** On considère la fonction $g$ définie par $g(x) = \ln[f(x)]$ et on désigne par $\mathscr{C}_g$ sa courbe représentative dans le repère $(O, \vec{i}, \vec{j})$.

- a) Montrer que $g$ est définie et dérivable sur $\mathbb{R}$.
- b) Dresser le tableau de variation de $g$.

**3)**

- a) Vérifier que la droite $D$ est un axe de symétrie de $\mathscr{C}_g$.
- b) Justifier que $\lim\limits_{x \to +\infty} \dfrac{g(x)}{x} = 0$ et interpréter graphiquement le résultat.
- c) Tracer l'allure de la courbe $\mathscr{C}_g$.


---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Section : Sciences de
> l'informatique — Session de contrôle 2011 — Matière : Mathématiques »). Rédaction d'origine
> conservée, y compris les coquilles d'impression. Les figures sont décrites en
> `> [Figure-N : ...]` ou reproduites en tableau GFM.
> Note de transcription : le document source structure chaque exercice en « Contenu », « Aptitudes
> visées » et « Corrigé » ; certaines formules y sont des images en basse résolution (première
> colonne d'une matrice tronquée, glyphe ℝ manquant) et le symbole ℝ y est rendu par « IR » ;
> ils sont restitués ici.

## Exercice 1 (5 points)

**Contenu :** Nombres complexes- géométrie.

**Aptitudes visées :** Représenter un point connaissant son affixe, déterminer le module d'un
nombre complexe, résoudre une équation du second degré à coefficients complexes, connaitre la
nature d'un triangle et les propriétés caractéristiques d'un parallélogramme.

**Corrigé :**

### 1) a)

$z_D = -3-4i$

> [Figure-1 : repère orthonormé $(O,\vec{u},\vec{v})$ ; graduations $-3$, $-1$ et $1$ sur l'axe
> des abscisses et $1$, $-1$, $-2$, $-4$ sur l'axe des ordonnées (pointillés de grille) ; points
> $A(-1\,;\,0)$, $B(0\,;\,1)$, $C(1\,;\,-2)$ et $D(-3\,;\,-4)$ marqués d'une croix ; les triangles
> $ABC$ et $ACD$ sont tracés (quadrilatère $B$–$C$–$D$–$A$) et grisés en orangé clair.]

### 1) b)

$AB = \left|1+i\right| = \sqrt{2}$ ; $AC = \left|2-2i\right| = 2\sqrt{2}$ ; $BC = \left|1-3i\right| = \sqrt{10}$

L'égalité $BC^2 = AB^2+AC^2$ permet de conclure que ABC est un triangle rectangle
en A. (D'après le théorème de Pythagore).

On montre de même que $DA = DC = 2\sqrt{5}$ et on en déduit que ACD est un triangle
isocèle de sommet principal D. ($AC = 2\sqrt{2} \neq 2\sqrt{5}$)

### 2) a)

ABMN est un parallélogramme si et seulement si

$\begin{cases} A,\text{B},\text{M et N ne sont pas alignés} & (1) \\ \overrightarrow{AB} = \overrightarrow{NM}\quad(\text{ou } [AM] \text{ et } [BN] \text{ont même milieu}) & (2) \end{cases}$

$(2) \Leftrightarrow 1+i = z-z^2 \Leftrightarrow z^2-z+1+i = 0$

### 2) b)

$z^2-z+1+i = 0$

$\Delta = -3-4i = (1-2i)^2$

On trouve $z = i$ ou $z = 1-i$

* Si $z = i$ alors $M = B$ et $N = A$ par suite ABMN n'est pas un
  parallélogramme.
* Si $z = 1-i$ alors ABMN est un parallélogramme.

## Exercice 2 (5 points)

**Contenu :** Déterminant d'une matrice d'ordre3, inverse d'une matrice d'ordre3, système
linéaire $3\times 3$.

**Aptitudes visées :** Calculer le déterminant d'une matrice d'ordre3, reconnaitre l'inverse d'une
matrice d'ordre3, résoudre un système linéaire $3\times 3$.

**Corrigé :**

### 1)

Dét $A = 1 \neq 0$ alors la matrice A est inversible.

### 2) a)

Pour tout réel $\alpha$, $\det M_\alpha = 1 \neq 0$ alors $M_\alpha$ est inversible.

### 2) b)

$A \times M_\alpha = I_3$ équivaut $\begin{pmatrix} 1 & \alpha-1 & \alpha-1 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$

On trouve $\alpha = 1$ et par suite $A^{-1} = \begin{pmatrix} 1 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{pmatrix}$

### 3)

$(S) \Leftrightarrow A^{-1}\begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 1 \\ 0 \\ 2 \end{pmatrix} \Leftrightarrow \begin{pmatrix} x \\ y \\ z \end{pmatrix} = A\times\begin{pmatrix} 1 \\ 0 \\ 2 \end{pmatrix} = \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix}$

$S_{\mathbb{R}^3} = \{(1,\,-1,\,1)\}$

## Exercice 3 (4 points)

**Contenu :** Arithmétique

**Aptitudes visées :** Modéliser une situation par une équation du type: ax + by = c, connaitre et
applique la formule relative à la somme des termes d'une suite géométrique, connaitre et utiliser
les propriétés de la divisibilité dans Z, calculer le pgcd de deux entiers, reconnaitre que deux
entiers sont premiers entre eux, résoudre dans Z², des équations du type: ax + by = c.

**Corrigé :**

### 1) a)

$S_n$ est la somme des (n+1) premiers termes de la suite géométrique de raison 4 et de
premier terme 1.

$S_n = \dfrac{4^{n+1}-1}{4-1} = \dfrac{4^{n+1}-1}{3}$ (1)

$(1) \Leftrightarrow 4^{n+1}-3S_n = 1$

### 1) b)

On remarque que $256 = 4^{3+1}$ et $85 = S_3$.

On sait que $4^{3+1}-3S_3 = 1$ (d'après a)) ; alors on en déduit que $(1,3)$ est une
solution particulière de l'équation 256x−85y=1. (1)

On trouve $S_{\mathbb{Z}\times\mathbb{Z}} = \{(85k+1,\ 256k+3),\ k \in \mathbb{Z}\}$

### 2)

On désigne par x le prix d'achat d'un ordinateur de bureau et par y celui d'un
ordinateur portable. Alors $256x-5 = 85y$ ou bien $256x-85y = 5$ (2)

On remarque d'après 1) b) que $x = 5(85k+1)$ et $y = 5(256k+3)$, $k \in \mathbb{Z}$.

$400 \leq x \leq 500$ équivaut $400 \leq 85k+5 \leq 500$.

On trouve $k = 5$ et par suite $x = 430$ D et $y = 1295$ D.

## Exercice 4 (6 points)

**Contenu :** Fonctions numériques d'une variable réelle.

**Aptitudes visées :** Exploiter un graphique pour donner : le tableau de variation et le signe
d'une fonction, une équation d'une asymptote - Etudier les variations d'une fonction,
reconnaitre un axe de symétrie de la courbe, étudier les branches infinies, tracer l'allure de la
courbe d'une fonction.

**Corrigé :**

### 1) a)

| $x$ | $-\infty$ | | $2$ | | $+\infty$ |
|---|:---:|:---:|:---:|:---:|:---:|
| $f'(x)$ | | $-$ | $0$ | $+$ | |
| $f(x)$ | $+\infty$ | ↘ | $1$ | ↗ | $+\infty$ |

### 1) b)

f admet un minimum absolu en 2 qui est 1 ; alors pour tout réel $x$, $f(x) \geq 1$ et par
suite $f(x) > 0$.

### 1) c)

$(AB) : y = x-3$.

### 2) a)

f est dérivable sur $\mathbb{R}$ et pour tout réel $x$, $f(x) > 0$ ; alors $g = \ln\circ f$ est définie et
dérivable sur $\mathbb{R}$.

### 2) b)

Pour tout réel $x$, $g'(x) = \dfrac{f'(x)}{f(x)}$.

| $x$ | $-\infty$ | | $2$ | | $+\infty$ |
|---|:---:|:---:|:---:|:---:|:---:|
| $g'(x)$ | | $-$ | $0$ | $+$ | |
| $g(x)$ | $+\infty$ | ↘ | $0$ | ↗ | $+\infty$ |

### 3) a)

Pour tout réel $x$, $g(4-x) = \ln[f(4-x)] = \ln[f(x)] = g(x)$.

Alors la droite $D : x = 2$ est un axe de symétrie de $C_g$.

### 3) b)

$\lim\limits_{x \to +\infty} \dfrac{g(x)}{x} = \lim\limits_{x \to +\infty} \dfrac{\ln[f(x)]}{f(x)}\times\dfrac{f(x)}{x} = 0$

Alors la courbe $C_g$ admet au voisinage de $+\infty$ une branche parabolique de direction
celle de l'axe des abscisses.

### 3) c)

L'allure de $C_g$ se traduit par les variations de $g$ en précisant les branches
paraboliques dont la direction est celle de l'axe des abscisses et en utilisant la droite
$D : x = 2$ comme un axe de symétrie de $C_g$.
