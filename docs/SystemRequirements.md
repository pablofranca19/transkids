# System Specification — Trans Kids

## 1. Overview

**Project name:** Trans Kids

**Type:** Web portal

**Owner/Client:** Elaine Cristina de Souza Alves

**Developer:** Pablo

**Objective:** Provide an interactive portal that makes it easier and faster for parents (clients) of the school transport service to manage their registration, contract, and monthly payments, while giving the business owner (admin) a dashboard to manage routes, students, and reports.

**Planned technology stack:** Java / Spring Boot / Angular / PostgreSQL / Spring Security / Flyway / GitHub Actions / Docker

**Hosting:** Hostinger VPS, Docker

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
| FR-08 | The system shall offer the customer the option of an account recovery, in case that the password got forgotten.] | 

### 3.2 Admin area

| ID | Requirement |
|---|---|
| FR-08 | The system shall provide a restricted admin login, accessible only to the business owner, with credential validation |
| FR-09 | The system shall provide an admin homepage with a general report dashboard |
| FR-10 | The system shall allow the admin to download the report as an Excel (.xlsx) file |
| FR-11 | The system shall provide a route report page showing: <br> • Arrival/departure times at each school <br> • The specific schools that are part of the route <br> • Information about the students enrolled at each school |
| FR-12 | The admin shall be able to create, edit, view and delete announcements.
## 4. Non-Functional Requirements (NFR)

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Security | Admin access must be protected by authentication with credential validation (per FR-08)* |
| NFR-02 | Security | Parent accounts must be protected by authentication (per FR-01) |
| NFR-03 | Security | Password handling should follow standard secure practices, such as hashing |
| NFR-04 | Data Privacy | The system stores personal data of minors (students) and their parents; access to this data should be restricted to the parent who registered it and the admin *[specific compliance requirements, e.g. LGPD, to be defined]* |
| NFR-05 | Payments | Payment data/proof handling must be secured; gateway integration should follow the provider's security requirements *[gateway to be selected]* |
| NFR-06 | Hosting/Infra | The system will run on the existing VPS — *[reverse proxy / resource allocation to be defined]* |
| NFR-07 | Usability | The portal should be usable by non-technical parents without assistance |
| NFR-08 | Availability | The system must be available specially at the end of each month, when payments are charged |
| NFR-09 | Availability | The payment gateway generated token (PIX QR Code, for example) must expire 10 minutes after its generation |
| NFR-10 | Security | The authentication must be based on JWT |


## 5. Acceptance Criteria

| FR | Acceptance Criteria |
|---|---|
| FR-01 | A parent can successfully register and log into an account; invalid credentials are rejected |
| FR-02 | A parent can fill out and submit the student registration form; submitted data is stored |
| FR-03 | The contract page correctly displays the data the parent submitted in the registration form |
| FR-04/05 | A parent can complete a monthly payment through the integrated gateway (Pix/cash) |
| FR-06 | A parent can attach a proof of payment file to a payment |
| FR-07 | The general page displays current announcements and the routes currently active |
| FR-08 | Only the admin (with valid credentials) can access the admin area; other users are denied access |
| FR-09 | The admin homepage displays a general report dashboard |
| FR-10 | The admin can generate and download a report in .xlsx format |
| FR-11 | The route report page displays school times, the schools on the route, and the students associated with each school |
| FR-12 | A parent can recover their account if they choose to recover the forgotten password
## 6. Constraints
- Backend must be built in Java / Spring Boot
- PostgreSQL for DB
- No fixed delivery deadline
- Only two user roles exist (parent, admin) — no driver/monitor functionality is in scope
- Payment requires integration with an external gateway (not yet selected)
