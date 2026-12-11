# UGS – Understanding Gift Shop

A Django app for managing the Understanding Gift Shop at Lovereign Bible Church. It tracks stock, records sales and generates receipts.

## Features

- Stock management: add, view and edit items (adding and editing are limited to admins)
- Sales: enter sales, generate a receipt for each sale and print or save it
- Dashboard with current stock levels and recent sales

## Stack

Python, Django 3.0, django-filter, django-crispy-forms, Chart.js

## Running locally

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Then open http://127.0.0.1:8000. On Windows, `ugs.bat` starts the server.

The database is not included in the repository. Run `migrate` to create a new one.
