---
title: "Spotify Database Management System"
subtitle: "Phase 2: Software Requirements Specification (SRS-lite)"
---

| Item | Value |
|---|---|
| Group | G-12 |
| Members | Muhammad Hamid Butt (BCSF25M008); Muhammad Usman Asif (BCSF25M006) |
| Repository | <https://github.com/Muhammad-Usman-06/db_project> |
| Date | 30 November 2026 |
| DBMS | PostgreSQL |


# 1. Introduction

## 1.1 Purpose and audience
This SRS defines the data requirements for the project. It guides data modelling, schema design, SQL, security and testing. Its readers are the group members and the course instructor or TA.

## 1.2 Problem statement
A music service has connected data about users, artists, albums, songs, genres, playlists, subscriptions, payments and listening. If these are not modelled with enforced rules, duplicate likes or follows, orphan payments and unclear play counts can make records and reports unreliable. The database will keep this data consistent and answer questions about song popularity, artist followers, genre listening and premium subscriptions.

## 1.3 Scope
**Included:** catalogue search data, playlists, likes, follows, listening history, user and catalogue administration, premium subscriptions, simulated payment records and reports.

**Excluded:** audio delivery, recommendation algorithms, real payment processing and production deployment. All payment data is synthetic. The optional AI-assisted application track is planned; the database remains the main deliverable.

## 1.4 Objectives
1. Model the catalogue, user activity and subscription data in at least 3NF.
2. Support the listener and administrator operations in this document.
3. Enforce business rules in the database.
4. Answer: What are the three most-played songs? Which artist has the most followers? Who has an active premium subscription? How much is each genre, including its subgenres, played?
5. Trace every requirement to data and a planned test.

## 1.5 Definitions

| Term | Definition |
|---|---|
| Listener | A registered user who searches the catalogue and manages personal music data. |
| Subscriber | A listener who has a premium enrollment. |
| Plan (Subscription) | A premium offer with a name, price and length in days. |
| Enrollment (User_Subscription) | One user's purchase of one plan. Status: PENDING, ACTIVE, CANCELLED or EXPIRED. |
| Active premium | Status is ACTIVE and start date <= current date < end date (Asia/Karachi). |
| Counted play | A listening event with at least 30 seconds played, or the full song if it is shorter than 30 seconds. Repeat listens count separately. |
| Catalogue | Artist, album, song and genre data. |


# 2. Stakeholders and user classes

| Stakeholder | Role | Data interaction | Access level |
|---|---|---|---|
| Listener | Uses the music data | Searches; manages playlists, likes and follows; views history; buys a plan | Read catalogue; read and change permitted own records |
| Subscriber | Premium listener | All listener actions; views and cancels own enrollment; views own payments | Listener access plus own subscription records |
| Administrator | Maintains the system | Manages users, catalogue, plans and enrollments; runs reports | Administrative access; no access to password hashes |
| Artist | Represented in the catalogue | Is credited on songs and albums and followed by listeners | No direct access |


# 3. Data collection and sources

| Data | Real-world source | Source in this project | Control |
|---|---|---|---|
| Accounts | Registration form | Synthetic test accounts | Required fields and unique email |
| Catalogue | Records from artists, labels or distributors | Administrator entry and synthetic seed data | Record the source; import third-party data only with permission |
| Playlists, likes, follows | Listener actions | SQL test data or the application | Valid references; no duplicates |
| Listening history | Playback events from a player | Generated test events | Counted-play definition |
| Subscriptions and payments | Purchase form and payment provider status | Simulated transactions | No payment credentials |


## 3.1 Interview record
- **Date:** 30 November 2026
- **Interviewer:** Muhammad Usman Asif
- **Participant role:** Listener

**Q1. How do you organize your playlists?**

Answer: I organize my playlists based on my mood, music genre, and activities. For example, I have separate playlists for relaxing, working out, and travelling.

**Q2. How do you usually search for music?**

Answer: I usually search by song name. Sometimes I explore playlists, and suggested songs to discover new music.

**Q3. When should a song count as played?**

Answer: I think a song should count as played when I have listened to at least 30 seconds of it. If I skip a song after only a few seconds, it should not count as played.

**Q4. What should happen when you cancel premium?**

Answer: My account should switch back to the free plan, but my playlists, saved songs, and account information should remain. I should only lose access to premium features.

**Q5. Which reports about music or listening would be useful?**

Answer: I would find reports about my most-played songs, favourite artists, total listening time. These reports would help me understand my music preferences.

**Q6. Which of your data should stay private, and how long should listening history be kept?**

Answer: My personal information, email address, and private listening activity should remain confidential.

## 3.2 Findings and resulting changes
This is feedback from one listener and may not represent other users.

| Finding | Effect on requirements |
|---|---|
| Playlists reflect mood, genre and activity; song order matters. | Playlist names can describe each purpose. FR-11 priority raised to Must. |
| Searches by song, artist or album; also explores recommendations and playlists. | FR-08 supports the three search types. Recommendations remain out of scope; browsing other users' playlists is not added. |
| A play should need at least 30 seconds. | Supports the counted-play definition. The rule for songs shorter than 30 seconds was not discussed. |
| Cancellation should keep the account, playlists and saved songs. | FR-19 and UC-06 updated; saved songs are treated as likes. Ad-free listening and offline downloads are outside this database scope. |
| Personal listening reports are useful. | Added FR-31. |
| Personal data and activity should be private; keep history at least one year and allow deletion. | Supports NFR-04 and 12-month retention. Added FR-32 for deletion on request. |

# 4. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall create and maintain user records, each with a unique identifier, unique email and account role. | Must |
| FR-02 | The system shall create and maintain artist records. | Must |
| FR-03 | The system shall create and maintain album records. | Must |
| FR-04 | The system shall create and maintain song records. | Must |
| FR-05 | The system shall maintain genre records and assign one or more genres to a song. | Must |
| FR-06 | The system shall record one or more artists for each song, with each artist's credit role. | Must |
| FR-07 | The system shall record one or more artists for each album. | Must |
| FR-08 | The system shall allow a listener to search the catalogue by song, artist, album or genre. | Must |
| FR-09 | The system shall allow a listener to create and view the listener's own playlists. | Must |
| FR-10 | The system shall allow a listener to add songs to and remove songs from an owned playlist. | Must |
| FR-11 | The system shall preserve the order of songs within each playlist. | Must |
| FR-12 | The system shall allow a listener to like a song. | Must |
| FR-13 | The system shall allow a listener to view and remove the listener's own likes. | Should |
| FR-14 | The system shall allow a listener to follow an artist. | Must |
| FR-15 | The system shall allow a listener to view and remove the listener's own follows. | Should |
| FR-16 | The system shall record each listening event with user, song, start time and seconds played. | Must |
| FR-17 | The system shall allow a listener to view the listener's own listening history. | Must |
| FR-18 | The system shall maintain subscription plans and each user's enrollments in those plans. | Must |
| FR-19 | The system shall allow a listener to purchase a premium plan and a subscriber to view or cancel an enrollment, keeping the account, playlists and likes after cancellation. | Must |
| FR-20 | The system shall record each payment attempt for an enrollment with its amount, time and status. | Must |
| FR-21 | The system shall allow an administrator to manage user, artist, album, song, genre and subscription records. | Must |
| FR-22 | The system shall report the three most-played songs for a selected period (default: last 30 days). | Must |
| FR-23 | The system shall report the artist or tied artists with the most followers. | Must |
| FR-24 | The system shall list users with an active premium subscription. | Must |
| FR-25 | The system shall reject any record that refers to a nonexistent parent record. | Must |
| FR-26 | The system shall restrict administrative data changes to authorized administrators. | Must |
| FR-27 | The system shall organize genres in a parent-child hierarchy. | Must |
| FR-28 | The system shall store each registered account's password hash and its change time separately from the user's profile. | Must |
| FR-29 | The system shall process an account deletion by removing or anonymizing personal data as stated in Section 5.4. | Should |
| FR-30 | The system shall report counted plays for each genre including all its subgenres. | Could |
| FR-31 | The system shall show a listener personal reports of most-played songs, top artists and genres by counted plays, total listening time, and activity by day or month. | Should |
| FR-32 | The system shall allow a listener to delete the listener's own listening history at any time. | Must |


# 5. Data requirements

## 5.1 Data to be stored
These are requirement-level fields. Data types, keys and normalization will be finalized in Phases 3 to 5. Fields are mandatory unless marked optional.

| Entity | Main data |
|---|---|
| User | user ID, name, email, account role (listener or administrator), account status, created time |
| User_Credential | user ID, password hash, password-changed time |
| Artist | artist ID, name, biography (optional) |
| Album | album ID, title, release date (optional) |
| Song | song ID, title, duration in seconds, album ID (optional for singles) |
| Genre | genre ID, name, parent genre ID (optional for top-level genres) |
| Song_Genre | song ID, genre ID |
| Song_Artist | song ID, artist ID, credit role |
| Album_Artist | album ID, artist ID |
| Playlist | playlist ID, owner user ID, name, created time |
| Playlist_Song | playlist ID, song ID, position, added time |
| Liked_Song | user ID, song ID, liked time |
| Followed_Artist | user ID, artist ID, followed time |
| Listening_History | event ID, user ID, song ID, start time, seconds played |
| Subscription | plan ID, plan name, price (PKR), length in days, available flag |
| User_Subscription | enrollment ID, user ID, plan ID, status, start and end dates (optional while PENDING) |
| Payment | enrollment ID, payment number, amount (PKR), payment time, status (SUCCESS or FAILED) |


## 5.2 Relationship coverage

| Course need | Planned relationship |
|---|---|
| One-to-one | User and User_Credential. The separation lets password hashes have stricter access than profile data. Each registered account has one credential. |
| One-to-many with a dependent entity | User_Subscription to Payment. Payment is dependent (weak): it is identified by the enrollment ID and payment number. |
| Many-to-many | Song and Artist (Song_Artist); Playlist and Song (Playlist_Song); Song and Genre (Song_Genre). |
| Self-referencing hierarchy | A Genre may have one parent Genre and many child genres, for example Rock and its subgenre Alternative Rock. |


## 5.3 Data quality rules
- **Validity:** Roles, statuses, durations, amounts and dates accept only valid values. Timestamps include a time zone.
- **Uniqueness:** Every record has a unique key. Email, plan name and genre name are unique. Artist, album and song names need not be unique. Duplicate relationship pairs are rejected.
- **Completeness:** Mandatory fields cannot be missing. Every published song has at least one artist and one genre, and every album has at least one artist. These will be checked at transaction commit.
- **Consistency:** References must point to existing records. Payment amount must match the plan price at purchase.
- **Test data:** Synthetic data is labelled and kept separate from any real personal data.

## 5.4 Retention and deletion
These are the retention rules for the course prototype, not legal retention periods.

- Account, playlist, like and follow data is kept until the user removes it, the account is deleted or the project data is cleared.
- Listening events are kept for 12 months, then deleted, unless the listener deletes them or the account earlier, or all project data is deleted after grading. Reports cover only retained events.
- Enrollment and payment records are kept until the project data is cleared.
- On account deletion, credentials, playlists, likes, follows and history are deleted. Active or pending enrollments are cancelled. If enrollment records exist, the user record is anonymized (name and email replaced) and disabled; otherwise it is deleted.
- Backups are kept for up to 30 days. Account and history deletions are reapplied after restoring an older backup, using a deletion log (user ID, deletion type and time) kept separately for 30 days.
- All project data and backups are deleted within 30 days after final grading.

## 5.5 Expected volume and growth
The figures below are planning estimates for a small pilot, not measurements. Growth is the expected number of new rows in the first year, before retention cleanup.

| Data | Initial estimate | Yearly growth estimate |
|---|---|---|
| Users | 500 | 500 |
| Artists / albums | 200 / 500 | 100 / 250 |
| Songs | 5,000 | 2,500 |
| Playlists / playlist entries | 1,000 / 20,000 | 1,000 / 20,000 |
| Likes / follows | 10,000 / 3,000 | 10,000 / 3,000 |
| Listening events | 50,000 | 200,000 |
| Enrollments / payments | 100 / 120 | 300 / 360 |


Genres and plans are small reference tables expected to change rarely. Credentials grow with users, and song-artist, album-artist and song-genre links grow with the catalogue. Phase 6 sample data will have 30 to 50 rows in main tables and at least 500 in the largest table, expected to be Listening_History. The volumes in NFR-02 and NFR-03 are separate, larger synthetic stress tests.

# 6. Business rules
All rules will be enforced in PostgreSQL. Enforcement will be implemented and tested in later phases.

| ID | Rule | Related FRs | Database enforcement |
|---|---|---|---|
| BR-01 | Each email address belongs to only one user, ignoring letter case. | FR-01 | Unique index on lower(email); NOT NULL |
| BR-02 | Each registered account has exactly one credential record; a credential belongs to exactly one user. Anonymized accounts have none. | FR-28, FR-29 | user_id is both primary and foreign key of User_Credential; a deferred trigger checks that it exists |
| BR-03 | Song duration must be greater than 0 seconds. | FR-04 | CHECK |
| BR-04 | Seconds played must be from 0 to the song's duration. | FR-16, FR-22 | CHECK for the lower bound; trigger for the upper bound |
| BR-05 | A song cannot appear twice in one playlist, and each position is positive and unique within it. | FR-10, FR-11 | UNIQUE keys and CHECK |
| BR-06 | A user can like a given song only once. | FR-12, FR-13 | Composite primary key |
| BR-07 | A user can follow a given artist only once. | FR-14, FR-15, FR-23 | Composite primary key |
| BR-08 | A genre cannot be its own parent or ancestor. | FR-27, FR-30 | Self-referencing foreign key; CHECK and cycle-prevention trigger |
| BR-09 | Plan price and payment amount must be greater than 0, and plan length must be at least 1 day. | FR-18, FR-20 | CHECK |
| BR-10 | An enrollment's end date must be later than its start date. | FR-18, FR-19 | CHECK |
| BR-11 | A user cannot have two ACTIVE enrollments with overlapping date ranges. | FR-19, FR-24 | Exclusion constraint on user and date range |
| BR-12 | An enrollment can become ACTIVE only if it has a successful payment. | FR-19, FR-20, FR-24 | Trigger checked within the transaction |
| BR-13 | A payment cannot exist without its enrollment and is numbered uniquely within it. | FR-20, FR-25 | Composite primary key (enrollment_id, payment_no); NOT NULL foreign key |
| BR-14 | Only the owner may change a playlist's contents through listener access. | FR-09, FR-10, FR-26 | Row-level security |


# 7. Non-functional requirements
Performance figures are targets. Test hardware, data volume and results will be recorded.

| ID | Area | Requirement |
|---|---|---|
| NFR-01 | Integrity | The database shall enforce keys, NOT NULL, UNIQUE, CHECK, DEFAULT and the rules in Section 6; all invalid-data tests must be rejected. |
| NFR-02 | Performance | Search shall return the first 20 results in under 1 second with 100,000 songs. |
| NFR-03 | Performance | The top-song and active-subscriber reports shall each finish in under 3 seconds with 500,000 history rows. |
| NFR-04 | Security | Database roles shall apply least privilege. Listeners shall not access others' private data; only the authentication role may read password hashes. Administrators shall not read them. |
| NFR-05 | Privacy | Only the fields needed for this scope shall be collected. No card numbers, CVVs, payment passwords or plaintext passwords shall be stored; retention shall follow Section 5.4. |
| NFR-06 | Consistency | A payment and its related enrollment change shall commit together; any database error shall roll back both. |
| NFR-07 | Backup and recovery | A backup shall be taken weekly during development and before each schema change. Restore shall take at most 30 minutes, losing no changes made before the latest backup. |
| NFR-08 | Availability | The database shall be running and accepting queries before each scheduled demonstration. No production uptime is claimed. |
| NFR-09 | Scalability | NFR-02 and NFR-03 shall still pass at the stated test volumes, which exceed the one-year estimate; query plans shall be recorded. |


# 8. Use cases

## 8.1 Use case diagram
```mermaid
flowchart LR
    L["«actor»<br/>Listener"]
    S["«actor»<br/>Subscriber"]
    A["«actor»<br/>Administrator"]
    subgraph SYS["Spotify Database Management System"]
        U1(["UC-01 Search catalogue"])
        U2(["UC-02 Manage playlist"])
        U3(["UC-03 Manage likes"])
        U4(["UC-04 Manage follows"])
        U5(["UC-05 Manage history and personal reports"])
        U6(["UC-06 Manage subscription"])
        U7(["UC-07 Maintain users and catalogue"])
        U8(["UC-08 Run reports"])
    end
    S -- "is a (generalization)" --> L
    L --- U1 & U2 & U3 & U4 & U5 & U6
    U6 & U7 & U8 --- A
```

## 8.2 Detailed descriptions


### UC-01: Search catalogue
| Field | Description |
|---|---|
| Actor | Listener (including subscriber) |
| Precondition | The actor has catalogue read access. |
| Main flow | 1. Actor enters a song, artist, album or genre term. 2. System validates it. 3. System searches the catalogue. 4. System returns matches. |
| Alternate flow | Invalid input is rejected. No match returns an empty result. |
| Postcondition | No data changes. |
| Requirements | FR-08; NFR-02 |


### UC-02: Manage playlist
| Field | Description |
|---|---|
| Actor | Listener |
| Precondition | The listener is signed in. A playlist being changed belongs to the listener. |
| Main flow | 1. Listener creates or selects a playlist. 2. Listener adds, removes or reorders a song. 3. System checks ownership, references and position. 4. System saves and returns the playlist. |
| Alternate flow | A missing song, duplicate entry or non-owner request is rejected. |
| Postcondition | The valid change is saved, or data is unchanged. |
| Requirements | FR-09 to FR-11, FR-25; BR-05, BR-14 |


### UC-05: Manage listening history and personal reports
| Field | Description |
|---|---|
| Actor | Listener |
| Precondition | The listener is signed in. |
| Main flow | 1. Listener requests history or a personal report. 2. System checks identity. 3. System retrieves or summarizes the listener's own events (history is newest first). 4. System returns the result. To delete history, the listener confirms the request and the system deletes the listener's own events. |
| Alternate flow | No history returns an empty result. Access to or deletion of another user's history is denied. |
| Postcondition | Viewing changes no data. Confirmed deletion removes the events, so later reports exclude them. |
| Requirements | FR-16, FR-17, FR-31, FR-32; NFR-04 |


### UC-06: Manage subscription
| Field | Description |
|---|---|
| Actor | Listener or subscriber; administrator |
| Precondition | The actor is signed in. For a purchase, an available plan exists. |
| Main flow | Purchase: 1. Listener selects a plan. 2. System creates a PENDING enrollment. 3. System receives a simulated successful payment. 4. System records it, sets the dates and activates the enrollment in one transaction. 5. System returns the status. |
| Alternate flow | Failed payment: it is recorded as FAILED and the enrollment stays PENDING. Overlapping active enrollment: activation is rejected. Database error: the transaction rolls back. Cancellation: the subscriber or administrator sets the enrollment to CANCELLED and premium access ends immediately; the account, playlists and likes remain. Expiry: access ends on the end date and the status is later set to EXPIRED. |
| Postcondition | Enrollment and payment records are consistent. |
| Requirements | FR-18 to FR-21, FR-25; BR-09 to BR-13; NFR-06 |


### UC-07: Maintain users and catalogue
| Field | Description |
|---|---|
| Actor | Administrator (own-account actions: listener) |
| Precondition | The actor is signed in and authorized. |
| Main flow | 1. Administrator selects a user or catalogue record. 2. Administrator creates or updates it. 3. System validates access and rules. 4. System saves the change. |
| Alternate flow | Unauthorized or invalid changes are rejected. A referenced catalogue record cannot be deleted in a way that leaves orphans. A listener may request deletion of their own account, handled as in Section 5.4. |
| Postcondition | Valid changes are saved and integrity is preserved. |
| Requirements | FR-01 to FR-07, FR-21, FR-25 to FR-29; BR-01 to BR-03, BR-08 |


### UC-08: Run reports
| Field | Description |
|---|---|
| Actor | Administrator |
| Precondition | The administrator is signed in. |
| Main flow | 1. Administrator selects a report. 2. Administrator sets a period if needed. 3. System checks access. 4. System runs the query. 5. System returns results. Top songs are ordered by counted plays, then song ID to break ties. |
| Alternate flow | No qualifying data returns an empty result. An invalid period or unauthorized request is rejected. |
| Postcondition | No operational data changes. |
| Requirements | FR-22 to FR-24, FR-30; NFR-03 |


# 9. Assumptions, constraints and risks

## 9.1 Assumptions
- Each account has one role: listener or administrator.
- A song belongs to at most one album.
- Prices and payments use PKR. Cancellation ends access immediately; refunds are out of scope.
- Dates are evaluated in Asia/Karachi time. An enrollment's end date is exclusive.

## 9.2 Constraints
- The project is completed by two students in weekly phases, before finals.
- One DBMS is used: PostgreSQL.
- The design needs at least 10 tables after normalization; 1:1, 1:N and M:N relationships; a one-to-many with a dependent entity; a hierarchy; and at least 8 database-enforced rules.
- Documents are submitted as PDF, scripts as .sql and diagrams also as PNG. Scripts must run on a clean database.
- The topic must be approved, unique in the class and not a tutorial clone.

## 9.3 Top five risks

| ID | Risk | Likelihood / impact | Mitigation | Owner |
|---|---|---|---|---|
| R-01 | The Spotify-style topic may be judged unoriginal. | Medium / High | Confirm approval with the TA; deepen artist-credit and genre-hierarchy analysis if changes are requested. | Both |
| R-02 | Feedback from one listener may not represent other users. | Medium / Medium | Seek more user feedback and record any changes. | Both |
| R-03 | Triggers, row-level security or exclusion constraints may be implemented incorrectly. | Medium / High | Prototype early and test valid, invalid and concurrent cases. | Both |
| R-04 | SRS, ERD, SQL and tests may become inconsistent. | Medium / High | Update traceability and the change log with every design change. | Both |
| R-05 | Personal or payment-related data may be exposed. | Low / High | Use synthetic data, least privilege and no payment credentials. | Both |


# 10. Traceability matrix
Entities, queries and tests are planned targets. Each requirement has a test ID with the same number: FR-01 is tested by T-FR-01.

## 10.1 Functional requirements

| Requirement | Use case | Entity / data | Planned test (and query) |
|---|---|---|---|
| FR-01 | UC-07 | User | T-FR-01: Create user; reject duplicate email |
| FR-02 | UC-07 | Artist | T-FR-02: Create, read and update artist |
| FR-03 | UC-07 | Album | T-FR-03: Create, read and update album |
| FR-04 | UC-07 | Song | T-FR-04: Create, read and update song |
| FR-05 | UC-07 | Genre, Song_Genre | T-FR-05: Assign two genres to one song |
| FR-06 | UC-07 | Song_Artist | T-FR-06: Store primary and featured credits |
| FR-07 | UC-07 | Album_Artist | T-FR-07: Store a two-artist album |
| FR-08 | UC-01 | Song, Artist, Album, Genre | T-FR-08: Q-01; matches and no match |
| FR-09 | UC-02 | Playlist | T-FR-09: Create and view own playlist |
| FR-10 | UC-02 | Playlist_Song | T-FR-10: Add and remove a song |
| FR-11 | UC-02 | Playlist_Song | T-FR-11: Return songs in position order |
| FR-12 | UC-03 | Liked_Song | T-FR-12: Record a like |
| FR-13 | UC-03 | Liked_Song | T-FR-13: View and remove own like |
| FR-14 | UC-04 | Followed_Artist | T-FR-14: Record a follow |
| FR-15 | UC-04 | Followed_Artist | T-FR-15: View and remove own follow |
| FR-16 | UC-05 | Listening_History | T-FR-16: Store event with all fields |
| FR-17 | UC-05 | Listening_History | T-FR-17: Q-02; own rows only |
| FR-18 | UC-06 | Subscription, User_Subscription | T-FR-18: Create plan and enrollment |
| FR-19 | UC-06 | User_Subscription | T-FR-19: Purchase, view and cancel |
| FR-20 | UC-06 | Payment | T-FR-20: Record successful and failed attempts |
| FR-21 | UC-06, UC-07 | User, catalogue tables, Subscription, User_Subscription | T-FR-21: Administrator maintenance operations |
| FR-22 | UC-08 | Listening_History, Song | T-FR-22: Q-03; ranking, 30-second rule, ties |
| FR-23 | UC-08 | Followed_Artist, Artist | T-FR-23: Q-04; counts and ties |
| FR-24 | UC-08 | User, User_Subscription | T-FR-24: Q-05; status and date boundaries |
| FR-25 | UC-02, UC-06, UC-07 | All related tables | T-FR-25: Insert invalid foreign keys |
| FR-26 | UC-07 | Database roles and grants | T-FR-26: Attempt change as listener and as administrator |
| FR-27 | UC-07 | Genre (parent_genre_id) | T-FR-27: Create parent and child genre |
| FR-28 | UC-07 | User, User_Credential | T-FR-28: One credential per user; reject a second |
| FR-29 | UC-07 | User and user-owned tables | T-FR-29: Delete account; check remaining rows |
| FR-30 | UC-08 | Genre, Song_Genre, Listening_History | T-FR-30: Q-06 recursive query; count each event once |
| FR-31 | UC-05 | Listening_History, Song, Song_Artist, Artist, Song_Genre, Genre | T-FR-31: Q-07; compare totals with known test events; own data only |
| FR-32 | UC-05 | Listening_History | T-FR-32: Delete own history; deny deleting another user's |


## 10.2 Business rules

| Rule | Entity / data | Planned test |
|---|---|---|
| BR-01 | User | T-BR-01: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-02 | User, User_Credential | T-BR-02: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-03 | Song | T-BR-03: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-04 | Listening_History, Song | T-BR-04: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-05 | Playlist_Song | T-BR-05: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-06 | Liked_Song | T-BR-06: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-07 | Followed_Artist | T-BR-07: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-08 | Genre | T-BR-08: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-09 | Subscription, Payment | T-BR-09: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-10 | User_Subscription | T-BR-10: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-11 | User_Subscription | T-BR-11: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-12 | User_Subscription, Payment | T-BR-12: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-13 | Payment | T-BR-13: attempt to violate the rule (rejected); confirm a valid case succeeds |
| BR-14 | Playlist, Playlist_Song | T-BR-14: attempt to violate the rule (rejected); confirm a valid case succeeds |


## 10.3 Non-functional requirements

| Requirement | Entity / data | Planned test |
|---|---|---|
| NFR-01 | All tables | T-NFR-01: Run invalid-data tests |
| NFR-02 | Catalogue tables | T-NFR-02: Time search over 20 runs |
| NFR-03 | Listening_History, Song, User, User_Subscription | T-NFR-03: Time both reports over 20 runs |
| NFR-04 | Roles, private tables | T-NFR-04: Access tests for each role |
| NFR-05 | All personal data | T-NFR-05: Inspect schema and data; run retention cleanup |
| NFR-06 | User_Subscription, Payment | T-NFR-06: Force an error mid-transaction |
| NFR-07 | Whole database | T-NFR-07: Timed restore into a clean database; compare row counts |
| NFR-08 | Database server | T-NFR-08: Pre-demonstration startup check |
| NFR-09 | Catalogue and history tables | T-NFR-09: Load test and EXPLAIN ANALYZE |


# 11. Supporting artifacts

## 11.1 Roles
Primary roles: **Hamid, Database Developer** (SRS, interview, traceability; also coordinates submissions and TA contact). **Usman, Database Developer** (DDL, queries, procedures, triggers). Both members create, review and must be able to explain all work.

## 11.2 Project plan (task board by week)

| Week / phase | Deliverable | Hamid | Usman | Status |
|---|---|---|---|---|
| 2 | SRS-lite | Requirements, traceability | Business rules, review | In progress |
| 3 | Entities and relationships | Entities, attributes | Relationships, rule enforcement | Planned |
| 4 | ERD / EER | Coverage review | Lead diagram | Planned |
| 5 | Schema and normalization | Lead mapping and 3NF | Dependency review | Planned |
| 6 | DDL and sample data | Data dictionary, test data | Lead DDL | Planned |
| 7 | Queries, views, indexes | Report queries, results review | Lead SQL and indexes | Planned |
| 8 | Advanced features | Transaction scenarios, recovery plan | Procedures, triggers, security | Planned |
| 9 | Application and testing | Test plan and evidence | Application integration | Planned |
| 10 | Report, demo, viva | Report, demo | Scripts, demo | Planned |


## 11.3 Version control
SRS files, diagrams, SQL, test data and evidence are to be kept in the shared repository listed on the first page. Each member commits their own work, and the TA is given access. No secrets or real payment data are committed.

## 11.4 Change log

| Version | Date | Change | Reason |
|---|---|---|---|
| 1.1 | 30 Nov 2026 | Combined two SRS drafts and expanded traceability. | Improve course alignment. |
| 1.2 | 30 Nov 2026 | Specified PostgreSQL, data, retention and volume; added User_Credential and Song_Genre; made hierarchy mandatory; defined subscriptions and plays; revised rules, use cases, roles and test IDs; added FR-28 to FR-30. | Close gaps against the course brief. |
| 1.3 | 30 Nov 2026 | Added interview record; raised FR-11 to Must; clarified cancellation and deletion; added FR-31 and FR-32. | Listener interview feedback. |


# References
1. Database Systems Semester Project course brief.
2. G-12 Phase 1 project proposal, [project_proposal.md](https://github.com/Muhammad-Usman-06/db_project/blob/4154ae3009ef03be757e16986cc854192ba56781/project_proposal.md).
