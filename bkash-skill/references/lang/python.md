# Python (Django, FastAPI, Flask)
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- Port: `typing.Protocol` or `abc.ABC`; Django app `payments` with `gateways/bkash.py`.
- HTTP: `httpx.Client(timeout=30)` / `requests` with `timeout=30`.
- Money: `Decimal` everywhere, `DecimalField(max_digits=14, decimal_places=2)`; never float.
- Locking: Django `transaction.atomic()` + `select_for_update()`, or `filter(id=…, status='REDIRECTED').update(...)` returns count; SQLAlchemy `with_for_update()`.
- Token cache/lock: `django-redis` cache + `cache.lock()`, or redis-py `Lock`.
- Jobs: Celery beat / RQ scheduler / APScheduler.
