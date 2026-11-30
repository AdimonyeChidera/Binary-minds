CAMPUS LOST & FOUND SYSTEM01 – System Architecture

1. Architectural Layers and Workflow

To keep the Campus Lost & Found System organized, scalable, and easy to maintain, we are building it on a Three-Tier Client-Server Architecture. Dividing the system into three distinct layers ensures each part has a clear, independent job—meaning updates to the interface won't disrupt the database, and vice versa.

Presentation Layer (Frontend): This is everything students and staff see and interact with directly in their web browsers. It provides a clean interface where users can register, log in, submit lost or found item reports, search for belongings, submit claims, and manage their posts. We are using HTML to structure the pages, CSS to handle the visual design and layout, and JavaScript to validate inputs and power interactive features.

Application Layer (Backend): Acting as the brain of the system, this layer bridges the user interface and the database. Whenever a user submits a report, searches for an item, or files a claim, the backend processes the request and enforces the system's rules—handling user authentication, item management, ownership verification, and administrative controls. Our team will finalize the specific backend framework after evaluating our project requirements.

Data Layer (Database): This is the system's memory, responsible for securely storing, organizing, and retrieving records—including registered users, lost and found listings, claims, and item categories. We propose using MySQL to manage this data, with the final setup tailored to our development and hosting needs.

Together, these three layers create a smooth pipeline that helps students and staff report, track, and recover lost belongings across campus.

2. Core Backend Components

The backend relies on six core modules to keep the platform running smoothly:

Authentication and User Management: Handles account registration, secure logins, and profile updates. It stores essential user details—such as full name, matriculation number, email, and encrypted passwords—while managing role-based permissions so students and administrators only access features meant for them.

Lost Item Management: Processes reports from students missing their belongings. It captures key details—including the item's name, category, description, last known location, date lost, and optional photos—while allowing users to view and edit their active posts.

Found Item Management: Logs details submitted by students or staff who discover unattended items on campus. By recording the item's name, category, description, location, and date found, this module makes recovered belongings visible to their rightful owners.

Search and Filtering: Helps users track down missing belongings by searching item names and filtering results by category, location, or status. While advanced features like automated matching and image recognition are out of scope for version one, they remain strong candidates for future updates.

Claims and Ownership Verification: Manages requests from users who spot their missing belongings on the platform. It captures claim descriptions and answers to verification questions so administrators can review the proof before approving or rejecting a claim. Once an item is approved and handed back, its status updates accordingly.

Database Communication: Manages the direct connection between the application logic and the database, handling all Create, Read, Update, and Delete (CRUD) operations across user accounts, reports, claims, and categories reliably and safely.

3. Technology Stack Rationale

Each technology in our stack was chosen for a specific role in building a reliable, accessible platform:

Frontend Technologies

HTML: Provides the foundational structure for our web pages, including the homepage, authentication forms, reporting dashboards, and search interface. It is universally supported across browsers and straightforward to build with.

CSS: Controls the visual presentation—from colors and typography to spacing and responsive layouts—ensuring the site works smoothly across laptops, tablets, and smartphones.

JavaScript: Brings the interface to life by handling client-side form validation, dynamic search filtering, and real-time user feedback without unnecessary page reloads.

Database Technology

MySQL: Proposed as our database management system for storing user accounts, item reports, claims, and categories. Because it excels at handling structured data and relational links between records, it fits our data model naturally.

Backend Technology

Backend Framework: Our team has intentionally kept the specific backend language or framework open for now. We will finalize this choice after comparing suitable options against our system requirements, performance targets, and hosting setup.

4. Proposed Database Structure

To keep records organized without duplication, the database is structured around four primary tables:

Users Table: Stores registered account details (user_id, full_name, matric_number, email, password, and role).

Items Table: Tracks all lost and found reports (item_id, user_id, item_name, category, description, report_type, location, date_reported, image, and status).

Claims Table: Logs ownership claims submitted by users (claim_id, item_id, claimant_id, claim_description, verification_answer, claim_status, and date_claimed).

Categories Table: Standardizes item classifications such as electronics, documents, clothing, books, and accessories (category_id and category_name).

These tables link together using relational IDs—for example, a single user can submit multiple item reports, and a single found item can receive multiple ownership claims.

5. System Workflow

Every interaction on the platform follows a clear step-by-step flow across the three architectural layers:

User Registration and Login: A user enters their account details on the frontend. The backend validates the input and communicates with the database to either create a new account or verify existing login credentials.

Reporting a Lost or Found Item: The user completes a lost or found item form. The backend validates and processes the submission before saving it to the database, immediately making the listing visible on the platform.

Searching for Items: Users enter keywords or apply filters like category, location, or status. The backend processes the query and pulls matching item records from the database.

Submitting a Claim: When a user recognizes their item, they submit a claim with supporting proof. The backend logs the request in the database for administrative review.

Ownership Verification and Collection: An administrator or designated staff member reviews the claim details against the item's records. Once approved, arrangements are made to return the item, and its status is updated to Returned.

Separating the Campus Lost & Found System into presentation, application, and data layers gives our team a solid, maintainable blueprint for development. Anchored by HTML, CSS, and JavaScript on the frontend, MySQL for structured data storage, and a soon-to-be-finalized backend stack, this architecture provides a dependable, centralized way for students and staff to recover lost property across campus.