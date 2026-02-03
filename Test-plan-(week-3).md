TO DO (Remove after):

* Testing objectives - Margus
* Testing levels (e.g. unit, integration, system) - Margus
* Test scope - Margus
* Test approach - Erik
* Test environment - Erik
* Entry and exit criteria - Erik
* Roles and responsibilities - Karel
* Risks and assumptions - Karel
* Test deliverables - Karel
------------------------------------


# Börsibaar Project - Test Plan

## 1. Testing Objectives

The primary objectives of this test plan are to: 

- Verify that all application features function correctly according to the specified requirements
- Ensure that stability and reliability of the Borsibaar application under normal and edge-case conditions
- Validate that the frontend (Next.js) and backend (Java/Spring Boot) communicate correctly via REST API endpoints
- Confirm that user authentication and authorization mechanisms (login, session management, role-based access) work as expected
- Ensure data integrity throughout the application, particularly in database operations (CRUD for inventory/products)
- Identify and document any defects before the application is released to production

-----

## 2. Testing Levels

### 2.1 Unit Testing

- **Scope:** Individual functions and methods in both frontend and backend
- **Backend:** Test Spring Boot route handlers, model methods and utility functions
- **Frontend:** Test Next.js composables and helper functions.
- **Tools:** spring-boot-starter-test with Spring Boot test client (backend). Currently missing automated framework in frontend

### 2.2 Integration Testing

- **Scope:** Interaction between components and modules
- **Backend:** Test API endpoints + database integration (e.g., `/api/inventory` returning correct data from the database)
- **Frontend:** Test frontend store actions that make API calls and update state correctly. State management is implemented using React Context API for UI state (e.g. sidebar visibility) and SWR for server data caching and synchronization. No external global state library is used
- **Tools:** spring-boot-starter-test with Spring Boot test client (backend). Currently missing automated framework in frontend

### 2.3 System Testing

- **Scope:** End-to-end testing of the full application stack
- **Focus:** Full user workflows - registration, login, logout, browsing cocktails, selling drink, validate that price is increasing after purchase, etc
- **Tools:** No automated functions or tools at the moment

### 2.4 User Acceptance Testing (UAT)

- **Scope:** Real users or stakeholders validate that the application meets business requirements
- **Focus:** Usability, correctness and overall user experience

-----

## 3. Test Scope

### In scope
- User authentication and session management (login, logout, session persistence)
- Products CRUD operations
- Station CRUD operations
- Inventory management CRUD operations
- Price increasement after selling product
- Cocktail categories CRUD operations
- Changes in Organization's settings
- Frontend-Backend API communication
- Role-based access control and permissions (ADMIN vs regular user)
- Docker containerization and deployment
- Logging functionality (backend and frontend)

### Out of scope
- Performance/load testing
- Security penetration testing
- Third-party service integrations
- Browser compatibility testing beyond Chrome and Firefox

## 4. Test Approach

### Current state
- **Backend (automated):** JUnit 5 + Mockito + Spring Boot Test. Tests live in `backend/src/test/java/com/borsibaar/` under `controller/`, `service/`, and `config/`. Run with `./mvnw test` (or `docker compose exec backend ./mvnw test` when using Docker). *(source: `backend/pom.xml`, `CLAUDE.md`)*
- **Frontend (manual only):** No automated test setup yet (no Jest/RTL/Playwright/Cypress configuration). `package.json` contains scripts for `dev`, `build`, `start`, and `lint`. *(source: `frontend/package.json`)*

### Strategy
- **Unit tests:** Continue using JUnit 5 + Mockito for backend services and controller logic.
- **Integration tests:** Controller tests use `@SpringBootTest` with MockMvc and mocked services (`@MockitoBean`); service tests are unit tests with mocked repositories (`@ExtendWith(MockitoExtension.class)`). H2 in-memory is configured for tests *(source: `backend/src/test/resources/application.properties`)*, but Liquibase is disabled and most tests do not exercise persistence. Testcontainers is not used.
- **Smoke testing (manual):** After fixes and before merging, run a short checklist:
  - login (OAuth2 flow as implemented)
  - load dashboard
  - open POS view
  - create a sale
  - confirm inventory updates / price behavior  
  Backend smoke: `./mvnw test` passes.
- **Regression testing:** Before each merge, run the full backend test suite (`./mvnw test`). For larger changes, repeat manual checks for Products, Bar Stations, Inventory, Sales, and Organization settings.
- **E2E testing (proposed):** Add Playwright or Cypress for critical flows (login, POS sale, inventory add/adjust). Not yet in use.
- **Defect reporting:** Log defects in GitHub Issues with severity (Blocker/Critical/Major/Minor), clear reproduction steps, expected vs actual result, and link the fixing PR.

### Coverage focus
- Authentication and authorization (OAuth2 login flow, JWT/session handling as implemented, role-based access)
- Products, Categories, Inventory, Bar Stations, Sales
- Organization settings (ADMIN-only actions/endpoints)
- Organization-scoped data isolation (multi-tenant behavior)

---

## 5. Test Environment

### Local setup
- Copy `.sample.env` to `.env` and set values such as `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `JWT_SECRET`. *(source: `.sample.env`)*
- Start services: `docker compose up` (postgres + backend). Start frontend separately: `cd frontend && npm run dev`. *(source: `docker-compose.yaml`, `README.md`)*

### Component overview

| Component | Tech | How to run | Notes |
|---|---|---|---|
| Database | PostgreSQL 17 | `docker compose up postgres` | Port 5432 *(source: `docker-compose.yaml`)* |
| Backend | Spring Boot 3.5.5, Java 21 | `docker compose up backend` or `cd backend && ./mvnw spring-boot:run` | Port 8080 *(source: `docker-compose.yaml`)* |
| Frontend | Next.js 15, React 19 | `cd frontend && npm run dev` | Port 3000 (Next.js default) *(source: `frontend/package.json`)* |
| Backend tests | JUnit 5, Mockito, H2 | `cd backend && ./mvnw test` or `docker compose exec backend ./mvnw test` | H2 in-memory *(source: `backend/src/test/resources/application.properties`)*; Liquibase disabled for tests |
| Frontend tests | TBD | TBD | No automated test framework configured yet *(source: `frontend/package.json`)* |

### Database and test data
- Development/production database is PostgreSQL 17.
- Schema is managed with Liquibase (master changelog in `backend/src/main/resources/db/changelog/db.changelog-master.yaml`).
- Seed data exists for categories/products/inventory (e.g., changeset `010-seed-bar-inventory`). *(source: `db.changelog-master.yaml` near `010-seed-bar-inventory`)*

### Key API areas for testing
- Auth/OAuth2 login flow (e.g., `/oauth2/**`, `/login/oauth2/code/**`, `/auth/login/success`)
- Account: `/api/account`
- Organizations: `/api/organizations` (including ADMIN-only actions) *(source: `SecurityConfig.java`)*
- Products: `/api/products`
- Categories: `/api/categories`
- Inventory: `/api/inventory`
- Bar Stations: `/api/bar-stations`
- Sales: `/api/sales`
- Users: `/api/users`

---

## 6. Entry and Exit Criteria

### Entry criteria (before testing)
- Environment configured: `.env` created from `.sample.env` and required variables set.
- Services running: postgres and backend (and frontend for UI tests).
- Backend builds successfully: `./mvnw clean package` passes.
- Frontend builds successfully: `npm run build` passes.
- Test data available: Liquibase migrations and seed data applied via normal startup.

### Exit criteria (definition of done)
- All backend automated tests pass: `./mvnw test` exits with code 0.
- No critical or blocking issues found in manual smoke checklist (login, dashboard, POS, inventory/sales flow).
- Frontend lint passes: `npm run lint` completes successfully (or the agreed frontend lint command used by the team).
- Role-based access verified: ADMIN-only actions/endpoints behave correctly (e.g., organization updates).
- No regressions in core flows: Products, Bar Stations, Inventory, Sales, Organization settings.
- Known issues (if any) are documented in GitHub Issues with severity and workaround/next steps.

---

## 7. Roles and responsibilities

### Role - Responsibilities - Team member(s)
* Test lead - Overall test planning, coordination, reporting - ?
* Backend tester - Backend unit/integration tests, API testing - ? 
* Frontend tester - Frontend unit tests, E2E tests, UI testing - ?
* Security tester - Security testing, vulnerability assessment - ?
* Performance tester - Performance and load testing - ?

### Developer responsibilities
- Write unit tests for all new code
- Fix defects assigned to them within agreed timelines
- Support testers with technical queries
- Participate in code reviews to catch defects early
- Maintain test automation scripts

### Mentor role
- Review test plan and provide feedback
- Guide to testing best practices
- Review critical test results
- Approve test completion

---

## 8. Risk and assumptions

### Risks
| Risk | Impact | Propability | Mitigation |
|---|---|---|---|
| Insufficient test coverage | High | Medium | Enforce code coverage threshold in CI |
| OAuth2 provider issues | High | Low | Use mock providers for testing |
| Environment instability | Medium | Medium| Use Docker for consistent environments |
| Test data quality issues | Medium | Medium | Maintain seed scripts and test fixtures |
| Time constraints for testing | High | High | Prioritize critical paths, automate repetitive tests |
| Lack of testing experience | Medium | Medium | Mentor guidance, knowledge sharing sessions |
| Database migration failures | High | Low | Test migrations on copy of production data |
| Integration issues between frontend/backend | Medium | Medium | Early integration testing, contract testing |

### Assumptions
- Team members have basic knowledge of testing framework
- Docker is available on all development machines
- PostgresSQL database can be set up via Docker
- OAuth2 providers (Google, GitHub) are accessible for testing
- Sufficient time is allocated for testing in each sprint
- Team follows Git workflow (featured branches, pull requests)
- Automated tests run in CI pipeline before merging to main branch

---

## 9.  Test deliverables

### Test artifacts
| Deliverable | Description | Owner | Due date |
|---|---|---|---|
| Test plan | This document - test lead | Test lead | Sprint 0 |
| Test cases | Detailed test scenarios and steps | Test team | Per feature |
| Test scripts | Automated test code | Developers | Per feature |
| Test data | Seed data, fixtures, test datasets | Test team | Per sprint |
| Test execution report | Results of test runs | Test team | Per sprint|  
| Defects reports | Jira tickets with detailed defect info | Everybody | Ongoing|
| code coverage report | Coverage metrics | CI pipeline | Per build |
| Test summary report | Final test results and recommendations | Test lead | End of project |

### Testing metrics
- Test coverage - Percentage of code covered by tests
- Test pass rate - Percentage of tests passing
- Defect density - Number of defects per feature/module
- Defects resolution time - Average time to fix defects
- Test execution progress - Tests executed vs. planned
- Automated vs manual tests - Ratio of automated to manual tests

### Reporting schedule
- Daily - CI build status and test results
- Weekly - Test execution progress, new defects found
- Per sprint - Sprint test summary, coverage reports
- End of project - Comprehensive test summary report
