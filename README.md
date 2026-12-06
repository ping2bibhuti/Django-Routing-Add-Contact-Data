# Django Project

## Project Overview

This project is a Django web application with multiple pages connected through Django URL routing and template navigation. It also includes a Contact page that accepts user details and saves submitted contact records in an SQLite database.

## Technologies Used

- Python
- Django
- SQLite3
- HTML5
- CSS3
- Bootstrap (if used in the project)

## Features

- **Home page** – Displays the main landing page.
- **About page** – Displays information about the project or organization.
- **Services page** – Displays the services offered.
- **Contact page** – Provides a form for users to submit contact details.
- **Page navigation** – Navigation links connect the Home, About, Services, and Contact pages using Django URL routing.
- **SQLite database** – Contact form submissions are stored in the project's SQLite database.

## Project Structure

```text
DjangoProject/
├── DjangoProject/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── myapp/
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── static/
├── templates/
│   ├── about.html
│   ├── base.html
│   ├── contact.html
│   ├── index.html
│   └── services.html
├── db.sqlite3
├── manage.py
├── README.md
└── .gitignore
```

## Page Navigation and URL Routing

The application uses Django URL patterns to map page URLs to view functions. The navigation menu in the shared `base.html` template can link to the named URL patterns for the Home, About, Services, and Contact pages.

For example, Django template links can use URL names:

```django
<a href="{% url 'home' %}">Home</a>
<a href="{% url 'about' %}">About</a>
<a href="{% url 'services' %}">Services</a>
<a href="{% url 'contact' %}">Contact</a>
```

Make sure the URL names above match the names defined in `myapp/urls.py`.

## Contact Form and SQLite Database

The Contact page contains a form. When a user submits the form, Django processes the request and saves the submitted contact information using the application's model and SQLite database.

After changing or creating a model, run:

```bash
python manage.py makemigrations
python manage.py migrate
```

## Setup and Run

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd DjangoProject
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with your GitHub repository URL.

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 4. Install Django

```bash
python -m pip install django
```

If a `requirements.txt` file is included in the repository, install all dependencies instead:

```bash
pip install -r requirements.txt
```

### 5. Apply database migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

### 7. Open the application

Visit:

```text
http://127.0.0.1:8000/
```

## GitHub Notes

- Do not commit your virtual environment (`venv/` or `myenv/`).
- Do not commit Python cache files.
- Keep secret keys and environment-specific credentials out of GitHub.
- The SQLite database is ignored by the included `.gitignore`. If you intentionally want to share a development database, review the `.gitignore` entry and remove that rule before committing.

## Author

Bibhuti Bhusan Choudhury
