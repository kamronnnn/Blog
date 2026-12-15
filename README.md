# Blog

A Django REST Framework blogging API with JWT authentication and Swagger/Redoc docs, built as part of a Python/Django learning course.

## About this project
`Blog` is a backend API for managing authors, blog posts, and comments. It was created as a course exercise ("9-dars project") to practice Django REST Framework (DRF), JWT authentication, and API documentation. Preserved as part of my learning journey.

This project is not intended as a production product.

## Tech stack
- Python
- Django
- Django REST Framework (DRF)
- djangorestframework-simplejwt (JWT)
- drf-yasg (Swagger / Redoc API docs)
- SQLite (development database)

## Models
- `Author` — blog author
- `Blog` — blog post (linked to an author)
- `Comment` — comment on a post

## Authentication
JWT token endpoints are included:
- `POST /api/token/` — obtain access/refresh token
- `POST /api/token/refresh/` — refresh access token

## API documentation
Swagger UI and Redoc are configured (`/swagger/`, `/redoc/`).

API routes are mounted under `api/v1/`.

## Getting started
The project code lives inside the `9-dars/project/` folder.

```bash
git clone https://github.com/kamronnnn/Blog.git
cd Blog
cd "9-dars/project"

python -m venv venv
source venv/bin/activate
pip install django djangorestframework djangorestframework-simplejwt drf-yasg
python manage.py migrate
python manage.py runserver
```

> Note: single-commit course snapshot; no `requirements.txt` or `.gitignore` included. Install dependencies manually.

---
*Learning project — part of a Python/Django backend progression. Original repository name preserved.*