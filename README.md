# AI-Powered-Recruitment-ATS-Platform
# HireFlow — AI-Assisted Recruitment & ATS Backend

A Django REST Framework portfolio project for job listings, candidate applications, resume uploads and explainable keyword-based resume matching.

> Transparency: the current matching engine is a deterministic keyword-matching baseline. It is not a trained AI/ML model. The project is designed so an NLP model can be added later.

## Features
- Candidate and recruiter registration
- JWT access and refresh tokens
- Recruiter-only job creation and management
- Public job search
- Candidate PDF resume upload and text extraction
- Explainable required-skill match score
- Candidate application tracking
- Recruiter application review and status updates
- Recruiter dashboard metrics
- Django admin

## Requirements
- Python 3.10+
- pip

## Run locally (Windows PowerShell)
```powershell
cd 02-ai-recruitment-ats
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python manage.py makemigrations recruitment
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
API base URL: http://127.0.0.1:8000/api/

## API workflow
1. Register recruiter:
```json
{"username":"recruiter1","email":"recruiter@example.com","password":"StrongPass123","role":"recruiter","company":"Example Labs"}
```
2. Register candidate:
```json
{"username":"candidate1","email":"candidate@example.com","password":"StrongPass123","role":"candidate"}
```
3. Obtain JWT: `POST /api/auth/token/` with username/password.
4. Use header `Authorization: Bearer ACCESS_TOKEN`.
5. Recruiter creates `POST /api/jobs/`:
```json
{"title":"Python Backend Intern","company":"Example Labs","location":"Remote","description":"Build APIs","required_skills":"Python, Django, SQL, REST"}
```
6. Candidate uploads a PDF to `POST /api/resumes/upload/` as multipart form field `file`.
7. Candidate applies: `POST /api/jobs/1/apply/` with optional JSON `{"resume_id":1}`.
8. Recruiter reviews `GET /api/recruiter/applications/`, updates status with `PATCH /api/recruiter/applications/1/status/` and `{"status":"shortlisted"}`.
9. Recruiter dashboard: `GET /api/recruiter/dashboard/`.

## Main endpoints
| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/register/` | Public |
| POST | `/api/auth/token/` | Public |
| POST | `/api/auth/token/refresh/` | Public |
| GET | `/api/me/` | Authenticated |
| GET | `/api/jobs/` | Public |
| POST | `/api/jobs/` | Recruiter |
| GET/PATCH/DELETE | `/api/jobs/<id>/` | Recruiter (own jobs) |
| POST | `/api/resumes/upload/` | Candidate |
| GET | `/api/resumes/` | Candidate |
| POST | `/api/jobs/<id>/apply/` | Candidate |
| GET | `/api/applications/mine/` | Candidate |
| GET | `/api/recruiter/applications/` | Recruiter |
| PATCH | `/api/recruiter/applications/<id>/status/` | Recruiter |
| GET | `/api/recruiter/dashboard/` | Recruiter |

## Tests
```powershell
python manage.py test
```

## Production hardening before deployment
- Set a strong secret key and `DEBUG=False`.
- Configure `ALLOWED_HOSTS`, HTTPS, secure cookies and CORS allowlist.
- Add file-size/type validation, malware scanning and private object storage.
- Add pagination, throttling, audit logs and email notifications.
- Add semantic/NLP matching only with measured evaluation and explainable outputs.
- Use PostgreSQL in production and run migrations.
- Do not treat an automated match score as an employment decision.

## GitHub
Create a repository named `ai-recruitment-ats-platform`, then:
```bash
git init
git add .
git commit -m "Build recruitment ATS backend"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ai-recruitment-ats-platform.git
git push -u origin main
```

