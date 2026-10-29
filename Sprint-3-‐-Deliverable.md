# Sprint 3 - Deliverable

## Table of Contents

1. [Features](#1-features)
2. [Business Questions](#2-business-questions)
3. [Eventual Connectivity](#3-eventual-connectivity)
4. [Local Storage](#4-local-storage)
5. [Multi-threading](#5-multi-threading)
6. [Caching](#6-caching)
7. [Ethics Video](#7-ethics-video)
8. [Repository Evidence and Collaboration](#8-repository-evidence-and-collaboration)

### Team Responsibilities Overview

| Member | BQ | Platform | Strategy |
|---|---|---|---|
| Joel Niño | BQ 6 | Flutter | <!-- Owner: Joel Niño --> |
| Sofía Morato | BQ 8 | Flutter | Shared base (connection check and pending actions queue), local storage, eventual connectivity, caching and multi-threading of the schedule, Open Tables and recommendations screens |
| Miguel Cabrera | BQ 10 | Flutter | <!-- Owner: Miguel Cabrera --> |
| Sofía Arias | BQ 2 | Kotlin | Local storage, pending actions queue, eventual connectivity, caching |
| Daniela Martínez | BQ 1 | Kotlin | Network monitor, multi-threading |
| Nicolás Godoy | BQ 14 | Backend | <!-- Owner: Nicolás Godoy --> |

**Repositories**

- Backend: [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend)
- Frontend (Flutter / Dart): [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart)
- Frontend (Kotlin): [front-kotlin](https://github.com/GapFinder-Group21/front-kotlin)
- Kanban boards: [Backend board](https://github.com/orgs/GapFinder-Group21/projects/2) · [Dart board](https://github.com/orgs/GapFinder-Group21/projects/4) · [Kotlin board](https://github.com/orgs/GapFinder-Group21/projects/5)

---

### Diagram Source Files

These are our editable .drawio files. Each diagram is shown in its section below, with the source page and PNG filename beside it.

| Owner | Editable diagram file |
|---|---|
| Sofía Arias | [pending-actions-queue.drawio](https://github.com/user-attachments/files/34082002/pending-actions-queue.drawio) |
| Sofía Morato | [s3-eventual-connectivity-read-path.drawio](images/s3-eventual-connectivity-read-path.drawio), [s3-eventual-connectivity-write-path.drawio](images/s3-eventual-connectivity-write-path.drawio) |

---

## 1. Features

### 1.1 All implemented functionalities

<!-- Owner: Sofía Arias -->
<!-- TODO Sofía: the Flutter and Backend columns keep the Sprint 2 text. Ask each teammate to add their Sprint 3 contributions to those columns. Sofía Morato already added hers. -->

| # | Functionality | Description | Flutter app | Backend | Kotlin app |
|---|---|---|---|---|---|
| 1 | Register, login, and session | Students create an account with their email and password, log in, and stay logged in while their refresh token is valid. Logging out removes the session from the phone. | Miguel Cabrera (register, auth service), Joel Niño (welcome, login, API client), Sofía Morato (secure token storage) | Miguel Cabrera, Joel Niño, Sofía Arias, Sofía Morato, Daniela Martínez | Sofía Arias (LandingPage, SignUpPage, SignInPage, session refresh in HttpGateway, SessionVault; Sprint 3: offline notice in LandingPage and blocked sign-up and login with automatic retry in SignUpPage and SignInPage), Daniela Martínez (AccountRepository) |
| 2 | Onboarding: interests and location permission | After registering, students choose their interests and give location permission so the app can work with their place on campus. | Miguel Cabrera (interests, location service and Android permissions), Sofía Morato (location permission screen) | Daniela Martínez (interests), Miguel Cabrera (user location fields) | Sofía Arias (LocationGatePage, HobbyPickerPage; Sprint 3: interests catalog saved in Room and chosen interests sent through the pending actions queue), Daniela Martínez (GeoProbe, HobbyRepository) |
| 3 | Class schedule (manual) | Students add their class blocks by day and time and see their weekly schedule with their classes and free gaps. | Miguel Cabrera (schedule setup), Sofía Morato (schedule view); Sprint 3: Sofía Morato (the schedule is saved in SQLite and shown without a connection; the list of the day is built in an isolate) | Sofía Morato (class blocks) | Sofía Arias (TimetableSetupPage; Sprint 3: TimetableStorage and LocalStore keep the schedule in Room), Daniela Martínez (TimetableTab, LectureRepository) |
| 4 | Schedule import from Google Calendar | Students connect their Google account and import their classes from Google Calendar instead of typing them. | Miguel Cabrera (Google calendar screen), Joel Niño (Google connect screen), Sofía Morato (Google service) | Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | Sofía Arias (CalendarLinkPage, CalendarImportPage; Sprint 3: both screens are disabled offline and the import starts by itself when the connection returns), Daniela Martínez (CalendarBridge) |
| 5 | Weekly gap generation | Every Sunday night, the backend creates next week's free gaps from each student's class schedule. Students can also generate them on demand. | Miguel Cabrera (gap detail) | Miguel Cabrera | Daniela Martínez (WindowDetailPage, WindowRepository) |
| 6 | Matching between free gaps | From a free gap, students search for another student who is free at the same time. They can search by career or by shared interests, see the match found, and send a request. | Miguel Cabrera | Joel Niño (scoring strategies), Daniela Martínez (match and interest entities) | Daniela Martínez (PairingTab, PairingSearchPage, PairingCandidatePage, PairingRepository) |
| 7 | Match invitations and responses | Students receive match invitations, accept or reject them, and see the "It's a match" confirmation. Matches that already ended are marked as completed automatically. | Joel Niño (invitation, it's a match), Miguel Cabrera (waiting) | Daniela Martínez, Joel Niño, Miguel Cabrera | Daniela Martínez (PairingPendingPage, PairingInvitePage, PairingConfirmedPage) |
| 8 | Friends | Students search other students by name, send friend requests, accept or reject them, and see their friends list. | Joel Niño | Joel Niño | Daniela Martínez (FriendsTab, BondRepository) |
| 9 | Notifications | The backend creates a notification when someone proposes, accepts, or rejects a match. The main screen checks for new notifications regularly and opens the match invitation when one arrives. | Joel Niño (main screen, notification service) | Miguel Cabrera | Daniela Martínez (HomeShell, AlertRepository) |
| 10 | GPS location and building detection | The app reads the phone's GPS and the backend finds the campus building the student is in. | Miguel Cabrera (location service), Joel Niño (location log service), Sofía Morato (location banner); Sprint 3: Sofía Morato (the last building is saved in SharedPreferences and shown without a connection) | Sofía Morato (building detection), Joel Niño (location update), Sofía Arias (location logs) | Sofía Arias (SpotStatusLine; Sprint 3: building detection pauses while offline), Daniela Martínez (GeoProbe, SpotRepository, PingRepository) |
| 11 | Campus map | Students see the campus buildings and their current location on a map. | Sofía Morato | Sofía Morato, Miguel Cabrera (building coordinates) | Sofía Arias (HangoutMapTab with campus buildings; Sprint 3: Open Tables on the map are read from Room when offline) |
| 12 | Nearby friends alert | When the student enters a different building, the app shows which friends are in that building and vibrates. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato | Sofía Arias (NearbyFriendsDialog, SpotStatusLine; Sprint 3: the dialog closes and no alert is shown when the connection is lost), Daniela Martínez (NearbyRepository) |
| 13 | Open Tables | Students create an Open Table in four steps (activity, description, participants, location), see their own tables, open a table's details, and join other tables. Tables that already ended are closed automatically. | Sofía Morato (create, my tables, map), Miguel Cabrera (table detail, participants), Joel Niño (Open Table models); Sprint 3: Sofía Morato (lists, detail and catalogs saved locally; join and leave go to the queue; LRU cache of the detail with an expiry policy; cached avatars) | Sofía Arias, Miguel Cabrera | Sofía Arias (HangoutMapTab, HangoutComposerPage, HangoutDetailPage, MyHangoutsPage; Sprint 3: wizard draft, catalogs and tables saved in Room, publishing and joining through the pending actions queue), Daniela Martínez (HangoutRepository, AttendeeRepository) |
| 14 | Open Table abandonment tracking | When a student leaves the creation wizard without publishing, the app reports the step where they left. | Sofía Morato, Miguel Cabrera, Joel Niño; Sprint 3: Sofía Morato (the report goes through the queue when there is no connection) | Miguel Cabrera, Joel Niño, Daniela Martínez, Sofía Arias | Sofía Arias (step tracking in HangoutComposerPage; Sprint 3: the report goes through the pending actions queue with HangoutCouriers), Daniela Martínez (DropOffRepository) |
| 15 | Favorite building and recommended Open Tables | The app finds the building where the student spends the most free time and recommends Open Tables there that fit their upcoming gaps. | Sofía Morato (recommendations screen), Miguel Cabrera (recommendation service), Joel Niño (Open Table models); Sprint 3: Sofía Morato (the last answer is saved in Hive and shown at once, then updated by the network) | Joel Niño, Sofía Morato, Sofía Arias | Daniela Martínez (RecommendationsTab, RecommendationRepository), Sofía Arias (Recommendation model, DockBar) |
| 16 | Analytics endpoints and web dashboard | The backend answers each BQ through its own endpoint, and a web dashboard shows all the answers as charts grouped by type, with period and Top N filters. | – | Miguel Cabrera, Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | – |
| 17 | Mandatory photo when creating an Open Table | When a student creates an Open Table, the wizard asks for a photo taken with the camera or picked from the gallery. The photo is sent with the table and shown in the table detail. | <!-- TODO Sofía: Flutter owner and classes --> | Joel Niño (required photo in Open Table creation, GapFinderBackend PR #89) | Sofía Arias (HangoutComposerPage with TakePicture and PickVisualMedia, HangoutPhotos, multipart request in HangoutRepository and HttpGateway) |
| 18 | Use of the app without a connection | Students can open the app, see what they saw before and keep using the screens that do not need the network. What they do without a connection is saved and sent by itself when the connection returns. | Sofía Morato, Miguel Cabrera | – | Sofía Arias, Daniela Martínez |
| 20 | Gap reminders at the usual time | The reminder of each gap is sent at the time the student usually opens the app after a gap starts. | Sofía Morato | Sofía Morato | – |
| 21 | Dark and light mode with the light sensor | The app changes to dark mode when the ambient light is low and back to light mode when it is bright. | Sofía Morato | – | – |

---

## 2. Business Questions

<!-- TODO Sofía: the rows of the other members only have the owner. Each owner fills in the question, type, endpoint, rationale and answer format. -->

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Endpoint | Rationale | Answer format |
|---|---|---|---|---|---|---|
| 1 | <!-- Owner: Daniela Martínez --> | | Daniela Martínez | | | |
| 2 | How many location updates per hour does the backend receive from each student while they are inside a campus building? | Type 1 | Sofía Arias | GET /analytics/location-updates/per-hour?since={dateTime}&limit={n} | <!-- TODO Sofía: why this question is Type 1, who consumes the answer and what decision it supports --> | A headline with the median updates per student-hour, plus the average, the maximum and the number of student-hours and students. A column chart with the share of student-hours in each range of updates per hour (1, 2-5, 6-15, 16-30, 31+), with the largest range highlighted. A table with the students that send the most updates (average per hour, maximum per hour, hours inside). |
| 6 | <!-- Owner: Joel Niño --> | | Joel Niño | | | |
| 8 | Which activities are never or rarely chosen when creating Open Tables? | Type 3 | Sofía Morato | GET /analytics/activities/unused?since={dateTime}&limit={n} | Every activity we offer makes the wizard longer, and an activity nobody chooses is a wrong option for the students. This question tells us which activities to keep, change or remove, so the team decides with data and not with guesses. It is a decision for the team and not a change in the app, so it is Type 3. An activity is NEVER if no table used it, RARELY if it is in less than 5 % of the tables (less than 1 of every 20) and OK otherwise. | Dashboard: how many activities are never chosen and which ones, and bars from the least to the most chosen. |
| 10 | <!-- Owner: Miguel Cabrera --> | | Miguel Cabrera | | | |
| 14 | <!-- Owner: Nicolás Godoy --> | | Nicolás Godoy | | | |

**Evidence**

**BQ 8: Sofía Morato**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-BQ8.png"><img src="images/s3-sofia-BQ8.png" width="300"></a><br><sub><b>Image 1</b>: Dashboard, BQ 8 (Type 3): activities never or rarely chosen, with the 5 % rule</sub></td></tr></table>

### 2.1 Changes after feedback

| Sprint 1 # | Sprint 1 wording | Sprint 3 wording | What changed and why |
|---|---|---|---|
| 2 | At which step of institutional email verification do accounts most often fail to complete, and with which error? | How many location updates per hour does the backend receive from each student while they are inside a campus building? | <!-- TODO Sofía: explain why you changed the question (what in the feedback or in the app led to it) and what the new question lets you decide --> |
| 1 | <!-- Owner: Daniela Martínez --> | | |
| 6 | <!-- Owner: Joel Niño --> | | |
| 8 | Which Gap features do students stop using after their first week? | Which activities are never or rarely chosen when creating Open Tables? | We do not measure the use of each feature by week, but we do save the activity of each Open Table. The new question shows which activities nobody uses, so we can keep, change or remove them. |
| 10 | <!-- Owner: Miguel Cabrera --> | | |
| 14 | <!-- Owner: Nicolás Godoy --> | | |

---

## 3. Eventual Connectivity

### 3.1 Flutter

#### 3.1.1 Strategies by person

The names come from the Eventual Connectivity class: network falling back to cache, cache then network, cache falling back to network, network only, cached on network response and generic fallback. The ones marked **(ours)** are not in the class, and we added them because the class talks about reading data and we also had to keep what the student does without a connection. Section 3.1.2 says what each one does and 3.1.3 says why we used it.

| Strategy | Sofía Morato |
|---|---|
| **Network falling back to cache** | Schedule, Open Tables, my Open Tables, table detail |
| **Cache then network** | Recommendations |
| **Cache falling back to network** | Catalogs of activities and buildings |
| **Cached on network response** | Every list she loads is saved when the network answers well |
| **Generic fallback** | Initials in the avatar, our own message when nothing is saved |
| **Pending actions queue** (ours) | Join or leave a table, abandonment report, app opening |
| **Works locally** (ours) | Welcome, location permission |

#### 3.1.2 What each strategy is

| Strategy | Order | What it does |
|---|---|---|
| **Network falling back to cache** | network, then the saved copy | Asks the network first. If it fails or there is no connection, it shows the last saved copy with the time of the last update. |
| **Cache then network** | saved copy, then network | Shows the saved copy right away and, when the network answers, updates the screen and the saved copy. |
| **Cache falling back to network** | saved copy, then network | Uses what is saved and asks the network only if there is nothing or it is too old (for us, more than 24 hours). |
| **Cached on network response** | network, then save | Every good answer from the network is also saved on the phone, so the other strategies have something to show. |
| **Generic fallback** | nothing available | When there is no data and no network, we show a placeholder (for example the initials in an avatar) or our own message, never the text of an error. |
| **Pending actions queue** (ours) | action, SQLite, network when it is back | What the student did without a connection is saved in SQLite and sent when the connection returns. One action per key, oldest first. |
| **Works locally** (ours) | no network needed | The screen does not need data from the network, so it works the same. |

We also followed the class anti-patterns: the app is never blocked or stuck loading (every load has a time limit), the messages say what happens, and an action that waits in the queue says "Pendiente de enviar", so the student knows it will be sent later.

#### 3.1.3 Why we chose each strategy

| Who | Strategy | Where | Why |
|---|---|---|---|
| Sofía | **Network falling back to cache** | Schedule, Open Tables, my Open Tables, table detail | We want fresh data when the network answers, but with a bad signal the student needs the last thing they saw. |
| Sofía | **Cache then network** | Recommendations | The answer is slow, so showing the last one right away avoids waiting. |
| Sofía | **Cache falling back to network** | Catalogs of activities and buildings | They almost never change, so we ask the network only after 24 hours. |
| Sofía | **Pending actions queue** | Join or leave, abandonment report, app opening | What the student did is not lost and is sent when the signal returns. It is in SQLite, so it survives if the app closes. |
| Sofía | **Works locally** | Welcome, location permission | They need nothing from the network. |

#### 3.1.4 Scenarios and design

**Scenarios we manage**

| Scenario | What the app does | Evidence |
|---|---|---|
|      The student opens the app without a connection | The app opens with what is saved. If the session is saved, the student goes straight in. Each screen shows its own notice. | Image 2 |
|      The connection is lost while a screen is open | The screen keeps what it has, shows a banner with the time of the last update and turns off only what needs the network. | Image 4, Image 5, Image 11 |
|      The student does something without a connection (join, leave, report) | The action is saved in a queue and the button says "Pendiente de enviar". | Image 12, Image 13 |
|      The student taps the same action many times | Only one action stays in the queue, so it is sent once. | Image 13 |
|     The connection comes back | Each screen reloads by itself and the queue is sent in order. The student does not have to do anything. | — |
|      There is nothing saved and no connection | The screen shows its own message, with a retry button when it makes sense. We never show the text of an error. | Image 14 |

**Strategy**

**Diagram file:** s3-eventual-connectivity-read-path.drawio · **Page:** 1. How a screen shows its data · **PNG filename:** s3-eventual-connectivity-read-path.png

![How a screen shows its data](images/s3-eventual-connectivity-read-path.png)

**Diagram file:** s3-eventual-connectivity-write-path.drawio · **Page:** 2. How an action is saved and sent · **PNG filename:** s3-eventual-connectivity-write-path.png

![How an action is saved and sent](images/s3-eventual-connectivity-write-path.png)

**Rationale:** We decided what happens in each screen instead of showing one message for the whole app. To show data we use network falling back to cache, cache then network and cache falling back to network, and we save every good answer from the network. To keep what the student does without a connection we use a queue saved in SQLite, so nothing is lost if the app closes. We chose this because on campus the signal comes and goes and our data is small. We did not use network only for everything because the app would be empty or frozen every time the signal drops, and we did not keep the actions in memory because they would be lost if the app closed.

The shared base, built by Sofía, is a service that checks the connection for real (wifi alone is not enough, so it also sends a small request to our API, with a limit of 4 seconds), a banner for each screen and the queue. The queue keeps one action per unique key (so nine taps send one action), sends the oldest first, counts "already done" (409) as sent and deletes what the back refuses for good. Every load also has a time limit (8 seconds on the schedule and the tables), so nothing loads forever.

#### 3.1.5 Sofía Morato: 8 screens

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
|   Open the app | welcome | **Works locally** | It works the same. With a saved session the student goes in. Without one, a banner says "Sin conexión: podrás crear tu cuenta o entrar cuando vuelva internet". | Image 2 |
|   Give location permission | location permission | **Works locally** | The permission is a phone setting, so it works. A banner says "Tu edificio se calculará cuando vuelva la conexión". | Image 3 |
|   See my schedule | schedule | **Network falling back to cache** | Classes and gaps come from SQLite with "Sin conexión · mostrando tu último horario" and the time of the last update. The reminders keep working. | Image 4 |
|   See the Open Tables | Open Tables | **Network falling back to cache** | The saved list is shown and the Join button is off ("Necesitas conexión para unirte"). The location banner shows "Último edificio: ML · hace N min" and sends no location. | Image 5, Image 6 |
|   See my Open Tables | my Open Tables | **Network falling back to cache** | My saved tables, with "Sin conexión · mostrando tus mesas guardadas". | Image 7 |
|   Create an Open Table | create Open Table | **Cache falling back to network** (catalogs) | Activities and buildings come from saved files, and the network is asked only if the files are older than 24 hours. The student can fill the whole wizard. Publish is off with "Publicar necesita conexión; no perderás lo que llenaste". | Image 8 |
|   Leave the wizard | create Open Table | **Pending actions queue** | The abandonment report is queued once. The app opening is also queued, without a key, because every opening is a different event. | Image 9, Image 10 |
|   See one table | table detail | **Network falling back to cache** | The detail comes from memory, then SQLite, then the network. Banner "Sin conexión · mostrando el último detalle guardado". If the table was never saved: "Sin conexión y aún no tenemos esta mesa guardada". | Image 11 |
|   Join or leave a table | table detail | **Pending actions queue** | The action is queued, the button says "Pendiente de enviar" and the student can cancel it ("Cancelar solicitud"). When it is sent, the screen reloads and warns if the back refused it. | Image 12, Image 13 |
|   See recommendations | recommendations | **Cache then network** | The last answer is shown right away from Hive and updated if there is a connection. With nothing saved: "Sin conexión y aún no tenemos recomendaciones guardadas". | Image 14 |

**Evidence**

**Open the app: welcome**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE1.jpeg"><img src="images/s3-sofia-SE1.jpeg" width="300"></a><br><sub><b>Image 2</b>: Welcome without connection</sub></td></tr></table>

**Give location permission: location permission**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE2.jpeg"><img src="images/s3-sofia-SE2.jpeg" width="300"></a><br><sub><b>Image 3</b>: Location permission without connection</sub></td></tr></table>

**See my schedule: schedule**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE3.jpeg"><img src="images/s3-sofia-SE3.jpeg" width="300"></a><br><sub><b>Image 4</b>: Schedule without connection: banner with the saved schedule (there were no classes that day)</sub></td></tr></table>

**See the Open Tables: Open Tables**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE4a.jpeg"><img src="images/s3-sofia-SE4a.jpeg" width="300"></a><br><sub><b>Image 5</b>: Open Tables without connection, Join disabled</sub></td><td align="center" valign="top"><a href="images/s3-sofia-SE4b-SC6.jpeg"><img src="images/s3-sofia-SE4b-SC6.jpeg" width="300"></a><br><sub><b>Image 6</b>: Open Tables without connection: last building and avatars shown from the cache</sub></td></tr></table>

**See my Open Tables: my Open Tables**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE5.jpeg"><img src="images/s3-sofia-SE5.jpeg" width="300"></a><br><sub><b>Image 7</b>: My Open Tables without connection</sub></td></tr></table>

**Create an Open Table: create Open Table**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE6.jpeg"><img src="images/s3-sofia-SE6.jpeg" width="300"></a><br><sub><b>Image 8</b>: Creating a table without connection, Publish disabled</sub></td></tr></table>

**Leave the wizard: create Open Table**

<p><a href="images/s3-sofia-SE10.png"><img src="images/s3-sofia-SE10.png" width="850"></a><br><sub><b>Image 9</b>: Abandonment in the outbox: in airplane mode I completed 2 steps and went back, and it stays in the queue</sub></p>

<p><a href="images/s3-sofia-SE11.png"><img src="images/s3-sofia-SE11.png" width="850"></a><br><sub><b>Image 10</b>: app_session in the outbox: when there is internet again these rows disappear and the action is done</sub></p>

**See one table: table detail**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE7.jpeg"><img src="images/s3-sofia-SE7.jpeg" width="300"></a><br><sub><b>Image 11</b>: Table detail without connection</sub></td></tr></table>

**Join or leave a table: table detail**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE9a.jpeg"><img src="images/s3-sofia-SE9a.jpeg" width="300"></a><br><sub><b>Image 12</b>: Joining a table without connection: Pendiente de enviar</sub></td></tr></table>

<p><a href="images/s3-sofia-SE9b.png"><img src="images/s3-sofia-SE9b.png" width="850"></a><br><sub><b>Image 13</b>: Outbox with one single row open_table_join after tapping Join</sub></p>

**See recommendations: recommendations**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE13.jpeg"><img src="images/s3-sofia-SE13.jpeg" width="300"></a><br><sub><b>Image 14</b>: Recommendations without connection: the favorite building comes from Hive</sub></td></tr></table>

**Rationale:** For the schedule and the tables we want fresh data when the network answers, but a student with a bad signal still needs the last data. The catalogs almost never change, so we ask the network only after 24 hours. What the student did (join, leave, report) goes to the queue so it is not lost.

#### 3.1.6 Miguel Cabrera

<!-- Owner: Miguel Cabrera -->

### 3.2 Kotlin

#### 3.2.1 Daniela Martínez: network monitor

<!-- Owner: Daniela Martínez -->

<!-- TODO Daniela: write the introduction (how NetworkMonitor detects the connection and how the screens read it). -->

| Scenario | Screen | Strategy | Behavior without a connection | Evidence |
|---|---|---|---|---|
| Lose the connection | OfflineBanner | <!-- TODO Daniela --> | <!-- TODO Daniela --> | <img src="images/sprint3-network-monitor-01-offline-banner.png" width="180"> |
| The connection returns | OfflineBanner | <!-- TODO Daniela --> | <!-- TODO Daniela --> | <img src="images/sprint3-network-monitor-02-back-online.png" width="180"> <img src="images/sprint3-network-monitor-04-back-online-landing.png" width="180"> |
| Two seconds after the connection returns | OfflineBanner | <!-- TODO Daniela --> | <!-- TODO Daniela --> | <img src="images/sprint3-network-monitor-03-banner-hidden-after-2s.png" width="180"> |

<!-- TODO Daniela: add the rows of your screens (for example TimetableTab) and explain why you chose this strategy. -->

#### 3.2.2 Sofía Arias: screens, pending actions queue and offline behavior

All the screens below read the connection state through Connectivity in foundation/NetworkStatus.kt, which uses the NetworkMonitor by Daniela Martínez (section 3.2.1).

| Scenario | Screen | Strategy | Behavior without a connection | Evidence |
|---|---|---|---|---|
| Open the app | LandingPage | Inform | Shows an OfflineNote saying that signing up and logging in need a connection. | <img src="images/sprint3-offline-01-landing-offline.png" width="180"> |
| Log in | SignInPage | Block, then retry when the connection returns | The request is not sent. A toast and an OfflineNote tell the student that the login happens when the connection returns. When Connectivity reports online, attemptEntry runs again by itself. The password is not stored. | <img src="images/sprint3-offline-02-login-offline.png" width="180"> |
| Create an account | SignUpPage | Block, then retry when the connection returns | The request is not sent. A toast and an OfflineNote tell the student that the account is created when the connection returns. The sign-up runs again by itself when the connection returns. | <img src="images/sprint3-offline-03-signup-offline.png" width="180"> |
| Give location permission | LocationGatePage | No change | Asking for the permission is local, so the screen works the same. | <img src="images/sprint3-offline-04-location-offline.png" width="180"> |
| Choose interests | HobbyPickerPage | Saved catalog and pending actions queue | The interests list comes from the catalogs table in Room. The chosen interests are added to the queue as POST requests (Outbox.enqueueRequest) and sent when the connection returns. The student moves on to the schedule setup. | <img src="images/sprint3-offline-05-interests-offline.png" width="180"> <img src="images/sprint3-offline-05b-interests-queued-toast.png" width="180"> |
| Choose how to set up the schedule | TimetableSetupPage | Disable | The Google Calendar option is disabled and explains that it needs internet. The manual option stays available. | <img src="images/sprint3-offline-06-timetable-setup-offline.png" width="180"> |
| See the Open Tables map | HangoutMapTab | Saved data | Shows the tables saved in Room (role BOARD, without the ones that already ended) with "No connection · Last updated". It reloads by itself when the connection returns. | <img src="images/sprint3-offline-07-hangout-map-offline.png" width="180"> |
| See my Open Tables | MyHangoutsPage | Saved data | Shows the hosted and attended tables saved in Room with "No connection · Last updated". It reloads by itself when the connection returns. | <img src="images/sprint3-offline-08-my-hangouts-offline.png" width="180"> |
| Create an Open Table | HangoutComposerPage | Saved data and pending actions queue | The activities and buildings come from Room. Publish adds the table and its photo to the queue (CREATE in HangoutCouriers) and a toast says it will be published when the connection returns. | <img src="images/sprint3-offline-09-composer-offline.png" width="180"> <img src="images/sprint3-offline-10-publish-queued.png" width="180"> |
| Cancel the creation wizard | HangoutComposerPage | Pending actions queue | The abandonment report always goes through the queue (DROP_OFF in HangoutCouriers) and is sent when the connection returns. | <img src="images/sprint3-offline-11-cancel-wizard-offline.png" width="180"> |
| See an Open Table | HangoutDetailPage | Saved data | Shows the version saved in Room with "No connection · Last updated". If there is no saved version, it shows an error. | <img src="images/sprint3-offline-13-hangout-detail-offline.png" width="180"> |
| Join an Open Table | HangoutDetailPage | Pending actions queue | The request is not sent. It goes to the queue (JOIN in HangoutCouriers), a toast explains it, and the button changes to "Join pending". | <img src="images/sprint3-offline-14-join-offline.png" width="180"> <img src="images/sprint3-offline-14b-join-pending.png" width="180"> <img src="images/sprint3-offline-14c-join-synced-online.png" width="180"> |
| Detect the current building | SpotStatusLine | Pause | The location is not sent and friends are not looked up. The header line says that building detection is paused. | <img src="images/sprint3-offline-15-building-detection-paused.png" width="180"> |

<!-- TODO Sofía: the schedule tab (TimetableTab) and the other Daniela screens belong to her section. -->

#### 3.2.3 Pending actions queue

**Diagram file:** [pending-actions-queue.drawio](https://github.com/user-attachments/files/34082002/pending-actions-queue.drawio) · **Page:** Pending actions queue · **PNG filename:** pending-actions-queue.png

![Pending actions queue](images/pending-actions-queue.png)

How the queue behaves in the code:

- The worker sends the actions in the order they were created and stops at the first one that must be retried, so a join never arrives before the creation of the same table.
- Each row of pending_actions stores the type, the JSON payload, the number of attempts, the creation date, the last error and the memberId.

<!-- TODO Sofía: explain in your own words why you used a queue backed by Room and WorkManager, why the order is kept and why a 4xx is discarded. -->

---

## 4. Local Storage

### 4.1 Flutter

#### 4.1.1 Storage by person

| Storage | Sofía Morato |
|---|---|
| **SQLite** | Classes, gaps, lists of Open Tables, table detail |
| **Hive** | Last recommendation of each user |
| **File** | Catalogs of activities and buildings (JSON) |
| **SharedPreferences** | Last building, reminders switch |

#### 4.1.2 What each storage is

| Storage | What it is | We use it for |
|---|---|---|
| **SQLite** | A database on the phone with tables and queries. | Lists that we filter by user and replace as a whole. |
| **Hive** | A key-value database (NoSQL): one complete object for each key. | One object that we read by its key. |
| **File** | A file in a private folder of the app. | JSON and big files like photos. |
| **SharedPreferences** | Key-value pairs for small values. In the class: URLs, settings and paths. | One small value. |

To choose, we used the questions from the class. How much space? Our data is small. Private to the app? Yes. How reliable? We need it without a connection, so it must be local. What kind of data? Lists, one object, files or one value. Persistent or temporary? Persistent: it stays until the next answer replaces it or the student logs out. We did not use remote storage because it cannot be used without a connection.

#### 4.1.3 Why we chose each storage

| Who | Storage | Where | Why |
|---|---|---|---|
| Sofía | **SQLite** | Classes, gaps, lists and detail of tables | They are lists per user that are replaced as a whole with each answer, and the detail is looked up by id. |
| Sofía | **Hive** | Last recommendation | It is one complete object read by key and shown right away. |
| Sofía | **File** | Catalogs | They are JSON that almost never changes, and we use them for 24 hours. |
| Sofía | **SharedPreferences** | Last building, reminders switch | They are small single values. |

#### 4.1.4 General design

We use one SQLite database for the whole app. Each of us adds our own tables in one line, and they are created when the database opens, so we never needed migrations. Every row keeps the time it was saved.

**Rationale:** We use SQLite for lists we filter by user and replace as a whole, Hive for one complete object read by its key, files for JSON and big files like photos, and SharedPreferences for one small value. We save only after the network answered well, and saving never blocks the screen. We did not use only SharedPreferences because lists need to be filtered and replaced in a transaction, and we did not use only SQLite because one object read by its key (a recommendation) does not need tables or queries.

#### 4.1.5 Sofía Morato

| Data | Storage | Why | Evidence |
|---|---|---|---|
|   Classes and gaps | **SQLite** | They are lists per user, replaced as a whole with each answer. | Image 15, Image 16 |
|   Lists of Open Tables (all and mine) | **SQLite** | One table can be in both lists, so each list is saved and replaced on its own. | Image 17, Image 18 |
|   Table detail and participants | **SQLite** | We look it up by id when the memory cache has nothing. | Image 19 |
|   Last recommendation of each user | **Hive** | It is one complete object read by key, and it is shown right away. | Image 20 |
|   Catalogs of activities and buildings (JSON) | **File** | They are JSON that almost never changes, so we use them for 24 hours. | Image 21 |
| Last building and the reminders switch | **SharedPreferences** | They are tiny values. | — |
|       Tests of the DAOs | | We tested that each list is replaced and read back, that "all" and "mine" are independent and that logout removes only that user's data. | Image 22 |
|       Code analysis | | We ran flutter analyze on the whole app: no errors and no warnings. | Image 23 |

**Evidence**

**Classes and gaps**

<p><a href="images/s3-sofia-S2.png"><img src="images/s3-sofia-S2.png" width="850"></a><br><sub><b>Image 15</b>: Table class_blocks with its rows and saved_at</sub></p>

<p><a href="images/s3-sofia-S3.png"><img src="images/s3-sofia-S3.png" width="850"></a><br><sub><b>Image 16</b>: Table gaps with its rows and saved_at</sub></p>

**Lists of Open Tables (all and mine)**

<p><a href="images/s3-sofia-S4.png"><img src="images/s3-sofia-S4.png" width="850"></a><br><sub><b>Image 17</b>: Table open_tables_cache, list ALL</sub></p>

<p><a href="images/s3-sofia-S5.png"><img src="images/s3-sofia-S5.png" width="850"></a><br><sub><b>Image 18</b>: Table open_tables_cache, list MINE</sub></p>

**Table detail and participants**

<p><a href="images/s3-sofia-S6.png"><img src="images/s3-sofia-S6.png" width="850"></a><br><sub><b>Image 19</b>: Table open_table_details</sub></p>

**Last recommendation of each user**

<p><a href="images/s3-sofia-S7.png"><img src="images/s3-sofia-S7.png" width="850"></a><br><sub><b>Image 20</b>: Hive: sofia_recommendations, the last recommendation of each user</sub></p>

**Catalogs of activities and buildings (JSON)**

<p><a href="images/s3-sofia-S8.png"><img src="images/s3-sofia-S8.png" width="850"></a><br><sub><b>Image 21</b>: Catalogs activities.json and buildings.json saved on the phone</sub></p>

**Tests of the DAOs**

<p><a href="images/s3-sofia-S1a.png"><img src="images/s3-sofia-S1a.png" width="850"></a><br><sub><b>Image 22</b>: Test of the DAOs (sofia_dao_test.dart): all 6 tests pass</sub></p>

On logout we delete what was saved for that user, so the next person on the phone does not see it. The catalogs stay because they are the same for everyone.

**Code analysis**

<p><a href="images/s3-analyze.png"><img src="images/s3-analyze.png" width="850"></a><br><sub><b>Image 23</b>: flutter analyze: no errors and no warnings (46 info messages about withOpacity, only the last ones are shown)</sub></p>

#### 4.1.6 Miguel Cabrera

<!-- Owner: Miguel Cabrera -->

### 4.2 Kotlin

#### 4.2.1 Sofía Arias: Room database

The database is GapFinderDatabase (file gapfinder.db, version 4). The screens do not use the DAOs directly: LocalStore translates between the domain models and the entities. Every row has a memberId, and signOut calls LocalStore.wipe.

| What is saved | Entity / DAO | Screens that use it | File |
|---|---|---|---|
| Weekly classes | LectureEntity (lectures) / TimetableDao | TimetableTab | data/local/TimetableStorage.kt |
| Free windows of the week | FreeWindowEntity (free_windows) / TimetableDao | TimetableTab | data/local/TimetableStorage.kt |
| My Open Tables (hosted and attended) | MyHangoutEntity (my_hangouts, roles HOSTED and ATTENDED) / MyHangoutDao | MyHangoutsPage, HangoutDetailPage | data/local/MyHangoutStorage.kt |
| Open Tables of the map | MyHangoutEntity (my_hangouts, role BOARD) / MyHangoutDao | HangoutMapTab, HangoutDetailPage | data/local/MyHangoutStorage.kt |
| Open Table wizard draft | HangoutDraftEntity (hangout_drafts) / HangoutDraftDao | HangoutComposerPage | data/local/HangoutDraftStorage.kt |
| Catalogs: interests, activities and buildings (as JSON) | CatalogEntity (catalogs) / CatalogDao | HobbyPickerPage, HangoutComposerPage | data/local/CatalogStorage.kt |
| Pending actions | PendingActionEntity (pending_actions) / PendingActionDao | HangoutComposerPage, HangoutDetailPage, HobbyPickerPage (through Outbox and HangoutCouriers) | data/local/PendingActionStorage.kt |
| Conversion between domain models and entities | LocalStore | All the screens above | data/local/LocalStore.kt |
| Date and time converters | RoomConverters | Room | data/local/RoomConverters.kt |
| Database definition and DAOs | GapFinderDatabase | Room | data/local/GapFinderDatabase.kt |

The photo of the draft and of the queued tables is not stored in Room. The entities keep the path of the file (photoPath).

<!-- TODO Sofía: explain why you chose Room over DataStore or SharedPreferences (the Room pull request #26 has a comparison table you can reuse in your own words). -->


---

## 5. Multi-threading

### 5.1 Flutter

#### 5.1.1 Tools by person

| Tool | Sofía Morato |
|---|---|
| **Isolate** | Filter and sort the schedule of the day |
| **Future with handler** | Abandonment report (no await) |
| **Future with handler and async/await** | Recommendations |
| **Stream** | Connection and light sensor |
| **Future** | Location permission |

#### 5.1.2 What each tool is

Flutter runs our code on one main thread, which also draws the screen. A long task there makes the app lag. The class gives two ways to avoid it: do not wait on the main thread (Futures and Streams) and move heavy work away from it (Isolates).

| Tool | What it is | Where it runs |
|---|---|---|
| **Isolate** | A separate worker with its own memory and event loop. It talks by messages, so it only receives simple data. | In another isolate, at the same time as the screen. |
| **Future with handler** | A result that arrives later. `.then` runs if it worked and `.catchError` runs if it failed. We do not wait for it. | On the main thread, when it is free. |
| **Future with handler and async/await** | The same, but `await` pauses this function until the result arrives, because the next step needs it. | On the main thread, when it is free. |
| **Stream** | Many events over time. The screen listens and reacts to each one. | On the main thread. |
| **Future** | A result that arrives once, with one `await`. | On the main thread, when it is free. |

Only the isolate works in parallel. A Future or a Stream does not make the work faster: it only keeps the app from waiting and freezing.

#### 5.1.3 Why we chose each tool

| Who | Tool | Where | Why |
|---|---|---|---|
| Sofía | **Isolate** | Schedule of the day | Filtering, mixing and sorting by time is done away from the main thread, so it only draws. |
| Sofía | **Future with handler and async/await** | Recommendations | `await` waits for the answer (8 seconds at most), `.then` saves it in Hive and `.catchError` keeps the saved answer if the network fails. |
| Sofía | **Future with handler** | Leaving the wizard | The report is not awaited: the student leaves without waiting and a failure is handled with `.catchError`. |
| Sofía | **Stream** | Connection and light sensor | Both are events over time: reload the screens when the network returns and change the theme with the light. |
| Sofía | **Future** | Location permission | The dialog answers once. |

#### 5.1.4 General design

Flutter has one main thread that draws the screen, and a long task there freezes the app. So we use Futures with handlers (or async/await) for things we wait for, Streams for events over time, and Isolates for heavy work. An isolate is a separate worker with its own memory and its own event loop (in Flutter we cannot create normal threads), so it only receives simple data and returns a result.

#### 5.1.5 Sofía Morato

| Tool | Where | What it does and why | Evidence |
|---|---|---|---|
|   **Isolate** | Schedule screen | Today's classes and gaps are filtered, mixed and sorted by time in an isolate. It only receives maps of numbers and text. We did this so the main thread only draws the screen. | Image 24, Image 25, Image 26 |
|   **Future with handler and async/await** | Recommendations | await waits for the answer, with an 8 second limit. .then saves it in Hive and shows it. .catchError keeps the saved answer if the network fails. | Image 27, Image 28 |
|   **Future with handler** | Leaving the wizard | The abandonment report is not awaited. .catchError handles a failure, and the student leaves without waiting. | Image 29 |
|   **Stream** | Connection and light sensor | The connection stream reloads the screens by itself. The light sensor stream changes to dark mode below 10 lux and to light mode above 30 lux. | Image 30, Image 31, Image 32, Image 33 |
| **Future** | Location permission | The permission dialog answers once, so one await is enough. | — |
|       Tests | Schedule and recommendations | We tested that the schedule is sorted, that errors are shown and that the saved recommendation stays when the network fails. | Image 34 |

**Evidence**

**Isolate: Schedule screen**

<p><a href="images/s3-sofia-SM2a.png"><img src="images/s3-sofia-SM2a.png" width="850"></a><br><sub><b>Image 24</b>: Isolate: the ViewModel sends the work from main and processSchedule runs in _RemoteRunner</sub></p>

<p><a href="images/s3-sofia-SM2b.png"><img src="images/s3-sofia-SM2b.png" width="850"></a><br><sub><b>Image 25</b>: Isolate.run in _buildTodayItems (look at the line <code>Isolate.run(() =&gt; processSchedule(payload))</code>: the work leaves the main thread here; the proof is the log in the previous image)</sub></p>

<p><a href="images/s3-sofia-SM2c.png"><img src="images/s3-sofia-SM2c.png" width="850"></a><br><sub><b>Image 26</b>: processSchedule, the top-level function that runs in the isolate (it only receives and returns simple data, so it can cross to the isolate)</sub></p>

**Future with handler and async/await: Recommendations**

<p><a href="images/s3-sofia-SM4a.png"><img src="images/s3-sofia-SM4a.png" width="850"></a><br><sub><b>Image 27</b>: Future with handler + await: recommendations (look at: <code>await</code> waits, <code>.then</code> saves in Hive, <code>.catchError</code> keeps what was saved; the proof is the test in the next image)</sub></p>

<p><a href="images/s3-sofia-SM4b.png"><img src="images/s3-sofia-SM4b.png" width="850"></a><br><sub><b>Image 28</b>: Test: cache then network, the saved answer stays when the network fails</sub></p>

**Future with handler: Leaving the wizard**

<p><a href="images/s3-sofia-SM3.png"><img src="images/s3-sofia-SM3.png" width="850"></a><br><sub><b>Image 29</b>: Future with handler, without await: the abandonment report (look at: there is no <code>await</code>, only <code>.catchError</code>, so the student leaves without waiting)</sub></p>

**Stream: Connection and light sensor**

<p><a href="images/s3-sofia-SM5a.png"><img src="images/s3-sofia-SM5a.png" width="850"></a><br><sub><b>Image 30</b>: Stream of the connectivity</sub></p>

<p><a href="images/s3-sofia-SM5b-code.png"><img src="images/s3-sofia-SM5b-code.png" width="850"></a><br><sub><b>Image 31</b>: Stream of the light sensor</sub></p>

<p><a href="images/s3-sofia-SM5b-dark.png"><img src="images/s3-sofia-SM5b-dark.png" width="850"></a><br><sub><b>Image 32</b>: Light sensor at 2 lux: dark theme</sub></p>

<p><a href="images/s3-sofia-SM5c-light.png"><img src="images/s3-sofia-SM5c-light.png" width="850"></a><br><sub><b>Image 33</b>: Light sensor at 30 lux: light mode (the app switches to light only above 30 lux, so at 30 it keeps the current mode)</sub></p>

**Tests: Schedule and recommendations**

<p><a href="images/s3-sofia-SM1a.png"><img src="images/s3-sofia-SM1a.png" width="850"></a><br><sub><b>Image 34</b>: Tests of the schedule and recommendations ViewModels</sub></p>

#### 5.1.6 Miguel Cabrera

<!-- Owner: Miguel Cabrera -->

### 5.2 Kotlin

#### 5.2.1 Daniela Martínez: parallel loading and background work

The home screen loads the timetable, gaps, notifications and recommendations at the same time instead of one request after another, through a new helper (`HomeWarmup.kt`) that runs them with `async`/`awaitAll`. Heavy JSON parsing of repository responses was moved to `Dispatchers.Default`, kept separate from the `Dispatchers.IO` that `HttpGateway` already uses. `FriendsTab` now consults friends, friend requests and friend gaps in parallel instead of sequentially. The notification polling every 10 seconds in `HomeShell` runs inside a coroutine scoped to the screen's lifecycle, so it is cancelled correctly when the screen leaves.

| What runs in parallel / off the main thread | Mechanism | File(s) |
|---|---|---|
| Home screen warm-up: timetable, gaps, notifications and recommendations loaded together | `async` / `awaitAll` | `screens/home/HomeWarmup.kt`, `HomeShell.kt`, `TimetableTab.kt`, `RecommendationsTab.kt` |
| Friends tab: friends list, friend requests and friend gaps | `async` / `awaitAll` | `screens/home/FriendsTab.kt` |
| Heavy JSON parsing of repository responses | `Dispatchers.Default` (separate from the `Dispatchers.IO` used by `HttpGateway`) | `data/Repositories.kt`, `foundation/JsonKit.kt` |
| Notification polling every 10 s | Coroutine scoped to `HomeShell`'s lifecycle, cancelled when the screen leaves | `screens/home/HomeShell.kt` |

---

## 6. Caching

### 6.1 Flutter

#### 6.1.1 Caches by person

| Piece | Sofía Morato |
|---|---|
| **LRU cache with an expiry policy** | Table details |
| **Image cache** | Avatars of the creators |

#### 6.1.2 What each piece is

In the class, a cache is data kept close to avoid slow work (a long computation or a request to the backend). Its benefits are a faster app, less internet data, less load on the server and a better offline experience. Our caches are temporal: they expire.

| Piece | What it is |
|---|---|
| **LRU cache** | A memory map with a limited number of entries. When it is full, the entry used least recently leaves, because an entry used more now is more likely to be used again. A small limit means many evictions, and a big one uses too much memory. |
| **Expiry policy** | Decides how long each entry lives. Ours is `ValueBasedExpiry`: the time depends on the data. The base also has fixed and sliding expiry, which are tested but no screen uses. |
| **Image cache** | The library `cached_network_image` keeps each image in memory and on disk, and asks the network only if it is not there (cache falling back to network). |
| **HIT** | The entry was in memory and had not expired. We use it directly, without touching SQLite or the network. |
| **MISS** | The entry was not there, had expired or had been removed. We look in SQLite and then in the network, and we save the result. |

The order is always memory (LRU), then SQLite, then network. A HIT stops the search at the first step. The images do not print HIT or MISS, so their evidence is the photo in airplane mode.

| In the log | What it proves |
|---|---|
| `MISS` and then `HIT` of the same key | The first read filled the cache and the second one came from memory. |
| `hits` goes up and `misses` does not | The cache is being used. |
| `expired=1` | An entry died by time and the next read was a MISS. |
| `evicted=1` | The limit was reached and the least recently used entry left. |
| `removed=1` | The entry was removed on purpose (for example when joining a table) and the next read was a MISS. |

The log has the form `[LRU name] hits=… misses=… size=n/max expired=… evicted=… removed=…`. Our console writes ACIERTO and FALLO, which mean HIT and MISS.

| Cache | A HIT is | A MISS is | What it is for |
|---|---|---|---|
| Table details (Sofía) | The table was seen recently, so it is shown without SQLite or the network. | First time, expired, the student joined or left, or the limit of 20 removed it. | Going back to a table is instant, and the detail refreshes when it may have changed. |

#### 6.1.3 Why capacity and time

| Who | Cache | Capacity | Time of life |
|---|---|---|---|
| Sofía | **LRU, table details** | 20 entries: in one gap a student looks at 5 to 10 tables and goes back and forth. | At most 5 minutes, because people join and leave all the time. Less if the table is about to end (never under 30 seconds). 15 minutes if it already ended, because it does not change. |
| Sofía | **Image cache, avatars** | Decided by the library. | They stay in memory and on disk, with a placeholder while loading and the initials if it fails. They show without a connection after being seen once. |

#### 6.1.4 Timelines

| When it is saved | How long it lives | What happens next |
|---|---|---|
| Table that ends in 2 hours | 5 minutes (the maximum) | After 5 minutes the read is a MISS (`expired=1`) and it is requested again. |
| Table that ends in 2 minutes | 2 minutes | It expires when the table ends. |
| Table that ends in 10 seconds | 30 seconds (the minimum) | It never lives less than 30 seconds. |
| Table already COMPLETED | 15 minutes | It does not change, so it is kept longer. |
| The student joins or leaves | Removed at once | The table leaves the cache (`removed=1`) and the next read is a MISS. |

#### 6.1.5 General design: LRU cache with an expiry policy

Our LRU (the expiry policy was built by Joel Niño) keeps recent data in memory. It uses a LinkedHashMap, which remembers the order, so finding an entry, marking it as recent and removing the oldest are all O(1). When it is full, the oldest entry leaves. The expiry policy decides how long each entry lives, so the time can depend on the data. We always look in memory first, then SQLite, then the network. We chose a small capacity on purpose, because memory is limited, and a map that remembers the order instead of a plain list so that nothing has to be searched one by one. A cache is not local storage: it lives in memory and can be lost.

#### 6.1.6 Sofía Morato

| What | Parameters and why | Evidence |
|---|---|---|
|       LRU of table details | 20 entries, because in one gap a student looks at about 5 to 10 tables and goes back and forth, so 20 covers the whole session. The time depends on the table: at most 5 minutes, because people join and leave all the time; less if the table is about to end (never under 30 seconds); and 15 minutes if the table already ended, because it does not change. Joining or leaving removes that table from the cache. | Image 35, Image 36, Image 37, Image 38, Image 39, Image 40, Image 41 |
|       Image cache of avatars | The avatar of the creator is kept in memory and on disk. It shows a placeholder while loading and the initials if it fails, and it still shows without a connection after it was seen once. | Image 6 |

**Evidence**

**LRU of table details**

<p><a href="images/s3-sofia-SC1a.png"><img src="images/s3-sofia-SC1a.png" width="850"></a><br><sub><b>Image 35</b>: Unit tests of the table detail and its LRU cache: all pass</sub></p>

<p><a href="images/s3-sofia-SC2a.png"><img src="images/s3-sofia-SC2a.png" width="850"></a><br><sub><b>Image 36</b>: Console log of the LRU: FALLO (miss) the first time</sub></p>

<p><a href="images/s3-sofia-SC2b.png"><img src="images/s3-sofia-SC2b.png" width="850"></a><br><sub><b>Image 37</b>: Console log of the LRU: ACIERTO (hit) the second time</sub></p>

<p><a href="images/s3-sofia-SC3.png"><img src="images/s3-sofia-SC3.png" width="850"></a><br><sub><b>Image 38</b>: Invalidation after joining or leaving: removed=1</sub></p>

<p><a href="images/s3-sofia-SC4a.png"><img src="images/s3-sofia-SC4a.png" width="850"></a><br><sub><b>Image 39</b>: Limit of 20 entries: size=20/20</sub></p>

<p><a href="images/s3-sofia-SC4b.png"><img src="images/s3-sofia-SC4b.png" width="850"></a><br><sub><b>Image 40</b>: Eviction of the oldest entry: evicted=1 and then evicted=2</sub></p>

<p><a href="images/s3-sofia-SC5.png"><img src="images/s3-sofia-SC5.png" width="850"></a><br><sub><b>Image 41</b>: Dynamic expiry according to the state of the table (detailExpiry tests)</sub></p>

**Image cache of avatars**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE4b-SC6.jpeg"><img src="images/s3-sofia-SE4b-SC6.jpeg" width="300"></a><br><sub><b>Image 6</b>: Open Tables without connection: last building and avatars shown from the cache (same image as in "See the Open Tables")</sub></td></tr></table>

#### 6.1.7 Miguel Cabrera

<!-- Owner: Miguel Cabrera -->

### 6.2 Kotlin

#### 6.2.1 Sofía Arias: in-memory cache and image cache

TtlCache (foundation/TtlCache.kt) wraps an Android LruCache and gives each entry a time to live. The repositories look in the cache first and go to the network only when there is no valid entry. Caches in data/Repositories.kt groups the instances and clears them when the student signs out.

| What is cached | Repository | Cache key | Time to live | Maximum entries | Cleared when |
|---|---|---|---|---|---|
| Campus buildings | SpotRepository.all | all | 24 hours | 1 | A building is added, edited or deleted, and on sign out |
| Interests | HobbyRepository.all | all | 24 hours | 1 | An interest is added, edited or deleted, and on sign out |
| Recommended Open Tables | RecommendationRepository.hangoutsFor | member id | 5 minutes | 4 | On sign out |
| Open Table photos | Coil ImageLoader (GapFinderApplication) | image URL | Not applicable | 50 MB on disk, 25 % of the available memory | Android clears it when it needs space |

The photo of an Open Table is shown in HangoutDetailPage (HangoutPhoto). Hangout.photoUrl comes from the backend, and the saved copy in Room keeps it in my_hangouts.photoUrl.

<!-- TODO Sofía: explain why these data go in a memory cache and not in Room, why those time to live values, and the difference between this cache and Room. -->

<!-- TODO Sofía: add evidence (a log or a screenshot) that the second request is served from the cache. -->

---

## 7. Ethics Video

<!-- TODO Sofía: add the video link for Sprint 3 -->

**Video link:** TODO

---

## 8. Repository Evidence and Collaboration

### 8.1 Sofía Arias: Kotlin frontend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [front-kotlin #24](https://github.com/GapFinder-Group21/front-kotlin/pull/24) | Sprint 3 - Sofía Arias: local storage con Room | Sprint3-SofiaArias-Storage-FRONT | Open |
| Pull request | [front-kotlin #25](https://github.com/GapFinder-Group21/front-kotlin/pull/25) | Sprint 3 - Sofía Arias: cola de acciones pendientes (outbox) | Sprint3-SofiaArias-Outbox-FRONT | Open |
| Pull request | [front-kotlin #26](https://github.com/GapFinder-Group21/front-kotlin/pull/26) | Sprint 3 - Sofía Arias: eventual connectivity de mis pantallas | Sprint3-SofiaArias-EventualConnectivity-FRONT | Open |
| Pull request | [front-kotlin #27](https://github.com/GapFinder-Group21/front-kotlin/pull/27) | Sprint 3 - Sofía Arias: arreglar compilación de HomeShell | Sprint3-SofiaArias-FixHomeShell-FRONT | Open |
| Pull request | [front-kotlin #28](https://github.com/GapFinder-Group21/front-kotlin/pull/28) | Sprint 3 - Sofía Arias: caché en memoria y fotos de las open tables | Sprint3-SofiaArias-Caching-FRONT | Open |
| Issue | [front-kotlin #20](https://github.com/GapFinder-Group21/front-kotlin/issues/20) | [Frontend] Local storage with Room | | Closed |
| Issue | [front-kotlin #21](https://github.com/GapFinder-Group21/front-kotlin/issues/21) | [Frontend] Pending actions queue (outbox) with WorkManager | | Closed |
| Issue | [front-kotlin #22](https://github.com/GapFinder-Group21/front-kotlin/issues/22) | [Frontend] Eventual connectivity in the onboarding and Open Table screens | | Closed |
| Issue | [front-kotlin #23](https://github.com/GapFinder-Group21/front-kotlin/issues/23) | [Frontend] In-memory cache and Open Table photos | | Closed |

The three branches build on each other in this order: Storage, Outbox, EventualConnectivity.

### 8.2 Sofía Arias: Backend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [GapFinderBackend #93](https://github.com/GapFinder-Group21/GapFinderBackend/pull/93) | Sprint3 Sofia - BQ 2 Type 1 (location updates per hour) | Sprint3-SofiaArias-BQ2-type1-BACK | Merged |

<!-- TODO Sofía: PR #93 is still open. Merge it before the deadline or note it here. -->
<!-- TODO Sofía: the backend has no Sprint 3 issue for BQ 2. Create one and add it here if you want it listed. -->

### 8.3 Daniela Martínez: Kotlin frontend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [front-kotlin #32](https://github.com/GapFinder-Group21/front-kotlin/pull/32) | Daniela network monitor | Daniela-NetworkMonitor | Open |
| Pull request | [front-kotlin #33](https://github.com/GapFinder-Group21/front-kotlin/pull/33) | Daniela multi threading | Daniela-MultiThreading | Open |
| Pull request | [front-kotlin #34](https://github.com/GapFinder-Group21/front-kotlin/pull/34) | Sprint3 daniela bq1 | Sprint3-Daniela-BQ1 | Open |
| Issue | [front-kotlin #29](https://github.com/GapFinder-Group21/front-kotlin/issues/29) | [Frontend] Network monitor and offline banner | | Open |
| Issue | [front-kotlin #30](https://github.com/GapFinder-Group21/front-kotlin/issues/30) | [Frontend] Multithreading | | Open |
| Issue | [front-kotlin #31](https://github.com/GapFinder-Group21/front-kotlin/issues/31) | [Frontend] Sprint 3 BQ1 | | Open |

The network monitor PR has to be merged first, since Sofía Arías's pending-actions queue and the eventual-connectivity screens depend on it.

Daniela reviewed, approved and merged Sofía Arías's five Sprint 3 pull requests: [#24](https://github.com/GapFinder-Group21/front-kotlin/pull/24), [#25](https://github.com/GapFinder-Group21/front-kotlin/pull/25), [#26](https://github.com/GapFinder-Group21/front-kotlin/pull/26), [#27](https://github.com/GapFinder-Group21/front-kotlin/pull/27) and [#28](https://github.com/GapFinder-Group21/front-kotlin/pull/28).

### 8.4 Daniela Martínez: Backend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [GapFinderBackend #95](https://github.com/GapFinder-Group21/GapFinderBackend/pull/95) | BQ14 daniela | BQ7-Daniela | Merged |

This pull request implements BQ 14: which interests have the most students interested but the fewest Open Tables offering them (unmet demand). The endpoint `GET /analytics/interests/demand-gap` (parameters `since`, `limit`) was added to `AnalyticsController.java` and calls `analyticsService.getInterestsWithMostStudentsAndFewestTables()`, returning a list of `InterestDemandGapBasicDTO` ranked by demand gap. `AnalyticsFacade.java` exposes it to the dashboard through `getInterestDemandGapOrEmpty(start, limit)`, and `AnalyticsDashboardResponseDTO` and `dashboard.html` were updated to show it.

<!-- TODO Daniela: confirm whether the BQ 13 endpoint (GET /analytics/interests/largest-free-groups) also in this PR's diff is your work or came from merging main; add it here only if it's yours. -->

### 8.5 Sofía Morato: Flutter frontend

In Sprint 3 we worked with one branch per topic, named `Sprint3-{Member}-{Topic}-{FRONT or BACK}`. Each topic reached `main` through its own pull request, and a teammate other than the author always merged it. Each commit says what the branch adds, for example "Eventual Connectivity: Offline support for Sofia view". The last pull request (#61) also lists how to test it on a phone and reports that the 109 tests of the app pass and that the code analysis has no errors.

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [GapFinderFrontEnd-Dart #43](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/43) | Refactor to MVVM (views + viewmodels) and unit tests for the main ViewModels | grupal-MVVM-pattern | Merged |
| Pull request | [GapFinderFrontEnd-Dart #46](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/46) | front: Sensor - light - Sofia Morato | front-sofia-light-sensor | Merged |
| Pull request | [GapFinderFrontEnd-Dart #47](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/47) | Front: BQ type 2 - Sofia Morato | front-sofia-morato-bq4 | Merged |
| Pull request | [GapFinderFrontEnd-Dart #48](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/48) | Base: Sprint 3 shared infrastructure | Sprint3-Sofia-Base-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #49](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/49) | Sprint 3 - Local Storage – Sofia Morato | Sprint3-Sofia-Storage-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #52](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/52) | Sprint 3 - Eventual Connectivity – Sofia Morato | Sprint3-Sofia-EventualConnectivity-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #55](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/55) | Conflicts | Sprint3-Sofia-EventualConnectivity-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #56](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/56) | Sprint 3 - Caching – Sofia Morato | Sprint3-Sofia-Caching-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #57](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/57) | Sprint 3 - Multithreading – Sofia Morato | Sprint3-Sofia-Multithreading-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #61](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/61) | LRU expiry policy for the table detail and offline fixes - Sofia Morato | Sprint3-Sofia-LRU-Expiry-Fixes-FRONT | Merged |

The branches of Sprint 3 build on each other in this order: Base, Storage, Eventual Connectivity, Caching, Multithreading and the LRU fixes. Joel Niño merged #43, #46, #47 and #48, and Miguel Cabrera merged #49, #52, #55, #56, #57 and #61. Pull requests #43, #46 and #47 come from the feedback of Sprint 2 (the MVVM refactor, the light sensor theme and the gap reminders).

### 8.6 Sofía Morato: Backend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [GapFinderBackend #91](https://github.com/GapFinder-Group21/GapFinderBackend/pull/91) | Sofia morato bq4 app open delay | Sofia-Morato-BQ4-App-Open-Delay | Merged |
| Pull request | [GapFinderBackend #92](https://github.com/GapFinder-Group21/GapFinderBackend/pull/92) | Business Question Type 3 (Least Selected Activities) – Sofia Morato | Sprint3-Sofia-BQ8-type3-BACK | Merged |

Joel Niño merged #91 (gap reminders, feedback of Sprint 2) and Miguel Cabrera merged #92 (BQ 8).
