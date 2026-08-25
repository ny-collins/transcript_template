# UON ACADEMIC RESULTS PDF TEMPLATE

A modular LaTeX template designed for University of Nairobi (UoN) students to generate clean, professionally typeset PDF archives of their academic grades extracted from the SMIS portal.

Since the SMIS portal lacks a native document export feature, this template provides a structural, vector-based offline record of your academic progression. It is parameterized to work for any campus, faculty, or degree program within the university.

------------------------------------------------------------------------

## VISUAL PREVIEWS

**1. Fully Populated Template (With Logo & Sample Data)**
![Fully populated template with logo and data](template_with_logo_and_sample_data.png)

**2. Empty Template (With Logo)**
![Empty template placeholders with logo](template_with_logo.png)

**3. Empty Template (Without Logo)**
![Empty template placeholders without logo](template_without_logo.png)

------------------------------------------------------------------------

## [!] DISCLAIMER

**This tool is strictly for personal archival and memory purposes.** 
The generated PDFs lack cryptographic signatures, official institutional seals, and verifiable watermarks. They do not constitute formally certified university transcripts and should not be submitted as such for scholarships, job applications, or credit transfers. 

------------------------------------------------------------------------

## LAYOUT & DESIGN PRINCIPLES

This template was engineered to emulate the authoritative aesthetic of traditional academic documents while optimizing for modern screen readability.

* **Typography:** Utilizes the Palatino serif font (`mathpazo`) to override the LaTeX default Computer Modern, providing a heavier, more formal typographic presence.
* **Color Palette:** Programmed with precise hex codes adhering to UoN brand guidelines: Cerulean Blue (`#2A68AF`) for data headers and Falu Red (`#761C19`) for the footer demarcation. 
* **Grid Architecture:** Built on a strictly enclosed `xltabular` grid. The standard LaTeX spacing is overridden with custom vertical equilibrium (`\arraystretch{1.35}`) and horizontal padding (`\tabcolsep{12pt}`) to ensure dense academic data is readable without feeling visually compressed.
* **Dynamic Pagination:** The architecture supports multi-page generation. If a semester contains a heavy course load, the table will automatically split across pages and reprint the header row for context.

------------------------------------------------------------------------

## PREREQUISITES

To compile the LaTeX source code into a PDF, you need a TeX distribution installed on your system. 

For Linux (Ubuntu/Debian) users, execute the following in your terminal:

    sudo apt update
    sudo apt install texlive-latex-extra

*(Windows/macOS users will need to install TeX Live or MiKTeX).*

------------------------------------------------------------------------

## LOGO SOURCING (OPTIONAL)

To comply with intellectual property and trademark guidelines, the official University of Nairobi logo is **not** included in this repository. 

The LaTeX source code utilizes a conditional macro. It will compile perfectly without a logo, intelligently adjusting the top margin spacing. However, if you wish to include the logo for a more formal aesthetic, you must source and download it yourself, placing it in the same directory as the `.tex` file. 

If you choose to use a logo, it must adhere to these exact specifications to compile correctly:
* **Filename:** `UoN_logo.png` (Exact case-sensitivity is required).
* **Format:** `.png` (Preferably with a transparent alpha channel).
* **Aspect Ratio:** Approximately 1:1 (Square). A wide horizontal banner logo will distort the header geometry.
* **Resolution:** Minimum 300 DPI to prevent raster pixelation.

------------------------------------------------------------------------

## USAGE INSTRUCTIONS

### 1. Clone the repository

    git clone https://github.com/ny-collins/transcript_template.git
    cd transcript_template

### 2. Edit the Data
Open `uon_transcript_template.tex` in your preferred text editor (e.g., `nano`, `vim`, or VS Code). You are completely free to modify any part of the template to suit your specific archiving needs. 

To get started quickly, locate and replace all bracketed tags (e.g., `[INSERT FULL NAME]`, `[CODE]`) with your actual data. The file contains inline comments instructing you on how to copy and paste "Semester Blocks" for multi-year transcripts.

### 3. Compile the PDF
The standard method to compile LaTeX is using the `pdflatex` engine. Run this command in your terminal:

    pdflatex uon_transcript_template.tex

*Note: Because the document uses dynamic table widths, you will need to run the compilation command twice for the engine to correctly calculate the page geometry and lock in the column widths.*

### 4. Result
You will find a pristine, A4-formatted `uon_transcript_template.pdf` in your directory.

------------------------------------------------------------------------

## PRO-TIP: AUTOMATED COMPILATION & CLEANUP

Running `pdflatex` generates auxiliary build files (`.aux`, `.log`, etc.). If you want to automatically calculate the required build passes and sweep these files away in one command, install `latexmk` (`sudo apt install latexmk`) and run:

    latexmk -pdf uon_transcript_template.tex && latexmk -c uon_transcript_template.tex

------------------------------------------------------------------------

## VERSION CONTROL & PRIVACY

This repository includes a pre-configured `.gitignore` file specifically engineered to protect your privacy and maintain legal compliance.

* **Build Artifacts:** Automatically ignores LaTeX engine state files to keep your commit history clean.
* **Data Privacy:** Explicitly ignores all `*.pdf` files. This prevents you from accidentally committing and pushing your generated transcript—containing your personal academic data—to a public GitHub fork.
* **IP Compliance:** Explicitly ignores `UoN_logo.png` to prevent the accidental distribution of trademarked institutional assets.

------------------------------------------------------------------------

## LICENSE

Distributed under the MIT License. See `LICENSE` for more information.
