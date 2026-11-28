# AI Resume Analyzer & Job Matcher

A locally running application for analyzing one resume against a job description or ranking a set of resumes for recruiter review. It extracts resume text and skills, estimates experience, and combines semantic similarity with skill overlap to produce an explainable match. It is **not a deployed cloud service**; uploaded content and the SQLite database are stored on the machine running the backend.

## Features

- **Single Resume Analysis:** upload a PDF or DOCX, extract its profile and skills, and compare it with a job description.
- **Multiple Resume Ranking:** upload several resumes and rank the best candidates for one job description.
- Review detected, matched, missing, optional, and implied skills, score details, experience evidence, suggestions, and basic ATS tips.
- Manage saved resumes locally, including viewing and deleting records.

## Technology stack

- **Backend:** Python, FastAPI, Pydantic Settings, SQLAlchemy, SQLite
- **Document processing:** PyMuPDF, pdfplumber, python-docx
- **Matching:** Sentence Transformers (`all-MiniLM-L6-v2`), NumPy, FAISS, and a curated rule-based skill catalog
- **Frontend:** React, TypeScript, Create React App, Axios, Recharts, and Lucide

The pinned Python dependencies are listed in [backend/requirements.txt](backend/requirements.txt); JavaScript dependencies and the lockfile are in [frontend/package.json](frontend/package.json) and [frontend/package-lock.json](frontend/package-lock.json).

## Architecture and scoring

```text
PDF/DOCX -> FastAPI validation -> text and profile extraction
                                  |-> skill rules -> SQLite
                                  |-> local embeddings -> FAISS index
Job description -> skill rules + embedding
                  -> semantic and skill scoring -> React results
```

Resume and job text are split into word chunks. Each resume chunk is compared with its most similar job-description chunk; the semantic score is the mean of the three highest resume-chunk scores. Embeddings are normalized and cosine similarity is clipped to `[0, 1]`.

For four or more recognized job skills, the final score combines semantic similarity (60%) and weighted skill overlap (40%). Optional skills count at half weight; alternatives such as “AWS or Azure” can be satisfied by either skill. Related specific skills can partially imply a broader skill, with full credit at 60% coverage. With fewer than four recognized skills, the weights change to 85% semantic and 15% skill overlap, and the response includes a warning. Experience requirements are estimated and reported separately; they do not directly alter the match score.

## Install and run on Windows

Use two PowerShell terminals, opened at the repository root. Python and Node.js/npm must already be installed.

### Backend

In the first terminal:

```powershell
Set-Location .\backend
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

The API is available at `http://localhost:8000`; interactive documentation is at `http://localhost:8000/docs`.

### Frontend

In the second terminal, still opened at the repository root:

```powershell
Set-Location .\frontend
npm ci
$env:REACT_APP_API_URL = "http://localhost:8000/api"
npm start
```

Open the local address printed by the frontend development server. `REACT_APP_API_URL` is optional and defaults to `http://localhost:8000/api`. The sentence-transformer model may be downloaded and cached the first time matching runs.

The backend reads `DATABASE_URL` and `ALLOWED_ORIGINS` from `backend/.env`; defaults are a local SQLite database (`./resume_matcher.db`) and `http://localhost:3000`. The `.env` file is optional. `backend/.env.example` contains local example settings only; do not put credentials or API keys in it.

## API

All application endpoints except the health endpoint use the `/api` prefix.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | API health message. |
| `POST` | `/api/upload-resume` | Upload one PDF/DOCX (maximum 5 MB); duplicate content returns the existing record. |
| `POST` | `/api/upload-resumes` | Upload multiple PDF/DOCX files; returns per-file successes and errors. |
| `POST` | `/api/extract-skills/{resume_id}` | Extract and store recognized resume skills. |
| `POST` | `/api/match` | Analyze one saved resume. JSON body: `{"resume_id": 1, "job_description": "..."}`. |
| `POST` | `/api/match-multiple` | Rank saved resumes. JSON body accepts `{"job_description": "...", "top_k": 10}`; `top_k` can also be a query parameter. |
| `GET` | `/api/resumes` | List saved resumes. |
| `GET` | `/api/resumes/{resume_id}` | Get a resume and extracted profile. |
| `DELETE` | `/api/resumes/{resume_id}` | Delete a saved resume and its FAISS entry. |

Multiple-resume ranking shortlists up to 50 candidates from FAISS, and `top_k` is capped at 100. Consequently, no more than 50 candidates can be ranked in one request.

## Known limitations and local data

- This is a local application, not a hosted service. Resume data is personal information: the backend stores extracted resume text and profile data in its local SQLite database. Keep the database, FAISS index, and uploaded files private.
- Scanned/image-only PDFs need OCR, which is not included.
- Skill detection uses a curated English-focused rules catalog; unlisted skills and context-dependent meanings may be missed.
- Experience, education, and ATS checks are estimates based on text and rules, not authoritative assessments.
- Matching quality depends on the source document's extracted text and the locally downloaded embedding model.

The database, FAISS index, environment files, uploaded resumes, and temporary outputs are excluded from Git. Back up or manage local resume data yourself; do not delete the database unless you intend to remove its saved records.

## Optional maintenance and checks

Recompute saved experience estimates after updating the parser (run from the repository root):

```powershell
Set-Location .\backend
.\.venv\Scripts\python.exe scripts\recompute_experience.py
```

Run the backend tests:

```powershell
Set-Location .\backend
.\.venv\Scripts\python.exe -m pytest
```

Build the frontend:

```powershell
Set-Location .\frontend
npm run build
```
## Author

**Divyansh Lodha**  
B.Tech IT (AI/ML) | Amity University Madhya Pradesh

- GitHub: https://github.com/DivyanshTech
- Project Repository: https://github.com/DivyanshTech/AI_Resume_Analyzer_Job_Matcher

Developed as a personal project to explore resume analysis, NLP-based semantic matching, vector search, and full-stack application development.

If you use, modify, or reference this project, please provide appropriate credit to the original repository.
