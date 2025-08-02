# 🏥 Hospital Management System - Spring Boot Backend

This is a Hospital Management System backend built using **Spring Boot**, providing role-based access and management features for Admins, Doctors, and Patients. The system supports appointment management, doctor listings, and patient profiles with secure RESTful APIs.

---

## 📁 Project Structure

The backend exposes APIs through the following controllers:

- **AdminController**: Admin-specific endpoints for managing patients.
- **DoctorController**: Doctor-specific endpoints to view appointments.
- **HospitalController**: Public endpoints to list doctors.
- **PatientController**: Patient-specific endpoints to book appointments and view profile.

---

## ⚙️ Technologies Used

- **Java 17+**
- **Spring Boot 3**
- **Spring Security**
- **Spring Data JPA**
- **Lombok**
- **H2/PostgreSQL (configurable)**
- **Maven**

---

## 🧩 API Endpoints

### 🔐 Admin Endpoints (`/admin`)

| Method | Endpoint           | Description                        | Auth Role |
|--------|--------------------|------------------------------------|-----------|
| GET    | `/admin/patients`  | Get all patients (paginated)       | Admin     |

---

### 🩺 Doctor Endpoints (`/doctors`)

| Method | Endpoint              | Description                             | Auth Role |
|--------|-----------------------|-----------------------------------------|-----------|
| GET    | `/doctors/appointments` | View all appointments for a doctor      | Doctor    |

---

### 🌐 Public Endpoints (`/public`)

| Method | Endpoint           | Description              | Auth Role |
|--------|--------------------|--------------------------|-----------|
| GET    | `/public/doctors`  | Get all registered doctors | Public    |

---

### 👤 Patient Endpoints (`/patients`)

| Method | Endpoint               | Description                      | Auth Role |
|--------|------------------------|----------------------------------|-----------|
| POST   | `/patients/appointments` | Book a new appointment           | Patient   |
| GET    | `/patients/profile`     | Get patient's profile information | Patient   |

---

## 🔐 Security

- Role-based access control implemented via **Spring Security**.
- Authenticated endpoints use JWT/session (depending on config).
- Currently hardcoded ID used for testing; can be replaced with session-based or JWT-based ID fetching.

---

## 🚀 How to Run

1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/hospital-management-backend.git
   cd hospital-management-backend
