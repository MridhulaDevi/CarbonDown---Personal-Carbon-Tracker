<div align="center">

# 🌱 CarbonDown

### AI-Powered Personal & Organizational Carbon Tracking Platform

**Measure Your Impact. Empower Change. Build a Sustainable Future.**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_AI-F55036?style=for-the-badge)
![PWA](https://img.shields.io/badge/PWA-Enabled-5A0FC8?style=for-the-badge)
![Google](https://img.shields.io/badge/Google_Authentication-4285F4?style=for-the-badge&logo=google&logoColor=white)

![GitHub last commit](https://img.shields.io/github/last-commit/MridhulaDevi/CarbonDown---Personal-Carbon-Tracker)
![GitHub repo size](https://img.shields.io/github/repo-size/MridhulaDevi/CarbonDown---Personal-Carbon-Tracker)
![GitHub stars](https://img.shields.io/github/stars/MridhulaDevi/CarbonDown---Personal-Carbon-Tracker)

Developed as part of the **Infosys Springboard Virtual Internship Program**

[Overview](#-project-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Technology Stack](#-technology-stack) •
[Installation](#-getting-started) •
[Developer](#-developer)

</div>

---

## 📖 Project Overview

**CarbonDown** is an AI-powered, full-stack sustainability analytics and carbon emission monitoring platform designed to empower individuals and organizations to measure, understand, and reduce their environmental impact.

The application transforms everyday activities into measurable carbon dioxide equivalent (CO₂e) values, providing users with interactive analytics, personalized sustainability recommendations, measurable reduction goals, peer benchmarking, and achievement-based engagement.

Beyond conventional carbon footprint calculators, CarbonDown integrates organizational sustainability management, contextual artificial intelligence, employee administration, role-based authorization, automated communication, and administrative governance within a unified digital platform.

Built using **Java, Spring Boot, React.js, PostgreSQL, and Groq AI**, CarbonDown demonstrates the practical application of modern software engineering principles to real-world environmental challenges.

---

## 🎯 Problem Statement

Despite increasing awareness of climate change, individuals and organizations often lack accessible, continuous, and actionable methods to quantify their environmental impact.

Conventional carbon footprint calculators primarily provide isolated emission estimates without addressing long-term monitoring, behavioral improvement, organizational accountability, or personalized sustainability guidance.

CarbonDown bridges this gap by combining:

- Continuous carbon footprint monitoring.
- Explainable emission calculation methodologies.
- Data-driven sustainability analytics.
- Personalized artificial intelligence assistance.
- Goal-oriented behavioral improvement.
- Organizational sustainability management.
- Centralized administrative governance.

The platform aims to transform sustainability from an abstract environmental commitment into a measurable and actionable process.

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🌍 Carbon Footprint Tracking | Calculate and monitor emissions across transportation, electricity, food, and shopping activities. |
| 📊 Interactive Analytics | Visualize emission trends, category distributions, activity frequency, and historical performance. |
| 🤖 AI Recommendations | Generate personalized sustainability recommendations based on recorded emission patterns. |
| 💬 Ask Cardo | Context-aware AI chatbot providing role-specific application assistance. |
| 🎯 Sustainability Goals | Create time-bound carbon reduction goals and monitor progress. |
| 🏆 Leaderboards | Compare sustainability performance through emission-based rankings. |
| 📈 Peer Benchmarking | Evaluate individual performance against relevant community benchmarks. |
| 🏅 Gamification | Encourage sustainable behavior through badges and achievement recognition. |
| 🏢 Organization Management | Manage employees and monitor consolidated organizational emissions. |
| 🛡️ Administrative Governance | Manage users, organizations, emission factors, activities, and badges. |
| 🎫 Support Ticket System | Submit, track, and resolve support requests with screenshot attachments. |
| 🔔 In-App Notifications | Receive relevant application alerts and sustainability updates. |
| 📧 Automated Emails | Deliver event-driven HTML email notifications. |
| 🔐 Secure Authentication | JWT authentication, Google sign-in, and role-based authorization. |
| 🔑 Password Recovery | OTP-based password recovery and employee password management. |
| 🌐 Multilingual Accessibility | Dynamic translation supporting multiple languages. |
| 📱 Progressive Web App | Installable application with responsive desktop and mobile interfaces. |

---

## 👥 Role-Based Access Control

CarbonDown implements a four-role application architecture with dedicated functionality and access boundaries.

### 1. Individual User

- Personal sustainability dashboard.
- Daily carbon-emitting activity management.
- Interactive emission analytics.
- Personalized AI recommendations.
- Sustainability goal creation and progress tracking.
- Community leaderboards and peer benchmarking.
- Achievement badges and milestone recognition.
- Support ticket submission and tracking.
- Context-aware assistance through Ask Cardo.
- In-app notifications and email communication.

### 2. Employee

- Organization-linked individual account.
- Personal carbon footprint monitoring.
- Organization-specific sustainability analytics.
- Individual sustainability goals and achievements.
- Organization-specific leaderboards.
- Personalized AI recommendations.
- Support ticket management.
- Contextual AI assistance.
- First-login password modification.

### 3. Organization Head

- Organization registration with legal document submission.
- Administrator-controlled organization verification.
- Employee onboarding and account management.
- Email-based temporary employee credentials.
- Consolidated organizational carbon footprint monitoring.
- Category-wise emission distribution.
- Month-over-month sustainability trends.
- Employee-level emission comparisons.
- CSR-oriented sustainability insights.
- Organization-specific AI assistance.
- Employee activity and support notifications.

### 4. Administrator

- Centralized administrative dashboard.
- Platform-wide user management.
- Organization registration review and approval.
- Legal document verification.
- Organization acceptance and rejection workflows.
- Carbon activity management.
- Configurable emission factor management.
- Badge creation and achievement management.
- Support ticket administration.
- Organization-specific emission analytics.
- Platform-wide sustainability monitoring.

---

## 🧠 Artificial Intelligence Integration

CarbonDown integrates Large Language Model capabilities through the **Groq API**, enabling personalized sustainability intelligence and contextual conversational assistance.

### AI-Powered Sustainability Recommendations

The recommendation engine analyzes historical carbon emission records to identify high-impact activities and generate actionable sustainability strategies.

#### Recommendation Pipeline

```mermaid
flowchart LR
    A[Activity Records] --> B[Emission Aggregation]
    B --> C[High-Impact Category Identification]
    C --> D[Contextual Prompt Generation]
    D --> E[Groq LLM API]
    E --> F[Personalized Recommendations]
    F --> G[User Dashboard]
```

The recommendation system is designed to:

- Analyze recent activity records.
- Identify major contributors to carbon emissions.
- Prioritize relevant high-impact categories.
- Generate practical reduction strategies.
- Provide recommendations grounded in recorded user activities.

Unlike static recommendation systems, CarbonDown uses contextual activity data to deliver personalized sustainability guidance.

### 💬 Ask Cardo — Context-Aware AI Assistant

**Ask Cardo** is an integrated conversational AI assistant designed to answer questions using relevant application context.

The assistant supports all four application roles and provides concise responses based on role-specific information.

| Example Query | Applicable Role |
| :--- | :--- |
| What is my total carbon footprint? | Individual / Employee |
| Which activity contributes most to my emissions? | Individual / Employee |
| How many sustainability goals have I completed? | Individual / Employee |
| What is the status of my support ticket? | Individual / Employee / Organization Head |
| How many employees are registered in my organization? | Organization Head |
| What is my organization's total carbon footprint? | Organization Head |
| How many organizations are registered? | Administrator |
| How many support tickets are pending? | Administrator |

#### Conversational Architecture

```mermaid
flowchart TD
    A[User Query] --> B[Authenticated Request]
    B --> C[Role Identification]
    C --> D[Relevant Application Context]
    D --> E[Contextual Prompt Construction]
    E --> F[Groq LLM API]
    F --> G[Concise AI Response]
    G --> H[Ask Cardo Interface]
```

Ask Cardo is designed as an application-aware assistant rather than a generic standalone chatbot.

---

## 🌍 Carbon Emission Calculation Engine

CarbonDown uses a configurable, rule-based emission calculation engine to convert everyday activities into standardized carbon dioxide equivalent values.

### Calculation Formula

```text
Carbon Emission (kg CO₂e) = Activity Quantity × Emission Factor
```

Where:

- **Activity Quantity:** The measurable amount of an activity performed.
- **Emission Factor:** Estimated greenhouse gas emissions per unit of activity.
- **CO₂e:** Carbon dioxide equivalent, expressed in kilograms.

### Supported Activity Categories

| Category | Supported Activities | Measurement Unit |
| :--- | :--- | :--- |
| Transportation | Car, flight, public transportation | Kilometers |
| Electricity | Electricity consumption | kWh |
| Food | Vegetarian, non-vegetarian, vegan meals | Servings |
| Shopping | Clothing, electronics, groceries | Items |

### Calculation Workflow

```mermaid
flowchart TD
    A[Select Activity Category] --> B[Select Activity Type]
    B --> C[Enter Activity Quantity]
    C --> D[Retrieve Emission Factor]
    D --> E[Calculate Carbon Emission]
    E --> F[Store Activity Record]
    F --> G[Update Analytics]
    F --> H[Evaluate Sustainability Goals]
    F --> I[Update Benchmarking]
```

Administrators can manage emission factors, allowing the calculation engine to remain configurable and adaptable.

The deterministic calculation engine is independent of the AI recommendation system, ensuring that numerical emission estimates are generated through explicit calculation rules rather than language model predictions.

---

## 📊 Sustainability Analytics

CarbonDown provides interactive visual analytics that transform raw activity records into meaningful sustainability insights.

### Analytics Capabilities

| Analytics Component | Purpose |
| :--- | :--- |
| Total Carbon Footprint | Monitor cumulative carbon emissions. |
| Emission Trend Chart | Identify changes in emissions over time. |
| Category Distribution | Understand the contribution of each emission category. |
| Activity Frequency Chart | Analyze activity logging patterns. |
| Activity Calendar Heatmap | Visualize daily activity engagement. |
| Average Daily Emissions | Evaluate emission intensity across active days. |
| Highest Emission Source | Identify major contributors to carbon footprint. |
| Peer Benchmarking | Compare sustainability performance. |
| Employee Comparison | Evaluate employee-level sustainability performance. |
| Organizational Trends | Monitor consolidated organizational emissions. |

### Filtering Capabilities

- Date-wise filtering.
- Month-wise filtering.
- All-time analysis.
- Category-specific filtering.
- User-specific administrative filtering.
- Organization-specific analysis.

The visualization layer is implemented using **Recharts**, providing interactive and accessible representations of sustainability data.

---

## 🎯 Sustainability Goal Management

CarbonDown enables users to define measurable carbon reduction objectives within specified time periods.

### Goal Management Features

- Custom sustainability goal creation.
- Carbon reduction target definition.
- Start date and end date configuration.
- Progress evaluation using recorded activities.
- Active and completed goal tracking.
- Goal expiration handling.
- Automated goal creation emails.
- Goal completion notifications and recognition.

The goal management system encourages users to translate sustainability intentions into measurable environmental actions.

---

## 🏆 Leaderboards, Benchmarking & Gamification

CarbonDown incorporates engagement mechanisms that encourage consistent sustainability participation.

### Leaderboards

- Emission-based user rankings.
- Category-specific performance comparisons.
- Lower-emission-first ranking methodology.
- Separate community and organization-specific comparison contexts.

### Peer Benchmarking

- Comparative carbon emission analysis.
- Relative sustainability performance evaluation.
- Community-based performance insights.

### Achievement Badges

- Sustainability milestone recognition.
- Achievement-based engagement.
- Administrator-managed badge definitions.
- Automated badge recognition notifications.

These features promote environmental awareness and sustained participation through measurable progress and recognition.

---

## 🏢 Organizational Sustainability Management

CarbonDown extends individual carbon tracking into a centralized organizational sustainability management platform.

### Organization Registration Workflow

```mermaid
flowchart TD
    A[Organization Registration] --> B[Legal Document Submission]
    B --> C[Pending Verification]
    C --> D[Administrator Review]
    D --> E{Approval Decision}
    E -->|Approved| F[Organization Account Activated]
    E -->|Rejected| G[Rejection Notification]
    F --> H[Approval Email]
    H --> I[Organization Dashboard]
    I --> J[Employee Onboarding]
    J --> K[Temporary Credential Email]
    K --> L[Employee First Login]
    L --> M[Password Modification]
    M --> N[Employee Dashboard]
```

### Organizational Capabilities

- Document-based organization verification.
- Centralized employee administration.
- Email-based employee onboarding.
- Organization-specific account access.
- Consolidated employee carbon footprint analysis.
- Employee-level sustainability comparisons.
- Category-wise organizational emission analysis.
- Monthly sustainability performance trends.
- Organization-specific engagement features.
- CSR-oriented sustainability insights.

The organizational module establishes a foundation for data-driven corporate sustainability initiatives.

---

## 🎫 Support Ticket Management

CarbonDown incorporates a centralized support management system for application users, employees, and organization heads.

### User-Side Features

- Support ticket creation.
- Issue title and detailed description.
- Severity classification.
- Screenshot and file attachments.
- Ticket history.
- Resolution status tracking.
- Automated submission confirmation.
- Resolution notifications.

### Administrator-Side Features

- Centralized support ticket management.
- Ticket review and prioritization.
- Resolution status updates.
- User communication through automated notifications.

```mermaid
flowchart LR
    A[Ticket Submission] --> B[Administrator Review]
    B --> C[In Progress]
    C --> D[Resolved]
    D --> E[Resolution Email]
    D --> F[In-App Notification]
```

---

## 🔔 Notification & Communication System

CarbonDown integrates in-app notifications and automated HTML-based email communication.

| Application Event | Communication |
| :--- | :--- |
| Account Registration | Welcome Email |
| Password Recovery | OTP Verification Email |
| Goal Creation | Goal Confirmation Email |
| Goal Completion | Achievement Email and Notification |
| Badge Achievement | Recognition Email and Notification |
| Employee Onboarding | Temporary Credential Email |
| Organization Approval | Acceptance Email |
| Organization Rejection | Rejection Email |
| Support Ticket Submission | Confirmation Email |
| Support Ticket Resolution | Resolution Email and Notification |
| Leaderboard Updates | In-App Notification |
| AI Recommendations | In-App Notification |
| Employee Activity Updates | Organization Head Notification |

The communication system enhances application engagement and keeps relevant stakeholders informed about important events.

---

## 🔐 Authentication & Security

CarbonDown incorporates multiple authentication and authorization mechanisms to support protected application access.

### Security Features

- JWT-based authentication.
- Spring Security integration.
- Role-based access control.
- Protected REST API endpoints.
- Google OAuth authentication.
- Password encoding.
- OTP-based password recovery.
- Temporary employee credentials.
- First-login password modification.
- Organization approval-based authentication.
- Organization-specific data access boundaries.

### Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as React Frontend
    participant B as Spring Boot Backend
    participant D as PostgreSQL

    U->>F: Submit Login Credentials
    F->>B: Authentication Request
    B->>D: Retrieve Account Information
    D-->>B: Account Details
    B->>B: Validate Credentials and Role
    B-->>F: JWT Token
    F->>B: Authorized API Request
    B->>B: Validate JWT and Permissions
    B-->>F: Role-Specific Response
    F-->>U: Authorized Dashboard
```

---

## 🏗 System Architecture

CarbonDown follows a layered full-stack architecture that separates presentation, authentication, business logic, data persistence, and external service integrations.

```mermaid
flowchart TD

    subgraph USERS["Application Users"]
        U1[Individual User]
        U2[Employee]
        U3[Organization Head]
        U4[Administrator]
    end

    subgraph FRONTEND["Presentation Layer"]
        UI[React.js + Vite]
        CH[Recharts Analytics]
        PW[Progressive Web App]
        CB[Ask Cardo Interface]
    end

    subgraph BACKEND["Spring Boot Backend"]
        SEC[Spring Security + JWT]
        REST[REST Controllers]
        SVC[Business Service Layer]
        EM[Emission Calculation Engine]
        AN[Analytics and Goal Services]
        ORG[Organization Management]
        SUP[Support and Notification Services]
        AI[AI Integration Services]
        JPA[Spring Data JPA / Hibernate]
    end

    subgraph DATABASE["Persistence Layer"]
        DB[(PostgreSQL)]
    end

    subgraph EXTERNAL["External Integrations"]
        GROQ[Groq LLM API]
        GOOGLE[Google Authentication]
        SMTP[SMTP Email Service]
        TRANS[Google Translation]
    end

    U1 --> UI
    U2 --> UI
    U3 --> UI
    U4 --> UI

    UI --> CH
    UI --> PW
    UI --> CB
    UI --> SEC

    SEC --> REST
    REST --> SVC

    SVC --> EM
    SVC --> AN
    SVC --> ORG
    SVC --> SUP
    SVC --> AI

    EM --> JPA
    AN --> JPA
    ORG --> JPA
    SUP --> JPA
    AI --> JPA

    JPA --> DB

    AI --> GROQ
    SUP --> SMTP
    UI --> GOOGLE
    UI --> TRANS
```

### Architectural Principles

- Separation of concerns.
- Layered backend architecture.
- RESTful client-server communication.
- Centralized business logic.
- Modular service integration.
- Relational data persistence.
- Role-based authorization.
- Configurable emission calculation rules.
- Component-based frontend development.

---

## 🛠 Technology Stack

### Frontend

| Technology | Purpose |
| :--- | :--- |
| React.js | Component-based user interface development |
| Vite | Frontend development and build tooling |
| JavaScript | Client-side application logic |
| HTML5 | Application structure |
| CSS3 | Responsive styling and animations |
| Recharts | Interactive data visualization |
| Lucide React | User interface icons |
| Vite PWA Plugin | Progressive Web App functionality |

### Backend

| Technology | Purpose |
| :--- | :--- |
| Java | Core backend programming language |
| Spring Boot | Application development framework |
| Spring MVC | REST API development |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Database access and persistence |
| Hibernate | Object-relational mapping |
| JWT | Token-based authentication |
| Spring Mail | Automated email communication |
| Maven | Dependency management and build automation |

### Database

| Technology | Purpose |
| :--- | :--- |
| PostgreSQL | Relational database management |
| DBeaver | Database administration and inspection |

### Artificial Intelligence & External Services

| Technology | Purpose |
| :--- | :--- |
| Groq API | Large Language Model inference |
| Contextual Prompt Engineering | Personalized AI responses |
| Google Identity Services | Google authentication |
| Google Translate | Multilingual accessibility |
| SMTP | Transactional email delivery |
| Ngrok | Remote application testing |

### Development Tools

![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=flat-square&logo=dbeaver&logoColor=white)

---

## 🗄 Database Design

CarbonDown utilizes PostgreSQL to manage structured application data and relationships across its functional modules.

### Core Data Domains

| Data Domain | Responsibility |
| :--- | :--- |
| Users | Account information, credentials, and application roles |
| Organizations | Organization details and verification information |
| Employees | Organization-linked user relationships |
| Activity Records | Logged activities and calculated emissions |
| Emission Factors | Configurable activity-specific calculation factors |
| Sustainability Goals | Reduction targets and tracking periods |
| Badges | Achievement definitions |
| User Achievements | Awarded sustainability milestones |
| Support Tickets | Support requests and resolution information |
| Notifications | Application alerts and event information |

The persistence layer uses Spring Data JPA and Hibernate to facilitate database operations and relational data management.

---

## 📂 Project Structure

The following represents the major application modules and architectural organization.

```text
CarbonDown---Personal-Carbon-Tracker/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── Application Packages/
│       │       ├── controller/
│       │       ├── service/
│       │       ├── repository/
│       │       ├── entity/
│       │       ├── dto/
│       │       ├── security/
│       │       └── config/
│       │
│       └── resources/
│           └── application.properties
│
├── carbon-frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── Sidebar.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Analytics.jsx
│   │   ├── Activities.jsx
│   │   ├── Goals.jsx
│   │   ├── Recommendations.jsx
│   │   ├── Leaderboard.jsx
│   │   ├── Badges.jsx
│   │   └── Additional Application Modules
│   │
│   ├── package.json
│   └── vite.config.js
│
├── pom.xml
├── .gitignore
└── README.md
```

---

## 📱 Progressive Web Application

CarbonDown supports Progressive Web App functionality to deliver an accessible, application-like experience across supported devices.

### PWA Capabilities

- Installable application interface.
- Responsive desktop and mobile layouts.
- Web application manifest.
- Service worker integration.
- Application icons and theme configuration.
- Multilingual user interface.

The platform is designed to provide a consistent experience across desktop browsers and mobile devices.

---

## 🌐 Multilingual Accessibility

CarbonDown incorporates dynamic language translation to improve accessibility for users from diverse linguistic backgrounds.

The multilingual interface enables users to interact with application content in their preferred language without requiring individually maintained translation files for every supported language.

This feature supports broader participation in digital sustainability initiatives.

---

## ⚙ Getting Started

### Prerequisites

Ensure the following tools are installed on your system:

- Java Development Kit compatible with the Maven configuration.
- Apache Maven.
- Node.js and npm.
- PostgreSQL.
- Git.
- Visual Studio Code or another compatible IDE.

External service credentials are required for AI integration, Google authentication, and automated email functionality.

### Step 1: Clone the Repository

```bash
git clone https://github.com/MridhulaDevi/CarbonDown---Personal-Carbon-Tracker.git

cd CarbonDown---Personal-Carbon-Tracker
```

### Step 2: Configure PostgreSQL

Create a PostgreSQL database for the application.

Update the database connection settings in:

```text
src/main/resources/application.properties
```

Example configuration:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/your_database
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Use the database name and credentials configured in your local environment.

### Step 3: Configure External Services

Configure the required credentials for:

| Configuration | Purpose |
| :--- | :--- |
| PostgreSQL Credentials | Database connectivity |
| JWT Secret | Authentication token signing |
| Groq API Key | AI recommendations and Ask Cardo |
| Google Client ID | Google authentication |
| SMTP Credentials | Automated email delivery |

For Google authentication, configure the authorized JavaScript origin:

```text
http://localhost:5173
```

**Security Note:** Store sensitive credentials in environment variables or secure local configuration. Never commit API keys, database passwords, JWT secrets, or SMTP credentials to version control.

### Step 4: Start the Backend

From the repository root directory:

```bash
mvn spring-boot:run
```

Default backend address:

```text
http://localhost:8080
```

### Step 5: Start the Frontend

Open a separate terminal:

```bash
cd carbon-frontend

npm install

npm run dev
```

Default frontend address:

```text
http://localhost:5173
```

### Step 6: Access the Application

Open the frontend URL in your browser:

```text
http://localhost:5173
```

Register an account or authenticate using the available sign-in options.

---

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[Application Entry] --> B[Authentication]
    B --> C[Role-Based Dashboard]
    C --> D[Activity Logging]
    D --> E[Emission Calculation]
    E --> F[Database Persistence]
    F --> G[Sustainability Analytics]

    G --> H[AI Recommendations]
    G --> I[Goal Evaluation]
    G --> J[Peer Benchmarking]
    G --> K[Leaderboard Rankings]

    I --> L[Achievement Recognition]
    L --> M[Notifications and Emails]

    H --> N[Informed Sustainability Decisions]
    J --> N
    K --> N
    M --> N

    C --> O[Ask Cardo AI Assistant]
    O --> N
```

---

## 🌱 Sustainable Development Goal Alignment

CarbonDown aligns with the objectives of the United Nations Sustainable Development Goals by promoting environmental awareness, responsible consumption, and measurable climate action.

| Sustainable Development Goal | Project Alignment |
| :--- | :--- |
| SDG 7 — Affordable and Clean Energy | Encourages awareness of electricity consumption. |
| SDG 9 — Industry, Innovation and Infrastructure | Applies modern software and AI technologies to sustainability challenges. |
| SDG 11 — Sustainable Cities and Communities | Promotes environmentally conscious transportation decisions. |
| SDG 12 — Responsible Consumption and Production | Encourages responsible purchasing and consumption behavior. |
| SDG 13 — Climate Action | Supports carbon monitoring and emission reduction initiatives. |

---

## 💡 Technical Highlights

CarbonDown demonstrates the integration of multiple software engineering disciplines within a single application.

### Software Engineering

- Full-stack application development.
- Layered backend architecture.
- RESTful API development and integration.
- Component-based frontend engineering.
- Business workflow implementation.
- Modular service design.
- Git-based version control.

### Artificial Intelligence

- Large Language Model API integration.
- Contextual prompt engineering.
- Personalized recommendation generation.
- Role-aware conversational assistance.
- Application data-driven AI responses.

### Database Engineering

- Relational database management.
- Object-relational mapping.
- Entity relationship management.
- Data aggregation and persistence.
- Organization-specific data relationships.

### Security

- JWT-based authentication.
- Role-based authorization.
- Google authentication integration.
- Password recovery workflows.
- Protected API communication.
- Organization-specific access boundaries.

### Application Engineering

- Interactive data visualization.
- Automated transactional communication.
- Event-driven application notifications.
- Administrative approval workflows.
- Responsive user interface development.
- Progressive Web App integration.
- Multilingual accessibility.

---

## 🚀 Future Enhancements

The following enhancements represent potential directions for continued development:

- Machine learning-based carbon emission forecasting.
- Predictive sustainability goal analysis.
- Region-specific emission factor datasets.
- Automated activity ingestion through external APIs.
- Advanced corporate sustainability report generation.
- ESG reporting extensions.
- Scope 1, Scope 2, and Scope 3 emission accounting.
- Carbon reduction scenario simulation.
- Docker-based containerization.
- Cloud-native application deployment.
- CI/CD pipeline integration.
- Redis-based caching and performance optimization.
- Expanded unit and integration testing.
- Application monitoring and observability.
- Advanced organizational sustainability benchmarking.

---

## 📚 Learning Outcomes

The development of CarbonDown provided practical exposure to:

- Designing and implementing an end-to-end full-stack application.
- Translating real-world requirements into functional software modules.
- Integrating artificial intelligence into existing business workflows.
- Managing multiple user roles within a unified application.
- Designing relational database structures.
- Implementing authentication and authorization mechanisms.
- Developing interactive and data-driven user interfaces.
- Integrating third-party services and APIs.
- Debugging frontend, backend, and database interactions.
- Managing application dependencies and version control.
- Building software with environmental and social relevance.

---

## 🎓 Project Acknowledgement

CarbonDown was developed as part of the **Infosys Springboard Virtual Internship Program** under the project theme:

> Development of a Web-Based Sustainability Analytics and Carbon Emission Monitoring Platform

The project explores how modern software engineering, artificial intelligence, and data analytics can contribute to environmental sustainability and informed decision-making.

---

## 👩‍💻 Developer

<div align="center">

### Mridhula Devi M

**Engineering Student | Full-Stack Developer | AI Integration Enthusiast**

Passionate about developing practical, scalable, and meaningful software solutions that combine modern technologies with real-world problem-solving.

[![GitHub](https://img.shields.io/badge/GitHub-MridhulaDevi-181717?style=for-the-badge&logo=github)](https://github.com/MridhulaDevi)

[![Project Repository](https://img.shields.io/badge/Repository-CarbonDown-2E7D32?style=for-the-badge&logo=github)](https://github.com/MridhulaDevi/CarbonDown---Personal-Carbon-Tracker)

</div>

---

## 📄 Disclaimer

CarbonDown provides estimated carbon emission values intended for sustainability awareness, educational purposes, and decision support.

Actual emissions may vary depending on geographical conditions, emission factor sources, activity characteristics, and calculation methodologies.

The platform is not intended to replace independently verified carbon accounting, regulatory compliance reporting, or certified corporate sustainability assessments.

AI-generated recommendations are intended as informational guidance and should be evaluated according to individual and organizational circumstances.

---

<div align="center">

## 🌱 CarbonDown

### Small Actions. Measurable Impact. Sustainable Future.

**Built with Java, Spring Boot, React, PostgreSQL, Artificial Intelligence, and a commitment to sustainability.**

⭐ If you find this project valuable, consider starring the repository.

---

Developed by **Mridhula Devi M**

</div>
