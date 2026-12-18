---
subject: Mathématiques
section: Sciences de l'informatique
year: 2017
session: Contrôle
---

# Exercice 1 (4 points)

On considère la suite $(u_n)$ définie sur $\mathbb{N}$ par

$$\begin{cases} u_0 = \dfrac{1}{3} \\ u_{n+1} = \dfrac{2u_n}{1 + u_n} \quad \text{pour tout } n \in \mathbb{N}. \end{cases}$$

**1)**

- a) Montrer que pour tout $n \in \mathbb{N}$, $0 < u_n < 1$
- b) Montrer que la suite $(u_n)$ est croissante
- c) Montrer que la suite $(u_n)$ est convergente

**2)** On considère la suite $(v_n)$ définie pour tout $n \in \mathbb{N}$ par : $v_n = \dfrac{u_n}{1 - u_n}$

- a) Montrer que la suite $(v_n)$ est une suite géométrique dont on précisera sa raison
- b) Exprimer pour tout entier $n \in \mathbb{N}$, $v_n$ puis $u_n$ en fonction de $n$
- c) En déduire $\lim\limits_{n \to +\infty} u_n$

# Exercice 2 (4 points)

La probabilité qu'un autobus parte à temps est 0,85 ; la probabilité qu'il parte à temps et arrive à temps est 0,75 et la probabilité qu'il arrive à temps est 0,78.

Soient P l'événement : « L'autobus part à temps »

et A l'événement : « L'autobus arrive à temps »

**1)** Déterminer la probabilité de chacun des évènements P, A et P ∩ A.

**2)** Calculer la probabilité de chacun des évènements suivants :

- a) $A_1$ : « l'autobus arrive à temps sachant qu'il est parti à temps »
- b) $A_2$ : « l'autobus ne parte pas à temps et arrive à temps »

**3)** Pour se rendre au travail le matin, un ouvrier empreinte l'autobus.

Quelle est la probabilité pour que cet ouvrier arrive en retard au plus une fois pendant les 6 jours de travail de la semaine ?

# Exercice 3 (6 points)

On considère la fonction $f$ définie sur $[0, +\infty[$ par $f(x) = \sqrt{x}\,e^{-x}$. Soit $\mathcal{C}$ sa représentation graphique dans un repère orthonormé $(O ; \vec{i}, \vec{j})$ (unité graphique 4 cm).

**1)**

- a) Montrer que $\lim\limits_{x \to +\infty} f(x) = 0$
- b) Montrer que pour tout réel $x > 0$, $f'(x) = \dfrac{1 - 2x}{2\sqrt{x}}e^{-x}$. Préciser le signe de $f'$
- c) Déterminer $\lim\limits_{x \to 0^+} \dfrac{f(x)}{x}$ et interpréter le résultat obtenu

**2)**

- a) Dresser le tableau de variation de $f$
- b) Construire $\mathcal{C}$

**3)** On considère la suite $(u_n)$ définie pour tout $n \in \mathbb{N}$ par $u_n = \displaystyle\int_0^n f(t)\,dt$

- a) Démontrer que la suite $(u_n)$ est croissante
- b) Montrer que pour $t \geq 0$, $8t \leq (t + 2)^2$

  En déduire que pour $t \geq 0$, $\sqrt{t} \leq \dfrac{t + 2}{2\sqrt{2}}$.

- c) A l'aide d'une intégration par parties, calculer $\displaystyle\int_0^n (t + 2)e^{-t}\,dt$
- b) Montrer alors que $(u_n)$ est convergente et donner un encadrement de sa limite à $10^{-1}$ près.

# Exercice 4 (6 points)

**1)** On considère l'équation

$$(E_1)\ \ 5x - 7y = 3, \quad \text{où } x \text{ et } y \text{ sont des entiers relatifs}$$

- a) Vérifier que $(2, 1)$ est une solution de $(E_1)$
- b) Déterminer l'ensemble des solutions de $(E_1)$
- c) Soit $(a, b)$ une solution de $(E_1)$. On note $d = \text{PGCD}(a, b)$, préciser les valeurs possibles de $d$
- d) Pour chaque valeur de $d$ donner un exemple de solution

**2)** On considère l'équation

$$(E_2)\ \ 5x^2 - 7y^2 = 3, \quad \text{où } x \text{ et } y \text{ sont des entiers relatifs}$$

- a) Montrer que si $x$ et $y$ sont des multiples de 3, alors le couple $(x, y)$ n'est pas solution de $(E_2)$
- b) Montrer que si le couple $(x, y)$ est une solution de $(E_2)$ alors $2x^2 \equiv y^2\ [3]$
- c) Soit $z$ un entier relatif, compléter les congruences suivantes :

  - Si $z \equiv 1\ [3]$ alors $z^2 \equiv \dots\ [3]$
  - Si $z \equiv 2\ [3]$ alors $z^2 \equiv \dots\ [3]$

- d) En déduire que l'équation $(E_2)$ n'admet pas de solution.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Correction de l'épreuve de
> mathématiques (bac Sciences de l'informatique) — Session de contrôle 2017 »). Rédaction d'origine
> conservée, y compris les coquilles d'impression. Les figures sont décrites en
> `> [Figure-N : ...]` ou reproduites en tableau GFM.

## Exercice 1 (4 points)

**De quoi s'agit-il ?**

\* suites réelles, convergence

\* suites géométriques, terme général

**1) a)** \* $n = 0$ , $0 < u_0 = \dfrac{1}{3} < 1$ donc $P(0)$ est vraie.

\* Supposons que pour $n$ entier naturel donné, $P(n)$ est vraie (c'est à dire $0 < u_n < 1$)

Montrons que $P(n+1)$ est vraie (c'est à dire $0 < u_{n+1} < 1$)

$u_{n+1} = \dfrac{2u_n}{1+u_n} = \dfrac{2(u_n+1)-2}{1+u_n} = 2 - \dfrac{2}{1+u_n}$

On a : $0 < u_n < 1 \Rightarrow 1 < 1+u_n < 2$

$\Rightarrow \dfrac{1}{2} < \dfrac{1}{1+u_n} < 1$

$\Rightarrow 0 < u_{n+1} = 2 - \dfrac{2}{1+u_n} < 1$

Donc l'implication $P(n) \Rightarrow P(n+1)$ est vraie.

Conclusion : Pour tout $n \geq 0$ , $0 < u_n < 1$.

**b)** $u_{n+1} - u_n = \dfrac{2u_n}{1+u_n} - u_n = u_n\left(\dfrac{2}{1+u_n} - 1\right) = \dfrac{u_n}{1+u_n}(2-1-u_n) = \dfrac{u_n}{1+u_n}(1-u_n) > 0$.

Donc la suite $(u_n)$ est croissante.

**c)** $(u_n)$ est une suite croissante et majorée donc elle est convergente.

**2) a)** $v_{n+1} = \dfrac{u_{n+1}}{1-u_{n+1}} = \dfrac{\frac{2u_n}{1+u_n}}{1-\frac{2u_n}{1+u_n}} = \dfrac{2u_n}{1+u_n-2u_n} = \dfrac{2u_n}{1-u_n} = 2v_n$

Donc $(v_n)$ est une suite géométrique de raison $q = 2$.

**b)** $v_0 = \dfrac{u_0}{1-u_0} = \dfrac{\frac{1}{3}}{1-\frac{1}{3}} = \dfrac{1}{2}$ puis $v_n = v_0q^n = \dfrac{1}{2}\times 2^n = 2^{n-1}$

$v_n = \dfrac{u_n}{1-u_n}$ sig $u_n = \dfrac{v_n}{1+v_n} = \dfrac{2^{n-1}}{1+2^{n-1}}$

**c)** $\lim\limits_{n \to +\infty} u_n = \lim\limits_{n \to +\infty} \dfrac{2^{n-1}}{1+2^{n-1}} = \lim\limits_{n \to +\infty} \dfrac{1}{\frac{1}{2^{n-1}}+1} = 1$.

## Exercice 2 (4 points)

**De quoi s'agit-il ?**

\* Calcul de probabilités d'évènements

\* Probabilité conditionnelle, probabilité totale

\* Loi binomiale

**1)** $P(P) = 0{,}85$ , \quad $P(A) = 0{,}78$ \quad et \quad $P(P\cap A) = 0{,}75$

**2)** $P(A_1) = P(A/P) = \dfrac{P(A\cap P)}{P(P)} = \dfrac{15}{17}$

$P(A_2) = P(\overline{P}\cap A) = P(A) - P(P\cap A) = 0{,}78 - 0{,}75 = 0{,}03$

**3)** $n = 6$ et $p = P(\overline{A}) = 1 - P(A) = 0{,}22$

Soit $X$ la variable aléatoire qui est égale au nombre de fois qu'il arrive en retard

$X$ suit la loi binomiale de paramètres $(n,p)$.

$P(X \leq 1) = P(X = 0) + P(X = 1) = C_6^0\times 0{,}22^0\times 0{,}78^6 + C_6^1\times 0{,}22^1\times 0{,}78^5 \approx 0{,}606$

## Exercice 3 (6 points)

**De quoi s'agit-il ?**

\* fonction en exponentielle

\* Suite définie par une intégrale : Convergence et encadrement de la limite

**1) a)** $\lim\limits_{x \to +\infty} f(x) = \lim\limits_{x \to +\infty} \sqrt{x}\,e^{-x} = \lim\limits_{x \to +\infty} \dfrac{1}{\sqrt{x}}\times\dfrac{1}{e^x} = 0$

La droite d'équation $y = 0$ est une asymptote horizontale à $\mathscr{C}$ au voisinage de $+\infty$.

**b)** $f$ est définie et continue sur $[0,+\infty[$.

$f$ est dérivable sur $]0,+\infty[$ et pour tout $x > 0$ on a $f'(x) = \dfrac{1}{2\sqrt{x}}e^{-x} + \sqrt{x}(-e^{-x}) = \left(\dfrac{1-2x}{2\sqrt{x}}\right)e^{-x}$

$f'(x) = 0$ sig $1-2x = 0$

sig $x = \dfrac{1}{2}$

\* si $0 < x < \dfrac{1}{2}$ alors $f'(x) > 0$

\* si $x > \dfrac{1}{2}$ alors $f'(x) < 0$

**c)** $\lim\limits_{x \to 0^+} \dfrac{f(x)}{x} = \lim\limits_{x \to 0^+} \dfrac{f(x)-f(0)}{x-0} = \lim\limits_{x \to 0^+} \dfrac{1}{\sqrt{x}\,e^x} = +\infty$

Donc $f$ n'est pas dérivable à droite en $0$ et $\mathscr{C}$ admet au point d'abscisse $0$ une demi tangente verticale dirigée vers le haut.

**2) a)** Tableau de variations de $f$ :

| $x$ | $0$ | | $\dfrac{1}{2}$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f'(x)$ | | $+$ | $\phi$ | $-$ | |
| $f(x)$ | $0$ | ↗ | $f\left(\dfrac{1}{2}\right)$ | ↘ | $0$ |

$f\left(\dfrac{1}{2}\right) = \dfrac{1}{\sqrt{2}}\,e^{-\frac{1}{2}} \approx 0{,}43$

**b) Représentation graphique :**

> [Figure-1 : repère quadrillé gradué de $-1$ à $4$ en abscisses et $-1$ à $1$ en ordonnées. La courbe $\mathscr{C}$ part de l'origine avec une demi-tangente verticale, croît jusqu'au maximum marqué en pointillés à l'abscisse $\dfrac{1}{2}$ (avec une flèche horizontale indiquant le maximum), puis décroît asymptotiquement vers l'axe des abscisses.]

**3) a)** $u_{n+1} - u_n = \displaystyle\int_0^{n+1} f(t)dt - \int_0^n f(t)dt = \int_n^{n+1} f(t)dt \geq 0$ car $n+1 > n$ et $f$ positive sur $[0,+\infty[$.

donc $(u_n)$ est croissante.

**b)** $t \geq 0$ , $(t+2)^2 - 8t = t^2+4t+4-8t = t^2-4t+4 = (t-2)^2 \geq 0$

sig $8t \leq (t+2)^2$

sig $\sqrt{8t} = 2\sqrt{2}\times\sqrt{t} \leq t+2$

sig $\sqrt{t} \leq \dfrac{t+2}{2\sqrt{2}}$

**c)** On pose : $u(t) = t+2 \to u'(t) = 1$ (Intégration par parties)

$v'(t) = e^{-t} \to v(t) = -e^{-t}$

$\displaystyle\int_0^n (t+2)\,e^{-t}dt = [-(t+2)e^{-t}]_0^n - \int_0^n -e^{-t}dt = [-(t+2)e^{-t}]_0^n + [-e^{-t}]_0^n = 3 - (n+3)e^{-n}$

**d)** $u_n = \displaystyle\int_0^n f(t)dt = \int_0^n \sqrt{t}\,e^{-t}dt \leq \int_0^n \dfrac{(t+2)}{2\sqrt{2}}e^{-t}dt = \dfrac{1}{2\sqrt{2}}\int_0^n (t+2)e^{-t}dt = \dfrac{3-(n+3)e^{-n}}{2\sqrt{2}} \leq \dfrac{3}{2\sqrt{2}}$

donc $(u_n)$ est majorée.

$(u_n)$ est une suite croissante et majorée donc elle est convergente.

## Exercice 4 (6 points)

**De quoi s'agit-il ?**

\* Arithmétique : Résolution d'équations dans $\mathbb{Z}\times\mathbb{Z}$

\* PGCD et PPCM

\* Congruences

**1) a)** $(E_1) : 5x-7y = 3$ , $5\times 2 - 7\times 1 = 10-7 = 3$

Donc $(x_0,y_0) = (2,1)$ est une solution de $(E_1)$.

**b)** $(x_0,y_0) = (2,1)$ est une solution particulière de $(E_1)$.

$5x-7y = 3$ (1)

$5x_0-7y_0 = 3$ (2)

$(1)-(2) \Rightarrow 5(x-x_0) = 7(y-y_0)$

$\Rightarrow 7\,/\,5(x-x_0)$

$7\,/\,5(x-x_0)$ et $PGCD(7,5) = 1$ d'où d'après le lemme de Gauss $7\,/\,x-x_0$

$\Rightarrow x-x_0 = 7k$ avec $k \in \mathbb{Z}$

$\Rightarrow x = x_0+7k$ avec $k \in \mathbb{Z}$

d'autre part $5(x-x_0) = 7(y-y_0) \Rightarrow 5\times 7k = 7(y-y_0)$

$\Rightarrow 5\times k = y-y_0$

$\Rightarrow y = y_0+5k$

Conclusion : $S_{\mathbb{Z}\times\mathbb{Z}} = \{(2+7k\,,\,1+5k)\,/\,k \in \mathbb{Z}\}$

**c)** $(a,b)$ solution de $(E_1)$ sig $5a-7b = 3$.

On pose $d = a\wedge b \Rightarrow d\,/\,a$ et $d\,/\,b$

$\Rightarrow d\,/\,5a-7b = 3$

$\Rightarrow d = 1$ ou $d = 3$

**d)** $d = 1$ , $(2,1)$ solution de $(E_1)$ avec $2\wedge 1 = 1$

$d = 3$ , $(9,6)$ solution de $(E_1)$ avec $9\wedge 6 = 3$

**2) a)** $(E_2) : 5x^2-7y^2 = 3$

On pose $x = 3k$ et $y = 3k'$ avec $k,k' \in \mathbb{Z}$.

donc $5x^2-7y^2 = 9(5k^2-7k'^2) = 3$ implique $9\,/\,3$ impossible.

**b)** $(x,y)$ est solution de $(E_2)$ sig $5x^2-7y^2 = 3$

or $5 \equiv 2\,[3]$ et $7 \equiv 1\,[3]$ donc $5x^2-7y^2 \equiv 3\,[3] \Rightarrow 2x^2 \equiv y^2\,[3]$

**c)** si $z \equiv 1\,[3]$ alors $z^2 \equiv 1\,[3]$

si $z \equiv 2\,[3]$ alors $z^2 \equiv 1\,[3]$

**d)** $(x,y)$ est solution de $(E_2) \Rightarrow x$ et $y$ ne sont pas des multiples de $3$.

$\Rightarrow x \equiv 1$ ou $2\,[3]$ et $y \equiv 1$ ou $2\,[3]$

$\Rightarrow 2x^2 \not\equiv y^2\,[3]$

Donc $(E_2)$ n'a pas de solutions dans $\mathbb{Z}\times\mathbb{Z}$.
