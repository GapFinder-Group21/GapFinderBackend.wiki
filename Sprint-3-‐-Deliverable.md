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
| Sofía Morato | BQ 4 and BQ 8 | Flutter | <!-- Owner: Sofía Morato --> |
| Miguel Cabrera | BQ 10 | Flutter | <!-- Owner: Miguel Cabrera --> |
| Sofía Arias | BQ 2 | Kotlin | Local storage, pending actions queue, eventual connectivity, caching |
| Daniela Martínez | BQ 1 | Kotlin | Network monitor, multi-threading |
| Nicolás Godoy | BQ 14 | Backend | <!-- Owner: Nicolás Godoy --> |

**Repositories**

- Backend: [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend)
- Frontend (Flutter / Dart): [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart)
- Frontend (Kotlin): [front-kotlin](https://github.com/GapFinder-Group21/front-kotlin)

---

### Diagram Source Files

These are our editable .drawio files. Each diagram is shown in its section below, with the source page and PNG filename beside it.

| Owner | Editable diagram file |
|---|---|
| Sofía Arias | [pending-actions-queue.drawio](https://github.com/user-attachments/files/34082002/pending-actions-queue.drawio) |

---

## 1. Features

### 1.1 All implemented functionalities

<!-- Owner: Sofía Arias -->
<!-- TODO Sofía: the Flutter and Backend columns keep the Sprint 2 text. Ask each teammate to add their Sprint 3 contributions to those columns. -->

| # | Functionality | Description | Flutter app | Backend | Kotlin app |
|---|---|---|---|---|---|
| 1 | Register, login, and session | Students create an account with their email and password, log in, and stay logged in while their refresh token is valid. Logging out removes the session from the phone. | Miguel Cabrera (register, auth service), Joel Niño (welcome, login, API client), Sofía Morato (secure token storage) | Miguel Cabrera, Joel Niño, Sofía Arias, Sofía Morato, Daniela Martínez | Sofía Arias (LandingPage, SignUpPage, SignInPage, session refresh in HttpGateway, SessionVault; Sprint 3: offline notice in LandingPage and blocked sign-up and login with automatic retry in SignUpPage and SignInPage), Daniela Martínez (AccountRepository) |
| 2 | Onboarding: interests and location permission | After registering, students choose their interests and give location permission so the app can work with their place on campus. | Miguel Cabrera (interests, location service and Android permissions), Sofía Morato (location permission screen) | Daniela Martínez (interests), Miguel Cabrera (user location fields) | Sofía Arias (LocationGatePage, HobbyPickerPage; Sprint 3: interests catalog saved in Room and chosen interests sent through the pending actions queue), Daniela Martínez (GeoProbe, HobbyRepository) |
| 3 | Class schedule (manual) | Students add their class blocks by day and time and see their weekly schedule with their classes and free gaps. | Miguel Cabrera (schedule setup), Sofía Morato (schedule view) | Sofía Morato (class blocks) | Sofía Arias (TimetableSetupPage; Sprint 3: TimetableStorage and LocalStore keep the schedule in Room), Daniela Martínez (TimetableTab, LectureRepository) |
| 4 | Schedule import from Google Calendar | Students connect their Google account and import their classes from Google Calendar instead of typing them. | Miguel Cabrera (Google calendar screen), Joel Niño (Google connect screen), Sofía Morato (Google service) | Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | Sofía Arias (CalendarLinkPage, CalendarImportPage; Sprint 3: both screens are disabled offline and the import starts by itself when the connection returns), Daniela Martínez (CalendarBridge) |
| 5 | Weekly gap generation | Every Sunday night, the backend creates next week's free gaps from each student's class schedule. Students can also generate them on demand. | Miguel Cabrera (gap detail) | Miguel Cabrera | Daniela Martínez (WindowDetailPage, WindowRepository) |
| 6 | Matching between free gaps | From a free gap, students search for another student who is free at the same time. They can search by career or by shared interests, see the match found, and send a request. | Miguel Cabrera | Joel Niño (scoring strategies), Daniela Martínez (match and interest entities) | Daniela Martínez (PairingTab, PairingSearchPage, PairingCandidatePage, PairingRepository) |
| 7 | Match invitations and responses | Students receive match invitations, accept or reject them, and see the "It's a match" confirmation. Matches that already ended are marked as completed automatically. | Joel Niño (invitation, it's a match), Miguel Cabrera (waiting) | Daniela Martínez, Joel Niño, Miguel Cabrera | Daniela Martínez (PairingPendingPage, PairingInvitePage, PairingConfirmedPage) |
| 8 | Friends | Students search other students by name, send friend requests, accept or reject them, and see their friends list. | Joel Niño | Joel Niño | Daniela Martínez (FriendsTab, BondRepository) |
| 9 | Notifications | The backend creates a notification when someone proposes, accepts, or rejects a match. The main screen checks for new notifications regularly and opens the match invitation when one arrives. | Joel Niño (main screen, notification service) | Miguel Cabrera | Daniela Martínez (HomeShell, AlertRepository) |
| 10 | GPS location and building detection | The app reads the phone's GPS and the backend finds the campus building the student is in. | Miguel Cabrera (location service), Joel Niño (location log service), Sofía Morato (location banner) | Sofía Morato (building detection), Joel Niño (location update), Sofía Arias (location logs) | Sofía Arias (SpotStatusLine; Sprint 3: building detection pauses while offline), Daniela Martínez (GeoProbe, SpotRepository, PingRepository) |
| 11 | Campus map | Students see the campus buildings and their current location on a map. | Sofía Morato | Sofía Morato, Miguel Cabrera (building coordinates) | Sofía Arias (HangoutMapTab with campus buildings; Sprint 3: Open Tables on the map are read from Room when offline) |
| 12 | Nearby friends alert | When the student enters a different building, the app shows which friends are in that building and vibrates. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato | Sofía Arias (NearbyFriendsDialog, SpotStatusLine; Sprint 3: the dialog closes and no alert is shown when the connection is lost), Daniela Martínez (NearbyRepository) |
| 13 | Open Tables | Students create an Open Table in four steps (activity, description, participants, location), see their own tables, open a table's details, and join other tables. Tables that already ended are closed automatically. | Sofía Morato (create, my tables, map), Miguel Cabrera (table detail, participants), Joel Niño (Open Table models) | Sofía Arias, Miguel Cabrera | Sofía Arias (HangoutMapTab, HangoutComposerPage, HangoutDetailPage, MyHangoutsPage; Sprint 3: wizard draft, catalogs and tables saved in Room, publishing and joining through the pending actions queue), Daniela Martínez (HangoutRepository, AttendeeRepository) |
| 14 | Open Table abandonment tracking | When a student leaves the creation wizard without publishing, the app reports the step where they left. | Sofía Morato, Miguel Cabrera, Joel Niño | Miguel Cabrera, Joel Niño, Daniela Martínez, Sofía Arias | Sofía Arias (step tracking in HangoutComposerPage; Sprint 3: the report goes through the pending actions queue with HangoutCouriers), Daniela Martínez (DropOffRepository) |
| 15 | Favorite building and recommended Open Tables | The app finds the building where the student spends the most free time and recommends Open Tables there that fit their upcoming gaps. | Sofía Morato (recommendations screen), Miguel Cabrera (recommendation service), Joel Niño (Open Table models) | Joel Niño, Sofía Morato, Sofía Arias | Daniela Martínez (RecommendationsTab, RecommendationRepository), Sofía Arias (Recommendation model, DockBar) |
| 16 | Analytics endpoints and web dashboard | The backend answers each BQ through its own endpoint, and a web dashboard shows all the answers as charts grouped by type, with period and Top N filters. | – | Miguel Cabrera, Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | – |
| 17 | Mandatory photo when creating an Open Table | When a student creates an Open Table, the wizard asks for a photo taken with the camera or picked from the gallery. The photo is sent with the table and shown in the table detail. | <!-- TODO Sofía: Flutter owner and classes --> | Joel Niño (required photo in Open Table creation, GapFinderBackend PR #89) | Sofía Arias (HangoutComposerPage with TakePicture and PickVisualMedia, HangoutPhotos, multipart request in HangoutRepository and HttpGateway) |

---

## 2. Business Questions

<!-- TODO Sofía: the rows of the other members only have the owner. Each owner fills in the question, type, endpoint, rationale and answer format. -->

| Sprint 1 # | Business Question (implemented version) | Type | Implemented by | Endpoint | Rationale | Answer format |
|---|---|---|---|---|---|---|
| 1 | <!-- Owner: Daniela Martínez --> | | Daniela Martínez | | | |
| 2 | How many location updates per hour does the backend receive from each student while they are inside a campus building? | Type 1 | Sofía Arias | GET /analytics/location-updates/per-hour?since={dateTime}&limit={n} | <!-- TODO Sofía: why this question is Type 1, who consumes the answer and what decision it supports --> | A headline with the median updates per student-hour, plus the average, the maximum and the number of student-hours and students. A column chart with the share of student-hours in each range of updates per hour (1, 2-5, 6-15, 16-30, 31+), with the largest range highlighted. A table with the students that send the most updates (average per hour, maximum per hour, hours inside). |
| 4 | <!-- Owner: Sofía Morato --> | | Sofía Morato | | | |
| 6 | <!-- Owner: Joel Niño --> | | Joel Niño | | | |
| 8 | <!-- Owner: Sofía Morato --> | | Sofía Morato | | | |
| 10 | <!-- Owner: Miguel Cabrera --> | | Miguel Cabrera | | | |
| 14 | <!-- Owner: Nicolás Godoy --> | | Nicolás Godoy | | | |

### 2.1 Changes after feedback

| Sprint 1 # | Sprint 1 wording | Sprint 3 wording | What changed and why |
|---|---|---|---|
| 2 | At which step of institutional email verification do accounts most often fail to complete, and with which error? | How many location updates per hour does the backend receive from each student while they are inside a campus building? | <!-- TODO Sofía: explain why you changed the question (what in the feedback or in the app led to it) and what the new question lets you decide --> |
| 1 | <!-- Owner: Daniela Martínez --> | | |
| 4 | <!-- Owner: Sofía Morato --> | | |
| 6 | <!-- Owner: Joel Niño --> | | |
| 8 | <!-- Owner: Sofía Morato --> | | |
| 10 | <!-- Owner: Miguel Cabrera --> | | |
| 14 | <!-- Owner: Nicolás Godoy --> | | |

---

## 3. Eventual Connectivity

### 3.1 Flutter

<!-- Owner: Joel Niño, Sofía Morato, Miguel Cabrera -->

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

<!-- Owner: Joel Niño, Sofía Morato, Miguel Cabrera -->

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

<!-- Owner: Joel Niño, Sofía Morato, Miguel Cabrera -->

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

<!-- Owner: Joel Niño, Sofía Morato, Miguel Cabrera -->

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
| Pull request | [GapFinderBackend #95](https://github.com/GapFinder-Group21/GapFinderBackend/pull/95) | BQ7 daniela | BQ7-Daniela | Merged |

Despite its title, this pull request implements BQ 14: which interests have the most students interested but the fewest Open Tables offering them (unmet demand). The endpoint `GET /analytics/interests/demand-gap` (parameters `since`, `limit`) was added to `AnalyticsController.java` and calls `analyticsService.getInterestsWithMostStudentsAndFewestTables()`, returning a list of `InterestDemandGapBasicDTO` ranked by demand gap. `AnalyticsFacade.java` exposes it to the dashboard through `getInterestDemandGapOrEmpty(start, limit)`, and `AnalyticsDashboardResponseDTO` and `dashboard.html` were updated to show it.

<!-- TODO Daniela: confirm whether the BQ 13 endpoint (GET /analytics/interests/largest-free-groups) also in this PR's diff is your work or came from merging main; add it here only if it's yours. -->

