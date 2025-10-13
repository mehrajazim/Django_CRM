# Django CRM (Simple)

A simple, educational CRM built with Django.

## Features
- User authentication (register/login/logout)
- Flash messages
- Bootstrap-based templates
- CRUD for customer **Record** model
- Admin integration
- Uses **SQLite (default)** by default

[![Watch the demo](https://img.youtube.com/vi/dQw4w9WgXcQ/0.jpg)](https://youtu.be/KZn4ume3zZk)



```

```

## Django Apps
- `admin`
- `auth`
- `base`
- `contenttypes`
- `flatpages`
- `forms`
- `operations`
- `oracle`
- `postgis`
- `redirects`
- `requests`
- `sessions`
- `sites`
- `spatialite`
- `utils`
- `website`

## Quickstart
```bash
git clone https://github.com/mehrajazim/Django_CRM.git
cd crm_project
python -m venv .venv
source .venv/bin/activate   # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Configuration
- `DEBUG`: default `True` in settings.
- `ALLOWED_HOSTS`: []
- Database engine: `django.db.backends.sqlite3` (SQLite (default))

### Environment variables (suggested)
```
SECRET_KEY=change-me
DEBUG=1
ALLOWED_HOSTS=127.0.0.1,localhost
# DATABASE_URL=postgres://user:pass@localhost:5432/dbname
```

## Common Commands
```bash
python manage.py makemigrations
python manage.py migrate
python manage.py test
python manage.py collectstatic
```

## Admin
- Visit `/admin/` and log in with your superuser.
- Register models in `admin.py` to manage them.

## Development Tips
- Use django-debug-toolbar in dev.
- Keep secrets out of source control.
- Prefer reverse() and the {% raw %}{% url %}{% endraw %} tag over hard-coded URLs.

## Requirements (snippet)
```
See requirements.txt
```

## Roadmap Ideas
- Search & filters
- CSV import/export
- Tagging & simple analytics
- Teams/permissions
- API endpoints (DRF)

---
_Auto-generated based on the repository contents in `crm_project`. Adjust for your exact setup._
