# ATS-Friendly LaTeX Resume Template

A clean, single-column resume template built with LaTeX.

## ✨ Features
* **ATS-Safe by Design:** Single-column layout with standard section headers (Summary, Experience, Skills, Education). No tables, text boxes, images, or multi-column parsing traps that break automated resume scanners.
* **One-Page Optimized:** Tuned spacing and font sizing to fit a complete professional profile on a single page without feeling cramped.
* **Machine-Readable Bullets:** Uses real Unicode bullet characters instead of custom dingbat fonts, so bullet points extract cleanly as text rather than rendering as blank or garbled characters.
* **XYZ-Formula Ready:** Structured around impact-driven bullets (Accomplished X, measured by Y, by doing Z) with inline comments explaining the reasoning behind each section.
* **Public Template Ready:** All personal identifiers have been generalized so you can easily drop in your own data for personal or public use.

## 🛠️ Requirements
To compile this template, you will need a LaTeX distribution (like **TeX Live** or **MiKTeX**) and a LaTeX editor.
* **Recommended Editor:** [Overleaf](https://www.overleaf.com/) (Web-based)
* **Recommended Compiler:** **pdfLaTeX**

## 🚀 How to Use
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Maniesh-Neupane/LaTeX-Resume-Template.git
   ```
2. **Open `main.tex`** in Overleaf or your local LaTeX editor.
3. **Replace the placeholder content** — name, contact info, links, and every `[bracketed]` field — with your own details. Section comments in the file explain what each part is for and why it's structured that way.
4. **Compile with pdfLaTeX** to generate your PDF.
5. Check the compiled PDF's text extraction (e.g. via `pdftotext` or by copy-pasting from the PDF) before submitting anywhere — this confirms your final version stays ATS-parseable after you've added your own content.

## 📄 Files
| File | Description |
|---|---|
| `main.tex` | The LaTeX source template with placeholder content and structural comments. |
| `resume_template.pdf` | A compiled example output, for quick preview without running LaTeX. |

