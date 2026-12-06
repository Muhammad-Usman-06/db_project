# Phase 5: Relational Schema and Normalization

## Project information

| Field | Details |
|---|---|
| Project | Spotify Database Management System |
| Group | G-12 |
| Members | Muhammad Hamid Butt (BCSF25M008); Muhammad Usman Asif (BCSF25M006) |
| DBMS | PostgreSQL |
| Phase | 5 - Relational Schema and Normalization |
| Basis | G-12 SRS-lite , Phase 3 Entities/Relationships/Rules, and Phase 4 ERD |

This document maps the Phase 4 logical ERD to relations, specifies keys and referential actions, records the functional dependencies, and proves normalization through BCNF. Names in the ERD are retained in prose. The physical PostgreSQL name `app_user` is used for logical entity `User` to avoid quoting a keyword-like identifier; other table names are lowercase snake_case.

## 1. Mapping the ERD to relations

The mapping follows the standard ER-to-relational rules in the order shown below.

| Step | ER construct | Mapping decision | Result |
|---|---|---|---|
| 1 | Strong entities | Create one relation per entity; use its identifier as the primary key and carry over single-valued attributes. | `app_user`, `artist`, `album`, `song`, `genre`, `playlist`, `listening_history`, `subscription`, `user_subscription` |
| 2 | 1:1 User–User_Credential | Create a separate credential relation. Its `user_id` is both its primary key and a foreign key to `app_user`. This preserves the separate access boundary for password data. A deferred constraint enforces one credential for each registered account; an anonymized account may have none. | `user_credential` |
| 3 | 1:N relationships | Put the parent key on the N-side. The song-to-album and genre-to-parent references are nullable because a song may be a single and a top-level genre has no parent. Required ownership/event/enrollment references are non-null. | `song.album_id`, `genre.parent_genre_id`, `playlist.owner_user_id`, `listening_history.user_id/song_id`, `user_subscription.user_id/plan_id` |
| 4 | M:N relationships | Create an associative relation for each relationship. The two parent keys form its composite primary key. Relationship attributes remain in the associative relation. | `song_genre`, `song_artist`, `album_artist`, `playlist_song`, `liked_song`, `followed_artist` |
| 5 | Weak entity Payment | Include the identifying owner's key plus the partial key `payment_no`. The combined key identifies a payment attempt and the enrollment foreign key is mandatory. | `payment(enrollment_id, payment_no, ...)` |
| 6 | Multivalued attributes | Represent the many genres per song, artists per song, and artists per album as rows in separate associative relations, rather than repeating columns or storing lists. | `song_genre`, `song_artist`, `album_artist` |
| 7 | Recursive 1:N Genre hierarchy | Store the parent genre ID as a nullable self-reference. A foreign key prevents missing parents; a check and trigger prevent self-parenting and longer cycles. | `genre.parent_genre_id` |
| 8 | Derived attributes | Do not store values that can be calculated from base data. Compute them in report queries or views. | Active premium, counted plays, play counts, follower counts, genre totals, listening-time totals |

No composite attributes or n-ary relationships remain in the Phase 4 design. Playlist order is represented by `position` on `playlist_song`, where it describes the relationship between a playlist and one of its songs.

## 2. Complete relational schema

`PK` denotes a primary key, `FK` a foreign key, and `UNIQUE` an alternate candidate key or unique constraint. Unless stated otherwise, all listed attributes are `NOT NULL`. Every foreign key uses `ON UPDATE RESTRICT`; surrogate IDs are generated identifiers and are treated as immutable.

```text
app_user(
  user_id BIGINT GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(100),
  email VARCHAR(255),
  account_role VARCHAR(10),
  account_status VARCHAR(15),
  created_at TIMESTAMPTZ,
  PK (user_id),
  UNIQUE INDEX (lower(email)),
  CHECK account_role IN ('listener', 'administrator')
)

user_credential(
  user_id BIGINT,
  password_hash TEXT,
  password_changed_at TIMESTAMPTZ,
  PK (user_id),
  FK (user_id) REFERENCES app_user(user_id)
     ON DELETE CASCADE ON UPDATE RESTRICT
)

artist(
  artist_id BIGINT GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(150),
  biography TEXT NULL,
  PK (artist_id)
)

album(
  album_id BIGINT GENERATED ALWAYS AS IDENTITY,
  title VARCHAR(200),
  release_date DATE NULL,
  PK (album_id)
)

song(
  song_id BIGINT GENERATED ALWAYS AS IDENTITY,
  title VARCHAR(200),
  duration_seconds INTEGER,
  album_id BIGINT NULL,
  PK (song_id),
  CHECK (duration_seconds > 0),
  FK (album_id) REFERENCES album(album_id)
     ON DELETE SET NULL ON UPDATE RESTRICT
)

genre(
  genre_id BIGINT GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(80),
  parent_genre_id BIGINT NULL,
  PK (genre_id),
  UNIQUE (name),
  CHECK (parent_genre_id IS NULL OR parent_genre_id <> genre_id),
  FK (parent_genre_id) REFERENCES genre(genre_id)
     ON DELETE SET NULL ON UPDATE RESTRICT
)

song_genre(
  song_id BIGINT,
  genre_id BIGINT,
  PK (song_id, genre_id),
  FK (song_id) REFERENCES song(song_id)
     ON DELETE CASCADE ON UPDATE RESTRICT,
  FK (genre_id) REFERENCES genre(genre_id)
     ON DELETE RESTRICT ON UPDATE RESTRICT
)

song_artist(
  song_id BIGINT,
  artist_id BIGINT,
  credit_role VARCHAR(20),
  PK (song_id, artist_id),
  FK (song_id) REFERENCES song(song_id)
     ON DELETE CASCADE ON UPDATE RESTRICT,
  FK (artist_id) REFERENCES artist(artist_id)
     ON DELETE RESTRICT ON UPDATE RESTRICT
)

album_artist(
  album_id BIGINT,
  artist_id BIGINT,
  PK (album_id, artist_id),
  FK (album_id) REFERENCES album(album_id)
     ON DELETE CASCADE ON UPDATE RESTRICT,
  FK (artist_id) REFERENCES artist(artist_id)
     ON DELETE RESTRICT ON UPDATE RESTRICT
)

playlist(
  playlist_id BIGINT GENERATED ALWAYS AS IDENTITY,
  owner_user_id BIGINT,
  name VARCHAR(100),
  created_at TIMESTAMPTZ,
  PK (playlist_id),
  FK (owner_user_id) REFERENCES app_user(user_id)
     ON DELETE CASCADE ON UPDATE RESTRICT
)

playlist_song(
  playlist_id BIGINT,
  song_id BIGINT,
  position INTEGER,
  added_at TIMESTAMPTZ,
  PK (playlist_id, song_id),
  UNIQUE (playlist_id, position) DEFERRABLE INITIALLY DEFERRED,
  CHECK (position > 0),
  FK (playlist_id) REFERENCES playlist(playlist_id)
     ON DELETE CASCADE ON UPDATE RESTRICT,
  FK (song_id) REFERENCES song(song_id)
     ON DELETE CASCADE ON UPDATE RESTRICT
)

liked_song(
  user_id BIGINT,
  song_id BIGINT,
  liked_at TIMESTAMPTZ,
  PK (user_id, song_id),
  FK (user_id) REFERENCES app_user(user_id)
     ON DELETE CASCADE ON UPDATE RESTRICT,
  FK (song_id) REFERENCES song(song_id)
     ON DELETE CASCADE ON UPDATE RESTRICT
)

followed_artist(
  user_id BIGINT,
  artist_id BIGINT,
  followed_at TIMESTAMPTZ,
  PK (user_id, artist_id),
  FK (user_id) REFERENCES app_user(user_id)
     ON DELETE CASCADE ON UPDATE RESTRICT,
  FK (artist_id) REFERENCES artist(artist_id)
     ON DELETE CASCADE ON UPDATE RESTRICT
)

listening_history(
  event_id BIGINT GENERATED ALWAYS AS IDENTITY,
  user_id BIGINT,
  song_id BIGINT,
  started_at TIMESTAMPTZ,
  seconds_played INTEGER,
  PK (event_id),
  CHECK (seconds_played >= 0),
  FK (user_id) REFERENCES app_user(user_id)
     ON DELETE CASCADE ON UPDATE RESTRICT,
  FK (song_id) REFERENCES song(song_id)
     ON DELETE RESTRICT ON UPDATE RESTRICT
)

subscription(
  plan_id BIGINT GENERATED ALWAYS AS IDENTITY,
  plan_name VARCHAR(60),
  price_pkr NUMERIC(10,2),
  length_days INTEGER,
  is_available BOOLEAN,
  PK (plan_id),
  UNIQUE (plan_name),
  CHECK (price_pkr > 0),
  CHECK (length_days >= 1)
)

user_subscription(
  enrollment_id BIGINT GENERATED ALWAYS AS IDENTITY,
  user_id BIGINT,
  plan_id BIGINT,
  status VARCHAR(10),
  start_date DATE NULL,
  end_date DATE NULL,
  PK (enrollment_id),
  CHECK (status IN ('PENDING', 'ACTIVE', 'CANCELLED', 'EXPIRED')),
  CHECK (
    (status = 'PENDING' AND start_date IS NULL AND end_date IS NULL)
    OR
    (status = 'CANCELLED'
       AND ((start_date IS NULL AND end_date IS NULL)
            OR (start_date IS NOT NULL AND end_date IS NOT NULL AND end_date > start_date)))
    OR
    (status IN ('ACTIVE', 'EXPIRED')
       AND start_date IS NOT NULL AND end_date IS NOT NULL AND end_date > start_date)
  ),
  FK (user_id) REFERENCES app_user(user_id)
     ON DELETE RESTRICT ON UPDATE RESTRICT,
  FK (plan_id) REFERENCES subscription(plan_id)
     ON DELETE RESTRICT ON UPDATE RESTRICT
)

payment(
  enrollment_id BIGINT,
  payment_no INTEGER,
  amount_pkr NUMERIC(10,2),
  paid_at TIMESTAMPTZ,
  status VARCHAR(7),
  PK (enrollment_id, payment_no),
  CHECK (amount_pkr > 0),
  CHECK (status IN ('SUCCESS', 'FAILED')),
  FK (enrollment_id) REFERENCES user_subscription(enrollment_id)
     ON DELETE CASCADE ON UPDATE RESTRICT
)
```

The schema has 17 relations. No uniqueness is imposed on artist, album, song, playlist, or user names; the requirements allow such names to repeat. `lower(email)` is unique so email uniqueness is case-insensitive. The email itself remains the stored value.

### 2.1 Referential actions and reasons

| Foreign key | `ON DELETE` | Reason |
|---|---|---|
| `user_credential.user_id` → `app_user.user_id` | CASCADE | A credential must not survive deletion of its account. |
| `song.album_id` → `album.album_id` | SET NULL | Removing an album leaves its tracks as standalone songs rather than deleting the music records. |
| `genre.parent_genre_id` → `genre.genre_id` | SET NULL | Removing a parent makes its direct children top-level genres; it does not remove the child genres or their assignments. |
| `song_genre.song_id` → `song.song_id` | CASCADE | A classification link has no meaning once its song is deleted. |
| `song_genre.genre_id` → `genre.genre_id` | RESTRICT | Every song must keep at least one genre. A genre that is still assigned to songs cannot be deleted; the administrator must reassign or remove those links first. |
| `song_artist.song_id` → `song.song_id` | CASCADE | A credit link has no meaning once its song is deleted. |
| `song_artist.artist_id` → `artist.artist_id` | RESTRICT | Every song must keep at least one artist credit. An artist who is still credited on a song cannot be deleted; the credits must be reassigned first. |
| `album_artist.album_id` → `album.album_id` | CASCADE | An album credit has no meaning once its album is deleted. |
| `album_artist.artist_id` → `artist.artist_id` | RESTRICT | Every album must keep at least one artist. An artist who is still credited on an album cannot be deleted; the credits must be reassigned first. |
| `playlist.owner_user_id` → `app_user.user_id` | CASCADE | Account deletion removes its playlists, as required by the account-deletion policy. |
| `playlist_song.playlist_id` → `playlist.playlist_id`; `playlist_song.song_id` → `song.song_id` | CASCADE | A playlist entry is dependent on both the playlist and the referenced song. |
| `liked_song.user_id` → `app_user.user_id`; `liked_song.song_id` → `song.song_id` | CASCADE | A like belongs only to the user/song pair and is removed with either endpoint. |
| `followed_artist.user_id` → `app_user.user_id`; `followed_artist.artist_id` → `artist.artist_id` | CASCADE | A follow belongs only to the user/artist pair and is removed with either endpoint. |
| `listening_history.user_id` → `app_user.user_id` | CASCADE | Account deletion explicitly removes the user's history. |
| `listening_history.song_id` → `song.song_id` | RESTRICT | A song with retained listening events cannot be physically removed and thereby erase the referenced history. Purge eligible history first under the retention policy. |
| `user_subscription.user_id` → `app_user.user_id` | RESTRICT | Enrollment records are retained. If enrollments exist, anonymize and disable the account instead of deleting it. |
| `user_subscription.plan_id` → `subscription.plan_id` | RESTRICT | A plan referenced by enrollment history must remain; mark it unavailable rather than deleting it. |
| `payment.enrollment_id` → `user_subscription.enrollment_id` | CASCADE | Payment is a weak, identifying-dependent entity and cannot exist without its enrollment. Enrollment deletion is reserved for explicit cleanup; normal cancellation preserves the enrollment and payments. |

All foreign keys use `ON UPDATE RESTRICT`: changing a referenced identity value is rejected because generated identifiers are stable keys. Delete cascades apply only to dependent rows; restrictive references protect historical records. For user deletion, the application transaction deletes credentials, playlists, likes, follows, and history. If any enrollment exists, it cancels active or pending enrollments, anonymizes the user's name and email, disables the account, and removes credentials; it does not delete the enrollment/payment history.

The `genre_id` side of `song_genre` and the `artist_id` side of `song_artist` and `album_artist` use RESTRICT, not CASCADE, because of the completeness rule that every song has at least one artist and one genre and every album has at least one artist. With CASCADE, deleting a genre or artist would silently remove those links and could only be caught later by the deferred commit-time checks. With RESTRICT, the database rejects the delete immediately, and the deferred checks remain as a second safeguard for inserts and updates. The `song_id` and `album_id` sides use CASCADE because deleting the song or album itself removes the thing the link describes.

Summary of the 21 foreign keys: 13 use CASCADE, 6 use RESTRICT and 2 use SET NULL (`song.album_id` and `genre.parent_genre_id`).

### 2.2 Additional integrity constraints

Foreign keys and row-level checks cannot express every project rule. The PostgreSQL implementation should add:

- Deferred constraint triggers for exactly one credential per registered account (none for anonymized accounts), at least one artist credit per song, at least one genre per published song, and at least one artist per album. The checks run at transaction commit so a multi-row insert/update can complete atomically.
- A trigger that rejects `listening_history.seconds_played` greater than the referenced song's duration; the row-level check handles the lower bound.
- A payment-insert check that the attempt amount equals the selected plan price at purchase time. This is evaluated when the attempt is recorded; later plan price changes do not rewrite historical payment amounts.
- A genre-cycle trigger, in addition to the self-reference and self-parent check, to reject any ancestor loop.
- An exclusion constraint on a user's active enrollment date ranges to reject overlapping active periods.
- A transaction-level trigger/check that an enrollment cannot become `ACTIVE` without a successful payment. Recording the payment and activating the enrollment occur in the same transaction.
- Row-level security for listener playlist ownership and other private user data, as required by BR-14 and the SRS access rules.

The `user_subscription` date check allows a `PENDING` enrollment to have no dates, and allows a `CANCELLED` enrollment to have no dates only when it was cancelled before it was ever activated (the SRS cancels pending enrollments on account deletion and when a subscriber cancels). `ACTIVE` and `EXPIRED` enrollments always require both dates, and whenever dates exist `end_date > start_date`. Active premium access is derived using `status = 'ACTIVE' AND start_date <= current_date AND current_date < end_date`, with dates evaluated in Asia/Karachi time and an exclusive end date. The active-enrollment exclusion constraint uses half-open ranges `[start_date, end_date)`, allowing one enrollment to begin on the day another ends.

## 3. Functional dependencies

The dependencies below follow the keys and uniqueness rules in the schema. An arrow lists a determinant on the left and all attributes it determines on the right. A key determines all remaining attributes in its relation. No additional dependencies are assumed for display names or labels.

| Relation | Non-trivial functional dependencies |
|---|---|
| `app_user` | `user_id → name, email, account_role, account_status, created_at`; `lower(email) → user_id, name, email, account_role, account_status, created_at` (alternate key enforced by the case-insensitive unique index). |
| `user_credential` | `user_id → password_hash, password_changed_at`. |
| `artist` | `artist_id → name, biography`. Artist name is not unique. |
| `album` | `album_id → title, release_date`. Album title is not unique. |
| `song` | `song_id → title, duration_seconds, album_id`. Song title is not unique. |
| `genre` | `genre_id → name, parent_genre_id`; `name → genre_id, parent_genre_id`. |
| `song_genre` | `(song_id, genre_id)` is the key; there are no non-key attributes and therefore no non-trivial non-key dependency. |
| `song_artist` | `(song_id, artist_id) → credit_role`. |
| `album_artist` | `(album_id, artist_id)` is the key; there are no non-key attributes and therefore no non-trivial non-key dependency. |
| `playlist` | `playlist_id → owner_user_id, name, created_at`. Playlist names need not be unique. |
| `playlist_song` | `(playlist_id, song_id) → position, added_at`; `(playlist_id, position) → song_id, added_at` (the second candidate key follows from position uniqueness within a playlist). |
| `liked_song` | `(user_id, song_id) → liked_at`. |
| `followed_artist` | `(user_id, artist_id) → followed_at`. |
| `listening_history` | `event_id → user_id, song_id, started_at, seconds_played`. Repeat events are distinct rows. |
| `subscription` | `plan_id → plan_name, price_pkr, length_days, is_available`; `plan_name → plan_id, price_pkr, length_days, is_available`. |
| `user_subscription` | `enrollment_id → user_id, plan_id, status, start_date, end_date`. When an enrollment is activated, `end_date` is set to `start_date` plus the plan's `length_days`. The stored `end_date` is then the period that was purchased, so it is not declared as a dependency on the plan's current length; see Section 5. |
| `payment` | `(enrollment_id, payment_no) → amount_pkr, paid_at, status`. |

For the bridge relations, the composite primary key prevents duplicate pairs. `playlist_song` has the additional candidate key `(playlist_id, position)` because of the within-playlist position constraint. `payment` is identified by the enrollment plus its partial key `payment_no`, as specified in Phase 3.

## 4. Normalization proofs

The two starting relations below are illustrative 1NF forms: each row has atomic values and one row per stated key, but attributes from several entities are stored together. Decomposition removes partial and transitive dependencies and yields relations in BCNF. This uses the current SRS/ERD dependencies; it does not invent uniqueness for names that are allowed to repeat.

### 4.1 Song credits: 1NF to BCNF

Suppose an initial catalogue-credit table repeats song, album, and artist descriptions on every artist-credit row. For this example, the flattened input contains album-backed song credits; a single has no album fields and is represented directly by `Song` in the final schema. `artist_biography` may be NULL; a NULL is a missing value, not a repeating group, so the relation is still in 1NF.

```text
Song_Credit_1NF(
  song_id, artist_id, title, duration_seconds,
  album_id, album_title, album_release_date,
  artist_name, artist_biography, credit_role
)
PK: (song_id, artist_id)
```

There is one artist-credit tuple per row, and every field is atomic, so this relation is in 1NF. Its relevant FDs are:

```text
song_id                 → title, duration_seconds, album_id
album_id                → album_title, album_release_date
artist_id               → artist_name, artist_biography
(song_id, artist_id)    → credit_role
```

`title`, `duration_seconds`, and `album_id` depend on only part of the composite key (`song_id`); `artist_name` and `artist_biography` depend only on `artist_id`. These partial dependencies violate 2NF. `album_title` and `album_release_date` also depend transitively on the key through `song_id → album_id → album_title, album_release_date`, so the combined relation violates 3NF.

**Step 1: remove partial dependencies to reach 2NF.** Split the song, artist, and credit attributes from the combined relation:

```text
Song_2NF(song_id, title, duration_seconds, album_id, album_title, album_release_date)
  PK: song_id

Artist(artist_id, artist_name, artist_biography)
  PK: artist_id

Song_Artist(song_id, artist_id, credit_role)
  PK: (song_id, artist_id)
```

Each relation is now free of partial dependencies. In the final schema, the input attributes `artist_name` and `artist_biography` are named `Artist.name` and `Artist.biography`. `Song_2NF` still has the transitive dependency `song_id → album_id → album_title, album_release_date`, so it is not yet in 3NF.

**Step 2: remove the transitive dependency to reach 3NF.** Split the album description into its own relation:

```text
Song(song_id, title, duration_seconds, album_id)
  PK: song_id

Album(album_id, title, release_date)
  PK: album_id

Artist(artist_id, name, biography)
  PK: artist_id

Song_Artist(song_id, artist_id, credit_role)
  PK: (song_id, artist_id)
```

The decomposition is lossless under the stated FDs: each descriptive group joins back through its key, while `Song_Artist` preserves the association and its credit role. The album title and release date are stored once in `Album`; the nullable album reference in `Song` handles singles.

**Step 3: check BCNF.** Every non-trivial determinant in these final relations is a candidate key: each entity ID determines that entity's attributes, and `(song_id, artist_id)` determines `credit_role`. These relations are in BCNF.

### 4.2 Playlist entries: 1NF to BCNF

Suppose an export stores playlist and song descriptions on each playlist-entry row:

```text
Playlist_Track_1NF(
  playlist_id, song_id, owner_user_id, playlist_name, created_at,
  song_title, duration_seconds, position, added_at
)
PK: (playlist_id, song_id)
Alternate key: (playlist_id, position)
```

There is one atomic row per playlist entry, so the relation is in 1NF. The FDs are:

```text
playlist_id             → owner_user_id, playlist_name, created_at
song_id                 → song_title, duration_seconds
(playlist_id, song_id)  → position, added_at
(playlist_id, position) → song_id, added_at
```

Playlist attributes depend only on `playlist_id`; song attributes depend only on `song_id`. Both are proper subsets of the primary key, so the 1NF relation violates 2NF. Repeating either description across entries also creates update anomalies.

Decompose into:

```text
Playlist(playlist_id, owner_user_id, name, created_at)
  PK: playlist_id

Song(song_id, title, duration_seconds)
  PK: song_id

Playlist_Song(playlist_id, song_id, position, added_at)
  PK: (playlist_id, song_id)
  UNIQUE: (playlist_id, position)
```

The final `Song` relation also carries `album_id` (Section 4.1); this export does not include it, so it is not shown here. This decomposition removes the partial dependencies to reach 2NF. There are no transitive dependencies in the projected relations, so it is also in 3NF. The `playlist_id` and `song_id` projections join to the associative row through their keys, so the entry facts and both descriptions are recovered without spurious rows. The `Playlist_Song` determinant keys are `(playlist_id, song_id)` and `(playlist_id, position)`; both are candidate keys, and each determines the remaining attributes. `Playlist` and `Song` each have only their key determinants. Because every non-trivial determinant is a candidate key, the result is in BCNF. Empty playlists are retained in `Playlist` even though they have no `Playlist_Song` row.

### 4.3 BCNF check of the complete schema

For every entity relation, the primary key (and any declared alternate key) determines all other attributes. In `app_user`, the unique expression index makes `lower(email)` an alternate key under the project's case-insensitive email rule. Each non-trivial FD in `song_artist`, `liked_song`, `followed_artist`, `listening_history`, `user_subscription`, and `payment` has a candidate key as its determinant. `song_genre` and `album_artist` contain only key attributes, so they have no non-trivial non-key dependencies. `playlist_song` has two candidate keys, and both are determinants for its non-key attributes. Therefore every determinant of a declared non-trivial FD in each final relation is a superkey: the schema is in BCNF, and hence also in 3NF. The activation-time calculation of `user_subscription.end_date` is not a declared dependency; it is treated as intentional denormalization in Section 5.

## 5. Intentional denormalization

Two stored values are deliberate, controlled redundancy. No derived count or report total is stored.

### 5.1 `user_subscription.end_date`

When an enrollment is activated, the application sets `end_date` to `start_date` plus the plan's `length_days`. At that moment the value could be calculated from the plan, so it is deliberate denormalization. We keep it as a stored column for these reasons:

- **The exclusion constraint needs it.** The rule that a user cannot hold two overlapping ACTIVE enrollments (BR-11) uses the stored range `[start_date, end_date)`. PostgreSQL enforces that on columns of the table, not on a value calculated through a join.
- **It records the period that was purchased.** If an administrator later edits a plan's `length_days`, existing enrollments must keep the dates they were sold for. After activation, `end_date` is a fact about that enrollment, not a function of the plan's current length, so we do not declare `(plan_id, start_date) → end_date` as an enforced dependency.
- **It keeps the active-premium check simple.** The check is a range test on one table (`status = 'ACTIVE' AND start_date <= current_date AND current_date < end_date`) with no join to `subscription`, and expiry handling uses the same column.

If a reader treats the activation rule as a functional dependency, then `user_subscription` is the only relation that departs from BCNF, and the departure is the one described here.

**Controls:** both dates are NULL while the enrollment is PENDING (and for an enrollment cancelled before activation); otherwise the CHECK requires `end_date > start_date` (BR-10); and the activation transaction, which also verifies the successful payment (BR-12), computes `end_date` in one place.

### 5.2 `payment.amount_pkr`

`payment.amount_pkr` records the amount of a specific payment attempt and is checked against the selected plan price at purchase time. Because `enrollment_id → plan_id → price_pkr`, it looks like a copy of the plan price, but it is a transaction fact, not a copy of the plan's current price: retaining it allows the historical amount, including the amount of a FAILED attempt, to remain correct if a plan's price later changes. This is redundancy across tables, not a violation inside `payment`, which stays in BCNF. The control is `CHECK (amount_pkr > 0)` (BR-09) plus the payment-insert check in Section 2.2.

### 5.3 Values deliberately not stored

Active-premium status, counted-play flags and counts, follower totals, recursive genre play totals, and listening-time totals are calculated from their source rows rather than cached. This avoids stale aggregates and preserves the SRS's requirement that reports reflect retained history.

## 6. Assumptions and implementation notes

- `User` is physically named `app_user`; this avoids a quoted identifier while keeping the ERD entity and its `user_id` unchanged.
- The SRS defines `account_status` as `VARCHAR(15)` and requires anonymized accounts to be disabled, but it does not enumerate the complete status vocabulary. The schema therefore leaves the domain as `VARCHAR(15) NOT NULL`; finalize its allowed values before adding a `CHECK` constraint in Phase 6.
- The case-insensitive email key is implemented by a unique index on `lower(email)`, matching BR-01.
- The `(playlist_id, position)` uniqueness constraint on `playlist_song` is declared `DEFERRABLE INITIALLY DEFERRED`, so a listener can reorder songs (for example, swap two positions) inside one transaction without a temporary clash. Uniqueness is still checked at commit, which keeps BR-05.
- `Song`, `Album`, and `Artist` names are not unique. `Genre.name` and `Subscription.plan_name` are unique, matching the ERD.
- Plans referenced by enrollments, songs referenced by listening history, and genres and artists still referenced by song or album credits are retained with `RESTRICT`; unavailable plans and catalog retention are handled as state/cleanup policy rather than accidental cascading deletion.
- Relationship participation minima and rules spanning rows are deferred checks or triggers; primary/foreign keys alone cannot enforce them.
- The SRS says every published song has at least one artist and one genre, but its data dictionary has no published flag for `Song`. We therefore treat every row in `song` as published, and the artist and genre checks apply to all songs.
- The SRS allows start and end dates to be empty only while an enrollment is PENDING, and it also cancels pending enrollments (on account deletion and on subscriber cancellation). A pending enrollment that is cancelled never receives dates, so the `user_subscription` check lets a `CANCELLED` enrollment have no dates when it was never activated.

## 7. Requirement coverage

| Phase 5 requirement | Location in this document |
|---|---|
| ERD-to-relational mapping, with each mapping step | Section 1 |
| Complete schema with primary and foreign keys | Section 2 |
| Referential actions and rationale | Sections 2 and 2.1 |
| Functional dependencies for every relation | Section 3 |
| At least two 1NF starting relations and normalization to 3NF/BCNF | Sections 4.1 and 4.2 |
| BCNF argument for the final schema | Section 4.3 |
| Intentional denormalization and justification | Section 5 |
