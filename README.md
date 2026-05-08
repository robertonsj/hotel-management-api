# Hotel Management System
A backend REST API built with Spring Boot for managing hotel rooms, reservations, and users with role-based access control.

## Features
- Room management (CRUD)
- Reservation system with availability check
- User registration and authentication
- Role-based access (ADMIN / CUSTOMER)

## Architecture
Controller → Service → Mapper → Repository → Database

## Domain Model
- User
- Room
- Reservation

## Tech Stack
- Java 21
- Spring Boot 3
- Spring Data JPA
- MySQL
- MapStruct
- Lombok

## Running the Project
1. Clone the repository
2. Configure application.properties (MySQL)
3. Run:
./mvnw spring-boot:run

## API Endpoints
### Rooms
GET    /api/rooms
POST   /api/rooms
PUT    /api/rooms/{id}
DELETE /api/rooms/{id}
