---
subject: Mathématiques
section: Sciences de l'informatique
year: 2012
session: Contrôle
---

# Exercice 1 (4,5 points)

On considère dans $\mathbb{C}$, l'équation $(E) : z^4 - 2z^3 + 3z^2 - 2z + 2 = 0$.

**1)**

- a) En remarquant que $z^4 - 2z^3 + 3z^2 - 2z + 2 = (z^4 - 2z^3 + 2z^2) + (z^2 - 2z + 2)$, montrer que l'équation $(E)$ est équivalente à $(z^2 + 1)(z^2 - 2z + 2) = 0$.
- b) Résoudre l'équation $(E)$.

**2)** Dans le plan complexe rapporté à un repère orthonormé $(O, \vec{u}, \vec{v})$, on désigne par $A$, $B$, $C$ et $D$ les points d'affixes respectives $i$, $-i$, $1 - i$ et $1 + i$.

- a) Placer les points $A$, $B$, $C$ et $D$.
- b) Montrer que le quadrilatère $ABCD$ est un rectangle.

# Exercice 2 (5 points)

Une urne contient huit jetons indiscernables au toucher répartis comme suit :

- trois jetons portant le nombre $-1$,
- deux jetons portant le nombre $0$,
- trois jetons portant le nombre $1$.

L'épreuve consiste à tirer au hasard et simultanément deux jetons de l'urne.

**1)** Calculer la probabilité de chacun des événements suivants :

- $A$ : « La somme des nombres inscrits sur les jetons tirés est égale à 0 »
- $B$ : « Les jetons tirés portent deux nombres distincts »
- $C$ : « Les jetons tirés portent deux nombres distincts sachant que leur somme est égale à 0 »

**2)** On considère la variable aléatoire $X$ définie par la somme des nombres inscrits sur les jetons tirés.

- a) Déterminer la loi de probabilité de $X$.
- b) En déduire $p(X > 0)$.

# Exercice 3 (4,5 points)

**1)** On considère dans $\mathbb{Z} \times \mathbb{Z}$, l'équation $(E) : 2x - 7y = 3$.

- a) Montrer que si $(x, y)$ est solution de $(E)$ alors $y$ est impair.
- b) En déduire que toute solution de $(E)$ est de la forme $(7k + 5,\ 2k + 1)$ où $k \in \mathbb{Z}$.
- c) Donner, alors, l'ensemble des solutions de $(E)$.

**2)** Dans un site web de vente en ligne, les références des articles sont toutes des nombres à quatre chiffres. Le chiffre des unités est le reste de la division euclidienne par 7 du nombre composé des trois autres chiffres (Par exemple $863 = 7 \times 123 + 2$ donc le nombre 8632 peut être la référence d'un article).

Soit $p$ un chiffre tel que le nombre p795 est une référence d'un article.

- a) Montrer que le nombre p79 est congru à $2p + 2$ modulo 7.
- b) En déduire qu'il existe un entier relatif $y$ tel que $2p - 7y = 3$.
- c) Déterminer alors $p$.

# Exercice 4 (6 points)

**1)** Soit la fonction $g$ définie sur $\mathbb{R}$ par $g(x) = (x - 1)e^x + 1$.

- a) Étudier le sens de variation de $g$.
- b) Calculer $g(0)$ et en déduire le signe de $g(x)$ sur $\mathbb{R}$.

**2)** On considère la fonction $f$ définie sur $\mathbb{R}$ par $f(x) = (x - 2)e^x + x + 3$ et on désigne par $(C)$ sa courbe représentative dans le plan rapporté à un repère orthonormé $(O, \vec{i}, \vec{j})$, (l'unité graphique est 1 cm).

- a) Montrer que pour tout réel $x$, $f'(x) = g(x)$ puis en déduire le sens de variation de $f$.
- b) Montrer que $f$ réalise une bijection de $\mathbb{R}$ sur $\mathbb{R}$.
- c) Montrer que l'équation $f(x) = 0$ admet dans $\mathbb{R}$ une seule solution $\alpha$ et que $-2{,}7 < \alpha < -2{,}6$.

**3)**

- a) Montrer que la droite $D$ d'équation $y = x + 3$ est une asymptote à $(C)$ au voisinage de $-\infty$.
- b) Étudier la position relative de $(C)$ et $D$.
- c) Montrer que $(C)$ admet une branche parabolique de direction celle de l'axe des ordonnées au voisinage de $+\infty$.

**4)**

- a) Montrer que la courbe $(C)$ admet un point d'inflexion $I$ dont on donnera les coordonnées.
- b) Tracer $D$, $(C)$ et la courbe représentative de la fonction réciproque de $f$ notée $(C')$.


---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Section : Sciences de
> l'informatique — Session de contrôle 2012 — Matière : Mathématiques »). Rédaction d'origine
> conservée, y compris les coquilles d'impression. Les figures sont décrites en
> `> [Figure-N : ...]` ou reproduites en tableau GFM.
> Note de transcription : le document source structure chaque exercice en « Contenu », « Aptitudes
> visées » et « Corrigé » ; certaines formules y sont des images en basse résolution et le symbole
> ℝ y est rendu par « IR » ; ils sont restitués ici.

## Exercice 1 (4,5 points)

**Contenu :** Nombres complexes- géométrie.

**Aptitudes visées :** Représenter un point connaissant son affixe, déterminer le module d'un nombre
complexe, résoudre une équation du second degré à coefficients complexes, connaitre la nature d'un
quadrilatère.

**Corrigé :**

### 1) a)

$z^4-2z^3+3z^2-2z+2 = (z^4-2z^3+2z^2)+(z^2-2z+2)$

$= z^2(z^2-2z+2)+(z^2-2z+2)$

$= (1+z^2)(z^2-2z+2)$

### 1) b)

$(1+z^2)(z^2-2z+2) = 0 \Leftrightarrow 1+z^2 = 0$ ou $z^2-2z+2 = 0$

* $1+z^2 = 0 \Leftrightarrow z = -i$ ou $z = i$
* $z^2-2z+2 = 0$, $\Delta' = -1$, $\delta' = i$ $z' = 1-i$ et $z'' = 1+i$

$S_{\mathbb{C}} = \{-i,\ i,\ 1-i,\ 1+i\}$

### 2) a)

> [Figure-1 : repère orthonormé $(O,\vec{u},\vec{v})$ gradué de $-1$ à $2$ sur l'axe des abscisses
> et de $-2$ à $2$ sur l'axe des ordonnées (pointillés) ; points $A(0\,;\,1)$, $B(0\,;\,-1)$,
> $C(1\,;\,-1)$ et $D(1\,;\,1)$ marqués d'une croix ; le quadrilatère $ABCD$ est grisé en orangé
> clair.]

### 2) b)

$aff(\overrightarrow{AD}) = aff(\overrightarrow{BC}) = 1$ alors ABCD est un parallélogramme, de plus $(AB)\perp(AD)$

donc il s'agit d'un rectangle.

## Exercice 2 (5 points)

**Contenu :** Probabilité conditionnelle, formule des probabilités totales.
Variable aléatoire, loi de probabilité.

**Aptitudes visées :** Calculer la probabilité d'un événement sachant qu'un autre est réalisé,
Déterminer la loi de probabilité d'une variable aléatoire.

**Corrigé :**

### 1)

$p(A) = \dfrac{C_3^1\times C_3^1+C_2^2\times C_3^0}{C_8^2} = \dfrac{10}{28} = \dfrac{5}{14}$ , $p(B) = \dfrac{C_3^1\times C_2^1+C_3^1\times C_3^1+C_2^1\times C_3^1}{C_8^2} = \dfrac{21}{28} = \dfrac{3}{4}$

$p(C) = p(B/A) = \dfrac{p(B\cap A)}{p(A)}$ , $p(B\cap A) = \dfrac{C_3^1\times C_3^1}{C_8^2} = \dfrac{9}{28}$ donc $p(C) = \dfrac{9}{10}$.

### 2) a)

| $x_i$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
|---|:---:|:---:|:---:|:---:|:---:|
| $p_i$ | $\dfrac{3}{28}$ | $\dfrac{6}{28}$ | $\dfrac{10}{28}$ | $\dfrac{6}{28}$ | $\dfrac{3}{28}$ |

### 2) b)

$p(X > 0) = \dfrac{9}{28}$.

## Exercice 3 (4,5 points)

**Contenu :** Arithmétique

**Aptitudes visées :** Modéliser une situation par une équation du type ax + by = c, connaitre et utiliser les
propriétés de la divisibilité dans Z, reconnaitre que deux entiers sont premiers entre eux, résoudre dans Z², des
équations de type ax + by = c.

**Corrigé :**

### 1) a)

Si $(x,y)$ est solution de $(E)$ alors $2x-7y = 3 \Rightarrow y = 2(x-3y-1)-1$

$\Rightarrow y \equiv 1[2] \Rightarrow y$ est impair

**Autrement :** Si $(x,y)$ est solution de $(E)$ alors $2x-7y = 3$ et donc $7y = 2x-3$ et comme
$2x-3$ est impair donc $7y$ est impair et par suite $y$ l'est aussi

### 1) b)

$(x,y)$ est solution de $(E) \Rightarrow y$ est impair $\Rightarrow y = 2k+1$, $k \in \mathbb{Z}$

Pour $y = 2k+1$ on a : $2x = 7y+3 = 14k+10 \Rightarrow x = 7k+5$, $k \in \mathbb{Z}$

**Conclusion :** Toute solution de $(E)$ est de la forme $(7k+5,\,2k+1)$ où $k \in \mathbb{Z}$

### 1) c)

D'après b) Toute solution de $(E)$ est de la forme $(7k+5,\,2k+1)$ où $k \in \mathbb{Z}$

**Réciproquement :** pour tout $k \in \mathbb{Z}$ le couple $(7k+5,\,2k+1)$ vérifie l'équation $(E)$.

En effet : $2(7k+5)-7(2k+1) = 14k+10-14k-7 = 3$

**Conclusion :** $S_{\mathbb{Z}\times\mathbb{Z}} = \{(7k+5,\,2k+1)\ ;\ k \in \mathbb{Z}\}$

### 2)

Soit $p$ un chiffre tel que le nombre p795 est une référence d'un article

### 2) a)

p79 = 100p + 79 ; $100 \equiv 2[7] \Rightarrow 100p \equiv 2p\ [7]$ ; $79 \equiv 2[7]$ Donc $p79 \equiv 2p+2\ [7]$

### 2) b)

On a : p795 est une référence d'un article $\Rightarrow p79 = 7k_1+5$, $k_1 \in \mathbb{N}$

d'autre part : $p79 = 7k_2+2p+2$ où $k_2 \in \mathbb{Z} \Rightarrow 7k_1+5 = 7k_2+2p+2$

ainsi $2p-7(k_1-k_2) = 3 \Rightarrow 2p-7y = 3$ où $y = (k_1-k_2) \in \mathbb{Z}$

**Autrement :** p795 est une référence d'un article $\Rightarrow p79 \equiv 5[7]$

d'autre part : $p79 \equiv 2p+2\ [7]$ donc $2p+2 \equiv 5\ [7]$ signifie $2p \equiv 3\ [7]$ et par suite il existe un entier
relatif $y$ tel que $2p-7y = 3$

### 2) c)

D'après b) $(p,\ y)$ est une solution de $(E)$ donc $p = 7k+5$, $k \in \mathbb{Z}$ et $1 \leq p \leq 9$ et $\Rightarrow p = 5$

## Exercice 4 (6 points)

**Contenu :** Fonctions numériques d'une variable réelle : variations, branches infinies, point d'inflexion,
fonction réciproque, courbe.

**Aptitudes visées :** Etudier les variations et le signe d'une fonction, montrer qu'une fonction est une
bijection, appliquer le théorème des valeurs intermédiaires, étudier les branches infinies, étudier la position
relative de la courbe avec son asymptote, déterminer un point d'inflexion, tracer l'allure de la courbe
d'une fonction.

**Corrigé :**

### 1) a)

$g'(x) = xe^x$.

| $x$ | $-\infty$ | | $0$ | | $+\infty$ |
|---|:---:|:---:|:---:|:---:|:---:|
| $g'(x)$ | | $-$ | $0$ | $+$ | |
| $g(x)$ | | ↘ | $0$ | ↗ | |

### 1) b)

$g(0) = 0$ qui est un minimum absolu pour $g$ alors pour tout réel $x$, $g(x) \geq 0$.

### 2) a)

$f'(x) = g(x) \geq 0$ alors $f$ est strictement croissante sur $\mathbb{R}$.

### 2) b)

$f$ est continue et strictement croissante sur $\mathbb{R}$ et $f(\mathbb{R}) = \mathbb{R}$ donc $f$ est une bijection de $\mathbb{R}$ sur $\mathbb{R}$.

### 2) c)

$f(\mathbb{R}) = \mathbb{R}$ alors il existe un réel unique $\alpha$ tel que $f(\alpha) = 0$. $f(-2{,}7)\times f(-2{,}6) < 0$ alors $-2{,}7 < \alpha < -2{,}6$.

### 3) a)

$\lim\limits_{x \to -\infty} \left[f(x)-(x+3)\right] = 0$ alors D: $y = x+3$ est une asymptote à $(C)$ au voisinage de $-\infty$.

### 3) b)

$f(x)-(x+3) = (x-2)e^x$.

Si $x \leq 2$, alors $(C)$ est au dessous de D.

Si $x \geq 2$, alors $(C)$ est au dessus de D.

### 3) c)

$\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to +\infty} x\left[\dfrac{x-2}{x}e^x+1+\dfrac{3}{x}\right] = +\infty$ alors $(C)$ admet une branche parabolique de
direction celle de l'axe des ordonnées au voisinage de $+\infty$.

### 4) a)

$f$ est deux fois dérivable et $f''(x) = g'(x) = xe^x$.

$f''$ s'annule et change de signe en 0 alors $I(0,1)$ est un point d'inflexion pour $(C)$.

### 4) b)

> [Figure-2 : repère orthonormé $(O,\vec{i},\vec{j})$, unité graphique 1 cm, axes gradués de $-3$
> à $8$ (abscisses) et de $-4$ à $6$ (ordonnées), pointillés de grille ; la droite $D : y = x+3$
> (label $D$) ; la première bissectrice en pointillés ; la courbe $(C)$ de $f$ en trait épais : se
> confond avec $D$ (en dessous) au voisinage de $-\infty$, croît, passe par le point d'inflexion
> $I(0\,;\,1)$ où la tangente est horizontale (double flèche horizontale), recoupe $D$ au point
> $(2\,;\,5)$ puis monte très rapidement vers $+\infty$ ; la courbe $(C')$ de $f^{-1}$ en trait
> fin, symétrique de $(C)$ par rapport à la première bissectrice : part du bas à gauche en
> longeant une parallèle à $D$, croît lentement, coupe l'axe des abscisses vers $\alpha \approx -2{,}7$,
> passe par $I(0\,;\,1)$ où la tangente est verticale (double flèche verticale le long de
> $x = 1$), puis continue de croître lentement (vers $(8\,;\,2{,}3)$).]
