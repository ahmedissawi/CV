# CV — Ahmed Issawi (LaTeX)

دليل سريع للتعامل مع السيرة الذاتية: التعديل والبناء وحل المشاكل.

---

## هيكلية المجلد

```
~/Developer/Resource/CV/
├── .vscode/
│   └── settings.json            إعدادات البناء (XeLaTeX)
├── Ahmed_Issawi_CV.tex          نسخة عامة
├── Ahmed_Issawi_CV_Remote.tex   نسخة Remote / Freelance
├── preamble.tex                 الشكل + الأوامر + القيم الافتراضية لكل نسخة
├── sections/
│   ├── header.tex               الاسم، المسمى، التواصل، الصورة (مشترك)
│   ├── summary/
│   │   ├── general.tex
│   │   └── remote.tex
│   ├── skills/
│   │   ├── general.tex
│   │   └── remote.tex
│   ├── experience.tex           مشترك
│   ├── projects.tex             مشترك
│   ├── education.tex            مشترك
│   ├── languages.tex            مشترك
│   └── links.tex                مشترك
├── assets/
│   └── profile.png              الصورة الشخصية (اختيارية)
├── README.md
└── .gitignore
```

كل نسخة بيطلعلها PDF بنفس اسمها: `Ahmed_Issawi_CV.pdf`، `Ahmed_Issawi_CV_Remote.pdf`.

- **لا تحط** `\documentclass` أو `\begin{document}` جوا ملفات الأقسام.


---

## المتطلبات

- **MacTeX** — لازم `which xelatex latexmk` يرجع مسار تحت `/Library/TeX/texbin`
- **VS Code** + إضافة **LaTeX Workshop** (James Yu)
- أمر `code` مفعّل بالتيرمنال

---

## فتح المشروع والبناء

```bash
code ~/Developer/Resource/CV
```

| الاختصار | الوظيفة |
|---|---|
| `Cmd+S` | حفظ + بناء الـ PDF تلقائيًا |
| `Cmd+Option+V` | فتح الـ PDF بتبويب جنب الكود |
| `Cmd+Option+B` | بناء يدوي |
| `Cmd+Click` على الـ PDF | ينقلك للسطر المقابل بالكود (SyncTeX) |

**بناء كل النسخ مرة وحدة:** من شريط TeX على اليسار ← Build LaTeX project ← **Build ALL CV versions**.
لازم تعملها بعد أي تعديل بملف مشترك (experience، projects، header…)، لأن `Cmd+S` على ملف مشترك بيبني النسخة العامة بس.

**البناء من التيرمنال (بدون VS Code):**

```bash
cd ~/Developer/Resource/CV
latexmk -xelatex Ahmed_Issawi_CV*.tex  # بناء كل النسخ
latexmk -c                             # مسح الملفات المؤقتة
```

> ⚠️ لازم XeLaTeX دائمًا، مش pdfLaTeX — بسبب الخطوط والنص العربي.

---

## النسخ المتعددة (CV لكل نوع وظيفة)

كل نسخة = ملف رئيسي صغير بيختار: المسمى، سطر التوفر، الملخص، المهارات، وترتيب الأقسام.
المحتوى المشترك (الخبرات، المشاريع…) نسخة وحدة — أي تصحيح فيه بيوصل لكل النسخ.

### إعدادات كل نسخة (قبل `\begin{document}`)

```latex
\showphotofalse                                          % أو \showphototrue
\renewcommand{\cvtitle}{iOS Engineer \textbar{} ...}       % السطر تحت الاسم
\renewcommand{\cvavailability}{Available for remote work} % سطر ملون — احذفه لإخفائه
```

### إضافة نسخة جديدة (مثلًا FinTech)

1. انسخ `Ahmed_Issawi_CV_Remote.tex` باسم `Ahmed_Issawi_CV_FinTech.tex`.
2. اعمل `sections/summary/fintech.tex` (وإذا بدك `sections/skills/fintech.tex`) وأوله:
   ```latex
   % !TEX root = ../../Ahmed_Issawi_CV_FinTech.tex
   ```
3. بالملف الجديد غيّر `\input{sections/summary/remote}` لـ `\input{sections/summary/fintech}`، وعدّل المسمى والترتيب.

### نقطة بتختلف بين النسخ بس

بالملف الرئيسي للنسخة: `\newif\iffintech \fintechtrue`، وبالقسم المشترك:

```latex
\iffintech
  \item نقطة بتظهر بنسخة FinTech بس
\fi
```

> ⚠️ أي `\newif` بتستخدمه بقسم مشترك لازم يتعرّف بـ `preamble.tex` (مش بنسخة وحدة)، وإلا النسخ التانية بتعطي خطأ. استخدمها بقلّة — إذا الفرق كبير اعمل ملف منفصل.

## التعديلات الشائعة

### ترتيب الأقسام أو إخفاء قسم

بالملف الرئيسي للنسخة — بدّل مكان سطور `\input`، أو حط `%` قبل السطر لإخفاء القسم:

```latex
\input{sections/projects}
\input{sections/experience}
% \input{sections/links}      ← مخفي
```

### الصورة الشخصية

1. حط الصورة بـ `assets/profile.png` (مربعة أفضل).
2. بالملف الرئيسي للنسخة غيّر `\showphotofalse` لـ `\showphototrue`.

إذا الخيار مفعّل والصورة مش موجودة، بيرجع للهيدر بدون صورة بدون أخطاء.

### إضافة قسم جديد

1. اعمل `sections/certifications.tex` وأوله:
   ```latex
   % !TEX root = ../Ahmed_Issawi_CV.tex
   \section{Certifications}
   ...
   ```
2. ضيف `\input{sections/certifications}` بالنسخ اللي بدك ياه فيها.

### إضافة وظيفة جديدة

الوظائف مرتبة من الأحدث للأقدم. بـ `sections/experience.tex` — انسخ هالبلوك بالمكان المناسب:

```latex
\job{iOS Engineer}{Company Name --- Remote}{January 2026 -- Present}
\begin{itemize}
  \item First achievement.
  \item Second achievement.
\end{itemize}
```

الصيغة: `\job{المسمى}{الشركة --- نوع العمل}{التواريخ}`
— إذا السطر طويل، التاريخ بينزل لسطر جديد لحاله.

### إضافة مشروع

بـ `sections/projects.tex`:

```latex
\project{App Name --- Short Description}{https://apps.apple.com/...}
\begin{itemize}
  \item What you built.
\end{itemize}
```

> إذا الرابط فيه `%` (روابط عربية مشفرة)، اكتبها `\%`.

### إضافة مهارة

بـ `sections/skills/<النسخة>.tex` داخل `itemize`:

```latex
\item \textbf{Category:} Skill 1, Skill 2, Skill 3
```

### نص عربي

```latex
\ar{أجدر}
```

### تحديث تاريخ آخر تعديل

آخر كل ملف رئيسي:

```latex
{\footnotesize\color{gray} Last Update: June 2025}
```

### معلومات التواصل

بـ `sections/header.tex` — معرّفة مرة وحدة بأوله (`\cvphoneA`، `\cvemail`…).

---

## تغيير الشكل

| بدك تغير | وين (`preamble.tex` إلا إذا مذكور غير هيك) |
|---|---|
| لون العناوين | `\definecolor{accent}{HTML}{1F4E79}` |
| الهوامش | `\usepackage[margin=1.8cm]{geometry}` |
| حجم الخط | كل ملف رئيسي ← `\documentclass[11pt,a4paper]{article}` (10pt / 11pt / 12pt) |
| مقاس الورق | كل ملف رئيسي ← `a4paper` بدّلها بـ `letterpaper` |
| المسافة بين النقاط | `\setlist[itemize]{... itemsep=1pt ...}` |
| شكل عناوين الأقسام | سطر `\titleformat{\section}` |
| الخط الأساسي | `\setmainfont{...}` — على الماك حمّل خطوط MacTeX **باسم الملف** (`lmsans10-regular.otf`) مش باسم الخط |

---

## رموز لازم تنكتب بشكل خاص

| الرمز | اكتبه هيك |
|---|---|
| `&` | `\&` |
| `%` | `\%` |
| `$` | `\$` |
| `#` | `\#` |
| `_` | `\_` |
| شرطة بين تاريخين | `--` (مثل `2022 -- 2023`) |
| شرطة طويلة | `---` |

---

## حل المشاكل

| الخطأ | الحل |
|---|---|
| `fontspec Error: The font "..." cannot be found` | الخط مش من خطوط النظام — حمّله باسم الملف، أو استخدم خط مثبت على الماك |
| `latexmk: command not found` داخل VS Code | افتح VS Code من التيرمنال (`code .`)، أو غيّر `"command"` بـ `settings.json` لـ `/Library/TeX/texbin/latexmk` |
| `File 'sections/xxx.tex' not found` | اسم الملف بـ `\input` غلط، أو الملف مش بمجلد `sections` |
| `Undefined control sequence` | أمر مكتوب غلط أو رمز خاص بدون `\` — شوف رقم السطر |
| `Missing $ inserted` | غالبًا `_` أو `&` بدون `\` |
| الـ PDF ما بيتحدث | `Cmd+Option+B` يدوي، أو `latexmk -C` وابنِ من جديد |
| أخطاء كتير مرة وحدة | صلّح **أول** سطر بيبدأ بـ `!` بس — الباقي غالبًا نتيجة له |

مكان الأخطاء: لوحة **Problems**، أو **Output** ← اختار **LaTeX Compiler**.

---

## Git

```bash
git init
git add .
git commit -m "Update CV"
```

الملفات المؤقتة (`.aux`, `.log`, ...) مستثناة بـ `.gitignore`.

---

## لو بدك تغيّر اسم الملف الرئيسي

1. غيّر اسم `Ahmed_Issawi_CV.tex`.
2. حدّث أول سطر بكل ملفات `sections/` (`% !TEX root = ../الاسم_الجديد.tex`) وبـ `preamble.tex` — بـ VS Code: `Cmd+Shift+H`.
3. الـ PDF بياخد نفس الاسم تلقائيًا.
