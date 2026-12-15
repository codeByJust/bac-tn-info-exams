# Format des transcriptions

Chaque fichier `sujets/<matiere>/<annee>_<session>.md` suit les mêmes conventions. Les connaître
aide l'IA (et les humains) à exploiter le corpus.

## Frontmatter (en-tête YAML)

```yaml
---
subject: Bases de données
section: Sciences de l'informatique
year: 2024
session: Contrôle        # ou Principale
coefficient: 1.8         # quand il figure sur le sujet
duree: 3h
pages: 14
---
```

## Structure du corps

- `# Exercice N°k (x points)` — un heading par exercice, avec le barème entre parenthèses.
- `## 1ère Partie : ...` / `### I. ...` — sous-sections (Parties, questions I/II/A/B).
- Chaque question garde son numéro d'origine et sa formulation exacte (verbatim, y compris les
  coquilles d'impression).
- **QCM / Vrai-Faux** : options en liste à puces avec case `☐`.
- **Tableaux** : tables GFM (markdown standard).
- **Formules maths** : LaTeX entre `$...$` (ex. `$\int_0^1 f(x)\,dx$`).
- **Annexes** : `# Annexe de l'exercice N — page NN` suivi de blocs
  `> [Figure-1 : description détaillée de la figure]` (les figures/aperçus d'écran sont décrits,
  pas reproduits).
- **Code (HTML/CSS/JS/PHP/Python)** : blocs de code avec les numéros de ligne du sujet original
  en préfixe.
- Les conses d'examen importantes sont conservées en `> **Important :**` (citation).

## Ce qui a été retiré

Pages administratives (en-tête République Tunisienne, cases candidat), pieds de page des sources,
publicités des sites miroirs. 100 % du contenu d'examen est conservé.

## Exemple minimal

```markdown
---
subject: Algorithmique et programmation
year: 2019
session: Principale
---

# Exercice 1 : (3 points)

**1)** Qu'affiche l'instruction suivante ?
```
