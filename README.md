# Sparkify Data Modeling with PostgreSQL

## Project Summary

Sparkify is a music streaming startup that collects data on user activity and songs through their app. Their analytics team wants to understand what songs users are listening to, but the raw data currently lives in JSON log files with no easy way to query it.

This project builds a PostgreSQL database with a **star schema** optimized for song play analysis, along with a Python ETL pipeline that extracts data from JSON files, transforms it, and loads it into the database tables.

---

## How to Run the Python Scripts

Run the scripts in this order from the project root directory:

```bash
# 1. Create (or reset) all database tables
python create_tables.py

# 2. Run the ETL pipeline to load all data
python etl.py
```

To verify the data was loaded correctly, open and run `test.ipynb` in Jupyter. Restart the notebook kernel afterward to close the database connection before running the scripts again.

---

## Repository Files

| File | Description |
|---|---|
| `sql_queries.py` | All SQL statements: DROP, CREATE, INSERT, and the song lookup SELECT |
| `create_tables.py` | Drops and recreates all tables in sparkifydb; run before each ETL run |
| `etl.py` | Full ETL pipeline — reads all song and log JSON files and loads the five tables |
| `etl.ipynb` | Development notebook for building and testing ETL logic one file at a time |
| `test.ipynb` | Queries each table to confirm data was loaded; includes sanity tests |
| `README.md` | This file |

---

## Database Schema Design

The database uses a **star schema** with one fact table and four dimension tables.

### Fact Table

**songplays** — one record per song play event (page = `NextSong`)
- `songplay_id` SERIAL PRIMARY KEY
- `start_time` TIMESTAMP NOT NULL
- `user_id` INT NOT NULL
- `level` VARCHAR
- `song_id` VARCHAR
- `artist_id` VARCHAR
- `session_id` INT
- `location` VARCHAR
- `user_agent` VARCHAR

### Dimension Tables

**users** — registered app users
- `user_id` INT PRIMARY KEY
- `first_name`, `last_name` VARCHAR NOT NULL
- `gender`, `level` VARCHAR
- *ON CONFLICT: updates `level` to reflect free/paid upgrades*

**songs** — song metadata
- `song_id` VARCHAR PRIMARY KEY
- `title` VARCHAR NOT NULL
- `artist_id` VARCHAR NOT NULL
- `year` INT, `duration` FLOAT

**artists** — artist metadata
- `artist_id` VARCHAR PRIMARY KEY
- `name` VARCHAR NOT NULL
- `location` VARCHAR, `latitude` FLOAT, `longitude` FLOAT

**time** — timestamps broken into time components
- `start_time` TIMESTAMP PRIMARY KEY
- `hour`, `day`, `week`, `month`, `year`, `weekday` INT

### Why Star Schema?

A star schema was chosen because Sparkify's analytics use case is read-heavy with predictable query patterns (e.g., "which songs are most played by paid users in a given month"). Star schemas reduce JOIN complexity compared to normalized models, making aggregation queries faster and more intuitive for analysts.

---

## ETL Pipeline

1. **Song data** (`data/song_data`) — each JSON file contains one song record. The pipeline extracts song and artist fields and inserts into `songs` and `artists`.

2. **Log data** (`data/log_data`) — each JSON file contains event rows. The pipeline:
   - Filters for `NextSong` page events only
   - Converts the `ts` millisecond timestamp to datetime and populates the `time` table
   - Extracts user fields and upserts into `users` (updates `level` on conflict)
   - Looks up `song_id` and `artist_id` by joining `songs` and `artists` on title, artist name, and duration, then inserts into `songplays`

> **Note:** Because this project uses a subset of the full dataset, only 1 row in `songplays` will have non-null values for both `song_id` and `artist_id`. All other rows will have `NULL` for those two columns — this is expected behavior.

---

## Example Queries

**Most active users by number of song plays:**
```sql
SELECT user_id, COUNT(*) AS play_count
FROM songplays
GROUP BY user_id
ORDER BY play_count DESC
LIMIT 10;
```

**Song plays by subscription level:**
```sql
SELECT level, COUNT(*) AS plays
FROM songplays
GROUP BY level;
```

**Peak listening hours:**
```sql
SELECT t.hour, COUNT(*) AS plays
FROM songplays sp
JOIN time t ON sp.start_time = t.start_time
GROUP BY t.hour
ORDER BY plays DESC;
```