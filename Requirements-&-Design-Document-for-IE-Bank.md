# Introduction
The IE Bank Web Application provides banking services such as account management, transactions, and balance checks. It is developed using a full-stack architecture with Vue.js for the frontend, Flask for the backend, and Azure for cloud deployment.

### General System Description
System Context
The application interfaces with users, a backend API, and a database hosted on Azure.
### Assumptions
Users will have secure credentials to access their accounts.
The application runs on modern web browsers.
### Constraints
Must comply with banking regulations and data privacy laws.

# Software Requirements
### Functional Requirements
User Authentication: Secure login and registration.
Account Management: CRUD operations for accounts.
Transaction Processing: Deposits, withdrawals, and transfers.
Balance Inquiry: Display account balance.
### Non-Functional Requirements
Scalability: Utilizes Azure’s scalable infrastructure.
Performance: Must respond within 2 seconds for all user requests.
Security: Implements HTTPS and JWT for secure communication.
### Security
Encryption: Data in transit and at rest must be encrypted.
Access Control: Role-based access for admin and users.
### Availability and Reliability
Azure App Services ensure 99.9% uptime.
### Recoverability
Automated daily database backups for data restoration.
### Business Continuity
Disaster recovery procedures with Azure's built-in features.

### Cost Management
Cost-efficient deployment using Azure's monitoring and scaling features.

# Software Modelling
Use Case and Sequential Model
Use Case: Users perform actions like Login, account creation, account editing and deleting.
Sequential Model: API receives the request, processes it with backend logic, and updates the database accordingly.
<img width="1315" alt="Screenshot 2024-10-15 at 22 47 51" src="https://github.com/user-attachments/assets/128dbe84-1773-49b9-96d8-25534402202e">


API connections being received by the backend when playing with the frontend
<img width="965" alt="Screenshot 2024-10-15 at 22 48 15" src="https://github.com/user-attachments/assets/bb246c56-748b-4128-b95a-78c11ce58993">


Entity Relationship Diagram
Accounts: Stores user details, balances, and account numbers.
Transactions: Logs details such as amount, type, and timestamps.
<img width="959" alt="Screenshot 2024-10-15 at 22 51 17" src="https://github.com/user-attachments/assets/125acda6-45f9-40a5-9f76-1eaeb0e920db">

# Design
Infrastructure Architecture Design
Bicep templates provision Azure App Services, PostgreSQL, and other resources.

GUI Mockups
Azure website login
<img width="1429" alt="Screenshot 2024-10-15 at 19 55 33" src="https://github.com/user-attachments/assets/c06ffb04-5bdc-4615-8f3e-217af138ae1e">

Azure website Accounts Page
<img width="1433" alt="Screenshot 2024-10-15 at 22 17 01" src="https://github.com/user-attachments/assets/cba4cfd2-ef4a-489d-9e13-9b8cd4990150">

Azure website logs
<img width="460" alt="Screenshot 2024-10-15 at 22 17 19" src="https://github.com/user-attachments/assets/5f17994b-5695-4ed1-8cfd-48da5263d003">

Environments Design
Development: Local and Azure environments for testing.(could not be used at the moment because it was deleted)
UAT: Azure environment with mirrored configurations for user testing.
Production: Deployed on Azure with scaling enabled.
Release Strategy
Continuous multiple deployments using GitHub Actions

# Software Quality Assurance (SQA)
Test Plan
Unit Tests: For individual backend components.
Integration Tests: Verifies interactions between frontend and backend.
End-to-End Tests: Full application tests using simulated user actions.