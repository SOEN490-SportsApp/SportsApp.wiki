"Show us the layers in your system and your domain classes. You can also include individual class diagrams in your stories on GitHub
Put in your highlevel arch diagram (ie the major components)

For all existing arch diagrams, please only describe changes in your arch"

# Software Architecture Diagram:
![image](https://github.com/user-attachments/assets/fa49b9a7-8516-4e94-943a-d9c7973cd81e)

## Description
- Presentation Layer:
This layer serves as the user interface of your application. It handles the user and system interaction, allowing users to access features and data through various screens and forms. This layer consists of React Native components and views in Expo, providing a responsive and interactive experience on Android and iOS.

- Service Layer:
The service layer coordinates requests between clients and backend services. The API Gateway acts as the entry point for all external traffic, handling routing, authentication, and authorization. It ensures secure communication and provides a single interface for client interactions. Ultimately, it simplifies interactions between the presentation layer and the microservices.

- Logic Layer:
This layer contains the core business logic and rules that drive the application's behavior. Each microservice implements its specific logic, handling operations like event processing, messaging, and other domain-specific functions. It serves as the brain of the application, ensuring that the correct processes are followed based on the system's needs.

- Caching Layer:
The caching layer improves performance and efficiency by storing frequently accessed data temporarily. Redis is used in this layer to reduce the load on the database by caching responses from the logic layer, thus speeding up data retrieval for commonly requested information and reducing latency for end users.

- Persistence Layer:
This layer abstracts the interaction with the underlying database and provides methods for querying, saving, and updating data. It uses repositories and Data Access Objects (DAOs) to encapsulate database operations. ORMs (Object-Relational Mappers) facilitate the mapping between objects in your code and records in the database, simplifying data handling and storage.

- Data Layer:
The data layer is where the actual data resides. It consists of the database systems like MongoDB, where persistent data is stored. This layer is responsible for data storage, indexing, and managing transactions, ensuring that data is stored consistently and securely. It serves as the foundation for the application's data operations.