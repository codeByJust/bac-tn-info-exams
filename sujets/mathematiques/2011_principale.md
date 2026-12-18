---
subject: Mathématiques
section: Sciences de l'informatique
year: 2011
session: Principale
---

# Exercice 1 (6 points)

On considère dans l'ensemble $\mathbb{C}$ des nombres complexes l'équation $(E) : z^3 + iz^2 - 2z + 4i = 0$.

**1)**

- a) Vérifier que $i$ est une solution de l'équation $(E)$.
- b) En déduire que $z$ est solution de $(E)$ si et seulement si $z = i$ ou $z^2 + 2iz - 4 = 0$.

**2)**

- a) Résoudre l'équation $(E)$.
- b) Écrire les solutions sous forme exponentielle.

**3)** Dans le plan complexe muni d'un repère orthonormé $(O, \vec{u}, \vec{v})$, on considère les points $A$, $B$ et $C$ d'affixes respectives $i$, $\sqrt{3} - i$ et $-\sqrt{3} - i$.

- a) Placer les points $A$, $B$ et $C$ dans le repère $(O, \vec{u}, \vec{v})$.
- b) Montrer que le triangle $ABC$ est isocèle de sommet principal $A$.

# Exercice 2 (4 points)

Trois lycées ont tous acheté des scanners, des ordinateurs et des imprimantes.

- Le premier lycée a acheté un scanner, deux ordinateurs et trois imprimantes à 3200 dinars.
- Le second lycée a acheté quatre scanners, deux ordinateurs et cinq imprimantes à 4600 dinars.
- Le troisième lycée a acheté trois scanners, un ordinateur et trois imprimantes à 2700 dinars.

On désigne par $x$, $y$ et $z$ les prix d'achat respectifs d'un scanner, d'un ordinateur et d'une imprimante.

**1)** Montrer que $(x, y, z)$ est solution dans $\mathbb{R}^3$, d'un système linéaire $(S)$ qu'on établira.

**2)** On considère les matrices

$$A = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 2 & 5 \\ 3 & 1 & 3 \end{pmatrix} \quad \text{et} \quad B = \begin{pmatrix} 1 & -3 & 4 \\ 3 & -6 & 7 \\ -2 & 5 & -6 \end{pmatrix}$$

- a) Montrer que $A$ est inversible et que sa matrice inverse est $B$.
- b) En déduire le prix d'achat d'un scanner, d'un ordinateur et d'une imprimante.

# Exercice 3 (4 points)

On considère l'équation $(E) : 8x + 5y = 100$ où $x$ et $y$ sont deux inconnues entières.

**1)**

- a) Vérifier que si $(x, y)$ est solution de $(E)$ alors $x$ est un multiple de 5.
- b) En déduire l'ensemble des solutions de $(E)$ dans $\mathbb{Z} \times \mathbb{Z}$.

**2)** Une visite pour un musée a été organisée pour un groupe d'élèves. Les frais d'entrée pour ce groupe sont élevés à 100 dinars. Le prix d'un billet d'accès au musée est de 8 dinars pour un lycéen et de 5 dinars pour un collégien.

Quelles sont les compositions possibles de ce groupe en lycéens et collégiens ?

# Exercice 4 (6 points)

Le tableau ci-dessous représente les variations d'une fonction $f$ définie sur $[0, +\infty[$ :

| $x$ | $0$ | | $\sqrt{e}$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f'(x)$ | | $+$ | $0$ | $-$ | |
| $f$ | $0$ | ↗ | $\dfrac{e}{2}$ | ↘ | $-\infty$ |

Le plan est rapporté à un repère orthonormé $(O, \vec{i}, \vec{j})$. On suppose que la courbe représentative $\mathscr{C}$ de $f$ passe par le point $A(1, 1)$ et que la tangente $T$ à cette courbe en ce point a pour équation $y = x$.

**1)**

- a) Donner $\lim\limits_{x \to +\infty} f(x)$.
- b) Déterminer $f(1)$ et $f'(1)$.

**2)** La fonction $f$ est définie par :

$$\begin{cases} f(x) = x^2(1 - \ln x), \text{ pour tout } x \in \,]0, +\infty[ \\ f(0) = 0 \end{cases}$$

- a) Étudier la dérivabilité de $f$ à droite en 0 et interpréter graphiquement le résultat obtenu.
- b) Montrer que la courbe $\mathscr{C}$ admet une branche parabolique au voisinage de $+\infty$ qu'on précisera.
- c) Déterminer les coordonnées des points d'intersection de la courbe $\mathscr{C}$ et l'axe des abscisses.
- d) Tracer la tangente $T$ et la courbe $\mathscr{C}$.

**3)** Soit $\mathscr{A}$ l'aire de la partie du plan limitée par la courbe $\mathscr{C}$, l'axe des abscisses et les droites d'équations $x = 1$ et $x = e$.

Calculer, à l'aide d'une intégration par parties, l'aire $\mathscr{A}$.


---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Section : Sciences de
> l'informatique — Session principale 2011 — Matière : Mathématiques »). Rédaction d'origine
> conservée, y compris les coquilles d'impression. Les figures sont décrites en
> `> [Figure-N : ...]` ou reproduites en tableau GFM.
> Note de transcription : le document source structure chaque exercice en « Contenu », « Aptitudes
> visées » et « Corrigé » ; certaines formules y sont des images en basse résolution. Le barème
> qu'il indique diffère de celui du sujet : Exercice 1 (4 points), Exercice 2 (5,5 points),
> Exercice 3 (4,5 points), Exercice 4 (6 points).

## Exercice 1 (6 points)

**Contenu :** Nombres complexes - géométrie

**Aptitudes visées :** Représenter un point connaissant son affixe, déterminer le module d'un
nombre complexe, résoudre une équation du second degré à coefficients complexes, connaitre la
nature d'un triangle.

**Corrigé :**

### 1) a)

$i^3+i.i^2-2i+4i = -i-i-2i+4i = 0$ donc $i$ est une solution de $(E)$.

### 1) b)

Comme $i$ est une solution de $(E)$ alors on peut écrire :

$z^3+iz^2-2z+4i = (z-i)(z^2+bz+c) = z^3+(b-i)z^2+(c-ib)z-ic$

Par identification, on obtient $\begin{cases} b-i = i \\ c-ib = -2 \\ -ic = 4 \end{cases}$ d'où $b = 2i$ et $c = -4$.

Par suite $z^3+iz^2-2z+4i = (z-i)(z^2+2iz-4)$

### 2) a)

$(z-i)(z^2+2iz-4) = 0$ signifie $z = i$ ou $z^2+2iz-4 = 0$.

Or $z^2+2iz-4 = 0$. $a = 1$, $b = 2i = 2b'$ signifie $b' = i$ et $c = -4$

Donc $\Delta' = b'^2-ac = 3$ d'où $z' = -i+\sqrt{3}$ et $z'' = -i-\sqrt{3}$

**Conclusion :** $S_{\mathbb{C}} = \{\ i\ ;\ -i+\sqrt{3}\ \ ;\ -i-\sqrt{3}\ \}$.

### 2) b)

Question hors programme. (non notée)

> (Le corrigé officiel ne traite pas la question 2) b) : « Question hors programme. (non notée) ».)

### 3) a)

> [Figure-1 : repère orthonormé $(O,\vec{u},\vec{v})$ gradué de $-2$ à $2$ sur l'axe des abscisses
> et de $-1$ à $1$ sur l'axe des ordonnées ; points $A(0\,;\,1)$, $B(\sqrt{3}\,;\,-1)$ et
> $C(-\sqrt{3}\,;\,-1)$ marqués (points bleus) ; le triangle $ABC$ est grisé en orangé clair ; des
> pointillés verticaux relient $B$ et $C$ aux graduations $\sqrt{3}$ et $-\sqrt{3}$ de l'axe des
> abscisses.]

### 3) b)

$AB = \left|z_B-z_A\right| = \left|-i+\sqrt{3}-i\right| = \left|\sqrt{3}-2i\right| = \sqrt{3+4} = \sqrt{7}$.

$AC = \left|z_C-z_A\right| = \left|-i-\sqrt{3}-i\right| = \left|-\sqrt{3}-2i\right| = \sqrt{3+4} = \sqrt{7}$.

Ainsi $AB = AC$ donc $ABC$ est un triangle isocèle de sommet principale $A$.

## Exercice 2 (4 points)

**Contenu :** Déterminant d'une matrice d'ordre3, inverse d'une matrice d'ordre3, système
linéaire $3\times 3$.

**Aptitudes visées :** Modéliser une situation par un système linéaire, calculer le déterminant
d'une matrice d'ordre3, reconnaitre l'inverse d'une matrice d'ordre3, résoudre un système
linéaire $3\times 3$.

**Corrigé :**

### 1)

$(S) : \begin{cases} x+2y+3z = 3200 \\ 4x+2y+5z = 4600 \\ 3z+y+3z = 2700 \end{cases}$

### 2) a)

$\det(A) = \begin{vmatrix} 1 & 2 & 3 \\ 4 & 2 & 5 \\ 3 & 1 & 3 \end{vmatrix} = \begin{vmatrix} 2 & 5 \\ 1 & 3 \end{vmatrix} - 4\begin{vmatrix} 2 & 3 \\ 1 & 3 \end{vmatrix} + 3\begin{vmatrix} 2 & 3 \\ 2 & 5 \end{vmatrix} = 1-12+12 = 1 \neq 0$ donc A est
inversible.

$A\times B = \begin{pmatrix} 1 & 2 & 3 \\ 4 & 2 & 5 \\ 3 & 1 & 2 \end{pmatrix}\begin{pmatrix} 1 & -3 & 4 \\ 3 & -6 & 7 \\ -2 & 5 & -6 \end{pmatrix} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} = I_3$ donc $A^{-1} = B$

### 2) b)

Le système $(S)$ équivaut à $AU = V$ avec $U = \begin{pmatrix} x \\ y \\ z \end{pmatrix}$ et $V = \begin{pmatrix} 3200 \\ 4600 \\ 2700 \end{pmatrix}$

Par suite $AU = V$ signifie $U = A^{-1}V$ signifie $U = BV$ signifie

$\begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} 1 & -3 & 4 \\ 3 & -6 & 7 \\ -2 & 5 & -6 \end{pmatrix}\begin{pmatrix} 3200 \\ 4600 \\ 2700 \end{pmatrix}$

D'où $x = 200$ dinars ; $y = 900$ dinars et $z = 400$ dinars.

## Exercice 3 (4 points)

**Contenu :** Arithmétique.

**Aptitudes visées :** Modéliser une situation par une équation du type ax + by = c, connaitre et
utiliser les propriétés de la divisibilité dans Z, calculer le pgcd de deux entiers, reconnaitre que
deux entiers sont premiers entre eux, résoudre dans Z², des équations du type ax + by = c.

**Corrigé :**

### 1) a)

Si $(x\ ,\ y)$ est solution de $(E)$ alors $8x+5y = 100$ signifie $8x = 100-5y = 5(20-y)$ ce qui
donne que 5 divise $8x$ et comme $5\wedge 8 = 1$ donc d'après le théorème de Gauss 5 divise x c'est-à-dire x est un multiple de 5.

### 1) b)

D'après a) si $(x\ ,\ y)$ est solution de $(E)$ alors x est multiple de 5 donc $x = 5k$, $k \in \mathbb{Z}$

on remplace $x$ dans l'équation $(E)$ on obtient $8\times 5k+5y = 100$ signifie $8k+y = 20$

d'où $y = 20-8k$, $k \in \mathbb{Z}$.

Réciproquement, pour tout $k \in \mathbb{Z}$ le couple $(x\ ,\ y) = (5k,\ 20-8k)$ vérifier l'équation $(E)$

**Conclusion** $S_{\mathbb{Z}\times\mathbb{Z}} = \{(5k,\ 20-8k)\ ;\ k \in \mathbb{Z}\}$.

### 2)

soit $x$ le nombre de lycéens et $y$ le nombre de collégiens.

Les composantes possibles de ce groupe vérifier l'équation $(E)$ : $8x+5y = 100$ donc
d'après 1) $(x\ ,\ y) = \{(5k,\ 20-8k)$, $k \in \mathbb{Z}$.

Or $x \geq 0$ et $y \geq 0$ donc $5k \geq 0$ et $20-8k \geq 0$ ce qui donne $k \geq 0$ et $k \leq \dfrac{20}{8}$

Ainsi $k \in \{\ 1,\ 2\ \}$.

**Conclusion :** $(x\ ,\ y) \in \{\ (5,\ 12)\ ;\ (10,\ 4)\ \}$.

## Exercice 4 (6 points)

**Contenu :** Fonctions numériques ; limites, continuité, dérivabilité, variation, tangente à une
courbe en un point, courbe, calcul d'aire.

**Aptitudes visées :** Lire un tableau de variation d'une fonction, déterminer les limites d'une
fonction, déterminer la dérivée d'une fonction, déterminer le sens de variation d'une fonction,
reconnaitre une équation de la tangente à une courbe en un point, identifier les branches infinies
d'une courbe, tracer une courbe, calculer l'aire d'une partie du plan.

**Corrigé :**

### 1) a)

$\lim\limits_{x \to +\infty} f(x) = -\infty$.

### 1) b)

$A(1,\ 1) \in C$ signifie $f(1) = 1$

$T : y = x$ est la tangente à $C$ au point $A(1,\ 1)$ donc $f'(1) = 1$.

### 2) a)

$\lim\limits_{x \to 0^+} \dfrac{f(x)-f(0)}{x-0} = \lim\limits_{x \to 0^+} \dfrac{f(x)}{x} = \lim\limits_{x \to 0^+} x(1-\ln x) = \lim\limits_{x \to 0^+} (x-x\ln x) = 0$.

Ainsi $f$ est dérivable à droite en 0 et $f'_d(0) = 0$ et par suite $C$ admet une demi tangente
horizontale à dirigée à droite au point $O$.

### 2) b)

On a $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to +\infty} x(1-\ln x) = -\infty$.

donc $C$ admet une branche parabolique de direction $(Oy)$ au voisinage de $+\infty$.

### 2) c)

$f(x) = 0$ signifie $x = 0$ ou $(1-\ln x) = 0$ signifie $x = 0$ ou $\ln x = 1$ signifie $x = 0$ ou $x = e$.

**Conclusion :** $C \cap (Ox) = \{\ O(0,\ 0)\ ;\ B(e,\ 0)\ \}$.

### 2) d)

> [Figure-2 : repère orthonormé $(O,\vec{i},\vec{j})$ ; la tangente $T : y = x$ (en bleu) ; la
> courbe $C$ de $f$ (en rouge) : part de $O$ avec une demi-tangente horizontale à droite, croît,
> passe par $A(1\,;\,1)$ situé sur $T$, atteint son maximum en $\left(\sqrt{e}\,;\,\dfrac{e}{2}\right)$
> où la tangente est horizontale (flèche), décroît, coupe l'axe des abscisses en $B(e\,;\,0)$ puis
> descend de plus en plus vite vers $-\infty$ ; pointillés vers les graduations $1$, $\sqrt{e}$
> et $e$ sur l'axe des abscisses et $\dfrac{e}{2}$ sur l'axe des ordonnées ; graduations $1$,
> $-1$, $-2$ sur l'axe des ordonnées.]

### 3)

$A =$ … $=$ … .

> (Les deux formules de cette ligne sont des images non restituées dans le document source.)

A l'aide d'une intégration par partie, on pose : $u(x) = 1-\ln x$ et $v'(x) = x^2$

donc $u'(x) = -\dfrac{1}{x}$ et $v(x) = \dfrac{1}{3}x^3$, ce qui donne :

$A = \left[\dfrac{1}{3}x^3(1-\ln x)\right]_1^e+\dfrac{1}{3}\displaystyle\int_1^e x^2\,dx = -\dfrac{1}{3}+\dfrac{1}{3}\left[\dfrac{1}{3}x^3\right]_1^e = \dfrac{e^3-4}{9}$ (u.a).
