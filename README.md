# IntraChat

**A full-stack work execution and collaboration platform built around a Java/Spring Boot backend.**

IntraChat connects project discussions, task management and workflow clarification in a unified workspace. The platform combines authenticated access, project-level authorization, persistent application workflows and task-clarity analysis.

## Architecture

![High-level IntraChat architecture](architecture/overview.svg)

- **React frontend:** provides the workspace interface, browser-local demo mode and backend-connected work mode.
- **Spring Boot REST API:** coordinates application services, validates requests and enforces role and project access controls.
- **MySQL:** stores application records through Spring Data JPA.
- **Python/FastAPI ML service:** supports task-clarity and communication-risk analysis through backend integration.

## Implemented Features

- JWT authentication, password hashing and role-based authorization.
- Project-level access controls and team administration.
- Project, task and subtask management.
- Project and task discussions.
- Blocker tracking, clarification logs and escalation workflows.
- Employee invitation management and notifications.
- Task-clarity and communication-risk analysis.
- Demo and backend-connected application modes.

## Technologies

| Area | Technologies |
|---|---|
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA, JWT |
| Persistence | MySQL; H2 for persistence tests |
| Frontend | React, Vite, Tailwind CSS |
| ML service | Python, FastAPI, scikit-learn |
| Testing | JUnit, Mockito, MockMvc, Node.js test runner, pytest |

## Engineering Contribution

My work spans application development, integration of the Java backend, React frontend and Python service, cross-component debugging, and testing.

The project demonstrates practical experience with REST API development, authentication and authorization, relational persistence, service integration and automated verification.

## Testing and Deployment

IntraChat has undergone extensive testing and has previously been deployed.

A focused portfolio validation on **3 December 2026** recorded the following passing automated tests:

| Component | Passing tests | Areas exercised |
|---|---:|---|
| Java backend | 276 | Services, controllers, authorization and H2 persistence |
| React frontend | 300 | State, services, repositories and application contracts |
| Python ML service | 104 | Runtime behaviour, API contracts and model inference |
| **Total** | **680** | |

Additional checks passed for frontend lint, production builds, PWA asset generation, backend Maven verification and executable JAR packaging. Browser smoke checks confirmed the demo dashboard and task board rendered.

The December 3 portfolio run revalidated these automated suites and build outputs. It did not independently repeat every earlier live deployment and integration test.

## Application Screenshots

These genuine application captures show the existing interface in demo mode with generic example data. Displayed counts, dates and scores illustrate the demo workspace.

### Dashboard

![IntraChat dashboard with demo data](screenshots/dashboard.png)

### Task Management

![IntraChat task management with demo data](screenshots/tasks.png)

### Insights and Analytics

![IntraChat insights and analytics with demo data](screenshots/insights.png)

### Blocker Tracking

![IntraChat blocker tracking with demo data](screenshots/blockers.png)

## Showcase Scope

This showcase presents a high-level architectural and functional overview. The complete implementation, source code and proprietary project assets remain private.
