# AI Resume Analyser

Upload a PDF or DOCX resume and get an instant AI-powered analysis: skills extraction, job matching, ATS compatibility score, strengths/weaknesses, and personalised improvement suggestions — in multiple languages.

## What it does

- Extracts skills, experience, education, projects, and contact info from any resume
- Matches the candidate against relevant job roles with percentage scores
- Scores ATS (Applicant Tracking System) compatibility
- Detects career field automatically (Software & IT, Engineering, Finance, etc.)
- Generates personalised improvement suggestions
- Supports multilingual resumes (EN, DE, ES, FR, IT, PT, ZH, JA)
- Optional LLM-powered analysis for higher accuracy when API key is configured

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React + TypeScript (Create React App) |
| Backend | Python FastAPI |
| AI | Google Gemini (optional, falls back to rule-based) |
| Parsing | PyPDF2, python-docx |
| Language Detection | langdetect |

## Quick Start

### Backend

```bash
cd backend
pip install -r requirements.txt
# Optional: add GEMINI_API_KEY to .env for LLM-enhanced analysis
uvicorn main:app --reload --port 8000
```

### Frontend

```bash
cd frontend
npm install
npm start
# Opens at http://localhost:3000
```

## Environment Variables

```
# backend/.env
GEMINI_API_KEY=your_key_here   # Optional — enables LLM analysis
```

```
# frontend/.env
REACT_APP_API_URL=http://localhost:8000
```

## API

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/analyse-resume` | Upload and analyse a resume file |
| GET | `/health` | Health check |

## Key Features

- **Skill extraction** — 8 career field categories, 200+ keywords, multilingual patterns
- **ATS scoring** — keyword density, format analysis, parsing issue detection
- **Job matching** — matches against common roles with missing skill gaps
- **No fabrication** — returns empty arrays rather than invented data when sections are absent
- **LLM fallback** — rule-based analysis works without any API key

## Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for Vercel (frontend) and Render (backend) instructions.

## Limitations

- PDF text extraction quality depends on the PDF structure (scanned PDFs are not supported)
- LLM analysis requires a valid Gemini API key
- Job matching uses a fixed role database, not live job postings
