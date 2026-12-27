# Welcome to Django! GhostPost
Harness the power of django and the internet to Boast or Roast anyone or anything with complete anonymity. Did you love that chick-flick but afraid your bros would grill you for it? Do you secretly hate guac and fear being banished to guacless northern nation beyond the Niagra? Did someone surprise you with an act of kindness or you witness someone trash talking the glorious CyberTruck and wish repentance on them. Now you can let people know. It's kind of like reddit but for annonymous gossiping!

### Completed by
Kash Farhadi

## Run it

Set `DJANGO_SECRET_KEY` before running Django. The command below generates a
local key for this shell session. A new key invalidates existing signed sessions.
For deployment, supply a separate, persistent random key from your secret
manager. Use the same key across workers and never reuse a key from Git history.
Needs Python 3.13 and [Pipenv](https://pipenv.pypa.io/).

```sh
pipenv sync --dev
export DJANGO_SECRET_KEY="$(pipenv run python -c 'import secrets; print(secrets.token_urlsafe(64))')"
pipenv run python manage.py migrate
pipenv run python manage.py createsuperuser
pipenv run python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin page: http://127.0.0.1:8000/admin/). For local use only: `DEBUG` is on and the secret key is in the repository.

- No database is committed; `migrate` creates an empty `db.sqlite3`.
- Pages load Bootstrap and jQuery from public CDNs.
