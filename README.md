<div align="center">

# 📦 Business Inventory & Billing System

**A multi-tenant Inventory Management, Invoicing, and Sales Analytics REST API built with Django & Django REST Framework.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-4.2.30-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/Django_REST_Framework-3.16.1-A30000?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![JWT](https://img.shields.io/badge/JWT-SimpleJWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://django-rest-framework-simplejwt.readthedocs.io/)

</div>

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,django,postgres,git,github" alt="Tech Stack Icons" />
</p>

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend Framework** | Django `4.2.30` | Core web framework & ORM |
| **API Layer** | Django REST Framework `3.16.1` | RESTful API views, serializers & filtering |
| **Authentication** | SimpleJWT `5.5.1` (`PyJWT`) | Stateless JWT access & refresh token auth |
| **Database** | PostgreSQL (`psycopg 3.2.13`) | Primary relational database |
| **Filtering** | `django-filter 25.1` | Query parameter filtering & search |
| **Print / PDF** | Django Templates & `WeasyPrint 66.0` | Print-optimized invoice rendering (`Save as PDF`) |
| **Media / Utils** | `Pillow 11.3.0` | Image processing support |

---

## ✨ Key Features

- **🏢 Multi-Tenant Architecture**: Every `Customer`, `Category`, `Product`, `Invoice`, and `User` is scoped to a `Company`, ensuring strict data isolation between businesses.
- **🔐 Role-Based Access Control (RBAC)**: Custom `User` model supporting `admin`, `manager`, and `staff` roles with JWT authentication (`Bearer` header + `?token=` query parameter support for printable views).
- **📦 Inventory & Category Management**:
  - Hierarchical product categories with parent/subcategory support.
  - Product tracking with unique SKU, pricing, and stock quantity.
  - Customer directory with search support (`?search=`).
- **🧾 Billing & Printable Invoices**:
  - Create and manage invoices with line items (`InvoiceItem`) and status tracking (`draft`, `paid`, `cancelled`).
  - Automatic invoice total and line-item subtotal calculation.
  - Print-ready HTML invoice page (`/api/billing/invoices/<id>/print/`) optimized for browser `Save as PDF`.
- **📊 Dashboard & Sales Reports**:
  - Real-time dashboard summary with total invoices, paid revenue, status breakdown, and low-stock product alerts (`stock_quantity <= 5`).
  - Dedicated sales reporting endpoint.

---

##  Getting Started (Run Locally)

### 1. Prerequisites
- **Python 3.10+**
- **PostgreSQL** (running on `localhost:5432`)

### 2. Clone & Create Virtual Environment
```bash
# Navigate into the project directory
cd Business-Inventory-Batch-11-main

# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# On macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure PostgreSQL Database
Create a PostgreSQL database matching `core/settings.py` (or update `DATABASES` in `core/settings.py` with your own credentials):
- **Database Name**: `Inventory`
- **User**: `postgres`
- **Password**: `pgadmin`
- **Host / Port**: `localhost:5432`

> **Tip (Quick Local Test with SQLite):** If you don't have PostgreSQL installed, you can temporarily change `DATABASES` in `core/settings.py` to:
> ```python
> DATABASES = {
>     'default': {
>         'ENGINE': 'django.db.backends.sqlite3',
>         'NAME': BASE_DIR / 'db.sqlite3',
>     }
> }
> ```

### 5. Run Migrations & Create Superuser
```bash
python manage.py migrate
python manage.py createsuperuser
```

### 6. Start the Development Server
```bash
python manage.py runserver
```

Once running, open your browser:
- **Django Admin Panel**: [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)
- **Printable Invoice View**: `http://127.0.0.1:8000/api/billing/invoices/<id>/print/?token=<your_access_token>` (add `&auto=0` to disable auto-print dialog)

---

## 📡 API Endpoints

### 🔑 Authentication
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/token/` | Obtain JWT access & refresh tokens |
| `POST` | `/api/token/refresh/` | Refresh an expired access token |

### 👥 Accounts (`/api/accounts/`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET`, `POST` | `/api/accounts/users/` | List or create users |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/accounts/users/<id>/` | Retrieve, update, or delete a user |
| `GET`, `POST` | `/api/accounts/companies/` | List or create companies |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/accounts/companies/<id>/` | Retrieve, update, or delete a company |

### 📦 Inventory (`/api/inventory/`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET`, `POST` | `/api/inventory/customers/` | List (supports `?search=`) or create customers |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/inventory/customers/<id>/` | Retrieve, update, or delete a customer |
| `GET`, `POST` | `/api/inventory/categories/` | List or create categories |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/inventory/categories/<id>/` | Retrieve, update, or delete a category |
| `GET`, `POST` | `/api/inventory/products/` | List or create products |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/inventory/products/<id>/` | Retrieve, update, or delete a product |

### 🧾 Billing & Reports (`/api/billing/`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET`, `POST` | `/api/billing/invoices/` | List or create invoices |
| `GET`, `PUT`, `PATCH`, `DELETE` | `/api/billing/invoices/<id>/` | Retrieve, update, or delete an invoice |
| `GET` | `/api/billing/invoices/<id>/print/` | Render printable HTML invoice (`?token=...`) |
| `GET` | `/api/billing/dashboard/summary/` | Revenue, invoice counts & low-stock alerts |
| `GET` | `/api/billing/reports/sales/` | Sales report data |
