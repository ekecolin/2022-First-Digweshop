# Digweshop: Full-Stack E-Commerce Store

My first full-stack web application (2022): an online store with user accounts, a shopping basket, checkout and order history, plus a REST API so a separate frontend can use the same data.

## Features

- Product catalogue with individual product pages
- User registration and login
- Add to basket, remove items, and checkout with an order form
- Order history for each user
- **REST API** for registration, basket and checkout, secured with JWT authentication
- Django admin for managing products and orders

## How it's built

| Part | Technology |
|---|---|
| Backend | Python, Django, Django REST Framework, Simple JWT, SQLite |
| Website | Django templates, HTML, CSS |
| Separate frontend | Node.js, Express (in [`frontend/`](frontend)) |

## Running locally

```bash
cd backend
pip install django djangorestframework djangorestframework-simplejwt
python manage.py migrate
python manage.py runserver
```


## Author

Built by **Colin Ekedigwe**: [LinkedIn](https://linkedin.com/in/colin-ekedigwe) · [GitHub](https://github.com/ekecolin)
