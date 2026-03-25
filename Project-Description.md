The E-Library System is a modern digital platform designed to improve how academic institutions manage and provide access to library resources. As universities expand and students increasingly rely on remote and flexible learning, traditional physical library processes can become difficult to scale. The purpose of the E-Library System is to make access to books and library services more convenient, secure, and efficient for both users and staff.

At a high level, the system allows users to register, log in, search the library catalogue, borrow and return books, view their own account and loan information, and receive personalised recommendations. At the same time, it supports staff and admin users with management features such as maintaining catalogue data and controlling access to restricted actions. This means the system is not just a simple book list, but a complete digital library platform with role-aware functionality.

The project is built as a microservice-based system. Different responsibilities are separated into dedicated services so the platform is easier to organise, scale, and maintain. The main backend services are:

- `user-service` for identity, authentication, profiles, and role-based access control
- `book-service` for catalogue data, search, and availability
- `loan-service` for borrowing, returns, overdue detection, and fines
- `recommendation-service` for personalised and fallback book recommendations
- `api-gateway` as the single entry point for routing, CORS, and edge-level request handling

The frontend is split into shared core functionality and feature-specific UI work. The frontend core is responsible for routing, protected pages, session handling, API communication, and role-aware rendering. The feature UI layer is responsible for screens and components such as login, search, borrowing actions, recommendations, admin views, and reusable loading and error states.

Security and consistency are central to the assignment. The system is expected to support secure registration and login, issue signed JWTs, protect secured endpoints, enforce user roles, exclude sensitive fields from API responses, and return structured error messages that both developers and the frontend can work with reliably. The API Gateway is intended to act as the single public entry point, while backend services focus on their own business rules and responsibilities.

Overall, the E-Library System is intended to provide a full digital library experience that is accessible to students and staff, reduces administrative workload, and demonstrates how a modern distributed system can be designed using microservices, a gateway, secure authentication, and a role-aware frontend.
