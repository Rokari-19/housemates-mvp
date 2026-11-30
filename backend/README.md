# Housemates Django API

## Quickstart

    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt
    cp .env.example .env
    python manage.py migrate
    python manage.py createsuperuser
    python manage.py runserver

The API is served from /api/; Django Admin is at /admin/.

## Apps

- accounts: custom user roles, JWT login/signup and seeker profiles
- housing: listings, hostel metadata, listing photos, enquiries, viewing requests and verification evidence
- matching: explainable rules-based matches and consent-based introductions
- safety: user blocks and safety reports

Provider listings are created in review status and are not returned to anonymous search until a staff moderator changes them to active. Moderators can add itemised verification checks through Django Admin.

## Deployment

The backend is configured for Vercel's native Django runtime.

- Create a separate Vercel project from this repository with backend/ as its Root Directory.
- Vercel detects manage.py, reads WSGI_APPLICATION from config/settings.py, installs requirements.txt, and runs collectstatic because STATIC_ROOT is configured.
- Python is pinned to 3.12 in .python-version.
- Do not add a custom Gunicorn start command or run migrations as part of every build.

Set these environment variables in the backend Vercel project: DJANGO_SECRET_KEY, DJANGO_DEBUG=0, DJANGO_ALLOWED_HOSTS, CORS_ALLOWED_ORIGINS, and the Neon PostgreSQL DATABASE_URL. Use Neon's pooled connection string for serverless requests. Keep database credentials in the backend project only.

Run committed migrations against the production database as a controlled, one-off operation before sending traffic:

    python manage.py migrate

See the repository's DEPLOYMENT.md for the complete two-project Vercel setup and environment-variable examples.

No payments, escrow or lending functionality is included.
