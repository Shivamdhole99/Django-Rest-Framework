# 📚 Django REST Framework - Book CRUD API

## 🚀 Project Overview

This project is a **RESTful API** developed using **Django** and **Django REST Framework (DRF)**.
It provides complete **CRUD (Create, Read, Update, Delete)** operations for managing book records through API endpoints.

The API allows users to:

* Add new books
* View all books
* Retrieve a specific book
* Update book details
* Delete books

---

## 🛠️ Technologies Used

* Python 3.x
* Django
* Django REST Framework
* SQLite Database
* REST API Architecture

---

## 📂 Project Structure

```
Rest Framework/
│
├── api_project/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── myapp/
│   ├── models.py
│   ├── serializers.py
│   ├── views.py
│   ├── urls.py
│   └── migrations/
│
├── db.sqlite3
├── manage.py
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate environment:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / Mac**

```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install django djangorestframework
```

---

### 4️⃣ Apply Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

### 5️⃣ Run Development Server

```bash
python manage.py runserver
```

Server will start at:

```
http://127.0.0.1:8000/
```

---

## 🌐 API Endpoints

Base URL:

```
http://127.0.0.1:8000/api/
```

| Method | Endpoint           | Description     |
| ------ | ------------------ | --------------- |
| GET    | `/api/books/`      | Get all books   |
| POST   | `/api/books/`      | Create new book |
| GET    | `/api/books/{id}/` | Retrieve book   |
| PUT    | `/api/books/{id}/` | Update book     |
| DELETE | `/api/books/{id}/` | Delete book     |

---

## 📌 Example JSON Request

### ➕ Create Book (POST)

```json
{
  "title": "Python Programming",
  "author": "Guido van Rossum"
}
```

---

## ✅ Features

* RESTful API design
* Django ModelViewSet implementation
* Automatic URL routing using DRF Router
* SQLite database integration
* Browser-based API testing interface

---

## 🧠 Model Used

### Book Model

```python
class Book(models.Model):
    title = models.CharField(max_length=100)
    author = models.CharField(max_length=100)
```

---

## 🧪 API Testing

You can test APIs using:

* Django REST Framework Browser
* Postman
* Thunder Client (VS Code Extension)

---

## 👨‍💻 Author

**Shivam Dhole**
Bachelor of Engineering – Artificial Intelligence & Machine Learning

---

## 📄 License

This project is created for educational and learning purposes.
