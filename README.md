# MediCore

**A Modular Healthcare Management Backend**

MediCore is a backend application designed to support healthcare workflows, including patient management, doctor scheduling, appointments, medical visits, prescriptions, and pharmacy operations.

The project is being developed with Java and Spring Boot, following a modular, feature-oriented architecture and a ticket-driven development workflow.

> **Project Status:** In Development  
> This project is currently in the planning and early development stage. Features listed below represent the planned scope and may evolve during implementation.

---

## Overview

Healthcare systems involve multiple interconnected workflows and domain entities. MediCore aims to model these workflows through a maintainable backend architecture with clear responsibilities, structured APIs, and reliable data management.

The project focuses on:

- Building a realistic, multi-module backend application
- Applying object-oriented programming and domain modeling
- Designing relational database entities and relationships
- Developing RESTful APIs
- Implementing authentication and role-based access control
- Practicing testing, code quality, and professional Git workflows

MediCore is an independent educational and portfolio project inspired by real-world healthcare management systems.

## Planned Features

### Identity & Access Management
- User account management
- Role and permission management
- Authentication and authorization
- JWT-based authentication
- Role-based access control (RBAC)

### Patient Management
- Patient profiles
- Patient medical conditions
- Allergy records
- Patient-doctor relationships
- Patient information management

### Doctor Management
- Doctor profiles and specialties
- Doctor availability rules
- Schedule exceptions
- Doctor-patient relationships

### Appointment Management
- Appointment scheduling
- Appointment lifecycle and status management
- Appointment status history
- Appointment types and validation

### Medical Visits
- Visit records
- Medical reports
- Visit status management
- Patient visit history

### Medication & Prescription
- Medication catalog
- Prescription management
- Prescription items and dosage information
- Prescription status tracking

### Pharmacy Operations
- Pharmacy management
- Pharmacy staff membership
- Pharmacy inventory
- Inventory movement tracking
- Prescription submission and fulfillment

### Notifications & Audit
- Notification management
- Notification status tracking
- Audit log records for important system events

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Primary programming language |
| Spring Boot | Backend application framework |
| Spring Web | REST API development |
| Spring Data JPA | Data persistence |
| Hibernate | ORM |
| H2 Database | Development database |
| Maven | Build and dependency management |
| Jakarta Validation | Request and domain validation |
| Spring Security | Authentication and authorization |
| JWT | Token-based authentication |
| JUnit | Automated testing |

*The final dependency versions and configuration will be documented as implementation progresses.*

## Architecture

MediCore is planned to follow a **Package-by-Feature** architecture.

Each feature will contain its own domain and application layers, helping keep related functionality together and reducing unnecessary coupling between modules.

```text
com.medicore
├── common
│   ├── config
│   ├── exception
│   └── audit
│
├── identity
├── patient
├── doctor
├── appointment
├── visit
├── medication
├── prescription
├── pharmacy
├── notification
│
└── security
```

Each feature may include the following layers where appropriate:

```text
feature
├── domain
├── dto
├── mapper
├── repository
├── service
└── controller
```

The exact package structure will be refined as the domain model and implementation requirements are finalized.

## Development Approach

MediCore is being developed incrementally through small, well-defined development tickets.

The planned workflow includes:

1. Domain analysis and requirements
2. Database design and entity relationships
3. Project configuration and foundational structure
4. Feature-by-feature implementation
5. API development and validation
6. Security implementation
7. Automated testing and quality improvements
8. Documentation and release preparation

Each ticket is intended to define a clear scope, acceptance criteria, and relevant testing requirements.

## Getting Started

The application is not yet ready to run.

Setup instructions, environment configuration, database details, and API documentation will be added as the initial implementation becomes available.

## Testing

Automated tests will be added throughout development.

Planned testing areas include:

- Unit tests for service and domain logic
- Repository tests
- REST API tests
- Validation and error-handling tests
- Security and authorization tests

## Documentation

Project documentation will be expanded as development progresses.

Planned documentation includes:

- System architecture
- Database schema and entity relationships
- API documentation
- Authentication and authorization
- Development setup
- Ticket backlog and roadmap

## Roadmap

- [ ] Define project requirements and domain boundaries
- [ ] Design the initial database schema
- [ ] Establish the project structure
- [ ] Configure the development environment
- [ ] Implement identity and access management
- [ ] Implement patient and doctor management
- [ ] Implement appointments and medical visits
- [ ] Implement prescriptions and pharmacy workflows
- [ ] Add notifications and audit logging
- [ ] Complete automated testing
- [ ] Publish API and architecture documentation

## Learning Objectives

This project is intended to demonstrate practical backend engineering skills, including:

- Java and object-oriented design
- Spring Boot application development
- RESTful API design
- Relational database modeling
- Clean separation of responsibilities
- Authentication and authorization
- Git branching and pull request workflows
- Testing and maintainable code
- Technical documentation

## Disclaimer

MediCore is an educational portfolio project and is not intended for use in real clinical environments. It does not provide medical advice and should not be used to store real patient information.

## Inspiration

MediCore is an independent project inspired by the architecture and healthcare domain of [MedTrack Backend](https://github.com/coderaahacademy/medtrack-backend-v2).

It is not a copy or official fork of MedTrack.

