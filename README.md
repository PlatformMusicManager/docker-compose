# Music Platform: Docker Compose

Runs the whole **PlatformMusicManager** stack locally with one command: Rust microservices, an Angular frontend, PostgreSQL, Redis, MinIO and an nginx gateway.

## Architecture

```
browser ──► nginx :80 ──┬─► /                 frontend (Angular)
                        ├─► /api/auth/        auth        ──► PostgreSQL, Redis
                        ├─► /api/soundcloud/  soundcloud  ──► PostgreSQL, Redis, MinIO
                        └─► /api/library/     library     ──► PostgreSQL, Redis, MinIO
```

| Service | Tech | Role |
|---|---|---|
| `nginx` | nginx | single entry point on port 80; routes `/api/*` to the services, CORS for the API |
| `frontend` | Angular | web client |
| `auth` | Rust, axum, argon2, JWT, lettre | sign-up with email verification, login, access/refresh tokens, sessions |
| `soundcloud` | Rust, axum, AWS S3 SDK | SoundCloud search, tracks, playlists and audio streaming, with audio cached in S3-compatible storage |
| `library` | Rust, axum | user profile and playlists: create, delete, add, remove and reorder tracks |
| `db` | PostgreSQL (custom image) | main database (`musicdb`), schema in [database-container](https://github.com/PlatformMusicManager/database-container) |
| `redis` | Redis | sessions, user cache, verification codes |
| `minio` | MinIO | S3-compatible object storage for audio |

The services share Rust libraries for the database (sqlx), cache (redis), email (lettre) and domain types: [database-lib](https://github.com/PlatformMusicManager/database-lib), [cache-lib](https://github.com/PlatformMusicManager/cache-lib), [email-lib](https://github.com/PlatformMusicManager/email-lib), [domain-lib](https://github.com/PlatformMusicManager/domain-lib).

## Running

The backend and frontend are git submodules, so clone recursively:

```bash
git clone --recurse-submodules https://github.com/PlatformMusicManager/docker-compose.git
cd docker-compose
cp .env.example .env    # fill in the secrets
docker compose up --build
```

Then open http://localhost. Healthchecks make the services wait for PostgreSQL, Redis and MinIO before they start. The MinIO console is at http://localhost:9001.

## Configuration

Each service is configured through environment variables in `docker-compose.yml`: database and Redis URLs, token lifetimes (`ACCESS_TOKEN_TTL`, `REFRESH_TOKEN_TTL`), verification limits, and S3 settings. Secrets come from a `.env` file next to `docker-compose.yml` (see `.env.example`): `JWT_SECRET`, `EMAIL_USER` and `EMAIL_PASSWORD` (SMTP account for verification emails), and `SOUNDCLOUD_ID` (SoundCloud client id). `.env` is git-ignored.
