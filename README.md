# Journal Record

A small Django app for keeping a journal organized by topics. Create an account,
add topics, and write or edit entries under each topic. Each user's topics are
private to that account.

## Requirements

- Python 3.10 or newer
- pip

The project dependencies are pinned in `requirements.txt`.

## Run locally

From the repository root, create and activate a virtual environment, then
install dependencies and initialize the database:

```bash
python -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open <http://127.0.0.1:8000/> in a browser. Register an account to create
topics and journal entries. The project uses SQLite by default and creates
`db.sqlite3` in the repository root when migrations are applied.

## Useful commands

```bash
python manage.py test
python manage.py createsuperuser
```

The admin site is available at <http://127.0.0.1:8000/admin/> after creating a
superuser.

## Deploy

The app can run with PostgreSQL and serves its collected static files through
WhiteNoise. Configure these environment variables in the hosting environment:

- `DJANGO_DEBUG=0`
- `DJANGO_SECRET_KEY` with a newly generated secret value
- `DJANGO_ALLOWED_HOSTS` as a comma-separated list of hostnames
- `DJANGO_CSRF_TRUSTED_ORIGINS` as a comma-separated list of full origins,
  including `https://`
- `DATABASE_URL` as a PostgreSQL connection URL

Generate a secret key and store it in the hosting provider's secret manager:

```bash
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

After setting the environment variables, run the deployment setup commands
from the repository root:

```bash
python -m pip install -r requirements.txt
python manage.py check --deploy
python manage.py migrate
python manage.py collectstatic --noinput
gunicorn jr_project.wsgi:application
```

The host must provide HTTPS for production. HTTPS redirects and secure cookies
are enabled when `DJANGO_DEBUG=0`. If TLS terminates at a trusted reverse proxy,
set `DJANGO_SECURE_PROXY_SSL_HEADER=1` only when it reliably sets
`X-Forwarded-Proto: https`. `DJANGO_SECURE_SSL_REDIRECT` and
`DJANGO_SECURE_HSTS_SECONDS` can override the defaults where the hosting setup
requires it. SQLite remains the default for local development; production uses
the PostgreSQL URL supplied in `DATABASE_URL`.
