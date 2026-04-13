# 🏥 Hospital Appointment Management System

A production-grade **Spring Boot** backend for managing doctor–patient appointments with role-based security, conflict detection, and async email notifications.

---

## Tech Stack

| Layer          | Technology                            |
|----------------|---------------------------------------|
| Language       | Java 17                               |
| Framework      | Spring Boot 3.2, Spring MVC           |
| ORM            | Hibernate 6 / Spring Data JPA         |
| Database       | MySQL 8                               |
| Security       | Spring Security + JWT (HS256)         |
| Email          | Spring Mail (Gmail SMTP)              |
| Documentation  | Swagger / OpenAPI 3 (SpringDoc)       |
| Testing        | JUnit 5, Mockito, MockMvc             |
| Build          | Maven 3                               |

---

## OOP Design

```
User (abstract entity — JOINED inheritance)
 ├── Patient  (users + patients table)
 └── Doctor   (users + doctors table)
```

- **Inheritance** → `User → Patient / Doctor` via `@Inheritance(JOINED)`
- **Encapsulation** → all fields private, exposed via Lombok getters/setters
- **Polymorphism** → `getFullName()` on `User`, used consistently across roles

---

## Hibernate Mapping

| Relationship        | Type       | Strategy          |
|---------------------|------------|-------------------|
| Doctor → Department | ManyToOne  | EAGER             |
| Doctor → Slots      | OneToMany  | LAZY + CASCADE ALL|
| Doctor → Appointments | OneToMany | LAZY             |
| Patient → Appointments | OneToMany | LAZY            |
| Appointment → Doctor/Patient | ManyToOne | EAGER       |

---

## Database Schema

```
users           (id, first_name, last_name, email, password, phone, role, active, ...)
  ├── patients  (user_id FK, dob, gender, blood_group, address, medical_history, ...)
  └── doctors   (user_id FK, specialization, qualification, experience_years, reg_no, fee, dept_id FK)

departments     (id, name, description, location)

available_slots (id, doctor_id FK, day_of_week, start_time, end_time, available, max_patients)
                UNIQUE(doctor_id, day_of_week, start_time)

appointments    (id, patient_id FK, doctor_id FK, appointment_date, start_time, end_time,
                 status, symptoms, notes, prescription, booked_at, cancelled_at, reason)
                INDEX(doctor_id, appointment_date)
```

---

## Project Structure

```
src/
├── main/java/com/hospital/appointment/
│   ├── HospitalAppointmentApplication.java
│   ├── config/
│   │   ├── AppConfig.java           # ModelMapper, Swagger beans
│   │   ├── DataInitializer.java     # Seeds admin + departments
│   │   └── SecurityConfig.java      # JWT filter chain, role access rules
│   ├── controller/
│   │   ├── AuthController.java      # POST /api/auth/login|register
│   │   ├── AppointmentController.java
│   │   ├── DoctorController.java
│   │   └── OtherControllers.java    # Patient, Department, Slot controllers
│   ├── dto/
│   │   ├── ApiResponse.java         # Generic wrapper: {success, message, data, statusCode}
│   │   ├── AuthResponse.java
│   │   ├── Requests.java
│   │   └── Responses.java
│   ├── entity/
│   │   ├── User.java                # Abstract base (JOINED inheritance)
│   │   ├── Patient.java
│   │   ├── Doctor.java
│   │   ├── Department.java
│   │   ├── Appointment.java
│   │   └── AvailableSlot.java
│   ├── exception/
│   │   ├── AppointmentConflictException.java
│   │   ├── DuplicateResourceException.java
│   │   ├── GlobalExceptionHandler.java
│   │   ├── InvalidRequestException.java
│   │   └── ResourceNotFoundException.java
│   ├── repository/
│   │   ├── AppointmentRepository.java  # Conflict detection JPQL query
│   │   ├── AvailableSlotRepository.java
│   │   ├── DepartmentRepository.java
│   │   ├── DoctorRepository.java
│   │   ├── PatientRepository.java
│   │   └── UserRepository.java
│   ├── security/
│   │   ├── CustomUserDetailsService.java
│   │   └── JwtAuthenticationFilter.java
│   ├── service/
│   │   ├── AppointmentService.java  # Interface
│   │   ├── AuthService.java
│   │   ├── EmailService.java        # @Async HTML email templates
│   │   └── impl/
│   │       ├── AppointmentServiceImpl.java  # Conflict + slot algorithms
│   │       ├── DepartmentServiceImpl.java
│   │       ├── DoctorServiceImpl.java
│   │       ├── PatientServiceImpl.java
│   │       └── SlotServiceImpl.java
│   └── util/
│       └── JwtUtil.java
├── main/resources/
│   └── application.properties
└── test/java/com/hospital/appointment/
    ├── controller/
    │   └── AuthControllerTest.java   # MockMvc tests
    └── service/
        └── AppointmentServiceTest.java  # Mockito unit tests
```

---

## Getting Started

### 1. Prerequisites

- Java 17+
- Maven 3.8+
- MySQL 8 running locally

### 2. Database Setup

```sql
CREATE DATABASE hospital_db;
-- The app auto-creates tables via Hibernate ddl-auto=update
```

### 3. Configure `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/hospital_db?...
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.mail.username=your-gmail@gmail.com
spring.mail.password=your-app-password        # Gmail App Password, not account password
```

### 4. Run

```bash
mvn spring-boot:run
```

App starts on **http://localhost:8080**

### 5. Swagger UI

```
http://localhost:8080/swagger-ui.html
```

Authenticate: click **Authorize** → enter `Bearer <token>`

---

## Default Admin Credentials

```
Email    : admin@hospital.com
Password : Admin@1234
```

These are seeded automatically on first run by `DataInitializer`.

---

## API Reference

### Authentication (Public)

| Method | Endpoint             | Description             | Role   |
|--------|----------------------|-------------------------|--------|
| POST   | `/api/auth/login`    | Login — returns JWT     | All    |
| POST   | `/api/auth/register` | Patient self-register   | Public |

**Login request:**
```json
{ "email": "admin@hospital.com", "password": "Admin@1234" }
```

**Login response:**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "tokenType": "Bearer",
    "role": "ADMIN",
    "fullName": "System Admin"
  }
}
```

---

### Appointments

| Method | Endpoint                           | Role              | Description          |
|--------|------------------------------------|-------------------|----------------------|
| POST   | `/api/appointments?patientId=1`    | PATIENT / ADMIN   | Book appointment     |
| GET    | `/api/appointments/{id}`           | Authenticated     | Get by ID            |
| GET    | `/api/appointments/patient/{id}`   | PATIENT / ADMIN   | Patient history      |
| GET    | `/api/appointments/doctor/{id}`    | DOCTOR / ADMIN    | Doctor schedule      |
| GET    | `/api/appointments/doctor/{id}/date?date=2024-06-15` | DOCTOR/ADMIN | By date |
| GET    | `/api/appointments`                | ADMIN             | All appointments     |
| PUT    | `/api/appointments/{id}/confirm`   | DOCTOR / ADMIN    | Confirm              |
| PUT    | `/api/appointments/{id}/complete`  | DOCTOR / ADMIN    | Complete + Rx        |
| PUT    | `/api/appointments/{id}/cancel`    | Authenticated     | Cancel               |

**Book appointment:**
```json
{
  "doctorId": 1,
  "appointmentDate": "2024-06-20",
  "startTime": "09:00",
  "endTime": "09:30",
  "symptoms": "Chest pain and breathlessness"
}
```

---

### Doctors

| Method | Endpoint                              | Role    | Description           |
|--------|---------------------------------------|---------|-----------------------|
| GET    | `/api/doctors/public`                 | Public  | All active doctors    |
| GET    | `/api/doctors/public/{id}`            | Public  | Get doctor            |
| GET    | `/api/doctors/public/search?specialization=cardio` | Public | Search |
| GET    | `/api/doctors/public/dept/{deptId}`   | Public  | By department         |
| POST   | `/api/doctors`                        | ADMIN   | Create doctor         |
| PUT    | `/api/doctors/{id}`                   | ADMIN   | Update doctor         |
| DELETE | `/api/doctors/{id}`                   | ADMIN   | Deactivate doctor     |

---

### Departments

| Method | Endpoint               | Role    |
|--------|------------------------|---------|
| GET    | `/api/departments`     | Public  |
| GET    | `/api/departments/{id}`| Public  |
| POST   | `/api/departments`     | ADMIN   |
| PUT    | `/api/departments/{id}`| ADMIN   |
| DELETE | `/api/departments/{id}`| ADMIN   |

---

### Availability Slots

| Method | Endpoint                                  | Role    |
|--------|-------------------------------------------|---------|
| GET    | `/api/slots/doctor/{id}`                  | Auth    |
| GET    | `/api/slots/doctor/{id}/day?day=MONDAY`   | Auth    |
| POST   | `/api/slots`                              | ADMIN   |
| PUT    | `/api/slots/{id}/toggle`                  | ADMIN   |
| DELETE | `/api/slots/{id}`                         | ADMIN   |

---

## Scheduling Algorithms

### 1. Slot Availability Check
When booking, the service verifies the requested day/time falls within a doctor's configured `AvailableSlot`:
```
slot.startTime <= request.startTime  &&  slot.endTime >= request.endTime
```

### 2. Conflict Detection (Overlap Query)
Uses JPQL to detect overlapping bookings in O(1) (indexed DB query):
```
existing.startTime < request.endTime  AND  existing.endTime > request.startTime
```
Any PENDING or CONFIRMED appointment in that window causes a `409 Conflict` response.

### 3. Status Machine
```
PENDING ──► CONFIRMED ──► COMPLETED
   │              │
   └──────────────┴──► CANCELLED
```
Invalid transitions throw `InvalidRequestException`.

---

## Error Response Format

All errors return a consistent JSON shape:
```json
{
  "success": false,
  "message": "Doctor not found with id: '99'",
  "statusCode": 404
}
```

Validation errors include field-level detail:
```json
{
  "success": false,
  "message": "Validation failed",
  "data": {
    "email": "must be a well-formed email address",
    "password": "size must be between 8 and 20"
  },
  "statusCode": 400
}
```

---

## Running Tests

```bash
mvn test
```

Tests use H2 in-memory DB (no MySQL needed) via `application-test.properties`.

**Test coverage:**
- `AppointmentServiceTest` — 8 unit tests (Mockito): booking, conflicts, status transitions
- `AuthControllerTest` — 3 MockMvc tests: login success, bad credentials, validation

---

## Email Notifications

Sent asynchronously (`@Async`) so they never block API responses:

| Trigger               | Recipients          | Template                  |
|-----------------------|---------------------|---------------------------|
| Appointment booked    | Patient             | HTML with appointment details, status PENDING |
| Appointment confirmed | Patient             | HTML with confirmation     |
| Appointment cancelled | Patient + Doctor    | HTML with reason           |

Configure Gmail App Password at `spring.mail.password` (not your Google account password).

---

## Security Summary

| Token          | JWT HS256, 24h expiry                  |
|----------------|----------------------------------------|
| Passwords      | BCrypt encoded                         |
| Session        | Stateless (no server-side sessions)    |
| Role header    | `Authorization: Bearer <token>`        |
| Method security| `@PreAuthorize("hasRole('ADMIN')")`    |
