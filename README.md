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

## Configuration note

The checked-in Django settings are for local development. They enable debug
mode and contain a development-only secret key; configure secure production
settings before deploying this project.
