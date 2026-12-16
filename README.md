# 🛒 Full Stack E-Commerce Web Application

A full-stack E-Commerce Web Application developed using **React.js** for the frontend and **Java Spring Boot** for the backend. The application follows a client-server architecture, with REST APIs connecting the frontend and backend, and PostgreSQL managing application data.

## 🚀 Tech Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Vite

### Backend
- Java 21
- Spring Boot
- Spring MVC
- RESTful APIs
- Maven

### Database
- PostgreSQL

### Tools & Development
- IntelliJ IDEA
- Visual Studio Code
- Postman (REST API Testing)
- Git & GitHub

## 📁 Project Structure

```text
ecommerce-web-app/
│
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── ...
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sanal03/ecommerce-web-app.git
cd ecommerce-web-app
```

### 2. Run the Backend (Spring Boot)

```bash
cd backend
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The backend runs on the configured port (default: `8080`).

### 3. Run the Frontend (React)

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local development URL displayed in your terminal.

## 🗄️ Database Configuration

- PostgreSQL is used for database management.
- Configure database connection properties in `backend/src/main/resources/application.properties`.
- Ensure PostgreSQL is running and the required database is created.
- Keep database credentials in local configuration and never expose sensitive information on GitHub.

## 🧪 API Testing

Postman is used to test backend REST API endpoints and verify API responses during development.

## 🛠️ Development Status

This project is currently under development. Additional features, improvements, and enhancements will be introduced as development progresses.

## 👨‍💻 Author

**Sanal Nazareth**

GitHub: [@sanal03](https://github.com/sanal03)

---

⭐ Feel free to explore the repository and follow the project's development!
