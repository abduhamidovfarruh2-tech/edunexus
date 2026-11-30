# EduNexus — System Architecture

## 1. Architecture Overview

EduNexus will initially use a modular client-server architecture.

The frontend communicates with the backend through APIs. The backend manages business logic, authentication, database operations, assignment workflows, and communication with supporting services.

## 2. Planned Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React | User interface |
| Backend | Python, FastAPI | API and business logic |
| Database | PostgreSQL | Persistent application data |
| Cache | Redis | Caching and temporary data |
| Background processing | Task queue (to be selected) | Long-running tasks |
| Code execution | Isolated containers | Safe execution of student submissions |
| Deployment | Docker | Consistent application environments |

These are initial technology choices, not irreversible decisions.

## 3. High-Level System Structure

```text
                 STUDENTS / TEACHERS
                          |
                          v
                  REACT FRONTEND
                          |
                          v
                    FASTAPI API
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
      AUTHENTICATION   COURSE MODULE   ASSIGNMENT MODULE
          |               |               |
          +---------------+---------------+
                          |
                          v
                   SERVICE LAYER
                          |
             +------------+------------+
             |            |            |
             v            v            v
         PostgreSQL     Redis     Evaluation Engine
                                      |
                                      v
                              Isolated Execution
```

## 4. Repository Organization

```text
edunexus/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── core/
│   │   ├── db/
│   │   └── main.py
│   │
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── layouts/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   └── package.json
│
├── docs/
│
├── infrastructure/
│   ├── docker/
│   ├── nginx/
│   └── scripts/
│
├── .env.example
├── .gitignore
└── README.md
```

## 5. Backend Modules

### Authentication and Users
- Registration and login.
- Authentication and authorization.
- Student, teacher, and administrator roles.
- User profile management.

### Academic Management
- Courses and classes.
- Subjects and topics.
- Lessons and educational materials.
- Enrollment and access control.

### Assignment Management
- Assignment creation.
- Submission handling.
- Deadlines and submission history.
- Feedback and grading.

### Evaluation Engine
A shared evaluation framework with subject-specific evaluators.

Examples:
- Programming evaluator.
- Mathematics evaluator.
- Physics evaluator.
- Laboratory report evaluator.
- Academic English evaluator.

### Knowledge Verification
- Question banks.
- Assignment-linked questions.
- Timer and scoring.
- Attempt history.
- Teacher configuration.

### Progress and Roadmaps
- Student progress.
- Assessment history.
- Topic completion.
- Prerequisites and skill development.

## 6. Frontend Modules

The React application will contain:

- Authentication pages.
- Student dashboard.
- Teacher dashboard.
- Course and subject pages.
- Lesson viewer.
- Assignment submission interface.
- Assessment interface.
- Progress dashboard.
- Learning roadmap.

Reusable components should be separated from individual pages.

## 7. Database

PostgreSQL will store persistent application data.

Initial entities may include:

- Users
- Roles
- Courses
- Enrollments
- Subjects
- Topics
- Lessons
- LearningMaterials
- Assignments
- Submissions
- EvaluationResults
- Questions
- AssessmentAttempts
- Feedback
- ProgressRecords

The final database schema should be developed from detailed requirements and relationships rather than creating every table immediately.

## 8. Assignment Execution Security

Student code must never be executed directly inside the main backend process.

Code execution should happen in isolated environments with:

- CPU limits.
- Memory limits.
- Execution time limits.
- Restricted filesystem access.
- Restricted or disabled network access.
- Temporary execution directories.
- Cleanup after execution.

The evaluation service should return controlled results to the backend.

## 9. Security and Reliability

Important requirements:

- Secure password storage.
- Role-based access control.
- Input validation.
- File type and size validation.
- Protection against malicious uploads.
- Secure handling of environment variables.
- Server-side assessment timing and scoring.
- Database backups.
- Logging and error handling.
- Tests for critical functionality.

## 10. Development Approach

The system should be modular.

New subjects and evaluation methods should be added without rewriting the entire platform.

The first implementation should prioritize authentication, academic management, assignments, and programming evaluation. Other services can be introduced as the platform grows