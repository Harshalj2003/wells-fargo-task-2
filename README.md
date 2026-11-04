# Wells Fargo Counselor Portfolio System

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=java&logoColor=white" alt="Java 17" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.0.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 3.0.4" />
  <img src="https://img.shields.io/badge/H2-Database-1A1F71?style=for-the-badge&logo=h2&logoColor=white" alt="H2 Database" />
  <img src="https://img.shields.io/badge/JPA-ORM-6C63FF?style=for-the-badge&logo=hibernate&logoColor=white" alt="JPA ORM" />
  <img src="https://img.shields.io/badge/Maven-Build-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven Build" />
</p>

<p align="center">
  <img src="Wells%20Fargo%20ERD.jpeg" alt="Wells Fargo ERD" width="900" />
</p>

A Spring Boot-based data model for a financial counseling application that tracks advisors, clients, portfolios, and securities. This repository provides the foundational JPA entity design and database configuration for a Wells Fargo-style portfolio management system.

## Overview

This project models a simplified wealth management ecosystem where:

- Advisors manage multiple clients
- Each client owns one portfolio
- A portfolio contains multiple securities
- Securities are tracked by category, purchase price, quantity, and purchase date

It is a well-structured backend foundation for a financial app and can be extended with REST APIs, service layers, validation, and business logic.

## Key Features

- Advisor management with identity, address, phone, and email data
- Client onboarding linked to an advisor
- One-to-one portfolio relationship per client
- Portfolio holdings represented as securities
- In-memory H2 database for local development and testing
- JPA entity persistence with Spring Data
- Easy local startup using Maven wrapper

## Architecture

```mermaid
flowchart LR
    A[Advisor] -->|manages many| B[Client]
    B -->|owns one| C[Portfolio]
    C -->|contains many| D[Security]
    E[Spring Boot App] --> F[H2 Database]
    E --> A
    E --> B
    E --> C
    E --> D
```

## Entity Relationship Model

```mermaid
erDiagram
    ADVISOR ||--o{ CLIENT : manages
    CLIENT ||--|| PORTFOLIO : owns
    PORTFOLIO ||--o{ SECURITY : contains

    ADVISOR {
        long advisorId
        string firstName
        string lastName
        string address
        string phone
        string email
    }

    CLIENT {
        long clientId
        long advisorId
        string firstName
        string lastName
        string address
        string phone
        string email
    }

    PORTFOLIO {
        long portfolioId
        long clientId
        date creationDate
    }

    SECURITY {
        long securityId
        long portfolioId
        string name
        string category
        double purchasePrice
        date purchaseDate
        int quantity
    }
```

## Repository Structure

```text
wells-fargo-task/
├── .mvn/
│   └── wrapper/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── wellsfargo/
│       │           └── counselor/
│       │               ├── Entrypoint.java
│       │               ├── entity/
│       │               │   ├── Advisor.java
│       │               │   ├── Client.java
│       │               │   ├── Portfolio.java
│       │               │   └── Security.java
│       │               └── repository/
│       │                   └── AdvisorRepository.java
│       └── resources/
│           └── application.properties
├── .gitignore
├── pom.xml
├── mvnw
├── mvnw.cmd
├── Wells Fargo ERD.jpeg
├── testdb.mv.db
└── README.md
```

## Technology Stack

| Layer | Technology |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3.0.4 |
| Persistence | Spring Data JPA |
| Database | H2 in-memory database |
| Build Tool | Maven |
| Runtime | Embedded Tomcat |

## Project Details

### Entities

| Entity | Purpose |
| --- | --- |
| Advisor | Financial advisor profile and contact information |
| Client | Client profile managed by an advisor |
| Portfolio | Client financial holdings container |
| Security | Individual investment or asset record inside a portfolio |

### Relationships

- One Advisor can have many Clients
- One Client has one Portfolio
- One Portfolio contains many Securities

## Getting Started

### Prerequisites

- Java 17 or later
- Maven or Maven Wrapper
- Git

### Clone the Project

```bash
git clone https://github.com/Harshalj2003/wells-fargo-task.git
cd wells-fargo-task
```

### Run the Application

Using Maven wrapper:

```bash
./mvnw clean install
./mvnw spring-boot:run
```

On Windows:

```powershell
mvnw.cmd clean install
mvnw.cmd spring-boot:run
```

### Database Access

The application is configured to use an H2 in-memory database.

- JDBC URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: empty
- H2 Console: `http://localhost:8080/h2-console`

> The project includes `spring.h2.console.enabled=true`, which makes the H2 console available during runtime for local database inspection.

## Configuration Highlights

The application configuration is defined in `src/main/resources/application.properties` and includes:

- H2 in-memory database setup
- Hibernate schema generation
- SQL logging for debugging
- H2 console exposure for local development

## Notes

This repository currently focuses on the domain model and persistence layer. It is a strong starting point for building a full financial portfolio management backend, with room for:

- REST controllers
- Service layer business logic
- DTOs and validation
- Authentication and authorization
- Portfolio analytics endpoints
- Investment recommendation features

## Future Enhancements

- Add REST APIs for advisor and client management
- Implement portfolio calculation and total valuation logic
- Add risk analysis and investment summaries
- Create user authentication and role-based access
- Connect to a production-grade database like PostgreSQL or MySQL

## License

This project does not declare a formal license in the repository metadata. If you plan to publish or reuse it externally, it is recommended to add a license file and clearly specify the intended usage rights.

---

<p align="center">
  <b>Built for financial portfolio modeling and backend Java development.</b>
</p>
