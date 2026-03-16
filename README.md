# E-commerce Website API

A modern E-commerce backend built with Django and Django REST Framework.

## 🚀 Tech Stack

- **Framework**: Django 4.2+
- **API**: Django REST Framework
- **Authentication**: JWT (Simple JWT)
- **Database**: SQLite (Development)

## 🛠️ Setup Instructions

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd "E-commerce Website"
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Migrations**:
   ```bash
   python manage.py migrate
   ```

4. **Start the Development Server**:
   ```bash
   python manage.py runserver
   ```

## 📍 API Endpoints

The API is accessible at `http://127.0.0.1:8000/api/`.

| Endpoint | Description |
| --- | --- |
| `/admin/` | Django Admin Panel |
| `/api/auth/token/` | Obtain JWT Token |
| `/api/auth/token/refresh/` | Refresh JWT Token |
| `/api/accounts/` | User Account Management |
| `/api/products/` | Product Catalog |
| `/api/cart/` | Shopping Cart |
| `/api/orders/` | Order Processing |

## 🔑 Default Credentials (Development)

A superuser has been created for testing purposes:

- **Username**: `admin`
- **Password**: `admin123`

## 📦 Project Structure

```text
.
├── accounts/      # User management
├── cart/          # Shopping cart logic
├── ecommerce/     # Project settings
├── orders/        # Order management
├── products/      # Product catalog
└── manage.py      # Django management script
```
