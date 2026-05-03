# 🚀 DRF Backend System

A modular backend system built using Django REST Framework, designed to demonstrate scalable API architecture, role-based access control, and real-time communication.

---

## 🧠 Project Overview

This project is structured as a single Django project with multiple independent apps, following a modular and reusable architecture:

* **Authentication** → JWT-based authentication with role-based access control
* **Products** → E-commerce style product and category management system
* **Books** → Library-style system for managing books, authors, and publishers

The system is designed to simulate real-world backend development practices, focusing on scalability, separation of concerns, and API design.

---

## 🔑 Key Features

* JWT Authentication (login, registration, token handling)
* Role-Based Access Control (RBAC)
* Modular multi-app architecture
* Filtering, search, and ordering across APIs
* Custom pagination implementation
* Real-time notifications using WebSockets
* PostgreSQL database integration
* Docker setup (basic configuration)
* Postman collection for API testing

---

## ⚡ Real-Time Features

* WebSocket-based notification system
* Token-based connection authentication
* Role-restricted access (admin-specific notifications)
* Group-based message broadcasting

---

## 🛠️ Tech Stack

* **Backend:** Django, Django REST Framework
* **Database:** PostgreSQL
* **Authentication:** JWT (SimpleJWT)
* **Real-Time:** Django Channels (WebSockets)
* **Containerization:** Docker (basic setup)
* **API Testing:** Postman

---

## 📂 Project Structure

```
core/
 ├── authentication/
 ├── products/
 ├── books/
 ├── core/        # main Django configuration
 ├── manage.py
 ├── requirements/
 └── dockerfiles/
```

---

## ⚙️ Environment Configuration

Create a `.env` file in the root directory using the `.env.example` file.
---

## 📮 API Testing

A Postman collection is included to test all available endpoints and workflows.

---

## 🎯 Purpose

This project focuses on backend system design using Django REST Framework, emphasizing modular architecture, reusable components, and scalable API development rather than building a production-ready application.

---

## 🔮 Future Improvements

* Refactor shared logic into common modules to reduce redundancy
* Improve validation and error handling for better UX
* Production-ready Docker setup
* Add API documentation (Swagger/OpenAPI)
* Implement caching (Redis)
* Enhance security and performance optimizations
