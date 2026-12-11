# CV — Ahmed Issawi (LaTeX)

A quick guide to editing, building, and troubleshooting the CV.

---

## Folder Structure

```
~/Developer/Resource/CV/
├── .vscode/
│   └── settings.json            Build settings (XeLaTeX)
├── Ahmed_Issawi_CV.tex          General version
├── Ahmed_Issawi_CV_Remote.tex   Remote / Freelance version
├── preamble.tex                 Styling, custom commands, per-version defaults
├── sections/
│   ├── header.tex               Name, title, contact info, photo (shared)
│   ├── summary/
│   │   ├── general.tex
│   │   └── remote.tex
│   ├── skills/
│   │   ├── general.tex
│   │   └── remote.tex
│   ├── experience.tex           Shared
│   ├── projects.tex             Shared
│   ├── education.tex            Shared
│   ├── languages.tex            Shared
│   └── links.tex                Shared
├── assets/
│   └── profile.png              Profile photo (optional)
├── README.md
└── .gitignore
```

Each version produces a PDF with the same name: `Ahmed_Issawi_CV.pdf`, `Ahmed_Issawi_CV_Remote.pdf`.

**Rule of thumb:** to change how it *looks* → `preamble.tex`. To change what it *says* → `sections/`.

- **Never** put `\documentclass` or `\begin{document}` inside section files.

---

## Requirements

- **MacTeX** — `which xelatex latexmk` must return a path under `/Library/TeX/texbin`
- **VS Code** + the **LaTeX Workshop** extension (James Yu)
- The `code` shell command installed

---

## Opening and Building

```bash
code ~/Developer/Resource/CV
```

| Shortcut | Action |
|---|---|
| `Cmd+S` | Save + build the PDF automatically |
| `Cmd+Option+V` | Open the PDF in a tab next to the code |
| `Cmd+Option+B` | Build manually |
| `Cmd+Click` in the PDF | Jump to the matching line in the source (SyncTeX) |

**Build all versions at once:** TeX sidebar → Build LaTeX project → **Build ALL CV versions**. This also cleans up temporary files afterwards.
Do this after editing any shared file (experience, projects, header…), because `Cmd+S` on a shared file only rebuilds the general version.

**Building from the terminal (without VS Code):**

```bash
cd ~/Developer/Resource/CV
latexmk -xelatex Ahmed_Issawi_CV*.tex   # build all versions
latexmk -c Ahmed_Issawi_CV*.tex         # remove temporary files, keep PDFs
```

> ⚠️ Always use XeLaTeX, not pdfLaTeX — required for the fonts and the Arabic text.

---

## Multiple Versions (one CV per job type)

Each version is a small root file that chooses: the title, the availability line, the summary, the skills, and the order of sections.
Shared content (experience, projects…) exists only once — any fix there reaches every version.

### Per-version settings (before `\begin{document}`)

```latex
\showphotofalse                                            % or \showphototrue
\renewcommand{\cvtitle}{iOS Engineer \textbar{} ...}         % line under the name
\renewcommand{\cvavailability}{Available for remote work}   % highlighted line — delete to hide
```

Defaults for these live in `preamble.tex`.

### Adding a new version (e.g. FinTech)

1. Copy `Ahmed_Issawi_CV_Remote.tex` to `Ahmed_Issawi_CV_FinTech.tex`.
2. Create `sections/summary/fintech.tex` (and optionally `sections/skills/fintech.tex`) starting with:
   ```latex
   % !TEX root = ../../Ahmed_Issawi_CV_FinTech.tex
   ```
3. In the new file, change `\input{sections/summary/remote}` to `\input{sections/summary/fintech}`, then adjust the title and section order.

### A bullet that differs between versions only

Define a switch in `preamble.tex` (off by default):

```latex
\newif\iffintech
```

Turn it on in the version's root file: `\fintechtrue`. Then in the shared section:

```latex
\iffintech
  \item Bullet shown only in the FinTech version
\fi
```

> ⚠️ Any `\newif` used in a shared section must be defined in `preamble.tex` (not in a single version), otherwise the other versions will fail to build. Use sparingly — if the difference is large, create a separate file instead.

---

## Common Edits

### Reordering or hiding a section

In the version's root file — swap the `\input` lines, or put `%` in front of a line to hide that section:

```latex
\input{sections/projects}
\input{sections/experience}
% \input{sections/links}      ← hidden
```

### Profile photo

1. Put the photo at `assets/profile.png` (square works best).
2. In the version's root file, change `\showphotofalse` to `\showphototrue`.

If the option is on but the photo is missing, it falls back to the header without a photo — no errors.

### Adding a new section

1. Create `sections/certifications.tex` starting with:
   ```latex
   % !TEX root = ../Ahmed_Issawi_CV.tex
   \section{Certifications}
   ...
   ```
2. Add `\input{sections/certifications}` to the versions that should include it.

### Adding a job

Jobs are ordered newest first. In `sections/experience.tex`, copy this block to the right place:

```latex
\job{iOS Engineer}{Company Name --- Remote}{January 2026 -- Present}
\begin{itemize}
  \item First achievement.
  \item Second achievement.
\end{itemize}
```

Format: `\job{Title}{Company --- Work type}{Dates}`
— if the line is too long, the dates wrap to the next line automatically.

### Adding a project

In `sections/projects.tex`:

```latex
\project{App Name --- Short Description}{https://apps.apple.com/...}
\begin{itemize}
  \item What you built.
\end{itemize}
```

> If the URL contains `%` (encoded Arabic URLs), write it as `\%`.

### Adding a skill

In `sections/skills/<version>.tex`, inside the `itemize`:

```latex
\item \textbf{Category:} Skill 1, Skill 2, Skill 3
```

### Arabic text

```latex
\ar{أجدر}
```

### Updating the "Last Update" date

At the end of each root file:

```latex
{\footnotesize\color{gray} Last Update: June 2025}
```

### Contact info

In `sections/header.tex` — defined once at the top (`\cvphoneA`, `\cvemail`, `\cvlinkedin`, `\cvgithub`…).

---

## Changing the Look

| To change | Where (`preamble.tex` unless stated otherwise) |
|---|---|
| Heading color | `\definecolor{accent}{HTML}{1F4E79}` |
| Margins | `\usepackage[margin=1.8cm]{geometry}` |
| Font size | Each root file → `\documentclass[11pt,a4paper]{article}` (10pt / 11pt / 12pt) |
| Paper size | Each root file → replace `a4paper` with `letterpaper` |
| Spacing between bullets | `\setlist[itemize]{... itemsep=1pt ...}` |
| Section heading style | The `\titleformat{\section}` line |
| Main font | `\setmainfont{...}` — on macOS, load MacTeX fonts **by file name** (`lmsans10-regular.otf`), not by font name |

---

## Special Characters

| Character | Write it as |
|---|---|
| `&` | `\&` |
| `%` | `\%` |
| `$` | `\$` |
| `#` | `\#` |
| `_` | `\_` |
| Dash between dates | `--` (e.g. `2022 -- 2023`) |
| Long dash | `---` |

---

## Troubleshooting

| Error | Fix |
|---|---|
| `fontspec Error: The font "..." cannot be found` | The font isn't a system font — load it by file name, or use a font installed on the Mac |
| `latexmk: command not found` in VS Code | Open VS Code from the terminal (`code .`), or set `"command"` in `settings.json` to `/Library/TeX/texbin/latexmk` |
| `File 'sections/xxx.tex' not found` | Wrong file name in `\input`, or the file isn't in `sections/` |
| `Undefined control sequence` | Misspelled command, or a special character without `\` — check the line number |
| `Missing $ inserted` | Usually `_` or `&` without `\` |
| PDF doesn't update | Build manually with `Cmd+Option+B`, or run `latexmk -C` and rebuild |
| Many errors at once | Fix only the **first** line starting with `!` — the rest are usually caused by it |
| Leftover `.aux` / `.log` files | Run `latexmk -c Ahmed_Issawi_CV*.tex` — safe to delete, already ignored by git |

Where to find errors: the **Problems** panel, or **Output** → select **LaTeX Compiler**.

---

## Git

```bash
git init
git add .
git commit -m "Update CV"
```

Temporary files (`.aux`, `.log`, …) are excluded via `.gitignore`.

---

## Renaming the Root File

1. Rename `Ahmed_Issawi_CV.tex`.
2. Update the first line of every file in `sections/` (`% !TEX root = ../NewName.tex`, or `../../NewName.tex` inside `summary/` and `skills/`) and in `preamble.tex` — in VS Code: `Cmd+Shift+H`.
3. The PDF takes the new name automatically.
