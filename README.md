# Developers Platform

A developer portfolio platform built with Django — user profiles, skills, projects, and messaging between members.

## Features

- User accounts: registration, login, profile pages
- Developer profiles with skill listings (add/edit skills from the profile)
- Projects showcase per developer
- Direct messages / inbox between users
- Account verification flow
- Django admin for managing content

## Tech

Python · Django · SQLite (database file included for local demo) · HTML templates

> Note: no pinned `requirements.txt` is in the repo — install Django to run it (below).

## Run locally

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install django

python manage.py migrate
python manage.py createsuperuser   # optional, for /admin/
python manage.py runserver      # http://127.0.0.1:8000/
```

## Project structure

```
dev_portfolio/   Project settings and root URLs
users/           Accounts, profiles, skills, messages, verification
projects/        Developer projects showcase
templates/       Shared templates
static/          Static assets
db.sqlite3       Local SQLite database
```

## License

Personal project — all rights reserved.
