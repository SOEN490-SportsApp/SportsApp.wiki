# Backend (Spring Microservices)

| Name | Type | Description |
| ----- | ----- | ----- |
| Spring | Framework | <ul><li>**Purpose**: Foundation for building scalable, production-ready Java applications.</li><br><li>**Use**: Used with Spring Boot to create each microservice. Spring offers modules for web applications, security, data access, and messaging, which are essential for microservices.</li></ul> |
| MongoDB | Database | <ul><li>**Purpose**: NoSQL database optimized for flexible, schema-less storage. </li><br><li>**Use**: Often chosen for microservices needing high scalability and flexibility. Its document-oriented nature fits well with JSON-like data structures and is ideal for real-time applications. </li></ul>|
| Redis | Database | <ul><li>**Purpose**: In-memory data store, used as a cache or message broker. </li><br><li>**Use**: Used for caching frequently accessed data to improve performance or as a message broker for event-driven communication between services.</li></ul> |
| Keycloak | Tool | <ul><li>**Purpose**: Open-source Identity and Access Management. </li><br><li>**Use**: Manages authentication and authorization, provides single sign-on, and integrates with OAuth2 and OpenID Connect for secure microservice access.</li></ul> |
| MinIO | Database | <ul><li>**Purpose**: Object storage similar to Amazon S3. </li><br><li>**Use**: Used for storing large unstructured data like media files or backups, often needed in applications with extensive data storage needs.</li></ul> |


# Frontend (React Native Mobile App)

| Name | Type | Description |
| ----- | ----- | ----- |
| React Native | Framework | <ul><li>**Purpose**: Framework for building native mobile apps with JavaScript and React. </li><br><li>**Use**: Allows for a shared codebase between iOS and Android, speeding up mobile development while retaining a native look and feel.</li></ul> |
| Redux | Library | <ul><li>**Purpose**: State management library. </li><br><li>**Use**: Manages application state in a predictable way across React components, which is essential for handling data from microservices and managing app state globally.</li></ul> |
| Axios | Library | <ul><li>**Purpose**: HTTP client to make requests to APIs. </li><br><li>**Use**: Facilitates communication between the React Native front end and backend microservices, enabling data retrieval and interaction.</li></ul> |
| Expo | Framework | <ul><li>**Purpose**: Set of tools to make React Native app development easier. </li><br><li>**Use**: Simplifies testing and deploying React Native apps, especially in the early stages, by providing a suite of APIs and services.</li></ul> |
| Nativewind | Framework | <ul><li>**Purpose**: CSS framework that allows Tailwind CSS styling within React Native. </li><br><li>**Use**: Enables fast and flexible UI styling in React Native applications, similar to Tailwind CSS in web applications.</li></ul> |


# Testing

| Name | Type | Description |
| ----- | ----- | ----- |
| JUnit | Framework | <ul><li>**Purpose**: Java testing framework. </li><br><li>**Use**: Unit testing of individual Spring microservices, ensuring functionality works as expected before integration.</li></ul> |
| Jest | Framework | <ul><li>**Purpose**: JavaScript testing framework. </li><br><li>**Use**: Used for testing the React Native front end, especially functional and unit tests for components, to maintain a high-quality mobile application.</li></ul> |


# DevOps & CI/CD

| Name | Type | Description |
| ----- | ----- | ----- |
| Docker | Tool | <ul><li>**Purpose**: Containerization platform. </li><br><li>**Use**: Packages each microservice as a lightweight container, enabling easy deployment and scaling across different environments.</li></ul> |
| Kubernetes | Tool | <ul><li>**Purpose**: Container orchestration tool. </li><br><li>**Use**: Manages and scales Docker containers across distributed systems, ensuring that microservices are reliable, resilient, and scalable.</li></ul> |
| Helm | Library | <ul><li>**Purpose**: Kubernetes package manager. </li><br><li>**Use**: Simplifies the deployment of complex Kubernetes applications, like Spring-based microservices, by using pre-configured charts.</li></ul> |


# Monitoring & Observability

| Name | Type | Description |
| ----- | ----- | ----- |
| Grafana | Tool | <ul><li>**Purpose**: A visualization tool for monitoring metrics. </li><br><li>**Use**: Provides dashboards for visualizing metrics from services and system health data, helping to identify performance issues.</li></ul> |
| Prometheus | Tool | <ul><li>**Purpose**: Monitoring and alerting toolkit. </li><br><li>**Use**: Collects and stores metrics from microservices, enabling real-time monitoring and setting up alerts based on specified thresholds.</li></ul> |


# Code Quality & Analysis

| Name | Type | Description |
| ----- | ----- | ----- |
| SonarQube | Tool | <ul><li>**Purpose**: Continuous inspection tool for code quality and security. </li><br><li>**Use**: Runs static code analysis on both backend (Spring) and frontend (React Native) codebases to enforce coding standards, detect bugs, and ensure security compliance.</li></ul> |
| ESLint | Tool | <ul><li>**Purpose**: Linter for JavaScript and TypeScript. </li><br><li>**Use**: Ensures consistent code quality and enforces coding standards across the React Native application, reducing bugs and improving maintainability.</li></ul> |

# Infrastructure

| Name | Type | Description |
| ----- | ----- | ----- |
| Google Cloud| Cloud Platform| <ul><li>**Purpose**: </li>Provides cloud services and hosting. <br><li>**Use**: Networking, Kubernetes (in more details below), standalone server  </li></ul> |
| GKE | Kubernetes Engine | <ul><li>**Purpose**:Make maintaining and managing kubernetes more streamlined </li>Make maintaining and managing kubernetes more streamlined<br><li>**Use**: The backend service is hosted in GKE. </li></ul> |
| Wireguard VPN| VPN Tunnel | <ul><li>**Purpose**:</li>VPN tunnel to access on-prem services<br><li>**Use**: Connects GKE pods to mongodb database hosted on a separate server</li></ul> |
