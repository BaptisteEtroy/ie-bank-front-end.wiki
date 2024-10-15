
### Requirements & Design Document for IE Bank
## Introduction
The IE Bank Web Application provides banking services such as account management, transactions, and balance checks. It is developed using a full-stack architecture with Vue.js for the frontend, Flask for the backend, and Azure for cloud deployment.

eneral System Description
System Context
The application interfaces with users, a backend API, and a database hosted on Azure.
Assumptions
Users will have secure credentials to access their accounts.
The application runs on modern web browsers.
Constraints
Must comply with banking regulations and data privacy laws.
## Software Requirements
Functional Requirements
User Authentication: Secure login and registration.
Account Management: CRUD operations for accounts.
Transaction Processing: Deposits, withdrawals, and transfers.
Balance Inquiry: Display account balance.
Non-Functional Requirements
Scalability: Utilizes Azure’s scalable infrastructure.
Performance: Must respond within 2 seconds for all user requests.
Security: Implements HTTPS and JWT for secure communication.
Security
Encryption: Data in transit and at rest must be encrypted.
Access Control: Role-based access for admin and users.
Availability and Reliability
Azure App Services ensure 99.9% uptime.
Recoverability
Automated daily database backups for data restoration.
Business Continuity
Disaster recovery procedures with Azure's built-in features.
## Cost Management
Cost-efficient deployment using Azure's monitoring and scaling features.
System Maintenance and Support
Ongoing support provided through CI/CD pipelines for updates and bug fixes.
## Software Modelling
Use Case and Sequential Model
Use Case: Users perform actions like account creation, login, and transactions.
Sequential Model: API receives the request, processes it with backend logic, and updates the database accordingly.
Insert screenshots or diagrams showing use case and sequence models here.

Entity Relationship Diagram
Accounts: Stores user details, balances, and account numbers.
Transactions: Logs details such as amount, type, and timestamps.
Insert the ERD diagram here.

Data Flow Diagram
Shows data movement between user interactions, API requests, and database updates.
Insert DFD here.

## Design
Infrastructure Architecture Design
Bicep templates provision Azure App Services, PostgreSQL, and other resources.
Insert architecture diagram showing components and interactions here.

GUI Mockups
Mockups for login, dashboard, and transaction pages.
Insert mockup screenshots here.

Environments Design
Development: Local and Azure environments for testing.
UAT: Azure environment with mirrored configurations for user testing.
Production: Deployed on Azure with scaling enabled.
Release Strategy
Continuous Deployment using GitHub Actions for automated testing, deployment, and versioning.
## Software Quality Assurance (SQA)
Test Plan
Unit Tests: For individual backend components.
Integration Tests: Verifies interactions between frontend and backend.
End-to-End Tests: Full application tests using simulated user actions.
CI/CD: GitHub Actions automate testing for every code push.
Insert screenshots showing CI/CD pipeline and test results here.