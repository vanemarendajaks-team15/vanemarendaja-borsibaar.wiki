TO DO (Remove after):

* Testing objectives
* Testing levels (e.g. unit, integration, system)
* Test scope
* Test approach
* Test environment
* Entry and exit criteria
* Roles and responsibilities
* Risks and assumptions
* Test deliverables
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
- **Frontend:** Test Next.js composables, store actions, mutations, getters and helper functions <- TÄPSUSTAMISEL
- **Tools:** spring-boot-starter-test with Spring Boot test client (backend). Currently missing automated framework in frontend

### 2.2 Integration Testing

- **Scope:** Interaction between components and modules
- **Backend:** Test API endpoints + database integration (e.g., `/api/inventory` returning correct data from the database)
- **Frontend:** Test FRONTEND STORE (UURIMISEL) store actions that make API calls and update state correctly
- **Tools:** spring-boot-starter-test with Spring Boot test client (backend). Currently missing automated framework in frontend

### 2.3 System Testing

- **Scope:** End-to-end testing of the full application stack
- **Focus:** Full user workflows - registration, login, logout, browsing cocktails, selling drink, validate that price is increasing after selling, etc
- **Tools:** No automated functions or tools at the moment

### 2.4 User Acceptance Testing (UAT)

- **Scope:** Real users or stakeholders validate that the application meets business requirements
- **Focus:** Usability, correctness and overall user experience

-----

