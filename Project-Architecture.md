# Project Architecture

The KUETX Learning Management System follows a modular, service-oriented architecture that separates concerns between the frontend, backend, and database layers. This design ensures better scalability, maintainability, and clarity during development.

---

## High-Level Overview

The system is divided into three main components:

1. **Frontend (Client)** – Built using React.js
2. **Backend (API Server)** – Built using Django and Django REST Framework
3. **Database** – Managed using PostgreSQL

All communication between frontend and backend is handled through secure RESTful APIs.

---

## Folder Structure
Here’s the directory structure of the **Seagull LMS** project:

```
seagull
├── frontend
│   ├── public
│   │   └── assets
│   ├── src
│   │   ├── assets
│   │   ├── components
│   │   │   ├── admin
│   │   │   ├── courses
│   │   │   ├── forum
│   │   │   ├── landingpage
│   │   │   ├── profile
│   │   │   ├── quiz
│   │   │   └── shared
│   │   ├── pages
│   │   ├── services
│   │   └── context
├── server
│   ├── requirements.txt
│   └── backend
│       ├── ai_utils
│       ├── course
│       ├── quiz
│       ├── forum
│       ├── user
├── README.md
├── LICENSE
└── .github
    └── workflows
```

## Deployment Architecture

- **Frontend** is deployed on Netlify (static deployment).
- **Backend** and **Database** are deployed on Railway.
- GitHub Actions automates testing and deployment pipelines on code changes.
