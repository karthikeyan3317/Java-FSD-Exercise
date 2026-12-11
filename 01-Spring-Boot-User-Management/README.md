# User Registration API

Spring Boot 3.5.7 REST API using Java 21 and Maven. This project follows the uploaded guide and stores users temporarily in an in-memory `ArrayList`; records are cleared when the application stops.

## Run

1. Install JDK 21 and Maven.
2. Open this folder in VS Code or IntelliJ.
3. In this folder, run `mvn clean install`.
4. Run `mvn spring-boot:run`.
5. Open Swagger UI at http://localhost:8080/swagger-ui/index.html.

## API endpoints

- `POST /api/users/register` — register a user
- `GET /api/users` — list users
- `GET /api/users/{id}` — get one user
- `PUT /api/users/{id}` — update user details
- `DELETE /api/users/{id}` — delete a user

Passwords are BCrypt-hashed and excluded from API responses. This is a learning project, not a production authentication system.
