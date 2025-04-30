# Data Flow

This page provides an overview of how data moves through the KUETX Learning Management System, from user interactions on the frontend to data processing on the backend and storage in the database.

---

## High-Level Data Flow Overview

The data flow in KUETX can be divided into three main phases:

1. **User Interaction (Frontend)**  
2. **Data Processing (Backend)**  
3. **Data Storage (Database)**  

The communication between the frontend and backend happens via RESTful APIs.

---

## 1. User Interaction (Frontend)

When a user interacts with the system (logging in, enrolling in a course, posting content, etc.), the frontend (React.js) handles the following:

- **User Actions**  
  The user clicks buttons, submits forms, or interacts with various UI components.
  
- **API Calls**  
  Each action triggers an API call (e.g., `POST`, `GET`, `PUT`, `DELETE`) to the backend.
  
- **Token Management**  
  The frontend stores the JWT (access and refresh tokens) in secure storage (localStorage/sessionStorage) to maintain authentication status.

---

## 2. Data Processing (Backend)

The backend (Django) handles incoming API requests from the frontend, processes the data, and interacts with the database:

- **Request Handling**  
  Django views (with the help of Django REST Framework) handle API requests.
  
- **Authentication**  
  Every API call (except public endpoints) is authenticated using JWT tokens to ensure the user has the appropriate permissions.

- **Business Logic**  
  The backend processes the request data. For example:
  - Verifying login credentials
  - Checking if a course is available for enrollment
  - Storing exam submissions and calculating results

- **Response Generation**  
  Once the data is processed, the backend sends a response back to the frontend, which includes:
  - Status code (200, 201, etc.)
  - Data (user profile, course content, exam results, etc.)

---

## 3. Data Storage (Database)

The database (PostgreSQL) is where all the persistent data is stored. The backend interacts with the database through Django’s ORM (Object-Relational Mapping) system.

- **Data Models**  
  Data is stored in tables defined by Django models. Examples of models:
  - **User**: Stores account information (email, password, roles).
  - **Course**: Stores course details (title, description, content).
  - **Exam**: Stores exam questions, options, and answers.
  
- **Queries**  
  Backend sends queries to the database based on the user's request, using Django’s ORM to retrieve, insert, update, or delete data.

- **Transactions**  
  For operations that involve multiple steps (e.g., enrolling in a course), transactions are used to ensure data integrity.

---

## Data Flow Diagram (Optional)

If you'd like to visualize this process, here’s a simple data flow diagram:
[Frontend] --> [API Call] --> [Backend] --> [Database]

## Example Data Flow (Course Enrollment)

1. The **student** clicks "Enroll" on a course page.
2. The **frontend** sends a `POST` request to the `/courses/enroll/` endpoint with the course ID.
3. The **backend** checks if the student is eligible and then adds an enrollment record in the database.
4. The **backend** sends a success message back to the frontend, confirming enrollment.
5. The **frontend** updates the UI to show the student’s new enrollment status.

---

## Summary

The KUETX system ensures secure, efficient data flow across its components. Each phase of the data flow — from user interaction to database storage — is optimized for performance and integrity.


