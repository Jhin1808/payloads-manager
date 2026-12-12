# Payloads Manager

A Django application for tracking aircraft interior parts and the engineering work linked to them. Start with a part number to see its tasks, or use the dashboard to find work coming due across all parts.

## Walkthrough

1. Create a part in Django admin.
2. Select it in the parts list and add a high-priority work item due tomorrow.
3. Open the dashboard. The new task should appear in the high-priority count and the upcoming work list.
4. Follow the part link to see its work items ordered by due date.

The dashboard includes today through seven days from today. Its high-priority count covers all dates. The public interface supports viewing parts and adding work items. Administrative edits happen in Django admin.

## Run locally

Use a Python version compatible with Django 6 and a local virtual environment.

```sh
git clone https://github.com/Jhin1808/payloads-manager.git
cd payloads-manager
python -m venv .venv
```

Activate with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash.

```sh
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open [the parts list](http://127.0.0.1:8000/) or [Django admin](http://127.0.0.1:8000/admin/).

## Code guide

- [Models](payloads/models.py) define parts and work items.
- [Forms](payloads/forms.py) validate work item submissions.
- [Views](payloads/views.py) attach new work items to the selected part and calculate dashboard totals.
