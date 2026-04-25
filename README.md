# Smart Internship Microservices - Spring Boot Phase 1

This project implements the first phase required in Chapter 5:
at least two collaborated microservices using Spring Boot.

## Microservices

1. `student-service` - port 8081
   - Exposes: `GET /api/students/{studentId}`

2. `application-service` - port 8082
   - Exposes: `POST /api/applications`
   - Collaborates with `student-service` using REST over HTTP before creating an application.

## Run

Open two terminals:

```bash
cd student-service
mvn spring-boot:run
```

```bash
cd application-service
mvn spring-boot:run
```

## Test

```http
POST http://localhost:8082/api/applications
Content-Type: application/json

{
  "studentId": "S1001",
  "internshipId": "I3001",
  "motivationLetter": "I want to apply for this internship."
}
```

Expected: 201 Created if the student exists and is ACTIVE.
