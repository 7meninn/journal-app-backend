# Journal App - Project Context

## Project Overview
**Journal App** is a Spring Boot application designed for managing personal journal entries. It supports user authentication, journal management (CRUD), and integrates with external services like Weather API, Redis, and Kafka.

## Technology Stack
*   **Language:** Java 8
*   **Framework:** Spring Boot 2.7.16
*   **Build Tool:** Maven
*   **Database:** MongoDB (`journaldb`)
*   **Caching:** Redis
*   **Messaging:** Apache Kafka
*   **Authentication:** Spring Security + JWT (Stateless)
*   **Documentation:** Swagger/OpenAPI (SpringDoc)
*   **Utilities:** Lombok, Java Mail Sender

## Setup & Configuration

### Prerequisites
*   Java Development Kit (JDK) 8
*   MongoDB running locally or remotely
*   Redis server
*   Kafka cluster (optional, required for sentiment analysis features)

### Environment Variables
The application relies on several environment variables for configuration. Create a run configuration or `.env` file with the following:

| Variable | Description |
| :--- | :--- |
| `SERVER_PORT` | Port for the application (e.g., 8080) |
| `MONGODB_URI` | Connection string for MongoDB |
| `REDIS_HOST` | Redis server hostname |
| `REDIS_PASSWORD` | Redis server password |
| `JAVA_EMAIL` | Gmail address for sending emails |
| `JAVA_EMAIL_PASSWORD` | App password for the Gmail account |
| `WEATHER_API_KEY` | API Key for external weather service |
| `GOOGLE_CLIENT_ID` | OAuth2 Client ID for Google Login |
| `GOOGLE_CLIENT_SECRET` | OAuth2 Client Secret for Google Login |
| `KAFKA_SERVERS` | Kafka bootstrap servers |

### Building and Running
*   **Build:** `./mvnw clean install`
*   **Run:** `./mvnw spring-boot:run`
*   **Run Tests:** `./mvnw test`

## Project Structure

### Key Directories (`src/main/java/net/engineeringdigest/journalApp/`)
*   **`controller/`**: REST API endpoints (e.g., `JournalEntryController`, `UserController`).
*   **`service/`**: Business logic (e.g., `JournalEntryService`, `UserService`).
*   **`repository/`**: Data access layers extending `MongoRepository`.
*   **`entity/`**: Data models (e.g., `JournalEntry`, `User`).
*   **`config/`**: Configuration classes (Security, Redis, Swagger).
*   **`filter/`**: Custom filters like `JwtFilter` for authentication.
*   **`scheduler/`**: Cron jobs (e.g., `UserScheduler`).

### Key Files
*   **`JournalApplication.java`**: Main entry point.
*   **`application.yml`**: Main configuration file (located in `src/main/resources`).
*   **`pom.xml`**: Project dependencies and build configuration.

## Development Standards
*   **API Design:** RESTful principles using `@RestController` and `ResponseEntity`.
*   **Security:** APIs are secured using JWT tokens. Public endpoints are configured in `SpringSecurity.java`.
*   **Data Access:** Use Spring Data MongoDB repositories.
*   **Boilerplate:** Use Project Lombok (`@Data`, `@NoArgsConstructor`, etc.) to reduce code verbosity.
*   **Testing:** JUnit 5 and Mockito are used for unit and integration tests.

## Common Tasks
*   **Adding a new API:** Create a method in the relevant Controller, add business logic in the Service, and update the Repository if needed.
*   **Database Changes:** Modify the `Entity` class. MongoDB is schema-less, but the Java mapping dictates the structure.
*   **Auth:** JWTs are expected in the `Authorization` header as `Bearer <token>`.
