# Basic Project Requirements 

The E-Library is a web app that lets students and staff browse and borrow academic resources online. Admins/librarians manage the catalogue and oversee borrowing activity, including due dates, reminders, and overdue fines. 


***


## Functional requirements (what the system should do) 

Users & access: 

    Users can log in and out. 

    The system supports different user types: Student/Staff/Admin, with different permissions. 

Browse & search: 

    Users can browse the library catalogue and view book/resource details. 

    Users can search and filter results by title, author, category, and availability. 

Borrowing and returning: 

    Users can borrow items that are available. 

    The system records each borrow (who borrowed it, when, and the due date). 

    Users can return borrowed items, and the system updates availability. 

Overdue handling: 

    The system tracks due dates and detects overdue items. 

    If something is returned late, the system calculates a fine based on a simple rule (e.g., per day overdue, to be decided). 

Notifications: 

    Users receive reminders as due dates approach. 

    Users receive alerts when something becomes overdue (and can be told the fine amount). 

Admin/Librarian features: 

    Admins can add, update, delete, and categorise books/resources. 

    Admins can monitor borrowing activity (active loans, returns, overdue items). 

 
***

## Non-functional requirements (how the system should behave) 

Usability: 

    The system should be simple to navigate and provide clear feedback for user actions. 

Reliability: 

    Core features should behave consistently and keep data accurate (especially availability and borrowing status). 

Performance: 

    Browsing, search, and key actions should feel responsive during normal use. 

Scalability: 

    The system should support growth in users, resources, and activity without major redesign. 

Security & privacy: 

    User data and borrowing records should be protected, with admin-only access to management features. 

Maintainability: 

    The codebase should be easy to understand, update, and extend as new features are added. 