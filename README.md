# Advanced-To-Do-App-with-Calendar-and-Reminders
A smart task management app with task tracking, calendar integration, and reminder notifications to boost productivity and organization.

## Project Description

The User Management System is a Spring Boot REST API application that allows users to perform CRUD (Create, Read, Update, Delete) operations on user records. It follows the MVC architecture and provides RESTful endpoints for managing user information efficiently.

---

## Tech Stack

- Java 17+
- Spring Boot
- Spring Data JPA
- Maven
- MySQL Database
- Hibernate
- REST API
- Postman (API Testing)

---

## How to Set Up and Run Locally

### Prerequisites

- Java 17 or above
- Maven
- MySQL Server
- IntelliJ IDEA / Eclipse / VS Code

### Steps

1. Clone the repository

```bash
git clone https://github.com/your-username/user-management-system.git
```

2. Open the project in your IDE.

3. Create a MySQL database.

```sql
CREATE DATABASE userdb;
```

4. Configure the database credentials in

```
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/userdb
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

5. Install dependencies

```bash
mvn clean install
```

6. Run the application

```bash
mvn spring-boot:run
```

or run the main application class from your IDE.

7. The application will start at

```
http://localhost:8080
```

---

# MVC Folder Structure

```
src
│
├── main
│   ├── java
│   │   └── com.skcet.learn
│   │
│   ├── controller
│   │      UserController.java
│   │
│   ├── service
│   │      UserService.java
│   │
│   ├── repository
│   │      UserRepository.java
│   │
│   ├── model
│   │      User.java
│   │
│   └── LearnApplication.java
│
└── resources
        application.properties
```

---

# API Endpoint Table

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/users | Get all users |
| GET | /api/users/{id} | Get user by ID |
| POST | /api/users | Create a new user |
| PUT | /api/users/{id} | Update user details |
| DELETE | /api/users/{id} | Delete user |
| GET | /api/users/welcome | Welcome API |

---

# Sample JSON

## Create User

```json
{
  "name": "John",
  "email": "john@gmail.com",
  "age": 22
}
```

---

# Project Features

- Create User
- View All Users
- View User by ID
- Update User
- Delete User
- RESTful API
- MySQL Database Integration
- MVC Architecture
- Spring Data JPA

---

# Author

**Name:** Kaviyaruba C

**Department:** Computer Science and Engineering

**College:** Sri Krishna College of Engineering and Technology (SKCET)

---

# Future Enhancements

- User Authentication (JWT)
- Role-Based Authorization
- Swagger API Documentation
- Pagination & Sorting
- Exception Handling
- Validation using Bean Validation
- Docker Deployment

---

# License

This project is developed for educational purposes.
