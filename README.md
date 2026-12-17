# Relivo Organization Web Portal

Web portal for partner organizations on the Relivo platform, handling registration, email verification, grant application submission, and status workflows (`pending`, `verified`, `rejected`, `suspended`).

**Live Deployment:** [https://relivo-org-web.vercel.app](https://relivo-org-web.vercel.app)

## Tech Stack

- HTML5, CSS3 & Vanilla JavaScript
- FastAPI 0.111 & Gunicorn / Uvicorn
- PostgreSQL & SQLAlchemy 2.0
- JWT (`python-jose`) & Argon2 / Bcrypt
- Vercel Static/Rewrite Hosting

## Project Structure

- `frontend/` — Static multi-page portal (`index.html`, `dashboard.html`, `grant_form.html`, auth & status pages)
- `backend/` — FastAPI service (`app/main.py`, routers, schemas, DB layer)
- `vercel.json` — Clean URL rewrites pointing to `frontend/`

## Getting Started

```bash
git clone https://github.com/krishna-tech1/relivo-org-web.git
cd relivo-org-web/backend && pip install -r requirements.txt
uvicorn app.main:app --reload
```

## License

Licensed under the [MIT License](./LICENSE).
