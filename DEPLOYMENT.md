# Housemates deployment guide

This guide deploys the React frontend and Django API as **two Vercel projects from the same GitHub repository**, with Neon PostgreSQL as the database.

## Architecture

| Vercel project | Root Directory | Runtime / preset | Public URL example |
|---|---|---|---|
| housemates-web | frontend | Vite static site | https://housemates-web.vercel.app |
| housemates-api | backend | Native Django / Python | https://housemates-api.vercel.app |

Create each project by importing Rokari-19/housemates-mvp separately and selecting its Root Directory. Vercel supports multiple projects connected to one repository. Each project has its own environment variables and deployment lifecycle.

## 1. Frontend project

Configure the Vercel project:

- **Root Directory:** frontend
- **Framework Preset:** Vite
- **Build Command:** npm run build
- **Output Directory:** dist
- **Install Command:** npm ci (or leave Vercel's detected install command)

The existing frontend/vercel.json rewrites client-side routes to index.html, so direct navigation and refreshes on React Router routes continue to work.

Add this environment variable to the frontend project:

| Variable | Value |
|---|---|
| VITE_API_URL | https://<your-api-host>/api |

Use the backend's actual deployed hostname. Do not include a trailing slash. This variable is embedded in the browser bundle, so it must contain only the public API base URL, never credentials or secrets.

The frontend keeps its localhost API fallback in Vite development mode. In production, a missing VITE_API_URL now produces a clear configuration error instead of silently trying to call localhost.

## 2. Backend project

Import the same repository again as a second Vercel project:

- **Root Directory:** backend
- **Framework:** Django (automatic detection)
- **Build Command:** Leave the framework default; do not add a Gunicorn start command.
- **Output Directory:** Leave unset.

Vercel detects manage.py, reads WSGI_APPLICATION = config.wsgi.application, installs dependencies from requirements.txt, and automatically runs collectstatic because STATIC_ROOT is configured. The backend is pinned to Python 3.12 by backend/.python-version. A backend vercel.json or custom /api function wrapper is not required for this Django layout.

Configure these environment variables in the **backend project only**:

| Variable | Production value |
|---|---|
| DJANGO_SECRET_KEY | A long, random secret generated for production |
| DJANGO_DEBUG | 0 |
| DJANGO_ALLOWED_HOSTS | Comma-separated hostnames for the API deployment, without scheme or path |
| CORS_ALLOWED_ORIGINS | Comma-separated frontend origins, including https://, with no trailing slash |
| DATABASE_URL | Neon PostgreSQL connection string; use Neon's pooled connection string for serverless requests |

For example, if the frontend and backend use the default Vercel hostnames:

~~~env
DJANGO_ALLOWED_HOSTS=housemates-api.vercel.app
CORS_ALLOWED_ORIGINS=https://housemates-web.vercel.app
DJANGO_DEBUG=0
~~~

Replace these example hostnames with the actual assigned deployment domains. If you add custom domains, include the API hostname in DJANGO_ALLOWED_HOSTS and the frontend origin in CORS_ALLOWED_ORIGINS.

Do not put DATABASE_URL or DJANGO_SECRET_KEY in the frontend project. Do not use a broad wildcard CORS policy for all Vercel previews. Add the exact preview origin when you need to test a preview frontend against the API.

## 3. Neon database and migrations

The backend already reads DATABASE_URL through dj-database-url and falls back to SQLite when the variable is absent. Keep the Neon connection string on the backend Vercel project only.

The initial migrations for the four Django apps are committed. Apply them once to the Neon database before sending production traffic:

~~~bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Make sure DATABASE_URL points to the Neon database before running this.
python manage.py migrate
~~~

You can pull the backend project's Vercel environment values into a local backend/.env.local file with the Vercel CLI while inside the backend project directory:

~~~bash
vercel env pull .env.local
python manage.py migrate
~~~

The Django settings load .env.local as well as .env for this workflow. Both files are ignored by Git. Treat the pulled file as a secret.

Do not run migrate from each serverless request or as an unconditional build step. Run migrations as a controlled release operation. Take a database backup before applying future schema changes to an existing production dataset.

After migration, create the initial moderator/admin account from a trusted local environment using the same production database connection:

~~~bash
python manage.py createsuperuser
~~~

## 4. Deployment smoke tests

After both projects have deployed:

1. Open https://<your-api-host>/api/health/; it should return JSON with status set to ok.
2. Open the frontend deployment and check the browser Network panel. API calls should target VITE_API_URL, not localhost.
3. Test one CORS preflight and a normal request from the exact deployed frontend origin.
4. Test signup, login, token refresh, public listing search, listing detail, housemate matching, enquiry creation and viewing requests.
5. Open /admin/ on the API host and confirm its CSS/JavaScript assets load from /static/.
6. Confirm that data created through the API remains available after a new deployment.

## Runtime considerations

- Vercel runs the Django application as a request-driven Python Function. The MVP's current synchronous WSGI API is suitable for this deployment model.
- Do not store uploaded files on the function's local filesystem. The MVP currently uses externally hosted listing photo URLs; configure durable object storage before implementing user uploads.
- The current MVP does not include a persistent Celery worker, scheduled background worker or WebSocket server.
- Vercel automatically serves collected Django static files through its CDN. The backend keeps STATIC_ROOT configured and uses an absolute /static/ URL prefix.

This deployment guide prepares the application for staging. Complete security, backup/restore, monitoring, privacy and operational checks before accepting real users.
