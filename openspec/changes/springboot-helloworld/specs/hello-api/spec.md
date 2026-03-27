## ADDED Requirements

### Requirement: Hello endpoint returns greeting
The system SHALL provide a GET endpoint at `/hello` that returns the text "Hello, World!".

#### Scenario: Successful hello request
- **WHEN** a client sends a GET request to `/hello`
- **THEN** the system returns HTTP status 200 with body "Hello, World!"

#### Scenario: Response content type
- **WHEN** a client sends a GET request to `/hello`
- **THEN** the response Content-Type SHALL be `text/plain`

### Requirement: Application starts successfully
The system SHALL start as a Spring Boot web application and listen on port 8080 by default.

#### Scenario: Application startup
- **WHEN** the application is started via `mvn spring-boot:run`
- **THEN** the application SHALL be accessible at `http://localhost:8080`

#### Scenario: Custom port configuration
- **WHEN** `server.port` is configured in `application.yml`
- **THEN** the application SHALL listen on the configured port instead of 8080
