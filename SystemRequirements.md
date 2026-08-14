# System Specification — Trans Kids

## 1. Overview

**Project name:** Trans Kids

**Type:** Web portal

**Owner/Client:** Elaine Cristina de Souza Alves

**Developer:** Pablo

**Objective:** Provide an interactive portal that makes it easier and faster for parents (clients) of the school transport service to manage their registration, contract, and monthly payments, while giving the business owner (admin) a dashboard to manage routes, students, and reports.

**Planned technology stack:** Java / Spring Boot / Angular / PostgreSQL / Spring Security / Flyway / GitHub Actions / Docker

**Hosting:** Reuses existing infrastructure (Hostinger VPS, Docker) already used for the TransRota project

**Expected scale:** Small — dozens of families

## 2. User Roles

| Role | Description |
|---|---|
| **Parent (Client)** | Registers a student, views their contract, makes payments, and views general announcements/routes |
| **Admin** | Pablo's mother. Manages the business: views reports, downloads data, and manages route information |

No other roles (e.g., driver, monitor) are in scope.

## 3. Functional Requirements (FR)

### 3.1 Parent-facing area

| ID | Requirement |
|---|---|
| FR-01 | The system shall allow a parent to create an account and log in |
| FR-02 | The system shall provide a registration form for the parent to submit student data |
| FR-03 | The system shall provide a contract page displaying the information the client registered in the form |
| FR-04 | The system shall provide a financial/payment area where the client pays the monthly fee |
| FR-05 | The payment area shall support an integrated payment gateway (Pix/card) |
| FR-06 | The client shall be able to attach a proof of payment alongside the payment |
| FR-07 | The system shall provide a general page showing announcements and active routes |

### 3.2 Admin area

| ID | Requirement |
|---|---|
| FR-08 | The system shall provide a restricted admin login, accessible only to the business owner, with credential validation |
| FR-09 | The system shall provide an admin homepage with a general report dashboard |
| FR-10 | The system shall allow the admin to download the report as an Excel (.xlsx) file |
| FR-11 | The system shall provide a route report page showing: <br> • Arrival/departure times at each school <br> • The specific schools that are part of the route <br> • Information about the students enrolled at each school |

## 4. Non-Functional Requirements (NFR)

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Security | Admin access must be protected by authentication with credential validation (per FR-08); the scope and rules of this validation are *[to be defined by the developer]* |
| NFR-02 | Security | Parent accounts must be protected by authentication (per FR-01); password handling should follow standard secure practices *[to be defined by the developer]* |
| NFR-03 | Data Privacy | The system stores personal data of minors (students) and their guardians; access to this data should be restricted to the parent who registered it and the admin *[specific compliance requirements, e.g. LGPD, to be defined by the developer]* |
| NFR-04 | Payments | Payment data/proof handling must be secured; gateway integration should follow the provider's security requirements *[gateway to be selected]* |
| NFR-05 | Hosting/Infra | The system will run on the existing Hostinger VPS via Docker, alongside other projects (e.g., TransRota) — *[reverse proxy / resource allocation to be defined]* |
| NFR-06 | Usability | The portal should be usable by non-technical parents without assistance |
| NFR-07 | Performance | *[Not specified — open for developer to define given the small expected scale (dozens of families)]* |
| NFR-08 | Availability | *[Not specified — open for developer to define]* |

## 5. Acceptance Criteria

| FR | Acceptance Criteria |
|---|---|
| FR-01 | A parent can successfully register and log into an account; invalid credentials are rejected |
| FR-02 | A parent can fill out and submit the student registration form; submitted data is stored |
| FR-03 | The contract page correctly displays the data the parent submitted in the registration form |
| FR-04/05 | A parent can complete a monthly payment through the integrated gateway (Pix/card) |
| FR-06 | A parent can attach a proof of payment file to a payment |
| FR-07 | The general page displays current announcements and the routes currently active |
| FR-08 | Only the admin (with valid credentials) can access the admin area; other users are denied access |
| FR-09 | The admin homepage displays a general report dashboard |
| FR-10 | The admin can generate and download a report in .xlsx format |
| FR-11 | The route report page displays school times, the schools on the route, and the students associated with each school |

## 6. Constraints

- Must reuse the existing Hostinger VPS / Docker infrastructure already used for TransRota (no separate hosting budget assumed)
- Backend must be built in Java / Spring Boot
- No fixed delivery deadline
- Only two user roles exist (parent, admin) — no driver/monitor functionality is in scope
- Payment requires integration with an external gateway (not yet selected)

## 7. Open Items for Further Definition

*(This section is intentionally left for you, as the developer, to expand as needed.)*

- [ ] Which payment gateway will be integrated (Pix provider, card processor)?
- [ ] Specific authentication/authorization mechanism (e.g., session vs. JWT, password policy)
- [ ] Data retention and privacy handling for student/guardian personal data
- [ ] Report format/content details beyond "general dashboard" (which metrics?)
- [ ] Notification mechanism for announcements (email, in-app only, etc.)
- [ ] Whether parents can register more than one student per account
- [ ] Route creation/management workflow — who defines routes, and how are they linked to schools?
- [ ] File storage strategy for proof-of-payment attachments
- [ ] Performance, availability, and backup requirements given the small expected scale
