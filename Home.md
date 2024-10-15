# Introduction
### General System Description
The IE Bank App is a bank account management system designed by the IT development department of IE Bank Corp. It operates on three modules, an infrastructure system responsible for managing and deploying cloud resources using bicep and Azure, a backend Python app made with Flask that interfaces a simple REST API with a PostgreSQL database, and a frontend framework for managing accounts built with Vue.js.

### System Context
These three modules will be combined to deploy smoothly into an Azure cloud environment and integrate with the rest of IE Bank Corp infrastructure via GitHub workflows, to uphold standard CI/CD practices, and keep the service available and up to date.

### Assumptions
- Third party supporting infrastructure is and stays available for developers, managers, and users.
- Users and managers have access to basic means of interacting with the service (ie internet access, modern browser).
- Sustained maintenance is performed on the database to ensure integrity of data and platform.
- Developers maintain standard workflow practice when modifying, improving, and building upon this system or related IE Bank Corp systems.

### Constraints
- Compliance with existing infrastructure provided by IE Bank Corp.
- Use of Microsoft Azure: Cloud Computing Services for all hosting and deployments.
- CI/CD via GitHub workflows.
- Predetermined testing strategies.
- Predetermined database structure.

# Software Requirements
### Functional requirements
1. The website must display a home page at the root URL.
2. Home page must display a button to access accounts page.
3. The accounts page must have functionality for the following features:
>i. Display list of accounts, including `name`, `id`, `country`, `balance`, `currency`, `status`, and `creation_date` for each, and a `delete account` button and `edit account` button.<br/>
>ii. `delete account` button must properly remove an account from the system.<br/>
>iii. `edit account` button should allow for changing the `name` and `country` of an account.<br/>
>iv. universal `create account` button that should create a standard account on the system after asking for `name`, `country`, and `currency`
4. Proper unit tests and functional tests to ensure working and safe code.
5. Integration with GitHub workflows for CI/CD.
6. Pushes, commits, pull requests, and other appropriate version control actions should automatically trigger deployments.
7. GitHub branch protection rules and safety features should be implemented for secure development.
8. Azure cloud resources should be handled automatically upon deployment.
9. There should be an infrastructure module to handle deployment and creation of cloud resources.
10. There should be a backend module to manage an API between the website and the database.
11. There should be a separate frontend module for non-developers to interact with the system.



### Non-functional requirements
#### Security
1. Encryption with HTTPS.
2. Account management & verification system to authenticate valid users.
3. Regular analysis vulnerability checks.
4. Rigorous and standardised policies for managing version control access.

#### Availability and reliability
1. The application must be accessible from all regions where the IE Bank Corp holds clients.
2. Minor outages such as network errors must be recovered in under **1 hour**.
3. Major outages such as data loss, server failure, or hosting errors must be recovered in under **5 hours**.

#### Recoverability
1. The database should be back up once per day, and checked weekly for notable errors.
2. Backup servers should be readily available.
3. Deploy multiple instances of the system simultaneously, to ensure constant availability even during crashes.

#### Business Continuity
1. Reserve UAT and PROD environments for pre-deployment stages with minimal errors.
2. Isolate systems to specific world regions, so actions and failures in one area does not effect IE Bank Corp business in another.
3. Isolate the account management system from other IE Bank Corp infrastructure, in order to minimise risk and dependency.

#### Cost management
1. Minimise use of high-throughput cloud infrastructure to maintain low service costs.
2. Utilise as much as possible pre-existing platforms and services in use by IE Bank Corp, so as not to use more resources.
3. Include testing and analysis for software to comply with company budgets.

#### System maintenance and support
1. When in active development, daily checks for integrity of database, infrastructure, and frontend deployments in UAT and PROD environments.
2. When not in active development, weekly checks for all systems.
3. Automatic flagging and reporting for easier error control.

# Software modelling
### Use Case and Sequential model
![UseCaseSequenceDiagram](https://github.com/user-attachments/assets/df4e78a5-d3b1-4a23-ba10-a65b27224f9f)
### Entity relationship diagram
![erd](https://github.com/user-attachments/assets/7cb411b0-b36b-4072-b891-4972b2a38121)

### Data flow diagram
![logical-design-ie-bank](https://github.com/user-attachments/assets/e8e80ce0-95b9-4175-aff5-707349824171)


# Design
### Infrastructure Architecture design
![Infrrastructure](https://github.com/user-attachments/assets/ef9f4ee7-692a-4d80-9645-892b22fe5bca)


### GUI mockups
![Buttons](https://github.com/user-attachments/assets/f2cf0d14-0c46-4ff8-8337-987915669c7a)
![GUIAccounts](https://github.com/user-attachments/assets/e94b64a1-737b-4938-96df-c75f0d264f45)


### Environments design
- Development falls into two environments: local development: `dev` and user accpetance testing: `uat`.
- `dev` is used for anything and everything development related - build, run, test, check, until the software works as expected, meets all feature requirements, and satisfies security guidelines.
- `uat` is then used as a pre-production testing environment to check with managers and directors the overall functionality of the system.
- Finally, when completed, the system can be deployed to the production environment: `prod`, where clients will directly interact with it.

### Release strategy
- Each release properly moves through `dev`, `uat`, and `prod` environments to ensure quality.
- Sufficient documentation accompanies all development changes to the system.
- Business announcement and updates should be made available for user-comprehension and larger analysis.
- Standardise release process, version naming, documentation structure, and announcements to ensure smooth development and use.

# Software Quality Assurance (SQA)
###  Test plan
- Unit tests: write for individual components - creating accounts, deleting accounts, modifying accounts, edge cases, frontend-end interaction, database updates, etc.
- Functional test: write for general functionality - check API routs work, configurations, response times, access control, user-roles, etc.