# Daraz Clone

This is a simple full-stack e-commerce practice project built to learn how a React frontend and a Spring Boot backend work together in a real application.

The project lets users browse products, add new products, update product details, delete products, search for items, and view a basic cart/checkout flow.

---

## Tech Stack

### Frontend

- React
- Vite
- Bootstrap
- Axios
- React Router DOM

### Backend

- Java
- Spring Boot 3
- Spring Web
- Spring Data JPA
- H2 Database
- Maven

---

## Project Overview

This app is a small product management and shopping app with two main parts:

- Frontend: handles the user interface and interaction
- Backend: provides REST APIs and manages product data

The backend stores product information in an in-memory H2 database, and the frontend communicates with the API to show and manipulate product data.

---

## Features

- View all products
- Add a new product
- Update product details
- Delete a product
- Search products by keyword
- Upload and display product images
- Cart and checkout UI flow
- Simple local database setup for practice and learning

---

## Project Structure

```text
DarazClone/
├── react_frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
├── springboot_backend/
│   ├── src/
│   ├── pom.xml
│   ├── mvnw
│   └── mvnw.cmd
├── README.md
└── .gitignore
```

---

## Prerequisites

Before running the project, make sure you have:

- Java JDK 25 (matches the backend configuration)
- Node.js and npm
- Maven (or use the included Maven wrapper)

---

## Run the Backend

Open a terminal in the backend folder:

```bash
cd springboot_backend
```

On Windows:

```bash
./mvnw.cmd spring-boot:run
```

On macOS/Linux:

```bash
./mvnw spring-boot:run
```

The backend usually runs at:

```text
http://localhost:8080
```

API endpoints are under:

```text
http://localhost:8080/api
```

Example:

```text
http://localhost:8080/api/products
```

The H2 database console is also available at:

```text
http://localhost:8080/h2-console
```

---

## Run the Frontend

Open a terminal in the frontend folder:

```bash
cd react_frontend
npm install
npm run dev
```

The frontend usually runs at:

```text
http://localhost:5173
```

---

## Notes

- This project is intended as a learning project for full-stack development.
- It is not a production-ready e-commerce app, but it demonstrates how frontend and backend systems can connect.
- The backend uses an H2 in-memory database, so data resets when the app restarts.

---

## GitHub Push Steps

If you want to push this project to GitHub, run:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-github-repository-url>
git push -u origin main
```

---

## Future Improvements

This project could be extended with:

- user authentication and login
- persistent database using MySQL or PostgreSQL
- product categories and filters
- order history
- payment integration
- unit and integration tests
- deployment to a cloud platform

---

## Summary

Daraz Clone is a beginner-friendly full-stack application that combines React and Spring Boot to build a basic product management and shopping experience. It is a great project for practicing API development, frontend routing, CRUD operations, and deployment basics.
