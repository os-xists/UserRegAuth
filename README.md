# User Registration and Authentication API

A FastAPI application with MySQL persistence for product management and simple user registration, login, and password updates.

## Features

- Product CRUD operations with category filtering and pagination
- User registration with bcrypt password hashing
- Login with password verification
- Password updates
- Automatic database table creation at startup
- Interactive API documentation through Swagger UI

## Tech Stack

- Python 3
- FastAPI
- SQLAlchemy
- PyMySQL
- bcrypt
- Pydantic
- Uvicorn

## Database Setup

Create a MySQL database named `naija_backend` and ensure the MySQL server is running.

The database connection is configured in `database.py`:

```python
mysql+pymysql://root:123456@localhost:3306/naija_backend
```

Replace the username, password, host, port, or database name if needed. Do not commit real database credentials; use environment variables or a secrets manager for deployed applications.

## Installation

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install the required packages:

```bash
python -m pip install fastapi sqlalchemy pymysql bcrypt "uvicorn[standard]" pydantic
```

## Run the Application

From the project directory:

```bash
uvicorn main:app --reload
```

Open:

- API: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs
- OpenAPI schema: http://127.0.0.1:8000/openapi.json

## API Overview

### Products

- `GET /products` - List products
- `GET /products/{product_id}` - Get a product
- `POST /products` - Create a product
- `PUT /products/{product_id}` - Update a product
- `DELETE /products/{product_id}` - Delete a product

### Users

- `POST /register` - Register a user
- `POST /login` - Log in and receive a token response
- `POST /users/{user_id}/password` - Change a user's password

## Example Requests

Register a user:

```json
POST /register
{
  "name": "Ada Lovelace",
  "email": "ada@example.com",
  "password": "secure-password"
}
```

Log in:

```json
POST /login
{
  "email": "ada@example.com",
  "password": "secure-password"
}
```

Update a password:

```json
POST /users/1/password
{
  "old_password": "secure-password",
  "new_password": "new-secure-password"
}
```
