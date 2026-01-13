# Machine Events Backend (Backend Intern Assignment)

A Spring Boot backend service to ingest machine events from factory machines, store them in MySQL, and expose statistics APIs.

---

## ✅ Tech Stack
- Java 17
- Spring Boot 3
- Spring Web (REST APIs)
- Spring Data JPA (Hibernate)
- MySQL (Main DB)
- H2 (In-memory DB for tests)
- JUnit 5 + MockMvc

---

## ✅ Project Features

### 1) Batch Event Ingestion
- Endpoint: **POST** `/events/batch`
- Accepts batch JSON array of events
- Validates events according to assignment rules
- Supports dedupe/update using `eventId`
- `receivedTime` is generated server-side (request value ignored)

### 2) Machine Health Stats
- Endpoint: **GET** `/stats`
- Returns:
  - `eventsCount`
  - `defectsCount` (ignores `defectCount = -1`)
  - `avgDefectRate`
  - `status` = Healthy / Warning

### 3) Top Defect Lines
- Endpoint: **GET** `/stats/top-defect-lines`
- Aggregates events per `lineId` for a factory
- Sorts descending by defects
- Supports `limit`

---

## ✅ Rules Implemented (Assignment Requirements)

### Validation Rules
- `durationMs < 0` → rejected
- `durationMs > 6 hours` → rejected
- `eventTime` > 15 minutes in the future → rejected

### Dedupe / Update
- Same `eventId` + identical payload → **deduped**
- Same `eventId` + different payload → **updated**

### Special Defect Rule
- `defectCount = -1` means unknown
- Stored in DB but ignored in defect statistics

### Stats Time Window
- `start` is inclusive
- `end` is exclusive
- Uses `eventTime` for filtering

---

## ✅ Database Setup (MySQL)

### 1) Create database
Run in MySQL:
CREATE DATABASE machine_events_db;

Configure Spring Boot database connection
spring.application.name=machine-events-backend

spring.datasource.url=jdbc:mysql://localhost:3306/machine_events_db
spring.datasource.username=root
spring.datasource.password=root123
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

✅ How to Run the Application
mvn spring-boot:run
App runs at:
http://localhost:8080

✅ API Usage
✅ 1) Batch Ingest API

POST /events/batch

Request Body
[
  {
    "eventId": "E-1",
    "eventTime": "2026-01-12T12:00:00Z",
    "machineId": "M-001",
    "durationMs": 5000,
    "defectCount": 1,
    "factoryId": "F01",
    "lineId": "L01"
  },
  {
    "eventId": "E-2",
    "eventTime": "2026-01-12T12:10:00Z",
    "machineId": "M-001",
    "durationMs": 6000,
    "defectCount": -1,
    "factoryId": "F01",
    "lineId": "L01"
  }
]
Response
{
  "accepted": 2,
  "deduped": 0,
  "updated": 0,
  "rejected": 0,
  "rejections": []
}

✅ 2) Machine Stats API

GET /stats

Example
GET /stats?machineId=M-001&start=2026-01-12T00:00:00Z&end=2026-01-13T00:00:00Z
Response Example
{
  "machineId": "M-001",
  "eventsCount": 2,
  "defectsCount": 1,
  "avgDefectRate": 0.041666666666666664,
  "status": "Healthy"
}

✅ 3) Top Defect Lines API

GET /stats/top-defect-lines

Example
GET /stats/top-defect-lines?factoryId=F01&from=2026-01-12T00:00:00Z&to=2026-01-13T00:00:00Z&limit=10
Response Example
[
  {
    "lineId": "L01",
    "totalDefects": 1,
    "eventCount": 2,
    "defectsPercent": 50.0
  }
]
✅ How to Run Tests

Tests use:

src/test/resources/application-test.properties

Profile: test

Database: H2 in-memory

Run:

mvn test
