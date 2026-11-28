# Sprint 4 - Deliverable

## Table of Contents

1. [All Features](#1-all-features)
2. [Business Questions](#2-business-questions)
3. [Value Proposition](#3-value-proposition)
4. [New Features of Sprint 4](#4-new-features-of-sprint-4)
5. [Micro-optimizations](#5-micro-optimizations)
6. [Ethics Video](#6-ethics-video)
7. [Repository Evidence and Collaboration](#7-repository-evidence-and-collaboration)

**IMPORTANT**

To test the Google import functionality, click **"Connect with Google"**. When the browser opens the Gmail sign in window, use the account below.

| Field | Value |
|---|---|
| Email | [gapfinder1@gmail.com](mailto:gapfinder1@gmail.com) |
| Password | Gap123456 |

To see the new screens with data (matches to rate, friends to chat with and gaps to hide), you can sign in with the seed student `mateo.garcia@uniandes.edu.co`, who has 29 friends and finished matches. The password of the seed students is in the description of the Firebase invitation. A completely new account can also be created from the app.

### Team Responsibilities Overview

| Member | Platform | New feature | New view | BQ | Micro-optimization |
|---|---|---|---|---|---|
| Sofía Morato | Flutter | My matches and ratings | My matches (`/my-matches`) with the rating sheet | BQ 13 (Type 3) | Logos at the size they are drawn |
| Joel Niño | Flutter | Chat with friends | Chat with a friend (`/chat`) | BQ 14 (Type 3) | Pause the background work when the app is hidden |
| Miguel Cabrera | Flutter | Study mode (match settings) | Study mode (`/study-mode`) | BQ 15 (Type 3) | Build each tab only when it is opened |
| Sofía Arias | Kotlin | My matches and ratings | My matches (`MyMatchesPage`) | BQ 16 (Type 3) | Compose each Home tab on its first visit and lazy list in Open Tables |
| Daniela Martínez | Kotlin | Chat with friends | Chat with a friend (`ChatPage`) | BQ 17 (Type 1) | |

Sections 1 to 3 give the whole picture of the app, with every functionality, the business questions and the value proposition. Section 4 presents the three new features of Sprint 4, with their views, why we chose them and their four strategies (caching, local storage, multi-threading and eventual connectivity), and section 5 the micro-optimizations. The Kotlin app of Sofía Arias and Daniela Martínez is inside the same sections, next to the Flutter app.

**Repositories**

| Repository | Link |
|---|---|
| Backend | [GapFinderBackend](https://github.com/GapFinder-Group21/GapFinderBackend) |
| Frontend (Flutter / Dart) | [GapFinderFrontEnd-Dart](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart) |
| Frontend (Kotlin) | [front-kotlin](https://github.com/GapFinder-Group21/front-kotlin) |
| Kanban boards | [Backend board](https://github.com/orgs/GapFinder-Group21/projects/13) · [Dart board](https://github.com/orgs/GapFinder-Group21/projects/12) · [Kotlin board](https://github.com/orgs/GapFinder-Group21/projects/10) |

---

## 1. All Features

### 1.1 All implemented functionalities

The **Sprint** column says when each functionality was added. Functionalities 1 to 16 are from Sprint 2, 17 to 21 from Sprint 3 and 22 to 24 from Sprint 4. The Sprint 3 work on the old functionalities (local storage, eventual connectivity, caching and multi-threading) is explained in the Sprint 3 deliverable.

| # | Sprint | Functionality | Description | Flutter app | Backend | Kotlin app |
|---|---|---|---|---|---|---|
| 1 | 2 | Register, login, and session | Students create an account with their email and password, log in, and stay logged in while their refresh token is valid. Logging out removes the session from the phone. | Miguel Cabrera, Joel Niño, Sofía Morato | Miguel Cabrera, Joel Niño, Sofía Arias, Sofía Morato, Daniela Martínez | Sofía Arias, Daniela Martínez |
| 2 | 2 | Onboarding with interests and location permission | After registering, students choose their interests and give location permission. | Miguel Cabrera, Sofía Morato | Daniela Martínez, Miguel Cabrera | Sofía Arias |
| 3 | 2 | Class schedule (manual) | Students add their class blocks and see their weekly schedule with their classes and free gaps. | Miguel Cabrera, Sofía Morato | Sofía Morato | Sofía Arias, Daniela Martínez |
| 4 | 2 | Schedule import from Google Calendar | Students import their classes from Google Calendar instead of typing them. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | Sofía Arias, Daniela Martínez |
| 5 | 2 | Weekly gap generation | Every Sunday night, the backend creates next week's free gaps from each student's class schedule. | Miguel Cabrera | Miguel Cabrera | Daniela Martínez |
| 6 | 2 | Matching between free gaps | From a free gap, students search for another student who is free at the same time, by career, interests or effort, and send a request. | Miguel Cabrera | Joel Niño, Daniela Martínez | Daniela Martínez |
| 7 | 2 | Match invitations and responses | Students accept or reject match invitations and see the "It's a match" confirmation. Matches that already ended are completed automatically. | Joel Niño, Miguel Cabrera | Daniela Martínez, Joel Niño, Miguel Cabrera | Daniela Martínez |
| 8 | 2 | Friends | Students search other students by name, send friend requests, accept or reject them, and see their friends list. | Joel Niño | Joel Niño | Daniela Martínez |
| 9 | 2 | Notifications | The backend creates a notification when someone proposes, accepts, or rejects a match. | Joel Niño | Miguel Cabrera | Daniela Martínez |
| 10 | 2 | GPS location and building detection | The app reads the GPS and the backend finds the campus building the student is in. | Miguel Cabrera, Joel Niño, Sofía Morato | Sofía Morato, Joel Niño, Sofía Arias | Sofía Arias, Daniela Martínez |
| 11 | 2 | Campus map | Students see the campus buildings and their location on a map. | Sofía Morato | Sofía Morato, Miguel Cabrera | Sofía Arias |
| 12 | 2 | Nearby friends alert | When the student enters a different building, the app shows which friends are there. | Miguel Cabrera, Joel Niño, Sofía Morato | Joel Niño, Sofía Morato | Sofía Arias, Daniela Martínez |
| 13 | 2 | Open Tables | Students create an Open Table in four steps, see their own tables, open a table's details and join other tables. | Sofía Morato, Miguel Cabrera, Joel Niño | Sofía Arias, Miguel Cabrera | Sofía Arias, Daniela Martínez |
| 14 | 2 | Open Table abandonment tracking | When a student leaves the creation wizard, the app reports the step where they left. | Sofía Morato, Miguel Cabrera, Joel Niño | Miguel Cabrera, Joel Niño, Daniela Martínez, Sofía Arias | Sofía Arias, Daniela Martínez |
| 15 | 2 | Favorite building and recommended Open Tables | The app finds the building where the student spends the most free time and recommends Open Tables there. | Sofía Morato, Miguel Cabrera, Joel Niño | Joel Niño, Sofía Morato, Sofía Arias | Daniela Martínez, Sofía Arias |
| 16 | 2 | Analytics endpoints and web dashboard | Each BQ has its own endpoint, and a web dashboard shows all the answers as charts grouped by type. | None | Miguel Cabrera, Joel Niño, Sofía Morato, Sofía Arias, Daniela Martínez | None |
| 17 | 3 | Photo when creating an Open Table | The wizard asks for a photo taken with the camera or picked from the gallery. | Joel Niño | Joel Niño | Sofía Arias |
| 18 | 3 | Use of the app without a connection | Students see what they saw before, and what they do without a connection is sent when it returns. | Sofía Morato, Joel Niño, Miguel Cabrera | None | Sofía Arias, Daniela Martínez |
| 19 | 3 | Favorite activity in Open Table creation | The wizard opens with the activity that the student chooses most often already selected. | Joel Niño | Joel Niño | None |
| 20 | 3 | Gap reminders at the usual time | The reminder of each gap is sent at the time the student usually opens the app after a gap starts. | Sofía Morato | Sofía Morato | None |
| 21 | 3 | Dark and light mode with the light sensor | The app changes to dark mode when the ambient light is low. | Sofía Morato | None | None |
| 22 | **4** | My matches and ratings | Students see the history of all their matches and rate the finished ones with 1 to 5 stars and an optional comment of up to 300 characters. They see the rating the other person gave them only after they rate. A match cannot be rated twice. | Sofía Morato | Sofía Morato | Sofía Arias |
| 23 | **4** | Chat with friends | Students send and read messages with a friend whose request they accepted. It is a simple chat with one conversation screen and new messages every 5 seconds while it is open. It has no read receipts and no list of conversations. | Joel Niño | Joel Niño | Daniela Martínez |
| 24 | **4** | Study mode (match settings) | A student who is going to study hides for a while (30 min, 1 hour or until the gap ends) or hides a whole gap of the week. While it is on, they do not appear as a match candidate nor as a nearby friend. | Miguel Cabrera | Miguel Cabrera | |

The new functionalities 22, 23 and 24 are explained in detail in section 4. The two apps are mirror apps for the functionalities they share, with the same backend and the same endpoints. The Flutter team, with three members, also built functionalities 19, 20, 21 and 24, which are only in the Flutter app. In the Kotlin app the chat also reports how long each message took to arrive, and that report feeds BQ 17. The changes that the Flutter and the Kotlin teams made after the Sprint 3 oral exam are in section 1.2. The Sprint 4 backend also has a fix of the login (GapFinderBackend PR #107).

### 1.2 Changes after the Sprint 3 oral exam

#### 1.2.1 Flutter

After the Sprint 3 oral exam the Flutter team made small changes to functionalities of Sprints 2 and 3. They are all in one pull request (GapFinderFrontEnd-Dart PR #90), merged at the start of Sprint 4.

| Change | Functionalities | What changed |
|---|---|---|
| Sign up form | 1 | Each field is validated with its own error under it, with character limits and blocked symbols. The phone must have 10 digits and start with 3, and the email must be @gmail.com or @outlook.com. |
| Open Tables without a connection | 13, 18 | Creating, joining and leaving a table without internet goes through the queue in SQLite. It is sent by itself when the connection returns, the student is told, and the same table is never created twice. The Join button of the list now works without a connection (queued) instead of saying that it needs one. |
| Warning on logout | 1, 18 | Before logging out, the app lists the actions that were not sent yet and the data that will be removed from the phone. |
| Offline banners | 18 | The banners show the whole message and can be read on the dark welcome screen. The repeated global offline banner was removed, so each screen shows only its own. |
| Location banner | 10 | Without a connection it shows the last location that was calculated instead of the live building. |
| Building names | 10, 11 | Buildings split in parts ("Bobo 1/2") are shown as one ("Bobo"). |
| Strategy tags in the code | 18 | The code of Joel and Miguel has the comments STORAGE, MULTITHREADING, EVENTUAL CONNECTIVITY and CACHING, like the rest of the app, so each strategy is easy to find. |
| Tests | 10, 13 | New tests for Open Tables without a connection, the building names and the location without a connection. |

#### 1.2.2 Kotlin

In the Kotlin app the first change answers the feedback of the Sprint 3 oral exam (front-kotlin PR #51). The other two are other changes of Sprint 4 (PR #52 and PR #58).

**Open Table photos without a connection**

When a student uploaded an Open Table without a connection, the photo of the table did not show up for the others. The backend sends `Cache-Control: no-cache, no-store` on every photo (the default headers of Spring Security) and Coil respects that header, so it never saved the photos to its disk cache and without a connection there was nothing to show.

The fix has three parts. Coil ignores that header for the photos (`GapFinderApplication`). The photos are downloaded to the disk cache when "Open Tables" and "My Open Tables" load online, even for tables the student has not opened (`prefetchPhotos`). The photo box shows a camera icon when the photo is missing, instead of an empty gap.

**Checked end to end on the emulator (Kotlin app, no connection while creating the table)**

1. The form is filled with the connection off (with the mandatory photo). The app shows "No connection. You can still publish". The draft is restored if the form is closed by mistake.
2. Publishing saves a `hangout.create` action in `pending_actions` with the path of the photo (a copy kept in `files/hangout_photos`) and shows "No connection: your Open Table will be published when you're back online".
3. When the connection returns, the action is sent in less than 10 seconds. The table is created with its photo, the action is deleted from the queue and the local copy of the photo is removed.
4. The photo shows in the table detail. After closing the app, turning the connection off and opening My Open Tables, the saved table shows "Last updated" and its detail still shows the photo, because it comes from the Coil disk cache.

<table><tr><td align="center" valign="top"><a href="images/s4-offlinetable-01-form-offline-with-photo.png"><img src="images/s4-offlinetable-01-form-offline-with-photo.png" width="260"></a><br><sub><b>Image 1</b>. Form without connection</sub></td><td align="center" valign="top"><a href="images/s4-offlinetable-02-queued-toast.png"><img src="images/s4-offlinetable-02-queued-toast.png" width="260"></a><br><sub><b>Image 2</b>. Queued toast</sub></td><td align="center" valign="top"><a href="images/s4-offlinetable-03-published-with-photo.png"><img src="images/s4-offlinetable-03-published-with-photo.png" width="260"></a><br><sub><b>Image 3</b>. Published with its photo</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-offlinetable-04-detail-photo-offline-after-restart.png"><img src="images/s4-offlinetable-04-detail-photo-offline-after-restart.png" width="260"></a><br><sub><b>Image 4</b>. Photo without connection after restarting the app</sub></td></tr></table>

What was not checked is the case of a different student seeing that photo on a phone that never had a connection to it (it needs two accounts on two devices). The same disk cache is used there, filled by `prefetchPhotos`.

**Saved session when the app starts**

The app always started on the first screen, so the student had to sign in every time the app was closed. Now `AppStage` starts on Home when there is a saved session (`SessionVault.memberIdNow()`). If the refresh token has expired, `HttpGateway` already wipes the session and goes back to the first screen.

**Open Tables without the map placeholder**

The Open Tables tab showed a box that said "Campus Map Placeholder". It was not a real map and it did nothing, so it was removed. The tab goes straight from the header to the list of tables.

<table><tr><td align="center" valign="top"><a href="images/s4-opentables-without-map.png"><img src="images/s4-opentables-without-map.png" width="260"></a><br><sub><b>Image 5</b>. Open Tables without the map placeholder</sub></td></tr></table>


---

## 2. Business Questions

| Dashboard # | Business Question | Type | Implemented by | Endpoint | Rationale | Answer format |
|---|---|---|---|---|---|---|
| 13 | Out of all the match ratings, what percentage received 1, 2, 3, 4 and 5 stars? | Type 3 | Sofía Morato | GET /analytics/matches/ratings-by-stars | Ratings are the first data we have about how a match went after it happened. If many ratings have 1 or 2 stars, the matches that the algorithm suggests are not working for the students. The team uses this answer to decide if the matching has to change, and if 1 and 2 stars together pass 30 %, the algorithm is updated. It changes a feature and is not shown to the student, so it is Type 3. | Five columns (1 to 5 stars) with the percentage of each one and the most common one highlighted. On top it shows the share of ratings with 1 or 2 stars. It uses the whole history, so the period filter does not change it. |
| 14 | What percentage of open tables with and without a photo ended with no participants? | Type 3 | Joel Niño | GET /analytics/open-tables/empty-by-photo | The photo of an Open Table is optional, and every optional step makes the wizard longer. If the tables without a photo end empty more often, the photo helps people join and should be promoted or made required. If there is no difference, the step can be removed. It decides about a feature, so it is Type 3. Only tables that already ended count, because someone can still join a future one. | Two columns (with photo and without photo) with the percentage of finished tables that nobody joined, and the higher one highlighted. It uses the whole history. |
| 15 | For each gap duration range (less than 1 h, 1–2 h, 2–3 h, more than 3 h), what percentage of gaps have study mode activated? | Type 3 | Miguel Cabrera | GET /analytics/gaps/study-mode-by-duration | It tells if study mode is used and in which gaps. The mode is suggested only for the gap lengths where at least 20 % of the gaps use it, and if no range reaches 10 % the feature is removed. It decides about a feature, so it is Type 3. Only finished gaps count, and a gap counts when a study period of the same student crosses it in time, never by the id of the gap, because the gaps are created again every week. | Four columns (one per range) with the percentage of gaps with study mode, and the highest one highlighted. |
| 16 | Do matches with a higher compatibility score receive better ratings? | Type 3 | Sofía Arias | GET /analytics/matches/rating-by-score?since={dateTime} | The compatibility score is what the matching uses to suggest people, so it has to predict a good meeting. If the ranges with a higher score are not better rated, the score calculation has to be adjusted. It checks a feature of the app and is not shown to the student, so it is Type 3. | Horizontal bars with the average stars of each score range (0 to 50, 50 to 100, 100 to 150, 150 to 200 and 200 or more), the number of ratings of each one and the best rated range highlighted only when it has at least 5 ratings. |
| 17 | How long does a chat message take from the tap on Send until the server saves it, when it goes out at once and when it waits in the offline queue? | Type 1 | Daniela Martínez | GET /analytics/chat/delivery-time?since={dateTime} | It tells us if the chat works on a campus where the signal comes and goes. A high share of slow direct messages points to the network or the server, and a long time after reconnecting points to the queue taking too long to send what was waiting. It is Type 1 because it measures how the app itself works. | A card with the median and the 90th percentile of the delivery time of the direct and the queued messages, the median after reconnecting, the share of messages that went through the queue and six ranges of delivery time. |

All of them are in the web dashboard (`/dashboard.html`) and come from `GET /analytics/dashboard`, which runs every query on demand over the same database. BQ 13 to 17 follow the structure of the earlier BQs. Each one has a native query in a repository that the analytics service already had, a projection, a DTO, a method in `AnalyticsService`, an endpoint in `AnalyticsController`, a field in the dashboard response and a card in the Type 3 section. Each one also has its unit tests (`AnalyticsServiceRatingsByStarsTest`, `AnalyticsServiceEmptyTablesByPhotoTest` and `AnalyticsServiceStudyModeByGapDurationTest`), and BQ 16 and BQ 17 have `AnalyticsServiceRatingByScoreRangeTest`, `ChatDeliveryReportServiceTest` and `ChatDeliveryReportServiceDeliveryTimeTest`. BQ 17 also needed a new table (`chat_delivery_reports`) and a new endpoint where the apps report the time of each message (`POST /chat-delivery-reports/user/{userId}`).

### 2.1 Numbering of the BQs

Before adding the Sprint 4 questions we numbered the BQs that were already in the backend and in the dashboard from 1 onwards (GapFinderBackend PR #110). Only the numbers changed, and no query, endpoint or question was touched. This table relates the new numbers to the Sprint 1 list.

| Dashboard # | Sprint 1 # | Business Question | Type | Implemented by | Sprint |
|---|---|---|---|---|---|
| 1 | 2 | How many location updates per hour does the backend receive from each student while they are inside a campus building? | Type 1 | Sofía Arias | 3 |
| 2 | 3 | At which step do students most often leave the Open Table creation process? | Type 2 | Group | 2 |
| 3 | 4 | How long after a gap starts do students open the app? | Type 2 | Sofía Morato | 2 (oral exam retake, built in Sprint 3) |
| 4 | 5 | Which gap durations have the lowest match coverage? | Type 2 | Miguel Cabrera | 2 |
| 5 | 6 | Which activity does the student choose most often when creating Open Tables? | Type 2 | Joel Niño | 3 |
| 6 | 7 | Which connection method leads to more accepted meetups, open tables or matches? | Type 3 | Sofía Arias | 2 |
| 7 | 8 | Which activities are never or rarely chosen when creating Open Tables? | Type 3 | Sofía Morato | 3 |
| 8 | 10 | What share of the match requests is rejected in each score range? | Type 3 | Miguel Cabrera | 3 |
| 9 | 11 | Where do the most students have free time on campus? | Type 4 | Joel Niño | 2 |
| 10 | 12 | Which careers and semesters have the highest rate of unmatched free time on campus? | Type 4 | Sofía Morato | 2 |
| 11 | 13 | Which interests are shared by the largest groups of students who are free at the same time? | Type * | Daniela Martínez | 2 |
| 12 | 14 | Which interests have the most students but the fewest Open Tables created for their activities? | Type * | Daniela Martínez | 3 |
| 13 to 17 | New | The questions of this sprint (table above) | | | 4 |

### 2.2 Why the Sprint 4 questions are new

Sprint 1 questions 1 (about calendar providers) and 9 (about visibility options) were never implemented as written, because our data cannot answer them. We only import from Google Calendar, and the app has no visibility options. The Sprint 4 features (section 4) save new data (ratings, chat messages and study periods), so we wrote new questions on that data, in the same way we did in Sprint 3 with the questions we could not answer.

| Dashboard # | Sprint 4 question | Data it uses | Why we chose it |
|---|---|---|---|
| 13 | Percentage of ratings per number of stars | `match_ratings.stars` | The ratings of My matches are the only direct opinion of the students about a match. |
| 14 | Percentage of tables with and without photo that ended empty | `open_tables.photo_url`, `open_tables.end_time` and `participants_open_tables` | The photo has been optional since Sprint 3 and we had no data on whether it helps. |
| 15 | Percentage of gaps with study mode per duration range | `gaps` and `study_periods` | Study mode is new, and the team needs to know if it is used before keeping it. |
| 16 | Average stars of the ratings per score range | `matches.score` and `match_ratings.stars` | The compatibility score is the base of the matching and the ratings are the opinion of the students, so crossing them tells if the score works. |
| 17 | Delivery time of a chat message, at once or through the queue | `chat_delivery_reports` | The chat was built to work without a connection, and this is the only data that shows how long a message really takes. |

**Evidence**

**BQ 13 (Sofía Morato)**

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-BQ13.png"><img src="images/s4-sofia-BQ13.png" width="600"></a><br><sub><b>Image 6</b>. Dashboard, BQ 13 (Type 3). Share of the ratings per number of stars, with 10 ratings, 4 stars as the most common and 20 % with 1 or 2 stars</sub></td></tr></table>

**BQ 14 (Joel Niño)**

<table><tr><td align="center" valign="top"><a href="images/s4-joel-BQ14.png"><img src="images/s4-joel-BQ14.png" width="600"></a><br><sub><b>Image 7</b>. Dashboard, BQ 14 (Type 3). Finished tables that nobody joined, 88.9 % with photo and 20.3 % without photo</sub></td></tr></table>

**BQ 15 (Miguel Cabrera)**

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-BQ15.png"><img src="images/s4-miguel-BQ15.png" width="600"></a><br><sub><b>Image 8</b>. Dashboard, BQ 15 (Type 3). Gaps with study mode per duration range</sub></td></tr></table>

The captures are from the demo server, whose data comes from the seed students. The database of the server was created before the study periods existed, and the seed only runs on a new database, so BQ 15 shows 0 % in every range there. On a new database the seed adds study periods in every range.

**BQ 16 (Sofía Arias)**

<table><tr><td align="center" valign="top"><a href="images/s4-dashboard-bq16-card.png"><img src="images/s4-dashboard-bq16-card.png" width="600"></a><br><sub><b>Image 9</b>. BQ 16 card in the analytics dashboard</sub></td></tr></table>

| Topic | Detail |
|---|---|
| Endpoint | `GET /analytics/matches/rating-by-score?since={dateTime}`. The dashboard response (`/analytics/dashboard`) has the new field `ratingByScoreRange`. |
| How it is calculated | It joins `matches.score` with `match_ratings.stars` and groups the matches in the same score ranges as BQ 8 (0-50, 50-100, 100-150, 150-200 and 200+). For each range it returns the number of ratings and the average stars. |
| Highlight | The best-rated range is highlighted only when it has at least 5 ratings, so one single rating does not decide it. |
| Why | It checks that the compatibility score really predicts a good meeting. If the high ranges are not better rated, the score calculation has to be adjusted. |
| Dashboard | New BQ 16 card with horizontal bars of the average stars per range, the sample size, the highlighted range and an empty state. |
| Tests | `AnalyticsServiceRatingByScoreRangeTest` (10 tests). |

The card in the capture shows the empty state of the highlight ("No range to highlight"). When it was taken the demo server had only one rating, and the highlight needs at least 5 ratings in a range.

**BQ 17 (Daniela Martínez)**

| Topic | Detail |
|---|---|
| Endpoints | The app reports each message with `POST /chat-delivery-reports/user/{userId}`, and the answer is read with `GET /analytics/chat/delivery-time?since={dateTime}` (30 days by default). The dashboard response (`/analytics/dashboard`) has the new field `chatDeliveryTime`. |
| What the app measures | The time from the tap on Send until the backend answers that the message was saved (`elapsedMs`). The phone's own clock sees both moments, so it does not matter if the clock of the phone and the one of the server are different. The report has the route (`DIRECT` if the message left at once, `QUEUED` if it waited in the queue), and for the queued ones the part of the wait after the connection came back (`afterReconnectMs`, from `Connectivity.onlineSince`). The report goes out after the message is shown as sent, so it does not delay the chat, and if there is no connection it waits in the same queue. |
| How it is saved | Table `chat_delivery_reports`, one report per message (unique by user and `clientId`, so a report sent twice by the queue is saved once). The backend only accepts reports of messages that the same user sent, a time between 0 and 7 days, and `afterReconnectMs` only for `QUEUED` and not longer than the whole time. A repeated report answers 409, and the app counts it as done. |
| How it is calculated | Native SQL with `percentile_cont` gives the median and the 90th percentile of each route, plus the median time after reconnecting for the queued ones. The messages are also counted in six ranges of delivery time (`<1s`, `1-3s`, `3-10s`, `10-60s`, `1-10min`, `10min+`), where a range includes its lower limit. The period filter uses the moment of the tap, so a message that waited for hours counts in the period when it was written. The answer also has the share of messages that went through the queue and the share of direct messages that took 3 seconds or more. |
| Why | It tells us if the offline chat really works on a campus where the signal comes and goes. A high share of slow direct messages points to the network or the server, and a long time after reconnecting points to the queue (WorkManager) taking too long to send what was waiting. It is Type 1 because it is about how the app itself works. |
| Dashboard | New BQ 17 card. If there are no reports, the card is empty and the other answers still show. |
| Tests | `ChatDeliveryReportServiceTest` and `ChatDeliveryReportServiceDeliveryTimeTest`. In the app, `ChatDeliveryReportTest`. |

---

## 3. Value Proposition

This section shows that the value proposition is delivered with four kinds of evidence, which are the features that the app has (3.2), the answers of the business questions (3.3), the data that the app collects (3.4) and the revenue model that this data supports (3.5). At the end we compare the first value proposition with the final app (3.6).

### 3.1 The value proposition of Sprint 1

> For college students who feel disconnected and waste their free hours on campus, our app is the most spontaneous way to connect and socialize in real time. Unlike manually coordinating by chaotic WhatsApp chats or sharing schedule captures, our app automatically synchronizes schedules and suggests micro-encounters in seconds based on mutual interests and location.

In Sprint 1 we also wrote that the obstacle for a student who spends a gap alone is not that there is nobody nearby. The obstacle is that **nobody knows who else is free**, and that reaching out first carries the risk of being ignored. From that we took six promises, and the rest of this section checks each one.

| # | Promise | Where it comes from |
|---|---|---|
| P1 | Make availability visible without anyone asking | "automatically synchronizes schedules", "nobody knows who else is free" |
| P2 | Suggest encounters by interests and location | "suggests micro-encounters in seconds based on mutual interests and location" |
| P3 | Lower the risk of reaching out first | "reaching out first carries the risk of being ignored" |
| P4 | Coordinate without chaotic group chats | "unlike manually coordinating by chaotic WhatsApp chats" |
| P5 | Give every meeting a clear ending and make sure that a free gap is never wasted | "waste their free hours on campus" |
| P6 | Work in real time on campus, where the signal comes and goes | "in real time" |

The revenue model of Sprint 1 had three sources. An institutional license paid by the university (with aggregated evidence of when and where students are free), promoted activities for student organizations inside the suggestions, and an optional premium tier that never blocks a match.

### 3.2 Evidence from the implemented features

Every promise has at least two functionalities of section 1.1 that deliver it in the app.

| Promise | Functionalities | What the student can do now |
|---|---|---|
| P1 Availability without asking | 3 Class schedule, 4 Google Calendar import, 5 Weekly gaps, 12 Nearby friends alert | The student types the schedule once or imports it from Google Calendar, and every Sunday the backend creates the free gaps of the next week. Nobody has to share a capture of their schedule or ask in a group who is free. |
| P2 Encounters by interests and location | 2 Interests, 6 Matching, 10 Building detection, 15 Favorite building and recommended Open Tables, 19 Favorite activity | From a gap the student finds someone free at the same time by career, interests or effort. The app knows the building the student is in and recommends Open Tables where they spend their free time. |
| P3 Lower the risk of reaching out | 13 Open Tables, 7 Match responses, 24 Study mode | With an Open Table the student joins an activity instead of asking a person. With study mode, the people who appear in a search are the ones who want company, so a request is less likely to be ignored. |
| P4 Coordinate without group chats | 8 Friends, 23 Chat with friends | Two friends agree on the place and the time inside the app, next to their gap. |
| P5 A clear ending and no wasted gap | 7 Matches completed automatically, 22 My matches and ratings, 20 Reminders at the usual time | Matches and Open Tables end with the gap, and the student rates the match after it. If there is no match, the reminder arrives at the time the student usually opens the app and the recommendations suggest a plan. |
| P6 Real time with a weak signal | 12 Nearby friends alert, 18 Use without a connection, 23 Chat | The alert appears when the student enters another building, the chat brings new messages every 5 seconds, and every screen shows what was saved while every action waits in a queue until the connection returns. |

### 3.3 Evidence from the business questions

The BQs check that the promises happen and tell the team what to change when they do not. The numbers below come from `GET /analytics/dashboard` of the demo server, queried on November 26, 2026. The demo server has the data of the seed students (about 200 students, more than 5800 gaps, 3785 matches and 344 Open Tables) and of our tests, so the numbers show that every question already has an answer with the data of the app. With real students the same queries give the real answer.

| Promise | BQ | What the answer shows now | What the team does with it |
|---|---|---|---|
| P1 | 9 Where students are free | Aulas is the building where the most students have gaps (87 students and 137 gaps), followed by Bobo (80 and 121). | These are the buildings where an Open Table or a promoted activity has the most people around. |
| P1 | 4 Match coverage by gap duration | Between 43.3 % (gaps of 2 to 3 hours) and 50.5 % (gaps of 1 to 2 hours) of the free minutes of each range have a match. | The gaps of 2 to 3 hours are where the match search has to improve first. |
| P2 | 11 Interests of the largest free groups | Music has 48 students free at the same time and Studying has 42. | An Open Table of those interests at that moment has people to join it. |
| P2 | 5 and 7 Activities chosen and never chosen | 10 of the 49 activities were never chosen when creating an Open Table. | The wizard preselects the favorite activity, and the unused ones are candidates to change or to promote. |
| P2 | 14 Empty Open Tables with and without a photo | 89.5 % of the 19 tables with a photo ended empty, against 20.3 % of the 325 without a photo. | With so few tables with a photo there is no proof that the photo helps, so it stays optional. |
| P3 | 8 Rejected requests by score range | Only 8.3 % to 11.5 % of the match requests are rejected in each score range. | About 9 out of 10 requests are not rejected, which answers the fear of reaching out first that we described in Sprint 1. |
| P3 | 6 Matches or Open Tables | 88.7 % of the matches and 75.9 % of the Open Tables end completed. | Most encounters that start in the app do happen, and matches are the method that works best. |
| P3 | 2 Step where the wizard is left | Participants is the step where students leave the most (23.9 % of the ones who reach it). | That step is the first one to simplify. |
| P3 | 15 Study mode by gap duration | The demo database was created before study mode existed, so every range shows 0 %. | With real use it says in which gaps study mode is used and if it stays. |
| P4, P6 | 17 Delivery time of a chat message | A message that goes out at once reaches the server in a median of 203 ms. A message written without a connection arrives a median of 1.3 s after the connection returns. | The chat works in real time online, and a message written offline is not lost. |
| P5 | 13 Ratings by number of stars | Of 12 ratings, 4 and 5 stars together are 66.7 %, and 1 and 2 stars are 16.7 %. | It is below the 30 % rule, so the matching algorithm does not need to change for now. |
| P5 | 16 Rating by compatibility score | The range of 50 to 100 points is the only one with at least 5 ratings, so it is the one highlighted (3.6 stars on average). | The score of the match is compared with the opinion of the students. |
| P5 | 3 Time to open the app after a gap starts | The most common time is 0 to 5 minutes and the average is 16.6 minutes. | The reminder of each gap is sent at the usual time of each student. |
| P5 | 12 Interests with many students and few tables | Creative writing has 51 interested students and no Open Table, and Photography has 68 students and only 2 tables. | These are the activities that a student organization can promote. |
| P6 | 1 Location updates per hour | The median is 1 update per hour for each student inside a building. | The app finds the building without flooding the backend with location updates. |

### 3.4 Collected data

Each functionality saves the data that a promise or a revenue source needs. The data is used in aggregate by the BQs, and no BQ shows the data of one student to another.

| Data | Collected by | Used by the BQs |
|---|---|---|
| Class schedules and weekly gaps | 3, 4, 5 | 4, 9, 10, 11, 15 |
| Building of the student and location updates | 10, 12 | 1, 9 |
| Matches, requests, scores and their state | 6, 7 | 4, 6, 8, 10, 16 |
| Open Tables, their activity, photo and participants | 13, 17, 19 | 2, 5, 6, 7, 12, 14 |
| Steps where the Open Table wizard was left | 14 | 2 |
| Interests of each student | 2 | 11, 12 |
| Time when the app is opened after a gap starts | 20 | 3 |
| Ratings of the matches | 22 | 13, 16 |
| Chat messages and their delivery time | 23 | 17 |
| Study periods | 24 | 15 |

### 3.5 Revenue model supported by the data

| Revenue source (Sprint 1) | What the buyer needs | Data and BQs that give it | Example of the answer today |
|---|---|---|---|
| Institutional license (university, Bienestar) | Know where and when students are free, and which students spend their free time alone | Gaps, buildings and matches. BQ 9, BQ 10 and BQ 4 | In the demo data the 2 students of Business Administration in semester 12 have 100 % of their free time without a match, which is the group that Bienestar would reach first. |
| Promoted activities for student organizations | Know which activities have demand and no offer | Interests, Open Tables and activities. BQ 11, BQ 12, BQ 7 and BQ 14 | Creative writing has 51 interested students and no Open Table, so a writing club would pay to appear there. |
| Optional premium tier | Proof that the matches are good, to offer better matches without blocking anyone | Ratings and scores. BQ 13, BQ 16 and BQ 8 | 66.7 % of the ratings have 4 or 5 stars and about 9 out of 10 requests are not rejected. |

The trust that the three sources depend on is kept by design. The BQs only use aggregated data, a student sees the rating of the other student only after rating, the chat only works between accepted friends and study mode lets a student stop being visible.

### 3.6 First value proposition compared with the final app

| Sprint 1 idea | Final implementation | Kept, changed or added |
|---|---|---|
| Automatically synchronize schedules | Manual schedule and import from Google Calendar, with the gaps created every week | **Kept.** We only import from Google Calendar, which is why Sprint 1 BQ 1 about calendar providers was not built. |
| Suggest micro encounters by interests and location | Matching by career, interests or effort, recommended Open Tables in the favorite building and the nearby friends alert | **Kept.** |
| Spontaneous and in real time | Nearby friends alert when the student enters a building, chat with new messages every 5 seconds and use without a connection | **Kept and extended.** The use without a connection was not in Sprint 1, and it is what makes real time possible on a campus with a weak signal. |
| Unlike chaotic WhatsApp chats | Chat with friends inside the app (Sprint 4) | **Added in Sprint 4.** It closes the last step that still made the student leave the app. |
| A meeting with a built in ending | Matches completed automatically and ratings of each match (Sprint 4) | **Kept and extended.** The rating gives the meeting a close and gives the team the opinion of the students. |
| Availability published only to the audience the student chooses | Study mode hides the student for a time or for a whole gap (Sprint 4) | **Changed.** There is no audience selection (friends, career, everyone). Study mode covers the main need, which is to stop being visible when the student does not want company. |
| Accounts verified with the institutional email | Accounts with email and password, with a session kept by a refresh token | **Changed.** We did not build the institutional email verification, so Sprint 1 BQ 2 was replaced in Sprint 3. |
| Personalized icebreakers | Matching that prioritizes what the two students have in common | **Changed.** The app does not write an icebreaker. |
| Notifications adapted to the sound around the student | Dark and light mode with the light sensor | **Changed.** The context aware feature reads the ambient light instead of the sound. |
| Activities learned over time | Favorite building, favorite activity and reminders at the usual time | **Kept in a simpler form.** These are the learned parts that our data allows. |

The core of the value proposition is delivered. A student sees who is free without asking, finds someone by interests and location, can join a plan without a personal request and has something to do when there is no match. The BQs show that these things happen, about 9 out of 10 match requests are not rejected and 88.7 % of the matches end completed. The data that the app collects already answers what each revenue source needs. The changes from Sprint 1 are in the parts that our data or our time did not allow (institutional email, audience selection, icebreakers and sound), and each one was replaced by a simpler feature that covers the same need. The Sprint 4 features close the loop of a meeting, because the student can talk before it, rate it after it and decide when to be visible. Section 4 explains each one, why we chose it and the value it adds.

---

## 4. New Features of Sprint 4

In Sprint 4 each person of the Flutter team built one new feature from end to end, and the Kotlin subgroup built two of them in the Kotlin app (My matches and Chat). Each one has its endpoints in the backend, its own view in the app, its BQ and the four strategies of the course (caching, local storage, multi-threading and eventual connectivity). Together the three features close the loop of a meeting between two students. They can talk before it with **Chat with friends**, decide when they want to be found with **Study mode** and rate it after it ends in **My matches**.

| # | New feature | Member | New view | Endpoints |
|---|---|---|---|---|
| 22 | **My matches and ratings** | Sofía Morato | My matches (`/my-matches`) with the rating sheet | `GET /matches/user/{userId}/history` and `POST /matches/{matchId}/ratings` |
| 23 | **Chat with friends** | Joel Niño | Chat with a friend (`/chat`) | `GET /chats/user/{userId}/with/{friendId}?afterId=` and `POST /chats/messages` |
| 24 | **Study mode** | Miguel Cabrera | Study mode (`/study-mode`) | `GET` and `POST /users/{userId}/study-mode` and `DELETE /users/{userId}/study-mode/{id}` |
| 22 | **My matches and ratings** (Kotlin) | Sofía Arias | My matches (`MyMatchesPage`) | The same two endpoints as the Flutter app |
| 23 | **Chat with friends** (Kotlin) | Daniela Martínez | Chat with a friend (`ChatPage`) | The same two endpoints as the Flutter app, and `POST /chat-delivery-reports/user/{userId}` for BQ 17 |

The endpoints are shared with the Kotlin app, so both apps work with the same data. This section goes in the order in which a student meets each feature. First the views (4.1), then what each functionality does (4.2), and then the four strategies of each functionality with the reason why each one fits that feature (4.3 to 4.6). The micro-optimizations are in section 5.

### 4.1 The new views

| Member | View | How the student gets there | What it has |
|---|---|---|---|
| Sofía Morato | **My matches** (`my_matches_view.dart`, route `/my-matches`) and its rating sheet | **Mis matches** button in the header of the Match tab | A summary with the average rating received and how many matches are left to rate, the chips Por calificar, Calificados and Todos, one card per match (photo, name, career, date, state and stars) and a bottom sheet with 5 stars and a comment with a 300 counter |
| Joel Niño | **Chat with a friend** (`chat_view.dart`, route `/chat`) | Tapping the card of a friend in Friends. Friends shows the guide text "Toca la card de un amigo para abrir su chat" and a chat icon on each card | Bubbles with the time and the state of each message (✓ sent, clock pending, ⚠ failed with a Retry button) and a text field with a send button (max 500 characters) |
| Miguel Cabrera | **Study mode** (`study_mode_view.dart`, route `/study-mode`) | Settings icon in the header of the Match tab | A switch "Estoy estudiando ahora" with the chips 30 min, 1 h and until the gap ends, the gaps of the week with an "Ocultar" switch, the active periods with "Quitar" and a countdown. The Match tab shows the banner "Modo estudio activo hasta HH:mm — no apareces en matches" and turns off the search button |
| Sofía Arias | **My matches** (`MyMatchesPage`) and its rating sheet | **My matches** button in the header of the Match tab | A summary row (average rating received and matches left to rate), three filters (To rate, Rated, All), one card per match and a bottom sheet to rate |
| Daniela Martínez | **Chat with a friend** (`ChatPage`) | Tapping the card of a friend in the Friends tab | The name of the friend in the header, the messages in time order, a text field with a send button and a status on each of my messages (Waiting to send, Retry or sent) |

**Why each view is where it is**

| View | Why it is its own screen | Why the student enters from there |
|---|---|---|
| My matches | The history grows with every match and needs its own filters and a sheet to rate, which do not fit inside the Match tab. | The Mis matches button is in the header of the Match tab, because the student looks for the matches they had in the same place where they look for new ones. |
| Chat with a friend | A conversation needs the whole screen, with the keyboard open and the bubbles above it. | Only friends can chat, so the entrance is the card of each friend in Friends. The guide text and the chat icon tell the student that the card opens the chat, so no new button was needed. |
| Study mode | It has several options (study now with a duration, hide a whole gap and see the active periods), and the student needs to see them together to know when they are hidden. | The settings icon is in the header of the Match tab, because study mode decides if the student appears in matches. While it is on, the same tab shows the banner and turns off the search, so the student never searches for a match by mistake. |

In the Flutter app, Image 10 was taken on the real test phone and the captures marked with (emulator) on an Android emulator with the app of `main`. The captures of the Kotlin app come from the Kotlin subgroup.

<table><tr><td align="center" valign="top"><a href="images/s4-match-header-entries.png"><img src="images/s4-match-header-entries.png" width="300"></a><br><sub><b>Image 10</b>. Header of the Match tab. The settings icon opens Study mode and the Mis matches button opens My matches</sub></td></tr></table>

#### 4.1.1 My matches (Sofía Morato)

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-mymatches.png"><img src="images/s4-sofia-mymatches.png" width="300"></a><br><sub><b>Image 11</b>. My matches in Calificados, with the stars the student gave and "Aún no te califica" while the other student has not rated (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-sofia-rating-sheet.png"><img src="images/s4-sofia-rating-sheet.png" width="300"></a><br><sub><b>Image 12</b>. Rating sheet with 4 stars and a comment (22/300) (emulator)</sub></td></tr></table>

#### 4.1.2 Chat with a friend (Joel Niño)

<table><tr><td align="center" valign="top"><a href="images/s4-joel-friends-guide.png"><img src="images/s4-joel-friends-guide.png" width="300"></a><br><sub><b>Image 13</b>. Friends with the guide text "Toca la card de un amigo para abrir su chat" and the chat icon on each card (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-joel-chat.png"><img src="images/s4-joel-chat.png" width="300"></a><br><sub><b>Image 14</b>. Chat with a friend, with the time of each bubble and ✓ when the message reached the server (emulator)</sub></td></tr></table>

#### 4.1.3 Study mode (Miguel Cabrera)

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-study-mode.png"><img src="images/s4-miguel-study-mode.png" width="300"></a><br><sub><b>Image 15</b>. Study mode with the switch "Estoy estudiando ahora", the durations, the gaps of the week with "Ocultar" and the study periods (emulator)</sub></td></tr></table>

#### 4.1.4 My matches in the Kotlin app (Sofía Arias)

It uses `GET /matches/user/{userId}/history` and `POST /matches/{matchId}/ratings`, the same endpoints as the Flutter app.

**New view.** `MyMatchesPage` is opened from the **My matches** button in the header of the Match tab. It has a summary row (average rating received and matches left to rate), three filters (To rate, Rated, All), one card per match and a bottom sheet to rate.

<table><tr><td align="center" valign="top"><a href="images/s4-mymatches-01-entry-button.png"><img src="images/s4-mymatches-01-entry-button.png" width="260"></a><br><sub><b>Image 16</b>. My matches button in the Match tab</sub></td><td align="center" valign="top"><a href="images/s4-mymatches-02-history-online.png"><img src="images/s4-mymatches-02-history-online.png" width="260"></a><br><sub><b>Image 17</b>. History online</sub></td><td align="center" valign="top"><a href="images/s4-mymatches-03-rating-sheet.png"><img src="images/s4-mymatches-03-rating-sheet.png" width="260"></a><br><sub><b>Image 18</b>. Rating sheet</sub></td></tr></table>

#### 4.1.5 Chat with a friend in the Kotlin app (Daniela Martínez)

The chat uses `GET /chats/user/{userId}/with/{friendId}?afterId={id}` (the messages after the last one received, at most 50 per request) and `POST /chats/messages` with `{receiverId, content, clientId}`. A 409 means the backend already had that message, and the app counts it as sent. The delivery time goes to `POST /chat-delivery-reports/user/{userId}` (BQ 17).

**New view.** `ChatPage` (`screens/home/ChatPage.kt`) is opened by tapping a friend's card in the Friends tab. Before Sprint 4 the Friends tab only listed friends and requests, so the students had to leave the app to agree on a meeting. The view has the friend's name in the header, the messages in time order (mine on one side, the friend's on the other), a text field with a send button, and a status on each of my messages, which is *Waiting to send* (clock, in the queue), *Retry* (failed, with the reason) or sent. While the chat is open and the app is in the foreground, it asks the backend for the new messages every 5 seconds.

### 4.2 The three new functionalities

**Why we chose these three.** When we planned Sprint 4 we went back to the value proposition of Sprint 1 and looked for what a student still could not do inside the app. Three things were missing around a meeting. Before it, the two students had to leave the app to agree on where to meet. After it, nothing happened, so neither the student nor the team knew if the match was good. And a student who wanted to study during a gap had no way to stop appearing in the match search and in the nearby friends alert. Each feature closes one of these, and each one is built on data that the app already had (matches, friendships and gaps). That is why one person could build each one in a sprint, with its endpoints, its view, its BQ and its four strategies. Section 3 shows how they fit the whole value proposition.

| Feature | What was missing | What it adds to the student | What it adds to the app |
|---|---|---|---|
| My matches and ratings | A match ended and nothing was left of it | A history of who they met and a way to say how it went | The first direct opinion about the quality of the matches, which BQ 13 uses |
| Chat with friends | Coordinating meant leaving the app for WhatsApp | Talking with a friend next to their gap, without leaving the app | More plans that start and end inside the app, and the messages that BQ 17 uses |
| Study mode | Every free gap made the student visible, with no way to pause it | Control of when they can be found | Better match candidates, more trust and the study periods that BQ 15 uses |

#### 4.2.1 My matches and ratings (Sofía Morato)

My matches keeps the whole history of the student and lets them rate each finished match.

| What the student does | What the app and the backend do |
|---|---|
| Opens My matches from the Match tab | The app shows every match of the student, the newest first, with the photo, name and career of the other student, the date, the state and the stars. On top it shows the average rating the student received and how many matches are left to rate. |
| Changes the chip | Por calificar, Calificados and Todos split the same history without asking the backend again. |
| Rates a finished match | The sheet asks for 1 to 5 stars and an optional comment of up to 300 characters. Only a COMPLETED match can be rated, only by its two participants and only once. A second try gets a 409, and the table has a unique key on the match and the rater, so two retries at the same time leave one rating. |
| Sees the rating of the other student | The backend sends the rating of the other student only after the student rated, so it cannot influence their own rating. If the other student has not rated yet, the card says "Aún no te califica". |
| Closes the sheet before sending | The stars and the comment stay as a draft and come back when the sheet opens again. |

**Why we chose it.** Before Sprint 4 a match ended and nothing was left of it in the app. The student could not look back at who they met or say if it went well, and the team could not know if the matching was suggesting the right people. A rating with stars is the simplest way to close a meeting, because it takes a few seconds and the comment is optional.

**Value for the app.** For the student, every meeting has a clear close, there is a history of the people they met and the average they received shows how others see their meetings. For the app, the ratings are the first direct opinion about the quality of the matches. BQ 13 turns them into a decision about the matching algorithm, and they are what the premium tier of the Sprint 1 revenue model needs to show that the matches are good. Showing the rating of the other student only after rating keeps the ratings honest, because nobody rates just to answer the other one.

#### 4.2.2 Chat with friends (Joel Niño)

The chat lets two friends talk inside the app, next to their gaps, to agree on where and when to meet.

| What the student does | What the app and the backend do |
|---|---|
| Opens a chat | The student taps the card of a friend in Friends. The chat shows the conversation with the time and the state of each bubble. |
| Sends a message | A message has up to 500 characters and cannot be empty. It can only go to a friend whose request was accepted, and any other case gets a 422. Each message has a `clientId` made on the phone, and the backend keeps it unique per sender, so a retry gets a 409 and is never saved twice. |
| Reads the new messages | While the chat is open and online, the app asks every 5 seconds only for the messages after the last one it has (`afterId`), with at most 50 per answer, so every request is small. |
| A message is refused | The bubble shows ⚠ with the reason and a Retry button, which sends it again with the same `clientId`. |

It is a simple chat on purpose, with no read receipts, no list of conversations and no websockets. Its design is the same as the chat of the Kotlin app (GapFinderFrontEnd-Dart PR #98), so both apps look alike.

**Why we chose it.** Friends and the nearby friends alert already told a student who was free and close, but to agree on the place and the time they had to move to WhatsApp, and a plan could be lost in that step. In Sprint 1 we promised to coordinate without chaotic group chats. A chat with one friend is the smallest piece that closes that step, so we left out groups, read receipts and the list of conversations, and spent the time on making it work without a connection.

**Value for the app.** The student stays in the app from the moment they see that a friend is free until they meet, so more plans start and end inside GapFinder. The chat only works between friends whose request was accepted, so it does not open a door to messages from strangers, which keeps the trust in the app. The time a message takes to reach the server is the data of BQ 17 of the Kotlin subgroup, and the same chat exists in the Kotlin app.

#### 4.2.3 Study mode (Miguel Cabrera)

Study mode lets the student stop being visible for a while without logging out or deleting their schedule.

| What the student does | What the app and the backend do |
|---|---|
| Turns on "Estoy estudiando ahora" | The student chooses 30 min, 1 h or until the gap ends, and the app remembers the last duration chosen. A period must end after it starts and lasts at most 12 hours. |
| Hides a whole gap of the week | The "Ocultar" switch of a gap creates a period with the start and the end of that gap. |
| Is studying | While a period lasts, the backend leaves the student out of the match candidates, the match requests and the nearby friends alert. The Match tab shows the study mode banner and turns off the search button. |
| Removes a period | "Quitar" removes it at once. Removing is idempotent in the backend, so a period that is already gone counts as removed. |
| The period ends | The countdown reaches zero, the banner goes away and the student is visible again without doing anything. |

**Why we chose it.** The app worked in only one direction. It made a student visible every time they had a gap, but sometimes a gap is for studying or resting. There was no way to say no in advance, so the student received requests that they could only reject one by one. That goes against the Sprint 1 promise that the student controls when they are visible. Study mode replaces the audience selection of Sprint 1 with something simpler, a switch with a time.

**Value for the app.** When the student does not want company they do not have to reject requests one by one or stop using the app, because they can hide for a while and become visible again by themselves when the period ends. The candidates of a match search get better, because the people who appear are the ones who really want company, so a request is less likely to be ignored or rejected. It also protects the privacy of the student, who is hidden from the nearby friends alert too. BQ 15 tells the team in which gaps it is used and if it should stay.

### 4.3 How the strategies fit together

In the Flutter app the three features are built on the same base from Sprint 3, so each person only had to decide what to keep in memory, what to save on the phone, what to move out of the UI thread and what to do without a connection.

| Base from Sprint 3 | File | What the new features use it for |
|---|---|---|
| One SQLite database, `gapfinder.db` | `lib/core/storage/app_database.dart` | Each feature adds its own tables in its own module with `CREATE TABLE IF NOT EXISTS`, so no table of an earlier sprint changed |
| LRU cache with an expiry policy | `lib/core/cache/lru_cache.dart` | Each feature has its own cache with the capacity and the time that fit its data |
| Pending actions queue in SQLite | `lib/core/storage/outbox_service.dart` | The rating, the message and the study period wait there until the connection returns, with one key per action so nothing is sent twice |
| Connection check and banner | `lib/core/network/connectivity_service.dart` and `OfflineAwareMixin` | Each screen shows its own banner and reloads by itself when the connection returns |
| Cleanup on logout | `lib/services/session_cleanup.dart` | A new step per feature deletes the rows, the drafts, the preferences and the cache of that student |

In the Flutter app the three features look for their data in the same order, first memory (the cache), then SQLite and then the network. The subsections of each feature follow that order, so they go caching, local storage, multi-threading and eventual connectivity.

| Strategy | My matches (Sofía Morato) | Chat (Joel Niño) | Study mode (Miguel Cabrera) |
|---|---|---|---|
| **Caching** | LRU of the history with a time that depends on its content (1 or 10 min) | LRU of the open chats with a sliding time of 5 min | LRU of the periods shared by two screens, until the nearest period ends |
| **Local storage** | SQLite `match_history` and Hive for the drafts | SQLite `chat_messages` with the state of each message | SQLite `study_periods` with `synced` and SharedPreferences for the duration |
| **Multi-threading** | `Isolate.run`, `Future.wait` and the guard `_loadSeq` | `compute` and a Future with handlers | `Isolate.run` and `Future.wait` with handlers |
| **Eventual connectivity** | Network falling back to cache, cached on network response, pending actions queue, optimistic action and generic fallback | The same five and the paused check of the polling | Network falling back to cache, cached on network response, pending actions queue, optimistic action and generic fallback |

The Kotlin app has the same two features, My matches (Sofía Arias) and Chat (Daniela Martínez). It uses Room for local storage, `TtlCache` for caching, coroutines for multi-threading and the pending actions queue with WorkManager for eventual connectivity, and its parts are inside each feature below, after the Flutter ones. The eventual connectivity strategies keep the names of Sprint 3 in each app. In the Flutter app they are the strategies of the class and the ones marked **(ours)**, which we added for the actions of the student. In the Kotlin app they are Saved data, Inform and Pending actions queue, as in the Kotlin part of the Sprint 3 deliverable.

### 4.4 My matches and ratings (Sofía Morato in Flutter and Sofía Arias in Kotlin)

#### 4.4.1 Caching

##### Flutter app (Sofía Morato)

| What is cached | Key | Maximum entries | Expiry policy | Cleared when |
|---|---|---|---|---|
| History of matches, as the backend sent it | user id | 4 | `ValueBasedExpiry`, 1 minute if there is an ACCEPTED match and 10 minutes if not | Logout (`clearHistoryCache`) |

**Why it fits My matches.** The student opens My matches from the Match tab, rates one or two matches, goes back to Match and often comes back a few minutes later to see if the other student already rated. It is the same list every time, so asking the backend for it again would only spend data and make the student wait. The time of the entry depends on what the history has. The only thing that changes the history without the student doing anything is a match that ends, because an ACCEPTED match turns into COMPLETED and can be rated. For that reason a history with an ACCEPTED match is trusted for only 1 minute, so the new match to rate shows soon. A history without one only changes when the student rates, and at that moment the app writes the new history in the cache by itself, so 10 minutes is safe. The cache keeps the history as the backend sent it, without the ratings that wait in the queue, so a rating that is not sent yet is never mixed with the data of the backend. There is one entry per student, and 4 entries cover the few accounts that a phone can have without using much memory. Pull to refresh, the return of the connection and a rating that was sent skip the cache and go to the network.

The first time the history is not in memory (`FALLO`, hits=0, size=0/4) and the second time it is (`ACIERTO`, hits=1, size=1/4).

<table><tr><td align="center" valign="top"><a href="images/s4-fn-matches_1_caching_multithreading.png"><img src="images/s4-fn-matches_1_caching_multithreading.png" width="700"></a><br><sub><b>Image 19</b>. Console of My matches with FALLO and then ACIERTO of the LRU cache</sub></td></tr></table>

##### Kotlin app (Sofía Arias)

| What is cached | Repository | Cache key | Time to live | Maximum entries | Cleared when |
|---|---|---|---|---|---|
| Match history | `MatchHistoryRepository` | member id | 1 minute if there is a match in progress, 10 minutes if not | 4 | A rating is sent (`RateCourier`) and on sign out (`Caches.clear`) |

`TtlCache` (`foundation/TtlCache.kt`) now accepts a time to live per entry (`put(key, value, ttl)`), not only one for the whole cache. The order to look for the data is memory, then Room and then the network.

**Why those times.** If a match is in progress, its state is about to change (it will finish and become ratable), so the data stays valid for only 1 minute. If every match is already closed, the history changes only when the student rates, so 10 minutes avoids repeated requests while they move between tabs. Sending a rating clears the cache, so the screen never shows the old state.

#### 4.4.2 Local storage

##### Flutter app (Sofía Morato)

| What is saved | Storage | File |
|---|---|---|
| History of matches of each student | SQLite, table `match_history (id, user_id, json, saved_at)` | `lib/data/local/sofia/match_history_dao.dart`, `sofia_database_module.dart` |
| Draft of the rating of each match (stars and comment) | Hive, box `sofia_rating_drafts` | `lib/data/local/sofia/rating_drafts_hive_store.dart` |

**Why SQLite for the history.** The history is a list of rows per student that must survive when the app closes, because a student often opens My matches right after a meeting, while walking out of a building where the signal is weak. Each match is saved as the JSON that the backend sent, because the screen always reads the whole history and never searches by a field, so there is no reason to split it in columns. The column `user_id` keeps two accounts on the same phone apart, and `saved_at` is what lets the screen say "actualizado a las HH:mm", so the student knows how old the list is. The DAO is built on the shared `JsonRowDao`, the same base that other lists of the app already used.

**Why Hive for the draft.** The draft is written on every star and every letter of the comment, so it needs a write that is small and fast. It is one value per student and match, which is exactly a key value box, and a table would be more work for the same thing. If the sheet closes by mistake or the app is closed, the student does not lose a comment of up to 300 characters. The draft is deleted when the rating is sent.

The last history that the backend answered is in SQLite. With the app closed the memory is empty, so the list of Image 21 comes from SQLite.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-matches_3_local_storage_codigo.png"><img src="images/s4-fn-matches_3_local_storage_codigo.png" width="450"></a><br><sub><b>Image 20</b>. MatchHistoryDao on top of JsonRowDao, with the table match_history (id, user_id, json, saved_at)</sub></td><td align="center" valign="top"><a href="images/s4-fn-matches_2_local_storage_eventual.png"><img src="images/s4-fn-matches_2_local_storage_eventual.png" width="300"></a><br><sub><b>Image 21</b>. My matches opened in airplane mode with the history saved in SQLite</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-fn-local_storage_base_de_datos.png"><img src="images/s4-fn-local_storage_base_de_datos.png" width="450"></a><br><sub><b>Image 22</b>. The one SQLite database of the app, gapfinder.db. AppDatabase is a singleton and each module adds its tables when the database opens (openDatabase with onOpen createModuleTables)</sub></td></tr></table>

##### Kotlin app (Sofía Arias)

The new entity is `MatchHistoryEntity` (table `match_history`, primary key `memberId` + `matchId`) with its DAO `MatchHistoryDao`, in `data/local/MatchHistoryStorage.kt`. The screen does not use the DAO directly. `LocalStore` (`matchHistoryOf`, `saveMatchHistory`, `pendingRatingsOf`, `markRatingPending`, `settleRating`) converts between `MatchHistoryItem` and the entity.

| What is saved | Entity / DAO | Screens that use it |
|---|---|---|
| History of matches with the other person's name, career, semester and photo, my rating and the rating I received | `MatchHistoryEntity` / `MatchHistoryDao` | `MyMatchesPage` |
| A rating made without a connection (`ratingPending = 1`) | `MatchHistoryEntity` (columns `myStars`, `myComment`, `ratingPending`) | `MyMatchesPage`, `RateCourier` |

The list of a user is replaced in a single transaction (`MatchHistoryDao.replace`, `@Transaction`). The database goes from version 4 to version 5 with `Migration(4, 5)`, which only creates the new table, so a student who already had the app keeps the pending actions queue. The database does not fall back to a destructive migration for this change. Every row has `memberId` and sign out calls `LocalStore.wipe`, so two accounts on the same phone do not see each other's matches.

**Why Room.** The history is a list of rows that is read ordered by date, replaced as a whole when the backend answers, and where one row changes alone when a rating is pending. It is the same reason Room was chosen for the rest of the app in Sprint 3.

<table><tr><td align="center" valign="top"><a href="images/s4-mymatches-12-room-match_history-query.png"><img src="images/s4-mymatches-12-room-match_history-query.png" width="450"></a><br><sub><b>Image 23</b>. Table match_history in Room</sub></td></tr></table>

#### 4.4.3 Multi-threading

##### Flutter app (Sofía Morato)

| Tool | Where | What it does |
|---|---|---|
| **Isolate** (`Isolate.run`) | `processMatchHistory` in `lib/viewmodels/match/match_history_processing.dart` | It parses the JSON of the history, sorts the matches from the newest, applies the ratings that wait in the queue, groups them in to rate and rated, and calculates the average rating received and how many are left to rate |
| **Future.wait** | `_loadFromNetwork` in `MyMatchesViewModel` | It reads the history from the backend and the ratings that wait in the queue at the same time |
| Guard `_loadSeq` | `refresh` in `MyMatchesViewModel` | It ignores an old answer when a newer load already started |

**Why an isolate in My matches.** The history never gets shorter, because every match the student ever had stays in it (the seed student of the captures has 42 matches to rate). The whole list is processed again every time the screen opens, every time the student rates and every time the connection returns, and it is pure CPU work that does not wait for anything, which is the case where an isolate helps the most. On the UI thread it would compete with drawing the screen right when the rating sheet closes and the card moves to Calificados. The function is top level and only receives the JSON text, the saved items and a map of ratings, because an isolate does not share memory with the app.

**Why Future.wait.** To show a rating that is not sent yet as "Pendiente de enviar", the app needs the history and the ratings in the queue before it groups the list. The two reads do not depend on each other, one goes to the network and the other one to SQLite, so waiting for one and then the other would add their times.

**Why the guard.** My matches reloads by itself in several moments, when the connection returns, when a rating leaves the queue and on pull to refresh, and these loads can overlap. The guard makes the newest load win, so a slow old answer never replaces a newer list.

The line `processMatchHistory runs in isolate` with `_RemoteRunner._remoteExecute` shows that the history is processed in a worker isolate and not in the main one.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-matches_1_caching_multithreading.png"><img src="images/s4-fn-matches_1_caching_multithreading.png" width="700"></a><br><sub><b>Image 24</b>. Console of My matches. Each processMatchHistory line runs in _RemoteRunner._remoteExecute, the worker isolate</sub></td></tr></table>

##### Kotlin app (Sofía Arias)

| Where | Tool | What it does |
|---|---|---|
| `processMatchHistory` (`data/MatchHistoryProcessing.kt`) | `withContext(Dispatchers.Default)` | Sorts the matches, splits them into "to rate" and "rated" and calculates the average rating received. It is CPU work, so it does not run on the main thread. The calculation itself is a pure function (`buildMatchHistoryView`), so it can be tested alone. |
| `pullHistory` (`MyMatchesPage`) | `coroutineScope` + `async` | Asks the backend for the history and reads the pending ratings from Room at the same time. The two results are merged when both are ready. |
| `HttpGateway` | `Dispatchers.IO` | The network call already runs on the IO dispatcher. |

**Why.** The two async calls do not depend on each other, so waiting for one and then the other would add their times. Sorting and averaging do not wait for anything and would take time from the drawing of the screen if they ran on Main.

**Test.** `MatchHistoryProcessingTest` (6 tests) on `buildMatchHistoryView`.

#### 4.4.4 Eventual connectivity

##### Flutter app (Sofía Morato)

| Strategy | Where | Why it fits My matches |
|---|---|---|
| **Network falling back to cache** | History of matches | The history changes little, so the last copy that was saved is still true when the signal is bad. Showing it with the time of the last update is better than an empty screen. |
| **Cached on network response** | Every history the backend sends | Each good answer replaces the saved copy, so the copy is always the last one the student saw. |
| **Pending actions queue** (ours) | Rate a match | A rating is done once and cannot be undone, and the student usually rates right after the meeting, which is when they are moving and the signal comes and goes. The rating must not be lost if the app closes, so it goes to the queue in SQLite with the key `match_rating:<userId>:<matchId>`. The key leaves one row however many times the student taps, and a 409 of the backend counts as sent because it only means that an earlier try arrived. |
| **Optimistic action** (ours) | The rated card | The match moves to Calificados with "Pendiente de enviar", the counter of Por calificar goes down and the Calificar button is hidden. The student sees that it worked, and the same match cannot be rated twice while it waits. |
| **Generic fallback** | Nothing saved | A first opening without a connection says so with a Reintentar button, and a photo that cannot load shows the initials of the student. |

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Open My matches with a saved history | My matches | **Network falling back to cache** | The history comes from memory, then SQLite, with the banner "Sin conexión · mostrando tus matches guardados" and the time of the last update. | Image 25, Image 28 |
| Open My matches with nothing saved | My matches | **Generic fallback** | The screen says "Sin conexión y aún no tenemos tus matches guardados" with Reintentar. | |
| Rate a finished match | Rating sheet | **Pending actions queue** | The rating goes to the queue and a message says "Sin conexión: tu calificación se enviará cuando vuelva el internet". The card shows the stars with "Pendiente de enviar" and the Calificar button is hidden, so it cannot be rated twice. | Image 26, Image 27, Image 29, Image 30 |
| The connection returns | My matches | **Pending actions queue** | The queue sends the rating, the message "Tu calificación se envió" appears and the screen reloads with the rating of the other student if they already rated. | Image 31 |
| The backend answers 409 (already rated) | None | **Pending actions queue** | It counts as sent, because the rating already exists in the backend. | |
| The backend refuses the rating | My matches | **Pending actions queue** | The screen says "No se pudo enviar tu calificación" with the reason, and the match goes back to Por calificar. | |
| The student closes the sheet while writing | Rating sheet | Local draft | The stars and the comment are kept as a draft in Hive and come back when the sheet is opened again. | |

**Evidence**

On the test phone

<table><tr><td align="center" valign="top"><a href="images/s4-fn-matches_2_local_storage_eventual.png"><img src="images/s4-fn-matches_2_local_storage_eventual.png" width="300"></a><br><sub><b>Image 25</b>. My matches opened again in airplane mode. The history comes from SQLite with "Sin conexión · mostrando tus matches guardados · actualizado a las 12:08" and 42 matches to rate</sub></td><td align="center" valign="top"><a href="images/s4-fn-matches_4_calificar_sin_conexion.png"><img src="images/s4-fn-matches_4_calificar_sin_conexion.png" width="300"></a><br><sub><b>Image 26</b>. Rating sheet in airplane mode with 5 stars, the comment "excelente" and the warning that the rating will be sent when the internet comes back</sub></td><td align="center" valign="top"><a href="images/s4-fn-matches_5_calificacion_pendiente_aviso.png"><img src="images/s4-fn-matches_5_calificacion_pendiente_aviso.png" width="300"></a><br><sub><b>Image 27</b>. The rating was saved in the queue. The same warning shows at the bottom, Por calificar went from 42 to 41 and the match left the list</sub></td></tr></table>

On the emulator, with more steps of the same flow

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-EC1.png"><img src="images/s4-sofia-EC1.png" width="300"></a><br><sub><b>Image 28</b>. My matches without connection, with the saved history and "Sin conexión · mostrando tus matches guardados · actualizado a las 19:57" (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-sofia-EC2.png"><img src="images/s4-sofia-EC2.png" width="300"></a><br><sub><b>Image 29</b>. Rating sheet without connection, with the warning that the rating will be sent when the internet comes back (emulator)</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-EC3.png"><img src="images/s4-sofia-EC3.png" width="300"></a><br><sub><b>Image 30</b>. The rating made without connection, with 5 stars and "Pendiente de enviar" (the Calificar button is gone) (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-sofia-EC4.png"><img src="images/s4-sofia-EC4.png" width="300"></a><br><sub><b>Image 31</b>. The connection came back and the same rating was sent by itself, so "Pendiente de enviar" is gone (emulator)</sub></td></tr></table>

##### Kotlin app (Sofía Arias)

| Scenario | Screen | Strategy | Behavior without a connection |
|---|---|---|---|
| Open My matches without a connection, with a saved history | `MyMatchesPage` | Saved data | Shows the history saved in Room with "No connection · Last updated ...". It reloads by itself when the connection returns. |
| Open My matches without a connection and nothing saved | `MyMatchesPage` | Inform | Shows "No connection. Your matches show up when you're back online." and recovers by itself when the connection returns. |
| Rate a finished match without a connection | Rating sheet | Pending actions queue | The rating goes to the queue (type `match.rate`) and a toast says "No connection: your rating will be sent when you're back online". The card shows the stars the student chose with the label PENDING TO SEND and the Rate button is hidden, so it cannot be rated twice. |
| The connection returns | `MyMatchesPage` | Pending actions queue | WorkManager sends the rating. While a rating is waiting and there is a connection, the screen checks the history every 5 seconds, up to 6 times. When it is sent, a toast says "Your match rating was sent" and the card shows the final rating. |
| The backend answers 409 (already rated) | `RateCourier` | Pending actions queue | A 409 counts as delivered, because the rating already exists on the backend, so retrying would never help. |
| The backend rejects the rating (other 4xx) | `RateCourier` | Pending actions queue | The action is discarded, the saved rating is reverted and a red toast says "Your offline rating could not be sent. You can rate the match again". |

<table><tr><td align="center" valign="top"><a href="images/s4-mymatches-04-rating-form-offline.png"><img src="images/s4-mymatches-04-rating-form-offline.png" width="260"></a><br><sub><b>Image 32</b>. Rating form without connection</sub></td><td align="center" valign="top"><a href="images/s4-mymatches-05-rating-queued-toast.png"><img src="images/s4-mymatches-05-rating-queued-toast.png" width="260"></a><br><sub><b>Image 33</b>. Rating saved to the queue</sub></td><td align="center" valign="top"><a href="images/s4-mymatches-06-offline-note-last-updated.png"><img src="images/s4-mymatches-06-offline-note-last-updated.png" width="260"></a><br><sub><b>Image 34</b>. Saved history with the last updated note</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-mymatches-07-card-pending-to-send.png"><img src="images/s4-mymatches-07-card-pending-to-send.png" width="260"></a><br><sub><b>Image 35</b>. Card with PENDING TO SEND</sub></td><td align="center" valign="top"><a href="images/s4-mymatches-08-rating-sent-toast.png"><img src="images/s4-mymatches-08-rating-sent-toast.png" width="260"></a><br><sub><b>Image 36</b>. Rating sent</sub></td><td align="center" valign="top"><a href="images/s4-mymatches-09-rated-after-sync.png"><img src="images/s4-mymatches-09-rated-after-sync.png" width="260"></a><br><sub><b>Image 37</b>. Card rated after the sync</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-mymatches-10-offline-nothing-saved.png"><img src="images/s4-mymatches-10-offline-nothing-saved.png" width="260"></a><br><sub><b>Image 38</b>. Without connection and nothing saved</sub></td><td align="center" valign="top"><a href="images/s4-mymatches-11-recovers-when-back-online.png"><img src="images/s4-mymatches-11-recovers-when-back-online.png" width="260"></a><br><sub><b>Image 39</b>. It recovers when the connection is back</sub></td></tr></table>

**Rationale.** The history is read many times and changes rarely, so it is shown from Room when there is no connection. A rating is something the student does once and cannot undo, so the screen does not ask them to wait for the network. It saves it in the pending actions queue that already existed from Sprint 3 and shows it as pending. A 409 is treated as success because it only means that the first try arrived and the answer was lost. The pending card hides the Rate button for the same reason the backend rejects a second rating.

### 4.5 Chat with friends (Joel Niño in Flutter and Daniela Martínez in Kotlin)

#### 4.5.1 Caching

##### Flutter app (Joel Niño)

| What is cached | Key | Maximum entries | Expiry policy | Cleared when |
|---|---|---|---|---|
| Messages of a chat | friend id | 10 | `SlidingExpiry` of 5 minutes (every read starts the time again) | Logout |

**Why it fits the chat.** A student moves between Friends and the chats of a few friends, and opening a chat again has to feel instant, like in any messaging app. With the cache the conversation shows at once without reading SQLite or the network. The sliding time is what fits a conversation. A chat that is being read stays in memory as long as it is used, and one that nobody read for 5 minutes is dropped. A fixed time would remove a chat in the middle of a conversation. Showing the saved entry first has no risk of old messages. While the chat is open the polling and every message sent update the same entry, and when the chat opens again the app shows the entry at once and then asks the server only for the messages after the last one it has. A student talks with a few friends at a time, so 10 chats are enough and the memory stays small. The cache only fills when the chat has messages.

The first time the chat is opened it is not in memory (`MISS`) and it is loaded from SQLite and the server. The second time it is in the cache (`HIT`, hits=1, size=1/10) and it shows without loading again.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-chat_1_caching.png"><img src="images/s4-fn-chat_1_caching.png" width="700"></a><br><sub><b>Image 40</b>. Console of the chat with MISS and then HIT for the chat 58 (size 1/10)</sub></td></tr></table>

##### Kotlin app (Daniela Martínez)

| What is cached | Repository | Cache key | Time to live | Maximum entries | Cleared when |
|---|---|---|---|---|---|
| Messages of a chat | `Caches.chats` (`ChatPage`) | friend id | 5 minutes | 10 | A queued message to that friend is sent or fails (`ChatCouriers`) and on sign out (`Caches.clear`) |

The order to look for the data is memory, then Room and then the network. When a chat opens, the screen looks in memory first (a "memory HIT" opens it at once), then in Room, and the polling asks the network for what is new. Every change in a message updates the memory too, so the cache never has a message that is not in Room.

**Why those times.** In a gap a student goes back and forth between the Friends tab and a few chats, so 10 entries cover the whole session, one per friend. Five minutes is long enough to open a chat again without reading Room, and short enough that a chat that was closed does not stay in memory with old data, while the open chat is kept fresh by the polling every 5 seconds. When the queue sends or rejects a message, the chat in memory is no longer up to date, so that friend's entry is removed and the next time the chat opens it is read from Room.

#### 4.5.2 Local storage

##### Flutter app (Joel Niño)

| What is saved | Storage | File |
|---|---|---|
| Messages of each chat with their state (sent, pending, failed) | SQLite, table `chat_messages (client_id, server_id, user_id, friend_id, sender_id, content, created_at, status)` | `lib/data/local/joel/chat_message_dao.dart`, `joel_database_module.dart` |

**Why SQLite for the chat.** A chat is a list that grows one message at a time and is always read in order. Each message also changes on its own, because it goes from pending to sent or to failed, so the table is updated row by row by its `client_id`. When an answer of the server brings many messages, they are saved in a batch inside one transaction, which is one write instead of many and never leaves a chat half saved. The `status` column is what lets a pending message survive when the app closes, so after opening the app again the bubble still shows the clock until the queue sends it. The columns `user_id` and `friend_id` keep each conversation and each account apart.

The capture of the chat was taken with the app opened again without internet, and the saved messages are still there.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-chat_6_local_storage_codigo.png"><img src="images/s4-fn-chat_6_local_storage_codigo.png" width="450"></a><br><sub><b>Image 41</b>. ChatMessageDao with the table chat_messages, saved with db.transaction and batch.insert (ConflictAlgorithm.replace)</sub></td><td align="center" valign="top"><a href="images/s4-fn-chat_3_local_storage.png"><img src="images/s4-fn-chat_3_local_storage.png" width="300"></a><br><sub><b>Image 42</b>. The chat opened again in airplane mode with the messages saved in SQLite</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-fn-local_storage_base_de_datos.png"><img src="images/s4-fn-local_storage_base_de_datos.png" width="450"></a><br><sub><b>Image 43</b>. The one SQLite database of the app, gapfinder.db. AppDatabase is a singleton and each module adds its tables when the database opens (openDatabase with onOpen createModuleTables)</sub></td></tr></table>

##### Kotlin app (Daniela Martínez)

The new entity is `ChatMessageEntity` (table `chat_messages`, primary key `clientId`) with its DAO `ChatMessageDao`, in `data/local/ChatMessageStorage.kt`. The screen does not use the DAO directly. `LocalStore` (`chatWith`, `saveChatPage`, `saveChatMessage`, `markChatSent`, `markChatFailed`, `markChatPending`) converts between `ChatMessage` and the entity.

| What is saved | Entity / DAO | Screens that use it |
|---|---|---|
| The messages of each conversation with a friend, with content, sender, date and the status `SENT`, `PENDING` or `FAILED` (with the reason when it failed) | `ChatMessageEntity` / `ChatMessageDao` | `ChatPage` |
| A message written without a connection (`status = PENDING`) | `ChatMessageEntity` | `ChatPage`, `ChatCouriers` |

The key is `clientId`, the UUID that the app creates for each message. The same message never appears twice, because when it arrives from the backend it replaces the local copy. `serverId` stays empty until the message comes back in the GET of the conversation. The batch that arrives from the backend is saved in a single transaction (`ChatMessageDao.saveFromServer`, `@Transaction`). Only the messages of the backend are written there, so the pending and failed ones are not touched. The conversation is read ordered by `createdAt` and `serverId` for a `memberId` and a `friendId` (`ChatMessageDao.conversation`). The database goes from version 5 to version 6 with `Migration(5, 6)`, which only creates the new table, so a student who already had the app keeps the pending actions queue and the match history. The database does not fall back to a destructive migration for this change. Every row has `memberId` and sign out calls `LocalStore.wipe`, so two accounts on the same phone do not see each other's chats.

**Why Room.** A conversation is a list of rows that is read in order, filtered by user and friend, merged with what arrives from the backend, and where one row changes alone when a pending message is confirmed or fails. It is the same reason Room was chosen for the rest of the app in Sprint 3, and the queue that sends the pending messages already lives in the same database.

#### 4.5.3 Multi-threading

##### Flutter app (Joel Niño)

| Tool | Where | What it does |
|---|---|---|
| **Isolate** (`compute`) | `mergeChatMessages` in `lib/viewmodels/friends/chat_processing.dart` | It parses the JSON of the new messages, joins them with the saved ones, removes the repeated ones by `clientId` and sorts them |
| **Future with handlers** (`then`, `catchError` and `whenComplete`) | Sending a message in `ChatViewModel` | The message is sent without waiting, and each handler sets the state of the bubble |

**Why an isolate in the chat.** The merge runs every time the chat opens and on every poll that brings messages, which can be every 5 seconds. That is exactly while the student is typing, so the UI thread has to stay free for the keyboard and the text field. Joining two lists, removing the repeated messages and sorting them is CPU work that does not wait for anything, so it goes to another isolate with `compute`. `mergeChatMessages` is a top level function that only receives simple data (maps and JSON text), because an isolate does not share memory with the app.

**Why a Future with handlers to send.** In a chat the student sends several messages in a row and should never wait for one to send the next. The send is not awaited, so the bubble shows at once. Each result has its own handler. `then` marks the bubble as sent, `catchError` decides between the queue (no network, clock) and failed (the backend refused it, ⚠ with the reason), and `whenComplete` refreshes the screen.

The timers of the chat (the polling) run on the same thread as the UI, so we do not present them as multi-threading.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-chat_2_multithreading.png"><img src="images/s4-fn-chat_2_multithreading.png" width="450"></a><br><sub><b>Image 44</b>. ChatViewModel with the comment MULTITHREADING JOEL and compute(mergeChatMessages, payload)</sub></td></tr></table>

##### Kotlin app (Daniela Martínez)

| Where | Tool | What it does |
|---|---|---|
| `processChatPage` (`data/ChatProcessing.kt`) | `withContext(Dispatchers.Default)` | Reads the JSON of the GET, merges it with the saved messages, removes the repeated ones by `clientId` and sorts them by date. It is CPU work that grows with the conversation, so it does not run on the main thread. The merge itself is a pure function (`mergeChat`), so it can be tested alone. |
| `mergeChatOffMain` (`data/ChatProcessing.kt`) | `withContext(Dispatchers.Default)` | A single change (a new message, a message that was sent or that failed) is also merged away from the main thread. |
| `refresh` (`ChatPage`) | `coroutineScope` + `async` | Asks the backend for the new messages and reads the saved conversation from Room at the same time. The two results are merged when both are ready. |
| `send` (`ChatPage`) | `coroutineScope` + `async` | The POST leaves at once while the message is saved in Room and shown on the screen. The report of BQ 17 goes after the message is shown as sent. |
| Polling of the chat (`ChatPage`) | `LaunchedEffect` + `repeatOnLifecycle` | Asks for the new messages every 5 seconds only while the chat is open and the app is in the foreground. It stops without a connection and when the student leaves the chat. |
| `HttpGateway` | `Dispatchers.IO` | The network call already runs on the IO dispatcher. |

**Why.** The GET and the read of Room do not depend on each other, so waiting for one and then the other would add their times. In the same way, the POST does not need to wait for Room, so the message appears on the screen without waiting for the network. Parsing, merging and sorting do not wait for anything and would take time from the drawing of the list if they ran on Main. The polling lives only while the screen is visible so it does not waste battery or network.

**Tests.** `ChatProcessingTest` (merge, duplicates and order) and `ChatDeliveryReportTest` (the delivery time that BQ 17 reports).

#### 4.5.4 Eventual connectivity

##### Flutter app (Joel Niño)

| Strategy | Where | Why it fits the chat |
|---|---|---|
| **Network falling back to cache** | Messages of a chat | The student needs to read the conversation even without a connection, for example to check where they agreed to meet. |
| **Cached on network response** | Every message the backend sends | The saved chat always has the last messages the student saw. |
| **Pending actions queue** (ours) | Send a message | A message written without a connection must not be lost. It waits in the queue with the key `chat_message:<userId>:<clientId>`, so many messages wait in order and each one is sent once. The `clientId` is made on the phone, so a retry is safe and the backend answers 409 to a repeated one. |
| **Optimistic action** (ours) | The new bubble | The bubble shows at once with a clock, like in any messaging app, and changes to ✓ when it reaches the server. |
| **Paused check** (ours) | Polling of the chat | Asking every 5 seconds without a connection would only fail and spend battery, so the polling stops and starts again when the connection returns. |
| **Generic fallback** | Nothing saved | A chat with nothing saved says so with the name of the friend. |

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Open a chat | Chat | **Network falling back to cache** | The messages saved in SQLite are shown with the banner "No connection · showing saved messages. New ones go out when you're back online". | Image 45, Image 48 |
| Open a chat with nothing saved | Chat | **Generic fallback** | The screen says "No connection and no saved messages with <name> yet." | |
| Send a message | Chat | **Pending actions queue** | The message gets a `clientId`, is saved in SQLite as pending, the bubble shows a clock and the action goes to the queue. A message says "No connection: your message will be sent when you're back online". | Image 46, Image 48 |
| The connection returns | Chat | **Pending actions queue** | The queue sends the message and the bubble changes to sent (✓). | Image 47, Image 49 |
| The backend refuses a message | Chat | **Pending actions queue** | The bubble changes to failed (⚠) and shows the reason with a Retry button. | |
| The same message arrives twice | None | **Pending actions queue** | The backend answers 409 for a repeated `clientId`, which counts as sent, so the message is never stored twice. | |
| New messages while the chat is open | Chat | **Paused check** | The app asks for the messages after the last one it has every 5 seconds, only while the chat is open and online. Without a connection it stops, and it starts again when the connection returns. | |

**Evidence**

On the test phone

<table><tr><td align="center" valign="top"><a href="images/s4-fn-chat_3_local_storage.png"><img src="images/s4-fn-chat_3_local_storage.png" width="300"></a><br><sub><b>Image 45</b>. The chat opened again in airplane mode. The banner says there is no connection and the three saved messages are still there with ✓</sub></td><td align="center" valign="top"><a href="images/s4-fn-chat_4_eventual_pendiente.png"><img src="images/s4-fn-chat_4_eventual_pendiente.png" width="300"></a><br><sub><b>Image 46</b>. Two messages sent in airplane mode ("Prueba" and "Jajajajaja") with the clock (pending) and "No connection: your message will be sent when you’re back online"</sub></td><td align="center" valign="top"><a href="images/s4-fn-chat_5_eventual_enviado.png"><img src="images/s4-fn-chat_5_eventual_enviado.png" width="300"></a><br><sub><b>Image 47</b>. The Wi Fi came back and the same two messages were sent by themselves, so the clock changed to ✓</sub></td></tr></table>

On the emulator, with more steps of the same flow

<table><tr><td align="center" valign="top"><a href="images/s4-joel-EC1.png"><img src="images/s4-joel-EC1.png" width="300"></a><br><sub><b>Image 48</b>. Chat without connection, with the banner, the two saved messages and the new one with the clock (pending) (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-joel-EC2.png"><img src="images/s4-joel-EC2.png" width="300"></a><br><sub><b>Image 49</b>. The connection came back and "Te escribo sin internet" was sent by itself, so it shows ✓ (emulator)</sub></td></tr></table>

##### Kotlin app (Daniela Martínez)

`NetworkMonitor` and `Connectivity` (Sprint 3) are the base of this section. In Sprint 4 `Connectivity` also remembers when the connection came back (`onlineSince`), and BQ 17 uses it.

| Scenario | Screen | Strategy | Behavior without a connection |
|---|---|---|---|
| Open a chat without a connection, with saved messages | `ChatPage` | Saved data | Shows the messages saved in Room with "No connection · showing saved messages. New ones go out when you're back online". The polling every 5 seconds does not run and starts again by itself when the connection returns. |
| Open a chat without a connection and nothing saved | `ChatPage` | Inform | Shows "No connection and no saved messages with {name} yet." |
| Send a message without a connection | `ChatPage` | Pending actions queue | The message is saved in Room as pending (the bubble shows *Waiting to send*) and goes to the queue (type `chat.send`). A toast says "No connection: your message will be sent when you're back online". |
| The first try fails halfway, with a connection | `ChatPage` | Pending actions queue | The message goes to the queue with the same `clientId`, so the backend cannot save it twice. |
| The connection returns | `OutboxWorker` | Pending actions queue | WorkManager sends the messages in the order they were written. A toast says "Your message was sent". The next poll brings the confirmed messages and they replace the pending copies by `clientId`, so none appears twice. The delivery time is reported for BQ 17. |
| The backend answers 409 (already saved) | `ChatCouriers` | Pending actions queue | A 409 counts as delivered, because the message is already on the backend. |
| The backend rejects the message (400 or 422) | `ChatPage` / `ChatCouriers` | Inform | The message is marked as failed with the reason ("You can only message friends", or "This message can't be sent (empty or longer than 500 characters)") and a Retry button. Retry sends it again with the same `clientId`. If the rejection arrives from the queue, a toast says "A message couldn't be sent. Open the chat and tap Retry". |


**Rationale.** A chat message is something the student writes once and expects to arrive, so the screen does not ask them to wait for the network. It saves the message in Room and in the pending actions queue that already existed from Sprint 3, and it shows it as waiting. The queue keeps the order of the messages, and the `clientId` makes sending a message again safe. The messages already seen are read many times, so they are shown from Room when there is no connection. The polling stops without a connection because it would only fail and waste battery.

### 4.6 Study mode (Miguel Cabrera)

#### 4.6.1 Caching

| What is cached | Key | Maximum entries | Expiry policy | Cleared when |
|---|---|---|---|---|
| Study periods, shared by the study mode screen and the Match tab | user id | 4 | `ValueBasedExpiry`, it expires at the nearest end time of the periods, or after 5 minutes if there are none | Logout |

**Why it fits study mode.** The same periods are needed by two screens, the study mode screen and the Match tab, which shows the banner and turns off the search button. The Match tab is where the student searches for a match, so it has to know at once if the student is studying. With one cache shared by both screens, turning the mode on in one is known at once by the other, without reading SQLite or asking the backend again, and both screens always agree. The time of the entry is the moment when the data stops being true. When the nearest period ends the student is visible again, so the entry expires exactly then. The next read is a miss, the periods are read again and both screens update by themselves, so the banner goes away on time. With no periods the entry lives 5 minutes, so a period made from another phone also shows up. There is one entry per student, so 4 entries are enough.

After the first read (`FALLO`) the periods come from memory in every next read (`ACIERTO`, hits up to 6, size=1/4). The FALLO line already shows expired=1, because an earlier entry had expired, so that read went to SQLite and the next ones came from memory again.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-estudio_1_caching_multithreading.png"><img src="images/s4-fn-estudio_1_caching_multithreading.png" width="700"></a><br><sub><b>Image 50</b>. Console of study mode with one FALLO and then ACIERTO six times</sub></td></tr></table>

#### 4.6.2 Local storage

| What is saved | Storage | File |
|---|---|---|
| Study periods of the student, with `synced` | SQLite, table `study_periods` | `lib/data/local/miguel/study_period_dao.dart`, `miguel_database_module.dart` |
| Preferred duration of the study mode | SharedPreferences, key `study_default_minutes:<userId>` | `lib/data/local/miguel/study_mode_prefs.dart` |

**Why SQLite for the periods.** Study mode has to work when the student turns it on, also without a signal, so the period is saved on the phone first. The periods are rows with a start, an end, their `clientId` and the id of the backend, they are removed one by one and the ones that ended are deleted. The column `synced` says if the backend already has the period, and that decides what removing it means. If the period never left the phone, removing it only cancels its pending send. If it is already in the backend, a DELETE goes to the queue.

**Why SharedPreferences for the duration.** It is one number per student, read when the screen opens to select the chip that the student used last time.

A period created without internet stays in SQLite with `synced = 0` until it is sent, so study mode works without internet and the period shows at once.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-estudio_4_local_storage_codigo.png"><img src="images/s4-fn-estudio_4_local_storage_codigo.png" width="450"></a><br><sub><b>Image 51</b>. StudyPeriodDao with the table study_periods and the column synced, saved with db.insert (ConflictAlgorithm.replace)</sub></td><td align="center" valign="top"><a href="images/s4-fn-estudio_2_local_storage_eventual_pendiente.png"><img src="images/s4-fn-estudio_2_local_storage_eventual_pendiente.png" width="300"></a><br><sub><b>Image 52</b>. The period created in airplane mode, saved with synced = 0 and shown as "Pendiente de enviar"</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-fn-local_storage_base_de_datos.png"><img src="images/s4-fn-local_storage_base_de_datos.png" width="450"></a><br><sub><b>Image 53</b>. The one SQLite database of the app, gapfinder.db. AppDatabase is a singleton and each module adds its tables when the database opens (openDatabase with onOpen createModuleTables)</sub></td></tr></table>

#### 4.6.3 Multi-threading

| Tool | Where | What it does |
|---|---|---|
| **Isolate** (`Isolate.run`) | `buildStudyPlan` in `lib/viewmodels/match/study_plan_processing.dart` | It sorts the periods, joins the ones that overlap in one pass and crosses them with the gaps of the week to know which gaps are hidden and until when |
| **Future.wait** with handlers | `refresh` in `StudyModeViewModel` | It asks the backend for the gaps of the week and the study periods at the same time and handles the answer with `then`, `catchError` and `whenComplete` |

**Why an isolate in study mode.** The plan crosses two lists, all the gaps of the week and all the periods, and it is calculated again on every change, when the screen loads, when the student turns the mode on, hides a gap or removes a period. That happens right when the student taps a switch, so the switch and the countdown must not stop while it runs. It is CPU work that does not wait for anything, so it runs in another isolate, and an older plan that finishes late is ignored. The Match tab only needs to know until when the student is studying, which is a very small calculation, so it does it directly and does not pay the cost of starting an isolate.

**Why Future.wait with handlers.** The gaps of the week and the periods come from two endpoints that do not depend on each other, and the plan needs both, so they are asked at the same time. The screen already shows what was saved while it waits. `then` merges the answer with the periods that wait in the queue, `catchError` keeps the saved data on screen if the network fails, and `whenComplete` turns off the loading.

The countdown of study mode runs on the same thread as the UI, so we do not present it as multi-threading.

Each `buildStudyPlan runs in isolate` line with `_RemoteRunner._remoteExecute` shows that the plan is calculated in a worker isolate every time the screen changes.

<table><tr><td align="center" valign="top"><a href="images/s4-fn-estudio_1_caching_multithreading.png"><img src="images/s4-fn-estudio_1_caching_multithreading.png" width="700"></a><br><sub><b>Image 54</b>. Console of study mode. Every buildStudyPlan line runs in _RemoteRunner._remoteExecute, the worker isolate</sub></td></tr></table>

#### 4.6.4 Eventual connectivity

| Strategy | Where | Why it fits study mode |
|---|---|---|
| **Network falling back to cache** | Gaps and study periods | The periods are needed to know if the student is hidden, also without a connection, so the saved ones are shown with the banner. |
| **Cached on network response** | Every list of periods the backend sends | The saved periods are always the last ones the backend confirmed. |
| **Pending actions queue** (ours) | Turn on or remove a period | The student usually turns study mode on in places without a good signal, like the library or a classroom. The period goes to the queue with the key `study_mode:<userId>:<clientId>` and reaches the backend later, and a 409 for a repeated `clientId` counts as sent. |
| **Optimistic action** (ours) | The period and the Match banner | The period shows at once with "Pendiente de enviar" and the Match tab shows the banner at once, so the student knows they are hidden from that moment. |
| **Generic fallback** | Nothing saved | Each list with nothing saved shows its own message, like "No tienes periodos de estudio activos", and the switch still works with 30 min or 1 h. |

| Scenario | Screen | Strategy | What happens without a connection | Evidence |
|---|---|---|---|---|
| Open study mode | Study mode | **Network falling back to cache** | The gaps and periods saved in SQLite are shown with the banner "Sin conexión · tus cambios se enviarán cuando vuelva". | Image 55, Image 57 |
| Turn on study mode | Study mode | **Pending actions queue** | The period is saved with `synced = 0`, applied at once and queued. The message says "Se sincronizará al volver la conexión" and the period shows "Pendiente de enviar". | Image 55, Image 57 |
| Remove a period that never reached the backend | Study mode | **Pending actions queue** | The pending POST is cancelled and the period is deleted from the phone, so nothing is sent. | |
| Remove a period that is already in the backend | Study mode | **Pending actions queue** | A DELETE is queued and sent when the connection returns. | |
| See the Match tab while studying | Match | **Network falling back to cache** | The banner "Modo estudio activo hasta HH:mm — no apareces en matches" comes from the saved periods. The Match tab also shows "Quita el modo estudio para buscar un match", and without a connection "Buscar un match necesita conexión". | Image 58 |
| The connection returns | Study mode | **Pending actions queue** | The queue sends the periods and the screen reloads from the backend. | Image 56, Image 59 |

**Evidence**

On the test phone

<table><tr><td align="center" valign="top"><a href="images/s4-fn-estudio_2_local_storage_eventual_pendiente.png"><img src="images/s4-fn-estudio_2_local_storage_eventual_pendiente.png" width="300"></a><br><sub><b>Image 55</b>. Study mode turned on in airplane mode. The banner says the changes will be sent when the connection returns and the period 12:28 to 13:28 shows "Pendiente de enviar"</sub></td><td align="center" valign="top"><a href="images/s4-fn-estudio_3_eventual_enviado.png"><img src="images/s4-fn-estudio_3_eventual_enviado.png" width="300"></a><br><sub><b>Image 56</b>. The Wi Fi came back. It is the same period 12:28 to 13:28, now without "Pendiente de enviar" and with the countdown "Termina en 58:59"</sub></td></tr></table>

On the emulator, with more steps of the same flow

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-EC1.png"><img src="images/s4-miguel-EC1.png" width="300"></a><br><sub><b>Image 57</b>. Study mode turned on without connection (30 min), with the countdown, the period in "Pendiente de enviar" and "Se sincronizará al volver la conexión" (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-miguel-EC2.png"><img src="images/s4-miguel-EC2.png" width="300"></a><br><sub><b>Image 58</b>. Match tab without connection, with the study mode banner and the search turned off (emulator)</sub></td><td align="center" valign="top"><a href="images/s4-miguel-EC3.png"><img src="images/s4-miguel-EC3.png" width="300"></a><br><sub><b>Image 59</b>. The connection came back and the period was sent, so "Pendiente de enviar" is gone (emulator)</sub></td></tr></table>


---

## 5. Micro-optimizations

### 5.1 How we measured

Each person of the Flutter team designed and implemented one micro-optimization on code that already existed from Sprints 2 and 3. All three are based on topics of the course, and none of them changes how the app looks or behaves.

| Topic | How we did it |
|---|---|
| Device and mode | Every number of the Flutter micro-optimizations (5.3 to 5.5) was measured on a real Android phone (screen density ×1.875) in profile mode (`flutter run --profile`), never in debug or on an emulator. Only the app captures marked with (emulator) were taken on an Android emulator (Pixel 7) with the app of `main`, and the dashboard captures of section 2 in the browser. |
| Kotlin app | The numbers of Sofía Arias (5.7) were measured on an Android emulator with `dumpsys gfxinfo` and `/proc/<pid>/stat`, so they are an estimate and are not compared with the ones of the Flutter app. |
| Account and data | We used the seed student `mateo.garcia@uniandes.edu.co`, with 29 friends and 4 pending requests. The database had 325 Open Tables (270 open). With three items no optimization shows, so we measured the worst realistic case. |
| Logs | Before the micro-optimizations we added measurement logs (`lib/core/perf/perf_log.dart`, GapFinderFrontEnd-Dart PR #94). They only print with `--dart-define=PERF_LOGS=true`, so the normal APK stays clean. Every line has the format `[PERF][<tag>] t=<ms since main()> <message>`. Nobody changed these logs in their branch, so the same logs measured the before and the after. |
| Profiling tool | We used Flutter DevTools (CPU Profiler, Network, Logging, Memory and App Size). The logs give the exact number and DevTools confirms it from outside. |
| Runs | We did the same steps 3 times before (c1, c2, c3) on `main` with the logs and without the change, and 3 times after with the change. We report the average. **Improvement (%) = (before − after) / before × 100.** |

### 5.2 Summary

| # | Micro-optimization | Member | Main metric | Before | After | Improvement |
|---|---|---|---|---|---|---|
| 1 | Build each tab only when it is opened | Miguel Cabrera | HTTP requests in the first 10 s | 43 | 5 | **88.4 %** |
| 1 | | | Data downloaded in the first 10 s | 203.4 KB | 3.4 KB | **98.3 %** |
| 1 | | | CPU time at start (CPU Profiler) | ≈ 6.3 s | ≈ 222 ms | **≈ 96 %** |
| 2 | Pause the background work when the app is hidden | Joel Niño | Requests with the app hidden (≈ 5 min) | 60.7 | 0 | **100 %** |
| 2 | | | Chat polls with the app hidden (≈ 5 min) | 60.3 | 0 | **100 %** |
| 3 | Logos at the size they are drawn | Sofía Morato | Image cache after opening Match | 14.0 MB | 0.2 MB | **98.6 %** |
| 3 | | | Logos inside the APK | 1.1 MB | 88.1 KB | **92.3 %** |

The micro-optimizations of the Kotlin app are in section 5.7, with their own way of measuring.

### 5.3 Miguel Cabrera, build each tab only when it is opened

**From the course.** One of the common performance bug patterns is *wasted work on UI that is not visible*. It also touches HTTP requests, which the course lists as a point of performance failure.

**The problem.** In `lib/views/main/main_view.dart`, the `IndexedStack` of the home screen built the 5 tabs when the app opened, and each tab created its ViewModel, which loaded data from the network. The student only sees Schedule, but the app also asked for all the friendships and the gap of each friend (Friends), the 325 Open Tables with a participants request per open table and two location requests (Open Tables), and the data of Match and Recommendations.

**The change.** Each tab and its ViewModel are created the first time the student opens that tab, and after that the tab stays alive as before. The first opening does not call `refresh()`, because `init()` of the new ViewModel already loads the data, so there is no double load. (GapFinderFrontEnd-Dart PR #97)

```dart
// Micro-optimización (lazy tabs): a tab and its ViewModel are built only the first time it is opened
final Set<int> _visited = {};

Widget build(BuildContext context) {
  final vm = context.watch<MainViewModel>();
  // Covers the first tab, the one restored from the last session and the ones opened from a reminder
  _visited.add(vm.selectedIndex);

  return Scaffold(
    body: IndexedStack(
      index: vm.selectedIndex,
      children: [
        for (var i = 0; i < widget.tabs.length; i++)
          // A tab that was never opened is an empty box that reads no ViewModel
          _visited.contains(i) ? widget.tabs[i] : const SizedBox.shrink(),
      ],
    ),
    bottomNavigationBar: BottomNav(activeTab: vm.activeTabId, onTab: _onTabChanged),
  );
}
```

**How we measured.** With the session of Mateo already open, we closed the app completely, opened it with `flutter run --profile` and left it on Schedule for 10 seconds without touching it. Ten seconds after the first frame the app prints `[PERF][startup] summary 10s` with the requests that went out, the ones that finished, the bytes and the tabs created. Then, in DevTools, we loaded all the CPU samples of the start (sampling rate low, **Load all CPU samples**) and opened Network.

**Results**

| Metric | c1 | c2 | c3 | Average |
|---|---|---|---|---|
| Requests in the first 10 s, before | 43 | 43 | 43 | **43** |
| Requests in the first 10 s, after | 5 | 5 | 5 | **5** |
| Data downloaded, before | 203.4 KB | 203.4 KB | 203.4 KB | **203.4 KB** |
| Data downloaded, after | 3.4 KB | 3.4 KB | 3.4 KB | **3.4 KB** |
| Tabs created at start, before | 5 | 5 | 5 | **5** |
| Tabs created at start, after | 1 | 1 | 1 | **1** |
| CPU Profiler duration of the start, before | 4.1 s (3303 samples) | Bar cut in the capture | 8.5 s (6908 samples) | **≈ 6.3 s** |
| CPU Profiler duration of the start, after | 45.6 ms (137 samples) | 398.7 ms (351 samples) | 223.0 ms (197 samples) | **≈ 222 ms** |

The requests, the data and the tabs were the same in the 3 runs of each side, so the result is stable. In the capture of the second run before the change the samples are loaded, but the bottom bar with the duration was cut, so the average of the CPU uses c1 and c3. These are the log lines that support the table.

| | Before | After |
|---|---|---|
| `summary 10s` | `requests=43 (completed=43 pending=0) bytes=203.4KB tabs=5 (Schedule,Friends,Match,OpenTables,Recommendations)` | `requests=5 (completed=5 pending=0) bytes=3.4KB tabs=1 (Schedule)` |
| `[PERF][tab] ... created` | Schedule, Friends, Match, OpenTables, Recommendations and LocationBanner (6 lines) | Only Schedule (1 line) |

The full lines of the 3 runs are in [before](images/s4-miguel-m1-before-logs.txt) and [after](images/s4-miguel-m1-after-logs.txt).

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-m1-before-cpu.png"><img src="images/s4-miguel-m1-before-cpu.png" width="450"></a><br><sub><b>Image 60</b>. Before, CPU Profiler of the start with 4.1 s and 3303 samples, spent on building and drawing 5 tabs</sub></td><td align="center" valign="top"><a href="images/s4-miguel-m1-after-cpu.png"><img src="images/s4-miguel-m1-after-cpu.png" width="450"></a><br><sub><b>Image 61</b>. After, CPU Profiler of the start with 45.6 ms and 137 samples, only the start of Schedule and a few socket calls</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-miguel-m1-before-network.png"><img src="images/s4-miguel-m1-before-network.png" width="450"></a><br><sub><b>Image 62</b>. Before, Network with the requests after the start (DevTools was opened after the first 10 s, see the note below)</sub></td><td align="center" valign="top"><a href="images/s4-miguel-m1-after-network.png"><img src="images/s4-miguel-m1-after-network.png" width="450"></a><br><sub><b>Image 63</b>. After, Network with only the check of notifications every 10 s and no request to /friendships or /open-tables</sub></td></tr></table>

DevTools only records the network from the moment it is opened, and it was opened after the first 10 seconds. That is why the Network captures show the requests that come after the start, and the `summary 10s` line is the count of the first 10 seconds.

**Conclusion.** When the app opens it no longer makes 38 requests and downloads about 200 KB that the student never sees, and the start uses much less CPU. A tab that is not opened spends no network, CPU or memory.

### 5.4 Joel Niño, pause the background work when the app is hidden

**From the course.** Topic 12 asks to *use the lifecycle methods well to avoid memory and energy leaks*. It is the example of the class, a location listener that is not released when the app goes to the background and keeps spending battery.

**The problem.** Three things kept working with the app hidden.

| File | What kept running |
|---|---|
| `current_location_view_model.dart` | A timer every 2 minutes that reads the GPS with high accuracy and sends 2 requests |
| `chat_view_model.dart` | The chat asks the server for new messages every 5 seconds |
| `theme_controller.dart` | The light sensor stays on all the time |

**The change.** The three classes listen to the lifecycle of the app (`AppLifecycleListener`). When the app goes to `paused` or `hidden`, they stop the timer, the polling and the sensor. When it comes back (`resumed`), they start again and update at once, so the student sees the same as before. The chat also does not restart the polling if the network comes back while the app is hidden. (GapFinderFrontEnd-Dart PR #95)

```dart
// current_location_view_model.dart
// Micro-optimización (lifecycle): the 2 min timer and the GPS listener stop while the app is in the background
void handleAppLifecycle(AppLifecycleState state) {
  if (state == AppLifecycleState.paused || state == AppLifecycleState.hidden) {
    if (_inBackground) return;
    _inBackground = true;
    _timer?.cancel();
    _timer = null;
    // Cancelled, not paused: a paused broadcast stream would replay the buffered events on resume
    _serviceStatusSubscription?.cancel();
    _serviceStatusSubscription = null;
  } else if (state == AppLifecycleState.resumed && _inBackground) {
    _inBackground = false;
    _listenToLocationChanges();
    _startTimer();
    updateLocation(); // the banner is up to date at once
  }
}
```

```dart
// chat_view_model.dart
// Micro-optimización (lifecycle): the 5 s polling stops while the app is in the background
void handleAppLifecycle(AppLifecycleState state) {
  if (state == AppLifecycleState.paused || state == AppLifecycleState.hidden) {
    _inBackground = true;
    _stopPolling();
  } else if (state == AppLifecycleState.resumed && _inBackground) {
    _inBackground = false;
    if (!_isOffline) {
      fetchNew(); // new messages at once
      _startPolling();
    }
  }
}
```

The light sensor follows the same idea in `theme_controller.dart`. The subscription is cancelled in the background and created again on resume, and the current mode does not change.

**How we measured.** With the session of Mateo we opened Open Tables (so the location runs) and the chat with a friend (so the polling runs). In DevTools we cleared Network and filtered Logging by `PERF`, pressed **Home** and waited 5 minutes without touching the phone. When the app comes back, it prints `[PERF][background]` with what it did while it was hidden, which is the requests that went out (`http`), the GPS reads, the chat polls and the light sensor events.

**Results**

| Metric (≈ 5 min hidden) | c1 | c2 | c3 | Average |
|---|---|---|---|---|
| Time in the background, before | 309 s | 304 s | 300 s | 304 s |
| Time in the background, after | 303 s | 302 s | 307 s | 304 s |
| `http`, before | 61 | 60 | 61 | **60.7** |
| `http`, after | 0 | 0 | 0 | **0** |
| `chatPolls`, before | 61 | 60 | 60 | **60.3** |
| `chatPolls`, after | 0 | 0 | 0 | **0** |
| `gpsReads`, before and after | 0 and 0 | 0 and 0 | 0 and 0 | 0 and 0 |
| `luxEvents`, before and after | 0 and 0 | 0 and 0 | 0 and 0 | 0 and 0 |

`gpsReads` and `luxEvents` were 0 also before the change. In those 5 minutes Android delayed the 2 minute location timer and the light did not change, so the sensor sent no events. The difference shows in `http` and `chatPolls`. Before the change the console had 61, 61 and 60 `[PERF][http]` lines and 61, 60 and 60 `[PERF][chat] poll` lines with `state=paused`, and after the change it had 0 in every run. When the app comes back after the change, it makes 1 chat poll and 1 location update and then the normal polling starts again.

The full lines of the 3 runs are in [before](images/s4-joel-m2-before-logs.txt) and [after](images/s4-joel-m2-after-logs.txt).

<table><tr><td align="center" valign="top"><a href="images/s4-joel-m2-before-logging.png"><img src="images/s4-joel-m2-before-logging.png" width="450"></a><br><sub><b>Image 64</b>. Before, Logging with 309 s in the background, http=61 and chatPolls=61</sub></td><td align="center" valign="top"><a href="images/s4-joel-m2-after-logging.png"><img src="images/s4-joel-m2-after-logging.png" width="450"></a><br><sub><b>Image 65</b>. After, Logging with 303 s in the background, http=0 and chatPolls=0</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-joel-m2-before-network.png"><img src="images/s4-joel-m2-before-network.png" width="450"></a><br><sub><b>Image 66</b>. Before, Network with the chat asked every 5 s and the notifications every 10 s while the app is hidden</sub></td><td align="center" valign="top"><a href="images/s4-joel-m2-after-network.png"><img src="images/s4-joel-m2-after-network.png" width="450"></a><br><sub><b>Image 67</b>. After, Network with no request between 14:30:55 and 14:36:01 (the app was hidden), and everything starts again when it comes back</sub></td></tr></table>

In the third run after the change some rows answered 403 right when the app came back, followed by `POST /auth/refresh` (200). The session token expired after more than 5 minutes in the background and the app renewed it by itself. It does not change the background count, which is 0.

**Conclusion.** With the app hidden there are no more requests or chat polls. That is about 61 requests and 60 polls fewer every 5 minutes, which saves data, battery and work of the server. When the student comes back, the screens are updated at once.

### 5.5 Sofía Morato, logos at the size they are drawn

**From the course.** Topic 10 asks to *reduce the size of the APK*, and topic 11 to *remove resources that are not used or weigh too much (bitmaps)*. It is also a case of memory bloat, because one part of the app uses much more memory than it needs.

**The problem.** `assets/images/logo_gap_finder.png` and `assets/images/logo_sin_fondo.png` measured **1254 × 1254 px**. Decoded, each one takes 1254 × 1254 × 4 bytes, about **6.29 MB**, but they are drawn at 110 px (Welcome), 80 px (Match button) and 40 px (the bottom bar, which is always on screen). Together the two files weighed 1.17 MB inside the APK.

**The change.** (GapFinderFrontEnd-Dart PR #96) First, the files were resized to 3 times the biggest size they are drawn at, because ×3 is the density of the sharpest common phones. The transparency was kept, `logo_gap_finder.png` went to 330 × 330 px and `logo_sin_fondo.png` to 240 × 240 px, and the names and paths did not change. Second, in the three places the logo is decoded at the size it is drawn on that screen with `ResizeImage` (the same as `cacheWidth`). The same provider goes to the `Image` and to the measurement log, so the log measures what is painted.

```dart
// bottom_nav.dart (the same in welcome_view.dart with 110 and in animated_match_button.dart with 80)
// Micro-optimización (image size): decode the logo at the size it is drawn
final logo = ResizeImage.resizeIfNeeded(
  (40 * MediaQuery.devicePixelRatioOf(context)).round(),
  null,
  const AssetImage('assets/images/logo_sin_fondo.png'),
);
PerfImages.watch(context, logo, 'logo_sin_fondo.png (bottom bar)', const Size(40, 40));
return Image(image: logo, fit: BoxFit.contain);
```

A test (`logo_assets_size_test.dart`) fails if someone adds a logo bigger than these sizes again.

**How we measured.** Without a session, we went from Welcome to Log In (Mateo), then to the home screen and then to the Match tab. Each logo prints `[PERF][images] <logo> decoded WxH = X.XXMB` once, and the image cache is printed after Welcome, after Main and after Match. In each step we took a capture of DevTools Memory and of the phone, to check that the logos look the same. The APK was built with `flutter build apk --release --analyze-size --target-platform android-arm64` and the result was opened in DevTools App Size.

**Results.** The phone of the tests has a density of ×1.875, so the after sizes are 206, 150 and 75 px. On a ×3 phone they would be 330, 240 and 120 px.

| Logo (where it is drawn) | Before (c1, c2, c3) | After (c1, c2, c3) | Improvement |
|---|---|---|---|
| `logo_gap_finder.png` (Welcome, 110 px) | 1254 × 1254 = 6.29 MB | 206 × 206 = 0.17 MB | 97.3 % |
| `logo_sin_fondo.png` (Match button, 80 px) | 1254 × 1254 = 6.29 MB | 150 × 150 = 0.09 MB | 98.6 % |
| `logo_sin_fondo.png` (bottom bar, 40 px) | 1254 × 1254 = 6.29 MB | 75 × 75 = 0.02 MB | 99.7 % |

| Image cache (`imageCache`) | Before (c1, c2, c3) | After (c1, c2, c3) | Improvement |
|---|---|---|---|
| After Welcome | 0.0, 0.0, 0.0 MB | 0.0, 0.0, 0.0 MB | No change |
| After Main | 6.3, 6.3, 6.3 MB | 0.2, 0.2, 0.2 MB | 96.8 % |
| After Match | **14.0, 14.0, 14.0 MB** | **0.2, 0.2, 0.2 MB** | **98.6 %** |

| APK (`--analyze-size`) | Before | After | Improvement |
|---|---|---|---|
| `logo_gap_finder.png` | 769.9 KB | 64.5 KB | 91.6 % |
| `logo_sin_fondo.png` | 372.4 KB | 23.6 KB | 93.7 % |
| `assets/images` (total) | **1.1 MB** | **88.1 KB** | **92.3 %** |

The decoded sizes and the image cache were the same in the 3 runs of each side, so the result is stable. In DevTools Memory the total memory of the process (RSS) of c1 is around 350 MB before and around 300 MB after, read from the chart (Images 70 and 71). It is not a clean measure of this change, because the RSS includes the Flutter engine and the whole app, not only the images. The effect of this micro-optimization is measured where it can be seen clearly, in the decoded size of each logo and in the image cache.

The full lines of the 3 runs are in [before](images/s4-sofia-m3-before-logs.txt) and [after](images/s4-sofia-m3-after-logs.txt).

<table><tr><td align="center" valign="top"><a href="images/s4-sofia-m3-before-appsize.png"><img src="images/s4-sofia-m3-before-appsize.png" width="450"></a><br><sub><b>Image 68</b>. Before, App Size with assets/images at 1.1 MB (769.9 KB and 372.4 KB)</sub></td><td align="center" valign="top"><a href="images/s4-ev-sofia_m3_despues_appsize_assets.png"><img src="images/s4-ev-sofia_m3_despues_appsize_assets.png" width="450"></a><br><sub><b>Image 69</b>. After, App Size with assets/images at 88.1 KB (64.5 KB and 23.6 KB)</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-ev-sofia_m3_antes_c1_memory_match.png"><img src="images/s4-ev-sofia_m3_antes_c1_memory_match.png" width="450"></a><br><sub><b>Image 70</b>. Before, Memory with Match open (RSS around 350 MB, read from the chart)</sub></td><td align="center" valign="top"><a href="images/s4-ev-sofia_m3_despues_c1_memory_match.png"><img src="images/s4-ev-sofia_m3_despues_c1_memory_match.png" width="450"></a><br><sub><b>Image 71</b>. After, Memory with Match open (RSS around 300 MB, read from the chart)</sub></td></tr></table>

<table><tr><td align="center" valign="top"><a href="images/s4-match-header-entries.png"><img src="images/s4-match-header-entries.png" width="300"></a><br><sub><b>Image 72</b>. Before, the Match tab on the test phone with the 1254 × 1254 logos</sub></td><td align="center" valign="top"><a href="images/s4-ev-sofia_m3_despues_c1_cel_match.png"><img src="images/s4-ev-sofia_m3_despues_c1_cel_match.png" width="300"></a><br><sub><b>Image 73</b>. After, the Match tab on the same phone with the logos decoded at the size they are drawn. The button and the bottom bar look the same</sub></td></tr></table>

The APK numbers of both sides are also in [APK size before and after](images/s4-sofia-m3-apk-size.txt).

**Conclusion.** The logos no longer take about 6 MB each in memory. The bottom bar, which is always on screen, went from keeping an image of 6.29 MB to one of 0.02 MB, the APK is about 1 MB lighter and the app looks the same.

### 5.6 All the evidence of the measurements

These are all the files of the before and the after of the three micro-optimizations, run by run (c1, c2 and c3). The tables above use the average of these runs. Each run has its console with every `[PERF]` line and its DevTools captures. Click a title to open it.

<details>
<summary><b>Micro-optimization 1 (Miguel Cabrera), build each tab only when it is opened</b></summary>


**Before**

| Run | CPU Profiler of the start | Network | Console |
|---|---|---|---|
| c1 | <a href="images/s4-ev-miguel_m1_antes_c1_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_antes_c1_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_antes_c1_network.png"><img src="images/s4-ev-miguel_m1_antes_c1_network.png" width="230"></a> | [c1 console](images/s4-ev-miguel_m1_antes_c1_consola.txt) |
| c2 | <a href="images/s4-ev-miguel_m1_antes_c2_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_antes_c2_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_antes_c2_network.png"><img src="images/s4-ev-miguel_m1_antes_c2_network.png" width="230"></a> | [c2 console](images/s4-ev-miguel_m1_antes_c2_consola.txt) |
| c3 | <a href="images/s4-ev-miguel_m1_antes_c3_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_antes_c3_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_antes_c3_network.png"><img src="images/s4-ev-miguel_m1_antes_c3_network.png" width="230"></a> | [c3 console](images/s4-ev-miguel_m1_antes_c3_consola.txt) |

Summary of the 3 runs in [the log summary](images/s4-ev-miguel_m1_antes_resumen_logs.txt).


**After**

| Run | CPU Profiler of the start | Network | Console |
|---|---|---|---|
| c1 | <a href="images/s4-ev-miguel_m1_despues_c1_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_despues_c1_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_despues_c1_network.png"><img src="images/s4-ev-miguel_m1_despues_c1_network.png" width="230"></a> | [c1 console](images/s4-ev-miguel_m1_despues_c1_consola.txt) |
| c2 | <a href="images/s4-ev-miguel_m1_despues_c2_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_despues_c2_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_despues_c2_network.png"><img src="images/s4-ev-miguel_m1_despues_c2_network.png" width="230"></a> | [c2 console](images/s4-ev-miguel_m1_despues_c2_consola.txt) |
| c3 | <a href="images/s4-ev-miguel_m1_despues_c3_cpu_arranque.png"><img src="images/s4-ev-miguel_m1_despues_c3_cpu_arranque.png" width="230"></a> | <a href="images/s4-ev-miguel_m1_despues_c3_network.png"><img src="images/s4-ev-miguel_m1_despues_c3_network.png" width="230"></a> | [c3 console](images/s4-ev-miguel_m1_despues_c3_consola.txt) |

Summary of the 3 runs in [the log summary](images/s4-ev-miguel_m1_despues_resumen_logs.txt).

</details>

<details>
<summary><b>Micro-optimization 2 (Joel Niño), pause the background work when the app is hidden</b></summary>


**Before**

| Run | Logging | Network | Console |
|---|---|---|---|
| c1 | <a href="images/s4-ev-joel_m2_antes_c1_logging.png"><img src="images/s4-ev-joel_m2_antes_c1_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_antes_c1_network.png"><img src="images/s4-ev-joel_m2_antes_c1_network.png" width="230"></a> | [c1 console](images/s4-ev-joel_m2_antes_c1_consola.txt) |
| c2 | <a href="images/s4-ev-joel_m2_antes_c2_logging.png"><img src="images/s4-ev-joel_m2_antes_c2_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_antes_c2_network.png"><img src="images/s4-ev-joel_m2_antes_c2_network.png" width="230"></a> | [c2 console](images/s4-ev-joel_m2_antes_c2_consola.txt) |
| c3 | <a href="images/s4-ev-joel_m2_antes_c3_logging.png"><img src="images/s4-ev-joel_m2_antes_c3_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_antes_c3_network.png"><img src="images/s4-ev-joel_m2_antes_c3_network.png" width="230"></a> | [c3 console](images/s4-ev-joel_m2_antes_c3_consola.txt) |

Summary of the 3 runs in [the log summary](images/s4-ev-joel_m2_antes_resumen_logs.txt).


**After**

| Run | Logging | Network | Console |
|---|---|---|---|
| c1 | <a href="images/s4-ev-joel_m2_despues_c1_logging.png"><img src="images/s4-ev-joel_m2_despues_c1_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_despues_c1_network.png"><img src="images/s4-ev-joel_m2_despues_c1_network.png" width="230"></a> | [c1 console](images/s4-ev-joel_m2_despues_c1_consola.txt) |
| c2 | <a href="images/s4-ev-joel_m2_despues_c2_logging.png"><img src="images/s4-ev-joel_m2_despues_c2_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_despues_c2_network.png"><img src="images/s4-ev-joel_m2_despues_c2_network.png" width="230"></a> | [c2 console](images/s4-ev-joel_m2_despues_c2_consola.txt) |
| c3 | <a href="images/s4-ev-joel_m2_despues_c3_logging.png"><img src="images/s4-ev-joel_m2_despues_c3_logging.png" width="230"></a> | <a href="images/s4-ev-joel_m2_despues_c3_network.png"><img src="images/s4-ev-joel_m2_despues_c3_network.png" width="230"></a> | [c3 console](images/s4-ev-joel_m2_despues_c3_consola.txt) |

Summary of the 3 runs in [the log summary](images/s4-ev-joel_m2_despues_resumen_logs.txt).

</details>

<details>
<summary><b>Micro-optimization 3 (Sofía Morato), logos at the size they are drawn</b></summary>


**Before**

| Run | Phone, Welcome | Phone, Main | Phone, Match | Console |
|---|---|---|---|---|
| c1 | <a href="images/s4-ev-sofia_m3_antes_c1_cel_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c1_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c1_cel_main.png"><img src="images/s4-ev-sofia_m3_antes_c1_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c1_cel_match.png"><img src="images/s4-ev-sofia_m3_antes_c1_cel_match.png" width="230"></a> | [c1 console](images/s4-ev-sofia_m3_antes_c1_consola.txt) |
| c2 | <a href="images/s4-ev-sofia_m3_antes_c2_cel_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c2_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c2_cel_main.png"><img src="images/s4-ev-sofia_m3_antes_c2_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c2_cel_match.png"><img src="images/s4-ev-sofia_m3_antes_c2_cel_match.png" width="230"></a> | [c2 console](images/s4-ev-sofia_m3_antes_c2_consola.txt) |
| c3 | <a href="images/s4-ev-sofia_m3_antes_c3_cel_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c3_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c3_cel_main.png"><img src="images/s4-ev-sofia_m3_antes_c3_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c3_cel_match.png"><img src="images/s4-ev-sofia_m3_antes_c3_cel_match.png" width="230"></a> | [c3 console](images/s4-ev-sofia_m3_antes_c3_consola.txt) |

| Run | Memory, Welcome | Memory, Main | Memory, Match | Console |
|---|---|---|---|---|
| c1 | <a href="images/s4-ev-sofia_m3_antes_c1_memory_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c1_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c1_memory_main.png"><img src="images/s4-ev-sofia_m3_antes_c1_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c1_memory_match.png"><img src="images/s4-ev-sofia_m3_antes_c1_memory_match.png" width="230"></a> | [c1 console](images/s4-ev-sofia_m3_antes_c1_consola.txt) |
| c2 | <a href="images/s4-ev-sofia_m3_antes_c2_memory_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c2_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c2_memory_main.png"><img src="images/s4-ev-sofia_m3_antes_c2_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c2_memory_match.png"><img src="images/s4-ev-sofia_m3_antes_c2_memory_match.png" width="230"></a> | [c2 console](images/s4-ev-sofia_m3_antes_c2_consola.txt) |
| c3 | <a href="images/s4-ev-sofia_m3_antes_c3_memory_welcome.png"><img src="images/s4-ev-sofia_m3_antes_c3_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c3_memory_main.png"><img src="images/s4-ev-sofia_m3_antes_c3_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_antes_c3_memory_match.png"><img src="images/s4-ev-sofia_m3_antes_c3_memory_match.png" width="230"></a> | [c3 console](images/s4-ev-sofia_m3_antes_c3_consola.txt) |

App Size of the APK in [the App Size capture](images/s4-ev-sofia_m3_antes_appsize_assets.png), the weight of the files in [the weight of the logos](images/s4-ev-sofia_m3_antes_peso_logos.txt) and the summary of the 3 runs in [the log summary](images/s4-ev-sofia_m3_antes_resumen_logs.txt). The APK analysis file and the build console of the before were damaged in the evidence folder (the files only have empty bytes), so the before of the APK comes from the App Size capture.


**After**

| Run | Phone, Welcome | Phone, Main | Phone, Match | Console |
|---|---|---|---|---|
| c1 | <a href="images/s4-ev-sofia_m3_despues_c1_cel_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c1_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c1_cel_main.png"><img src="images/s4-ev-sofia_m3_despues_c1_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c1_cel_match.png"><img src="images/s4-ev-sofia_m3_despues_c1_cel_match.png" width="230"></a> | [c1 console](images/s4-ev-sofia_m3_despues_c1_consola.txt) |
| c2 | <a href="images/s4-ev-sofia_m3_despues_c2_cel_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c2_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c2_cel_main.png"><img src="images/s4-ev-sofia_m3_despues_c2_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c2_cel_match.png"><img src="images/s4-ev-sofia_m3_despues_c2_cel_match.png" width="230"></a> | [c2 console](images/s4-ev-sofia_m3_despues_c2_consola.txt) |
| c3 | <a href="images/s4-ev-sofia_m3_despues_c3_cel_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c3_cel_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c3_cel_main.png"><img src="images/s4-ev-sofia_m3_despues_c3_cel_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c3_cel_match.png"><img src="images/s4-ev-sofia_m3_despues_c3_cel_match.png" width="230"></a> | [c3 console](images/s4-ev-sofia_m3_despues_c3_consola.txt) |

| Run | Memory, Welcome | Memory, Main | Memory, Match | Console |
|---|---|---|---|---|
| c1 | <a href="images/s4-ev-sofia_m3_despues_c1_memory_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c1_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c1_memory_main.png"><img src="images/s4-ev-sofia_m3_despues_c1_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c1_memory_match.png"><img src="images/s4-ev-sofia_m3_despues_c1_memory_match.png" width="230"></a> | [c1 console](images/s4-ev-sofia_m3_despues_c1_consola.txt) |
| c2 | <a href="images/s4-ev-sofia_m3_despues_c2_memory_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c2_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c2_memory_main.png"><img src="images/s4-ev-sofia_m3_despues_c2_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c2_memory_match.png"><img src="images/s4-ev-sofia_m3_despues_c2_memory_match.png" width="230"></a> | [c2 console](images/s4-ev-sofia_m3_despues_c2_consola.txt) |
| c3 | <a href="images/s4-ev-sofia_m3_despues_c3_memory_welcome.png"><img src="images/s4-ev-sofia_m3_despues_c3_memory_welcome.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c3_memory_main.png"><img src="images/s4-ev-sofia_m3_despues_c3_memory_main.png" width="230"></a> | <a href="images/s4-ev-sofia_m3_despues_c3_memory_match.png"><img src="images/s4-ev-sofia_m3_despues_c3_memory_match.png" width="230"></a> | [c3 console](images/s4-ev-sofia_m3_despues_c3_consola.txt) |

App Size of the APK in [the App Size capture](images/s4-ev-sofia_m3_despues_appsize_assets.png), the weight of the files in [the weight of the logos](images/s4-ev-sofia_m3_despues_peso_logos.txt), [the APK analysis file](images/s4-ev-sofia_m3_despues_apk_analisis.json) (it opens in DevTools App Size), [the build console](images/s4-ev-sofia_m3_despues_apk_consola.txt) and the summary of the 3 runs in [the log summary](images/s4-ev-sofia_m3_despues_resumen_logs.txt).

</details>

### 5.7 Kotlin

#### 5.7.1 Sofía Arias

**How it was measured.** The numbers below were taken on an Android emulator (Medium Phone API 37, software GPU) with `dumpsys gfxinfo` (frames drawn and janky frames) and `/proc/<pid>/stat` (CPU time), alternating the version before and after, 3 runs each. Sofía Arias did not have access to a physical Android phone, so the Android Studio Profiler on a real device could not be used and these numbers are an estimate, not a measurement on a phone. A software GPU changes the frame times, so only the differences that are large and repeat in every run are reported, and they are not compared with the ones of the Flutter app.

**Micro-optimization 1. Compose each Home tab on its first visit (PR #66)**

| Topic | Detail |
|---|---|
| **Problem** | `HomeShell` composed the five tabs at startup and kept them composed even when hidden. `PairingTab` has `PulseMatchButton`, with two infinite animations (spin and beat), so the app drew a frame on every vsync and used CPU the whole time, even with another tab on screen. |
| **Change** | Each tab is composed the first time it is selected and kept alive after that (state and scroll are kept). At startup only the visible tab is composed. |
| **Trade-off** | A tab that was never opened loads its data the first time it is opened. Open Tables, Friends and Match were checked and load correctly. |

| 10 seconds idle on the Schedule tab | Before (3 runs) | After (3 runs) |
|---|---|---|
| Frames drawn | 532 / 539 / 542 | 0 / 0 / 0 |
| CPU time (jiffies of 10 ms) | 470 / 493 / 467 | 6 / 13 / 3 |

The cold start time (`am start -W`) did not change (about 1.1 s in both versions).

**Micro-optimization 2. Lazy list in Open Tables (PR #64)**

| Topic | Detail |
|---|---|
| **Problem** | The Open Tables tab put all its cards (shadow, host avatar, photo) in a `Column` with `verticalScroll`, so every open table was composed and laid out at once. |
| **Change** | `LazyColumn` with `key = table id`, so only the visible cards are composed. |

| Scroll of 30 tables (8 swipes up and down) | Before (3 runs) | After (3 runs) |
|---|---|---|
| Janky frames | 75.7 % / 68.3 % / 84.2 % | 39.3 % / 47.3 % / 31.4 % |

The initial load of the tab did not change, and the median and the 99th percentile of the frame time did not improve on the emulator, so only the drop in janky frames can be claimed for this change. The 30 tables were fake and only existed in temporary builds used for the measurement.

**Candidates that were measured and not submitted**

| Candidate | Result |
|---|---|
| Pause the location check while the app is in the background | Nothing to gain, because Android already freezes the app in the background and the loop did not run (0 checks in 7 minutes before the change). |
| Open `SessionVault` (encrypted preferences) off the main thread at startup | Cold start identical on the emulator (about 1166 ms before and after), where the Keystore is software. It could matter on a phone with a hardware Keystore, so it was not submitted until it is measured there (issue #60). |

The pull requests #66 and #64 of the Kotlin repository are merged into `main`.

#### 5.7.2 Daniela Martínez

---

## 6. Ethics Video

https://youtu.be/cxDqFOMYTtk

---

## 7. Repository Evidence and Collaboration

**Sofía Morato, Joel Niño and Miguel Cabrera.** In Sprint 4 we kept one branch per topic, named `Sprint4-{Member}-{Topic}-{FRONT or BACK}`. Each person first did the backend of their feature, then the front, then the BQ and at the end the micro-optimization. Before the micro-optimizations, the measurement logs went to `main` in their own branch (`Sprint4-Grupal-Logs-BEFORE-MicroOptimization`), so the three of us measured the before on the same code. Every branch reached `main` through a pull request that a teammate other than the author merged.

| Member | Backend pull requests | Flutter pull requests | Merged by |
|---|---|---|---|
| Sofía Morato | #109 My matches, #112 BQ 13 | #92 My matches, #96 micro-optimization | Miguel Cabrera |
| Joel Niño | #107 login fix, #108 chat, #110 numbering of the BQs, #111 BQ 14 | #90 bug fixes, #91 chat, #94 measurement logs, #95 micro-optimization, #98 chat design like the Kotlin app | Sofía Morato |
| Miguel Cabrera | #113 study mode, #114 BQ 15 | #93 study mode, #97 micro-optimization | Joel Niño |

In total there are 9 pull requests in the Flutter repository (#90 to #98) and 8 in the backend (#107 to #114) for our part of the sprint. Each pull request describes what it adds and its main files, and the pull requests of the features, the BQs and the micro-optimizations come with their unit tests. For example, the backend has `AnalyticsServiceRatingsByStarsTest` (6 tests), `AnalyticsServiceEmptyTablesByPhotoTest` (8), `AnalyticsServiceStudyModeByGapDurationTest` (11), `ChatServiceTest` (10) and `ChatControllerTest` (4), and the Flutter app has `my_matches_view_model_test` (12), `chat_view_model_test` (10), `study_mode_view_model_test` (26), `main_lazy_tabs_test` (6), `background_lifecycle_test` (7) and `logo_assets_size_test` (3), together with the tests of the DAOs and the isolates of each feature.

**Milestones, issues and Kanban.** Each member of the Flutter team has one issue in each of the four milestones of Sprint 4, so there are 12 issues, and each issue is linked to the pull request that implements it. The milestones of the backend are in GapFinderBackend and the ones of the views and the micro-optimizations in GapFinderFrontEnd-Dart. All the issues and pull requests are in the Backend board and the Dart board of the Repositories table at the top of this page.

| Member | Sprint4-FEATURE-BACKEND-DART | Sprint4-FEATURE-VIEW-DART | Sprint4-BUSINESS-QUESTION-DART | Sprint4-MICRO-OPTIMIZATION-DART |
|---|---|---|---|---|
| Sofía Morato | Issue [#121](https://github.com/GapFinder-Group21/GapFinderBackend/issues/121), PR #109 | Issue [#99](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/issues/99), PR #92 | Issue [#122](https://github.com/GapFinder-Group21/GapFinderBackend/issues/122), PR #112 | Issue [#100](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/issues/100), PR #96 |
| Joel Niño | Issue [#123](https://github.com/GapFinder-Group21/GapFinderBackend/issues/123), PR #108 (and #107) | Issue [#101](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/issues/101), PR #91 (and #90 and #98) | Issue [#124](https://github.com/GapFinder-Group21/GapFinderBackend/issues/124), PR #111 (and #110) | Issue [#102](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/issues/102), PR #95 (and #94) |
| Miguel Cabrera | Issue [#125](https://github.com/GapFinder-Group21/GapFinderBackend/issues/125), PR #113 | Issue [#103](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/issues/103), PR #93 | Issue [#126](https://github.com/GapFinder-Group21/GapFinderBackend/issues/126), PR #114 | Issue [#104](https://github.com/GapFinder-Group21/GapFinderFrontEnd-Dart/issues/104), PR #97 |

Each issue was written as a plan, with what we wanted to build and why, and a Tests section with the unit tests, the manual test on the phone with airplane mode and, for the micro-optimizations, the measurements of the before and the after.

**Sofía Arias and Daniela Martínez.** The Kotlin subgroup also worked with one pull request per topic, in the Kotlin repository (front-kotlin) and in the backend, and the other member of the subgroup merged them, except two fixes of `main` that Sofía Arias merged herself.

| Member | Backend pull requests | Kotlin pull requests | Merged by |
|---|---|---|---|
| Sofía Arias | #116 BQ 16, #119 BOM fix of 6 analytics files | #48 My matches, #51 Open Table photos without a connection, #52 saved session, #58 map placeholder removed, #57 fix of the build of main, #64 lazy list and #66 lazy tabs (micro-optimizations, still open) | Daniela Martínez |
| Daniela Martínez | #118 BQ 17 | #54 chat with friends, #56 BQ 17 report of the delivery time | Sofía Arias |

Their issues are in the Backend board (#115 BQ 16, #117 BQ 17 and #120 fix of the build of main) and in the Kotlin board. The Kotlin side has its own unit tests, for example `MatchHistoryProcessingTest` (6 tests), `ChatProcessingTest`, `ChatDeliveryReportTest` and, in the backend, `AnalyticsServiceRatingByScoreRangeTest` (10).
