# Code Clicker

A cloud-backed, coding-based clicker game where you click to earn bits, purchase managers/upgrades to get more, and work towards earning 1 TB of storage. Built on Python, HTML, CSS, and JavaScript, hosted on Oracle Cloud Infrastructure; made by Jimmy Savaryn.

**[Play Here!](https://game.savaryn.me/)**

## About
I made this game in a month to learn the basics of HTML, CSS, and JavaScript. Then, I updated it a year later to add cloud-based progress-saving and a global leaderboard on Oracle Cloud Infrastructure (OCI). It's heavily inspired by Cookie Clicker, but has plenty of unique content to enjoy, including custom art made by my very talented friends.

The project was entirely self-paced and self-taught; no college courses or lectures, only W3Schools, freeCodeCamp, and Google Antigravity. UMass Amherst doesn't cover web development until later, so I decided to get a head start in learning, and this project was the most practical (and fun!) way to do so. I was able to take everything from online lessons—and later backend/database architecture—and apply it directly into the game, which was very satisfying.

## Major Features
- **7 Managers and 9 Upgrades —** Tiered skill-tree progression with lots of unlockable content
- **Cross-Device Cloud Saves & Conflict Resolution —** Play across devices with automatic cloud sync, offline `localStorage` fallback, and manual CSV export/import
- **Global Leaderboard —** View the top five players ranked by lifetime bits earned
- **Responsive Design —** Built to look good on any type of laptop screen
- **About two hours of gameplay —** Long enough to be completed in one stretch or a few shorter sessions
- **Intro and Outro Cutscenes —** To mark the beginning and end of the game in a fun way

## Technical Aspects

### Backend, Database & Data Engineering (Python, FastAPI, Oracle Autonomous DB, OCI)
- **6-Endpoint FastAPI REST API on OCI:** Built a Python/FastAPI service (`/register`, `/login`, `/logout`, `/leaderboard`, `GET /save`, `PUT /save`) running on an OCI Linux VM behind a **Caddy** reverse proxy (`api.savaryn.me`), plus a `/health` endpoint (`SELECT 1 FROM dual`) queried regularly to prevent hibernation.
- **Oracle Autonomous DB & Schema Validation:** Designed `players` and `game_saves` tables in Oracle Autonomous Database with JSON validation on game-state `CLOB`s, managed connections through `oracledb` connection pool, and enforced request/data contracts with **Pydantic** (`Credentials`, `SaveIn`).
- **Atomic Multi-Device Sync & Concurrency Control:** Handled race conditions and multi-device conflicts using optimistic locking via a `revision` counter. `PUT /save` atomically checks and increments the revision in SQL or relies on the unique key constraint for first-time `INSERT`s, rolling back and returning `409 Conflict` with the latest save if another device updated first.
- **SQL Leaderboard Querying:** Powered `GET /leaderboard` with a SQL `JOIN` across `players` and `game_saves`, extracting lifetime points directly from the JSON save blobs using Oracle's `JSON_VALUE` function (`FETCH FIRST 5 ROWS ONLY`).
- **Authentication & Abuse Prevention:** Protected player accounts with **Argon2** password hashing, **JWT** session tokens stored in `HttpOnly` / `Secure` / `SameSite=Strict` cookies, origin-restricted CORS, and **SlowAPI** IP rate limiting (10 logins/min, 10 registrations/hr).

### Frontend & Client Sync (JavaScript, CSS3, HTML5)
- **Client-Side Sync Engine (`cloud.js`):** Tracks sync metadata (`playerId`, `baseRevision`, `syncedJson`) in `localStorage`, compares local vs. cloud revisions on page load (auto-uploading, auto-pulling, or prompting the player to pick a save on conflict), runs a 60-second autosave loop, and sends a best-effort `keepalive` flush when the tab is hidden or closed.
- **JavaScript (ES6):** `Manager`, `Upgrade`, and `Sounds` classes handle game logic alongside 30+ state variables tracking prices, affordability coloring, tiered unlock dependencies, and manual CSV save export/import via `FileReader`.
- **CSS3:** Uses Flexbox layouts and viewport units (`vw`/`vh`) instead of fixed pixels so the interface scales cleanly across different laptop resolutions.
- **HTML5:** Uses CSS hover tooltips for manager/upgrade descriptions and `div`-structured game panels (heavily inspired by Cookie Clicker's layout!).

## Technologies Used
- **Backend & Cloud:** Python, FastAPI, Uvicorn, Pydantic, Oracle Cloud Infrastructure (Linux VM), Caddy
- **Database & SQL:** Oracle Autonomous Database, `oracledb` (connection pooling), SQL (`JSON_VALUE`, atomic revision checks)
- **Security:** Argon2 (`argon2-cffi`), JWT (`PyJWT`), SlowAPI
- **Frontend & Browser APIs:** HTML5, CSS3, Vanilla JavaScript (ES6), `localStorage` API, `FileReader` API, `fetch` (`keepalive`)

## Lessons Learned
- **Learn before building.** While it was fun to take what I learned from each online lesson straight into my game, trying to learn and implement at the same time was frustrating. Experimenting with new ideas first gave me a much better foundation before bringing them into the project.
- **Game balancing is difficult.** When playing other clicker games, I hardly noticed how fine-tuned their economies are. When I beat an earlier version of the game in 5 minutes, I quickly realized how much trial and error goes into progression balancing.
- **Cloud sync is mostly edge cases.** Moving from local-only `localStorage` to an Oracle Cloud backend meant thinking like a data engineer—validating payloads before they loaded, handling offline/guest edge cases, and using atomic SQL revision checks so two open tabs don't overwrite one other.

## Thanks
- **Tyler** - For his sleek bit logo
- **Sam** - For her incredible manager art
- **Mori** - For his web dev mentorship
- **W3Schools and freeCodeCamp** - For their incredibly useful online courses
