# Testing Plan and Continuous Integration for Sporta

---

## **Overview**
The Sporta application is built with a microservices architecture, leveraging Spring Boot for backend services and React Native for the frontend mobile app. This document outlines the testing plan and continuous integration (CI) practices used to ensure high code quality and reliability, as well as a consistent deployment process across services.

---

## **Testing Plan**

The testing strategy for Sporta includes several types of tests to verify functionality, reliability, and performance at different levels within the application. These tests are integrated into the CI pipeline to ensure issues are caught early and do not disrupt later stages of development.

### **Types of Tests**

1. **Unit Tests**
   - **Backend**: Unit tests are created for each microservice (e.g., user-service, event-service) using JUnit, Mockito, and testcontainers to isolate and test individual methods and components.
   - **Frontend**: Jest is used for unit tests to verify the React Native components, services, and utility functions in isolation.
   - **Goal**: Ensure that each function performs as expected, with a goal of 80% test coverage for each microservice and the frontend.

2. **Integration Tests**
   - Integration tests focus on interactions between components within a single microservice, such as user-service interactions with its database or other internal components.
   - **Backend**: Spring Boot integration testing framework is utilized to verify database access, REST endpoints, and application context loads.
   - **Frontend**: Integration tests for API calls are conducted using Jest to mock backend interactions and validate frontend functionality with expected responses.

3. **End-to-End (E2E) Tests**
   - E2E tests validate workflows across both the frontend and backend, simulating user journeys (e.g., user registration, joining an event, messaging another user).
   - **Tool**: Cypress are used to simulate real user interactions on the mobile app.
   - **Goal**: Verify complete user flows to ensure the application behaves as expected from a user’s perspective.

4. **Load Testing**
   - Load testing is performed to assess the performance of the backend services under high traffic and ensure responsiveness.
   - **Tool**: JMeter or Gatling can be configured for load testing to simulate concurrent users and analyze response times. (This is not yet implemented but is in works.)

#### **Testing Coverage and Quality Gates**
- Sporta requires a minimum of 80% test coverage across all services. Code that fails to meet this threshold is flagged during CI and cannot be merged into the main branch until coverage is met.
- Quality gates are established within the CI pipeline to monitor code smells, bugs, and maintainability, using tools like SonarQube.

---

## **Continuous Integration (CI)**

The CI pipeline for Sporta is built using GitHub Actions to automate testing, code quality checks, and deployment.

#### **CI Workflow Overview**

1. **Pre-Commit and Push Hooks**
   - Local Git hooks enforce style checks (using ESLint) and run Jest unit tests on the frontend to maintain code quality before pushing to the repository.

2. **GitHub Actions Workflow**
   - **Code Linting and Static Analysis**: Every push triggers a linting process (for both backend and frontend) and a static analysis step using SonarQube to catch potential issues.
   - **Unit and Integration Testing**: The pipeline runs backend tests with Gradle, ensuring that each service has at least 80% test coverage.
   - **End-to-End Testing**: E2E tests are configured to run on pull requests to simulate key user workflows.
   - **Quality Gate**: If tests do not meet the quality standards, the pipeline flags the code, preventing merges to the production branch.

3. **Containerization and Deployment**
   - Each microservice is containerized using Docker and tested in an isolated environment to ensure consistency.
   - After passing all tests, the application is deployed to a staging environment for additional validation, followed by a production deployment upon final approval.