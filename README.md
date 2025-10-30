# Healthcare Appointment System

Full-stack application with React frontend and Spring Boot backend using MySQL.

## Structure
- `backend/`: Spring Boot (Java 17, Maven)
- `frontend/`: React (Vite)

## Prerequisites
- Java 17+
- Maven 3.9+
- Node.js 18+
- MySQL 8+

## Backend Setup
1. Create a MySQL user and database or use existing root user (not recommended for prod):
```
CREATE DATABASE healthcare;
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'strong_password';
GRANT ALL PRIVILEGES ON healthcare.* TO 'app_user'@'localhost';
FLUSH PRIVILEGES;
```
2. Set environment variables (Windows PowerShell):
```
$env:DB_USERNAME="app_user"
$env:DB_PASSWORD="strong_password"
```
3. Run the backend:
```
# from backend directory
mvn spring-boot:run
```
The API will be available at `http://localhost:8080`.

## Frontend Setup
1. Install dependencies:
```
# from frontend directory
npm install
```
2. Create `.env` from `.env.example` and adjust if needed.
3. Start the dev server:
```
npm run dev
```
The app runs at `http://localhost:5173`.

## APIs (summary)
- `POST /api/patients` — create patient
- `GET /api/patients` — list patients
- `POST /api/doctors` — create doctor
- `GET /api/doctors` — list doctors
- `POST /api/appointments` — book appointment
- `PUT /api/appointments/{id}` — reschedule
- `DELETE /api/appointments/{id}` — cancel
- `GET /api/appointments/by-patient/{patientId}` — appointments for patient
- `GET /api/appointments/by-doctor/{doctorId}` — appointments for doctor

## Notes
- CORS allows `http://localhost:5173` by default. Update in `HealthcareAppointmentApplication.java` if needed.
- Time format: send and receive ISO-8601 date-times, e.g., `2025-09-22T10:30:00`.
- This is a basic scaffold. Add authentication, audit logs, role-based access control, and email/SMS reminders for production use.
