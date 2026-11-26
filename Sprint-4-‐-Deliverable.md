# Sprint 4 - Deliverable


## Table of Contents

1. [Features](#1-features)
2. [Business Questions](#2-business-questions)
3. [Eventual connectivity (Kotlin)](#3-eventual-connectivity-kotlin)
4. [Local storage (Kotlin)](#4-local-storage-kotlin)
5. [Multi-threading (Kotlin)](#5-multi-threading-kotlin)
6. [Caching (Kotlin)](#6-caching-kotlin)
7. [Other changes in the Kotlin app](#7-other-changes-in-the-kotlin-app)
8. [Micro-optimizations (Kotlin)](#8-micro-optimizations-kotlin)

---

## 1. Features

| # | Functionality | Description | Kotlin app |
|---|---|---|---|
| 22 | My matches and ratings | Students see the history of all their matches and rate the finished ones with 1 to 5 stars and an optional comment of up to 300 characters. They see the rating the other person gave them only after they have rated too. A match cannot be rated twice. | Sofía Arias (`MyMatchesPage`) |
| 23 | Chat with friends | Students open a chat with a friend by tapping the friend's card in the Friends tab. They see the conversation, send messages and receive the new ones every 5 seconds. A message written without a connection waits in the pending actions queue and is sent by itself when the connection returns. A message the backend rejects stays in the chat as failed, with the reason and a Retry button. | Daniela Martínez (`ChatPage`) |
| 24 | Chat delivery time report | After a chat message is saved by the backend, the app reports how long it took from the tap on Send, and whether it went out at once or waited in the queue. It feeds BQ 17. | Daniela Martínez (`ChatDeliveryReport`) |

It uses `GET /matches/user/{userId}/history` and `POST /matches/{matchId}/ratings`, the same endpoints as the Flutter app.

**New view:** `MyMatchesPage`, opened from the **My matches** button in the header of the Match tab. It has a summary row (average rating received and matches left to rate), three filters (To rate, Rated, All), one card per match and a bottom sheet to rate.

![My matches button in the Match tab](images/s4-mymatches-01-entry-button.png)
![History online](images/s4-mymatches-02-history-online.png)
![Rating sheet](images/s4-mymatches-03-rating-sheet.png)

#### Daniela Martínez: Chat with friends
 
The chat uses `GET /chats/user/{userId}/with/{friendId}?afterId={id}` (the messages after the last one received, at most 50 per request) and `POST /chats/messages` with `{receiverId, content, clientId}`. A 409 means the backend already had that message, and the app counts it as sent. The delivery time goes to `POST /chat-delivery-reports/user/{userId}` (BQ 17).
 
**New view:** `ChatPage` (`screens/home/ChatPage.kt`), opened by tapping a friend's card in the Friends tab. Before Sprint 4 the Friends tab only listed friends and requests, so the students had to leave the app to agree on a meeting. The view has the friend's name in the header, the messages in time order (mine on one side, the friend's on the other), a text field with a send button, and a status on each of my messages: *Waiting to send* (clock, in the queue), *Retry* (failed, with the reason) or sent. While the chat is open and the app is in the foreground, it asks the backend for the new messages every 5 seconds.
 

## 2. Business Questions

#### BQ 16 (Type 3) - Do matches with a higher compatibility score receive better ratings?

- **Endpoint:** `GET /analytics/matches/rating-by-score?since={dateTime}`. The dashboard response (`/analytics/dashboard`) has the new field `ratingByScoreRange`.
- **How it is calculated:** it joins `matches.score` with `match_ratings.stars` and groups the matches in the same score ranges as BQ 8 (0-50, 50-100, 100-150, 150-200 and 200+). For each range it returns the number of ratings and the average stars.
- **Highlight:** the best-rated range is highlighted only when it has at least 5 ratings, so one single rating does not decide it.
- **Why:** it checks that the compatibility score really predicts a good meeting. If the high ranges are not better rated, the score calculation has to be adjusted.
- **Dashboard:** new BQ 16 card with horizontal bars of the average stars per range, the sample size, the highlighted range and an empty state.
- **Tests:** `AnalyticsServiceRatingByScoreRangeTest` (10 tests).

![BQ 16 card in the analytics dashboard](images/s4-dashboard-bq16-card.png)

The card in the capture shows the empty state of the highlight ("No range to highlight"): with the data of the demo server only one rating exists, and the highlight needs at least 5 ratings in a range.

#### BQ 17 (Type 1) - How long does a chat message take to reach the server, when it is sent at once and when it waits in the offline queue?
 
- **Who:** Daniela Martínez.
- **Endpoints:** the app reports each message with `POST /chat-delivery-reports/user/{userId}`, and the answer is read with `GET /analytics/chat/delivery-time?since={dateTime}` (30 days by default). The dashboard response (`/analytics/dashboard`) has the new field `chatDeliveryTime`.
- **What the app measures:** the time from the tap on Send until the backend answers that the message was saved (`elapsedMs`). The phone's own clock sees both moments, so it does not matter if the clock of the phone and the one of the server are different. The report has the route (`DIRECT` if the message left at once, `QUEUED` if it waited in the queue), and for the queued ones the part of the wait after the connection came back (`afterReconnectMs`, from `Connectivity.onlineSince`). The report goes out after the message is shown as sent, so it does not delay the chat, and if there is no connection it waits in the same queue.
- **How it is saved:** table `chat_delivery_reports`, one report per message (unique by user and `clientId`, so a report sent twice by the queue is saved once). The backend only accepts reports of messages that the same user sent, a time between 0 and 7 days, and `afterReconnectMs` only for `QUEUED` and not longer than the whole time. A repeated report answers 409, and the app counts it as done.
- **How it is calculated:** native SQL with `percentile_cont` gives the median and the 90th percentile of each route, plus the median time after reconnecting for the queued ones. The messages are also counted in six ranges of delivery time (`<1s`, `1-3s`, `3-10s`, `10-60s`, `1-10min`, `10min+`), where a range includes its lower limit. The period filter uses the moment of the tap, so a message that waited for hours counts in the period when it was written. The answer also has the share of messages that went through the queue and the share of direct messages that took 3 seconds or more.
- **Why:** it tells us if the offline chat really works on a campus where the signal comes and goes. A high share of slow direct messages points to the network or the server, and a long time after reconnecting points to the queue (WorkManager) taking too long to send what was waiting. It is Type 1 because it is about how the app itself works.
- **Dashboard:** new BQ 17 card. If there are no reports, the card is empty and the other answers still show.
- **Tests:** `ChatDeliveryReportServiceTest` and `ChatDeliveryReportServiceDeliveryTimeTest`. In the app: `ChatDeliveryReportTest`.

---

## 3. Eventual connectivity (Kotlin)

#### Sofía Arias: My matches

| Scenario | Screen | Strategy | Behavior without a connection |
|---|---|---|---|
| Open My matches without a connection, with a saved history | `MyMatchesPage` | Saved data | Shows the history saved in Room with "No connection · Last updated ...". It reloads by itself when the connection returns. |
| Open My matches without a connection and nothing saved | `MyMatchesPage` | Inform | Shows "No connection. Your matches show up when you're back online." and recovers by itself when the connection returns. |
| Rate a finished match without a connection | Rating sheet | Pending actions queue | The rating goes to the queue (type `match.rate`) and a toast says "No connection: your rating will be sent when you're back online". The card shows the stars the student chose with the label PENDING TO SEND and the Rate button is hidden, so it cannot be rated twice. |
| The connection returns | `MyMatchesPage` | Pending actions queue | WorkManager sends the rating. While a rating is waiting and there is a connection, the screen checks the history every 5 seconds, up to 6 times. When it is sent, a toast says "Your match rating was sent" and the card shows the final rating. |
| The backend answers 409 (already rated) | `RateCourier` | Pending actions queue | A 409 counts as delivered: the rating already exists on the backend, so retrying would never help. |
| The backend rejects the rating (other 4xx) | `RateCourier` | Pending actions queue | The action is discarded, the saved rating is reverted and a red toast says "Your offline rating could not be sent. You can rate the match again". |

![Rating form without connection](images/s4-mymatches-04-rating-form-offline.png)
![Rating saved to the queue](images/s4-mymatches-05-rating-queued-toast.png)
![Saved history with the last updated note](images/s4-mymatches-06-offline-note-last-updated.png)
![Card with PENDING TO SEND](images/s4-mymatches-07-card-pending-to-send.png)
![Rating sent](images/s4-mymatches-08-rating-sent-toast.png)
![Card rated after the sync](images/s4-mymatches-09-rated-after-sync.png)
![Without connection and nothing saved](images/s4-mymatches-10-offline-nothing-saved.png)
![It recovers when the connection is back](images/s4-mymatches-11-recovers-when-back-online.png)

**Rationale.** The history is read many times and changes rarely, so it is shown from Room when there is no connection. A rating is something the student does once and cannot undo, so the screen does not ask them to wait for the network: it saves it in the pending actions queue that already existed from Sprint 3 and shows it as pending. A 409 is treated as success because it only means that the first try arrived and the answer was lost. The pending card hides the Rate button for the same reason the backend rejects a second rating.

#### Daniela Martínez: Chat with friends
 
`NetworkMonitor` and `Connectivity` (Sprint 3) are the base of this section. In Sprint 4 `Connectivity` also remembers when the connection came back (`onlineSince`), and BQ 17 uses it.
 
| Scenario | Screen | Strategy | Behavior without a connection |
|---|---|---|---|
| Open a chat without a connection, with saved messages | `ChatPage` | Saved data | Shows the messages saved in Room with "No connection · showing saved messages. New ones go out when you're back online". The polling every 5 seconds does not run and starts again by itself when the connection returns. |
| Open a chat without a connection and nothing saved | `ChatPage` | Inform | Shows "No connection and no saved messages with {name} yet." |
| Send a message without a connection | `ChatPage` | Pending actions queue | The message is saved in Room as pending (the bubble shows *Waiting to send*) and goes to the queue (type `chat.send`). A toast says "No connection: your message will be sent when you're back online". |
| The first try fails halfway, with a connection | `ChatPage` | Pending actions queue | The message goes to the queue with the same `clientId`, so the backend cannot save it twice. |
| The connection returns | `OutboxWorker` | Pending actions queue | WorkManager sends the messages in the order they were written. A toast says "Your message was sent". The next poll brings the confirmed messages and they replace the pending copies by `clientId`, so none appears twice. The delivery time is reported for BQ 17. |
| The backend answers 409 (already saved) | `ChatCouriers` | Pending actions queue | A 409 counts as delivered: the message is already on the backend. |
| The backend rejects the message (400 or 422) | `ChatPage` / `ChatCouriers` | Inform | The message is marked as failed with the reason ("You can only message friends", or "This message can't be sent (empty or longer than 500 characters)") and a Retry button. Retry sends it again with the same `clientId`. If the rejection arrives from the queue, a toast says "A message couldn't be sent. Open the chat and tap Retry". |
 
 
**Rationale.** A chat message is something the student writes once and expects to arrive, so the screen does not ask them to wait for the network: it saves the message in Room and in the pending actions queue that already existed from Sprint 3, and it shows it as waiting. The queue keeps the order of the messages, and the `clientId` makes sending a message again safe. The messages already seen are read many times, so they are shown from Room when there is no connection. The polling stops without a connection because it would only fail and waste battery.

---

## 4. Local storage (Kotlin)

#### Sofía Arias: Room, table `match_history`

The new entity is `MatchHistoryEntity` (table `match_history`, primary key `memberId` + `matchId`) with its DAO `MatchHistoryDao`, in `data/local/MatchHistoryStorage.kt`. The screen does not use the DAO directly: `LocalStore` (`matchHistoryOf`, `saveMatchHistory`, `pendingRatingsOf`, `markRatingPending`, `settleRating`) converts between `MatchHistoryItem` and the entity.

| What is saved | Entity / DAO | Screens that use it |
|---|---|---|
| History of matches with the other person's name, career, semester and photo, my rating and the rating I received | `MatchHistoryEntity` / `MatchHistoryDao` | `MyMatchesPage` |
| A rating made without a connection (`ratingPending = 1`) | `MatchHistoryEntity` (columns `myStars`, `myComment`, `ratingPending`) | `MyMatchesPage`, `RateCourier` |

- The list of a user is replaced in a single transaction (`MatchHistoryDao.replace`, `@Transaction`).
- The database goes from version 4 to version 5 with `Migration(4, 5)`, which only creates the new table, so a student who already had the app keeps the pending actions queue. The database does not fall back to a destructive migration for this change.
- Every row has `memberId` and sign out calls `LocalStore.wipe`, so two accounts on the same phone do not see each other's matches.

**Why Room.** The history is a list of rows that is read ordered by date, replaced as a whole when the backend answers, and where one row changes alone when a rating is pending. It is the same reason Room was chosen for the rest of the app in Sprint 3.

![Table match_history in Room](images/s4-mymatches-12-room-match_history-query.png)

#### Daniela Martínez: Room, table `chat_messages`
 
The new entity is `ChatMessageEntity` (table `chat_messages`, primary key `clientId`) with its DAO `ChatMessageDao`, in `data/local/ChatMessageStorage.kt`. The screen does not use the DAO directly: `LocalStore` (`chatWith`, `saveChatPage`, `saveChatMessage`, `markChatSent`, `markChatFailed`, `markChatPending`) converts between `ChatMessage` and the entity.
 
| What is saved | Entity / DAO | Screens that use it |
|---|---|---|
| The messages of each conversation with a friend: content, sender, date and the status `SENT`, `PENDING` or `FAILED` (with the reason when it failed) | `ChatMessageEntity` / `ChatMessageDao` | `ChatPage` |
| A message written without a connection (`status = PENDING`) | `ChatMessageEntity` | `ChatPage`, `ChatCouriers` |
 
- The key is `clientId`, the UUID that the app creates for each message. The same message never appears twice: when it arrives from the backend it replaces the local copy. `serverId` stays empty until the message comes back in the GET of the conversation.
- The batch that arrives from the backend is saved in a single transaction (`ChatMessageDao.saveFromServer`, `@Transaction`). Only the messages of the backend are written there, so the pending and failed ones are not touched.
- The conversation is read ordered by `createdAt` and `serverId` for a `memberId` and a `friendId` (`ChatMessageDao.conversation`).
- The database goes from version 5 to version 6 with `Migration(5, 6)`, which only creates the new table, so a student who already had the app keeps the pending actions queue and the match history. The database does not fall back to a destructive migration for this change.
- Every row has `memberId` and sign out calls `LocalStore.wipe`, so two accounts on the same phone do not see each other's chats.
 
**Why Room.** A conversation is a list of rows that is read in order, filtered by user and friend, merged with what arrives from the backend, and where one row changes alone when a pending message is confirmed or fails. It is the same reason Room was chosen for the rest of the app in Sprint 3, and the queue that sends the pending messages already lives in the same database.

---

## 5. Multi-threading (Kotlin)

#### Sofía Arias: My matches

| Where | Tool | What it does |
|---|---|---|
| `processMatchHistory` (`data/MatchHistoryProcessing.kt`) | `withContext(Dispatchers.Default)` | Sorts the matches, splits them into "to rate" and "rated" and calculates the average rating received. It is CPU work, so it does not run on the main thread. The calculation itself is a pure function (`buildMatchHistoryView`), so it can be tested alone. |
| `pullHistory` (`MyMatchesPage`) | `coroutineScope` + `async` | Asks the backend for the history and reads the pending ratings from Room at the same time. The two results are merged when both are ready. |
| `HttpGateway` | `Dispatchers.IO` | The network call already runs on the IO dispatcher. |

**Why.** The two async calls do not depend on each other, so waiting for one and then the other would add their times. Sorting and averaging do not wait for anything and would take time from the drawing of the screen if they ran on Main.

**Test:** `MatchHistoryProcessingTest` (6 tests) on `buildMatchHistoryView`.

#### Daniela Martínez: Chat with friends
 
| Where | Tool | What it does |
|---|---|---|
| `processChatPage` (`data/ChatProcessing.kt`) | `withContext(Dispatchers.Default)` | Reads the JSON of the GET, merges it with the saved messages, removes the repeated ones by `clientId` and sorts them by date. It is CPU work that grows with the conversation, so it does not run on the main thread. The merge itself is a pure function (`mergeChat`), so it can be tested alone. |
| `mergeChatOffMain` (`data/ChatProcessing.kt`) | `withContext(Dispatchers.Default)` | A single change (a new message, a message that was sent or that failed) is also merged away from the main thread. |
| `refresh` (`ChatPage`) | `coroutineScope` + `async` | Asks the backend for the new messages and reads the saved conversation from Room at the same time. The two results are merged when both are ready. |
| `send` (`ChatPage`) | `coroutineScope` + `async` | The POST leaves at once while the message is saved in Room and shown on the screen. The report of BQ 17 goes after the message is shown as sent. |
| Polling of the chat (`ChatPage`) | `LaunchedEffect` + `repeatOnLifecycle` | Asks for the new messages every 5 seconds only while the chat is open and the app is in the foreground. It stops without a connection and when the student leaves the chat. |
| `HttpGateway` | `Dispatchers.IO` | The network call already runs on the IO dispatcher. |
 
**Why.** The GET and the read of Room do not depend on each other, so waiting for one and then the other would add their times. In the same way, the POST does not need to wait for Room, so the message appears on the screen without waiting for the network. Parsing, merging and sorting do not wait for anything and would take time from the drawing of the list if they ran on Main. The polling lives only while the screen is visible so it does not waste battery or network.
 
**Tests:** `ChatProcessingTest` (merge, duplicates and order) and `ChatDeliveryReportTest` (the delivery time that BQ 17 reports).

---

## 6. Caching (Kotlin)

| What is cached | Repository | Cache key | Time to live | Maximum entries | Cleared when |
|---|---|---|---|---|---|
| Match history | `MatchHistoryRepository` | member id | 1 minute if there is a match in progress, 10 minutes if not | 4 | A rating is sent (`RateCourier`) and on sign out (`Caches.clear`) |

`TtlCache` (`foundation/TtlCache.kt`) now accepts a time to live per entry (`put(key, value, ttl)`), not only one for the whole cache. The order to look for the data is: memory, Room, network.

**Why those times.** If a match is in progress, its state is about to change (it will finish and become ratable), so the data stays valid for only 1 minute. If every match is already closed, the history changes only when the student rates, so 10 minutes avoids repeated requests while they move between tabs. Sending a rating clears the cache, so the screen never shows the old state.

#### Daniela Martínez: Chat with friends
 
| What is cached | Repository | Cache key | Time to live | Maximum entries | Cleared when |
|---|---|---|---|---|---|
| Messages of a chat | `Caches.chats` (`ChatPage`) | friend id | 5 minutes | 10 | A queued message to that friend is sent or fails (`ChatCouriers`) and on sign out (`Caches.clear`) |
 
The order to look for the data is: memory, Room, network. When a chat opens, the screen looks in memory first (a "memory HIT" opens it at once), then in Room, and the polling asks the network for what is new. Every change in a message updates the memory too, so the cache never has a message that is not in Room.
 
**Why those times.** In a gap a student goes back and forth between the Friends tab and a few chats, so 10 entries cover the whole session, one per friend. Five minutes is long enough to open a chat again without reading Room, and short enough that a chat that was closed does not stay in memory with old data: the open chat is kept fresh by the polling every 5 seconds. When the queue sends or rejects a message, the chat in memory is no longer up to date, so that friend's entry is removed and the next time the chat opens it is read from Room.

---

## 7. Other changes in the Kotlin app

#### Open Table photos without a connection (feedback of the Sprint 3 oral exam)

When a student uploaded an Open Table without a connection, the photo of the table did not show up for the others. The backend sends `Cache-Control: no-cache, no-store` on every photo (the default headers of Spring Security) and Coil respects that header, so it never saved the photos to its disk cache and without a connection there was nothing to show.

- Coil ignores that header for the photos (`GapFinderApplication`).
- The photos are downloaded to the disk cache when "Open Tables" and "My Open Tables" load online, even for tables the student has not opened (`prefetchPhotos`).
- The photo box shows a camera icon when the photo is missing, instead of an empty gap.

**Checked end to end on the emulator (Kotlin app, no connection while creating the table):**

1. The form is filled with the connection off (with the mandatory photo). The app shows "No connection. You can still publish". The draft is restored if the form is closed by mistake.
2. Publishing saves a `hangout.create` action in `pending_actions` with the path of the photo (a copy kept in `files/hangout_photos`) and shows "No connection: your Open Table will be published when you're back online".
3. When the connection returns, the action is sent in less than 10 seconds: the table is created with its photo, the action is deleted from the queue and the local copy of the photo is removed.
4. The photo shows in the table detail. After closing the app, turning the connection off and opening My Open Tables, the saved table shows "Last updated" and its detail still shows the photo, because it comes from the Coil disk cache.

![Form without connection](images/s4-offlinetable-01-form-offline-with-photo.png)
![Queued toast](images/s4-offlinetable-02-queued-toast.png)
![Published with its photo](images/s4-offlinetable-03-published-with-photo.png)
![Photo without connection after restarting the app](images/s4-offlinetable-04-detail-photo-offline-after-restart.png)

What was not checked: the case of a different student seeing that photo on a phone that never had a connection to it (it needs two accounts on two devices). The same disk cache is used there, filled by `prefetchPhotos`.

#### Saved session when the app starts

The app always started on the first screen, so the student had to sign in every time the app was closed. Now `AppStage` starts on Home when there is a saved session (`SessionVault.memberIdNow()`). If the refresh token has expired, `HttpGateway` already wipes the session and goes back to the first screen.

#### Open Tables: no map placeholder

The Open Tables tab showed a box that said "Campus Map Placeholder". It was not a real map and it did nothing, so it was removed. The tab goes straight from the header to the list of tables.

![Open Tables without the map placeholder](images/s4-opentables-without-map.png)

---

## 8. Micro-optimizations (Kotlin)

#### Sofía Arias

**How it was measured.** The numbers below were taken on an Android emulator (Medium Phone API 37, software GPU) with `dumpsys gfxinfo` (frames drawn and janky frames) and `/proc/<pid>/stat` (CPU time), alternating the version before and after, 3 runs each. They are an estimate: the profiler measurement on a real phone (Android Studio Profiler) is still to be added, and a software GPU changes the frame times, so only the differences that are large and repeat in every run are reported.

### 8.1 Compose each Home tab on its first visit (PR #66)

| | |
|---|---|
| **Problem** | `HomeShell` composed the five tabs at startup and kept them composed even when hidden. `PairingTab` has `PulseMatchButton`, with two infinite animations (spin and beat), so the app drew a frame on every vsync and used CPU the whole time, even with another tab on screen. |
| **Change** | Each tab is composed the first time it is selected and kept alive after that (state and scroll are kept). At startup only the visible tab is composed. |
| **Trade-off** | A tab that was never opened loads its data the first time it is opened. Open Tables, Friends and Match were checked and load correctly. |

| 10 seconds idle on the Schedule tab | Before (3 runs) | After (3 runs) |
|---|---|---|
| Frames drawn | 532 / 539 / 542 | 0 / 0 / 0 |
| CPU time (jiffies of 10 ms) | 470 / 493 / 467 | 6 / 13 / 3 |

The cold start time (`am start -W`) did not change (about 1.1 s in both versions).

### 8.2 Lazy list in Open Tables (PR #64)

| | |
|---|---|
| **Problem** | The Open Tables tab put all its cards (shadow, host avatar, photo) in a `Column` with `verticalScroll`, so every open table was composed and laid out at once. |
| **Change** | `LazyColumn` with `key = table id`: only the visible cards are composed. |

| Scroll of 30 tables (8 swipes up and down) | Before (3 runs) | After (3 runs) |
|---|---|---|
| Janky frames | 75.7 % / 68.3 % / 84.2 % | 39.3 % / 47.3 % / 31.4 % |

The initial load of the tab did not change, and the median and the 99th percentile of the frame time did not improve on the emulator, so this one has to be confirmed on a real phone. The 30 tables were fake and only existed in temporary builds used for the measurement.

### 8.3 Candidates that were measured and not submitted

| Candidate | Result |
|---|---|
| Pause the location check while the app is in the background | Nothing to gain: Android already freezes the app in the background and the loop did not run (0 checks in 7 minutes before the change). |
| Open `SessionVault` (encrypted preferences) off the main thread at startup | Cold start identical on the emulator (about 1166 ms before and after), where the Keystore is software. It could matter on a phone with a hardware Keystore, so it was not submitted until it is measured there (issue #60). |
