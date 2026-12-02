# ms-ranking

Internal gRPC microservice that serves, for each user, a personalized ranked list of events and a ranked feed of posts on the Volontariapp platform.

## Overview

- ms-ranking serves lists that are **precomputed**. A read never calls another service: it pages through scores already stored in its own PostgreSQL database.
- Scores are computed asynchronously by **worker-ranking** (in [workers-runners](https://github.com/Volontariapp/workers-runners)). ms-ranking only writes compute requests and jobs to its transactional outbox.
- worker-ranking always computes a **structural score** (for events: proximity, friends taking part, affinity with event types, imminence and popularity, after eligibility rules). It can add an optional **semantic score** from Jev, TypeSafe AI's model, called over HTTP (`POST /v1/systemone`). Jev is enabled with `RANKING_JEV_ENABLED` and `TYPESAFE_API_KEY` in worker-ranking, behind a circuit breaker; when it is disabled, missing, open or failing, the worker falls back to structural-only scoring (`NoopRankingScorer`) and the list is still produced. Each list records its `source` (`FULL` or `STRUCTURAL_ONLY`).
- **Cold start**: when a user has no list yet, the read writes an on-demand compute job and answers with `FALLBACK_ACTIVATED` (`RANKING_NOT_READY`), which the api-gateway returns as HTTP 206. Once the job succeeds, a `ranking.ready` notification reaches the client through ws-service and the client reads again.
- **Stale lists** (older than `RANKING_STALE_AFTER_HOURS` for events, `RANKING_FEED_STALE_AFTER_HOURS` for posts, or computed with an older formula version) are still served, flagged `stale`, while a refresh job is requested in the background.
- The user's last position is stored encrypted with `RANKING_LOCATION_KEY` and is never logged.

## Flow

```mermaid
sequenceDiagram
    participant App as nativapp
    participant GW as api-gateway
    participant R as ms-ranking
    participant O as outbox-runners
    participant W as worker-ranking
    participant J as Jev (optional)
    App->>GW: GET ranked events / feed
    GW->>R: GetRankingEvents / GetRankingFeed
    alt no list yet
        R->>R: write request and compute job (jobs_outbox)
        R-->>GW: FALLBACK_ACTIVATED
        GW-->>App: 206
        O->>W: BullMQ job
        W->>J: semantic scores (if enabled)
        W->>W: structural score, ranks, write to ms_ranking
        W-->>App: ranking.ready (via job audit and ws-service)
    else list exists
        R-->>GW: page (stale flag, cursor)
    end
```

## gRPC API

Contracts are in [proto-registry](https://github.com/Volontariapp/proto-registry) (`volontariapp/ranking`).

| Service | Method | Purpose |
| :--- | :--- | :--- |
| `RankingQueryService` | `GetRankingEvents` | Page of the user's ranked events (cursor based); recently passed events are filtered out |
| `RankingQueryService` | `GetRankingFeed` | Page of the user's ranked post feed |
| `RankingQueryService` | `GetActiveUserLocations` | Admin only: distinct 1 km cells of recent user positions, without identifiers |
| `RankingCommandService` | `RequestRankingRefresh` | Manual refresh of the event list or the feed, rate limited (`refreshThrottled`) |
| `RankingCommandService` | `UpdateUserLocation` | Stores the position; a move beyond `RANKING_LOCATION_REFRESH_KM` triggers a recompute |
| `RankingCommandService` | `RecordEventFeedback` | Records events the user passed, excluded for `RANKING_PASS_COOLDOWN_DAYS` |

## Asynchronous messages

`RankingJobService` (`src/modules/ranking/services/ranking-job.service.ts`) writes, in one transaction, the open request and, when needed, a job to `jobs_outbox`:

| Job type | Queue |
| :--- | :--- |
| `ranking.compute_user_ranking` | `ranking-queue` (background, delayed by `RANKING_DEBOUNCE_SECONDS` to coalesce requests) |
| `ranking.compute_user_feed` | `ranking-feed-queue` (background, same delay) |
| either, for `ON_DEMAND` or `MANUAL` requests | `fallback-ranking-queue`, without delay |

A request without a result is reissued on the next read after `RANKING_REQUEST_TTL_SECONDS`.

## Getting started

### Prerequisites

- Node.js >= 24.14.0
- Yarn 4 (`corepack enable`)
- PostgreSQL: service `postgres-ranking` of `ci-tools/docker-compose.yml` (port 5438)
- The internal public key at `certs/internal.pub` (distributed by `yarn meta certs` from the [meta](https://github.com/Volontariapp/meta) workspace)

### Install and run

```bash
yarn install
docker compose -f ci-tools/docker-compose.yml up -d postgres-ranking --wait
yarn build && yarn migration:run:local
yarn start:local
```

With the default config, gRPC listens on `0.0.0.0:5007` (`MS_RANKING_URL`) and HTTP on port 3007.

```bash
curl http://localhost:3007/health
```

### Other commands

```bash
yarn test       # unit tests
yarn test:cov
yarn lint
```

`start:*`, `migration:run:*` and `migration:revert:*` exist for `local`, `dev`, `test` and `prod`.

## Configuration

Loaded from `config/<env>.config.json` over `config/default.config.json`, overridden by the environment variables of `config/custom-env-vars.json`, and validated by `CustomConfig` (`src/config/base-config.ts`, `src/config/ranking-config.ts`).

| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `PORT` | HTTP port | 3007 |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`, `DB_MAX_POOL_SIZE`, `DB_SSL` | PostgreSQL connection | `localhost:5438`, `ms_ranking` |
| `LOGGER_LEVEL`, `LOGGER_FORMAT` | Logger level and format | `info`, `text` |
| `INTERNAL_PUBLIC_KEY_PATH` | Public key used to verify the internal token | `certs/internal.pub` |
| `MS_RANKING_URL` | gRPC bind address of this service | `0.0.0.0:5007` |
| `MS_USER_URL`, `MS_POST_URL`, `MS_EVENT_URL`, `MS_SOCIAL_URL`, `MS_WS_URL` | Service addresses required by the shared config | |
| `RANKING_STALE_AFTER_HOURS` | Age after which the event list is served stale and refreshed | 24 |
| `RANKING_FEED_STALE_AFTER_HOURS` | Same for the post feed | 2 |
| `RANKING_REQUEST_TTL_SECONDS` | Delay after which a request without result is reissued | 120 |
| `RANKING_DEBOUNCE_SECONDS` | Delay of background jobs, to coalesce requests | 30 |
| `RANKING_LOCATION_REFRESH_KM` | Move that triggers a recompute | 10 |
| `RANKING_PASS_COOLDOWN_DAYS` | How long a passed event stays hidden | 30 |
| `RANKING_LOCATION_KEY` | 32-byte key that encrypts positions (sealed secret in production) | none, required |

The Jev variables (`RANKING_JEV_ENABLED`, `TYPESAFE_API_KEY`) belong to worker-ranking, not to this service.

## Database

`src/migrations/domain/1792200000000-CreateRankingTables.ts` creates `ranking_run`, `ranking_request`, `ranking_score`, `ranking_post_score`, `ranking_like_log`, `ranking_event_feedback`, `ranking_event_wish`, `ranking_event_mention`, `ranking_user_location` and `ranking_rate_bucket`. `src/migrations/common/` holds the outbox tables shared by every service. worker-ranking writes the scores to the same database.

## Project structure

```text
src/
├── main.ts
├── app.module.ts
├── config/                    # CustomConfig, RankingConfig, TypeORM data source
├── migrations/{common,domain}/
└── modules/ranking/
    ├── controllers/           # commands and queries
    ├── services/              # read, job, refresh, position, pass, active locations
    ├── dto/ transformers/ interfaces/ constants/
```

Domain entities and repositories live in `@volontariapp/domain-ranking` ([npm-packages](https://github.com/Volontariapp/npm-packages)).

## Documentation

The full design (in French) is in the [docs repository, `matching/`](https://github.com/Volontariapp/docs/tree/main/matching): start with `13-decisions-v1.md`, then `14-plan-d-implementation.md`. Jev and scoring are covered in `05-scoring-et-jev.md` and `16-jev-ou-embeddings.md`, the 206 read path in `06-lecture-et-206.md`.

## Related repositories

- [workers-runners](https://github.com/Volontariapp/workers-runners) (worker-ranking), [outbox-runners](https://github.com/Volontariapp/outbox-runners), [post-processors-runner](https://github.com/Volontariapp/post-processors-runner), [ws-service](https://github.com/Volontariapp/ws-service)
- [api-gateway](https://github.com/Volontariapp/api-gateway), [proto-registry](https://github.com/Volontariapp/proto-registry), [npm-packages](https://github.com/Volontariapp/npm-packages)
- Organization: https://github.com/Volontariapp
