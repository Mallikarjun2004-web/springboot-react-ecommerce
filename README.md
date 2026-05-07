# Full-Stack E-Commerce Web Application

This is a complete, production-ready full-stack e-commerce application with a Java Spring Boot backend and a React.js (Vite) frontend.

## Features

**User Features:**
- User Registration & Login with JWT Authentication
- Browse Products, filter by Category, search by Name
- View Product Details
- Shopping Cart functionality (Add, Remove, Update quantity)
- Secure Checkout (Mocked)
- Order History tracking

**Admin Features:**
- Secure Admin Dashboard
- Product Management (Add, Edit, Delete)
- View All User Orders

## Technologies Used

**Backend:**
- Java 17
- Spring Boot 3.2.x
- Spring Security + JWT
- Spring Data JPA (Hibernate)
- MySQL Database
- Maven

**Frontend:**
- React.js (Vite)
- React Router DOM
- React Bootstrap + Bootstrap 5
- Axios
- Lucide React (Icons)
- Context API for state management

## Setup Instructions

### 1. Database Setup
1. Install and start MySQL Server.
2. Create a new database named `ecommerce`:
   ```sql
   CREATE DATABASE ecommerce;
   ```
3. The backend is configured to connect to `jdbc:mysql://localhost:3306/ecommerce` with `root` / `root`. Update `backend/src/main/resources/application.properties` if your credentials differ.

### 2. Backend Setup
1. Open a terminal and navigate to the `backend` directory.
2. Run the application using Maven:
   ```bash
   ./mvnw spring-boot:run
   ```
   *(Or run `BackendApplication.java` from your IDE).*
3. The server will start on port `8080`.
4. Dummy data (Products, Admin User, Normal User) is automatically seeded into the database via `data.sql`.

### 3. Frontend Setup
1. Open a new terminal and navigate to the `frontend` directory.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. The React application will be available at `http://localhost:5173`.

### 4. Docker Setup (Bonus)
You can easily run the entire application (MySQL, Spring Boot Backend, and Nginx-served React Frontend) using Docker Compose.
1. From the root directory, ensure Docker Desktop is running.
2. Run:
   ```bash
   docker-compose up --build -d
   ```
3. The frontend will be available at `http://localhost:5173` (mapped to port 80 inside the container) and the backend at `http://localhost:8080`.

### 5. API Documentation
Swagger UI is available to explore the backend REST APIs at:
- `http://localhost:8080/swagger-ui.html`

## Default Users (Seeded)

- **Admin User**: `admin@admin.com` / `password`
- **Regular User**: `user@user.com` / `password`

## License
MIT License
