# FastAPI Product Inventory App

A beginner-friendly full-stack product inventory project built while learning **FastAPI**. The project demonstrates how a Python API, a relational database layer, and a React frontend can work together to create a simple CRUD application.

## About This Project

This repository is part of my FastAPI learning journey. The goal is to understand the core building blocks of modern backend development, including API routing, request validation, database models, dependency injection, and frontend-backend communication.

The app currently manages products with fields such as name, description, price, and quantity. It includes a FastAPI backend, SQLAlchemy database integration, and a React interface for viewing, creating, updating, searching, sorting, and deleting products.

## Features

- FastAPI backend with REST-style endpoints
- Pydantic models for request validation
- SQLAlchemy ORM models for database tables
- PostgreSQL database connection
- React frontend for product management
- Axios-based API communication
- Product search and sorting in the UI
- CORS configuration for local frontend development

## Tech Stack

**Backend**

- Python
- FastAPI
- SQLAlchemy
- Pydantic
- PostgreSQL
- Uvicorn

**Frontend**

- React
- Axios
- CSS

## Project Structure

```text
.
+-- main.py                  # FastAPI application and API routes
+-- models.py                # Pydantic request/response models
+-- database.py              # Database engine and session setup
+-- database_models.py       # SQLAlchemy database models
+-- frontend/
|   +-- public/
|   +-- src/
|   |   +-- App.js           # Main React app
|   |   +-- App.css
|   |   +-- TaglineSection.js
|   |   +-- TaglineSection.css
|   +-- package.json
+-- README.md
```

## API Endpoints

| Method   | Endpoint            | Description                |
| -------- | ------------------- | -------------------------- |
| `GET`    | `/`                 | Welcome route              |
| `GET`    | `/products`         | Get all products           |
| `GET`    | `/product/{id}`     | Get a product by ID        |
| `POST`   | `/products`         | Add a new product          |
| `PUT`    | `/products/{id}`    | Update an existing product |
| `DELETE` | `/products?id={id}` | Delete a product by ID     |

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd FastAPI
```

### 2. Create and Activate a Virtual Environment

```bash
python -m venv myenv
myenv\Scripts\activate
```

### 3. Install Backend Dependencies

```bash
pip install fastapi uvicorn sqlalchemy psycopg2-binary pydantic
```

### 4. Configure PostgreSQL

Create a PostgreSQL database, then update the connection string in `database.py` if your username, password, host, port, or database name is different.

### 5. Run the Backend

```bash
uvicorn main:app --reload
```

The API will run at:

```text
http://localhost:8000
```

FastAPI interactive documentation will be available at:

```text
http://localhost:8000/docs
```

### 6. Run the Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

The React app will run at:

```text
http://localhost:3000
```

## Learning Goals

Through this project, I am practicing:

- Creating APIs with FastAPI
- Structuring Python backend files
- Using Pydantic for data validation
- Connecting FastAPI with PostgreSQL using SQLAlchemy
- Performing CRUD operations
- Connecting a React frontend to a backend API
- Handling local development with CORS

## Future Improvements

- Add better error handling with HTTP status codes
- Move database credentials into environment variables
- Add a `requirements.txt` file
- Improve API response models
- Add automated backend tests
- Align frontend delete requests with the backend delete route
- Add authentication and authorization

## Status

This project is actively evolving as I continue learning FastAPI and full-stack development.
