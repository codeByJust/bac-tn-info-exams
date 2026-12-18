<p align="center">
  <img src="docs/banner.svg" alt="Tunisian Bac — Sciences de l'informatique" width="100%" />
</p>

<h1 align="center">Tunisian Bac — Sciences de l'informatique 🇹🇳</h1>

<p align="center"><strong>146 exam papers transcribed to Markdown, with 34 official answer keys — ready to use as a source for an AI.</strong></p>

<p align="center">
  <a href="#contents"><img src="https://img.shields.io/badge/exam%20papers-146-0891b2" alt="Exam papers" /></a>
  <a href="#available-answer-keys"><img src="https://img.shields.io/badge/answer%20keys-34-22d3ee" alt="Answer keys" /></a>
  <img src="https://img.shields.io/badge/subjects-4-0891b2" alt="Subjects" />
  <img src="https://img.shields.io/badge/years-2008%E2%80%932026-0e7490" alt="Years" />
  <img src="https://img.shields.io/badge/Markdown-000000?logo=markdown&amp;logoColor=white" alt="Markdown" />
</p>

<p align="center">🌐 <b>Languages / اللغات</b> : <a href="#contents">English</a> · <a href="#-النسخة-العربية--الشرح-والدليل">العربية (الشرح والدليل)</a></p>

A corpus of **146 transcribed exam papers** from the Tunisian Baccalaureate (*Sciences de
l'informatique* section), main session and resit session (*contrôle*), **2008–2026**. Faithful
Markdown transcriptions of the original papers, with **34 official answer keys**, ready to be used
as sources for an AI (Gemini, NotebookLM, ChatGPT…) to generate exercises, revise or answer
questions.

The papers themselves are in French, the language of the exam. Everything else in this repository is
in English, with an [Arabic guide](#-النسخة-العربية--الشرح-والدليل) as well.

## Contents

| Subject | Exam papers | Answer keys | Years | Total points | Index |
|---|---|---|---|---|---|
| **Mathematics** | 38 | 29 | 2008–2026 | Varies by paper | [mathematiques_index.md](index/mathematiques_index.md) |
| **Algorithmics** | 36 | — | 2009–2026 | 20 pts | [algorithme_index.md](index/algorithme_index.md) |
| **Physics** | 36 | 5 | 2009–2026 | 20 pts | [physique_index.md](index/physique_index.md) |
| **Databases (BD / STI)** | 36 | — | 2009–2026 | 20 pts | [bd_index.md](index/bd_index.md) |

Each file is **one complete exam paper**: the full statements, annexes described, without the
administrative pages. When an answer key exists, it follows the paper in the same file, under the
heading `# CORRIGÉ OFFICIEL`.

### Available answer keys

- **Mathematics (29)** — main and resit sessions from 2008 to 2019, from 2021 and from 2022, and the
  2025 resit session.
- **Physics (5)** — 2019 main session; main and resit sessions of 2021 and 2022.

The collection keeps growing.

## Repository layout

```text
sujets/<subject>/<year>_<session>.md     one exam paper per file (with its answer key when one exists)
index/<subject>_index.md                  summary table per subject
FORMAT.md                                 transcription conventions
TUTORIALS/NOTEBOOKLM.md                   tutorial: revise with this corpus in NotebookLM
```

The folder is called `sujets/` (French for "papers"), and a session is `principale` (main) or
`controle` (resit).

- Transcription conventions: [FORMAT.md](FORMAT.md)
- Detailed NotebookLM guide: [TUTORIALS/NOTEBOOKLM.md](TUTORIALS/NOTEBOOKLM.md)

## Using this corpus with an AI

1. **NotebookLM** *(recommended for revising)* — import the papers of one subject and question your
   own revision base. See [TUTORIALS/NOTEBOOKLM.md](TUTORIALS/NOTEBOOKLM.md).
2. **Gemini / ChatGPT / AI Studio** — attach 1 to 3 `.md` files directly (one paper ≈ 5–20 KB).
3. **Gemini CLI / API** — clone the repository and read the files locally:
   ```bash
   git clone https://github.com/codeByJust/bac-tn-info-exams.git
   ```

### Example prompts

- *"Here is the 2024 Databases paper. Generate a similar paper (same structure, same points) about
  managing a library."*
- *"From these Algorithmics papers, create a 10-question multiple-choice quiz on recursion, with the
  answers."*
- *"Which physics topics come up most often in the resit session compared with the main session?"*
- *"Here is a Mathematics paper and its official answer key. Write your own solution to Exercise 2,
  then compare it with the answer key and point out my mistakes."*

---

## 🇹🇳 النسخة العربية — الشرح والدليل

### ما هو هذا المشروع؟

هذا المستودع هو **مكتبة رقمية شاملة** تضم **146 موضوع امتحان رسمي** للبكالوريا التونسية (**شعبة علوم الإعلامية**)، للدورتين **الرئيسية والمراقبة** من سنة **2008 إلى 2026**، ومعها **34 إصلاحًا رسميًا**.

تم تحويل جميع المواضيع بدقة إلى صيغة **Markdown (`.md`)** لتكون جاهزة للاستخدام المباشر مع أدوات الذكاء الاصطناعي (مثل **NotebookLM** و **Gemini** و **ChatGPT**) للمراجعة، توليد تمارين مشابهة، أو فهم الدروس.

> **ملاحظة:** تحتوي الملفات على **نصّ المواضيع الكامل** باللغة الفرنسية، مع وصف الجداول والملاحق. عندما يتوفر إصلاح رسمي (الرياضيات والفيزياء)، يأتي بعد نصّ الموضوع في نفس الملف تحت العنوان `# CORRIGÉ OFFICIEL`.

### محتوى المكتبة

| المادة | عدد المواضيع | الإصلاحات | الفترة الزمنية | المجموع | الفهرس |
|---|---|---|---|---|---|
| **الرياضيات (Mathématiques)** | 38 | 29 | 2008–2026 | متغيّر حسب الدورة | [mathematiques_index.md](index/mathematiques_index.md) |
| **الخوارزميات (Algorithme)** | 36 | — | 2009–2026 | 20 نقطة | [algorithme_index.md](index/algorithme_index.md) |
| **الفيزياء (Physique)** | 36 | 5 | 2009–2026 | 20 نقطة | [physique_index.md](index/physique_index.md) |
| **قواعد البيانات (BD / STI)** | 36 | — | 2009–2026 | 20 نقطة | [bd_index.md](index/bd_index.md) |

### دليل الاستخدام خطوة بخطوة مع الذكاء الاصطناعي

#### 1. باستخدام NotebookLM (الطريقة الموصى بها للمراجعة)
1. افتح [notebooklm.google.com](https://notebooklm.google.com) وأنشئ دفترًا جديدًا (Notebook) لكل مادة (مثلًا: *مراجعة الخوارزميات*).
2. حمّل ملفات `.md` الخاصة بالمادة من مجلد `sujets/<matiere>/` (يمكنك رفع عدة سنوات معًا).
3. اطرح أسئلة مباشرة على مصادرك، أو اطلب تلخيص المحاور المتكررة، أو إنشاء اختبارات تجريبية.

#### 2. باستخدام Gemini أو ChatGPT
1. اختر 1 إلى 3 ملفات `.md` من المادة التي تريد مراجعتها (حجم الملف صغير جدًا: 5–20 كيلوبايت).
2. أرفق الملفات في المحادثة مباشرة أو انسخ محتواها.
3. استخدم أحد الأوامر الجاهزة أدناه.

### أمثلة أوامر (Prompts) جاهزة بالعربية

- **توليد امتحان مشابه:**
  > *« إليك موضوع قواعد البيانات لسنة 2024. أنشئ موضوعًا مشابهًا له (بنفس البنية وتوزيع النقاط) حول موضوع إدارة مكتبة. »*
- **إنشاء اختبار سريع (QCM):**
  > *« انطلاقًا من مواضيع الخوارزميات المرفقة، أنشئ اختبارًا من 10 أسئلة (اختيار من متعدد) حول التعودية (Récursivité) مع الإصلاح. »*
- **تحليل المواضيع المتكررة:**
  > *« ما هي المحاور والدروس التي تتكرر كثيرًا في مادة الفيزياء في دورة المراقبة مقارنةً بالدورة الرئيسية؟ »*
- **شرح وحل تمرين خطوة بخطوة:**
  > *« اشرح لي التمرين الثاني من موضوع الرياضيات المرفق خطوة بخطوة، وقدّم لي نصائح لتجنب الأخطاء الشائعة. »*

---

## Sources

Official exam papers and answer keys from the Tunisian Ministry of Education, collected via
bacweb.tn (public API) and reviserbac.tn. Official exam documents, transcribed for educational
purposes.
