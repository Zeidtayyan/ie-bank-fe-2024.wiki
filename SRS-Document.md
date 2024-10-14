## Introduction

The IE Bank Corp has recognised the need to upgrade its bank account management system to meet modern user expectations and ensure the continued growth of the bank's services. The current system, while functional, lacks some key features and capabilities that are now essential for an optimal user experience and operational efficiency.

The Key Features of the project:

- The web application will present a homepage when users access the root URL of the website, offering a straightforward interface for easy navigation.
- The application will also include a new field for bank account details, specifically allowing users to enter the country when setting up a new account.

The primary objectives of this software project include:

- Developing a fully functional homepage for the web application.
- Adding a new field to capture the account country during the account creation process.

## Assumptions and Constrains

### Assumptions

The successful enhancement of the bank account management system relies on the critical assumption that the current IT infrastructure at IE Bank Corp. will continue to function reliably and be readily accessible. This stability is essential for building upon the existing work. Should this assumption change, such as encountering unforeseen issues in the existing codebase or suboptimal design practices, it could greatly affect the project’s progress and necessitate adjustments to the requirements and timelines.

### Constraints

The primary constraints of the account management system are as follows:

- The system must adhere to industry-specific regulations and security protocols, particularly data privacy laws such as GDPR, to ensure the secure handling and storage of customer information.
- The front-end of the web application is built using Vue.js, while the back-end utilizes Python APIs. To maintain system uniformity and ensure smooth integration, all additional features and updates must be developed using these technologies.

## General System Description

### System Context

The Bank Account Management System enables users to manage their bank accounts through a user-facing web application. It consists of three main components: a frontend (Bank Web Interface), a backend (Bank API), and a database (Account Storage - PostgreSQL).

- The Bank Web Interface is what users interact with directly, allowing them to access and manage their accounts through a simple and intuitive interface.

- The Bank API operates behind the scenes. When users perform actions such as submitting a form or viewing account details, the API processes these requests, ensuring that the necessary operations are performed on the database.

- The Account Storage (PostgreSQL Database) securely holds all account data, including account balances, transactions, and personal details. The backend communicates with this database to fetch or update data based on the user's interactions through the web interface.

### Infrastructure Architecture design

TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview

### Environments design

For this project, three primary environments are established: local, cloud development, and UAT (user acceptance testing). The local environment is used at the initial phase of development, where developers create and test the first versions of the code on their own machines. After the code reaches a stable point, it is transferred to the cloud development environment, where integration and more extensive testing occur in a setup that mimics the actual production environment. Finally, the UAT environment is designed for end-user testing to verify that the application meets all requirements before it is ready for production deployment. Each environment serves a vital role throughout the development cycle, ensuring that the system is built, tested, and improved efficiently at every stage.

### Release strategy

The release strategy for this project ensures efficient deployment across the local, cloud development, and UAT environments. Initially, code is developed and tested locally, then pushed to a version control system like GitHub, which integrates with CI/CD pipelines for automated deployment. The cloud development environment uses this pipeline to build, test, and deploy code, with necessary elements like configuration files and infrastructure (e.g., Azure App Service, PostgreSQL) managed seamlessly.

For the UAT environment, the deployment process mirrors production closely, with additional infrastructure such as load balancers and monitoring tools. This ensures a stable environment for user testing, where feedback is collected to finalize the application. This streamlined release strategy uses automated testing and CI/CD to ensure smooth transitions between environments, minimizing risk and ensuring quality at each stage.

## Functional requirements

1- User Registration: Users can register by providing their name, email, and password. Input validation ensures correct data formats and completeness.

2- User Login: Users log in with their email and password. Accounts are locked after three failed attempts, with recovery options provided.

3- Create New Bank Account: Users can create a new account by selecting the account type, currency, and country. All fields are validated before submission.

4- Retrieve Account Details: Users can view account details, including balance and recent transactions, retrieved in real-time from the database.

5- Deposit Funds: Users can deposit funds into their account. The system validates the deposit amount and updates the balance instantly.

6- Withdraw Funds: Users can withdraw funds, with the system ensuring sufficient balance before processing. The account balance updates in real-time.

7- Transfer Funds Between Accounts: Users can transfer funds between accounts, with validation for account numbers and available balance before completing the transfer.

8- Check Account Balance: Users can check their account balance at any time, with real-time updates displayed from the database.

9- View Transaction History: Users can view their transaction history, with transactions displayed chronologically and filter options available.
10- Edit Account Information: Users can edit account details like name and country, with input validation ensuring accurate information.

11- Close Bank Account: Users can close an account if there is no remaining balance, with warnings provided before account closure.

12- Currency Conversion: The system supports currency conversion during transfers using real-time exchange rates from an external API.

13- Generate Account Statements: Users can generate and download monthly account statements in PDF format, summarizing their transactions.

14- Error Handling on Invalid Inputs: The system displays error messages for invalid inputs, such as incorrect account details or incomplete forms.

15- Two-Factor Authentication: The system uses two-factor authentication for sensitive actions like account changes and high-value transactions.

16- Account Activity Notifications: Users receive notifications via email or SMS for significant activities like deposits, withdrawals, or failed login attempts.

17- User Account Locking and Recovery: Accounts are locked after multiple failed login attempts, with users able to recover their account via password reset.

18- Data Encryption and Security: All sensitive data is encrypted during transmission and storage to comply with security standards and regulations.

19- Admin User Management: Admins can manage user accounts, including resetting passwords, unlocking accounts, and viewing user activity logs.

20- Audit Logs for Transactions: The system generates audit logs for all transactions, including timestamps and user details for traceability and security.

## Non-functional requirements

### Security

For our system, all data must be transmitted securely using HTTPS with SSL certificates, ensuring no data is exposed through unsecured connections like HTTP. Azure Active Directory will manage user authentication and authorization, allowing only verified users to access both the application and the database. To further secure the network, access will be restricted to specific IP addresses. Sensitive information, such as passwords and API keys, will be stored securely using Azure Key Vault. Additionally, the application will be protected from potential threats using Azure's DDoS protection and firewalls to safeguard against attacks.


### Availability and reliability

To ensure availability and reliability, the system must have redundancy across multiple availability zones to prevent a single point of failure, with automatic failover tested regularly. Continuous monitoring should be enabled to detect and alert the support team of any potential issues, ensuring response times within 15 minutes. Backups should be performed daily and stored across multiple regions, with a maximum recovery time of 30 minutes. The system must maintain a high reliability rate, targeting at least 200 hours of continuous operation between failures, with any failures addressed within 30 minutes. Regular load and stress testing should be conducted to confirm the system’s ability to handle peak loads without degradation.

### Recoverability

For the system's recoverability, frequent automated backups must be conducted every 30 minutes to minimize data loss in the event of a failure. A Recovery Time Objective (RTO) of 30 minutes or less should be established to restore operations quickly. The system should leverage geographic redundancy, replicating key services and databases across multiple regions for swift failover in case of local failures. A comprehensive disaster recovery plan should be in place, regularly updated, and tested to ensure its effectiveness. Continuous monitoring of the system's health will trigger alerts for immediate corrective actions when failures occur, ensuring timely recovery.



### Business Continuity

To support business continuity, the system must store copies of critical data (such as the PostgreSQL database) in geographically distributed data centers for backup. The application should employ redundant systems, including load balancers and failover mechanisms, to ensure traffic is rerouted to operational components if any failure occurs. Regular disaster recovery drills should be performed to test the effectiveness of the business continuity plan, and ensure personnel are familiar with the necessary steps during a disaster. A clear communication plan must be established to inform users of system status, recovery times, and alternative methods of accessing critical services. Establishing clear SLAs with defined uptime and recovery time objectives will help manage customer expectations and ensure trust in the system's reliability during disruptions.



### Cost management

To optimize costs, the system can leverage Azure’s Business Critical tier for databases, providing high resilience with isolated replicas, at a cost of approximately €790 per month for 10GB. By utilizing Reserved Instances with 1-year or 3-year commitments, we can reduce this cost. For primary storage, the PostgreSQL Database offers a cost-efficient solution at around €140 per month for 10GB of storage in Spain, with auto-scaling to prevent over-provisioning during low-demand periods. Azure Application Insights charges €0.009 per additional API request beyond the 1,000 free API calls per day. Given our expected 7,000 API calls daily, we estimate a daily cost of €0.06. To reduce API costs, we can adjust polling intervals or batch requests. Lastly, Azure’s cost management tools will enable us to set up alerts and track budget usage, helping avoid unexpected spikes and further reducing costs by selecting regions with lower pricing.

### System maintenance and support

To maintain system stability, regular software updates must be scheduled for applying security patches and performance improvements with minimal disruption. An automated monitoring system should be in place, tracking performance metrics, error logs, and system health to detect issues and enable rapid resolution. User support will be provided via a dedicated help desk or ticketing system to promptly handle customer inquiries or technical issues. System documentation, including architecture and API references, should be maintained and regularly updated to support both developers and end-users. Finally, a disaster recovery and incident response plan must be established to ensure fast restoration of services and data integrity during outages, minimizing downtime and preventing data loss.

## Software modelling

### Use Case and Sequential model

TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

### Entity relationship diagram

<img width="460" alt="Screenshot 2024-10-14 at 21 17 57" src="https://github.com/user-attachments/assets/7338c31e-8b29-4f3f-ac09-1f726383539d">


### Data flow diagram

<img width="594" alt="Screenshot 2024-10-14 at 21 42 17" src="https://github.com/user-attachments/assets/625e576d-2859-4ed8-9458-efd1a8fa9049">


## Software Quality Assurance (SQA) requirements

### Test plan

- Functional Testing: The functional testing for the bank account management system is implemented through automated tests to validate key operations. For instance, the test_get_accounts function confirms that a GET request to the /accounts endpoint returns a 200 OK status, ensuring that the system retrieves account data from the PostgreSQL database correctly. Similarly, the test_create_account function tests that valid POST requests to create an account return a 201 Created status, while test_create_account_missing_fields ensures that incomplete account creation requests trigger a 400 Bad Request response. Additional test cases are in place to handle scenarios like 404 errors when accessing non-existent account records, ensuring that the system responds appropriately under different user actions.
Unit Testing: Unit testing verifies the accuracy of individual components, particularly the Account model and the API routes. The test_create_account function checks that when a new account is created, all fields—such as name, currency, and country—are properly initialized. Assertions verify that the account number is generated automatically, the balance starts at zero, and the account status defaults to "Active." These unit tests ensure that the logic within each component functions as expected and helps detect issues early in the development cycle, improving reliability.

- Integration Testing: Integration tests ensure that the Vue.js frontend correctly communicates with the Flask backend APIs. For example, after submitting an account creation form on the frontend, the integration tests check that the backend processes the request, the account data is stored in the PostgreSQL database, and the newly created account is displayed on the frontend. These tests verify that data flow across components is seamless and accurate.

- User Acceptance Testing (UAT): The UAT phase involves real users interacting with the system in an environment that mirrors production. Users will perform tasks such as creating accounts, modifying account details, and making transactions. The purpose of UAT is to ensure that the system meets user expectations and functions smoothly. Any issues encountered, such as unexpected behaviors or unmet functional requirements, will be logged and addressed before the final deployment. This testing phase ensures that the system is aligned with user needs and is ready for release.
