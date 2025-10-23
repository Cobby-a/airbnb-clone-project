# 🐱 Airbnb Application

A backend system The Airbnb Clone Project to simulate the development of a robust booking platform like Airbnb.

## Goal of the project
Focusing on building backend systems, database design, API development, and application security for the system

### Tech Stacks

Python/ Django

## Team Roles

#### Project Manager
Oversees the schedule and execution of the project, ensuring work is delivered on time.

#### UI/UX Designer
Designs the application's look, feel, and flow, creating wireframes and final visual assets for a great user experience.

#### Backend Developer
Builds the server-side logic and core APIs for functionality like user authentication, booking, and listing management.

#### Frontend Developer
Implements the user interface based on design, creating the interactive parts users see (e.g., search page, property cards).

#### Database Administrator
Designs and manages the database structure, ensuring data is stored securely and can be accessed efficiently.

#### Quality Assurance
Tests the entire application to find and report bugs, ensuring all features meet the required quality standards.

#### DevOps Engineer
Manages the infrastructure and deployment process, setting up CI/CD pipelines and monitoring the system's performance.


## Technology Stack

#### Django
The high-level Python web framework used to build the core backend application, manage user accounts, and handle application logic.

#### Django REST Framework
A powerful toolkit for Django that enables building the RESTful APIs (endpoints) to handle data requests from the frontend

#### MySQL
The relational database management system used for secure, structured, and persistent storage of all application data

#### Docker
Used for containerization, ensuring the entire backend environment (including Django and the database) is consistent, reproducible, and easy to deploy across all developer and production machines.

#### GitHub Actions
The Continuous Integration/Continuous Deployment (CI/CD) platform used to automate testing, building, and deployment workflows, ensuring a smooth and rapid release process.

## Database Design

| Entity | Key Fields | Relationships (One-to-Many/Many-to-Many) |
| :--- | :--- | :--- |
| **Users** | `id` (PK), `username`, `email`, `is_host` (Boolean), `password_hash` | **One-to-Many:** One User can create **many Properties** and **many Bookings** and **many Reviews**. |
| **Properties** | `id` (PK), `host_id` (FK to Users), `title`, `price_per_night`, `is_available` | **One-to-One:** Each Property belongs to one **Host** (User). **One-to-Many:** One Property can have **many Bookings** and **many Reviews**. |
| **Bookings** | `id` (PK), `user_id` (FK to Users), `property_id` (FK to Properties), `check_in_date`, `status` (e.g., Pending, Confirmed) | **One-to-One:** Belongs to one **User** (Guest) and one **Property**. **One-to-One:** A Booking can have one associated **Payment**. |
| **Reviews** | `id` (PK), `user_id` (FK to Users), `property_id` (FK to Properties), `rating` (1-5), `comment` | **One-to-One:** Belongs to one **User** and one **Property**. **One-to-Many:** A **Property** can have many **User** ratings.|
| **Payments** | `id` (PK), `booking_id` (FK to Bookings), `amount`, `transaction_status`, `payment_method` | **One-to-One:** Each Payment is associated with a single **Booking**. |


## Feature Breakdown

This project simulates a full-stack booking platform by implementing the following core features:

| Feature | Contribution to the Project |
| :--- | :--- |
| **User Management & Authentication** | Handles user registration, login, and authorization. This ensures secure access and differentiates between **Guests** (can book) and **Hosts** (can list properties), which is foundational for the entire platform. |
| **Property Management** | Allows authenticated **Hosts** to create, read, update, and delete their property listings. This forms the core inventory of the application, including details like pricing, description, and availability. |
| **Search & Filtering System** | Enables **Guests** to discover properties based on criteria such as location, dates, and price range. It's crucial for the user experience and the core mechanism for matching supply with demand. |
| **Booking & Reservation System** | Manages the process of reserving a property for specific dates and updating availability. This feature is central to the business logic, ensuring double-booking is prevented and reservations are tracked. |
| **Payment System Integration** | Processes financial transactions for confirmed bookings securely. It ensures the platform can monetize the service and handle refunds or transaction status updates reliably. |
| **Review & Rating System** | Allows **Guests** to submit feedback after a stay. This builds trust within the community, provides valuable information for future guests, and helps hosts improve their listings. |


## API Security

Securing the backend APIs is paramount to protecting both the platform and its users. The following measures will be implemented to ensure a robust security posture:

| Security Measure | Description | Crucial for Project Area |
| :--- | :--- | :--- |
| **Authentication (Token-Based)** | Verifies the identity of every user (Guest or Host) attempting to access protected resources. | **User Data & Identity:** Ensures only the legitimate user can access or modify their profile, bookings, and property listings. |
| **Authorization (Permissions)** | Defines what an authenticated user is *allowed* to do. For example, a Host can only modify their own properties, and a Guest cannot create a listing. | **Property & Data Integrity:** Prevents unauthorized creation, modification, or deletion of other users' listings or bookings. |
| **Input Validation & Sanitization** | Checks all incoming data against expected formats and removes malicious code (like SQL injection or XSS attempts) before processing. | **Database Integrity & Security:** Protects the underlying MySQL database from malicious attacks and ensures that only clean, expected data is stored. |
| **Rate Limiting** | Restricts the number of API requests a user or IP address can make within a specific time window. | **Service Stability & Denial-of-Service (DoS) Prevention:** Protects the APIs from being overwhelmed or abused by bots or excessive traffic, ensuring continuous service availability. |
| **Secure Payment Integration** | Ensures that sensitive payment information is never stored directly on the server but handled securely via a trusted third-party processor (e.g., Stripe, PayPal). | **Financial Security:** Critical for compliance (e.g., PCI DSS) and protecting users' financial details from breaches. |


## CI/CD Pipeline

The **CI/CD Pipeline** (Continuous Integration and Continuous Delivery/Deployment) is an automated approach to software development that brings significant speed and reliability to the entire process.

### What is CI/CD?

* **Continuous Integration (CI):** The practice where developers frequently merge their code changes into a central repository (like the main branch). Each merge automatically triggers an **automated build and test** sequence (e.g., running unit tests and integration tests) to immediately catch integration errors.
* **Continuous Delivery/Deployment (CD):** The automated process of preparing and then releasing the code. **Continuous Delivery** means the application is always in a deployable state, ready to be pushed to staging/production. **Continuous Deployment** automates the final step, pushing code that passes all tests directly to production.

### Why It's Important for the Project

CI/CD is crucial for the Airbnb Clone project for several reasons:

1.  **High Reliability:** Automated testing ensures that new features (like booking or property listing updates) don't introduce bugs or break existing functionality before reaching users.
2.  **Faster Releases:** It eliminates manual, time-consuming steps in the deployment process, allowing for quicker delivery of bug fixes and new features.
3.  **Consistency:** Using tools like **Docker** ensures the application runs in the exact same environment during testing, staging, and production, eliminating the dreaded "it works on my machine" problem.

### Key Tools

The following tools are commonly used to implement a CI/CD pipeline, and some will be integrated into this project:

* **GitHub Actions** (or GitLab CI, Jenkins): The orchestration tool used to define the pipeline workflow (when to build, test, and deploy).
* **Docker:** Used for **containerization** to package the application and its dependencies into a consistent, runnable unit.
* **Testing Frameworks (e.g., Python's `unittest`, `pytest`):** Used to run the automated tests within the CI stage.