# Tech Stack

This page provides a breakdown of the technologies used to build the KUETX Learning Management System. We selected modern and widely adopted tools to ensure the platform is scalable, maintainable, and developer-friendly.

---

## Frontend

**React.js**  
A JavaScript library for building dynamic and responsive user interfaces. It allows us to build reusable components and manage application state effectively.

**Tailwind CSS**  
A utility-first CSS framework that enables rapid UI development with consistent styling.

---

## Backend

**Django**  
A high-level Python web framework that promotes rapid development and clean, pragmatic design. It handles user management, API endpoints, and server-side logic.

**Django REST Framework (DRF)**  
A powerful and flexible toolkit for building Web APIs on top of Django. It provides the ability to serialize data and define endpoint permissions.

---

## Authentication

**Simple JWT (JSON Web Token)**  
Used for stateless, secure user authentication. It generates and verifies tokens to ensure user sessions are managed securely.

---

## Database

**PostgreSQL**  
A robust and reliable relational database system used to store user data, course content, exam records, and more.

---

## DevOps

**GitHub Actions**  
Used for continuous integration (CI). It automatically runs tests, checks code quality, and deploys changes upon push events.

**SonarCloud**  
A code quality tool that helps identify bugs, code smells, and security vulnerabilities in both frontend and backend code.

---

## Deployment

**Railway**  
Used to deploy the Django backend and PostgreSQL database in a cloud environment.

**Netlify**  
Hosts the React frontend, providing fast and reliable static site delivery.

