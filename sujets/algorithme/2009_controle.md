---
subject: Algorithmique et programmation
section: Sciences de l'informatique
year: 2009
session: Controle
coefficient: 2.25
duree: 3h
pages: 2
---

# Exercice 1 : (4 points)

Soient T un vecteur de n entiers, m un autre entier et f une fonction définie de la façon suivante :

```
1  f(m, n, T) = VRAI si (T[n] = m)
2             = f(m, n-1, T) sinon    pour tout n ≠ 0
3  f(m, 0, T) = FAUX
```

**Questions :**

1. Donner la trace d'exécution de la fonction f pour les cas suivants :

[Figure-1 : Tableau T de 4 entiers, indices 1 à 4 : 5, 7, 6, 3 ; avec m = 6 et n = 4.]

   - T : 5, 7, 6, 3 ; m = 6 et n = 4

[Figure-2 : Tableau T de 4 entiers, indices 1 à 4 : 5, 7, 6, 3 ; avec m = 1 et n = 4.]

   - T : 5, 7, 6, 3 ; m = 1 et n = 4

2. En déduire le rôle de la fonction f.
3. Ecrire un algorithme récursif de la fonction f.
4. Donner sous forme d'un algorithme la version itérative de la fonction f.

# Exercice 2 : (4 points)

On veut réaliser une pièce métallique ayant la forme de la figure ci-contre, composée d'un rectangle et de deux triangles équilatéraux (x et y sont exprimés en mètres).

[Figure-3 : Figure géométrique : un rectangle de longueur y flanqué de deux triangles équilatéraux de côté x (un à gauche, un à droite), formant une pièce métallique symétrique.]

En déterminant le périmètre P de la pièce en fonction de x et y et en choisissant P = 2m, nous aurons y = 1 - 2*x ce qui donne 0 < x < ½.

On peut conclure donc que l'aire S de la pièce est égale à S = ((√3 - 4) / 2)*x² + x.

**Question :**

On se propose de calculer une valeur approchée de x pour laquelle S est maximal.
Analyser et déduire l'algorithme d'un module qui permet de déterminer une valeur approchée de x à 10⁻² prés.

# Problème : (12 points)

Le but du problème est de déterminer une valeur approchée de l'intégrale I = ∫(de 1 à 2) e^(-x²) dx

On se propose d'utiliser deux méthodes et d'en dégager la différence entre les deux valeurs approchées trouvées.

On choisit dans les deux cas, un entier n tel que 100 < n < 1000. n sera le nombre de subdivisions qu'on va utiliser dans les deux méthodes.

**1) Méthode des trapèzes.**

On utilise la méthode des trapèzes pour déterminer une première valeur approchée I₁ de I.

**2) Méthode d'une subdivision aléatoire.**

On remplit un tableau V par n-1 réels distincts générés au hasard de l'intervalle [1, 2]. On utilisera la fonction prédéfinie RANDOM qui génère au hasard un réel entre 0 et 1 au sens strict. Ensuite, on trie le tableau V par ordre croissant en utilisant le tri par insertion. On aura formé ainsi une suite (xᵢ)₀ ≤ i ≤ n où x₀ = 1, xᵢ = V[i] et xₙ = 2.

On définit les sommes S₁ et S₂ par :

```
1  S₁ = Σ (i=0 à n-1) (x(i+1) − x(i)).f(x(i))  ;  S₂ = Σ (i=0 à n-1) (x(i+1) − x(i)).f(x(i+1))  avec f(x) = e^(−x²)
```

Une valeur approchée de I = ∫(de 1 à 2) e^(-x²) dx est :

```
1  I₂ = (S₁ + S₂) / 2
```

On se propose d'écrire un programme qui calcule ∫(de 1 à 2) e^(-x²) dx par les deux méthodes et affiche les deux valeurs approchées ainsi que la valeur absolue de leur différence.

**Questions :**

1. Analyser le problème en le décomposant en modules et déduire l'algorithme du programme principal qui permet de réaliser le traitement décrit précédemment.
2. Analyser chacun des modules envisagés précédemment et en déduire les algorithmes correspondants.
