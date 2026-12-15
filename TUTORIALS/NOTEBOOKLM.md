# Réviser avec ce corpus dans NotebookLM

NotebookLM (https://notebooklm.google.com) est l'outil idéal pour ce dépôt : il indexe les
fichiers, répond **uniquement à partir des sources** et cite les sujets concernés.

## 1. Préparer les sources

1. Téléchargez le dépôt : bouton **Code → Download ZIP**.
2. Décompressez le ZIP sur votre ordinateur.
3. Ouvrez [notebooklm.google.com](https://notebooklm.google.com) → **Créer un carnet**.
4. **Ajouter des sources → Importer des fichiers** (ou glisser-déposer) :
   - pour réviser **une matière** : glissez tout le dossier `sujets/<matiere>/`
     (ex. les 36 fichiers de `sujets/bd/`) ;
   - pour réviser **plusieurs années** : ne glissez que les fichiers concernés
     (ex. `bd/2020_principale.md` … `bd/2026_principale.md`).

> 💡 NotebookLM accepte jusqu'à 50 sources par carnet (gratuit). Un sujet ≈ 5–20 Ko, donc
> 36 sujets d'une matière passent sans problème. Un carnet par matière fonctionne le mieux.

## 2. Ce que vous pouvez demander

### Réviser par thème
```
D'après les sujets de Bases de données, quels sont les 5 thèmes les plus fréquents ?
Pour chaque thème, cite les années et sessions concernées.
```

### Générer des exercices
```
Voici le sujet de BD 2024 (session principale). Génère un sujet similaire — même structure,
même barème (2 + 5 + 13 points) — mais sur la gestion d'une médiathèque.
```

### QCM d'entraînement
```
À partir des sujets d'algorithmique, crée un QCM de 10 questions sur la récursivité
(4 choix, une bonne réponse), avec le corrigé et la justification à la fin.
```

### S'entraîner à l'examen
```
Prends le sujet de physique 2023 principale. Pose-moi les questions une par une,
corrige mes réponses, puis donne-moi une note sur 20 à la fin.
```

### Comparer les sessions
```
Quelles différences entre le sujet de mathématiques 2020 principale et 2020 contrôle ?
Lesquels des thèmes du sujet de contrôle sont réapparus en principale ?
```

## 3. Astuces

- **Une matière = un carnet** : les réponses restent ciblées et les citations claires.
- NotebookLM cite ses sources (ex. `2024_principale.md`) — cliquez pour vérifier dans le sujet.
- Utilisez **NotesMagées/Audio Overview** (« Vue d'ensemble audio ») pour transformer une matière
  en podcast de révision.
- Les sujets d'arabe/philosophie sont en arabe : NotebookLM gère, mais posez vos questions
  dans la même langue pour de meilleurs résultats.
- Pour un ** bac blanc ** : « Transforme le sujet de physique 2022 contrôle en examen chronométré
  de 2h : donne-moi les questions sans les réponses, attends ma réponse avant de continuer. »

## 4. Sans NotebookLM

- **Gemini / AI Studio** : joignez directement 1 à 3 fichiers `.md` à la conversation —
  chaque sujet tient dans une pièce jointe.
- **Gemini CLI** : `git clone` puis lisez les fichiers — le dépôt fait moins de 2 Mo.
