---
name: resume-nlp-matcher
description: Analyzes and compares candidate resumes against job descriptions using client-side NLP keyword extraction, TF-IDF term frequency scoring, skill categorization, and ATS gap analysis.
---

# ResuMatch AI — NLP Resume & Job Description Matcher

## Overview
ResuMatch AI is a web-based Natural Language Processing (NLP) tool that evaluates how well a candidate's resume aligns with a target job description. It simulates Applicant Tracking System (ATS) screening by extracting key terms, calculating similarity scores, and highlighting skill gaps.

## Capabilities
- **Multi-Format Document Ingestion:** Parses raw text as well as `.pdf`, `.docx`, and `.txt` files directly in the browser.
- **Keyword & Skill Extraction:** Normalizes text, strips stopwords, and categorizes hard technical skills versus soft skills.
- **ATS Match Scoring:** Uses Term Frequency-Inverse Document Frequency (TF-IDF) and cosine similarity logic to compute an overall compatibility percentage.
- **Visual Gap Analysis:** Highlights present keywords in green and missing job requirements in red for immediate resume optimization.

## Usage Instructions
1. Access the live web interface (hosted via GitHub Pages) or open `index.html`.
2. Upload a resume file (`.pdf`, `.docx`, `.txt`) or paste the resume text directly into the **Resume** input panel.
3. Paste the target job posting into the **Job Description** panel.
4. Trigger the comparison to view the compatibility score, extracted skill breakdown, and missing keyword recommendations.
