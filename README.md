# 💰 Finance Backend

A robust RESTful backend API for managing personal or organizational finances, built with **Spring Boot 4.x**, **Spring Security**, **JWT Authentication**, and **PostgreSQL**. The system supports role-based access control with three distinct roles — **Admin**, **Analyst**, and **Viewer** — enabling granular permission management across transactions and dashboard analytics.

---

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
    - [1. Clone the Repository](#1-clone-the-repository)
    - [2. Configure the Database](#2-configure-the-database)
    - [3. Configure Application Properties](#3-configure-application-properties)
    - [4. Build & Run the Application](#4-build--run-the-application)
- [API Documentation (Swagger)](#api-documentation-swagger)
- [API Endpoints](#api-endpoints)
    - [Auth Endpoints](#auth-endpoints)
    - [Transaction Endpoints](#transaction-endpoints)
    - [User Endpoints](#user-endpoints)
    - [Dashboard Endpoints](#dashboard-endpoints)
- [Role-Based Access Control](#role-based-access-control)
- [Authentication Flow](#authentication-flow)
- [Data Models](#data-models)
- [Environment Variables Reference](#environment-variables-reference)
- [Testing the API](#testing-the-api)

---

## ✨ Features

- **JWT-based stateless authentication** — secure login and registration
- **Role-Based Access Control (RBAC)** — Admin, Analyst, and Viewer roles
- **Transaction Management** — create, read, update, delete financial transactions (INCOME / EXPENSE)
- **Advanced Filtering** — filter transactions by category, type, and date
- **Pagination** — all list endpoints support page/size parameters
- **Dashboard Analytics** — summary, monthly, yearly, and category-wise breakdowns
- **User Management** — admins can view, update roles, and change user status
- **Global Exception Handling** — consistent error response structure
- **Input Validation** — request body validation with meaningful error messages
- **BCrypt Password Encoding** — secure password storage

---

## 🛠 Tech Stack

| Technology              | Version     | Purpose                         |
|-------------------------|-------------|---------------------------------|
| Java                    | 21          | Programming Language            |
| Spring Boot             | 4.0.5       | Application Framework           |
| Spring Security         | (included)  | Authentication & Authorization  |
| Spring Data JPA         | (included)  | ORM / Database Interaction      |
| PostgreSQL              | Latest      | Relational Database             |
| JWT (jjwt)              | 0.12.5      | Token-based Authentication      |
| Lombok                  | (included)  | Boilerplate Reduction           |
| SpringDoc OpenAPI       | 3.0.2       | Swagger UI & API Docs           |
| Maven                   | Wrapper     | Build Tool                      |

---

## 📁 Project Structure

```
FinanceBackend/
├── src/
│   └── main/
│       ├── java/com/spring/financebackend/
│       │   ├── config/
│       │   │   └── SecurityConfig.java          # Spring Security & CORS configuration
│       │   ├── controller/
│       │   │   ├── AuthController.java           # Register & Login endpoints
│       │   │   ├── TransactionController.java    # CRUD for transactions
│       │   │   ├── UserController.java           # User management endpoints
│       │   │   └── DashboardController.java      # Analytics & summary endpoints
│       │   ├── entity/
│       │   │   ├── User.java                     # User JPA entity
│       │   │   ├── Transaction.java              # Transaction JPA entity
│       │   │   ├── Role.java                     # Enum: ROLE_ADMIN, ROLE_ANALYST, ROLE_VIEWER
│       │   │   ├── TransactionType.java          # Enum: INCOME, EXPENSE
│       │   │   └── UserStatus.java               # Enum: ACTIVE, INACTIVE
│       │   ├── exceptions/
│       │   │   ├── APIException.java
│       │   │   ├── GlobalExceptionHandler.java   # Centralized exception handling
│       │   │   └── ResourceNotFoundException.java
│       │   ├── payload/                          # DTOs (Request & Response classes)
│       │   │   ├── LoginRequest.java
│       │   │   ├── SignupRequest.java
│       │   │   ├── AuthResponse.java
│       │   │   ├── CreateTransactionRequest.java
│       │   │   ├── TransactionResponse.java
│       │   │   ├── TransactionResponseFilter.java
│       │   │   ├── UserResponse.java
│       │   │   ├── UpdateRoleRequest.java
│       │   │   ├── UpdateStatus.java
│       │   │   ├── DashboardSummaryResponse.java
│       │   │   ├── CategorySummaryResponse.java
│       │   │   ├── MonthlySummaryResponse.java
│       │   │   ├── YearlySummaryResponse.java
│       │   │   ├── PageResponse.java
│       │   │   ├── ApiResponse.java
│       │   │   └── ExceptionResponse.java
│       │   ├── repositories/
│       │   │   ├── UserRepository.java
│       │   │   └── TransactionRepository.java
│       │   ├── security/
│       │   │   ├── JwtAuthenticationFilter.java  # JWT filter (runs on every request)
│       │   │   └── JwtAuthenticationEntryPoint.java
│       │   ├── service/
│       │   │   ├── AuthService.java / AuthServiceImpl.java
│       │   │   ├── TransactionService.java / TransactionServiceImpl.java
│       │   │   ├── UserService.java / UserServiceImpl.java
│       │   │   └── DashboardService.java / DashboardServiceImpl.java
│       │   ├── specification/
│       │   │   └── TransactionSpecification.java # Dynamic filtering with JPA Criteria
│       │   ├── utils/
│       │   │   └── JwtUtils.java                 # JWT generate, parse, validate
│       │   └── FinanceBackendApplication.java    # Main entry point
│       └── resources/
│           ├── application.properties            # Active profile configuration
│           ├── application-dev.properties        # Dev database & JWT config
│           └── application-example.properties   # Template for your own config
├── pom.xml
└── mvnw / mvnw.cmd
```

---

## ✅ Prerequisites

Make sure the following are installed on your machine before proceeding:

| Tool         | Minimum Version | Download Link                                      |
|--------------|-----------------|----------------------------------------------------|
| Java (JDK)   | 21              | https://adoptium.net/                              |
| Maven        | 3.8+            | https://maven.apache.org/ (or use included `mvnw`) |
| PostgreSQL   | 13+             | https://www.postgresql.org/download/               |
| Git          | Any             | https://git-scm.com/                               |


---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Finance-Backend/FinanceBackend
```

---

### 2. Configure the Database

Open **PostgreSQL** (via `psql` or pgAdmin) and create a new database:

```sql
CREATE DATABASE "financeBackend";
```

> The application uses **Spring JPA auto DDL**, so all tables will be created automatically when the app starts. No manual schema setup is needed.

---

### 3. Configure Application Properties

The project includes a template file at:

```
src/main/resources/application-example.properties
```

Create your own dev config by copying the example:

```bash
cp src/main/resources/application-example.properties src/main/resources/application-dev.properties
```

Then edit `application-dev.properties` with your credentials:

```properties
# Database Configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/financeBackend
spring.datasource.username=YOUR_POSTGRES_USERNAME
spring.datasource.password=YOUR_POSTGRES_PASSWORD

# JWT Configuration
jwt.secret=your_very_long_and_secure_random_secret_key_here
jwt.expiration=86400000
```


The active profile is controlled by `application.properties`:

```properties
spring.profiles.active=dev
server.port=8088
```

> The app runs on **port 8088** by default.

---

### 4. Build & Run the Application

**Using Maven Wrapper (recommended):**

```bash
# On Linux/macOS
./mvnw spring-boot:run

# On Windows
mvnw.cmd spring-boot:run
```

**Or build a JAR and run it:**

```bash
./mvnw clean package -DskipTests
java -jar target/FinanceBackend-0.0.1-SNAPSHOT.jar
```

**Expected output on successful startup:**

```
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
...
Started FinanceBackendApplication in X.XXX seconds (JVM running for X.XXX)
```

The API is now accessible at: **`http://localhost:8088`**

---

## 🔌 API Endpoints

> **Base URL:** `http://localhost:8088/api`

### Auth Endpoints

These endpoints are **publicly accessible** (no token required).

| Method | Endpoint             | Description              | Auth Required |
|--------|----------------------|--------------------------|---------------|
| POST   | `/auth/register`     | Register a new user      | ❌ No          |
| POST   | `/auth/login`        | Login and receive JWT    | ❌ No          |

**Register — Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "secret123"
}
```

**Login — Request Body:**
```json
{
  "email": "john@example.com",
  "password": "secret123"
}
```

**Login / Register — Response:**
```json
{
  "success": true,
  "message": "Login successfully",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "email": "john@example.com",
    "role": "ROLE_ADMIN"
  }
}
```

> Copy the `token` value from the response. You will need to pass it in the `Authorization` header for all protected endpoints.

---

### Transaction Endpoints

| Method | Endpoint                         | Description                          | Auth Required | Roles Allowed          |
|--------|----------------------------------|--------------------------------------|---------------|------------------------|
| POST   | `/transactions/create`           | Create a new transaction             | ✅ Yes         | ADMIN                  |
| GET    | `/transactions`                  | Get all transactions (paginated)     | ✅ Yes         | ADMIN, ANALYST         |
| GET    | `/transactions/{id}`             | Get transaction by ID                | ✅ Yes         | ADMIN, ANALYST         |
| PUT    | `/transactions/admin/update/{id}`| Update a transaction                 | ✅ Yes         | ADMIN                  |
| DELETE | `/transactions/admin/{id}`       | Delete a transaction                 | ✅ Yes         | ADMIN                  |
| GET    | `/transactions/admin/{adminId}`  | Get transactions by admin (paginated)| ✅ Yes         | ADMIN                  |
| GET    | `/transactions/filter`           | Filter transactions                  | ✅ Yes         | ADMIN, ANALYST         |

**Create / Update Transaction — Request Body:**
```json
{
  "amount": 1500.00,
  "transactionType": "INCOME",
  "category": "Salary",
  "date": "2025-04-01",
  "notes": "Monthly salary"
}
```

**Filter Transactions — Query Parameters:**

```
GET /api/transactions/filter?category=Salary&transactionType=INCOME&date=2025-04-01&page=0&size=10
```

| Parameter         | Type           | Required | Description                        |
|-------------------|----------------|----------|------------------------------------|
| `category`        | String         | No       | Filter by category name            |
| `transactionType` | `INCOME`/`EXPENSE` | No  | Filter by transaction type         |
| `date`            | `yyyy-MM-dd`   | No       | Filter by specific date            |
| `page`            | Integer        | No       | Page number (default: 0)           |
| `size`            | Integer        | No       | Page size (default: 5)             |

---

### User Endpoints

| Method | Endpoint               | Description                      | Auth Required | Roles Allowed |
|--------|------------------------|----------------------------------|---------------|---------------|
| GET    | `/users`               | Get all users (paginated)        | ✅ Yes         | ADMIN         |
| GET    | `/users/{id}`          | Get user by ID                   | ✅ Yes         | ADMIN         |
| GET    | `/users/me`            | Get logged-in user profile       | ✅ Yes         | Any           |
| PATCH  | `/users/{id}/role`     | Update user role                 | ✅ Yes         | ADMIN         |
| PATCH  | `/users/{id}/status`   | Update user status               | ✅ Yes         | ADMIN         |

**Update Role — Request Body:**
```json
{
  "role": "ROLE_ANALYST"
}
```

**Update Status — Request Body:**
```json
{
  "status": "INACTIVE"
}
```

---

### Dashboard Endpoints

| Method | Endpoint                             | Description                            | Auth Required | Roles Allowed            |
|--------|--------------------------------------|----------------------------------------|---------------|--------------------------|
| GET    | `/dashboard/summary`                 | Overall financial summary              | ✅ Yes         | ADMIN, ANALYST, VIEWER   |
| GET    | `/dashboard/category`                | Summary grouped by category            | ✅ Yes         | ADMIN, ANALYST           |
| GET    | `/dashboard/monthly`                 | Monthly income vs expense summary      | ✅ Yes         | ADMIN, ANALYST           |
| GET    | `/dashboard/yearly/{year}`           | Yearly summary for a specific year     | ✅ Yes         | ADMIN, ANALYST           |
| GET    | `/dashboard/monthly/{year}/{month}`  | Detailed summary for a specific month  | ✅ Yes         | ADMIN, ANALYST           |

---

## 🔐 Role-Based Access Control

The application has three roles with different permission levels:

| Role            | Permissions                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| `ROLE_ADMIN`    | Full access — manage transactions, users, view all dashboard data           |
| `ROLE_ANALYST`  | Read transactions, filter, view dashboard analytics (except user management)|
| `ROLE_VIEWER`   | Read-only access — can only view the dashboard summary                      |

> By default, all newly registered users are assigned `ROLE_VIEWER`. An Admin must manually upgrade a user's role via `PATCH /api/users/{id}/role`.

---

## 🔑 Authentication Flow

```
1. Register  →  POST /api/auth/register  →  Returns JWT token
2. Login     →  POST /api/auth/login     →  Returns JWT token
3. Use token →  Add header to every protected request:
                Authorization: Bearer <your_jwt_token>
```

**Example using curl:**

```bash
# Step 1: Login
curl -X POST http://localhost:8088/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","password":"secret123"}'

# Step 2: Use the token from the response
curl -X GET http://localhost:8088/api/transactions \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
```

---

## 🗃️ Data Models

### User

| Field       | Type          | Constraints                      |
|-------------|---------------|----------------------------------|
| `id`        | Long (PK)     | Auto-generated                   |
| `username`  | String        | Required, max 20 chars           |
| `email`     | String        | Required, unique, valid email    |
| `password`  | String        | Required, BCrypt encoded         |
| `role`      | Enum          | ROLE_ADMIN / ROLE_ANALYST / ROLE_VIEWER |
| `status`    | Enum          | ACTIVE / INACTIVE                |
| `createdAt` | LocalDateTime | Auto-set on creation             |

### Transaction

| Field             | Type          | Constraints                     |
|-------------------|---------------|---------------------------------|
| `id`              | String (UUID) | Auto-generated                  |
| `amount`          | BigDecimal    | Required, min 0.01, 15,2 precision |
| `transactionType` | Enum          | INCOME / EXPENSE                |
| `category`        | String        | Required                        |
| `date`            | LocalDate     | Required                        |
| `notes`           | String        | Optional                        |
| `createdBy`       | User (FK)     | Linked to User entity           |
| `createdAt`       | LocalDateTime | Auto-set on creation            |
| `updatedAt`       | LocalDateTime | Auto-updated on change          |

---

## ⚙️ Environment Variables Reference

| Property                   | Description                                   | Example                                      |
|----------------------------|-----------------------------------------------|----------------------------------------------|
| `spring.datasource.url`    | PostgreSQL JDBC connection URL                | `jdbc:postgresql://localhost:5432/financeBackend` |
| `spring.datasource.username` | Database username                           | `postgres`                                   |
| `spring.datasource.password` | Database password                           | `your_password`                              |
| `jwt.secret`               | Secret key for signing JWT tokens (min 32 chars) | `your_long_random_secret_key`             |
| `jwt.expiration`           | Token expiry in milliseconds                  | `86400000` (24 hours)                        |
| `server.port`              | Port the server runs on                       | `8088`                                       |

---

## 🧪 Testing the API

You can test the API using any of the following tools:

**Option 1: Swagger UI (Recommended)**
- Start the app and open: `http://localhost:8088/swagger-ui.html`
- Click "Authorize" and enter: `Bearer <your_token>`
- Explore and test all endpoints interactively

**Option 2: Postman**
1. Import requests manually or create a collection
2. Set base URL to `http://localhost:8088/api`
3. After login, copy the token and add to collection-level Auth:
    - Type: `Bearer Token`
    - Token: `<paste your JWT here>`

**Option 3: curl**
```bash
# Register
curl -X POST http://localhost:8088/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","email":"admin@test.com","password":"admin123"}'

# Login
curl -X POST http://localhost:8088/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@test.com","password":"admin123"}'

# Get Dashboard Summary (replace TOKEN with actual JWT)
curl -X GET http://localhost:8088/api/dashboard/summary \
  -H "Authorization: Bearer TOKEN"
```

---

## 📌 Notes

- The first registered user gets `ROLE_VIEWER` by default. To make a user an Admin, you would need to manually update the role in the database or via an existing Admin account.
- JPA `ddl-auto` is configured for development — tables are auto-created. For production, consider setting it to `validate` or `none`.
- CORS is configured to allow `http://localhost:****` for local frontend development. Update `SecurityConfig.java` for production deployments.

---

*Built with ❤️ using Spring Boot*