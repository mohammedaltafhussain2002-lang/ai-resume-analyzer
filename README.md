# AI Resume Analyzer

A Streamlit web app that compares a PDF resume with a job description and highlights text similarity, matching skills, and skills to review.

## Features
- **PDF upload:** extracts text from a text-based PDF resume in memory, with nothing saved to disk
- **Text similarity:** calculates a 0-100% score using TF-IDF (unigrams and bigrams) and cosine similarity
- **Skill matching:** detects skills from a curated list of 43 technical and soft skills using whole-term regex matching
- **Gap analysis:** shows matching skills and potential missing skills compared with the job description
- **Report download:** exports the results as a plain-text report
- **Input validation:** handles missing files, empty job descriptions, and PDFs without selectable text

## Tech Stack
Python, Streamlit, scikit-learn, PyPDF2

## Getting Started
```bash
git clone <your-repo-url>
cd <your-repo-folder>
pip install -r requirements.txt
streamlit run app.py
```
Requires Python 3.9 or later.

## How It Works
1. Extracts text from the uploaded PDF with PyPDF2.
2. Detects skills in both the resume and the job description using a curated keyword list.
3. Computes TF-IDF cosine similarity between the two texts.
4. Displays matched skills, missing skills, and the similarity score.

## Screenshots
![Homepage](screenshots/homepage.png)
![Analysis results](screenshots/analysis-results.png)

## Limitations
- This is an educational keyword and text-similarity estimate, not a validated ATS score or hiring recommendation.
- Scanned or image-only PDFs are not supported, because OCR is not included.
- Skill detection covers only the built-in keyword list.

## Author
Mohammed Altaf Hussain
