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
| Joel Niño | BQ 6 | Flutter | Local storage, eventual connectivity, caching and multi-threading of the login, main, friends, match and photo screens |
| Sofía Morato | BQ 8 | Flutter | Shared base (connection check and pending actions queue), local storage, eventual connectivity, caching and multi-threading of the schedule, Open Tables and recommendations screens |
| Miguel Cabrera | BQ 10 | Flutter | Local storage, eventual connectivity, caching and multi-threading of the register, interests, schedule setup, Google import and match found screens |
| Sofía Arias | BQ 2 | Kotlin | Local storage, pending actions queue, eventual connectivity, caching |
| Daniela Martínez | BQ 14 | Kotlin | Network monitor, multi-threading |


**Repositories**

- Backend: [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend)
- Frontend (Flutter / Dart): [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart)
- Frontend (Kotlin): [front-kotlin](https://github.com/GapFinder-Group21/front-kotlin)
- Kanban boards: [Backend board](https://github.com/orgs/GapFinder-Group21/projects/8) · [Dart board](https://github.com/orgs/GapFinder-Group21/projects/7) · [Kotlin board](https://github.com/orgs/GapFinder-Group21/projects/9)

---

### Diagram Source Files

These are our editable .drawio files. Each diagram is shown in its section below, with the source page and PNG filename beside it.

| Owner | Editable diagram file |
|---|---|
| Sofía Arias | [pending-actions-queue.drawio](https://github.com/user-attachments/files/34082002/pending-actions-queue.drawio) |
| Flutter | [s3-eventual-connectivity-read-path.drawio](images/s3-eventual-connectivity-read-path.drawio), [s3-eventual-connectivity-write-path.drawio](images/s3-eventual-connectivity-write-path.drawio) |

---

## 1. Features

### 1.1 All implemented functionalities

<!-- Owner: Sofía Arias -->
<!-- TODO Sofía: the Flutter and Backend columns keep the Sprint 2 text. Ask each teammate to add their Sprint 3 contributions to those columns. Sofía Morato and Joel Niño already added theirs. -->

| # | Functionality | Description | Flutter app | Backend | Kotlin app |
|---|---|---|---|---|---|
| 1 | Register, login, and session | Students create an account with their email and password, log in, and stay logged in while their refresh token is valid. Logging out removes the session from the phone. | Miguel Cabrera (register, auth service), Joel Niño (welcome, login, API client), Sofía Morato (secure token storage) | Miguel Cabrera, Joel Niño, Sofía Arias, Sofía Morato, Daniela Martínez | Sofía Arias (LandingPage, SignUpPage, SignInPage, session refresh in HttpGateway, SessionVault; Sprint 3: offline notice in LandingPage and blocked sign-up and login with automatic retry in SignUpPage and SignInPage), Daniela Martínez (AccountRepository) |
| 2 | Onboarding: interests and location permission | After registering, students choose their interests and give location permission so the app can work with their place on campus. | Miguel Cabrera (interests, location service and Android permissions), Sofía Morato (location permission screen); Sprint 3: Miguel Cabrera (the catalog of interests is saved in SQLite and kept in an LRU cache with an expiry policy; the chosen interests go to the pending actions queue without a connection; the register form is kept as a draft) | Daniela Martínez (interests), Miguel Cabrera (user location fields) | Sofía Arias (LocationGatePage, HobbyPickerPage; Sprint 3: interests catalog saved in Room and chosen interests sent through the pending actions queue), Daniela Martínez (GeoProbe, HobbyRepository) |
| 3 | Class schedule (manual) | Students add their class blocks by day and time and see their weekly schedule with their classes and free gaps. | Miguel Cabrera (schedule setup), Sofía Morato (schedule view); Sprint 3: Sofía Morato (the schedule is saved in SQLite and shown without a connection; the list of the day is built in an isolate) | Sofía Morato (class blocks) | Sofía Arias (TimetableSetupPage; Sprint 3: TimetableStorage and LocalStore keep the schedule in Room), Daniela Martínez (TimetableTab, LectureRepository) |
| 4 | Schedule import from Google Calendar | Students connect their Google account and import their classes from Google Calendar instead of typing them. | Miguel Cabrera (Google calendar screen), Joel Niño (Google connect screen), Sofía Morato (Google service); Sprint 3: Miguel Cabrera (the Google import says it needs a connection and the result of the last import is saved in a file) | Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | Sofía Arias (CalendarLinkPage, CalendarImportPage; Sprint 3: both screens are disabled offline and the import starts by itself when the connection returns), Daniela Martínez (CalendarBridge) |
| 5 | Weekly gap generation | Every Sunday night, the backend creates next week's free gaps from each student's class schedule. Students can also generate them on demand. | Miguel Cabrera (gap detail) | Miguel Cabrera | Daniela Martínez (WindowDetailPage, WindowRepository) |
| 6 | Matching between free gaps | From a free gap, students search for another student who is free at the same time. They can search by career or by shared interests, see the match found, and send a request. | Miguel Cabrera; Sprint 3: Miguel Cabrera (connecting with the candidate goes to the pending actions queue without a connection; the candidate seen is saved in SQLite) | Joel Niño (scoring strategies), Daniela Martínez (match and interest entities) | Daniela Martínez (PairingTab, PairingSearchPage, PairingCandidatePage, PairingRepository) |
| 7 | Match invitations and responses | Students receive match invitations, accept or reject them, and see the "It's a match" confirmation. Matches that already ended are marked as completed automatically. | Joel Niño (invitation, it's a match), Miguel Cabrera (waiting); Sprint 3: Joel Niño (invitations, matches and It's a match are saved in SQLite; accepting or declining without a connection goes to the pending actions queue) | Daniela Martínez, Joel Niño, Miguel Cabrera | Daniela Martínez (PairingPendingPage, PairingInvitePage, PairingConfirmedPage) |
| 8 | Friends | Students search other students by name, send friend requests, accept or reject them, and see their friends list. | Joel Niño; Sprint 3: Joel Niño (friends and requests are saved in SQLite; requests go to the queue without a connection; the search has an LRU cache) | Joel Niño | Daniela Martínez (FriendsTab, BondRepository) |
| 9 | Notifications | The backend creates a notification when someone proposes, accepts, or rejects a match. The main screen checks for new notifications regularly and opens the match invitation when one arrives. | Joel Niño (main screen, notification service); Sprint 3: Joel Niño (notifications are saved in SQLite; the check every 10 seconds is paused without a connection) | Miguel Cabrera | Daniela Martínez (HomeShell, AlertRepository) |
| 10 | GPS location and building detection | The app reads the phone's GPS and the backend finds the campus building the student is in. | Miguel Cabrera (location service), Joel Niño (location log service), Sofía Morato (location banner); Sprint 3: Sofía Morato (the last building is saved in SharedPreferences and shown without a connection) | Sofía Morato (building detection), Joel Niño (location update), Sofía Arias (location logs) | Sofía Arias (SpotStatusLine; Sprint 3: building detection pauses while offline), Daniela Martínez (GeoProbe, SpotRepository, PingRepository) |
| 11 | Campus map | Students see the campus buildings and their current location on a map. | Sofía Morato | Sofía Morato, Miguel Cabrera (building coordinates) | Sofía Arias (HangoutMapTab with campus buildings; Sprint 3: Open Tables on the map are read from Room when offline) |
| 12 | Nearby friends alert | When the student enters a different building, the app shows which friends are in that building and vibrates. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato | Sofía Arias (NearbyFriendsDialog, SpotStatusLine; Sprint 3: the dialog closes and no alert is shown when the connection is lost), Daniela Martínez (NearbyRepository) |
| 13 | Open Tables | Students create an Open Table in four steps (activity, description, participants, location), see their own tables, open a table's details, and join other tables. Tables that already ended are closed automatically. | Sofía Morato (create, my tables, map), Miguel Cabrera (table detail, participants), Joel Niño (Open Table models); Sprint 3: Sofía Morato (lists, detail and catalogs saved locally; join and leave go to the queue; LRU cache of the detail with an expiry policy; cached avatars), Joel Niño (the wizard preselects the favorite activity, BQ 6) | Sofía Arias, Miguel Cabrera | Sofía Arias (HangoutMapTab, HangoutComposerPage, HangoutDetailPage, MyHangoutsPage; Sprint 3: wizard draft, catalogs and tables saved in Room, publishing and joining through the pending actions queue), Daniela Martínez (HangoutRepository, AttendeeRepository) |
| 14 | Open Table abandonment tracking | When a student leaves the creation wizard without publishing, the app reports the step where they left. | Sofía Morato, Miguel Cabrera, Joel Niño; Sprint 3: Sofía Morato (the report goes through the queue when there is no connection) | Miguel Cabrera, Joel Niño, Daniela Martínez, Sofía Arias | Sofía Arias (step tracking in HangoutComposerPage; Sprint 3: the report goes through the pending actions queue with HangoutCouriers), Daniela Martínez (DropOffRepository) |
| 15 | Favorite building and recommended Open Tables | The app finds the building where the student spends the most free time and recommends Open Tables there that fit their upcoming gaps. | Sofía Morato (recommendations screen), Miguel Cabrera (recommendation service), Joel Niño (Open Table models); Sprint 3: Sofía Morato (the last answer is saved in Hive and shown at once, then updated by the network) | Joel Niño, Sofía Morato, Sofía Arias | Daniela Martínez (RecommendationsTab, RecommendationRepository), Sofía Arias (Recommendation model, DockBar) |
| 16 | Analytics endpoints and web dashboard | The backend answers each BQ through its own endpoint, and a web dashboard shows all the answers as charts grouped by type, with period and Top N filters. | – | Miguel Cabrera, Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | – |
| 17 | Mandatory photo when creating an Open Table | When a student creates an Open Table, the wizard asks for a photo taken with the camera or picked from the gallery. The photo is sent with the table and shown in the table detail. | Joel Niño (takePhoto and the camera permission in the Open Table wizard, OpenTablePhoto); Sprint 3: Joel Niño (the photo is compressed in an isolate, kept in pending_photos until the table is published and shown with an image cache) | Joel Niño (required photo in Open Table creation, GapFinderBackend PR #89) | Sofía Arias (HangoutComposerPage with TakePicture and PickVisualMedia, HangoutPhotos, multipart request in HangoutRepository and HttpGateway) |
| 18 | Use of the app without a connection | Students can open the app, see what they saw before and keep using the screens that do not need the network. What they do without a connection is saved and sent by itself when the connection returns. | Sofía Morato, Joel Niño, Miguel Cabrera | – | Sofía Arias, Daniela Martínez |
| 19 | Favorite activity in Open Table creation | The Open Table wizard opens with the activity that the student chooses most often already selected. | Joel Niño | Joel Niño | – |
| 20 | Gap reminders at the usual time | The reminder of each gap is sent at the time the student usually opens the app after a gap starts. | Sofía Morato | Sofía Morato | – |
| 21 | Dark and light mode with the light sensor | The app changes to dark mode when the ambient light is low and back to light mode when it is bright. | Sofía Morato | – | – |

---

## 2. Business Questions

<!-- TODO Sofía: the rows of the other members only have the owner. Each owner fills in the question, type, endpoint, rationale and answer format. -->

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Endpoint | Rationale | Answer format |
|---|---|---|---|---|---|---|
| 1 | <!-- Owner: Daniela Martínez --> | | Daniela Martínez | | | |
| 2 | How many location updates per hour does the backend receive from each student while they are inside a campus building? | Type 1 | Sofía Arias | GET /analytics/location-updates/per-hour?since={dateTime}&limit={n} | It is Type 1 because it is about how the app itself works (the telemetry that the app sends), not about the student's behavior or the business. The development team consumes it to tune how often the app reports the location and to find students whose phones send too many updates. | A headline with the median updates per student-hour, plus the average, the maximum and the number of student-hours and students. A column chart with the share of student-hours in each range of updates per hour (1, 2-5, 6-15, 16-30, 31+), with the largest range highlighted. A table with the students that send the most updates (average per hour, maximum per hour, hours inside). |
| 6 | Which activity does the student choose most often when creating Open Tables, so the app can preselect it the next time they create one? | Type 2 | Joel Niño | GET /analytics/preferred-activity?since={dateTime} and GET /analytics/preferred-activity/user/{userId}?since={dateTime} | A student in a gap has little time, and every step to create an Open Table is a chance to give up. If the wizard already has their favorite activity selected, they create the table with fewer taps, and the answer improves a screen the student already uses (with a small "Tu favorita" label), so it is Type 2. It also tells the team which activity students really prefer. | Dashboard: the most preferred activity, the share of students who always repeat the same one and bars with the top activities. In the app: the preselected activity. |
| 8 | Which activities are never or rarely chosen when creating Open Tables? | Type 3 | Sofía Morato | GET /analytics/activities/unused?since={dateTime}&limit={n} | Every activity we offer makes the wizard longer, and an activity nobody chooses is a wrong option for the students. This question tells us which activities to keep, change or remove, so the team decides with data and not with guesses. It is a decision for the team and not a change in the app, so it is Type 3. An activity is NEVER if no table used it, RARELY if it is in less than 5 % of the tables (less than 1 of every 20) and OK otherwise. | Dashboard: how many activities are never chosen and which ones, and bars from the least to the most chosen. |
| 10 | What share of the match requests is rejected in each score range, and in which range are they rejected the most? | Type 3 | Miguel Cabrera | GET /analytics/matches/rejection-by-score?since={dateTime} | The score decides which student we suggest. If many matches of one score range are rejected, that score is not a good sign of a good match, and the team should change how the score is calculated or the minimum score we accept. It is a decision for the team and not a change in the app, so it is Type 3. Only the matches that were already answered (accepted or rejected) count. | Dashboard: a card with the five score ranges (0-50, 50-100, 100-150, 150-200 and 200+), the total, the rejected ones, the rejection percentage and the range with the highest rejection marked. |
| 14 | <!-- Owner: Nicolás Godoy --> | | Nicolás Godoy | | | |

**Evidence**

**BQ 2: Sofía Arias**

<table><tr><td align="center" valign="top"><a href="images/s3-sofiaarias-BQ2.png"><img src="images/s3-sofiaarias-BQ2.png" width="600"></a><br><sub><b>Image 1</b>: Dashboard, BQ 2 (Type 1): median location updates per student-hour, share of student-hours per range and the students who send the most updates</sub></td></tr></table>

**BQ 6: Joel Niño**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-BQ6.png"><img src="images/s3-joel-BQ6.png" width="300"></a><br><sub><b>Image 2</b>: Dashboard, BQ 6 (Type 2): the most preferred activity and the ranking</sub></td></tr></table>

**BQ 8: Sofía Morato**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-BQ8.png"><img src="images/s3-sofia-BQ8.png" width="300"></a><br><sub><b>Image 3</b>: Dashboard, BQ 8 (Type 3): activities never or rarely chosen, with the 5 % rule</sub></td></tr></table>

**BQ 10: Miguel Cabrera**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-BQ10.png"><img width="977" height="531" alt="BQ10" src="https://github.com/user-attachments/assets/c23339a9-54a1-4ac0-8b76-77f52880c2cf" /></a><br><sub><b>Image 4</b>: Dashboard, BQ 10 (Type 3): rejection by score range, with the highest one marked</sub></td></tr></table>



### 2.1 Changes after feedback

We did not reword our Sprint 1 questions. We removed the ones we could not answer with the data the app saves, and we wrote new ones that use data we already have. That is why the old and the new questions are not related.

**Business questions we removed**

| Sprint 1 # | Question we removed | Type | Why we removed it |
|---|---|---|---|
| 1 | Which calendar provider fails to synchronize most often? | Type 1 | We only import the schedule from Google Calendar, so there is no other provider to compare and the question has only one possible answer. |
| 2 | At which step of institutional email verification do accounts most often fail to complete, and with which error? | Type 1 | The app does not have an institutional email verification flow, so the backend had no data to answer the old question. |
| 6 | Which parts of the app do students spend the most time in during a gap? | Type 2 | We do not measure the time spent on each screen. To answer it we would have to add timers to every screen, and the answer would not change anything we build. |
| 8 | Which Gap features do students stop using after their first week? | Type 3 | We do not measure the use of each feature by week, so the data to answer it does not exist. Even with it, "a feature is not used" does not tell us which one to change. |
| 10 | Which published gaps do students cancel or let expire without acting on them, and what do those gaps have in common? | Type 3 | In the app the students do not publish gaps: the gaps are generated from their class schedule, so there is nothing to cancel or let expire. |

**New business questions**

| Sprint 3 # | Question | Type | Why we chose it | Who |
|---|---|---|---|---|
| 1 | Which interests have the most students but the fewest open tables created for their activities? | – | Every student saves their interests and every Open Table saves its activity, so our data can answer it. The answer shows which interests still have no Open Tables, so the team can suggest activities for them. | Daniela Martínez |
| 2 | How many location updates per hour does the backend receive from each student while they are inside a campus building? | Type 1 | The location updates are data the backend already stores every time the app reports that a student is inside a building. The new question shows how many updates each student really sends per hour, so we can decide if the reporting interval of the app (every 2 minutes with the Open Tables tab open, plus every GPS change) is too frequent for the server and the battery, or too slow to detect building changes. | Sofía Arias |
| 6 | Which activity does the student choose most often when creating Open Tables, so the app can preselect it the next time they create one? | Type 2 | Every Open Table already saves its activity, so our data can answer it. The app uses the answer right away: the wizard opens with that activity selected and saves the student a step. | Joel Niño |
| 8 | Which activities are never or rarely chosen when creating Open Tables? | Type 3 | Every Open Table already saves its activity. Every activity we offer makes the wizard longer, and one nobody chooses is a wrong option. The answer tells us which activities to keep, change or remove. | Sofía Morato |
| 10 | What share of the match requests is rejected in each score range, and in which range are they rejected the most? | Type 3 | The score decides which student we suggest. If many matches of one score range are rejected, that score is not a good sign of a good match, and the team should change how the score is calculated or the minimum score we accept. Only the matches that were already answered (accepted or rejected) count. | Miguel Cabrera |

---

## 3. Eventual Connectivity

### 3.1 Flutter

#### 3.1.1 Strategies by person

The names come from the Eventual Connectivity class: network falling back to cache, cache then network, cache falling back to network, network only, cached on network response and generic fallback. The ones marked **(ours)** are not in the class, and we added them because the class talks about reading data and we also had to keep what the student does without a connection. Section 3.1.2 says what each one does and 3.1.3 says why we used it.

| Strategy | Sofía Morato | Joel Niño | Miguel Cabrera |
|---|---|---|---|
| **Network falling back to cache** | Schedule, Open Tables, my Open Tables, table detail | Friends, match, invitation, "It's a match" | — |
| **Cache then network** | Recommendations | — | — |
| **Cache falling back to network** | Catalogs of activities and buildings | — | Catalog of interests |
| **Network only** | — | Login, connect Google | Create account, Google Calendar import |
| **Cached on network response** | Every list she loads is saved when the network answers well | Every list he loads is saved when the network answers well | The catalog of interests is saved when the network answers well |
| **Generic fallback** | Initials in the avatar, our own message when nothing is saved | Camera icon in the photo, our own message when nothing is saved | Initial in the avatar of the candidate, our own message when there is no catalog and no connection |
| **Pending actions queue** (ours) | Join or leave a table, abandonment report, app opening | Friend requests, match invitations | Save the interests, connect with the candidate |
| **Paused check** (ours) | — | Notifications (every 10 s) and waiting (every 3 s) | — |
| **Cancel and retry** (ours) | — | Match search | — |
| **Local file** (ours) | — | Photo of the table | — |
| **Works locally** (ours) | Welcome, location permission | — | Schedule setup, candidate of the match |

#### 3.1.2 What each strategy is

| Strategy | Order | What it does |
|---|---|---|
| **Network falling back to cache** | network, then the saved copy | Asks the network first. If it fails or there is no connection, it shows the last saved copy with the time of the last update. |
| **Cache then network** | saved copy, then network | Shows the saved copy right away and, when the network answers, updates the screen and the saved copy. |
| **Cache falling back to network** | saved copy, then network | Uses what is saved and asks the network only if there is nothing or it is too old (for us, more than 24 hours). |
| **Network only** | network | The screen needs the network and we keep no copy. Without it we explain why and offer Reintentar. |
| **Cached on network response** | network, then save | Every good answer from the network is also saved on the phone, so the other strategies have something to show. |
| **Generic fallback** | nothing available | When there is no data and no network, we show a placeholder (initials, camera icon) or our own message, never the text of an error. |
| **Pending actions queue** (ours) | action, SQLite, network when it is back | What the student did without a connection is saved in SQLite and sent when the connection returns. One action per key, oldest first. |
| **Paused check** (ours) | check, stop, start again | A check that repeats (the book calls it verification based fetching) stops without a connection and starts again when it returns. |
| **Cancel and retry** (ours) | search, cut, Reintentar | A search that was running is cut with a clear message when the signal is lost, and the student can try again. |
| **Local file** (ours) | file in a folder of the app | The photo is copied to a folder of the app so it is not lost if the app closes or there is no connection. |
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
| Joel | **Network only** | Login, connect Google | They need our back and Google, and there is nothing useful to save. We explain it and offer Reintentar. |
| Joel | **Network falling back to cache** | Friends, match, invitation, "It's a match" | They are lists per user that still help when they are a bit old. |
| Joel | **Pending actions queue** | Friend requests, match invitations | There is only one decision per request (accept and reject share a key), so many taps send one action. |
| Joel | **Paused check** | Notifications (10 s) and waiting (3 s) | Without a connection the repeated check would only fail and waste battery. |
| Joel | **Cancel and retry** | Match search | If the signal is lost, the search is cut with a clear message and a Reintentar button. |
| Joel | **Local file** | Photo of the table | The camera leaves the photo in a temporary folder that the phone can clean, so we copy it to a folder of the app. |
| Miguel | **Network only** | Create account, Google Calendar import | They need our back and Google, so there is nothing useful to show. We explain it, keep what the student typed and offer Reintentar. |
| Miguel | **Cache falling back to network** | Catalog of interests | The catalog almost never changes, so we use the saved one and ask the network only when nothing is saved. |
| Miguel | **Pending actions queue** | Save the interests, connect with the candidate | What the student chose is not lost and is sent when the signal returns. The last selection replaces the pending one (one key for each student), and one key for each pair of gaps keeps a single request. |
| Miguel | **Works locally** | Schedule setup, candidate of the match | The schedule setup can be left for later, and the candidate is already on the phone when the screen opens. |

#### 3.1.4 Scenarios and design

**Scenarios we manage**

| Scenario | What the app does | Evidence |
|---|---|---|
|    The student opens the app without a connection | The app opens with what is saved. If the session is saved, the student goes straight in. Each screen shows its own notice. | Image 5, Image 18 |
|    The connection is lost while a screen is open | The screen keeps what it has, shows a banner with the time of the last update and turns off only what needs the network. | Image 7, Image 8, Image 14, Image 20, Image 26, Image 27 |
|    The student does something without a connection (join, leave, accept, send a request, report) | The action is saved in a queue and the button says "Pendiente de enviar". | Image 15, Image 16, Image 21, Image 22, Image 28, Image 29 |
|    The student taps the same action many times | Only one action stays in the queue, so it is sent once. | Image 16, Image 21, Image 22, Image 29 |
|    The connection comes back | Each screen reloads by itself and the queue is sent in order. The student does not have to do anything. | Image 23, Image 30, Image 31 |
|    There is nothing saved and no connection | The screen shows its own message, with a retry button when it makes sense. We never show the text of an error. | Image 17 |
|    The student fills the registration without a connection | The form shows a banner, Create Account is off and what the student typed is kept, even if the app closes. | Image 37, Image 38 |
|    The student leaves the schedule setup for later or the Google import has no connection | The setup can be left with "Continuar más tarde". The import says it needs a connection and offers Reintentar when it returns. | Image 42, Image 43, Image 47, Image 48 |

**Strategy**

**Diagram file:** s3-eventual-connectivity-read-path.drawio · **Page:** 1. How a screen shows its data · **PNG filename:** s3-eventual-connectivity-read-path.png

![How a screen shows its data](images/s3-eventual-connectivity-read-path.png)

**Diagram file:** s3-eventual-connectivity-write-path.drawio · **Page:** 2. How an action is saved and sent · **PNG filename:** s3-eventual-connectivity-write-path.png

![How an action is saved and sent](images/s3-eventual-connectivity-write-path.png)

**Rationale:** We decided what happens in each screen instead of showing one message for the whole app. To show data we use network falling back to cache, cache then network and cache falling back to network, and we save every good answer from the network. To keep what the student does without a connection we use a queue saved in SQLite, so nothing is lost if the app closes. We chose this because on campus the signal comes and goes and our data is small. We did not use network only for everything because the app would be empty or frozen every time the signal drops, and we did not keep the actions in memory because they would be lost if the app closed.

The shared base, built by Sofía, is a service that checks the connection for real (wifi alone is not enough, so it also sends a small request to our API, with a limit of 4 seconds), a banner for each screen and the queue. The queue keeps one action per unique key (so nine taps send one action), sends the oldest first, counts "already done" (409) as sent and deletes what the back refuses for good. Every load also has a time limit, between 8 and 20 seconds depending on the screen (8 on the schedule and the tables, 15 on login and Google, 20 on friends and match), so nothing loads forever.

#### 3.1.5 Sofía Morato: 8 screens

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Open the app | welcome | **Works locally** | It works the same. With a saved session the student goes in. Without one, a banner says "Sin conexión: podrás crear tu cuenta o entrar cuando vuelva internet". | Image 5 |
| Give location permission | location permission | **Works locally** | The permission is a phone setting, so it works. A banner says "Tu edificio se calculará cuando vuelva la conexión". | Image 6 |
| See my schedule | schedule | **Network falling back to cache** | Classes and gaps come from SQLite with "Sin conexión · mostrando tu último horario" and the time of the last update. The reminders keep working. | Image 7 |
| See the Open Tables | Open Tables | **Network falling back to cache** | The saved list is shown and the Join button is off ("Necesitas conexión para unirte"). The location banner shows "Último edificio: ML · hace N min" and sends no location. | Image 8, Image 9 |
| See my Open Tables | my Open Tables | **Network falling back to cache** | My saved tables, with "Sin conexión · mostrando tus mesas guardadas". | Image 10 |
| Create an Open Table | create Open Table | **Cache falling back to network** (catalogs) | Activities and buildings come from saved files, and the network is asked only if the files are older than 24 hours. The student can fill the whole wizard. Publish is off with "Publicar necesita conexión; no perderás lo que llenaste". | Image 11 |
| Leave the wizard | create Open Table | **Pending actions queue** | The abandonment report is queued once. The app opening is also queued, without a key, because every opening is a different event. | Image 12, Image 13 |
| See one table | table detail | **Network falling back to cache** | The detail comes from memory, then SQLite, then the network. Banner "Sin conexión · mostrando el último detalle guardado". If the table was never saved: "Sin conexión y aún no tenemos esta mesa guardada". | Image 14 |
| Join or leave a table | table detail | **Pending actions queue** | The action is queued, the button says "Pendiente de enviar" and the student can cancel it ("Cancelar solicitud"). When it is sent, the screen reloads and warns if the back refused it. | Image 15, Image 16 |
| See recommendations | recommendations | **Cache then network** | The last answer is shown right away from Hive and updated if there is a connection. With nothing saved: "Sin conexión y aún no tenemos recomendaciones guardadas". | Image 17 |

**Evidence**

**Open the app: welcome**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE1.jpeg"><img src="images/s3-sofia-SE1.jpeg" width="300"></a><br><sub><b>Image 5</b>: Welcome without connection</sub></td></tr></table>

**Give location permission: location permission**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE2.jpeg"><img src="images/s3-sofia-SE2.jpeg" width="300"></a><br><sub><b>Image 6</b>: Location permission without connection</sub></td></tr></table>

**See my schedule: schedule**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE3.jpeg"><img src="images/s3-sofia-SE3.jpeg" width="300"></a><br><sub><b>Image 7</b>: Schedule without connection: banner with the saved schedule (there were no classes that day)</sub></td></tr></table>

**See the Open Tables: Open Tables**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE4a.jpeg"><img src="images/s3-sofia-SE4a.jpeg" width="300"></a><br><sub><b>Image 8</b>: Open Tables without connection, Join disabled</sub></td><td align="center" valign="top"><a href="images/s3-sofia-SE4b-SC6.jpeg"><img src="images/s3-sofia-SE4b-SC6.jpeg" width="300"></a><br><sub><b>Image 9</b>: Open Tables without connection: last building and avatars shown from the cache</sub></td></tr></table>

**See my Open Tables: my Open Tables**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE5.jpeg"><img src="images/s3-sofia-SE5.jpeg" width="300"></a><br><sub><b>Image 10</b>: My Open Tables without connection</sub></td></tr></table>

**Create an Open Table: create Open Table**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE6.jpeg"><img src="images/s3-sofia-SE6.jpeg" width="300"></a><br><sub><b>Image 11</b>: Creating a table without connection, Publish disabled</sub></td></tr></table>

**Leave the wizard: create Open Table**

<p><a href="images/s3-sofia-SE10.png"><img src="images/s3-sofia-SE10.png" width="850"></a><br><sub><b>Image 12</b>: Abandonment in the outbox: in airplane mode I completed 2 steps and went back, and it stays in the queue</sub></p>

<p><a href="images/s3-sofia-SE11.png"><img src="images/s3-sofia-SE11.png" width="850"></a><br><sub><b>Image 13</b>: app_session in the outbox: when there is internet again these rows disappear and the action is done</sub></p>

**See one table: table detail**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE7.jpeg"><img src="images/s3-sofia-SE7.jpeg" width="300"></a><br><sub><b>Image 14</b>: Table detail without connection</sub></td></tr></table>

**Join or leave a table: table detail**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE9a.jpeg"><img src="images/s3-sofia-SE9a.jpeg" width="300"></a><br><sub><b>Image 15</b>: Joining a table without connection: Pendiente de enviar</sub></td></tr></table>

<p><a href="images/s3-sofia-SE9b.png"><img src="images/s3-sofia-SE9b.png" width="850"></a><br><sub><b>Image 16</b>: Outbox with one single row open_table_join after tapping Join</sub></p>

**See recommendations: recommendations**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE13.jpeg"><img src="images/s3-sofia-SE13.jpeg" width="300"></a><br><sub><b>Image 17</b>: Recommendations without connection: the favorite building comes from Hive</sub></td></tr></table>

**Rationale:** For the schedule and the tables we want fresh data when the network answers, but a student with a bad signal still needs the last data. The catalogs almost never change, so we ask the network only after 24 hours. What the student did (join, leave, report) goes to the queue so it is not lost.

#### 3.1.6 Joel Niño: 9 screens and the Open Table photo

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Log in | login | **Network only** | Logging in needs the back. A banner says "Necesitas conexión para iniciar sesión" and the Reintentar button checks the connection. It stops after 15 seconds. | Image 18 |
| Use the main screen | main | **Paused check** | The tabs work and the app opens the last tab used. The check for notifications (every 10 seconds) is paused and starts again when the connection returns. The notifications come from SQLite. | Image 19 |
| See friends | friends | **Network falling back to cache** + **Pending actions queue** | Friends and requests come from SQLite ("Sin conexión · mostrando tus amigos guardados"). The search is off. Sending, accepting or rejecting a request goes to the queue and the button says "Pendiente de enviar". | Image 20, Image 21, Image 22, Image 23 |
| See my match | match | **Network falling back to cache** | The active gap and the match come from saved data. The button says "Buscar un match necesita conexión". | Image 19, Image 24 |
| Search for a match | searching match | **Cancel and retry** | If the connection is lost during the search, it stops with "Se perdió la conexión durante la búsqueda" and a Reintentar button. | Image 25, Image 26 |
| Wait for an answer | waiting | **Paused check** | The check (every 3 seconds) is paused. The banner says "Sin conexión · revisión en pausa" and the last saved state stays. | Image 27 |
| Receive an invitation | match invitation | **Network falling back to cache** + **Pending actions queue** | The saved invitation opens. Accepting or declining goes to the queue and the button says "Pendiente de enviar". | Image 28, Image 29, Image 30, Image 31 |
| See "It's a match" | it's a match | **Network falling back to cache** | The saved match is shown, read only, with "Actualizar necesita conexión". | Image 32, Image 33 |
| Connect Google | connect Google | **Network only** | The button is off with "Conectar Google necesita conexión", because the sign in happens on Google. | Image 34 |
| Take the table photo | create Open Table (photo only) | **Local file** | The photo is copied to a saved folder, so if the app closes or there is no connection, the wizard gets it back. Publish stays off without a connection, and the photo waits in that folder until the table can be published. | Image 35, Image 36 |

**Evidence**

**Log in: login**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E1.jpeg"><img src="images/s3-joel-E1.jpeg" width="300"></a><br><sub><b>Image 18</b>: Login in airplane mode: banner and Reintentar button</sub></td></tr></table>

**Use the main screen: main**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E3-E9.jpeg"><img src="images/s3-joel-E3-E9.jpeg" width="300"></a><br><sub><b>Image 19</b>: Main screen and Match screen in airplane mode: both banners and "Buscar un match necesita conexión"</sub></td></tr></table>

**See friends: friends**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E5.jpeg"><img src="images/s3-joel-E5.jpeg" width="300"></a><br><sub><b>Image 20</b>: Friends without connection: saved friends and search disabled</sub></td><td align="center" valign="top"><a href="images/s3-joel-E6.png"><img src="images/s3-joel-E6.png" width="300"></a><br><sub><b>Image 21</b>: Pendiente de enviar after tapping accept several times</sub></td></tr></table>

<p><a href="images/s3-joel-E7.jpeg"><img src="images/s3-joel-E7.jpeg" width="850"></a><br><sub><b>Image 22</b>: Outbox with one single row</sub></p>

<p><a href="images/s3-joel-E8.jpeg"><img src="images/s3-joel-E8.jpeg" width="850"></a><br><sub><b>Image 23</b>: Internet back: outbox empty and the list updated</sub></p>

**See my match: match**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E3-E9.jpeg"><img src="images/s3-joel-E3-E9.jpeg" width="300"></a><br><sub><b>Image 19</b>: Main screen and Match screen in airplane mode: both banners and "Buscar un match necesita conexión" (same image as in "Use the main screen")</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-M1-match.jpeg"><img src="images/s3-joel-M1-match.jpeg" width="300"></a><br><sub><b>Image 24</b>: Match tab in airplane mode: saved gap, MATCH off and Buscar un match necesita conexión</sub></td></tr></table>

**Search for a match: searching match**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E10.jpeg"><img src="images/s3-joel-E10.jpeg" width="300"></a><br><sub><b>Image 25</b>: Search interrupted: Se perdió la conexión durante la búsqueda, with Reintentar</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-M2b-retry.jpeg"><img src="images/s3-joel-M2b-retry.jpeg" width="300"></a><br><sub><b>Image 26</b>: Reintentar without a connection: the short notice Sigues sin conexión</sub></td></tr></table>

**Wait for an answer: waiting**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E11.jpeg"><img src="images/s3-joel-E11.jpeg" width="300"></a><br><sub><b>Image 27</b>: Waiting for a response without a connection: Sin conexión · revisión en pausa and the last saved state</sub></td></tr></table>

**Receive an invitation: match invitation**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E12.jpeg"><img src="images/s3-joel-E12.jpeg" width="300"></a><br><sub><b>Image 28</b>: Saved invitation: Accept pressed offline, Pendiente de enviar</sub></td></tr></table>

<p><a href="images/s3-joel-E13.jpeg"><img src="images/s3-joel-E13.jpeg" width="850"></a><br><sub><b>Image 29</b>: Outbox: one single match_invitation_accept row</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E14a.jpeg"><img src="images/s3-joel-E14a.jpeg" width="300"></a><br><sub><b>Image 30</b>: Internet back: the invitation shows as already answered (accepted)</sub></td></tr></table>

<p><a href="images/s3-joel-E14b.jpeg"><img src="images/s3-joel-E14b.jpeg" width="850"></a><br><sub><b>Image 31</b>: Internet back: the outbox is empty</sub></p>

**See "It's a match": it's a match**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E15.png"><img src="images/s3-joel-E15.png" width="300"></a><br><sub><b>Image 32</b>: It's a match without connection, read only</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E15b.jpeg"><img src="images/s3-joel-E15b.jpeg" width="300"></a><br><sub><b>Image 33</b>: It's a match offline: saved match with Aceptado and Actualizar necesita conexión</sub></td></tr></table>

**Connect Google: connect Google**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E16.jpeg"><img src="images/s3-joel-E16.jpeg" width="300"></a><br><sub><b>Image 34</b>: Connect Google disabled (reached from the schedule setup in the registration)</sub></td></tr></table>

**Take the table photo: create Open Table (photo only)**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-E17a.jpeg"><img src="images/s3-joel-E17a.jpeg" width="300"></a><br><sub><b>Image 35</b>: The table is created with internet and the photo is taken</sub></td><td align="center" valign="top"><a href="images/s3-joel-E17b.jpeg"><img src="images/s3-joel-E17b.jpeg" width="300"></a><br><sub><b>Image 36</b>: Internet off and the app closed: the data is still saved</sub></td></tr></table>

**Rationale:** Login and Google need the back, so we explain it and offer a retry. The checks that repeat stop without a connection so they do not waste battery, and the other screens show what is saved. Accept and reject of the same request share one key, so there is only one decision per request.

#### 3.1.7 Miguel Cabrera: 5 screens

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Create an account | register | **Network only** | A banner says "Necesitas conexión para crear tu cuenta; no perderás lo que escribiste", Create Account is off and there is a Reintentar button. What the student typed is kept in a draft, so it is back if the app closes. | Image 37, Image 38 |
| Choose interests | interests | **Cache falling back to network** | The catalog comes from memory or SQLite, and the network is asked only when nothing is saved. With the list on the screen, a banner says "Sin conexión · tus intereses se guardarán cuando vuelva" and the list stays. With nothing saved: "Sin conexión y aún no tenemos el catálogo de intereses; se cargará cuando vuelva la conexión". | Image 39 |
| Save the interests | interests | **Pending actions queue** | The notice "Tus intereses se guardarán cuando vuelva la conexión" appears, Continue says "Pendiente de enviar" and "Seguir al siguiente paso" shows. Only one action stays in the queue, and a new selection replaces the pending one. When the connection returns the row disappears and the interests are marked as sent. | Image 39, Image 40, Image 41, Image 45, Image 46 |
| Set up the schedule | schedule setup | **Works locally** | A banner says "Sin conexión · puedes importar tu horario más tarde", the Google card is off with "Conectar Google necesita conexión" and "Continuar más tarde" saves the step and opens the app. | Image 42, Image 43, Image 44 |
| Import from Google | Google import | **Network only** | A banner says "Sin conexión · no se puede importar tu horario", the title says "Importar tu horario necesita conexión" and the date of the last import is shown. Reintentar is off and turns on when the connection returns. | Image 47, Image 48 |
| Connect with the candidate | match found | **Works locally** + **Pending actions queue** | The candidate is already on the phone, so the screen opens. Connect Now says "Se enviará cuando vuelva la conexión" and the button says "Pendiente de enviar". One single row stays in the queue. When the connection returns the row disappears and the button says "Solicitud enviada". | Image 49, Image 50, Image 51, Image 52 |

**Evidence**

**Create an account: register**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC1.jpeg"><img src="images/s3-miguel-MC1.jpeg" width="300"></a><br><sub><b>Image 37</b>: Register without connection: banner, Create Account off and Reintentar, with the form filled</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC2.jpeg"><img src="images/s3-miguel-MC2.jpeg" width="300"></a><br><sub><b>Image 38</b>: The app was closed and opened again in airplane mode: the form comes back with what the student typed</sub></td></tr></table>

**Choose and save interests: interests**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC4.jpeg"><img src="images/s3-miguel-MC4.jpeg" width="300"></a><br><sub><b>Image 39</b>: Interests without connection: the list stays, Continue says Pendiente de enviar and Seguir al siguiente paso appears</sub></td></tr></table>

<p><a href="images/s3-miguel-MC5.png"><img src="images/s3-miguel-MC5.png" width="850"></a><br><sub><b>Image 40</b>: Outbox with one single row (user_interests_save)</sub></p>

<p><a href="images/s3-miguel-MC6.png"><img src="images/s3-miguel-MC6.png" width="850"></a><br><sub><b>Image 41</b>: Outbox after changing the selection and tapping Continue again: still one row, with the new interest ids in body</sub></p>

**Set up the schedule: schedule setup**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC8.jpeg"><img src="images/s3-miguel-MC8.jpeg" width="300"></a><br><sub><b>Image 42</b>: Schedule setup without connection: Google card off and Continuar más tarde</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC9a.jpeg"><img src="images/s3-miguel-MC9a.jpeg" width="300"></a><br><sub><b>Image 43</b>: After Continuar más tarde the student enters the app</sub></td></tr></table>

<p><a href="images/s3-miguel-MC9b.png"><img src="images/s3-miguel-MC9b.png" width="850"></a><br><sub><b>Image 44</b>: Preferences: onboarding_step is done</sub></p>

**Internet back: interests**

<p><a href="images/s3-miguel-MC7a.png"><img src="images/s3-miguel-MC7a.png" width="850"></a><br><sub><b>Image 45</b>: Internet back: the outbox is empty</sub></p>

<p><a href="images/s3-miguel-MC7b.png"><img src="images/s3-miguel-MC7b.png" width="850"></a><br><sub><b>Image 46</b>: Table user_interests: one row for each chosen interest, all with synced = 1</sub></p>

**Import from Google: Google import**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC10.jpeg"><img src="images/s3-miguel-MC10.jpeg" width="300"></a><br><sub><b>Image 47</b>: Google import without connection: banner, title, last import and Reintentar off</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC11a.jpeg"><img src="images/s3-miguel-MC11a.jpeg" width="300"></a><br><sub><b>Image 48</b>: Internet back: Reintentar is on</sub></td></tr></table>

**Connect with the candidate: match found**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC12.jpeg"><img src="images/s3-miguel-MC12.jpeg" width="300"></a><br><sub><b>Image 49</b>: Candidate without connection: banner and Pendiente de enviar</sub></td></tr></table>

<p><a href="images/s3-miguel-MC13.png"><img src="images/s3-miguel-MC13.png" width="850"></a><br><sub><b>Image 50</b>: Outbox: one single match_connect row</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MC14a.jpeg"><img src="images/s3-miguel-MC14a.jpeg" width="300"></a><br><sub><b>Image 51</b>: Internet back: the button says Solicitud enviada</sub></td></tr></table>

<p><a href="images/s3-miguel-MC14b.png"><img src="images/s3-miguel-MC14b.png" width="850"></a><br><sub><b>Image 52</b>: Internet back: the outbox is empty</sub></p>

**Rationale:** Creating the account and importing from Google need the back and Google, so we explain it and offer a retry, and the register form keeps what the student typed. The catalog almost never changes, so we use the saved one and ask the network only when nothing is saved. The interests and the match request go to the queue with one key each, so many taps send one action and the last selection replaces the pending one.

### 3.2 Kotlin

#### 3.2.1 Daniela Martínez: network monitor

<!-- Owner: Daniela Martínez -->

NetworkMonitor (foundation/NetworkMonitor.kt) registers a ConnectivityManager.NetworkCallback when the app opens. A network only counts as online when Android marks it with INTERNET and VALIDATED, so a Wi-Fi without internet (for example a captive portal) counts as offline. The monitor keeps the set of validated networks and publishes the state in a StateFlow: online while at least one is left. Connectivity (foundation/NetworkStatus.kt) is the single place where the screens read that state: Connectivity.isOnline() in the code that sends requests, and rememberOnline() in Compose, so a screen redraws by itself when the connection changes. AppStage puts the OfflineBanner on top of every screen.

| Scenario | Screen | Strategy | Behavior without a connection | Evidence |
|---|---|---|---|---|
| Lose the connection | OfflineBanner | Inform | A dark banner appears on top of every screen, over the status bar, with "No connection · showing saved data". It does not block anything: each screen decides what it shows and what it disables. | <img src="images/sprint3-network-monitor-01-offline-banner.png" width="180"> |
| The connection returns | OfflineBanner | Inform | The banner turns green and says "Back online". It only appears if the connection had been lost before, so it does not show when the app opens with a connection. | <img src="images/sprint3-network-monitor-02-back-online.png" width="180"> <img src="images/sprint3-network-monitor-04-back-online-landing.png" width="180"> |
| Two seconds after the connection returns | OfflineBanner | Inform | After 2 seconds (BACK_ONLINE_MS) the banner closes with an animation and the screen goes back to normal. | <img src="images/sprint3-network-monitor-03-banner-hidden-after-2s.png" width="180"> |
| See the schedule | TimetableTab | Saved data | Shows the classes and GAPs saved in Room first, then updates them from the network. If the request fails, the saved schedule stays on screen and the error only appears when nothing is saved. When the student comes back to the tab it reloads without clearing what is shown. | <img src="images/sprint3-network-monitor-01-offline-banner.png" width="180"> |

**Rationale:** The banner only informs, because blocking the whole app would hide data that is already saved and can be used without a connection. With one global banner the student always knows the state of the connection, and each screen only has to explain what changes on it (with OfflineNote). The "Back online" message lasts 2 seconds: long enough to read it and short enough not to take space when it is no longer needed. The schedule shows what is saved in Room first and then updates it, so the student can check their classes and gaps between classes even without internet.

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

#### 3.2.3 Pending actions queue

**Diagram file:** [pending-actions-queue.drawio](https://github.com/user-attachments/files/34082002/pending-actions-queue.drawio) · **Page:** Pending actions queue · **PNG filename:** pending-actions-queue.png

![Pending actions queue](images/pending-actions-queue.png)

How the queue behaves in the code:

- The worker sends the actions in the order they were created and stops at the first one that must be retried, so a join never arrives before the creation of the same table.
- Each row of pending_actions stores the type, the JSON payload, the number of attempts, the creation date, the last error and the memberId.

**Why Room and WorkManager.** A pending action has to survive the student closing the app or restarting the phone, so it cannot live only in memory. It goes in the pending_actions table of the same Room database that already stores the student's data, with its memberId, so two accounts on the same phone do not send each other's actions. WorkManager runs OutboxWorker only when there is network (NetworkType.CONNECTED), also when the app is closed, and retries with an exponential backoff that starts at 30 seconds. With APPEND_OR_REPLACE, an action queued while the worker is sending is chained behind it instead of waiting for the next retry.

**Why the order is kept.** Some actions depend on the ones before them: a student can create an Open Table offline and then join another, or pick interests and then change them. If the worker skipped an action that failed and sent the next one, the backend could receive them in a different order than the student made them. That is why it stops at the first action that must be retried and tries again from there.

**Why a 4xx is discarded.** A 4xx (except 401, 403, 408 and 429) means the backend read the request and rejected it: invalid data, a full table or a join that already exists. Sending it again gives the same answer, and since the queue keeps the order, that action would block everything behind it forever. So it is removed and its photo, if it had one, is deleted. Network errors, 401/403 (expired session), 408, 429 and 5xx are temporary, so they are retried, up to 8 attempts. Issue #36 showed why this matters: the drop-off report went to a wrong path, the backend answered 500 instead of 404 and the queue got stuck until #39 fixed the path.

---

## 4. Local Storage

### 4.1 Flutter

#### 4.1.1 Storage by person

| Storage | Sofía Morato | Joel Niño | Miguel Cabrera |
|---|---|---|---|
| **SQLite** | Classes, gaps, lists of Open Tables, table detail | Friends, friend requests, notifications, matches | Catalog of interests, interests of the user, candidates seen |
| **Hive** | Last recommendation of each user | Profile of the user and their gaps | Draft of the register form |
| **File** | Catalogs of activities and buildings (JSON) | Photo of the table | Result of the last Google import (JSON) |
| **SharedPreferences** | Last building, reminders switch | Last tab, path of the pending photo, favorite activity | Step of the onboarding |

#### 4.1.2 What each storage is

| Storage | What it is | We use it for |
|---|---|---|
| **SQLite** | A database on the phone with tables and queries. | Lists that we filter by user and replace as a whole. |
| **Hive** | A key-value database (NoSQL): one complete object for each key. | One object that we read by its key. |
| **File** | A file in a private folder of the app. | JSON and big files like photos. |
| **SharedPreferences** | Key-value pairs for small values. In the class: URLs, settings and paths. | One small value. |

To choose, we used the questions from the class. How much space? Our data is small. Private to the app? Yes. How reliable? We need it without a connection, so it must be local. What kind of data? Lists, one object, files or one value. Persistent or temporary? Persistent, except the photo, which we delete when the table is published. We did not use remote storage because it cannot be used without a connection.

#### 4.1.3 Why we chose each storage

| Who | Storage | Where | Why |
|---|---|---|---|
| Sofía | **SQLite** | Classes, gaps, lists and detail of tables | They are lists per user that are replaced as a whole with each answer, and the detail is looked up by id. |
| Sofía | **Hive** | Last recommendation | It is one complete object read by key and shown right away. |
| Sofía | **File** | Catalogs | They are JSON that almost never changes, and we use them for 24 hours. |
| Sofía | **SharedPreferences** | Last building, reminders switch | They are small single values. |
| Joel | **SQLite** | Friends, requests, notifications, matches | They are lists filtered by user. Each row keeps the object as JSON plus the columns we filter by, because the objects are nested. |
| Joel | **Hive** | Profile and gaps | Each one is an object read by key. With the gaps saved, Match knows the active gap without a connection. |
| Joel | **File** | Photo of the table | It is a big file, and we delete it when the table is published. |
| Joel | **SharedPreferences** | Last tab, path of the photo, favorite activity | They are small values. The favorite activity lets the wizard preselect it without a connection. |
| Miguel | **SQLite** | Catalog of interests, interests of the user, candidates seen | They are lists. The catalog is replaced as a whole with each answer. The interests of the user keep a flag (synced) that says if the back already has them. The candidate is saved with the id of its match. |
| Miguel | **Hive** | Draft of the register form | It is one object read by key (name, email, career and semester). The password is never saved, and the draft is deleted when the account is created. |
| Miguel | **File** | Result of the last Google import | It is a small JSON (date, success and message) that shows how the last import ended, even if it failed. |
| Miguel | **SharedPreferences** | Step of the onboarding | It is one small value, so the app knows where the student stopped. |

#### 4.1.4 General design

We use one SQLite database for the whole app. Each of us adds our own tables in one line, and they are created when the database opens, so we never needed migrations. Every row keeps the time it was saved.

**Rationale:** We use SQLite for lists we filter by user and replace as a whole, Hive for one complete object read by its key, files for JSON and big files like photos, and SharedPreferences for one small value. We save only after the network answered well, and saving never blocks the screen. We did not use only SharedPreferences because lists need to be filtered and replaced in a transaction, and we did not use only SQLite because one object read by its key (a recommendation, a profile) does not need tables or queries.

#### 4.1.5 Sofía Morato

| Data | Storage | Why | Evidence |
|---|---|---|---|
| Classes and gaps | **SQLite** | They are lists per user, replaced as a whole with each answer. | Image 53, Image 54 |
| Lists of Open Tables (all and mine) | **SQLite** | One table can be in both lists, so each list is saved and replaced on its own. | Image 55, Image 56 |
| Table detail and participants | **SQLite** | We look it up by id when the memory cache has nothing. | Image 57 |
| Last recommendation of each user | **Hive** | It is one complete object read by key, and it is shown right away. | Image 58 |
| Catalogs of activities and buildings (JSON) | **File** | They are JSON that almost never changes, so we use them for 24 hours. | Image 59 |
| Last building and the reminders switch | **SharedPreferences** | They are tiny values. | — |
|     Tests of the DAOs | | We tested that each list is replaced and read back, that "all" and "mine" are independent and that logout removes only that user's data. | Image 60 |
|     Code analysis | | We ran flutter analyze on the whole app: no errors and no warnings. | Image 61 |

**Evidence**

**Classes and gaps**

<p><a href="images/s3-sofia-S2.png"><img src="images/s3-sofia-S2.png" width="850"></a><br><sub><b>Image 53</b>: Table class_blocks with its rows and saved_at</sub></p>

<p><a href="images/s3-sofia-S3.png"><img src="images/s3-sofia-S3.png" width="850"></a><br><sub><b>Image 54</b>: Table gaps with its rows and saved_at</sub></p>

**Lists of Open Tables (all and mine)**

<p><a href="images/s3-sofia-S4.png"><img src="images/s3-sofia-S4.png" width="850"></a><br><sub><b>Image 55</b>: Table open_tables_cache, list ALL</sub></p>

<p><a href="images/s3-sofia-S5.png"><img src="images/s3-sofia-S5.png" width="850"></a><br><sub><b>Image 56</b>: Table open_tables_cache, list MINE</sub></p>

**Table detail and participants**

<p><a href="images/s3-sofia-S6.png"><img src="images/s3-sofia-S6.png" width="850"></a><br><sub><b>Image 57</b>: Table open_table_details</sub></p>

**Last recommendation of each user**

<p><a href="images/s3-sofia-S7.png"><img src="images/s3-sofia-S7.png" width="850"></a><br><sub><b>Image 58</b>: Hive: sofia_recommendations, the last recommendation of each user</sub></p>

**Catalogs of activities and buildings (JSON)**

<p><a href="images/s3-sofia-S8.png"><img src="images/s3-sofia-S8.png" width="850"></a><br><sub><b>Image 59</b>: Catalogs activities.json and buildings.json saved on the phone</sub></p>

**Tests of the DAOs**

<p><a href="images/s3-sofia-S1a.png"><img src="images/s3-sofia-S1a.png" width="850"></a><br><sub><b>Image 60</b>: Test of the DAOs (sofia_dao_test.dart): all 6 tests pass</sub></p>

On logout we delete what was saved for that user, so the next person on the phone does not see it. The catalogs stay because they are the same for everyone.

**Code analysis**

<p><a href="images/s3-analyze.png"><img src="images/s3-analyze.png" width="850"></a><br><sub><b>Image 61</b>: flutter analyze: no errors and no warnings (46 info messages about withOpacity, only the last ones are shown)</sub></p>

#### 4.1.6 Joel Niño

| Data | Storage | Why | Evidence |
|---|---|---|---|
| Friends, friend requests, notifications and matches | **SQLite** | They are lists filtered by user. Each row keeps the whole object as JSON plus the columns we filter by, because the objects are nested. One shared class serves the four tables. | Image 62, Image 63, Image 64, Image 65 |
| Profile of the user and their gaps | **Hive** | Each is one object read by key. With the gaps saved, the Match tab knows the active gap without a connection. | Image 66 |
| Photo of the table | **File** | A photo is a big file, and the camera leaves it in a temporary folder that the phone can clean. We delete it when the table is published. | Image 67, Image 68, Image 69, Image 70, Image 71 |
| Last tab, path of the pending photo and favorite activity | **SharedPreferences** | They are small single values. The favorite activity lets the wizard preselect it without a connection. | Image 72, Image 73, Image 74 |
|     Tests of the DAOs | | We tested that each list keeps only the rows of its user, with the nested data, the read flag of the notifications and the gap of the match. | Image 75 |
|     Code analysis | | Same analysis of the whole app: no errors and no warnings. | Image 61 |

**Evidence**

**Friends, friend requests, notifications and matches**

<p><a href="images/s3-joel-4a.jpeg"><img src="images/s3-joel-4a.jpeg" width="850"></a><br><sub><b>Image 62</b>: Table friends with user_id and saved_at</sub></p>

<p><a href="images/s3-joel-4b.jpeg"><img src="images/s3-joel-4b.jpeg" width="850"></a><br><sub><b>Image 63</b>: Table friend_requests with rows</sub></p>

<p><a href="images/s3-joel-5.jpeg"><img src="images/s3-joel-5.jpeg" width="850"></a><br><sub><b>Image 64</b>: Table notifications with is_read</sub></p>

<p><a href="images/s3-joel-6.jpeg"><img src="images/s3-joel-6.jpeg" width="850"></a><br><sub><b>Image 65</b>: Table matches with gap_id (filled when an invitation is received or accepted, or when Match is opened inside an active gap)</sub></p>

**Profile of the user and their gaps**

<p><a href="images/s3-joel-3.jpeg"><img src="images/s3-joel-3.jpeg" width="850"></a><br><sub><b>Image 66</b>: Hive: profile_id with the profile of the user</sub></p>

**Photo of the table**

<p><a href="images/s3-joel-8a-1.jpeg"><img src="images/s3-joel-8a-1.jpeg" width="850"></a><br><sub><b>Image 67</b>: File in pending_photos/</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-8a-2.jpeg"><img src="images/s3-joel-8a-2.jpeg" width="300"></a><br><sub><b>Image 68</b>: The photo taken in the wizard, seen on the phone</sub></td></tr></table>

<p><a href="images/s3-joel-8c.jpeg"><img src="images/s3-joel-8c.jpeg" width="850"></a><br><sub><b>Image 69</b>: The saved photo opened (the real image)</sub></p>

<p><a href="images/s3-joel-9a-1.jpeg"><img src="images/s3-joel-9a-1.jpeg" width="850"></a><br><sub><b>Image 70</b>: pending_photos/ empty after publishing the table</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-joel-9a-2.jpeg"><img src="images/s3-joel-9a-2.jpeg" width="300"></a><br><sub><b>Image 71</b>: The published table with its photo, in My Open Tables</sub></td></tr></table>

**Last tab, path of the pending photo and favorite activity**

<p><a href="images/s3-joel-7a.jpeg"><img src="images/s3-joel-7a.jpeg" width="850"></a><br><sub><b>Image 72</b>: main_last_tab with value 2 and then value 1 after changing tab</sub></p>

<p><a href="images/s3-joel-8b.jpeg"><img src="images/s3-joel-8b.jpeg" width="850"></a><br><sub><b>Image 73</b>: Path of the pending photo in the preferences</sub></p>

<p><a href="images/s3-joel-9b.jpeg"><img src="images/s3-joel-9b.jpeg" width="850"></a><br><sub><b>Image 74</b>: Preferences without the photo path after publishing</sub></p>

**Tests of the DAOs**

<p><a href="images/s3-joel-1a.png"><img src="images/s3-joel-1a.png" width="850"></a><br><sub><b>Image 75</b>: Tests of the DAOs: the 4 tests pass</sub></p>

**Code analysis**

<p><a href="images/s3-analyze.png"><img src="images/s3-analyze.png" width="850"></a><br><sub><b>Image 61</b>: flutter analyze: no errors and no warnings (46 info messages about withOpacity, only the last ones are shown) (same image as in Sofía's code analysis)</sub></p>

#### 4.1.7 Miguel Cabrera

| Data | Storage | Why | Evidence |
|---|---|---|---|
| Catalog of interests | **SQLite** | It is a list replaced as a whole with each answer. It is read before asking the network. | Image 79, Image 80 |
| Interests chosen by the user | **SQLite** | One row for each interest, with a flag (synced) that is 0 while the choice waits in the queue and 1 when the back received it. | Image 81, Image 82 |
| Candidates seen | **SQLite** | The candidate shown is saved with the id of the match that was created, so it can be read later without asking the back. | Image 85, Image 86 |
| Draft of the register form | **Hive** | It is one object read by key. It has the name, email, career and semester, and never the password. It is deleted when the account is created. | Image 76, Image 77, Image 78 |
| Result of the last Google import | **File** | It is a small JSON in a folder of the app (imports/last_google_import.json) with the date, if it worked and the message. It is saved whether the import worked or failed. | Image 83, Image 84 |
| Step of the onboarding | **SharedPreferences** | It is one small value (onboarding_step: register, interests, schedule_setup, done). | Image 87, Image 88, Image 89, Image 90 |
|     Tests | | We tested the tables, the draft, the file of the import, the step of the onboarding and that the catalog is processed and shown. | Image 91 |
|     Code analysis | | Same analysis of the whole app: no errors and no warnings. | Image 92 |

**Evidence**

**Draft of the register form**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9a.jpeg"><img src="images/s3-miguel-MS9a.jpeg" width="300"></a><br><sub><b>Image 76</b>: Register form filled (the password is typed but not saved)</sub></td></tr></table>

<p><a href="images/s3-miguel-MS2.png"><img src="images/s3-miguel-MS2.png" width="850"></a><br><sub><b>Image 77</b>: Hive: miguel_register_draft with name, email, career, semester and saved_at, and no password field</sub></p>

<p><a href="images/s3-miguel-MS3.png"><img src="images/s3-miguel-MS3.png" width="850"></a><br><sub><b>Image 78</b>: Hive after creating the account: the draft is deleted (no name or email)</sub></p>

**Catalog of interests**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9b.jpeg"><img src="images/s3-miguel-MS9b.jpeg" width="300"></a><br><sub><b>Image 79</b>: Interests screen with the catalog loaded</sub></td></tr></table>

<p><a href="images/s3-miguel-MS4.png"><img src="images/s3-miguel-MS4.png" width="850"></a><br><sub><b>Image 80</b>: Table interests_catalog with its rows and saved_at</sub></p>

**Interests chosen by the user**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9c.jpeg"><img src="images/s3-miguel-MS9c.jpeg" width="300"></a><br><sub><b>Image 81</b>: Schedule setup, reached after saving the interests with internet</sub></td></tr></table>

<p><a href="images/s3-miguel-MS5.png"><img src="images/s3-miguel-MS5.png" width="850"></a><br><sub><b>Image 82</b>: Table user_interests: one row for each chosen interest, all with synced = 1</sub></p>

**Result of the last Google import**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9d.jpeg"><img src="images/s3-miguel-MS9d.jpeg" width="300"></a><br><sub><b>Image 83</b>: Google import screen</sub></td></tr></table>

<p><a href="images/s3-miguel-MS7.png"><img src="images/s3-miguel-MS7.png" width="850"></a><br><sub><b>Image 84</b>: last_google_import.json with date, success and message (it is saved whether the import worked or failed)</sub></p>

**Candidates seen**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MS9e.jpeg"><img src="images/s3-miguel-MS9e.jpeg" width="300"></a><br><sub><b>Image 85</b>: Candidate found, before pressing Connect Now</sub></td></tr></table>

<p><a href="images/s3-miguel-MS8.png"><img src="images/s3-miguel-MS8.png" width="850"></a><br><sub><b>Image 86</b>: Table seen_candidates with the match_id of the created match</sub></p>

**Step of the onboarding**

<p><a href="images/s3-miguel-MS6a.png"><img src="images/s3-miguel-MS6a.png" width="850"></a><br><sub><b>Image 87</b>: Preferences: onboarding_step is register</sub></p>

<p><a href="images/s3-miguel-MS6b.png"><img src="images/s3-miguel-MS6b.png" width="850"></a><br><sub><b>Image 88</b>: Preferences: onboarding_step is interests</sub></p>

<p><a href="images/s3-miguel-MS6c.png"><img src="images/s3-miguel-MS6c.png" width="850"></a><br><sub><b>Image 89</b>: Preferences: onboarding_step is schedule_setup</sub></p>

<p><a href="images/s3-miguel-MS6d.png"><img src="images/s3-miguel-MS6d.png" width="850"></a><br><sub><b>Image 90</b>: Preferences: onboarding_step is done</sub></p>

**Tests of the storage**

<p><a href="images/s3-miguel-MS1a.png"><img src="images/s3-miguel-MS1a.png" width="850"></a><br><sub><b>Image 91</b>: Test of the storage of Miguel (miguel_storage_test.dart): all pass</sub></p>

**Code analysis**

<p><a href="images/s3-miguel-MS1b.png"><img src="images/s3-miguel-MS1b.png" width="850"></a><br><sub><b>Image 92</b>: flutter analyze: no errors and no warnings (only info messages)</sub></p>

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

**Evidence**

<table><tr><td align="center" valign="top"><a href="images/s3-sofiaarias-room-schedule.png"><img src="images/s3-sofiaarias-room-schedule.png" width="300"></a><br><sub><b>Image 93</b>: Schedule tab of laura.gomez on Friday: classes and GAPs</sub></td><td align="center" valign="top"><a href="images/s3-sofiaarias-room-tables.png"><img src="images/s3-sofiaarias-room-tables.png" width="600"></a><br><sub><b>Image 94</b>: The same data in the lectures and free_windows tables of gapfinder.db, pulled from the emulator. Every row has the memberId of the user and the savedAt of the last update</sub></td></tr></table>

The screens that show saved data without a connection (Open Tables map, My Open Tables, Open Table detail, interests and the creation wizard) are in the table of section 3.2.2, all taken in airplane mode.

**Why Room and not DataStore or SharedPreferences**

| | Room | DataStore / SharedPreferences |
|---|---|---|
| Shape of the data | Lists of related rows: classes, gaps, tables, pending actions | Key-value pairs or one small object |
| Reading | SQL queries by user, ordered by time, or the latest saved date | The whole value is read and filtered in memory |
| Writing | The list of a user is replaced in one transaction | The whole file is rewritten on every change |
| Several accounts on one phone | memberId column with an index | A key or a file per account would be needed |
| Pending actions queue | A table in the same database | It does not work as a queue |

What the app saves offline are lists that are queried and replaced together, and the queue needs rows that are added, read in order and deleted one by one. That is what a relational database does well. DataStore and SharedPreferences are for a few small settings, like a theme or a flag. The session tokens are a few keys, so they stay in SessionVault (EncryptedSharedPreferences).


---

## 5. Multi-threading

### 5.1 Flutter

#### 5.1.1 Tools by person

| Tool | Sofía Morato | Joel Niño | Miguel Cabrera |
|---|---|---|---|
| **Isolate** | Filter and sort the schedule of the day | Compress the photo of the table | Normalize, remove duplicates and sort the catalog of interests |
| **Future with handler** | Abandonment report (no await) | Friend request, app opening | Connect with the candidate |
| **Future with handler and async/await** | Recommendations | Match | Load of the catalog of interests |
| **Stream** | Connection and light sensor | Queue, invitations, connection, waiting | Keys of the queue (interests and candidate) |
| **Future** | Location permission | — | Read the saved interests |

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
| Joel | **Isolate** | Photo of the table | Straightening, reducing to 1080 px and compressing an image is heavy, and the function only receives bytes. |
| Joel | **Future with handler and async/await** | Match | `await` waits for the active gap because the search needs it first. Then `.then` uses the result and `.catchError` avoids staying loading. |
| Joel | **Future with handler** | Friend request, app opening | The answer is handled with `.then` and `.catchError` instead of `await` with try/catch. |
| Joel | **Stream** | Queue, invitations, connection, waiting | They are events over time and the screens listen to them. |
| Miguel | **Isolate** | Catalog of interests | Removing accents, lower casing, removing duplicates and sorting a long catalog is work for the processor and would freeze the screen. The function only receives maps of numbers and text. |
| Miguel | **Future with handler and async/await** | Load of the catalog | `await` waits for the catalog because the screen needs it first. `.then` writes how many interests were loaded and `.catchError` shows the error and stops the spinner, without a try/catch. |
| Miguel | **Future with handler** | Connect with the candidate | `.then` saves the candidate seen when the request works and `.catchError` queues the request when the network fails. |
| Miguel | **Stream** | Keys of the queue | The queue publishes the pending keys each time it changes, and the screens listen to know when their action was sent. The subscription is cancelled in dispose. |
| Miguel | **Future** | Read the saved interests | The read of SQLite answers once, so one `await` is enough. |

#### 5.1.4 General design

Flutter has one main thread that draws the screen, and a long task there freezes the app. So we use Futures with handlers (or async/await) for things we wait for, Streams for events over time, and Isolates for heavy work. An isolate is a separate worker with its own memory and its own event loop (in Flutter we cannot create normal threads), so it only receives simple data and returns a result.

#### 5.1.5 Sofía Morato

| Tool | Where | What it does and why | Evidence |
|---|---|---|---|
| **Isolate** | Schedule screen | Today's classes and gaps are filtered, mixed and sorted by time in an isolate. It only receives maps of numbers and text. We did this so the main thread only draws the screen. | Image 95, Image 96, Image 97 |
| **Future with handler and async/await** | Recommendations | await waits for the answer, with an 8 second limit. .then saves it in Hive and shows it. .catchError keeps the saved answer if the network fails. | Image 98, Image 99 |
| **Future with handler** | Leaving the wizard | The abandonment report is not awaited. .catchError handles a failure, and the student leaves without waiting. | Image 100 |
| **Stream** | Connection and light sensor | The connection stream reloads the screens by itself. The light sensor stream changes to dark mode below 10 lux and to light mode above 30 lux. | Image 101, Image 102, Image 103, Image 104 |
| **Future** | Location permission | The permission dialog answers once, so one await is enough. | — |
|     Tests | Schedule and recommendations | We tested that the schedule is sorted, that errors are shown and that the saved recommendation stays when the network fails. | Image 105 |

**Evidence**

**Isolate: Schedule screen**

<p><a href="images/s3-sofia-SM2a.png"><img src="images/s3-sofia-SM2a.png" width="850"></a><br><sub><b>Image 95</b>: Isolate: the ViewModel sends the work from main and processSchedule runs in _RemoteRunner</sub></p>

<p><a href="images/s3-sofia-SM2b.png"><img src="images/s3-sofia-SM2b.png" width="850"></a><br><sub><b>Image 96</b>: Isolate.run in _buildTodayItems (look at the line <code>Isolate.run(() =&gt; processSchedule(payload))</code>: the work leaves the main thread here; the proof is the log in the previous image)</sub></p>

<p><a href="images/s3-sofia-SM2c.png"><img src="images/s3-sofia-SM2c.png" width="850"></a><br><sub><b>Image 97</b>: processSchedule, the top-level function that runs in the isolate (it only receives and returns simple data, so it can cross to the isolate)</sub></p>

**Future with handler and async/await: Recommendations**

<p><a href="images/s3-sofia-SM4a.png"><img src="images/s3-sofia-SM4a.png" width="850"></a><br><sub><b>Image 98</b>: Future with handler + await: recommendations (look at: <code>await</code> waits, <code>.then</code> saves in Hive, <code>.catchError</code> keeps what was saved; the proof is the test in the next image)</sub></p>

<p><a href="images/s3-sofia-SM4b.png"><img src="images/s3-sofia-SM4b.png" width="850"></a><br><sub><b>Image 99</b>: Test: cache then network, the saved answer stays when the network fails</sub></p>

**Future with handler: Leaving the wizard**

<p><a href="images/s3-sofia-SM3.png"><img src="images/s3-sofia-SM3.png" width="850"></a><br><sub><b>Image 100</b>: Future with handler, without await: the abandonment report (look at: there is no <code>await</code>, only <code>.catchError</code>, so the student leaves without waiting)</sub></p>

**Stream: Connection and light sensor**

<p><a href="images/s3-sofia-SM5a.png"><img src="images/s3-sofia-SM5a.png" width="850"></a><br><sub><b>Image 101</b>: Stream of the connectivity</sub></p>

<p><a href="images/s3-sofia-SM5b-code.png"><img src="images/s3-sofia-SM5b-code.png" width="850"></a><br><sub><b>Image 102</b>: Stream of the light sensor</sub></p>

<p><a href="images/s3-sofia-SM5b-dark.png"><img src="images/s3-sofia-SM5b-dark.png" width="850"></a><br><sub><b>Image 103</b>: Light sensor at 2 lux: dark theme</sub></p>

<p><a href="images/s3-sofia-SM5c-light.png"><img src="images/s3-sofia-SM5c-light.png" width="850"></a><br><sub><b>Image 104</b>: Light sensor at 30 lux: light mode (the app switches to light only above 30 lux, so at 30 it keeps the current mode)</sub></p>

**Tests: Schedule and recommendations**

<p><a href="images/s3-sofia-SM1a.png"><img src="images/s3-sofia-SM1a.png" width="850"></a><br><sub><b>Image 105</b>: Tests of the schedule and recommendations ViewModels</sub></p>

#### 5.1.6 Joel Niño

| Tool | Where | What it does and why | Evidence |
|---|---|---|---|
| **Isolate** | Table photo | The photo is straightened, reduced to 1080 px wide keeping its proportion and saved as JPEG quality 80, in an isolate. Doing this with an image is heavy, and the function only receives bytes. The log shows that the photo is taken in main and compressed in another isolate, and it went from 296.3 KB to 218.1 KB. | Image 106, Image 107 |
| **Future with handler and async/await** | Match | await waits for the active gap because the search needs it first. Then the match uses .then (use the result) and .catchError (do not stay loading). | Image 108, Image 109 |
| **Future with handler** | Friend request and app opening | The answer is handled with .then and .catchError instead of await with try/catch. | Image 110, Image 111, Image 112, Image 113, Image 114 |
| **Stream** | Queue, invitations, connection and waiting | Events that arrive over time, and the screens listen to them. | Image 115, Image 116, Image 117, Image 118 |
|     Tests | Photo, friends and match | We tested that the photo is reduced in an isolate and keeps its proportion, that the friend actions return true or false and that the match knows its state. | Image 119 |

**Evidence**

**Isolate: Table photo**

<p><a href="images/s3-joel-M2a.png"><img src="images/s3-joel-M2a.png" width="850"></a><br><sub><b>Image 106</b>: Isolate: takePhoto runs in main and compressPhoto in _RemoteRunner._remoteExecute. The photo weighs less after (296.3 KB to 218.1 KB)</sub></p>

<p><a href="images/s3-joel-M2b.jpeg"><img src="images/s3-joel-M2b.jpeg" width="850"></a><br><sub><b>Image 107</b>: Code of _compressPhoto with Isolate.run (look at the line <code>Isolate.run(() =&gt; compressPhoto(original))</code>; the proof is the log in the previous image)</sub></p>

**Future with handler and async/await: Match**

<p><a href="images/s3-joel-M4a.jpeg"><img src="images/s3-joel-M4a.jpeg" width="850"></a><br><sub><b>Image 108</b>: refresh() in match_view_model: Future with handler + async/await (look at: <code>await</code> for the active gap, then <code>.then</code> and <code>.catchError</code>; the proof is the test in the next image)</sub></p>

<p><a href="images/s3-joel-M4b.jpeg"><img src="images/s3-joel-M4b.jpeg" width="850"></a><br><sub><b>Image 109</b>: Test of the match ViewModel: 4 tests pass (the log lines come from the match screen)</sub></p>

**Future with handler: Friend request and app opening**

<p><a href="images/s3-joel-M3a.jpeg"><img src="images/s3-joel-M3a.jpeg" width="850"></a><br><sub><b>Image 110</b>: Future with handler in friends_view_model (look at <code>.then</code> and <code>.catchError</code>; the proofs are the three tests below)</sub></p>

<p><a href="images/s3-joel-M3b.jpeg"><img src="images/s3-joel-M3b.jpeg" width="850"></a><br><sub><b>Image 111</b>: Future with handler in main_view_model (look at <code>.then</code> and <code>.catchError</code>)</sub></p>

<p><a href="images/s3-joel-M3d.jpeg"><img src="images/s3-joel-M3d.jpeg" width="850"></a><br><sub><b>Image 112</b>: Test of the error path</sub></p>

<p><a href="images/s3-joel-M3e.jpeg"><img src="images/s3-joel-M3e.jpeg" width="850"></a><br><sub><b>Image 113</b>: Test of the success path</sub></p>

<p><a href="images/s3-joel-M3f.jpeg"><img src="images/s3-joel-M3f.jpeg" width="850"></a><br><sub><b>Image 114</b>: Tests send, accept and reject: both pass</sub></p>

**Stream: Queue, invitations, connection and waiting**

<p><a href="images/s3-joel-M5a.png"><img src="images/s3-joel-M5a.png" width="850"></a><br><sub><b>Image 115</b>: Stream in friends_view_model (keys of the queue)</sub></p>

<p><a href="images/s3-joel-M5b.png"><img src="images/s3-joel-M5b.png" width="850"></a><br><sub><b>Image 116</b>: Stream in main_view_model (invitation events)</sub></p>

<p><a href="images/s3-joel-M5c.png"><img src="images/s3-joel-M5c.png" width="850"></a><br><sub><b>Image 117</b>: Stream in match_view_model (connectivity)</sub></p>

<p><a href="images/s3-joel-M5d.png"><img src="images/s3-joel-M5d.png" width="850"></a><br><sub><b>Image 118</b>: Stream in waiting_view_model (polling)</sub></p>

**Tests: Photo, friends and match**

<p><a href="images/s3-joel-M1a.png"><img src="images/s3-joel-M1a.png" width="850"></a><br><sub><b>Image 119</b>: Tests of the photo isolate, the friends and the match: 15 tests pass</sub></p>

#### 5.1.7 Miguel Cabrera

| Tool | Where | What it does and why | Evidence |
|---|---|---|---|
| **Isolate** | Catalog of interests | The names are normalized (no accents, lower case), the duplicates are removed and the list is sorted in an isolate. It only receives maps of numbers and text. We did this so a long catalog never blocks the screen. The log shows that the work leaves from main and runs in another isolate. | Image 120, Image 121, Image 122, Image 123, Image 124 |
| **Future with handler and async/await** | Load of the catalog | await waits for the catalog. .then writes how many interests were loaded. .catchError saves the error and stops the spinner. | Image 125, Image 126 |
| **Future with handler** | Connect with the candidate | .then saves the candidate seen when the request works. .catchError queues the request when the network fails, with one single key. | Image 127, Image 128 |
| **Stream** | Keys of the queue | The queue publishes the pending keys and the screens of the interests and of the candidate listen to them. The subscription is cancelled in dispose. | Image 129, Image 130, Image 131 |
| **Future** | Read the saved interests | The read of SQLite answers once, so one await is enough. | Image 132 |
|     Code analysis | | Same analysis of the whole app: no errors and no warnings. | Image 92 |

**Evidence**

**Isolate: Catalog of interests**

<p><a href="images/s3-miguel-MM2a.png"><img src="images/s3-miguel-MM2a.png" width="850"></a><br><sub><b>Image 120</b>: Isolate.run in interests_view_model.dart (look at the line <code>Isolate.run(() =&gt; processInterests(raw))</code>: the work leaves the main thread here; the proof is the log below)</sub></p>

<p><a href="images/s3-miguel-MM2b.png"><img src="images/s3-miguel-MM2b.png" width="850"></a><br><sub><b>Image 121</b>: processInterests, the top-level function that runs in the isolate (it only receives and returns simple data, so it can cross to the isolate)</sub></p>

<p><a href="images/s3-miguel-MM2c.png"><img src="images/s3-miguel-MM2c.png" width="850"></a><br><sub><b>Image 122</b>: Isolate: the ViewModel sends the work from main and processInterests runs in _RemoteRunner._remoteExecute</sub></p>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MM2d.jpeg"><img src="images/s3-miguel-MM2d.jpeg" width="300"></a><br><sub><b>Image 123</b>: The catalog on the screen: sorted and without duplicates</sub></td></tr></table>

<p><a href="images/s3-miguel-MM2e.png"><img src="images/s3-miguel-MM2e.png" width="850"></a><br><sub><b>Image 124</b>: Test of the processing: the function alone (it prints isolate: main because the test calls it directly) and the ViewModel, where processInterests runs in _RemoteRunner._remoteExecute</sub></p>

**Future with handler and async/await: Load of the catalog**

<p><a href="images/s3-miguel-MM3a.png"><img src="images/s3-miguel-MM3a.png" width="850"></a><br><sub><b>Image 125</b>: init() in interests_view_model: Future with handler + await (look at: <code>await</code> waits for the catalog, <code>.then</code> writes the log and <code>.catchError</code> stops the spinner)</sub></p>

<p><a href="images/s3-miguel-MM3b.png"><img src="images/s3-miguel-MM3b.png" width="850"></a><br><sub><b>Image 126</b>: The .then runs in the app: [Intereses] catálogo listo: 25 is written when the catalog ends loading</sub></p>

**Future with handler: Connect with the candidate**

<p><a href="images/s3-miguel-MM4a.png"><img src="images/s3-miguel-MM4a.png" width="850"></a><br><sub><b>Image 127</b>: Future with handler in connect() of match_found_view_model (look at <code>.then</code>, which saves the candidate, and <code>.catchError</code>, which queues the request)</sub></p>

<p><a href="images/s3-miguel-MM4b.png"><img src="images/s3-miguel-MM4b.png" width="850"></a><br><sub><b>Image 128</b>: Test: the candidate is saved with the id of the match (success path) and many taps without network leave one pending action (error path)</sub></p>

**Stream: Keys of the queue**

<p><a href="images/s3-miguel-MM5a.png"><img src="images/s3-miguel-MM5a.png" width="850"></a><br><sub><b>Image 129</b>: Stream in interests_view_model: the subscription to the pending keys of the queue</sub></p>

<p><a href="images/s3-miguel-MM5b.png"><img src="images/s3-miguel-MM5b.png" width="850"></a><br><sub><b>Image 130</b>: The subscription is cancelled in dispose, so nothing is left listening</sub></p>

<p><a href="images/s3-miguel-MM5c.png"><img src="images/s3-miguel-MM5c.png" width="850"></a><br><sub><b>Image 131</b>: Stream in match_found_view_model: subscription (line 68) and cancel (line 137), for the Pendiente de enviar button</sub></p>

**Future: Read the saved interests**

<p><a href="images/s3-miguel-MM6.png"><img src="images/s3-miguel-MM6.png" width="850"></a><br><sub><b>Image 132</b>: Future in _loadSelection of interests_view_model (look at: a single <code>await</code> reads the saved interests of the user from SQLite, and the function ends when the read ends)</sub></p>

**What the code does:** `_loadSelection()` is a Future that reads from SQLite the interests this student already chose, so the screen can show them selected. It returns at once if there is no user yet or if the student already chose something on this screen, so it never overwrites a new choice. Then one `await` waits for the read (`getAllForUser`) and adds the ids to the selection. If the read fails, the `catch` only writes a log and the screen still opens. We use a simple Future because the read answers once: there are no events over time (that would be a Stream) and nothing heavy to move away from the main thread (that would be an Isolate).

**Code analysis**

<p><a href="images/s3-miguel-MS1b.png"><img src="images/s3-miguel-MS1b.png" width="850"></a><br><sub><b>Image 92</b>: flutter analyze: no errors and no warnings (only info messages) (same image as in Local Storage)</sub></p>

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

| Piece | Sofía Morato | Joel Niño | Miguel Cabrera |
|---|---|---|---|
| **LRU cache with an expiry policy** | Table details | Friend searches | Catalog of interests |
| **Image cache** | Avatars of the creators | Photos of the tables | Avatar of the candidate |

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

The log has the form `[LRU name] hits=… misses=… size=n/max expired=… evicted=… removed=…`. Sofía's console writes ACIERTO and FALLO, which mean HIT and MISS. Joel's and Miguel's write HIT and MISS.

| Cache | A HIT is | A MISS is | What it is for |
|---|---|---|---|
| Table details (Sofía) | The table was seen recently, so it is shown without SQLite or the network. | First time, expired, the student joined or left, or the limit of 20 removed it. | Going back to a table is instant, and the detail refreshes when it may have changed. |
| Friend searches (Joel) | That text was searched less than 3 minutes ago (30 seconds if nobody was found). | New text, expired, or removed by the limit of 15. | Avoids one request for each letter when typing, deleting and typing again. |
| Catalog of interests (Miguel) | The catalog was in memory and had not expired (less than 1 hour, or 30 seconds if it was empty), so it is used without SQLite or the network. | First time, or expired. It is read from SQLite and the network is asked only if nothing is saved. | Opening the screen again is instant and does not repeat the work of the isolate, which only runs on a MISS. |

#### 6.1.3 Why capacity and time

| Who | Cache | Capacity | Time of life |
|---|---|---|---|
| Sofía | **LRU, table details** | 20 entries: in one gap a student looks at 5 to 10 tables and goes back and forth. | At most 5 minutes, because people join and leave all the time. Less if the table is about to end (never under 30 seconds). 15 minutes if it already ended, because it does not change. |
| Joel | **LRU, friend searches** | 15 entries: each text is an entry ("a", "an", "ana" are three) and each one is a short list. | 3 minutes with results. 30 seconds with none, because a new user can appear soon. |
| Sofía | **Image cache, avatars** | Decided by the library. | They stay in memory and on disk, with a placeholder while loading and the initials if it fails. They show without a connection after being seen once. |
| Joel | **Image cache, photos** | Decided by the library. | The same, with a camera icon if it fails and was never saved. Open tables, my tables and the detail use it. |
| Miguel | **LRU, catalog of interests** | 1 entry: there is only one catalog, so a single key is enough. | 1 hour with interests, because the back almost never adds an interest. 30 seconds when it is empty, because an empty answer is probably incomplete and it is asked again soon. |
| Miguel | **Image cache, avatar** | Decided by the library. | The avatar of the candidate stays in memory and on disk, with a spinner while loading and the initial if it fails or has no photo. It shows without a connection after being seen once. |

#### 6.1.4 Timelines

**Table detail (Sofía)**

| When it is saved | How long it lives | What happens next |
|---|---|---|
| Table that ends in 2 hours | 5 minutes (the maximum) | After 5 minutes the read is a MISS (`expired=1`) and it is requested again. |
| Table that ends in 2 minutes | 2 minutes | It expires when the table ends. |
| Table that ends in 10 seconds | 30 seconds (the minimum) | It never lives less than 30 seconds. |
| Table already COMPLETED | 15 minutes | It does not change, so it is kept longer. |
| The student joins or leaves | Removed at once | The table leaves the cache (`removed=1`) and the next read is a MISS. |

**Friend search (Joel)**

| Time | With results | With no results |
|---|---|---|
| 0 s | MISS, saved | MISS, saved |
| 20 s | HIT | HIT |
| 31 s | HIT | MISS (`expired`) |
| 3 min 1 s | MISS (`expired`) | — |
| A 16th different search | The least recently used one leaves (`evicted=1`) | Same |
**Catalog of interests (Miguel)**

| Time | With interests | Empty |
|---|---|---|
| 0 s | MISS, saved | MISS, saved |
| 20 s | HIT | HIT |
| 31 s | HIT | MISS (`expired=1`) |
| 59 min | HIT | — |
| 61 min | MISS (`expired=1`) | — |

#### 6.1.5 General design: LRU cache with an expiry policy

Our LRU (shared by Sofía, Joel and Miguel, the expiry policy is Joel's) keeps recent data in memory. It uses a LinkedHashMap, which remembers the order, so finding an entry, marking it as recent and removing the oldest are all O(1). When it is full, the oldest entry leaves. The expiry policy decides how long each entry lives, so the time can depend on the data. We always look in memory first, then SQLite, then the network. We chose a small capacity on purpose, because memory is limited, and a map that remembers the order instead of a plain list so that nothing has to be searched one by one. A cache is not local storage: it lives in memory and can be lost.

#### 6.1.6 Sofía Morato

| What | Parameters and why | Evidence |
|---|---|---|
|     LRU of table details | 20 entries, because in one gap a student looks at about 5 to 10 tables and goes back and forth, so 20 covers the whole session. The time depends on the table: at most 5 minutes, because people join and leave all the time; less if the table is about to end (never under 30 seconds); and 15 minutes if the table already ended, because it does not change. Joining or leaving removes that table from the cache. | Image 133, Image 134, Image 135, Image 136, Image 137, Image 138, Image 139 |
|     Image cache of avatars | The avatar of the creator is kept in memory and on disk. It shows a placeholder while loading and the initials if it fails, and it still shows without a connection after it was seen once. | Image 9 |

**Evidence**

**LRU of table details**

<p><a href="images/s3-sofia-SC1a.png"><img src="images/s3-sofia-SC1a.png" width="850"></a><br><sub><b>Image 133</b>: Unit tests of the table detail and its LRU cache: all pass</sub></p>

<p><a href="images/s3-sofia-SC2a.png"><img src="images/s3-sofia-SC2a.png" width="850"></a><br><sub><b>Image 134</b>: Console log of the LRU: FALLO (miss) the first time</sub></p>

<p><a href="images/s3-sofia-SC2b.png"><img src="images/s3-sofia-SC2b.png" width="850"></a><br><sub><b>Image 135</b>: Console log of the LRU: ACIERTO (hit) the second time</sub></p>

<p><a href="images/s3-sofia-SC3.png"><img src="images/s3-sofia-SC3.png" width="850"></a><br><sub><b>Image 136</b>: Invalidation after joining or leaving: removed=1</sub></p>

<p><a href="images/s3-sofia-SC4a.png"><img src="images/s3-sofia-SC4a.png" width="850"></a><br><sub><b>Image 137</b>: Limit of 20 entries: size=20/20</sub></p>

<p><a href="images/s3-sofia-SC4b.png"><img src="images/s3-sofia-SC4b.png" width="850"></a><br><sub><b>Image 138</b>: Eviction of the oldest entry: evicted=1 and then evicted=2</sub></p>

<p><a href="images/s3-sofia-SC5.png"><img src="images/s3-sofia-SC5.png" width="850"></a><br><sub><b>Image 139</b>: Dynamic expiry according to the state of the table (detailExpiry tests)</sub></p>

**Image cache of avatars**

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-SE4b-SC6.jpeg"><img src="images/s3-sofia-SE4b-SC6.jpeg" width="300"></a><br><sub><b>Image 9</b>: Open Tables without connection: last building and avatars shown from the cache (same image as in "See the Open Tables")</sub></td></tr></table>

#### 6.1.7 Joel Niño

| What | Parameters and why | Evidence |
|---|---|---|
|     LRU of friend searches | 15 entries, because each searched text is an entry and typing "a", "an", "ana" makes three, so 15 covers several searches and each one is only a short list. The time depends on the result: 3 minutes with results and 30 seconds with none, because a new user can appear soon. | Image 140, Image 141, Image 142, Image 143, Image 144 |
|     Image cache of table photos | The photo is kept in memory and on disk, with a placeholder while loading and a camera icon if it fails and was never saved. Open tables, my tables and the detail all use it. | Image 145, Image 146 |
|     Tests of the LRU cache, expiry policies and friend search | We tested that the least recently used entry leaves first, that each policy expires entries as expected and that a search is cached with its own time. | Image 147 |

**Evidence**

**LRU of friend searches**

<p><a href="images/s3-joel-C2.jpeg"><img src="images/s3-joel-C2.jpeg" width="850"></a><br><sub><b>Image 140</b>: MISS and then HIT of the searches l, li, lin, lina</sub></p>

<p><a href="images/s3-joel-C3a.jpeg"><img src="images/s3-joel-C3a.jpeg" width="850"></a><br><sub><b>Image 141</b>: Search without results: MISS and then HIT</sub></p>

<p><a href="images/s3-joel-C3b-1.png"><img src="images/s3-joel-C3b-1.png" width="850"></a><br><sub><b>Image 142</b>: After more than 30 seconds the empty searches expired (expired=1, 2, 3)</sub></p>

<p><a href="images/s3-joel-C3b-2.png"><img src="images/s3-joel-C3b-2.png" width="850"></a><br><sub><b>Image 143</b>: After 3 minutes the searches with results expired</sub></p>

<p><a href="images/s3-joel-C4.png"><img src="images/s3-joel-C4.png" width="850"></a><br><sub><b>Image 144</b>: More than 15 different searches: size=15/15 and evicted=1</sub></p>

**Image cache of table photos**

<table><tr><td align="center" valign="top"><a href="images/s3-joel-C5a.jpeg"><img src="images/s3-joel-C5a.jpeg" width="300"></a><br><sub><b>Image 145</b>: Photo of a table with internet</sub></td><td align="center" valign="top"><a href="images/s3-joel-C5b.jpeg"><img src="images/s3-joel-C5b.jpeg" width="300"></a><br><sub><b>Image 146</b>: The same photo in airplane mode, loaded from the cache</sub></td></tr></table>

**Tests: LRU cache, expiry policies and friend search**

<p><a href="images/s3-joel-C1a.png"><img src="images/s3-joel-C1a.png" width="850"></a><br><sub><b>Image 147</b>: Tests of the LRU cache, the expiry policies and the friend search: 28 tests pass</sub></p>

#### 6.1.8 Miguel Cabrera

| What | Parameters and why | Evidence |
|---|---|---|
|     LRU of the catalog of interests | 1 entry, because there is only one catalog and a single key is enough. The time depends on the data (the rule is catalogExpiry): 1 hour if the catalog has interests, because the back almost never adds one, and 30 seconds if it is empty, because an empty answer is probably incomplete and it is asked again soon. The order is memory, SQLite and then the network. | Image 148, Image 149, Image 150, Image 151, Image 152 |
|     Image cache of the avatar | The avatar of the candidate is kept in memory and on disk with cached_network_image. It shows a spinner while loading and the initial if it fails or has no photo, and it still shows without a connection after it was seen once. | Image 153, Image 154 |
|     Code analysis | Same analysis of the whole app: no errors and no warnings. | Image 92 |

We cannot wait 1 hour or 30 seconds in the app to see the catalog expire, so the expiry is proven by two kinds of tests: ours (MK3), which uses the real rule catalogExpiry with the times reduced to milliseconds, and the tests of the shared LRU (MK6), which prove the expiry itself.

**Evidence**

**LRU of the catalog of interests**

<p><a href="images/s3-miguel-MK2.png"><img src="images/s3-miguel-MK2.png" width="850"></a><br><sub><b>Image 148</b>: Test: the order of the query. The catalog comes from SQLite without asking the network when it is saved; with nothing saved the network is asked once; the second time the screen opens it is a HIT</sub></p>

<p><a href="images/s3-miguel-MK3.png"><img src="images/s3-miguel-MK3.png" width="850"></a><br><sub><b>Image 149</b>: Test: the rule of expiry. 1 hour with interests and 30 seconds when empty, and an empty catalog expires before one with interests (same rule, times scaled to milliseconds)</sub></p>

<p><a href="images/s3-miguel-MK4a.png"><img src="images/s3-miguel-MK4a.png" width="850"></a><br><sub><b>Image 150</b>: Console of the app: MISS the first time the interests screen opens (hits=0 misses=1)</sub></p>

<p><a href="images/s3-miguel-MK4b.png"><img src="images/s3-miguel-MK4b.png" width="850"></a><br><sub><b>Image 151</b>: Console of the app: HIT the second time, in the same session (hits=1 misses=1 size=1/1)</sub></p>

<p><a href="images/s3-miguel-MK6.png"><img src="images/s3-miguel-MK6.png" width="850"></a><br><sub><b>Image 152</b>: Tests of the shared LRU and its expiry (not written by Miguel): an entry expires after its time, an expired read is a MISS and counts as expired</sub></p>

**Image cache of the avatar**

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MK5a.jpeg"><img src="images/s3-miguel-MK5a.jpeg" width="300"></a><br><sub><b>Image 153</b>: Candidate with the avatar loaded, with internet</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s3-miguel-MK5b.jpeg"><img src="images/s3-miguel-MK5b.jpeg" width="300"></a><br><sub><b>Image 154</b>: The same screen in airplane mode: banner and the avatar still shown from the cache</sub></td></tr></table>

**Code analysis**

<p><a href="images/s3-miguel-MS1b.png"><img src="images/s3-miguel-MS1b.png" width="850"></a><br><sub><b>Image 92</b>: flutter analyze: no errors and no warnings (only info messages) (same image as in Local Storage)</sub></p>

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

**Why a memory cache and not Room.** Buildings, interests and recommendations are not the student's own data: the buildings and interests are the same for everyone, and the recommendations are recalculated by the backend as tables open and close. The cache is there to avoid asking the backend for the same thing every time the student changes tab, not to show it offline. If the app closes and the cache is lost, the cost is one request. What must be shown offline (schedule, my Open Tables, the map, the catalogs used by the forms) is in Room.

**Why those times to live.**
- Buildings and interests, 24 hours: the catalog almost never changes, and when the app adds, edits or deletes a building or an interest, that cache is cleared right away.
- Recommendations, 5 minutes: they depend on the Open Tables that are active right now, which last from minutes to a few hours. Five minutes is enough to avoid repeated requests while the student moves between tabs, and short enough that a new table appears soon. It keeps up to 4 entries, one per account used on the phone.

**Difference with Room.** Room is on disk, survives closing the app and is the source when there is no connection. The memory cache only lives while the app is open, expires by time and only avoids repeated requests while there is a connection. Both are cleared when the student signs out.

**Evidence.** Log of the app (Logcat) and of the backend (Docker) on Oct 30. RecommendationRepository writes `REC` only when it goes to the network. The recommendation is loaded once when the home opens (HomeWarmup); after that, the Suggest tab was opened twice and neither opening reached the backend:

```
App     10:28:02.994  D/Repo  REC userId=201 status=200 body={"favoriteBuildingId":null,...,"openTables":[]}
Backend 10:28:03.145  RecommendationService : Inicia proceso de recomendar open tables para el usuario 201
App     10:28:16      Suggest tab opened -> no REC line, no request in the backend
App     10:28:22      Suggest tab opened again -> no REC line, no request in the backend
```

<table><tr><td align="center" valign="top"><a href="images/s3-sofia-cache-suggest.png"><img src="images/s3-sofia-cache-suggest.png" width="300"></a><br><sub><b>Image 155</b>: The Suggest tab the second time it opens, shown from the cache without a new request</sub></td></tr></table>

---

## 7. Ethics Video

**Video link:** https://youtu.be/5AW4FSICVgk

---

## 8. Repository Evidence and Collaboration

### 8.1 Sofía Arias: Kotlin frontend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [front-kotlin #24](https://github.com/GapFinder-Group21/front-kotlin/pull/24) | Sprint 3 - Sofía Arias: local storage with Room | Sprint3-SofiaArias-Storage-FRONT | Merged |
| Pull request | [front-kotlin #25](https://github.com/GapFinder-Group21/front-kotlin/pull/25) | Sprint 3 - Sofía Arias: pending actions queue (outbox) | Sprint3-SofiaArias-Outbox-FRONT | Merged |
| Pull request | [front-kotlin #26](https://github.com/GapFinder-Group21/front-kotlin/pull/26) | Sprint 3 - Sofía Arias: eventual connectivity of my screens | Sprint3-SofiaArias-EventualConnectivity-FRONT | Merged |
| Pull request | [front-kotlin #27](https://github.com/GapFinder-Group21/front-kotlin/pull/27) | Sprint 3 - Sofía Arias: fix HomeShell compilation | Sprint3-SofiaArias-FixHomeShell-FRONT | Merged |
| Pull request | [front-kotlin #28](https://github.com/GapFinder-Group21/front-kotlin/pull/28) | Sprint 3 - Sofía Arias: in-memory cache and open table photos | Sprint3-SofiaArias-Caching-FRONT | Merged |
| Issue | [front-kotlin #20](https://github.com/GapFinder-Group21/front-kotlin/issues/20) | [Frontend] Local storage with Room | | Closed |
| Issue | [front-kotlin #21](https://github.com/GapFinder-Group21/front-kotlin/issues/21) | [Frontend] Pending actions queue (outbox) with WorkManager | | Closed |
| Issue | [front-kotlin #22](https://github.com/GapFinder-Group21/front-kotlin/issues/22) | [Frontend] Eventual connectivity in the onboarding and Open Table screens | | Closed |
| Issue | [front-kotlin #23](https://github.com/GapFinder-Group21/front-kotlin/issues/23) | [Frontend] In-memory cache and Open Table photos | | Closed |
| Issue | [front-kotlin #35](https://github.com/GapFinder-Group21/front-kotlin/issues/35) | [Frontend] Time left of open tables wraps one letter per line | | Closed |
| Issue | [front-kotlin #36](https://github.com/GapFinder-Group21/front-kotlin/issues/36) | [Frontend] Open table drop-off report goes to a wrong endpoint and blocks the outbox | | Closed |
| Issue | [front-kotlin #37](https://github.com/GapFinder-Group21/front-kotlin/issues/37) | [Frontend] Raw exception messages shown to the user | | Closed |
| Issue | [front-kotlin #38](https://github.com/GapFinder-Group21/front-kotlin/issues/38) | [Frontend] Some messages are still in Spanish | | Closed |
| Pull request | [front-kotlin #39](https://github.com/GapFinder-Group21/front-kotlin/pull/39) | Sprint 3 - Sofía Arias: fix the drop-off endpoint of the outbox | Sprint3-SofiaArias-FixDropOffPath-FRONT | Merged |
| Pull request | [front-kotlin #40](https://github.com/GapFinder-Group21/front-kotlin/pull/40) | Sprint 3 - Sofía Arias: show the time left of open tables on one line | Sprint3-SofiaArias-FixTimeLeft-FRONT | Merged |
| Pull request | [front-kotlin #41](https://github.com/GapFinder-Group21/front-kotlin/pull/41) | Sprint 3 - Sofía Arias: readable error messages instead of raw exceptions | Sprint3-SofiaArias-FriendlyErrors-FRONT | Merged |
| Pull request | [front-kotlin #42](https://github.com/GapFinder-Group21/front-kotlin/pull/42) | Sprint 3 - Sofía Arias: show the remaining Spanish messages in English | Sprint3-SofiaArias-EnglishStrings-FRONT | Merged |

The three branches build on each other in this order: Storage, Outbox, EventualConnectivity.

Issues #35 to #38 are problems found while testing the merged features (#25, #26 and Daniela's #32 to #34) in the emulator. Each one is fixed by its own pull request (#39 to #42), reviewed and merged by Daniela.

### 8.2 Sofía Arias: Backend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Issue | [GapFinderBackend #105](https://github.com/GapFinder-Group21/GapFinderBackend/issues/105) | Sprint3-SofiaArias-BQ2-Type1-Back | Sprint3-SofiaArias-BQ2-type1-BACK | Closed |
| Pull request | [GapFinderBackend #93](https://github.com/GapFinder-Group21/GapFinderBackend/pull/93) | Sprint3 Sofia - BQ 2 Type 1 (location updates per hour) | Sprint3-SofiaArias-BQ2-type1-BACK | Merged |

### 8.3 Daniela Martínez: Kotlin frontend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [front-kotlin #32](https://github.com/GapFinder-Group21/front-kotlin/pull/32) | Daniela network monitor | Daniela-NetworkMonitor | Merged |
| Pull request | [front-kotlin #33](https://github.com/GapFinder-Group21/front-kotlin/pull/33) | Daniela multi threading | Daniela-MultiThreading | Merged |
| Pull request | [front-kotlin #34](https://github.com/GapFinder-Group21/front-kotlin/pull/34) | Sprint3 daniela bq1 | Sprint3-Daniela-BQ1 | Merged |
| Issue | [front-kotlin #29](https://github.com/GapFinder-Group21/front-kotlin/issues/29) | [Frontend] Network monitor and offline banner | | Closed |
| Issue | [front-kotlin #30](https://github.com/GapFinder-Group21/front-kotlin/issues/30) | [Frontend] Multithreading | | Closed |
| Issue | [front-kotlin #31](https://github.com/GapFinder-Group21/front-kotlin/issues/31) | [Frontend] Sprint 3 BQ1 | | Closed |

Sofía Arias reviewed, approved and merged these three pull requests.

Daniela reviewed, approved and merged Sofía Arias's five Sprint 3 pull requests: [#24](https://github.com/GapFinder-Group21/front-kotlin/pull/24), [#25](https://github.com/GapFinder-Group21/front-kotlin/pull/25), [#26](https://github.com/GapFinder-Group21/front-kotlin/pull/26), [#27](https://github.com/GapFinder-Group21/front-kotlin/pull/27) and [#28](https://github.com/GapFinder-Group21/front-kotlin/pull/28).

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
| Pull request | [GapFinderFrontEnd-Dart #48](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/48) | Base: Sprint 3 shared infrastructure | Sprint3-Sofia-Base-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #49](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/49) | Sprint 3 - Local Storage – Sofia Morato | Sprint3-Sofia-Storage-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #52](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/52) | Sprint 3 - Eventual Connectivity – Sofia Morato | Sprint3-Sofia-EventualConnectivity-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #55](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/55) | Conflicts | Sprint3-Sofia-EventualConnectivity-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #56](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/56) | Sprint 3 - Caching – Sofia Morato | Sprint3-Sofia-Caching-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #57](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/57) | Sprint 3 - Multithreading – Sofia Morato | Sprint3-Sofia-Multithreading-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #61](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/61) | LRU expiry policy for the table detail and offline fixes - Sofia Morato | Sprint3-Sofia-LRU-Expiry-Fixes-FRONT | Merged |

The branches build on each other in this order: Base, Storage, Eventual Connectivity, Caching, Multithreading and the LRU fixes. Joel Niño merged #48 and Miguel Cabrera merged #49, #52, #55, #56, #57 and #61.

### 8.6 Sofía Morato: Backend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [GapFinderBackend #92](https://github.com/GapFinder-Group21/GapFinderBackend/pull/92) | Business Question Type 3 (Least Selected Activities) – Sofia Morato | Sprint3-Sofia-BQ8-type3-BACK | Merged |

Miguel Cabrera merged #92.

### 8.7 Joel Niño: Flutter frontend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [GapFinderFrontEnd-Dart #50](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/50) | Sprint 3 Joel local storage (SQLite, Hive, file, prefs) | Sprint3-Joel-Storage-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #51](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/51) | Sprint 3 Joel eventual connectivity (cache, outbox, offline views) | Sprint3-Joel-EventualConnectivity-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #53](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/53) | Sprint 3 Joel caching (LRU in memory for friend search, image cache) | Sprint3-Joel-Caching-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #54](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/54) | Sprint 3 Joel multithreading (isolate for photo compression, Future handlers) | Sprint3-Joel-Multithreading-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #58](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/58) | Sprint 3 Joel BQ6 type 2: preselect the preferred activity | Sprint3-Joel-BQ6-type2-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #59](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/59) | LRU: expiry policy for the shared LruCache | Sprint3-Joel-LRU-Specialization-FRONT | Merged |
| Pull request | [GapFinderFrontEnd-Dart #60](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/pull/60) | Sprint3 joel lru expiry front | Sprint3-Joel-LRU-Expiry-FRONT | Merged |

Sofía Morato merged all of them. The branches follow the same order as ours: Storage, Eventual Connectivity, Caching, Multithreading, the LRU expiry policy and BQ 6.

### 8.8 Joel Niño: Backend

| Type | Number | Title | Branch | State |
|---|---|---|---|---|
| Pull request | [GapFinderBackend #94](https://github.com/GapFinder-Group21/GapFinderBackend/pull/94) | Sprint 3 Joel BQ6 type 2: preferred activity when creating open tables | Sprint3-Joel-BQ6-type2-BACK | Merged |

Sofía Morato merged #94.

### 8.9 Miguel Cabrera: Flutter frontend and backend

In Sprint 3 we worked with one branch per topic, named `Sprint3-Miguel-{Topic}-FRONT` (or `-BACK`). The Flutter topics were Storage, Eventual Connectivity, Caching and Multithreading, in that order because each one uses the one before, and they reached `main` through pull requests #62 to #65. Then came `Sprint3-Miguel-LRU-Expiry-FRONT`, which gives the catalog of interests its own expiry rule on top of the shared LRU, and `Sprint3-Miguel-BQ10-type3-BACK` for BQ 10 (pull request #96 in the backend). Each commit has one short sentence that says what it adds. The work is tracked on the Kanban board of each repository, linked above.
