# Revising with this corpus in NotebookLM

NotebookLM (<https://notebooklm.google.com>) is the ideal tool for this repository: it indexes the
files, answers **only from the sources**, and quotes the papers it used.

## 1. Prepare the sources

1. Download the repository with the **Code → Download ZIP** button.
2. Unzip it on your computer.
3. Open [notebooklm.google.com](https://notebooklm.google.com) and create a new notebook.
4. **Add sources → Upload files** (or drag and drop):
   - to revise **one subject**: drop the whole `sujets/<subject>/` folder (for example the 36 files
     of `sujets/bd/`);
   - to revise **several years**: drop only the files you need (for example `bd/2020_principale.md`
     to `bd/2026_principale.md`).

> 💡 The free plan accepts up to 50 sources per notebook. One paper ≈ 5–20 KB, so the 36 papers of
> a subject fit without a problem. One notebook per subject works best.

## 2. What you can ask for

The papers are in French. You can ask in English, French or Arabic; asking in French gives the most
exact quotations.

### Revise by theme

```
From the Databases papers, what are the 5 most frequent themes?
For each theme, quote the years and sessions where it appears.
```

### Generate exercises

```
Here is the 2024 Databases paper (main session). Generate a similar paper: same structure,
same mark allocation (2 + 5 + 13 points), but about running a media library.
```

### Practice quiz

```
From the Algorithmics papers, create a 10-question multiple-choice quiz on recursion
(4 choices, one correct answer), with the answers and an explanation at the end.
```

### Mock exam

```
Take the 2023 Physics paper (main session). Ask me the questions one by one,
mark my answers, then give me a grade out of 20 at the end.
```

### Compare the sessions

```
What are the differences between the 2020 Mathematics paper of the main session and the one of
the resit session? Which themes of the resit paper came back in the main session?
```

### Work from an answer key

```
Here is a Mathematics paper and its official answer key. Write your own solution to Exercise 2,
then compare it with the answer key and point out my mistakes.
```

## 3. Tips

- **One subject = one notebook**: the answers stay focused and the citations clear.
- NotebookLM cites its sources (for example `2024_principale.md`): click to check in the paper.
- Use **Audio Overview** to turn a subject into a revision podcast.
- For a **timed mock exam**: "Turn the 2022 Physics resit paper into a 2-hour timed exam: give me
  the questions without the answers, and wait for my answer before continuing."

## 4. Without NotebookLM

- **Gemini / AI Studio**: attach 1 to 3 `.md` files directly to the conversation. Each paper fits
  in one attachment.
- **Gemini CLI**: `git clone` the repository, then read the files. It is under 2 MB.
