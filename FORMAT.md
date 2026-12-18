# Transcription format

Every file `sujets/<subject>/<year>_<session>.md` follows the same conventions. Knowing them helps
an AI (and humans) get the most out of the corpus.

The papers are written in French, so the quoted patterns and the example below keep the French
wording used in the files.

## Front matter (YAML header)

```yaml
---
subject: Bases de données
section: Sciences de l'informatique
year: 2024
session: Contrôle        # or Principale
coefficient: 1.8         # when it is printed on the paper
duree: 3h
pages: 14
---
```

## Body structure

- `# Exercice N°k (x points)` — one heading per exercise, with its mark allocation in parentheses.
- `## 1ère Partie : ...` / `### I. ...` — sub-sections (parts, questions I/II/A/B).
- Every question keeps its original number and exact wording (verbatim, printing mistakes included).
- **Multiple choice / True-False**: options as a bulleted list with a `☐` box.
- **Tables**: GFM tables (standard Markdown).
- **Maths formulas**: LaTeX between `$...$` (e.g. `$\int_0^1 f(x)\,dx$`).
- **Annexes**: `# Annexe de l'exercice N — page NN` followed by
  `> [Figure-1 : detailed description of the figure]` blocks (figures and screenshots are described,
  not reproduced).
- **Code (HTML/CSS/JS/PHP/Python)**: code blocks, prefixed with the line numbers of the original
  paper.
- Important exam instructions are kept as `> **Important :**` (a blockquote).

## Answer keys

When the official answer key of a paper is available, it follows the statement in the same file
under `# CORRIGÉ OFFICIEL`, keeping the exercise numbering of the paper.

## What was removed

Administrative pages (the "République Tunisienne" header, the candidate boxes), source-site
footers, mirror-site ads. 100 % of the exam content is kept.

## Minimal example

```markdown
---
subject: Algorithmique et programmation
year: 2019
session: Principale
---

# Exercice 1 : (3 points)

**1)** Qu'affiche l'instruction suivante ?
```
