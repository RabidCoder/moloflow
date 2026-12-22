![MoloFlow · Material tracking for maintenance teams](docs/cover.png)

[Русский](README.ru.md)　 ·　 [Roadmap](docs/ROADMAP.md)　 ·　 [First issue](https://github.com/RabidCoder/moloflow/issues/1)　 ·　 [Open issues](https://github.com/RabidCoder/moloflow/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc)

# MoloFlow · Material tracking for maintenance teams

Trace each part from a spreadsheet to the machine it was used on. MoloFlow is being built for maintenance teams that need to reconcile material use at the end of each month.

> **In development** · Python · Django 5.2 · SQLite
>
> Django models, migrations and the admin interface are in place. The first milestone connects one spreadsheet import to a checked Excel report.

## Where did the 12 bearings go?

A single delivery line can cover several repairs. In the planned workflow, an engineer splits it once and checks the total before closing the month.

| Equipment | Work performed | Bearings |
| --- | --- | ---: |
| Conveyor A | Replaced worn rollers | 8 |
| Pump B | Rebuilt two assemblies | 4 |
| **Allocated** | **12 received · 0 unassigned** | **12** |

A transfer to an engineer’s custody stays separate from consumption. The monthly report should count parts when they are used.

## Inspect the Django project

Use a fresh virtual environment and a separate local database. Install the system library `libmagic` for `python-magic`. Create a local `.env` in the repository root with a private `SECRET_KEY`, `ALLOWED_HOSTS=localhost,127.0.0.1` and `DEBUG=True` for local development only.

```bash
python -m pip install -r requirements.txt
cd backend
python manage.py check
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Sign in to [Django admin](http://127.0.0.1:8000/admin/) with the account you just created.

---

[Alexander Krechetov](https://github.com/RabidCoder) · [MIT](LICENSE)
