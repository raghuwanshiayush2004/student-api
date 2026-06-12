# Student Management API

A RESTful CRUD API built with Spring Boot and MongoDB.

## Technologies Used
- Java 25
- Spring Boot 3.5.15
- Spring Data MongoDB
- Maven

## Prerequisites
- Java 17 or higher
- MongoDB running on localhost:27017
- Maven 3.6+

## Setup & Run

1. Clone the repository
   git clone https://github.com/YOUR_USERNAME/student-api.git

2. Navigate to project folder
   cd student-api

3. Run the application
   ./mvnw spring-boot:run

4. API will start at http://localhost:8080

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/students | Create a new student |
| GET | /api/students | Get all students |
| GET | /api/students/{id} | Get student by ID |
| PUT | /api/students/{id} | Update student |
| DELETE | /api/students/{id} | Delete student |

## Sample Request Body (POST/PUT)
{
"name": "Rahul Sharma",
"email": "rahul@gmail.com",
"course": "Computer Science",
"age": 20
}

## Database Configuration
- MongoDB runs locally on port 27017
- Database name: hkcsdb
- Collection: students