# Django CRM (Simple)

A simple, educational CRM built with Django.

## Features
- User authentication (register/login/logout)
- Flash messages
- Bootstrap-based templates
- CRUD for customer **Record** model
- Admin integration
- Uses **SQLite (default)** by default

## Project Structure (abridged)
```
crm_project/
  CRM Simple Django Project/
  CRM Simple Django Project/dcrm/
  CRM Simple Django Project/dcrm/dcrm/
  CRM Simple Django Project/dcrm/dcrm/__init__.py
  CRM Simple Django Project/dcrm/dcrm/asgi.py
  CRM Simple Django Project/dcrm/dcrm/settings.py
  CRM Simple Django Project/dcrm/dcrm/urls.py
  CRM Simple Django Project/dcrm/dcrm/wsgi.py
  CRM Simple Django Project/dcrm/manage.py
  CRM Simple Django Project/dcrm/mydb.py
  CRM Simple Django Project/dcrm/website/
  CRM Simple Django Project/dcrm/website/__init__.py
  CRM Simple Django Project/dcrm/website/admin.py
  CRM Simple Django Project/dcrm/website/apps.py
  CRM Simple Django Project/dcrm/website/forms.py
  CRM Simple Django Project/dcrm/website/migrations/
  CRM Simple Django Project/dcrm/website/migrations/0001_initial.py
  CRM Simple Django Project/dcrm/website/migrations/__init__.py
  CRM Simple Django Project/dcrm/website/models.py
  CRM Simple Django Project/dcrm/website/templates/
  CRM Simple Django Project/dcrm/website/templates/add_record.html
  CRM Simple Django Project/dcrm/website/templates/base.html
  CRM Simple Django Project/dcrm/website/templates/home.html
  CRM Simple Django Project/dcrm/website/templates/navbar.html
  CRM Simple Django Project/dcrm/website/templates/record.html
  CRM Simple Django Project/dcrm/website/templates/register.html
  CRM Simple Django Project/dcrm/website/templates/update_record.html
  CRM Simple Django Project/dcrm/website/tests.py
  CRM Simple Django Project/dcrm/website/urls.py
  CRM Simple Django Project/dcrm/website/views.py
  CRM Simple Django Project/virt/
  CRM Simple Django Project/virt/bin/
  CRM Simple Django Project/virt/bin/Activate.ps1
  CRM Simple Django Project/virt/bin/activate
  CRM Simple Django Project/virt/bin/activate.csh
  CRM Simple Django Project/virt/bin/activate.fish
  CRM Simple Django Project/virt/bin/django-admin
  CRM Simple Django Project/virt/bin/pip
  CRM Simple Django Project/virt/bin/pip3
  CRM Simple Django Project/virt/bin/pip3.9
  CRM Simple Django Project/virt/bin/python
  CRM Simple Django Project/virt/bin/python3
  CRM Simple Django Project/virt/bin/python3.9
  CRM Simple Django Project/virt/bin/sqlformat
  CRM Simple Django Project/virt/include/
  CRM Simple Django Project/virt/lib/
  CRM Simple Django Project/virt/lib/python3.9/
  CRM Simple Django Project/virt/lib/python3.9/site-packages/
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/__init__.py
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/_exceptions.py
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/_mysql.c
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/_mysql.cpython-39-darwin.so
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/connections.py
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/constants/
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/constants/CLIENT.py
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/constants/CR.py
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/constants/ER.py
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/constants/FIELD_TYPE.py
  CRM Simple Django Project/virt/lib/python3.9/site-packages/MySQLdb/constants/FLAG.py
... (truncated)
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
