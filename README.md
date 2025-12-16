# Smart Real Estate Management System

A full-stack application for managing real estate properties, users, and bookings.

## Tech Stack
- **Backend:** Java, Spring Boot, Spring MVC, Spring Data JPA, Hibernate, RESTful APIs, JWT Authentication
- **Database:** MySQL (or H2 for testing)
- **Frontend:** JavaScript, React.js, Axios, Bootstrap
- **Build Tools:** Maven (backend), npm (frontend)

## Project Structure
```
SRMS 2/
├── backend/
│   └── realestate-backend/
│       ├── src/main/java/com/realestate/
│       │   ├── App.java
│       │   ├── controller/
│       │   ├── service/
│       │   ├── repository/
│       │   ├── model/
│       │   ├── dto/
│       │   └── config/
│       └── src/main/resources/application.properties
│       └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── index.js
│   │   └── components/
│   │       ├── Login.js
│   │       ├── Register.js
│   │       ├── Dashboard.js
│   │       ├── PropertyList.js
│   │       ├── PropertyDetails.js
│   │       ├── AddProperty.js
│   │       └── BookingList.js
│   ├── public/index.html
│   └── package.json
└── README.md
```

## Running the Application

### Backend
1. Navigate to `backend/realestate-backend`
2. Run `mvn spring-boot:run`

### Frontend
1. Navigate to `frontend`
2. Run `npm install`
3. Run `npm start`

## API Endpoints
- POST /api/auth/login
- POST /api/auth/register
- GET/POST/PUT/DELETE /api/users
- GET/POST/PUT/DELETE /api/properties
- GET/POST/PUT/DELETE /api/bookings

## Features
- User authentication and authorization
- Property CRUD operations
- Booking management
- Responsive UI with Bootstrap
- JWT-based security
