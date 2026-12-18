---
subject: Mathématiques
section: Sciences de l'informatique
year: 2018
session: Contrôle
---

# Exercice 1 (4 points)

On considère la matrice

$$A = \begin{pmatrix} -1 & -2 & 1 \\ 1 & 1 & 1 \\ 2 & -1 & 1 \end{pmatrix}$$

**1)** Calculer $\det A$. En déduire que $A$ est inversible.

**2)**

- a) Montrer que $A^2 = \begin{pmatrix} 1 & -1 & -2 \\ 2 & -2 & 3 \\ -1 & -6 & 2 \end{pmatrix}$
- b) Vérifier que $A^3 - A^2 = -7 \times I_3$ où $I_3$ est la matrice unité d'ordre 3.
- c) En déduire $A^{-1}$ la matrice inverse de $A$.

**3)** On considère le système $(S)$ suivant :

$$(S):\ \begin{cases} -x - 2y + z = 3 \\ x + y + z = 7 \\ 2x - y + z = 1 \end{cases} \text{ où } x, y \text{ et } z \text{ sont des réels}$$

- a) Écrire ce système sous forme matricielle.
- b) Résoudre alors le système $(S)$.

# Exercice 2 (4,5 points)

Une urne contient trois boules blanches et trois boules noires. On tire au hasard, successivement et avec remise, $n$ boules de l'urne ($n$ étant un entier supérieur ou égal à 2).

On considère les événements :

- $A$ : « obtenir des boules de couleurs différentes »
- $B$ : « obtenir au plus une boule blanche »
- $C$ : « obtenir $n$ boules de même couleur »
- $D$ : « obtenir une seule boule blanche »

**1)**

- a) Montrer que $p(C) = \dfrac{1}{2^{n-1}}$
- b) Calculer $p(D)$.

**2)**

- a) Montrer que $p(A) = 1 - \dfrac{1}{2^{n-1}}$
- b) Montrer que $p(B) = \dfrac{n + 1}{2^n}$
- c) Vérifier que $p(A \cap B) = p(D)$

**3)** Soit $(u_n)$ la suite définie pour $n \geq 2$ par : $u_n = 2^{n-1} - (n + 1)$

- a) Montrer que $(u_n)$ est croissante.
- b) En déduire que $u_n$ s'annule uniquement pour $n = 3$.

**4)** Pour quelles valeurs de $n$ a-t-on $p(A \cap B) = p(A) \times p(B)$ ?

# Exercice 3 (5,5 points)

**1)** On considère l'équation $(E) : 5x - 26y = 1$ où $x$ et $y$ sont des entiers relatifs.

- a) Vérifier que $(-5, -1)$ est une solution de $(E)$.
- b) En déduire l'ensemble des solutions de $(E)$.

**2)** On assimile chaque lettre de l'alphabet à un entier comme l'indique le tableau ci-dessous :

| A | B | C | D | E | F | G | H | I | J | K | L | M |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |

| N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 |

On définit un procédé de codage de la façon suivante :

- à la lettre que l'on veut coder, on associe l'entier $n$ correspondant dans le tableau.
- on calcule le reste de la division euclidienne de $5n + 2$ par 26 que l'on note $m$.
- à l'entier $m$, on associe la lettre correspondante dans le tableau.

- a) Vérifier que la lettre F est « codée » B.
- b) Coder le mot BAC, sachant que le codage s'effectue « lettre par lettre » et dans l'ordre.

**3)**

- a) Montrer que pour tous entiers $n$ et $m$, on a :

$$5n + 2 \equiv m\ [26] \iff n \equiv 21m + 10\ [26]$$

- b) En déduire un procédé permettant de reconnaître une lettre « codée ».
- c) Reconnaître le mot dont le code est « UA ».

# Exercice 4 (6 points)

**1)** On considère la fonction $f$ définie sur $]1, +\infty[$ par : $f(x) = \dfrac{x}{\ln x}$.

- a) Calculer les limites suivantes : $\lim\limits_{x \to 1^+} f(x)$ et $\lim\limits_{x \to +\infty} f(x)$.
- b) Déterminer $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x}$ et interpréter graphiquement le résultat.

**2)**

- a) Vérifier que pour tout $x \in \,]1, +\infty[$, $f'(x) = \dfrac{\ln x - 1}{(\ln x)^2}$.
- b) Dresser le tableau de variations de $f$.
- c) Montrer que la restriction de $f$ réalise une bijection de $[e, +\infty[$ sur $[e, +\infty[$. On note $f^{-1}$ sa réciproque.

**3)** Tracer les courbes représentatives de $f$ et $f^{-1}$ dans un repère orthonormé $(O, \vec{i}, \vec{j})$.

**4)** On définit la suite $(u_n)$ par $u_0 = 3$ et pour tout $n \in \mathbb{N}$, $u_{n+1} = f(u_n)$.

- a) Montrer, par récurrence, que pour tout $n \in \mathbb{N}$, $u_n \geq e$.
- b) Montrer que la suite $(u_n)$ est décroissante.
- c) En déduire que la suite $(u_n)$ est convergente et déterminer sa limite.

**5)**

- a) Montrer que pour tout $x \geq e$, $f'(x) = \dfrac{1}{4} - \dfrac{1}{4}\left(1 - \dfrac{2}{\ln x}\right)^2$
- b) En déduire que pour tout $x \geq e$, $0 \leq f'(x) \leq \dfrac{1}{4}$.

**6)**

- a) Montrer, à l'aide de l'inégalité des accroissements finis, que pour tout $n \in \mathbb{N}$, $\left|u_{n+1} - e\right| \leq \dfrac{1}{4}\left|u_n - e\right|$.
- b) En déduire que, pour tout $n \in \mathbb{N}$, $\left|u_n - e\right| \leq \dfrac{1}{4^n}$.
- c) Retrouver ainsi la limite de la suite $(u_n)$.

---

# CORRIGÉ OFFICIEL

> Transcription verbatim du corrigé officiel (document source : PDF « Correction de l'épreuve de
> mathématiques (bac Sciences de l'informatique) — Session de contrôle 2018 »). Barème et rédaction
> d'origine conservés, y compris les coquilles d'impression. Les figures sont décrites en
> `> [Figure-N : ...]` ou reproduites en tableau GFM.

## Exercice 1 (4 points)

**1)** $detA = \begin{vmatrix}-1&-2&1\\1&1&1\\2&-1&1\end{vmatrix}$ \quad $detA = -7 \neq 0$ donc $A$ est inversible

**2) a)** $A^2 = A\times A = \begin{pmatrix}1&-1&-2\\2&-2&3\\-1&-6&2\end{pmatrix}$

**b)** $A^3 = A^2\times A = \begin{pmatrix}-6&-1&-2\\2&-9&3\\-1&-6&-5\end{pmatrix}$ \quad ; \quad $A^3 - A^2 = \begin{pmatrix}-7&0&0\\0&-7&0\\0&0&-7\end{pmatrix} = -7I_3$

**c)** $A^3 - A^2 = -7I_3$ donc $A\left(\dfrac{A^2-A}{-7}\right) = I_3$ donc $A^{-1} = \dfrac{-1}{7}(A^2-A)$

**3) a)** $\begin{cases}-x-2y+z=3\\x+y+z=7\\2x-y+z=1\end{cases} \iff \begin{pmatrix}-1&-2&1\\1&1&1\\2&-1&1\end{pmatrix}\begin{pmatrix}x\\y\\z\end{pmatrix} = \begin{pmatrix}3\\7\\1\end{pmatrix} \iff A\begin{pmatrix}x\\y\\z\end{pmatrix} = \begin{pmatrix}3\\7\\1\end{pmatrix}$

**b)** $A\begin{pmatrix}x\\y\\z\end{pmatrix} = \begin{pmatrix}3\\7\\1\end{pmatrix} \iff \begin{pmatrix}x\\y\\z\end{pmatrix} = A^{-1}\begin{pmatrix}3\\7\\1\end{pmatrix} = \begin{pmatrix}\dfrac{-10}{7}\\[4pt] \dfrac{16}{7}\\[4pt] \dfrac{43}{7}\end{pmatrix}$ donc $S_{\mathbb{R}^3} = \left\{\left(\dfrac{-10}{7}\,,\,\dfrac{16}{7}\,,\,\dfrac{43}{7}\right)\right\}$

## Exercice 2 (4,5 points)

**1) a)** $p(C) = \left(\dfrac{3}{6}\right)^n + \left(\dfrac{3}{6}\right)^n = \left(\dfrac{1}{2}\right)^n + \left(\dfrac{1}{2}\right)^n = \left(\dfrac{1}{2}\right)^{n-1} = \dfrac{1}{2^{n-1}}$

**b)** $p(D) = n\times\left(\dfrac{3}{6}\right)\times\left(\dfrac{3}{6}\right)^{n-1} = \dfrac{n}{2^n}$

**2) a)** $p(A) = p(\overline{C}) = 1 - p(C) = 1 - \dfrac{1}{2^{n-1}}$

**b)** $p(B) = \left(\dfrac{3}{6}\right)^n + \dfrac{n}{2^n} = \left(\dfrac{1}{2}\right)^n + \dfrac{n}{2^n} = \dfrac{n+1}{2^n}$

**c)** $A\cap B$ : « obtenir des boules de couleurs différentes » et « obtenir ou plus une boule blanche » donc $A\cap B$ : obtenir une seule boule blanche donc $A\cap B = D$ donc $p(A\cap B) = p(D)$

**3) a)** $U_{n+1} - U_n = 2^n - (n+2) - 2^{n-1} + (n+1) = 2^n - n - 2 - 2^{n-1} + n + 1$

$= 2^{n-1}(2-1) - 1$ \quad $= 2^{n-1} - 1$

Or $n \geq 2$ donc $n-1 \geq 1$ donc $2^{n-1} \geq 2^1$ donc $U_{n+1} - U_n \geq 2^1 - 1$ donc $U_{n+1} - U_n \geq 2$ donc $U_{n+1} - U_n \geq 0$ \quad $(U_n)$ est croissante

**b)** $U_2 = -1$, $U_3 = 0$, $U_4 = 3$ et comme $(U_n)$ est croissante donc $U_n$ s'annule uniquement pour $n = 3$

**4)** $p(A\cap B) = p(A)\times p(B) \iff \dfrac{n}{2^n} = \left(1-\dfrac{1}{2^{n-1}}\right)\left(\dfrac{n+1}{2^n}\right) \iff n = \left(1-\dfrac{1}{2^{n-1}}\right)(n+1)$

$\iff n = n+1 - \dfrac{n+1}{2^{n-1}}$ \quad $\iff 2^{n-1} = n+1$ \quad $\iff U_n = 0$ \quad $\iff n = 3$

## Exercice 3 (5,5 points)

**1) $(E) : 5x - 26y = 1$**

**a)** $5\times(-5) - 26\times(-1) = 1$ donc $(-5,-1)$ est une solution de $(E)$

**b)** $(E) : 5x - 26y = 1$

$5\times(-5) - 26\times(-1) = 1$ donc $5x - 26y = 5\times(-5) - 26\times(-1)$

donc $5(x+5) = 26(y+1)$ donc $5$ divise $26(y+1)$ or $5\wedge 26 = 1$

donc $5$ divise $y+1$ donc il existe $k \in \mathbb{Z}$ tel que $y+1 = 5k$

$26$ divise $5(x+5)$ or $5\wedge 26 = 1$ donc $26$ divise $x+5$ donc il existe $k' \in \mathbb{Z}$ tel que $x+5 = 26k'$ soit $x = 26k' - 5$

**Réciproquement**

On a $5(x+5) = 26(y+1)$ donc $5\times 26k' = 26\times 5k$ donc $k = k'$

donc $S_{\mathbb{Z}\times\mathbb{Z}} = \{(26k-5\,,\,5k-1)\,,\,k \in \mathbb{Z}\}$

**Autrement :**

$(x,y)$ est solution de $(E) \iff 5x-26y = 1$ et $5\times(-5)-26\times(-1) = 1$

$\iff 5(x+5) = 26(y+1)$ \quad $\iff 5x-26y = 1$ et $5$ divise $26(y+1)$ \quad $\iff 5x-26y = 1$ et il existe $k \in \mathbb{Z}$ tel que $y+1 = 5k$ car $5\wedge 26 = 1$ \quad $\iff y = -1+5k$ et $x = -5+26$ ; $k \in \mathbb{Z}$

> [Le corrigé imprime `x = −5 + 26` ; il s'agit de $x = -5 + 26k$.]

**2) a)** à $F$ on associe $5$ et le reste de la division euclidienne par $5\times 5+2$ par $26$ est $1$ ; la lettre associée à $1$ est $B$.

**b)** $BAC$ \quad est codé \quad $HCM$

**3) a)** $5n+2 \equiv m[26] \iff 21(5n+2) \equiv 21m[26] \iff n-10 \equiv 21m[26] \iff n \equiv 21m+10[26]$

**b)** On définit un procédé de décodage de la façon suivante :

- À la lettre que l'on veut décoder, on associe l'entier $m$ correspondant dans le tableau
- On calcule le reste de la division euclidienne de $21m+10$ par $26$ que l'on note $n$
- À l'entier $n$, on associe la lettre correspondante dans le tableau

**c)** $OK$ est le mot dont le code est $UA$.

## Exercice 4 (6 points)

**1)** $f(x) = \dfrac{x}{\ln x}$

**a)** $\lim\limits_{x \to 1^+} f(x) = +\infty$ \quad et \quad $\lim\limits_{x \to +\infty} f(x) = \lim\limits_{x \to +\infty} \dfrac{x}{\ln x} = \lim\limits_{x \to +\infty} \left(\dfrac{\ln x}{x}\right)^{-1} = +\infty$

**b)** $\lim\limits_{x \to +\infty} \dfrac{f(x)}{x} = \lim\limits_{x \to +\infty} \dfrac{1}{\ln x} = 0$

$C_f$ admet une branche parabolique de direction $(O,\vec{i})$ au voisinage de $(+\infty)$

**2) a)** $f'(x) = \dfrac{\ln x - x\cdot\dfrac{1}{x}}{(\ln x)^2} = \dfrac{\ln x - 1}{(\ln x)^2}$

**b)** $f'(x) = 0 \iff \ln x = 1 \iff x = e$

| $x$ | $1$ | | $e$ | | $+\infty$ |
|---|---|---|---|---|---|
| $f'(x)$ | | $-$ | $0$ | $+$ | |
| $f(x)$ | $+\infty$ | ↘ | $e$ | ↗ | $+\infty$ |

$f(e) = e$

**c)** $f$ continue et strictement croissante sur $[e,+\infty[$ $\Rightarrow$ $f$ réalise une bijection de $[e,+\infty[$ sur $\left[f(e),\,\lim\limits_{x \to +\infty} f(x)\right[ = [e,+\infty[$

**3)** > [Figure-1 : graphique dans le repère orthonormé quadrillé (gradué de $-1$ à $17$ en abscisses, $1$ à $12$ en ordonnées). La courbe $C_f$ (orange) a deux branches : décroissante de $+\infty$ quand $x \to 1^+$, puis minimum en $(e,e)$ et branche croissante. La droite $\Delta : y = x$ (noire) passe par l'origine. Deux droites auxiliaires passent par le point $(e,e)$ : une droite à forte pente (violette) et une droite à faible pente (magenta), illustrant l'encadrement de $f'$ par $\dfrac{1}{4}$.]

**4)** $\begin{cases}U_0 = 3\\U_{n+1} = f(U_n)\end{cases}$

**a)** pour $n = 0$, $U_0 = 3 \geq e$

soit $n \in \mathbb{N}$, supposons que $U_n \geq e$ montrons que $U_{n+1} \geq e$

On a $U_n \geq e$ et $f$ strictement croissante sur $[e,+\infty[$ donc $f(U_n) \geq f(e)$ donc $U_{n+1} \geq f(e)$

**Conclusion** pour tout $n \in \mathbb{N}$, $U_n \geq e$

**b)** $U_{n+1} - U_n = f(U_n) - U_n = \dfrac{U_n(1-\ln(U_n))}{\ln U_n} \leq 0$ car $U_n \geq e$ donc $U_{n+1} \leq U_n$ pour tout $n$

donc $(U_n)$ est décroissante

**c)** $(U_n)$ est décroissante et minorée par $e$ donc $(U_n)$ est convergente, soit $l$ sa limite.

$U_{n+1} = f(U_n)$ \quad $U_n$ est convergente vers $l$ or $U_n \geq e$ donc $l \geq e$ donc $f$ est continue en $l$ donc $f(l) = l$ donc $\ln(l) = 1$ donc $l = e$

**5) a)** $\dfrac{1}{4} - \dfrac{1}{4}\left(1-\dfrac{2}{\ln x}\right)^2 = \dfrac{\ln x - 1}{\ln^2 x} = f'(x)$

**b)** $f'(x) - \dfrac{1}{4} = -\dfrac{1}{4}\left(1-\dfrac{2}{\ln x}\right)^2 \leq 0$ donc $0 \leq f'(x) \leq \dfrac{1}{4}$

**6) a)** $f$ est dérivable sur $[e,+\infty[$ et $\left|f'(x)\right| \leq \dfrac{1}{4}$ pour tout $x \in [e,+\infty[$

**I.A.F** $U_n \in [e,+\infty[$ , $e \in [e,+\infty[$ donc $\left|f(U_n)-f(e)\right| \leq \dfrac{1}{4}\left|U_n - e\right|$

donc $\left|U_{n+1} - e\right| \leq \dfrac{1}{4}\left|U_n - e\right|$

**b)** pour $n = 0$, $\left|U_0 - e\right| \leq \dfrac{1}{4^0}$

soit $n \in \mathbb{N}$, supposons que $\left|U_n - e\right| \leq \dfrac{1}{4^n}$ montrons que $\left|U_{n+1} - e\right| \leq \dfrac{1}{4^{n+1}}$

On a $\left|U_{n+1} - e\right| \leq \dfrac{1}{4}\left|U_n - e\right|$

$\leq \dfrac{1}{4}\times\dfrac{1}{4^n}$

$\leq \dfrac{1}{4^{n+1}}$

**Conclusion :** pour tout $n \in \mathbb{N}$, $\left|U_n - e\right| \leq \dfrac{1}{4^n}$

**c)** On a $\left|U_n - e\right| \leq \dfrac{1}{4^n}$ et $\lim\limits_{x \to \infty} \dfrac{1}{4^n} = 0$ donc $\lim\limits_{x \to \infty} U_n - e = 0$ donc $\lim\limits_{x \to \infty} U_n = e$
