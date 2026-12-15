# Bac Tunisien — Sciences de l'informatique 🇹🇳

Corpus de **146 sujets d'examen transcrits** du Baccalauréat tunisien (section Sciences de
l'informatique), sessions principales et contrôle, **2008–2026**. Transcriptions Markdown fidèles
aux sujets originaux, prêtes à être utilisées comme sources pour une IA (Gemini, NotebookLM…)
afin de générer des exercices, réviser, ou poser des questions.

## Contenu

| Matière | Sujets | Période | Points totaux |
|---|---|---|---|
| mathematiques | 38 | 2008–2026 | variable par épreuve |
| algorithme | 36 | 2009–2026 | 20 pts |
| physique | 36 | 2009–2026 | 20 pts |
| bd (Bases de données / STI) | 36 | 2009–2026 | 20 pts |

Chaque fichier = **un sujet complet** (énoncés intégraux, annexes décrites, sans les pages
administratives). Les corrigés ne sont pas inclus — sujets uniquement.

## Structure

```
sujets/<matiere>/<annee>_<session>.md     ← un sujet par fichier
index/<matiere>_index.md                  ← tableau récapitulatif par matière
FORMAT.md                                 ← conventions de transcription
TUTORIALS/NOTEBOOKLM.md                   ← tutoriel : réviser avec ce corpus dans NotebookLM
```

## Utiliser ce corpus avec une IA

1. **NotebookLM** (recommandé pour réviser) — voir `TUTORIALS/NOTEBOOKLM.md`.
2. **Gemini / AI Studio** — joignez directement 1–3 fichiers `.md` (un sujet ≈ 5–20 Ko).
3. **Gemini CLI / API** — clonez le dépôt et lisez les fichiers localement.

Exemples de prompts qui fonctionnent bien (voir le tutoriel pour une liste complète) :

- *« Voici le sujet de Bases de données 2024. Génère un sujet similaire (même structure, mêmes
  points) sur le thème de la gestion d'une bibliothèque. »*
- *« À partir de ces sujets d'algorithmique, crée un QCM de 10 questions sur la récursivité
  avec corrigé. »*
- *« Quels thèmes de physique reviennent le plus souvent au contrôle par rapport à la
  principale ? »*

## Sources

Sujets officiels du Ministère de l'Éducation (Tunisie), collectés via bacweb.tn (API publique)
et reviserbac.tn. Documents officiels d'examen, retranscrits à des fins pédagogiques.
