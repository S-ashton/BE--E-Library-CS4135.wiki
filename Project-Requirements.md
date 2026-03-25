## Requirement Terms

The assignment uses IEEE-style wording:

- `shall` = mandatory requirement
- `should` = recommended requirement
- `may` = optional
- `will` = statement of fact

## Project Overview

The E-Library project is split into these main areas:

- `user-service`
- `book-service`
- `loan-service`
- `recommendation-service`
- `api-gateway`
- `frontend core`
- `frontend features`

Each service has its own functional requirements and responsibilities.

## User Service Requirements

`user-service` is responsible for identity, authentication, profiles, and role-based access control.

Main requirement areas:

- user registration
- user authentication
- JWT issuance
- authentication enforcement
- role-based access control
- retrieve own profile
- update own profile

Important requirements include:

- users can register with valid email and password
- email addresses must be unique
- passwords must be validated and stored securely
- successful login must issue a signed JWT
- JWTs must contain at least `userId` and `role`
- JWTs must expire
- inactive or invalid users must not receive tokens
- protected endpoints must require authentication
- unauthenticated or invalid-token requests must be rejected
- role checks must be enforced consistently
- users can retrieve and update only their own profile
- profile responses must exclude sensitive fields

## Book Service Requirements

`book-service` manages the library catalogue.

Main requirement areas:

- add books
- remove books from availability
- update book details
- maintain correct availability counts
- support search

Important requirements include:

- only authorised librarian/admin users can add or modify books
- book data must be validated before being stored
- books are stored in both a relational database and JSON document form
- `totalCopies` cannot be reduced below copies currently on loan
- `numAvailable` must stay consistent with borrowing and returning
- search should support keyword matching and filtering
- search input should protect against injection attacks

## Loan Service Requirements

`loan-service` manages borrowing, returning, overdue handling, fines, and loan events.

Main requirement areas:

- borrow book
- return book
- retrieve active loans
- retrieve loan history
- overdue detection
- due-date and overdue alerts
- loan state rules
- publish loan events

Important requirements include:

- authenticated users can borrow and return books
- borrowing must check book availability through `book-service`
- duplicate active loans for the same user and book must be prevented
- returns must update status and return date
- overdue returns must calculate fines
- users can only see their own loans and loan history
- overdue detection must run on a schedule
- reminder and overdue alerts must be scheduled and retried when needed
- loan lifecycle events must be published for recommendation features

## Recommendation Service Requirements

`recommendation-service` generates personalised book recommendations.

Main requirement areas:

- generate personalised recommendations
- update recommendations after borrowing
- use external data sources
- support cold-start users
- support cold-start books
- meet performance requirements

Important requirements include:

- recommendations should be ranked
- recommendation data should include `userId`, book ids, scores, and model version
- recommended books must exist in `book-service`
- the system should handle missing data gracefully
- cold-start users should receive fallback recommendations
- new books should be included in recommendation logic
- recommendation retrieval should be performant and monitored

## API Gateway Requirements

The API Gateway is the single public entry point to the backend.

Main requirement areas:

- single entry point
- request routing
- centralised CORS
- authentication context propagation
- standardised error handling

Important requirements include:

- clients should use one base URL
- gateway should route requests to the correct service by path
- undefined routes should return `404`
- CORS should be configured centrally
- approved frontend origins should be allowed
- preflight `OPTIONS` requests must be handled correctly
- authenticated requests should forward auth context downstream
- public and protected routes must be handled correctly
- gateway errors should return structured JSON without exposing internal details

## Frontend Core Requirements

Frontend Core provides the shared React application structure and infrastructure.

Main requirement areas:

- shared layout
- client-side routing
- protected routes
- session persistence and restoration
- API client and interceptors
- Redux store setup
- role-aware UI rendering
- validation utilities
- environment-based configuration

Important requirements include:

- support public and protected route layouts
- redirect unauthenticated users away from protected pages
- persist session data and restore it on app startup
- attach auth tokens to API requests
- handle `401` responses centrally
- store role information for route guards and UI rendering
- provide reusable validation and error-mapping utilities
- load API base URLs from environment configuration

## Frontend Feature Requirements

Frontend Features covers the actual user-facing pages and feature UI.

Main requirement areas:

- add book form
- borrow button
- search bar
- recommendation display
- loading and error states
- admin dashboard
- login UI

Important requirements include:

- admin users should have access to add-book and admin dashboard features
- borrow actions should reflect availability and loading state
- search should update displayed results and show empty/error states
- recommendation UI should show loading, empty, and error states clearly
- loading and error components should be reusable
- login UI should provide good feedback and loading behavior

## Cross-Service Themes

Across the project, there are a few common expectations:

- use stable DTOs for API responses
- return clear validation and error responses
- apply authentication and authorization consistently
- do not expose sensitive data
- keep frontend and backend integration predictable

## Summary

The project requirements define a microservice-based E-Library system where:

- `user-service` manages identity and profiles
- `book-service` manages catalogue data
- `loan-service` manages borrowing and returns
- `recommendation-service` supports personalised suggestions
- `api-gateway` handles routing and edge concerns
- the frontend provides secure, role-aware user experiences on top of those services

For exact wording and full traceability, refer back to [Requirements - Assignment 2 Document]
