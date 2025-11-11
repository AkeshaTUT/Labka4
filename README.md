# Liquid Glass Notes (Django)

Lightweight Django notes app with a "liquid glass" UI. Supports user registration, login, and per-user notes (create/read/update/delete).

Quick start (Windows PowerShell):

1. Create and activate a virtual environment

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
```

2. Install dependencies

```powershell
pip install -r requirements.txt
```

3. Run migrations and create a superuser

```powershell
python manage.py migrate; python manage.py createsuperuser
```

4. Start the dev server

```powershell
python manage.py runserver
```

Open http://127.0.0.1:8000/ to view the app. Login at /accounts/login/ or register at /register/.

Notes:
- This is a minimal scaffold. Change SECRET_KEY in `project/settings.py` for production.
- Database: SQLite by default (`db.sqlite3`).
