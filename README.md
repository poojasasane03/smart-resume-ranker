# Smart Resume Ranker

A full-stack web app that helps recruiters compare many resumes against a job description. It ranks candidates with a **transparent, configurable score**, shows which skills match and which are missing, and exports the results as CSV or PDF.

> The ranking is a guide for the recruiter, not a decision. It never uses a candidate's name, email, age, gender, religion or photo, and it never rejects anyone automatically.

**Live demo:** [https://smart-resume-ranker-1-i773.onrender.com/](https://YOUR-LIVE-LINK)  
Sign-up on the demo needs an invite code (ask me for one). The demo runs on a free plan, so the **first page load can take about a minute** while the server wakes up. Please use sample resumes only.

## Screenshots

|                                                  |                                                       |
| ------------------------------------------------ | ----------------------------------------------------- |
| ![Landing page](docs/screenshots/01-landing.png) | ![Dashboard](docs/screenshots/02-dashboard.png)       |
| ![Jobs](docs/screenshots/03-jobs.png)            | ![Upload](docs/screenshots/04-upload.png)             |
| ![Ranking](docs/screenshots/05-ranking.png)      | ![Score breakdown](docs/screenshots/06-breakdown.png) |

## Features

- **Accounts:** recruiter sign-up and login with hashed passwords (bcrypt) and JWT tokens. Every recruiter only sees their own data.
- **Jobs:** create, edit and delete jobs with required skills, optional skills and a minimum experience.
- **Resume upload:** many PDF and DOCX files at once. Each file is checked by its real content (not only its name), by size and for duplicates. A bad file never stops the others.
- **Information extraction:** name, email, skills, years of experience and education are read from the resume text.
- **Ranking:** a weighted score with a full breakdown per candidate, plus matched and missing skills.
- **Review tools:** search, minimum-score filter, sorting and a side-by-side comparison of two candidates.
- **Dashboard:** real statistics from the database.
- **Reports:** CSV and PDF export (the CSV is protected against spreadsheet formula injection).
- **Language hints (experimental):** an optional Python service finds the resume line closest to a skill that exact matching missed. See [Limitations](#limitations).

## How the score works

Each candidate gets 0 to 100 points from up to five parts. A part that does not apply to a job (for example, a job with no optional skills) is left out, and its weight is shared among the others.

| Part                     | How it is calculated                                 | Default weight |
| ------------------------ | ---------------------------------------------------- | -------------- |
| Required skills          | skills found ÷ skills required                       | 50             |
| Optional skills          | skills found ÷ optional skills                       | 15             |
| Experience               | years in the resume ÷ minimum years (capped at 100%) | 20             |
| Job description keywords | top words of the description found in the resume     | 10             |
| Education                | degree level compared with what the job mentions     | 5              |

The weights live in one file (`backend/config/scoringConfig.js`) and can also be sent with a single ranking request. Every result shows the points and the effective weight of each part, so a recruiter can see exactly why a candidate ranked where they did.

## Architecture

```mermaid
flowchart LR
  B["Browser<br/>HTML, CSS, JavaScript"] -->|"HTTPS, JSON"| E["Express API<br/>also serves the frontend"]
  E --> M[("MongoDB Atlas")]
  E -.->|"optional, same computer only"| P["Python service<br/>FastAPI, sentence-transformers"]
```

- One Express service serves both the API and the frontend, so there are no CORS problems and only one thing to deploy.
- The Python service is optional. If it is off, slow or broken, ranking still works with exact matching only.

## Tech stack

- **Frontend:** HTML5, CSS3, vanilla JavaScript (no framework)
- **Backend:** Node.js, Express, Mongoose, Multer, bcrypt, JWT, helmet, express-rate-limit
- **Parsing and reports:** pdf-parse, mammoth, pdfkit
- **Database:** MongoDB (Atlas)
- **Language service (optional):** Python, FastAPI, sentence-transformers
- **Hosting:** Render (web service) and MongoDB Atlas

## Project structure

```
smart-resume-ranker/
├── backend/
│   ├── config/        settings: database, scoring weights, security, NLP
│   ├── controllers/   handle a request and decide the response
│   ├── middleware/    login check, uploads, error handling
│   ├── models/        User, Job, Resume, RankingResult
│   ├── routes/        URL to controller map
│   ├── services/      parsing, extraction, scoring, reports, NLP client
│   ├── utils/         validators, skills list, sign-up rules
│   └── scripts/       automated checks
├── frontend/          pages, styles and scripts
├── nlp-service/       optional Python service
└── docs/screenshots/
```

## Run it on your computer

You need Node.js 22 or newer and a MongoDB database (a free MongoDB Atlas cluster is enough).

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/smart-resume-ranker.git
cd smart-resume-ranker/backend
npm install
```

Copy `backend/.env.example` to `backend/.env` and fill it in. To create a secret for `JWT_SECRET`:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Start the app and open http://localhost:5000:

```bash
npm run dev
```

### Settings (`backend/.env`)

| Name                    | What it is                                                                             |
| ----------------------- | -------------------------------------------------------------------------------------- |
| `MONGO_URI`             | MongoDB connection string. If the password has special characters, URL-encode it.      |
| `JWT_SECRET`            | Long random text used to sign login tokens (at least 32 characters online)             |
| `JWT_EXPIRES_IN`        | How long a login lasts, for example `7d`                                               |
| `NODE_ENV`              | `development` on your computer, `production` online                                    |
| `INVITE_CODE`           | Online: the code needed to sign up. Without it, online sign-up is closed.              |
| `RETENTION_DAYS`        | Resumes are deleted after this many days (7 by default online, never on your computer) |
| `NLP_SECRET`, `NLP_URL` | Optional. Switch on the Python service (see below). Leave them out to keep it off.     |

### Optional: the Python language service

Needs Python 3.10 or newer. The first install downloads about 1 to 2 GB.

```bash
cd nlp-service
python -m venv venv
# Windows: venv\Scripts\activate     Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Put the **same** secret (at least 16 characters) in `nlp-service/.env` as `NLP_SECRET` and in `backend/.env` as `NLP_SECRET`. Then run:

```bash
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

On Windows, `dev.ps1` in the project root starts the backend and this service together.

## Tests

```bash
cd backend
npm test                      # scoring, extraction, reports, NLP client, security and data-retention checks
node scripts/checkCase.js     # finds file names that only work on Windows, before deploying to Linux
```

The Python text-cleaning checks run with `python scripts/check_text_utils.py` inside `nlp-service`.

## API overview

| Method and path                                                                  | Purpose                                                     |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`            | Accounts                                                    |
| `GET/POST /api/jobs`, `GET/PUT/DELETE /api/jobs/:id`                             | Jobs                                                        |
| `POST /api/resumes/upload`, `GET /api/resumes?jobId=`, `DELETE /api/resumes/:id` | Resumes                                                     |
| `POST /api/rankings/run`, `GET /api/rankings?jobId=`                             | Ranking                                                     |
| `GET /api/rankings/export?jobId=&format=csv\|pdf`                                | Reports                                                     |
| `GET /api/dashboard/stats`                                                       | Dashboard numbers                                           |
| `GET /api/health`                                                                | Status of the server, the database and the language service |

All routes except sign-up, login and health need a login token.

## Security and privacy

- Passwords are hashed with bcrypt. Login and sign-up are rate limited.
- Every query is limited to the logged-in recruiter's own data.
- Uploads are checked by file signature, size, count and duplicates. Files are stored under random names and are never served over the web.
- Security headers (helmet) are on. The server refuses to start online with a weak or placeholder secret.
- Online, sign-up needs an invite code. Uploaded resumes, their ranking results and files are deleted automatically after 7 days.
- Exports neutralise values that start with `=`, `+`, `-` or `@`.
- The language service only receives text with the candidate's name, email, phone number and profile links removed, and it only talks to a service on the same computer.

## Limitations

This project is built for learning and for a portfolio. Honest notes:

- Extraction uses simple rules, so names, experience and education can be wrong. Scanned (image) PDFs are not supported.
- Skills are matched by exact words and a list of spellings. A skill written in other words is missed.
- The language hints are **advisory**. In my tests the model scored `Java` and `JavaScript` as very similar, and `backend` with `frontend`, so it can point at a wrong line. That is why it never changes the score unless it is calibrated and switched on, and the recruiter always sees the line to check.
- The free hosting plan sleeps when idle, and its disk is temporary, so uploaded files do not last. The text of each resume is kept in the database.
- The PDF report uses a Latin-only font. The CSV supports every language.
- The Python service is not deployed online. It runs on a local computer for demos.

## Ideas for later

OCR for scanned resumes, a calibrated language-model score, cloud file storage, and a job-seeker side that suggests improvements to a resume.

## License

MIT. See [LICENSE](LICENSE).
MIT License

Copyright (c) 2026 Pooja Sasane

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Author

[Pooja Sasane] · [poojasasane2005@gmail.com]
