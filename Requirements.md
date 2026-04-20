## 1. Overview

The E-Library System is a distributed platform designed to allow users to browse, borrow, and manage books online. It supports students, staff, and administrators, and includes authentication, catalogue management, loan processing, and AI-powered recommendations.

---

## 2. Functional Requirements

---

## 2.1 User & Authentication Service

### FR-USER-01 — User Registration
- The system shall allow users to register with email and password  
- The system shall enforce unique email addresses  
- The system shall validate password strength  
- The system shall assign a role (User, Staff, Admin)  
- The system shall securely store credentials  
- The system shall return validation errors for invalid input  

### FR-USER-02 — User Authentication
- The system shall authenticate user credentials  
- The system shall issue a JWT token on success  
- The system shall reject invalid credentials  
- The system shall not expose sensitive information  

### FR-USER-03 — JWT Handling
- JWT must include userId and role  
- JWT must be secure and verifiable  
- JWT must have expiration  
- Tokens shall not be issued for invalid users  

### FR-USER-04 — Authentication Enforcement
- All protected endpoints require authentication  
- Only login/register endpoints are public  
- Invalid or expired tokens must be rejected  
- Standard error responses must be returned  

### FR-USER-05 — Role-Based Access Control
- Access must be based on user role  
- Admin endpoints restricted to admin users  
- Users cannot access unauthorised resources  
- Forbidden responses must be returned  

### FR-USER-06 — Retrieve Profile
- Users can retrieve their own profile  
- Users cannot access other profiles  
- Sensitive data must not be returned  

### FR-USER-07 — Update Profile
- Users can update allowed fields  
- Data must be validated  
- Email updates must remain unique  
- Restricted fields cannot be modified  

---

## 2.2 Book Catalogue Service

### FR-BOOK-01 — Add Book
- Only authorised librarians can add books  
- All fields must be validated  
- Books must be persisted and searchable  
- Multiple copies must be supported  

### FR-BOOK-02 — Remove Book
- Books must not be deleted from database  
- Copies should be marked UNAVAILABLE  

### FR-BOOK-03 — Modify Book
- Only librarians can update book data  
- All fields must be validated  
- copiesAvailable must be system-calculated  

### FR-BOOK-04 — Maintain Availability
- Book status updated on borrow/return events  
- Availability derived from BookCopy state  

## FR-BOOK-05 — Search
- Search must support keyword queries  
- Results must be filterable (genre, language, etc.)  
- Inputs must be sanitised  

---

## 2.3 Loan Service

### FR-LOAN-01 — Borrow Book
- Users must be authenticated  
- Book availability must be verified  
- Duplicate active loans must be prevented  

### FR-LOAN-02 — Return Book
- Loan must exist  
- Cannot return twice  
- Status must update to RETURNED  
- Fine must be calculated if overdue  

### FR-LOAN-03 — Retrieve Active Loans
- Users can view their own loans  
- Must include ACTIVE and OVERDUE  
- Return empty list if none  

### FR-LOAN-04 — Loan History
- Only RETURNED loans shown  
- Ordered by most recent  
- Users cannot access others' history  

### FR-LOAN-05 — Overdue Detection
- System runs scheduled job  
- Detect overdue loans  
- Update status to OVERDUE  

### FR-LOAN-06 — Notifications
- Schedule due-date reminders  
- Schedule overdue alerts  
- Do not notify returned loans  

### FR-LOAN-07 — Invariants
- Loans must have dueDate  
- No invalid state transitions  
- Fine must not be negative  

### FR-LOAN-08 — Events
- Publish borrow and return events  
- Include loanId, userId, bookId, timestamp  

---

## 2.4 Recommendation Service

### FR-REC-01 — Generate Recommendations
- System generates ranked recommendations  
- Must include valid books only  
- Sorted by relevance score  

### FR-REC-02 — Update After Borrowing
- Update recommendations after loan events  
- Use latest user data  

### FR-REC-03 — Data Sources
- Retrieve data from Book and Loan services  
- Handle missing data gracefully  

### FR-REC-04 — Cold Start Users
- Provide fallback recommendations  
- Use content-based filtering  

### FR-REC-05 — Cold Start Books
- Include new books in recommendations  
- Generate feature vectors  

---

## 2.5 Frontend Core

### FR-FCORE-01 — Layout
- Provide reusable layout components  
- Support shared UI structure  

### FR-FCORE-02 — Routing
- Support public and protected routes  
- Enforce authentication and roles  

## FR-FCORE-03 — Session Management
- Persist authentication state  
- Restore session on reload  
- Clear session on logout  

### FR-FCORE-04 — API Client
- Use centralised API client  
- Attach JWT automatically  
- Handle 401 responses  

### FR-FCORE-05 — State Management
- Use Redux Toolkit  
- Handle async states (loading, error)  

### FR-FCORE-06 — Role-Based UI
- UI must adapt to user roles  
- Hide unauthorised features  

### FR-FCORE-07 — Validation
- Provide reusable validation utilities  
- Display structured errors  

### FR-FCORE-08 — Configuration
- Use environment variables  
- Avoid hardcoded values  

---

## 2.6 Frontend Features

### FR-UI-01 — Add Book Form
- Admin-only access  
- Validate inputs  
- Show success/error feedback  

### FR-UI-02 — Borrow Button
- Only for available books  
- Prevent duplicate requests  

## FR-UI-03 — Search UI
- Search by keyword  
- Display filtered results  

### FR-UI-04 — Recommendations UI
- Display recommended books  
- Show loading and error states  

### FR-UI-05 — Loading & Error States
- Provide reusable components  
- Avoid blank screens  

### FR-UI-06 — Admin Dashboard
- Admin-only access  
- Provide admin navigation  

### FR-UI-07 — Login UI
- Accept user credentials  
- Show loading and error states  

---

## 2.7 API Gateway

### FR-GW-01 — Single Entry Point
- All requests go through gateway  
- Internal services not exposed  

### FR-GW-02 — Routing
- Route requests based on path  
- Return 404 for unknown routes  

### FR-GW-03 — CORS
- Configure centrally  
- Allow approved origins only  

### FR-GW-04 — Authentication Propagation
- Forward JWT without modification  
- Only allow public routes without auth  

### FR-GW-05 — Error Handling
- Return standardised JSON errors  
- Do not expose internal details  

---

### 3. Non-Functional Requirements

### NFR-SYS-01 — Security
- Use HTTPS  
- Use JWT authentication  

### NFR-SYS-02 — Access Control
- Enforce RBAC across system  

### NFR-SYS-03 — Performance
- Response time < 2 seconds  

### NFR-SYS-04 — Scalability
- Services must scale independently  

### NFR-SYS-05 — Reliability
- Services must operate independently  

### NFR-SYS-06 — Maintainability
- Use layered architecture  

### NFR-SYS-07 — Logging
- Log authentication and loan activity  

### NFR-SYS-08 — Usability
- Provide clear UI feedback  

---

### 4. Summary

This document defines all functional and non-functional requirements for the E-Library system. These requirements are derived from user stories and form the foundation for system design, implementation, and testing.
