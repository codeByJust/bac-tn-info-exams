<p align="center">
  <img src="docs/banner.svg" alt="Bac Tunisien — Sciences de l'informatique" width="100%" />
</p>

<h1 align="center">Bac Tunisien — Sciences de l'informatique 🇹🇳</h1>

<p align="center"><strong>146 sujets d'examen transcrits en Markdown, accompagnés de 34 corrigés officiels — prêts à servir de source à une IA.</strong></p>

<p align="center">
  <a href="#contenu"><img src="https://img.shields.io/badge/sujets-146-0891b2" alt="Sujets" /></a>
  <a href="#corrigés-disponibles"><img src="https://img.shields.io/badge/corrig%C3%A9s-34-22d3ee" alt="Corrigés" /></a>
  <img src="https://img.shields.io/badge/mati%C3%A8res-4-0891b2" alt="Matières" />
  <img src="https://img.shields.io/badge/ann%C3%A9es-2008%E2%80%932026-0e7490" alt="Années" />
  <img src="https://img.shields.io/badge/Markdown-000000?logo=markdown&amp;logoColor=white" alt="Markdown" />
</p>

<p align="center">🌐 <b>Langues / اللغات</b> : <a href="#contenu">Français</a> · <a href="#-النسخة-العربية--الشرح-والدليل">العربية (الشرح والدليل)</a></p>

Corpus de **146 sujets d'examen transcrits** du Baccalauréat tunisien (section Sciences de
l'informatique), sessions principale et contrôle, **2008–2026**. Transcriptions Markdown fidèles
aux sujets originaux, **34 corrigés officiels**, prêtes à être utilisées comme sources pour une IA
(Gemini, NotebookLM, ChatGPT…) afin de générer des exercices, réviser ou poser des questions.

## Contenu

| Matière | Sujets | Corrigés | Période | Points totaux | Index |
|---|---|---|---|---|---|
| **Mathématiques** | 38 | 29 | 2008–2026 | Variable par épreuve | [mathematiques_index.md](index/mathematiques_index.md) |
| **Algorithmique** | 36 | — | 2009–2026 | 20 pts | [algorithme_index.md](index/algorithme_index.md) |
| **Physique** | 36 | 5 | 2009–2026 | 20 pts | [physique_index.md](index/physique_index.md) |
| **Bases de données (BD / STI)** | 36 | — | 2009–2026 | 20 pts | [bd_index.md](index/bd_index.md) |

Chaque fichier = **un sujet complet** (énoncés intégraux, annexes décrites, sans les pages
administratives). Quand un corrigé existe, il suit l'énoncé dans le même fichier, sous le titre
`# CORRIGÉ OFFICIEL`.

### Corrigés disponibles

- **Mathématiques (29)** — sessions principale et contrôle de 2008 à 2019, de 2021 et de 2022, et
  contrôle 2025.
- **Physique (5)** — principale 2019 ; principale et contrôle 2021 et 2022.

La collection s'enrichit régulièrement.

## Structure du dépôt

```text
sujets/<matiere>/<annee>_<session>.md     ← un sujet par fichier (avec son corrigé quand il existe)
index/<matiere>_index.md                  ← tableau récapitulatif par matière
FORMAT.md                                 ← conventions de transcription
TUTORIALS/NOTEBOOKLM.md                   ← tutoriel : réviser avec ce corpus dans NotebookLM
```

- Conventions de transcription : [FORMAT.md](FORMAT.md)
- Guide détaillé NotebookLM : [TUTORIALS/NOTEBOOKLM.md](TUTORIALS/NOTEBOOKLM.md)

## Utiliser ce corpus avec une IA

1. **NotebookLM** *(recommandé pour réviser)* — importez les sujets d'une matière et interrogez votre propre base de révision. Voir [TUTORIALS/NOTEBOOKLM.md](TUTORIALS/NOTEBOOKLM.md).
2. **Gemini / ChatGPT / AI Studio** — joignez directement 1 à 3 fichiers `.md` (un sujet ≈ 5–20 Ko).
3. **Gemini CLI / API** — clonez le dépôt et lisez les fichiers localement :
   ```bash
   git clone https://github.com/codeByJust/bac-tn-info-exams.git
   ```

### Exemples de prompts

- *« Voici le sujet de Bases de données 2024. Génère un sujet similaire (même structure, mêmes points) sur le thème de la gestion d'une bibliothèque. »*
- *« À partir de ces sujets d'algorithmique, crée un QCM de 10 questions sur la récursivité avec corrigé. »*
- *« Quels thèmes de physique reviennent le plus souvent au contrôle par rapport à la principale ? »*
- *« Voici un sujet de mathématiques et son corrigé officiel. Rédige ta solution de l'exercice 2, puis compare-la au corrigé et signale mes erreurs. »*

---

## 🇹🇳 النسخة العربية — الشرح والدليل

### ما هو هذا المشروع؟

هذا المستودع هو **مكتبة رقمية شاملة** تضم **146 موضوع امتحان رسمي** للبكالوريا التونسية (**شعبة علوم الإعلامية**)، للدورتين **الرئيسية والمراقبة** من سنة **2008 إلى 2026**، ومعها **34 إصلاحًا رسميًا**.

تم تحويل جميع المواضيع بدقة إلى صيغة **Markdown (`.md`)** لتكون جاهزة للاستخدام المباشر مع أدوات الذكاء الاصطناعي (مثل **NotebookLM** و **Gemini** و **ChatGPT**) للمراجعة، توليد تمارين مشابهة، أو فهم الدروس.

> **ملاحظة:** تحتوي الملفات على **نصّ المواضيع الكامل**، مع وصف الجداول والملاحق. عندما يتوفر إصلاح رسمي (الرياضيات والفيزياء)، يأتي بعد نصّ الموضوع في نفس الملف تحت العنوان `# CORRIGÉ OFFICIEL`.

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

Sujets et corrigés officiels du Ministère de l'Éducation (Tunisie), collectés via bacweb.tn (API
publique) et reviserbac.tn. Documents officiels d'examen, retranscrits à des fins pédagogiques.
