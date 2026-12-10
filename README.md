# Skill Radar

A Next.js app that matches skills against job postings. Jobs are embedded with Voyage AI and stored in Postgres (pgvector) for semantic search; Claude powers the chat and extracts skills from uploaded resumes.

## Prerequisites

- [Bun](https://bun.sh) (version pinned in `mise.toml`; run `mise install` if you use mise)
- [Docker](https://www.docker.com/) for the local Postgres database
- A Claude API key from the [Claude Console](https://console.anthropic.com/settings/keys)
- A [Voyage AI](https://dashboard.voyageai.com) API key

## Setup

```bash
# 1. Install dependencies
bun install

# 2. Create your env file, then fill in ANTHROPIC_API_KEY and VOYAGE_API_KEY
cp .env.example .env.local

# 3. Start Postgres (pgvector) on localhost:5433
docker compose up -d

# 4. Load some jobs
bun run seed

# 5. Start the dev server
bun run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Environment variables

| Variable            | Used for                                             |
| ------------------- | ---------------------------------------------------- |
| `DATABASE_URL`      | Postgres connection; the default matches `docker-compose.yml` |
| `ANTHROPIC_API_KEY` | Chat and resume skill extraction (Claude)            |
| `VOYAGE_API_KEY`    | Embeddings for job ingest and semantic search        |

## Database

`docker compose up -d` starts a `pgvector/pgvector:pg17` container named `skill-radar-db`, published on host port **5433** so it doesn't clash with another Postgres on 5432.

The schema in `migrations/` is applied automatically the first time the container starts with an empty data volume. To wipe the database and start over:

```bash
docker compose down -v
docker compose up -d
```

## Scripts

| Command                 | What it does                                          |
| ----------------------- | ----------------------------------------------------- |
| `bun run dev`           | Start the dev server                                  |
| `bun run build`         | Production build                                      |
| `bun run start`         | Serve the production build                            |
| `bun run lint`          | Run ESLint                                            |
| `bun run seed`          | Insert the built-in sample jobs                       |
| `bun run seed:remoteok` | Import up to 100 live postings from RemoteOK (slow: it batches to stay under the embedding rate limit) |
