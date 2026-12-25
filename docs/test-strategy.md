# Test Strategy — nopCommerce (IT 3006)

## 1. Objective and Approach
This document defines the functional quality assurance strategy for **nopCommerce** running locally as the System Under Test (SUT). The goal is to plan and verify core e-commerce workflows across manual execution, end-to-end (E2E) browser automation, API testing, and unit testing on a separate prior project, while documenting defects clearly and reproducibly. Testing focuses strictly on functional behavior rather than performance or security testing.

## 2. Functional Scope
### In Scope
- **User Account & Authentication:** Registration, login/logout, and validation of required/invalid account inputs.
- **Catalog Browsing & Search:** Navigating categories, viewing product details, and searching/filtering items.
- **Shopping Cart & Wishlist:** Adding products, updating quantities, removing items, and basic cart state persistence.
- **Checkout & Order Flow:** Proceeding through checkout steps, address/shipping/payment selection, and order confirmation/history.
- **Negative & Edge Scenarios:** Invalid inputs, missing required fields, unauthorized/invalid requests (for API), and boundary values (for unit tests).

### Out of Scope
- Performance, load, stress, and scalability testing.
- Security, penetration, and vulnerability testing.
- Testing external third-party payment gateways or live external mail servers beyond local application behavior.

## 3. Test Levels, Techniques, and Tools
- **Manual Testing:** Equivalence partitioning, boundary value analysis, and positive/negative test design for 15 regression test cases documented in Markdown and executed against the live local SUT.
- **End-to-End (E2E) Automation:** **Playwright** with **TypeScript** using Page Object Model / structured helpers, independent tests, `@smoke` and `@regression` tags, multi-browser execution, HTML reporting, screenshots, and traces.
- **API Testing:** **Playwright** API testing covering status codes, response payloads, negative cases (invalid input, missing authorization, not found), and a CRUD flow (against SUT endpoints if available, or GitHub REST API on a dedicated test repository using environment variables from `.env.example`).
- **Unit Testing:** Automated unit tests on a prior web project focusing on business logic behavior, boundary values, and error cases, mocking only external dependencies and reporting code coverage.
- **Defect Management:** Structured Markdown bug reports in `/bugs/` linked to failing test cases.

## 4. Test Environment and Test Data
- **SUT URL:** `http://localhost/`
- **Environment Setup:** nopCommerce and PostgreSQL running locally via Docker Compose (`postgresql-docker-compose.yml`) with sample data seeded during installation.
- **Test Data Strategy:** Use seeded sample catalog items alongside dedicated test user accounts and unique test identifiers per run so tests do not collide. Sensitive credentials, tokens, or secrets are stored in local `.env` files (never committed) with `.env.example` provided as a template.

## 5. Entry and Exit Criteria
### Entry Criteria
- Docker Desktop is running and both the nopCommerce application container and PostgreSQL database container are up and reachable at `http://localhost/`.
- Sample data is initialized and test accounts/environment variables are prepared.
- Regression scope (15 test cases) and manual test case templates are defined.

### Exit Criteria
- All 15 manual regression test cases are written and executed with recorded results (`pass`/`fail`, execution date, and linked bug IDs where applicable).
- All 10 automated E2E tests (`5 @smoke`, `5 @regression`), required API tests, and unit tests run cleanly according to `README.md` instructions.
- All discovered defects are documented in `/bugs/` with clear reproduction steps and evidence; no unrecorded critical blockers remain in the tested flows.

## 6. Risks and Mitigation
- **Container Stops or Port Conflicts:** nopCommerce may stop after installation or experience port/database issues. *Mitigation:* Verify container health (`docker ps` / `docker logs`) before test runs and document startup steps in `README.md`.
- **Test Data Drift or State Coupling:** Repeated manual or automated runs can alter cart items, orders, or account state. *Mitigation:* Keep tests independent, clean up or isolate test data where needed, and avoid hardcoding fragile state.
- **UI Selector or Timing Flakiness:** Dynamic UI updates or slower local container response can cause intermittent E2E failures. *Mitigation:* Use resilient locators, explicit Playwright assertions, and capture traces/screenshots on failure.
