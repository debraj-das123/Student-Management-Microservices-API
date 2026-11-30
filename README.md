# Student Course Management System

A **Student Course Management System** built using a **Spring Boot & Spring Cloud Microservices** architecture.  
It allows managing **Students**, **Courses**, and **Course Enrollments** through independent services behind a single **API Gateway**, backed by isolated **PostgreSQL** databases and **Eureka** service discovery.

---

## Table of Contents

- [What This Project Does](#what-this-project-does)
- [Key Features & Business Rules](#key-features--business-rules)
- [How the Project Works (Complete Workflow)](#how-the-project-works-complete-workflow)
  - [1. Real-World User Workflow](#1-real-world-user-workflow)
  - [2. Enrollment Validation Workflow](#2-enrollment-validation-workflow)
  - [3. System Startup & Discovery Workflow](#3-system-startup--discovery-workflow)
- [Technical Architecture](#technical-architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Services & Ports](#services--ports)
- [How to Run the Project](#how-to-run-the-project)
  - [Option 1: Run Full Stack with Docker Compose (Recommended)](#option-1-run-full-stack-with-docker-compose-recommended)
  - [Option 2: Run Locally with Maven + Docker Databases](#option-2-run-locally-with-maven--docker-databases)
- [How to Check & Verify Everything](#how-to-check--verify-everything)
- [API Reference (via API Gateway)](#api-reference-via-api-gateway)
- [Validation & Error Handling](#validation--error-handling)
- [Configuration & Environment Variables](#configuration--environment-variables)
- [Troubleshooting](#troubleshooting)

---

## What This Project Does

In an educational platform or institute, student profiles, course catalogs, and student enrollments are often tightly coupled in one monolithic app. This project splits those responsibilities into **three independent domain microservices** plus **two infrastructure services**:

1. **Student Service** — Handles student registration, profile updates, lookups, and deletion.
2. **Course Service** — Handles creating and maintaining courses (course name, instructor, duration, and fee).
3. **Enrollment Service** — Connects students to courses while verifying in real time that both the student and the course exist and preventing duplicate enrollments.
4. **API Gateway** — Gives clients one unified base URL (`http://localhost:8080`) instead of needing to know individual service ports.
5. **Eureka Server** — Acts as the central service registry so services can discover and talk to each other dynamically by name.

---

## Key Features & Business Rules

### Student Management (`/api/student`)
- Register new students with `name`, `email`, and `phone`.
- View all students or fetch a specific student by `id`.
- Update student details or delete a student record.
- **Business Rules:**
  - `name`, `email`, and `phone` cannot be blank; `email` must be a valid email format.
  - Duplicate `email` or `phone` is blocked with `409 Conflict`.

### Course Management (`/api/courses`)
- Create courses with `courseName`, `instructor`, `duration`, and `fee`.
- View the full course catalog or fetch a specific course by `id`.
- Update course details or delete a course.
- **Business Rules:**
  - `courseName` and `instructor` are required; `duration` and `fee` must be greater than `0`.
  - Duplicate `courseName` is blocked with `409 Conflict`.

### Enrollment Management (`/api/enrollments`)
- Enroll a student (`studentId`) into a course (`courseId`), automatically recording the `enrolledAt` timestamp.
- View all enrollments, look up a single enrollment, update an enrollment's student/course, or remove an enrollment.
- **Business Rules:**
  - **Cross-service verification:** Before creating or updating an enrollment, `enrollment-service` calls `student-service` and `course-service` via **OpenFeign**. If either ID does not exist, it rejects the request with `404 Not Found`.
  - **No duplicate enrollments:** A student cannot be enrolled in the same course twice (`409 Conflict`).

---

## How the Project Works (Complete Workflow)

### 1. Real-World User Workflow

From a user or client application perspective, the system follows a 4-step operational flow through the API Gateway (`http://localhost:8080`):

```mermaid
flowchart LR
    A["1. Register Student\nPOST /api/student"] --> B["2. Create Course\nPOST /api/courses"]
    B --> C["3. Enroll Student in Course\nPOST /api/enrollments"]
    C --> D["4. Manage & Track\nGET / PUT / DELETE\nStudents, Courses, Enrollments"]
```

1. **Step 1 — Onboard Students:** A student is created via `POST /api/student` and stored in `student_db`.
2. **Step 2 — Publish Courses:** A course is created via `POST /api/courses` and stored in `course_db`.
3. **Step 3 — Enroll Student:** A request `{ "studentId": 1, "courseId": 1 }` is sent to `POST /api/enrollments`:
   - `api-gateway` routes the call to `enrollment-service`.
   - `enrollment-service` asks `student-service` if student `1` exists, and asks `course-service` if course `1` exists.
   - If both exist and the student is not already enrolled in that course, the enrollment is saved in `enrollment_db` with `enrolledAt = LocalDateTime.now()`.
4. **Step 4 — Manage Records:** Clients can query, update (`PUT`), or remove (`DELETE`) students, courses, and enrollments anytime via the same gateway URL.

---

### 2. Enrollment Validation Workflow

Under the hood, here is exactly how `enrollment-service` coordinates with `student-service` and `course-service` during `POST /api/enrollments` or `PUT /api/enrollments/{id}`:

```mermaid
sequenceDiagram
    actor Client
    participant GW as API Gateway (:8080)
    participant ES as Enrollment Service (:8083)
    participant SS as Student Service (:8081)
    participant CS as Course Service (:8082)
    participant DB as enrollment_db

    Client->>GW: POST /api/enrollments {studentId, courseId}
    GW->>ES: Forward via lb://enrollment-service
    ES->>SS: OpenFeign GET /api/student/{studentId}
    alt Student not found (404)
        SS-->>ES: 404 Not Found
        ES-->>Client: 404 "Target student or course not found"
    else Student exists
        SS-->>ES: 200 OK (StudentResponse)
        ES->>CS: OpenFeign GET /api/courses/{courseId}
        alt Course not found (404)
            CS-->>ES: 404 Not Found
            ES-->>Client: 404 "Target student or course not found"
        else Course exists
            CS-->>ES: 200 OK (CourseResponse)
            ES->>DB: Check existsByStudentIdAndCourseId
            alt Already enrolled
                ES-->>Client: 409 Conflict "Student is already enrolled in this course"
            else Valid new enrollment
                ES->>DB: Save Enrollment (with enrolledAt timestamp)
                ES-->>Client: 200 OK (EnrollmentResponse)
            end
        end
    end
```

---

### 3. System Startup & Discovery Workflow

When you start the stack with Docker Compose:
1. **3 PostgreSQL 17 databases** (`student-db`, `course-db`, `enrollment-db`) initialize their respective databases (`student_db`, `course_db`, `enrollment_db`).
2. **`eureka-server`** starts on port `8761` as the service registry.
3. **`student-service`**, **`course-service`**, and **`enrollment-service`** connect to their own PostgreSQL databases (auto-creating/updating tables via Hibernate `ddl-auto: update`) and register themselves in Eureka.
4. **`api-gateway`** starts on port `8080`, fetches the service registry from Eureka, and routes incoming `/api/**` traffic using `lb://` load-balanced service names.

---

## Technical Architecture

```mermaid
flowchart LR
    Client["Client (Browser / curl / Postman)"] -->|HTTP :8080| GW["API Gateway\n(api-gateway :8080)"]

    GW -.->|Service Discovery| Eureka["Eureka Server\n(eureka-server :8761)"]
    StudentSvc -.->|Register & Heartbeat| Eureka
    CourseSvc -.->|Register & Heartbeat| Eureka
    EnrollSvc -.->|Register & Heartbeat| Eureka

    GW -->|lb://student-service\n/api/student/**| StudentSvc["Student Service\n(:8081)"]
    GW -->|lb://course-service\n/api/courses/**| CourseSvc["Course Service\n(:8082)"]
    GW -->|lb://enrollment-service\n/api/enrollments/**| EnrollSvc["Enrollment Service\n(:8083)"]

    EnrollSvc -->|OpenFeign GET /api/student/id| StudentSvc
    EnrollSvc -->|OpenFeign GET /api/courses/id| CourseSvc

    StudentSvc -->|JPA| StudentDB[("PostgreSQL 17\nstudent_db :5433->5432")]
    CourseSvc -->|JPA| CourseDB[("PostgreSQL 17\ncourse_db :5434->5432")]
    EnrollSvc -->|JPA| EnrollDB[("PostgreSQL 17\nenrollment_db :5435->5432")]
```

---

## Tech Stack

| Layer | Technology / Version |
|---|---|
| **Language** | Java 21 (`eclipse-temurin:21-jdk`) |
| **Framework** | Spring Boot `3.5.16` |
| **Microservices** | Spring Cloud `2025.0.3` (Netflix Eureka, Gateway WebFlux, OpenFeign, LoadBalancer) |
| **Databases** | PostgreSQL 17 (`postgres:17`), H2 in-memory DB (unit/context tests in `student-service` & `course-service`) |
| **ORM & Validation** | Spring Data JPA / Hibernate (`ddl-auto: update`), Jakarta Bean Validation |
| **Observability** | Spring Boot Actuator (enabled on `api-gateway`) |
| **Build & Container** | Maven Wrapper (`mvnw` / `mvnw.cmd`), Lombok, Docker & Docker Compose (`v3.9`) |

---

## Project Structure

```text
SP-Project/
├── .gitignore                          # Git ignore rules for Maven, Java, IDEs, logs, and env files
├── docker-compose.yaml                 # Orchestrates all 3 PostgreSQL DBs + 5 microservices
├── README.md                           # Project documentation
│
├── eureka-server/                      # Service Discovery Registry (:8761)
├── api-gateway/                        # Reactive API Gateway (:8080)
├── student-service/                    # Student CRUD Microservice (:8081)
├── course-service/                     # Course CRUD Microservice (:8082)
└── enrollment-service/                 # Enrollment & Feign Orchestration Service (:8083)
```

Inside each business service (`student-service`, `course-service`, `enrollment-service`), code follows a clean layered structure:
- `controller/` — REST endpoints (`@RestController`) with `@Valid` request validation
- `service/` — Business rules, uniqueness checks, and cross-service Feign calls
- `repository/` — Spring Data JPA repositories
- `entity/` — JPA entities mapped to PostgreSQL tables
- `dto/` — Request/response DTOs
- `mapper/` — Entity ↔ DTO conversion
- `exception/` — Custom domain exceptions + centralized `@RestControllerAdvice` (`ApiExceptionHandler`)
- `client/` *(in `enrollment-service`)* — `@FeignClient` interfaces (`StudentClient`, `CourseClient`)

---

## Services & Ports

| Service / Container | Port (Host → Container) | Database | Purpose |
|---|---|---|---|
| `api-gateway` | `8080` → `8080` | — | Single API entry point & route forwarding |
| `eureka-server` | `8761` → `8761` | — | Service discovery dashboard & registry |
| `student-service` | `8081` → `8081` | `student_db` | Student CRUD & email/phone uniqueness |
| `course-service` | `8082` → `8082` | `course_db` | Course CRUD & course name uniqueness |
| `enrollment-service` | `8083` → `8083` | `enrollment_db` | Enrollment CRUD & student/course verification |
| `student-db` | `5433` → `5432` | `student_db` | PostgreSQL 17 instance for students |
| `course-db` | `5434` → `5432` | `course_db` | PostgreSQL 17 instance for courses |
| `enrollment-db` | `5435` → `5432` | `enrollment_db` | PostgreSQL 17 instance for enrollments |

---

## How to Run the Project

### Prerequisites
- **Docker Desktop** (or Docker Engine + Docker Compose v2)
- **JDK 21** (if building JARs or running services locally)

### Option 1: Run Full Stack with Docker Compose (Recommended)

> **Important:** Each `Dockerfile` copies its pre-built JAR from `target/<service>-0.0.1-SNAPSHOT.jar`. After any code change, rebuild the JARs before running `docker compose up --build`.

#### 1. Package all 5 services

**Windows (PowerShell):**
```powershell
foreach ($svc in @("eureka-server", "api-gateway", "student-service", "course-service", "enrollment-service")) {
    Push-Location $svc
    .\mvnw.cmd clean package -DskipTests
    Pop-Location
}
```

**Linux / macOS (Bash):**
```bash
for svc in eureka-server api-gateway student-service course-service enrollment-service; do
  (cd "$svc" && ./mvnw clean package -DskipTests)
done
```

#### 2. Build & start all containers

```bash
docker compose up --build -d
```

#### 3. Stop containers

```bash
# Stop services (keeps PostgreSQL data volumes)
docker compose down

# Stop services and wipe all database volumes
docker compose down -v
```

---

### Option 2: Run Locally with Maven + Docker Databases

1. **Start only the PostgreSQL databases:**
   ```bash
   docker compose up -d student-db course-db enrollment-db
   ```

2. **Start `eureka-server` first:**
   ```powershell
   cd eureka-server
   .\mvnw.cmd spring-boot:run
   ```

3. **Start the remaining services in separate terminals** (pointing DB & Eureka URLs to `localhost`):

   - **Student Service (`8081`):**
     ```powershell
     cd student-service
     .\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--spring.datasource.url=jdbc:postgresql://localhost:5433/student_db --eureka.client.service-url.defaultZone=http://localhost:8761/eureka/"
     ```
   - **Course Service (`8082`):**
     ```powershell
     cd course-service
     .\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--spring.datasource.url=jdbc:postgresql://localhost:5434/course_db --eureka.client.service-url.defaultZone=http://localhost:8761/eureka/"
     ```
   - **Enrollment Service (`8083`):**
     ```powershell
     cd enrollment-service
     .\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--spring.datasource.url=jdbc:postgresql://localhost:5435/enrollment_db --eureka.client.service-url.defaultZone=http://localhost:8761/eureka/"
     ```
   - **API Gateway (`8080`):**
     ```powershell
     cd api-gateway
     .\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--eureka.client.service-url.defaultZone=http://localhost:8761/eureka/"
     ```

---

## How to Check & Verify Everything

### 1. Check Container Status & Eureka Registration
```bash
# Verify all 8 containers are Up
docker compose ps

# Follow logs if needed
docker compose logs -f eureka-server api-gateway student-service course-service enrollment-service
```
Open **[http://localhost:8761](http://localhost:8761)** in your browser and make sure these 4 services are registered:
- `API-GATEWAY`
- `STUDENT-SERVICE`
- `COURSE-SERVICE`
- `ENROLLMENT-SERVICE`

### 2. Check Gateway Health & Routes
```bash
curl http://localhost:8080/actuator/health
curl http://localhost:8080/actuator/gateway/routes
```

### 3. Run Automated Tests

```powershell
# Services that do not require an external DB for tests (H2 or no-DB)
foreach ($svc in @("eureka-server", "api-gateway", "student-service", "course-service")) {
    Push-Location $svc
    .\mvnw.cmd test
    Pop-Location
}
```

> **Note on `enrollment-service` tests:** Unlike `student-service` and `course-service`, `enrollment-service` does not include H2 in `pom.xml`. Start `enrollment-db` first and pass `DB_URL`:
```powershell
docker compose up -d enrollment-db
cd enrollment-service
$env:DB_URL="jdbc:postgresql://localhost:5435/enrollment_db"
.\mvnw.cmd test
```

### 4. End-to-End Functional Check (Workflow Test)

Run these commands sequentially against `http://localhost:8080`:

```bash
# 1. Create a student
curl -X POST http://localhost:8080/api/student \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice Rahman","email":"alice@example.com","phone":"01711000001"}'

# 2. Create a course
curl -X POST http://localhost:8080/api/courses \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Spring Boot Microservices","instructor":"John Doe","duration":12,"fee":250.0}'

# 3. Enroll student 1 in course 1 (verifies both via OpenFeign)
curl -X POST http://localhost:8080/api/enrollments \
  -H "Content-Type: application/json" \
  -d '{"studentId":1,"courseId":1}'

# 4. List all enrollments
curl http://localhost:8080/api/enrollments

# 5. Verify duplicate enrollment protection (expects 409 Conflict)
curl -i -X POST http://localhost:8080/api/enrollments \
  -H "Content-Type: application/json" \
  -d '{"studentId":1,"courseId":1}'

# 6. Verify missing student/course protection (expects 404 Not Found)
curl -i -X POST http://localhost:8080/api/enrollments \
  -H "Content-Type: application/json" \
  -d '{"studentId":999,"courseId":1}'
```

---

## API Reference (via API Gateway)

Base URL: **`http://localhost:8080`**

### Student Service (`/api/student`)

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `POST` | `/api/student` | Register a student | `{ "name", "email", "phone" }` |
| `GET` | `/api/student` | List all students | — |
| `GET` | `/api/student/{id}` | Get student by ID | — |
| `PUT` | `/api/student/{id}` | Update student by ID | `{ "name", "email", "phone" }` |
| `DELETE` | `/api/student/{id}` | Delete student by ID | — |

### Course Service (`/api/courses`)

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `POST` | `/api/courses` | Create a course | `{ "courseName", "instructor", "duration", "fee" }` |
| `GET` | `/api/courses` | List all courses | — |
| `GET` | `/api/courses/{id}` | Get course by ID | — |
| `PUT` | `/api/courses/{id}` | Update course by ID | `{ "courseName", "instructor", "duration", "fee" }` |
| `DELETE` | `/api/courses/{id}` | Delete course by ID | — |

### Enrollment Service (`/api/enrollments`)

| Method | Endpoint | Description | Request Body |
|---|---|---|---|
| `POST` | `/api/enrollments` | Enroll a student in a course | `{ "studentId", "courseId" }` |
| `GET` | `/api/enrollments` | List all enrollments | — |
| `GET` | `/api/enrollments/{id}` | Get enrollment by ID | — |
| `PUT` | `/api/enrollments/{id}` | Update an enrollment | `{ "studentId", "courseId" }` |
| `DELETE` | `/api/enrollments/{id}` | Delete enrollment by ID | — |

---

## Validation & Error Handling

All business services share a standardized JSON error format via `@RestControllerAdvice` (`ApiExceptionHandler`):

| HTTP Status | Trigger | Example Message |
|---|---|---|
| `400 Bad Request` | Bean validation failure (`@Valid`) | `"Validation failed"` with field-level `errors` map |
| `400 Bad Request` | Non-404 OpenFeign communication failure | `"External service communication failure: ..."` |
| `404 Not Found` | Missing Student, Course, or Enrollment ID | `"Student not found with id: 99"` / `"Target student or course not found"` |
| `409 Conflict` | Duplicate email, phone, course name, or `(studentId, courseId)` pair | `"Student is already enrolled in this course"` |

---

## Configuration & Environment Variables

| Service | Property / Env Var | Default Value |
|---|---|---|
| `eureka-server` | `server.port` | `8761` |
| `api-gateway` | `server.port` | `8080` |
| `api-gateway` | `eureka.client.service-url.defaultZone` | `http://eureka-server:8761/eureka/` |
| `student-service` | `DB_URL` | `jdbc:postgresql://student-db:5432/student_db` |
| `student-service` | `eureka.client.service-url.defaultZone` | `http://eureka-server:8761/eureka/` |
| `course-service` | `DB_URL` | `jdbc:postgresql://course-db:5432/course_db` |
| `course-service` | `EUREKA_URI` | `http://eureka-server:8761/eureka/` |
| `enrollment-service` | `DB_URL` | `jdbc:postgresql://enrollment-db:5432/enrollment_db` |
| `enrollment-service` | `EUREKA_URI` | `http://eureka-server:8761/eureka/` |

> Default PostgreSQL credentials in `docker-compose.yaml` and `application.yaml`: username `postgres`, password `postgres`.

---

## Troubleshooting

- **Gateway returns `503 Service Unavailable` right after startup:**  
  Services take ~30–45 seconds to finish registering with Eureka and syncing the registry cache. Check [http://localhost:8761](http://localhost:8761) until all 4 clients appear, then retry.
- **Docker build doesn't reflect recent Java changes:**  
  Because each `Dockerfile` copies `target/*.jar`, re-run `.\mvnw.cmd clean package -DskipTests` in the updated module(s) before `docker compose up --build -d`.
- **Database connection refused when running locally outside Docker:**  
  Ensure `student-db`, `course-db`, and `enrollment-db` are running and override `DB_URL` to use `localhost` with ports `5433`, `5434`, and `5435`.
