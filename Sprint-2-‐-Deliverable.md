# Sprint 2 - Deliverable

## Table of Contents

1. [Business Questions](#1-business-questions)
2. [Analytics Pipeline](#2-analytics-pipeline)
3. [Architectural Design](#3-architectural-design)
4. [Implemented Features](#4-implemented-features)
5. [Implemented Views](#5-implemented-views)
6. [Ethics Video](#6-ethics-video)
7. [Repository Evidence and Collaboration](#7-repository-evidence-and-collaboration)

### Team Responsibilities Overview

<!-- Owner: Joel Niño -->

| Member | BQ | Architectural pattern (contribution) | Design pattern (responsible) | View(s) |
|---|---|---|---|---|
| Miguel Cabrera | | | | |
| Joel Niño | | | | |
| Daniela Martínez | | | | |
| Sofía Arias | | | | |
| Sofía Morato | | | | |

**Repositories**

- Backend: [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend)
- Frontend (Flutter / Dart): [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart)
- Frontend (Kotlin): <!-- Sofía Arias / Daniela Martínez: add the Kotlin repository link -->
- Kanban board: <!-- Sofía Arias: add the Kanban board link -->

---

### Diagram Source Files

These are our editable .drawio files. Each diagram is shown in its section below, with the source page and PNG filename beside it. We kept the original page names so they are easy to find in draw.io.

| Owner | Editable diagram file |
|---|---|
| Group | [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) |
| Miguel Cabrera | [diagramas-miguel-cabrera.drawio](https://github.com/user-attachments/files/32985302/diagramas-miguel-cabrera.drawio) |
| Joel Niño | [diagramas-joel.drawio](https://github.com/user-attachments/files/32985423/diagramas-joel.drawio) |
| Sofía Morato | [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) |
| Sofía Arias | [diagramas-sofia-arias.drawio](https://github.com/user-attachments/files/32985595/diagramas-sofia-arias.drawio) |
| Daniela Martínez | [diagramas-daniela.drawio](https://github.com/user-attachments/files/32985646/diagramas-daniela.drawio) |

---

## 1. Business Questions

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Rationale |
|---|---|---|---|---|
| 3 | | | Group | <!-- Owner: Miguel Cabrera --> |
| 5 | | | Miguel Cabrera | |
| 7 | | | Sofía Arias | |
| 11 | | | Joel Niño | |
| 12 | Which careers and semesters have the highest rate of unmatched free time on campus? | Type 4 | Sofía Morato | University Wellbeing can use the results to see which careers and semesters have more unmatched free time and decide where to focus its programs. We show group results rather than individual students. |
| 13 | | | Daniela Martínez | |

### 1.1 Changes after feedback

| Sprint 1 # | Sprint 1 wording | Sprint 2 wording | What changed and why |
|---|---|---|---|
| 3 (group, Type 2) | | | <!-- Owner: Miguel Cabrera --> |
| 5 | | | |
| 7 | | | |
| 11 | | | |
| 12 | Which faculties and semesters concentrate the highest amount of unmatched free time on campus? | Which careers and semesters have the highest rate of unmatched free time on campus? | We use a rate to compare groups of different sizes. We also changed faculty to career because our app stores the academic program. |
| 13 | | | |

---

## 2. Analytics Pipeline

### 2.1 Pipeline Diagram

#### 2.1.1 General pipeline

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 1. Pipeline general · **PNG filename:** pipeline-general.png

![General analytics pipeline](https://github.com/user-attachments/assets/c84917af-39b1-446e-96d2-1d0448634d1a)

**Rationale:** We organized the pipeline into five stages: data sources, ingestion, storage, processing, and presentation. The data comes from what students enter in the app, GPS updates, app events, and Google Calendar. Our REST endpoints receive it, and we store it in PostgreSQL with PostGIS. Repository queries do the calculations that involve many records, while AnalyticsService handles the rules for each question. We then return the answers through the analytics endpoints and show them in our analytics dashboard.

We use both scheduled and on-demand work. Jobs generate the weekly gaps and update meetings that have ended. The BQs are calculated when they are requested. We kept everything in one database because, at our current scale, a separate data warehouse would add complexity without giving us much benefit.

#### 2.1.2 Pipeline per Business Question

**BQ 5 – Miguel Cabrera**

**Rationale:**

**BQ 7 – Sofía Arias**

**Rationale:**

**BQ 11 – Joel Niño**

**Rationale:**

**BQ 12 – Sofía Morato**

**Diagram file:** [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) · **Page:** 1. Pipeline BQ12 · **PNG filename:** pipeline-bq12.png

![BQ 12 pipeline](https://github.com/user-attachments/assets/a895ea07-d51b-4382-ae75-7bfcd234caf1)

**Rationale:** We join gaps, users, and match results in SQL, then group the minutes by career and semester. We keep this calculation in the database so we do not have to load all the records into Java. Covered minutes are capped at the length of each gap. AnalyticsService checks the dates, calculates the unmatched-time rate, orders the results, and limits the response. Since this is a Type 4 question, the answer shows groups of students rather than individual records.

**BQ 13 – Daniela Martínez**

**Rationale:**

**Type 2 feature – Open Table creation abandonment (BQ 3, group)**

<!-- Owner: Miguel Cabrera -->

**Rationale:**

### 2.2 Pipeline Stages

| Stage | Technology / component | Description |
|---|---|---|
| Data collection (app events) | Mobile inputs: GPS sensor, user input (profile, schedule, matches, open tables), in-app events (wizard abandonment); Google Calendar (external) | We collect GPS updates during gaps, profile and schedule details, match and Open Table activity, and wizard cancellations. Students can also import their schedule from Google Calendar. |
| Ingestion (backend endpoints) | Spring Boot REST controllers (JWT-protected) + scheduled jobs (WeeklyGapJob, completeExpiredMatches, closeExpiredTables) | Our REST controllers check incoming requests and save the data. JWT protects the restricted endpoints. Jobs generate weekly gaps and update matches and tables that have ended. |
| Storage | PostgreSQL 16 + PostGIS 3.5 (Docker container) | We keep the app's records in one relational database. PostGIS lets us store building geometry and work with campus locations. |
| Processing / aggregation | Native SQL / JPQL / Spring Data queries in repositories (projections) + AnalyticsService + AnalyticsFacade | We do the larger calculations in repository queries and return only the fields we need. AnalyticsService handles dates, rates, ordering, and limits; AnalyticsFacade combines the dashboard answers. |
| Visualization / consumption | GET /analytics/\* (one endpoint per BQ), GET /analytics/dashboard; web analytics dashboard (dashboard.html served by the backend, Chart.js) | We return each answer through its own analytics endpoint and offer a dashboard response with all the answers. Our web dashboard groups the BQs by type and draws a chart for each one. It lets us filter by period (last 7, 30, or 90 days, or all time) and by Top N, and it refreshes every 60 seconds. |

### 2.3 BQ-to-Pipeline Mapping

| BQ | Data collected | Where it is stored | How it is computed | Where the answer is shown |
|---|---|---|---|---|
| BQ 5 – Miguel Cabrera | | | | |
| BQ 7 – Sofía Arias | | | | |
| BQ 11 – Joel Niño | | | | |
| BQ 12 – Sofía Morato | Career and semester (sign-up), class schedule, match outcomes | users, class\_blocks → gaps, matches | GapRepository.findFreeTimeByCareerAndSemester (native SQL) + AnalyticsService.getUnmatchedFreeTimeByCareerAndSemester | GET /analytics/free-time/unmatched-by-career-semester; analytics dashboard (Type 4 section) |
| BQ 13 – Daniela Martínez | | | | |
| Type 2 feature: Open Table creation abandonment | | | | <!-- Owner: Miguel Cabrera --> |

### 2.4 Rationale

We kept the pipeline simple for the amount of data we expect from a campus. The app's existing records also give us the data for analytics, so we use the same database for both. SQL handles the joins and group calculations close to the data, while the services handle the rules for each question.

We calculate the BQs when they are requested so we do not have to maintain separate answer tables that could become outdated. Scheduled jobs handle tasks such as preparing weekly gaps and updating meetings that have ended. The web dashboard reads all the answers with a single call to GET /analytics/dashboard, so the whole team can check the results in one place.

---

## 3. Architectural Design

### 3.1 Architecture: Overall Structure and Components

<!-- Owner: Joel Niño -->

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 2. Deployment (UML) · **PNG filename:** deployment.png

![Deployment diagram](https://github.com/user-attachments/assets/718b4ca6-1365-4e35-932b-acafce7e90a4)

| Component | Technology | Responsibility |
|---|---|---|
| Mobile app (frontend) – Flutter | | |
| Mobile app (frontend) – Kotlin | | <!-- Daniela Martínez --> |
| Backend API | | |
| Database | | |
| External services | | |
| Analytics | | |

**Rationale:**

### 3.2 Architecture Design: Component Interaction

#### 3.2.1 Authentication flow (register / login / token refresh)

<!-- Owner: Joel Niño -->

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 4. Authentication flow (UML sequence) · **PNG filename:** flow-auth.png

![Authentication flow](https://github.com/user-attachments/assets/99b6d43c-7ead-4dd8-9fdc-512c371c311d)

**Rationale:**

#### 3.2.2 Location flow (GPS → backend → building detection)

<!-- Owner: Miguel Cabrera -->

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 5. Location flow (UML sequence) · **PNG filename:** flow-location.png

![Location flow](https://github.com/user-attachments/assets/fe916d60-a46a-4668-81b3-efc940cd07cb)

**Rationale:**

#### 3.2.3 Open Table creation and abandonment reporting

<!-- Owner: Miguel Cabrera -->

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 6. Open Table abandonment flow (UML sequence) · **PNG filename:** flow-abandonment.png

![Open Table abandonment flow](https://github.com/user-attachments/assets/15211580-2464-49c3-a307-6691c9b32880)

**Rationale:**

### 3.3 Design Patterns and Tactics

#### 3.3.1 Architectural patterns

**Layered – Sofía Morato and Daniela Martínez**

**Diagram file:** [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) · **Page:** 2. Layered (UML packages) · **PNG filename:** layered-morato.png

![Layered – Sofía Morato](https://github.com/user-attachments/assets/aa9ec2d5-c21c-4a0c-a2ef-c94d5523544b)

<!-- Daniela Martínez: add your Layered diagram here -->

**Rationale:** We split the backend into controllers, services, repositories, models, and DTOs. Controllers receive requests, services apply business rules, and repositories read or write data. DTOs define what the API returns. This structure helped us divide the work while keeping the same organization across features. Morato's contribution belongs to the Flutter team's backend work. <!-- Daniela Martínez: add one sentence about your contribution -->

**Client-Server – Joel Niño and Sofía Arias**

**Rationale:**

**Event-driven – Miguel Cabrera**

**Rationale:**

**Frontend architecture (Flutter) – Joel Niño, Sofía Morato, Miguel Cabrera**

<!-- Owner: Joel Niño -->

**Diagram file:** [diagramas-grupo.drawio](https://github.com/user-attachments/files/32985066/diagramas-grupo.drawio) · **Page:** 7. Frontend architecture (Flutter) · **PNG filename:** frontend-architecture.png

![Frontend architecture (Flutter)](https://github.com/user-attachments/assets/bcd51447-0900-4ac8-b996-bfda4b644966)

**Rationale:**

**Frontend architecture (Kotlin) – Daniela Martínez, Sofía Arias**

<!-- Owner: Daniela Martínez -->

**Rationale:**

#### 3.3.2 Design patterns

**Adapter – Sofía Morato** (Google Calendar schedule import)

**Diagram file:** [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) · **Page:** 3. Adapter (UML class) · **PNG filename:** adapter-class.png

![Adapter – class diagram](https://github.com/user-attachments/assets/0cf76992-f75d-4608-9b09-48c74d38b12e)

**Diagram file:** [diagramas-sofia-morato.drawio](https://github.com/user-attachments/files/32985518/diagramas-sofia-morato.drawio) · **Page:** 4. Adapter (UML sequence) · **PNG filename:** adapter-sequence.png

![Adapter – sequence diagram](https://github.com/user-attachments/assets/3e69b362-a942-4e20-97ac-7136b873abfe)

**Rationale:** Google Calendar returns Event objects that do not match our schedule model. We use ScheduleSource as the interface for importing a schedule, and GoogleCalendarScheduleAdapter translates Google's events into the data GapFinder needs. The adapter also handles Google-specific errors. This lets the import service work through one interface, and we could add another schedule source by implementing that same interface.

**Strategy – Joel Niño** (match scoring)

**Rationale:**

**Observer – Miguel Cabrera** (notifications)

**Rationale:**

**Builder – Sofía Arias** (open table recommendation response)

**Rationale:**

**Facade – Daniela Martínez** (analytics dashboard)

**Rationale:**

#### 3.3.3 Summary of patterns and tactics

| Pattern / Tactic | Kind | Where it is used | Responsible | Rationale |
|---|---|---|---|---|
| Layered | Architectural pattern | controllers/ → services/ → repositories/ → models/, DTOs + ModelMapper | Sofía Morato, Daniela Martínez | We use the same layers across features so each part has a clear job. |
| Adapter | Design pattern | ScheduleSource, GoogleCalendarScheduleAdapter, GoogleScheduleImportService | Sofía Morato | We keep Google-specific code behind the schedule-source interface. |
| Exceptions (availability) | Tactic | GlobalExceptionHandler, AuthExceptionHandler, ScheduleSourceUnavailableException | Sofía Morato, Daniela Martínez | We handle errors in one place and return an appropriate HTTP response. |
| Graceful degradation (availability) | Tactic | Adapter skips unsupported Google events; Facade returns null / empty list when a BQ has no data | Sofía Morato, Daniela Martínez | An unsupported Google event or a BQ with no data does not stop the rest of the result. |
| Authentication (security) | Tactic | JWT (JwtService, JwtAuthFilter), AuthService (BCrypt), refresh tokens (RefreshTokenService) | Joel Niño, Sofía Arias, Sofía Morato | We check identity with tokens and store passwords as hashes. |
| Layered (Flutter frontend) | Architectural pattern | screens/ + widgets/ → services/ → core/ (ApiClient, TokenStorage), models/ | Miguel Cabrera, Joel Niño, Sofía Morato | We keep request details out of the screens, so each layer has one job. |
| Encryption at rest (security, front) | Tactic | core/token\_storage.dart: tokens in flutter\_secure\_storage | Sofía Morato | We save tokens in secure device storage. |
| | | | Miguel Cabrera | |
| | | | Joel Niño | |
| | | | Daniela Martínez | |
| | | | Sofía Arias | |

---

## 4. Implemented Features

### 4.1 All implemented functionalities

<!-- Owner: Sofía Arias -->

| # | Functionality | Description | Flutter app | Backend | Kotlin app |
|---|---|---|---|---|---|
| | | | | | |

### 4.2 Required features – Flutter app (+ backend)

Team: Miguel Cabrera, Joel Niño, and Sofía Morato.

<!-- Description column: Miguel Cabrera -->

| Item | Feature | Description | Responsibilities and contributions |
|---|---|---|---|
| a. Sensor | GPS location | | **Miguel Cabrera:**<br>**Joel Niño:**<br>**Sofía Morato:** Flutter – location\_permission\_screen; Backend – building detection with PostGIS (GET /buildings/locate, GeometryConfig) |
| b. Type 2 BQ | Open Table creation abandonment | | **Miguel Cabrera:**<br>**Joel Niño:**<br>**Sofía Morato:** Flutter – create\_open\_table\_screen: four-step wizard and step tracking (\_currentStep, \_abandonmentSent, \_onCancel, PopScope) |
| c. Context aware | Nearby friends when the building changes | | **Miguel Cabrera:**<br>**Joel Niño:**<br>**Sofía Morato:** Flutter – current\_location\_banner: GPS updates, building change detection (\_previousBuildingName, buildingChanged), and haptic feedback; Backend – GET /users/{userId}/friends/nearby |
| d. Smart feature | Favorite building + recommended open tables | | **Miguel Cabrera:**<br>**Joel Niño:**<br>**Sofía Morato:** Flutter – recommendations\_screen (favorite building banner, table list, empty state, loading, and errors); Backend – findMatchingOpenTables, OpenTableRecommendationResponseDTO |
| e. Authentication | Register / login / token refresh | | **Miguel Cabrera:**<br>**Joel Niño:**<br>**Sofía Morato:** Flutter – token\_storage (flutter\_secure\_storage); Backend – refresh tokens (RefreshTokenModel / repository / service) |
| f. External service | Google Calendar import | | **Miguel Cabrera:**<br>**Joel Niño:**<br>**Sofía Morato:** Flutter – google\_service; Backend – GoogleCredential model / repository, GoogleEventMapper, Adapter |

### 4.3 Required features – Kotlin app (+ backend)

Team: Daniela Martínez and Sofía Arias.

<!-- Description column: Daniela Martínez -->

| Item | Feature | Description | Responsibilities and contributions |
|---|---|---|---|
| a. Sensor | | | **Sofía Arias:**<br>**Daniela Martínez:** |
| b. Type 2 BQ | | | **Sofía Arias:**<br>**Daniela Martínez:** |
| c. Context aware | | | **Sofía Arias:**<br>**Daniela Martínez:** |
| d. Smart feature | | | **Sofía Arias:**<br>**Daniela Martínez:** |
| e. Authentication | | | **Sofía Arias:**<br>**Daniela Martínez:** |
| f. External service | | | **Sofía Arias:**<br>**Daniela Martínez:** |

---

## 5. Implemented Views

| View | Responsible | Description | Screenshot |
|---|---|---|---|
| | Miguel Cabrera | | |
| | Joel Niño | | |
| Location permission | Sofía Morato | Students learn why GapFinder needs their location and give permission. | |
| Schedule, Campus map | Sofía Morato | Students see their weekly class schedule and the campus map, including buildings and their current location. | |
| Create open table, My open tables, Recommendations | Sofía Morato | Students create an Open Table step by step, see their own tables, and browse the tables recommended for their favorite building. | |
| | Daniela Martínez | | |
| | Sofía Arias | | |

---

## 6. Ethics Video

<!-- Owner: Daniela Martínez -->

**Video link:**

---

## 7. Repository Evidence and Collaboration

**Kanban board:** <!-- Owner: Sofía Arias -->

| Evidence | Details |
|---|---|
| Issues | <!-- Sofía Arias --> |
| Milestones | <!-- Sofía Arias --> |
| Pull requests | <!-- Joel Niño --> |
| Branch and commit conventions | <!-- Joel Niño --> |
