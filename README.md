# AI Resume Analyser

A beginner-friendly Python + Streamlit project that compares a PDF resume with a job description.

## Features

- Upload a text-based PDF resume.
- Extract selectable text from PDF pages.
- Detect skills using a built-in keyword list.
- Show matching and potentially missing skills.
- Calculate TF-IDF cosine similarity.
- Download a plain-text analysis report.

## Tech stack

- Python
- Streamlit
- PyPDF2
- scikit-learn

## Application Screenshots

### Homepage
![AI Resume Analyser Homepage](screenshots/homepage.png)

### Resume Analysis Results
![Resume Analysis Results](screenshots/analysis-results.png)

### Downloadable Report
![Analysis Report](screenshots/report.png)

## Run locally

1. Install Python 3.10 or newer.
2. Open this folder in VS Code.
3. Create and activate a virtual environment:

   **Windows PowerShell**
   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **Windows Command Prompt**
   ```bat
   py -m venv .venv
   .venv\Scripts\activate.bat
   ```

4. Install dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```

5. Start the application:
   ```bash
   python -m streamlit run app.py
   ```

6. Streamlit opens the app in your browser, usually at `http://localhost:8501`.

## Important limitations

- The similarity percentage is a basic TF-IDF cosine-similarity estimate. It is **not** a validated ATS score and should not be treated as a hiring decision.
- Skill detection uses a small editable keyword list in `app.py`; it can miss synonyms and context.
- Scanned/image-only PDFs are not supported because OCR is not included.
- Do not upload confidential resumes to a public demo. Review privacy and hosting settings before deploying.

## Ideas to improve it

- Add OCR for scanned PDFs.
- Expand the skill taxonomy and support synonyms.
- Add unit tests for PDF extraction and skill matching.
- Add a database only if persistent history is required.
- Add an exportable PDF report.
- Add role-specific analysis and explainable recommendations.

## Upload to GitHub

### Option A: GitHub website (no Git commands)

1. Sign in to GitHub and select **New repository**.
2. Name it `ai-resume-analyzer`.
3. Choose **Public** if you want recruiters to view it, or **Private** if you do not.
4. Do not initialize it with a README because this folder already contains one.
5. Open the new repository and choose **Add file → Upload files**.
6. Upload `app.py`, `requirements.txt`, `README.md`, and `.gitignore`.
7. Select **Commit changes**.

### Option B: Git commands

1. Install Git and sign in to GitHub in your browser.
2. Create an empty repository named `ai-resume-analyser` on GitHub.
3. Open this project folder in VS Code.
4. Run:

   ```bash
   git init
   git add .
   git commit -m "Initial AI Resume Analyser project"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/ai-resume-analyser.git
   git push -u origin main
   ```

5. Replace `YOUR-USERNAME` with your GitHub username.

## Resume description

**AI Resume Analyser | Python, Streamlit, NLP, Git, scikit-learn**

Developed a web-based resume analysis tool that extracts text from PDF resumes, identifies skills, compares candidate profiles with job descriptions using TF-IDF cosine similarity, and generates a downloadable analysis report.
