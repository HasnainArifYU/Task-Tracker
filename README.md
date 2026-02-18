# Task Tracker Application

A simple Spring Boot application for tracking tasks, built for learning purposes.

## Features

- Create, read, update, and delete tasks
- Mark tasks as complete/incomplete
- In-memory H2 database for development

## Technologies Used

- Java 17
- Spring Boot 3.2.2
- Spring Data JPA
- H2 Database
- Maven

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.6+

### Running the Application

1. Clone this repository
2. Build the project: `mvn clean install`
3. Run the application: `mvn spring-boot:run`
4. Access the API at http://localhost:8080/api/tasks

### H2 Console

The H2 database console is available at http://localhost:8080/h2-console with these credentials:
- JDBC URL: `jdbc:h2:mem:taskdb`
- Username: `sa`
- Password: `password`

## API Endpoints

- `GET /api/tasks` - Get all tasks
- `GET /api/tasks/{id}` - Get a specific task
- `POST /api/tasks` - Create a new task
- `PUT /api/tasks/{id}` - Update a task
- `DELETE /api/tasks/{id}` - Delete a task
