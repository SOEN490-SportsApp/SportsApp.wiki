# Deployment Diagram of Our Microservice Architecture

![Deployment Diagram](https://github.com/user-attachments/assets/97f31ee7-f884-41a1-9e67-df644a3d9a48)

Sure! Here's the updated wiki document surrounded with triple backticks for markdown formatting:

## Overview

This deployment diagram provides a high-level view of our microservice architecture, illustrating how different components interact with each other within the system. Our architecture is designed to support scalability, maintainability, and fault tolerance—essential qualities for modern, distributed applications.

## Components

### Mobile App
- Users interact with the system through a mobile application on their phones.
- The mobile app connects to the backend through the **API Gateway**, which mediates all communication.

### API Gateway
- Acts as a single entry point for all client requests.
- Responsible for routing, authentication, and request dispatching to the appropriate microservices.
- Ensures consistent access and load balancing for backend services.
- Enhances security by controlling access and managing client sessions.

### Microservices

Each microservice has a focused responsibility and operates independently within the Kubernetes environment. This isolation supports modular development, deployment, and scaling.

The currently deployed microservices include:

1. **Notification Service**  
   - Sends system-generated notifications such as push alerts or real-time updates.

2. **Email Service**  
   - Handles all email communication, including registration confirmations, updates, and reminders.

3. **Messaging Service**  
   - Provides messaging and chat functionality for communication between users.

4. **User Service**  
   - Manages user information, profiles, and preferences.

5. **Event Service**  
   - Manages the lifecycle of events—creation, updating, and deletion by users or organizers.

6. **Orchestration Service (x2)**  
   - Coordinates workflows across multiple services.
   - Multiple instances are deployed for scalability or separation of concerns (e.g., user orchestration vs. event orchestration).

> 🆕 **Note**: Several previously listed services like **QRCode**, **Auth**, **Analytics**, **Location**, **Discovery**, **Permission**, and **Game Service** do not appear in the current deployment and have been omitted accordingly.

## Infrastructure

- **Kubernetes**  
  All services, including the API Gateway, run as containers in a Kubernetes cluster, ensuring fault tolerance, horizontal scaling, and service discovery.

- **Linux Server**  
  Hosts the Kubernetes cluster, providing a reliable environment for deployment and networking.

## Key Benefits

1. **Scalability**  
   Services can be scaled individually depending on demand, managed automatically by Kubernetes.

2. **Resilience**  
   Kubernetes ensures high availability and self-healing of pods, while the decoupled service architecture enhances fault isolation.

3. **Maintainability**  
   Each microservice can be updated or replaced independently without downtime for the entire system.

---

_This document complements the deployment diagram and offers a textual explanation of each component’s purpose and interaction within the platform._