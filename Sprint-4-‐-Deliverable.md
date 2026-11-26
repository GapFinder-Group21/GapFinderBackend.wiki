# Sprint 4 - Deliverable


## Table of Contents

1. [Features](#1-features)
2. [Business Questions](#2-business-questions)
3. [Eventual connectivity (Kotlin)](#3-eventual-connectivity-kotlin)
4. [Local storage (Kotlin)](#4-local-storage-kotlin)
5. [Multi-threading (Kotlin)](#5-multi-threading-kotlin)
6. [Caching (Kotlin)](#6-caching-kotlin)
7. [Other changes in the Kotlin app](#7-other-changes-in-the-kotlin-app)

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

---

## 6. Caching (Kotlin)

| What is cached | Repository | Cache key | Time to live | Maximum entries | Cleared when |
|---|---|---|---|---|---|
| Match history | `MatchHistoryRepository` | member id | 1 minute if there is a match in progress, 10 minutes if not | 4 | A rating is sent (`RateCourier`) and on sign out (`Caches.clear`) |

`TtlCache` (`foundation/TtlCache.kt`) now accepts a time to live per entry (`put(key, value, ttl)`), not only one for the whole cache. The order to look for the data is: memory, Room, network.

**Why those times.** If a match is in progress, its state is about to change (it will finish and become ratable), so the data stays valid for only 1 minute. If every match is already closed, the history changes only when the student rates, so 10 minutes avoids repeated requests while they move between tabs. Sending a rating clears the cache, so the screen never shows the old state.

---

## 7. Other changes in the Kotlin app

#### Open Table photos without a connection (feedback of the Sprint 3 oral exam)

When a student uploaded an Open Table without a connection, the photo of the table did not show up for the others. The backend sends `Cache-Control: no-cache, no-store` on every photo (the default headers of Spring Security) and Coil respects that header, so it never saved the photos to its disk cache and without a connection there was nothing to show.

- Coil ignores that header for the photos (`GapFinderApplication`).
- The photos are downloaded to the disk cache when "Open Tables" and "My Open Tables" load online, even for tables the student has not opened (`prefetchPhotos`).
- The photo box shows a camera icon when the photo is missing, instead of an empty gap.

#### Saved session when the app starts

The app always started on the first screen, so the student had to sign in every time the app was closed. Now `AppStage` starts on Home when there is a saved session (`SessionVault.memberIdNow()`). If the refresh token has expired, `HttpGateway` already wipes the session and goes back to the first screen.

#### Open Tables: no map placeholder

The Open Tables tab showed a box that said "Campus Map Placeholder". It was not a real map and it did nothing, so it was removed. The tab goes straight from the header to the list of tables.

![Open Tables without the map placeholder](images/s4-opentables-without-map.png)
