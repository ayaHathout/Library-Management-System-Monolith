<div align="center">

# 📚 Library Management System — Monolith

**A secure, role-based library management backend built with Spring Boot, Spring Security, and MySQL.**

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat&logo=swagger&logoColor=black)

</div>

---

## 📖 Overview

A layered REST backend for managing a library's catalog, members, and borrowing operations, with role-based authorization and a full audit trail of user activity.

> 🔀 This monolith was later re-architected into microservices: [Library Management System — Microservices](https://github.com/ayaHathout/Library-Management-System-Microservices)

## ✨ Key Features

- **Role-based access control:** three roles (`ADMIN`, `LIBRARIAN`, `STAFF`) enforced per endpoint with Spring Security method security, and passwords hashed with BCrypt.
- **Catalog management:** books with rich metadata (ISBN, edition, language, summary, cover image), authors, publishers, and hierarchical categories.
- **Borrowing workflow:** borrow and return operations that keep available copies in sync, with a 1-week loan period.
- **Automated fines:** a daily scheduled job flags overdue loans and calculates fines (10 per late day).
- **Audit logging with AOP:** every controller call is captured by an aspect and stored as a user activity log (who, what action, which entity), searchable by user, action, or entity type.
- **Clean API layer:** DTOs mapped with MapStruct, input validation, and consistent error handling.
- **API documentation:** interactive Swagger UI and a ready-to-import Postman collection.

## 🔐 Roles & Permissions

| Capability | ADMIN | LIBRARIAN | STAFF |
| --- | :---: | :---: | :---: |
| Browse catalog and records | ✅ | ✅ | ✅ |
| Manage borrowers, borrowing, and returns | ✅ | ✅ | — |
| Manage books, authors, categories, and publishers | ✅ | — | — |
| Manage system users | ✅ | — | — |
| View audit logs | ✅ | — | — |

## 🗄️ Database Design

![Library Management System ERD](images/libraryERD.PNG)

| Entity | Purpose |
| --- | --- |
| `Book` | Catalog item with metadata, total and available copies |
| `Author`, `Publisher` | Book contributors (books ↔ authors is many-to-many) |
| `Category` | Self-referencing hierarchy, e.g. Fiction → Mystery (books ↔ categories is many-to-many) |
| `Borrower` | Library member |
| `BorrowRecord` | Loan transaction: borrow, due, and return dates, status, and fine |
| `User` | System user with a role |
| `UserActivityLog` | Audit entry for each user action |

**Design decisions:** the schema is normalized to avoid duplication, `BorrowRecord` decouples loans from books and members so loan history is preserved, and auditing is kept in its own table so it never affects business data.

## 🛠️ Tech Stack

| Category | Technologies |
| --- | --- |
| Language & Framework | Java 21, Spring Boot 3.5, Spring MVC |
| Security | Spring Security (HTTP Basic, method security, BCrypt) |
| Data | Spring Data JPA, Hibernate, MySQL |
| Cross-cutting | Spring AOP, Spring Scheduling |
| Tooling | Maven, Lombok, MapStruct, Springdoc OpenAPI, Postman |

## ▶️ Getting Started

### Prerequisites

- Java 21
- Maven 3.9+
- MySQL 8

### 1. Clone the repository

```bash
git clone https://github.com/ayaHathout/Library-Management-System-Monolith.git
cd Library-Management-System-Monolith
```

### 2. Set up the database

Create the schema and update the connection settings in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/library_schema
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

Optionally, load the provided scripts: [`schema.sql`](sql/schema.sql) and [`sample_data.sql`](sql/sample_data.sql).

### 3. Run the application

```bash
./mvnw spring-boot:run
```

The API runs at `http://localhost:8086`.

## 📋 API Documentation

- **Swagger UI:** `http://localhost:8086/swagger-ui/index.html`
- **Postman:** import [`libraryCollection.json`](postman/JSON/libraryCollection.json)

All endpoints require HTTP Basic authentication with a system user.

## 📁 Project Structure

```
src/main/java/com/example/libraryManagementSystem
├── aspects        # AOP audit logging
├── controllers    # REST endpoints
├── dtos           # Request and response models
├── entities       # JPA entities
├── enums          # Roles, actions, statuses
├── mappers        # MapStruct mappers
├── repositories   # Spring Data repositories
├── security       # Security configuration and user details
└── services       # Business logic (interfaces and implementations)
```

## 👩‍💻 Author

**Aya Hathout** — Java Backend Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aya-hathout/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/ayaHathout)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:ayahathout1@gmail.com)

Feel free to reach out for questions, collaboration, or feedback.
