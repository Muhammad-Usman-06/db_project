



# Spotify Database Management System (DBMS)

## Project Information

| Field | Details |
|---|---|
| Project Name | Spotify Database Management System |
| Course Name | Database Management Systems |
| Group Number | G-12 |
Member1 Name: | Muhammad Hamid Butt (BCSF25M008) |
Member2 Name: | Muhammad Usman Asif (BCSF25M006)
| Database | PostgreSQL |
| Prepared By | [Muhammad Hamid Butt] |
| Submitted To | [Brother Mudassar] |
| Submission Date | [Nov 30, 2026] |

---

## Entity Relationship Diagram (ERD)

### Diagram Title
**Spotify Database – Entity Relationship Diagram**

### Description
This ERD represents the database structure of the Spotify Database Management System. It illustrates the entities, their attributes, primary keys, foreign keys, and relationships with appropriate cardinalities.

### Mermaid ERD

```mermaid

erDiagram

    User {
        BIGINT user_id PK "Identity"
        VARCHAR(100) name
        VARCHAR(255) email UK "Unique ignoring case"
        VARCHAR(10) account_role "listener or administrator"
        VARCHAR(15) account_status
        TIMESTAMPTZ created_at
    }

    User_Credential {
        BIGINT user_id PK, FK
        TEXT password_hash
        TIMESTAMPTZ password_changed_at
    }

    Artist {
        BIGINT artist_id PK
        VARCHAR(150) name
        TEXT biography "Nullable"
    }

    Album {
        BIGINT album_id PK
        VARCHAR(200) title
        DATE release_date "Nullable"
    }

    Song {
        BIGINT song_id PK
        VARCHAR(200) title
        INTEGER duration_seconds
        BIGINT album_id FK "Nullable"
    }

    Genre {
        BIGINT genre_id PK
        VARCHAR(80) name UK
        BIGINT parent_genre_id FK "Nullable"
    }

    Song_Genre {
        BIGINT song_id PK, FK
        BIGINT genre_id PK, FK
    }

    Song_Artist {
        BIGINT song_id PK, FK
        BIGINT artist_id PK, FK
        VARCHAR(20) credit_role
    }

    Album_Artist {
        BIGINT album_id PK, FK
        BIGINT artist_id PK, FK
    }

    Playlist {
        BIGINT playlist_id PK
        BIGINT owner_user_id FK
        VARCHAR(100) name
        TIMESTAMPTZ created_at
    }

    Playlist_Song {
        BIGINT playlist_id PK, FK
        BIGINT song_id PK, FK
        INTEGER position "Unique within playlist"
        TIMESTAMPTZ added_at
    }

    Liked_Song {
        BIGINT user_id PK, FK
        BIGINT song_id PK, FK
        TIMESTAMPTZ liked_at
    }

    Followed_Artist {
        BIGINT user_id PK, FK
        BIGINT artist_id PK, FK
        TIMESTAMPTZ followed_at
    }

    Listening_History {
        BIGINT event_id PK
        BIGINT user_id FK
        BIGINT song_id FK
        TIMESTAMPTZ started_at
        INTEGER seconds_played
    }

    Subscription {
        BIGINT plan_id PK
        VARCHAR(60) plan_name UK
        NUMERIC(10,2) price_pkr
        INTEGER length_days
        BOOLEAN is_available
    }

    User_Subscription {
        BIGINT enrollment_id PK
        BIGINT user_id FK
        BIGINT plan_id FK
        VARCHAR(10) status "PENDING ACTIVE CANCELLED EXPIRED"
        DATE start_date "Nullable while PENDING"
        DATE end_date "Nullable while PENDING"
    }

    Payment {
        BIGINT enrollment_id PK, FK
        INTEGER payment_no PK "Partial key"
        NUMERIC(10,2) amount_pkr
        TIMESTAMPTZ paid_at
        VARCHAR(7) status "SUCCESS or FAILED"
    }

    %% USER AND CREDENTIAL
    User ||--o| User_Credential : has

    %% ARTISTS AND SONGS
    Artist ||--o{ Song_Artist : credited_on
    Song ||--|{ Song_Artist : has_artist_credit

    %% ARTISTS AND ALBUMS
    Artist ||--o{ Album_Artist : credited_on
    Album ||--|{ Album_Artist : has_album_credit

    %% ALBUM AND SONG
    Album o|--o{ Song : contains

    %% GENRE AND SONG
    Genre ||--o{ Song_Genre : classifies
    Song ||--|{ Song_Genre : has_genre

    %% GENRE HIERARCHY
    Genre o|--o{ Genre : parent_of

    %% USER AND PLAYLIST
    User ||--o{ Playlist : owns

    %% PLAYLIST AND SONG
    Playlist ||--o{ Playlist_Song : contains
    Song ||--o{ Playlist_Song : appears_in

    %% LIKED SONGS
    User ||--o{ Liked_Song : likes
    Song ||--o{ Liked_Song : receives_likes

    %% FOLLOWED ARTISTS
    User ||--o{ Followed_Artist : follows
    Artist ||--o{ Followed_Artist : followed_by

    %% LISTENING HISTORY
    User ||--o{ Listening_History : generates
    Song ||--o{ Listening_History : listened_in

    %% SUBSCRIPTIONS
    User ||--o{ User_Subscription : purchases
    Subscription ||--o{ User_Subscription : selected_for

    %% PAYMENT - IDENTIFYING RELATIONSHIP
    User_Subscription ||--o{ Payment : identifies

```

---

## Notation

| Symbol | Meaning |
|---|---|
| PK | Primary Key |
| FK | Foreign Key |
| UK | Unique Key |
| 1:1 | One-to-One |
| 1:N | One-to-Many |
| M:N | Many-to-Many |

