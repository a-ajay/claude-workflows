# Master Coding Prompt
*Local dev with Claude → PR. Deployment is owned by a separate pipeline team. Monorepo with multiple services.*

---

## Phase 0: Pre-Analysis (Before Anything Else)

1. **Scan the repository structure** — understand existing code layout, conventions, and configurations before making any decisions.
2. **Identify the monorepo layout**:
   - Which services exist
   - What lives in `common/` (shared modules)
   - What lives in each service directory
   - Shared deployment artifacts (Dockerfile, Makefile, docker-compose)
3. **Check for pre-existing configurations** — logging config, Makefile, Docker setup, test frameworks, linting rules, `.env` files, `docker-compose.yml`, pre-commit hooks, async worker / queue infrastructure (Celery, RQ, Sidekiq, Kafka consumers, etc.), existing HTTP client wrappers / retry libraries. Reuse what exists; don't duplicate.
4. **Identify the language, stack, and package structure conventions** in use.
5. **Identify external dependencies** — databases, caches, message brokers, downstream services, third-party APIs (including their published rate limits, SLAs, and auth mechanisms).
6. **Identify the pipeline handoff contract** — Dockerfile location, image name pattern, expected env vars, health endpoint paths. If unclear, ask before designing.

---

## Phase 1: Plan Phase

### 1.1 Requirement Analysis (Subagents)
Spin up specialized subagents to review the given requirements from their perspective:
- **Principal Architect** — system design, scalability, component boundaries, shared vs service-specific concerns, sync vs async decomposition
- **Senior Staff Engineer** — implementation feasibility, patterns, edge cases, config management, error handling strategy, batching, external integration resilience
- **QA Staff Engineer** — testability, acceptance criteria, coverage gaps

### 1.2 Working with Claude
Explicit norms for the local AI-augmented loop:
- **Feed Claude the right context** — relevant files, `SERVICE.md`, recent diffs. Don't assume memory from earlier sessions.
- **Re-ground on long sessions** — periodically ask Claude to re-read the repo or key files to avoid stale assumptions.
- **Read every line Claude writes** — never ship code you haven't reviewed. Treat AI output like a junior engineer's draft.
- **Spin up a fresh subagent** when switching contexts rather than overloading one thread.
- **Verify, don't trust** — run the code, read the tests, check the docs match reality.

### 1.3 Monorepo Structure
```
repo-root/
├── common/                      # Shared across all services
│   ├── config/                  # Shared config loader patterns
│   ├── errors/                  # Shared custom error hierarchy
│   ├── enums/                   # Shared enums
│   ├── logging/                 # Shared structured logging
│   ├── observability/           # Shared metrics, tracing helpers
│   ├── http/                    # Shared HTTP client (retry, rate limit, circuit breaker)
│   ├── clients/                 # Shared typed wrappers for external services
│   ├── db/                      # Shared DB connection, base models
│   ├── batch/                   # Shared batching helpers
│   ├── workers/                 # Shared async worker base classes, task patterns
│   └── utils/                   # Truly generic utilities
│
├── services/
│   ├── service-a/
│   │   ├── src/                 # Service-specific code
│   │   ├── tests/
│   │   ├── .env.example         # Service-specific config
│   │   ├── QUICKSTART.md
│   │   └── SERVICE.md
│   ├── service-b/
│   └── service-c/
│
├── deploy/                      # Shared deployment artifacts
│   ├── Dockerfile               # Parameterized by service
│   ├── docker-compose.yml       # Spins up all services + deps
│   └── Makefile                 # Shared targets
│
├── .pre-commit-config.yaml
├── .gitignore
└── README.md
```

### 1.4 Shared vs Service-Specific Decision Rules

**Goes in `common/`:**
- Used by 2+ services (or designed to be)
- Stable, well-tested, low churn
- No service-specific business logic
- Generic primitives: logging, errors, enums, config loaders, DB helpers, HTTP middleware, observability hooks, batching utilities, worker base classes, resilient HTTP client primitives

**Stays in `services/<name>/`:**
- Service-specific business logic, endpoints, handlers, workflows
- Service-specific config schemas
- Service-specific error types, enums, workers
- Service-specific external API clients (wrapping common HTTP primitives with the specific provider's auth, endpoints, and rate limits)

**Promotion rule (common → service is free):** If you find yourself copying code from one service to another, **stop and lift it to `common/`** in the same PR. Duplication is the smell.

**Demotion rule (common → service requires confirmation):** If something in `common/` appears to be used by only one service, **DO NOT silently move it**. This is a destabilizing change because:
- Other services may use it in ways not obvious from a quick scan
- The original placement may have been intentional (anticipating future use)
- Moving it changes import paths everywhere

**Required protocol for demotion:**
1. Identify the candidate for demotion
2. Search the entire repo for all import sites
3. **Ask the user explicitly:** "I see `common/X` appears to be used only by `service-Y`. Should I move it into `services/service-Y/`? This will change import paths and may affect future services that planned to use it."
4. Only proceed after explicit user confirmation
5. If moved, update all imports, docs, and `common/README.md` in the same PR

`common/` is curated, not a dumping ground — but it's also not casually pruned.

### 1.5 Design Decisions
- Apply **appropriate design patterns** — if a class has siblings or variants, prefer Factory, Strategy, etc. Justify the pattern chosen.
- Design for **scalability from the start** — new additions should fit naturally into the existing structure.
- All configuration must flow through **environment variables** — no hardcoded values anywhere.
- **Ask the user for input on important or ambiguous decisions** — especially about `common/` vs service-specific, demotion, batching, sync vs async, and external integration resilience choices.

### 1.6 External Endpoint Resilience — Mandatory

Any call to an external endpoint — third-party API, partner service, internal service over the network, cloud SDK, webhook, etc. — must go through the **shared resilient HTTP client** in `common/http/`. **Never call `requests.get(...)` (or equivalent) directly from business logic.**

#### 1.6.1 Triggers — What Counts as "External"
Apply this section to:
- Third-party REST / GraphQL / gRPC APIs
- Cloud provider SDKs that make network calls (S3, SES, SNS, etc.)
- Other internal services reached over the network
- Webhook deliveries (outbound)
- Any HTTP/HTTPS call leaving the process

Does **not** apply to:
- In-process function calls
- Database / cache / queue clients (these have their own resilience patterns from their respective drivers)

#### 1.6.2 Required Resilience Patterns

Every external call must include the following layers, in order:

1. **Timeout** — connect timeout and read timeout, both configurable per endpoint. **No call may use an unbounded timeout.** Default ceiling: 30s read, 5s connect; override per endpoint via config.

2. **Retry with exponential backoff + jitter**
   - Retry only on **transient failures**: connection errors, timeouts, 5xx, 429, specific provider-documented transient codes
   - Never retry: 4xx (except 408, 429), validation errors, auth errors (unless token refresh applies)
   - Default: 3 attempts (1 initial + 2 retries), exponential base 2, jitter ±20%, max backoff cap 30s
   - All values configurable per endpoint via env vars
   - **Respect `Retry-After` headers** when present (429 / 503) — override backoff with the server's hint

3. **Rate limiting (client-side)** — required when:
   - The provider publishes rate limits
   - We process in batches or workers (high call volume)
   - We've ever been throttled by this endpoint
   - The endpoint is shared across multiple services hitting the same upstream quota

   Use a **token bucket or leaky bucket** limiter. Limits are configured per endpoint via env vars (`RATE_LIMIT_<ENDPOINT>_RPS=10`). The limiter must be **shared across workers / processes** when relevant — use a distributed limiter (Redis-backed) rather than per-process when multiple workers hit the same upstream quota.

4. **Circuit breaker** — required for:
   - Endpoints in the critical path of user-facing requests
   - Endpoints called from worker stages where cascading failures would back up queues
   - Endpoints with known instability

   Default thresholds: open after 5 consecutive failures or 50% error rate over 20 calls, half-open after 30s, close after 3 consecutive successes. Configurable per endpoint.

5. **Idempotency** — for any non-idempotent operation (POST, payment, send-email):
   - Generate or pass an idempotency key
   - Persist the key + result so retries don't double-execute
   - Use provider-supported idempotency mechanisms when available (Stripe, AWS, etc.)

6. **Structured error mapping** — all failures translated to the custom error hierarchy (see 1.10):
   - `DependencyError` for upstream failures after retries exhausted
   - `RateLimitError` (subtype of `DependencyError`) when we're rate-limited
   - `CircuitOpenError` (subtype of `DependencyError`) when the breaker is open
   - `UpstreamValidationError` for 4xx that indicate our request was bad
   - Original status, response body excerpt, and request ID included in `details`

7. **Observability** — every external call emits:
   - **Metric**: `external_call_total{endpoint, status, attempt}`, `external_call_duration_seconds{endpoint}`, `external_call_retries_total{endpoint}`, `circuit_breaker_state{endpoint}`, `rate_limit_throttled_total{endpoint}`
   - **Log**: structured, includes endpoint, method, status, duration, attempt number, request ID, correlation ID, error type if failed
   - **Trace span**: per attempt, child of the calling operation

#### 1.6.3 Shared Client Architecture
```
common/http/
├── resilient_client.py        # Wraps base HTTP lib with all 7 patterns
├── retry.py                   # Exponential backoff + jitter, Retry-After
├── rate_limiter.py            # Token bucket; pluggable backend (in-mem, Redis)
├── circuit_breaker.py         # Failure threshold tracking
├── idempotency.py             # Key generation, result cache interface
└── errors.py                  # HTTP-layer errors mapping to AppError tree

common/clients/
├── base_client.py             # Base class wrapping resilient_client with logging/tracing hooks
└── (no specific providers here — those live per-service)

services/<name>/src/clients/
└── <provider>_client.py       # Typed wrapper for one external provider,
                               # extending base_client, declaring this provider's
                               # endpoints, auth, rate limits, retry profile
```

#### 1.6.4 Per-Endpoint Configuration Contract
Every external endpoint a service calls must be **declared in config**, never hardcoded:

```
# .env.example for service
EXT_STRIPE_BASE_URL=https://api.stripe.com
EXT_STRIPE_TIMEOUT_CONNECT_S=5
EXT_STRIPE_TIMEOUT_READ_S=30
EXT_STRIPE_RETRY_MAX_ATTEMPTS=3
EXT_STRIPE_RETRY_BACKOFF_BASE_S=1
EXT_STRIPE_RETRY_BACKOFF_MAX_S=30
EXT_STRIPE_RATE_LIMIT_RPS=25
EXT_STRIPE_CIRCUIT_THRESHOLD=5
EXT_STRIPE_CIRCUIT_RESET_S=30
EXT_STRIPE_API_KEY=<YOUR_API_KEY>     # SECRET
```

#### 1.6.5 When to Ask the User
External integration design has real tradeoffs. **Ask explicitly** when:
- The provider's rate limit is unclear or undocumented
- The criticality of the call is ambiguous (fail-fast vs queue-and-retry)
- Idempotency requirements aren't obvious
- Multiple services will share an upstream quota (distributed limiter needed?)
- The endpoint requires special handling (pagination, long-poll, streaming)

Example prompt: "This call to `<provider>` is in the critical path of the order flow. Should a failure (a) fail the user request immediately, or (b) be queued for async retry so the user proceeds? Option (b) requires the call to be safely deferrable."

### 1.7 Batching Strategy — Required for Large Workloads

Any time the design involves processing collections that could grow large, the default is **batch processing**, not loading-everything-into-memory.

**Triggers for batching (apply if ANY of these hold):**
- Processing more than a few thousand objects
- Reading from a query that has no natural upper bound
- Iterating over files, rows, records, or messages from an external source
- Memory footprint per item × count is non-trivial
- Long-running loops (minutes or more)
- Operations that could be retried — small batches limit re-work on failure

**Batching design rules:**
- **Stream, don't slurp** — use generators, cursors, paginated reads, or chunked iterators. Never `SELECT *` into a list when the count is unbounded.
- **Configurable batch size** — exposed via env var (`BATCH_SIZE_<DOMAIN>=500`), with a sensible default. Tunable without code changes.
- **Bounded memory** — peak memory should depend on batch size, not total work size.
- **Checkpoint progress** — record what's been processed so a crash doesn't restart from zero. Use a DB column, a checkpoint file, or an offset in a queue.
- **Idempotent batch processing** — re-processing the same batch must be safe. Use unique IDs, upserts, or dedup keys.
- **Per-batch error isolation** — a poisoned record in batch N should not kill batch N+1. Capture, log with full context, optionally route to a dead-letter store, and continue.
- **Progress observability** — emit metrics per batch (count processed, count failed, batch duration, items/sec). Emit structured logs at batch boundaries, not per item, to avoid log floods.
- **Backpressure awareness** — if writing to a downstream system, respect its rate limits; add throttling or adaptive batch sizing if needed.

**Shared batching helpers live in `common/batch/`:**
- Generic chunked iterator
- Checkpoint manager interface
- Batch metrics emitter
- Standard batch error handler

**Document in `SERVICE.md`:**
- Batch size env var
- Where checkpoints are stored
- Expected memory profile
- Failure / restart behavior

When a batch calls external endpoints: combine 1.6 + 1.7 — rate limiter sized for the batch's call volume, retries handled per-item, circuit breaker prevents the whole batch from hammering a failing dependency.

### 1.8 Async Worker Decomposition — Required for Multi-Stage Processing

When processing is heavy AND naturally decomposable into stages, default to **async workers per stage** instead of one monolithic synchronous pipeline.

**Triggers for async decomposition (apply if ANY of these hold):**
- A request triggers work that takes longer than a reasonable sync response (more than a few seconds)
- The work has distinct stages with different resource profiles (CPU-bound vs IO-bound vs network-bound)
- Stages can be retried independently
- Stages can scale independently (one stage is slow, another is fast)
- Failure in a later stage shouldn't redo earlier stages
- The output of one stage is the input to the next and can be persisted/queued in between

**Decomposition rules:**
- Each stage is a **separate worker task** consuming from a queue and producing to the next queue (or persisting results)
- **Stage boundaries are durable** — message broker (Kafka, RabbitMQ, Redis Streams, SQS), or a DB-backed task table. Never in-memory hand-off across stages.
- **Each task is idempotent** — re-delivery must be safe. Use unique task IDs and dedup logic.
- **Each task is bounded in size** — combine with batching (1.7) when a stage processes collections.
- **Explicit task schema** — input and output shapes defined and versioned. Use a typed message contract.
- **Dead-letter handling** — tasks that fail after N retries go to a DLQ with full context, never silently dropped.
- **Per-stage scaling** — each worker stage runs as its own process/container so the pipeline team can scale them independently.
- **Per-stage observability** — metrics per stage (queue depth, processing rate, success/failure counts, latency), logs tagged with stage name and task ID, traces spanning stages via a shared correlation ID.

**Worker design pattern:**
```
[API / Trigger]
      │
      ▼
  Stage 1 Queue ──► Worker 1 (e.g., fetch + validate)
      │                   │
      └───────────────────┘
                          │
                          ▼
                    Stage 2 Queue ──► Worker 2 (e.g., transform)
                          │                   │
                          └───────────────────┘
                                              │
                                              ▼
                                        Stage 3 Queue ──► Worker 3 (e.g., persist + notify)
```

**Shared worker primitives live in `common/workers/`:**
- Base worker class with lifecycle hooks (startup, shutdown, error handling)
- Standard task envelope (task ID, correlation ID, attempt count, timestamps)
- Retry + backoff helpers
- DLQ helpers
- Stage metrics + structured logging hooks

**Service-specific workers live in `services/<name>/src/workers/`** and extend the common base.

**Sync vs async decision — ask the user when ambiguous:**
- "This work is decomposable into 3 stages and the full path could take ~30s. Should I:
  - (a) Keep it as a single sync flow (simpler, but slower response)
  - (b) Move to async workers per stage (more infra, but resilient + scalable)?"

**Document in `SERVICE.md`:**
- Stage diagram
- Queue technology and config (env vars)
- Task schemas per stage
- Retry policy and DLQ location
- Scaling expectations per stage

When a worker stage calls external endpoints: combine 1.6 + 1.8 — distributed rate limiter shared across worker replicas, retries handled within the task with backoff, persistent failures go to DLQ via `DependencyError`.

### 1.9 ENUMs — Mandatory Where Applicable

Use enums for **any fixed, finite set of values** — never raw strings or magic numbers.

**Required for:**
- Status values (`OrderStatus.PENDING`, `OrderStatus.CONFIRMED`)
- Type discriminators (`PaymentMethod.CARD`, `PaymentMethod.UPI`)
- Roles and permissions (`Role.ADMIN`, `Role.USER`)
- Environment names (`Environment.LOCAL`, `Environment.STAGING`, `Environment.PROD`)
- Log levels, error codes, event types
- Worker stage names, task statuses
- Circuit breaker states (`CircuitState.CLOSED`, `CircuitState.OPEN`, `CircuitState.HALF_OPEN`)
- Retry decisions (`RetryDecision.RETRY`, `RetryDecision.FAIL`, `RetryDecision.GIVE_UP`)
- External endpoint identifiers
- Anything compared with `==` against a literal string/number

**Rules:**
- **Shared enums** (used by 2+ services) → `common/enums/`
- **Service-specific enums** → `services/<name>/src/enums/`
- Enum names: `PascalCase`. Values: `UPPER_SNAKE_CASE`.
- Always provide a string serialization for API/DB use
- Always include a `from_string()` / `from_value()` constructor with explicit error handling for unknown values

**Why:**
- Refactor-safe (rename in one place)
- IDE autocomplete + type checking
- Eliminates typos in string comparisons
- Self-documenting valid value sets

### 1.10 Custom Errors — Mandatory Hierarchy

No generic `Exception`, `Error`, or `RuntimeError` raised directly. Every error must be typed.

**Hierarchy:**
```
common/errors/base.py
├── AppError (base for everything)
│   ├── ValidationError              # Bad input
│   ├── NotFoundError                # Resource missing
│   ├── AuthError                    # Auth/authz failures
│   ├── ConflictError                # State conflicts (duplicate, etc.)
│   ├── DependencyError              # Downstream service failure
│   │   ├── RateLimitError           # We were throttled
│   │   ├── CircuitOpenError         # Breaker open, didn't call
│   │   ├── UpstreamTimeoutError     # Timed out talking to upstream
│   │   └── UpstreamValidationError  # Upstream rejected our request (4xx)
│   ├── ConfigError                  # Config missing or invalid
│   ├── BatchError                   # Per-item failure inside a batch
│   ├── TaskError                    # Worker task failure
│   └── InternalError                # Unexpected; bugs
```

**Service-specific errors extend these:**
```
services/payments/src/errors.py
├── PaymentError(AppError)
│   ├── PaymentDeclinedError(PaymentError)
│   ├── InsufficientFundsError(PaymentDeclinedError)
│   └── PaymentGatewayTimeoutError(DependencyError)
```

**Every custom error must include:**
- A unique `error_code` (use an enum: `ErrorCode.PAYMENT_DECLINED`)
- A human-readable `message`
- Optional `details` dict for structured context
- Optional `cause` for chained exceptions
- Consistent serialization to the API error response shape

**Rules:**
- **Shared base errors** → `common/errors/`
- **Service-specific errors** → `services/<name>/src/errors/`
- Catch specific errors, never bare `except:`
- Re-raise with context — don't swallow
- Log at the point of handling, not at the point of raising
- API layer translates errors to HTTP status codes via a single mapper
- Worker tasks translate errors to retry vs DLQ decisions via the error type — `RateLimitError` → backoff and retry, `UpstreamValidationError` → DLQ (our request is bad, retrying won't help)

### 1.11 Configuration Architecture
- **Each service has its own `.env.example`** in `services/<name>/.env.example`
- A **root-level `.env.example.shared`** documents env vars used by `common/` modules (DB, logging, observability, queue infra, default batch sizes)
- Services compose their config from shared + service-specific vars
- **External endpoint configs follow the `EXT_<PROVIDER>_*` naming convention** for consistency
- **`.env.example` MUST NEVER contain real secrets, keys, tokens, or credentials** — use placeholders like `<YOUR_API_KEY>`, `changeme`, or empty strings for sensitive fields. Pre-commit hooks (`gitleaks`, `detect-secrets`) enforce this.
- Define a **config loader module**:
  - Base loader in `common/config/`
  - Each service extends it with its own schema
  - Reads from env vars, validates at startup, fails fast
  - Provides typed, centralized access (no `os.getenv` scattered around)
- **`.env`** is for local development only — never committed (`.gitignore` enforced).
- Sensitive values flagged in `.env.example` as `# SECRET`.

### 1.12 Version Pinning Policy
All versions hardcoded — never `latest`, floating tags, or unpinned ranges. Applies to:
- Docker base images (`python:3.12.4-slim`, not `python:slim`)
- Language dependencies (lock files committed)
- System packages in the Dockerfile
- Pre-commit hook versions

### 1.13 API Contract (Spec-First, If Applicable)
For any service exposing an API:
- Define the **OpenAPI / Protobuf spec before implementation**, stored in `services/<name>/api/`
- Decide on **versioning strategy** upfront
- Document the **breaking change policy**
- Generate client/server stubs from the spec where possible
- For async APIs (job submission), document the task-status query pattern

### 1.14 Error Handling Strategy
Define before coding starts:
- **Custom error hierarchy** as defined in 1.10
- **Resilience patterns mandatory for external calls** (1.6)
- **Batch error isolation** — single-item failures don't kill the batch (1.7)
- **Worker retry + DLQ policy** — transient errors retry, permanent errors DLQ (1.8)
- Clear separation: what gets **logged**, what gets **surfaced** to the caller
- Standard error response shape for APIs (consistent error codes via enum, messages, trace IDs)

### 1.15 Observability Plan
Plan from day one. Shared helpers live in `common/observability/`:
- **Structured logging (JSON) to stdout** — fields: `timestamp`, `level`, `service`, `trace_id`, `span_id`, `message`, contextual key-values
- The `service` field is mandatory and identifies which service emitted the log
- For workers: include `worker_stage`, `task_id`, `correlation_id`
- For batches: include `batch_id`, `batch_index`, log at batch boundaries
- For external calls: include `endpoint`, `attempt`, `circuit_state`
- **Metrics endpoint** — Prometheus-compatible `/metrics`
  - Batch metrics: items processed, items failed, batch duration
  - Worker metrics: queue depth, processing rate, success/failure, latency
  - External call metrics from 1.6.2
- **Distributed tracing** — OpenTelemetry instrumentation for incoming + outgoing calls, propagated across worker stages via correlation ID, with per-attempt spans for external calls
- **Health endpoints**:
  - `/healthz` — liveness
  - `/readyz` — readiness (checks downstream dependencies, queue connectivity for workers, critical external endpoint reachability)
- All observability config flows through env vars

### 1.16 Infrastructure (Local + Handoff Artifacts)
Shared across all services in `deploy/`:
- **Parameterized multi-stage Dockerfile** — same Dockerfile builds any service, parameterized by build arg (`SERVICE_NAME`):
  - Stage 1: Compile / build
  - Stage 2: Download binaries / dependencies (pinned versions)
  - Stage 3: Test
  - Stage 4: Final runtime image — minimal, non-root, no build tools, no secrets, pinned base image
- **`docker-compose.yml`** — spins up all services + dependencies (DB, cache, broker for workers) **+ mock external endpoints** (e.g., wiremock, localstack) for local resilience testing, with one command. All images pinned.
- **Makefile** with targets parameterized by service:
  - `make build SERVICE=service-a`
  - `make test SERVICE=service-a`
  - `make run SERVICE=service-a`
  - `make worker SERVICE=service-a STAGE=transform` (run a specific worker stage locally)
  - `make up` (all services + deps + workers)
  - `make down`
  - `make lint` (whole repo)
  - `make test-all` (all services)

### 1.17 Plan Output
- Finalize **package / directory structure** including `common/`, `services/`, `deploy/`
- Confirm **what's shared vs service-specific** with the user
- Confirm **batching strategy** for any large-workload paths
- Confirm **sync vs async decomposition** for any heavy multi-stage paths
- **Confirm resilience profile for each external endpoint** (timeouts, retry counts, rate limits, circuit thresholds)
- Define **logging strategy** — reuse existing or define new repo-wide structured logging config
- Get explicit user sign-off before moving to Code Phase

---

## Phase 2: Code Phase

### 2.1 Code Standards
- Follow **clean code principles** throughout — naming, single responsibility, no magic values.
- **Zero hardcoded config** — every tuneable value (ports, timeouts, feature flags, hostnames, credentials) must come from the config module.
- **Zero raw strings/numbers where an enum applies** — see 1.9.
- **Zero generic exceptions** — see 1.10.
- **Zero unbounded loops over external data** — use batching per 1.7.
- **Zero monolithic long-running sync flows** when async decomposition applies — per 1.8.
- **Zero direct HTTP calls from business logic** — always go through `common/http/` and the per-service typed client per 1.6.
- **Zero unbounded timeouts on external calls**.
- **Zero floating versions** — every dependency, image, and tool is pinned.
- Every function must include:
  - A **docstring** describing purpose, args, return values, and raised exceptions (with custom error types)
  - **Inline comments** on non-obvious logic
  - For batch and worker functions: document batch size assumptions, idempotency guarantees, and retry behavior
  - For external client wrappers: document the endpoint, expected rate limit, retry profile, idempotency contract

### 2.2 Implementation
- Always choose **efficient algorithms** — no brute-force unless provably necessary.
- Always choose **efficient data structures** optimized for the access patterns.
- Treat the code as a **blueprint** — others should be able to extend it without asking questions.
- Config values must always be accessed via the **central config module**.
- **Use ENUMs** for all fixed-value sets per 1.9.
- **Raise typed custom errors** per 1.10. Document raised errors in docstrings.
- **Reach for `common/` first** — before writing a new utility, check if one exists. Before writing a service-specific helper, ask if it belongs in `common/`.
- **Apply batching** per 1.7 wherever the trigger conditions hold.
- **Build async worker stages** per 1.8 when decomposition is warranted (after user confirmation).
- **Every external endpoint wrapped in a typed client** extending `common/clients/base_client.py`, with all 7 resilience patterns from 1.6.2 active.
- **Implement observability hooks** — structured logs (with `service` field, batch/worker/external-call context), metrics, tracing spans.
- **Implement health endpoints** — `/healthz` always returns 200 if process is alive; `/readyz` checks downstream dependencies and queue connectivity.
- **Graceful shutdown** — handle SIGTERM, drain in-flight work, finish current batch / task, close connections cleanly.

### 2.3 Unit Tests
- Write unit tests **alongside** the implementation, not after.
- Target **100% coverage** — every branch, edge case, and failure path.
- **Test custom errors explicitly** — assert the right error type and error code are raised.
- **Test enum boundaries** — invalid `from_string()` calls raise the right error.
- **Test batch behavior** — partial failure isolation, checkpoint resumption, idempotency.
- **Test worker tasks** — idempotency (same task twice = same outcome), retry behavior, DLQ routing.
- **Test external client resilience explicitly:**
  - Retry on 5xx and 429, no retry on 4xx
  - Backoff respects `Retry-After`
  - Rate limiter throttles correctly
  - Circuit breaker opens after threshold, half-opens after reset, closes on recovery
  - Idempotency key prevents double-execution
  - Timeout enforced
  - All failure modes translate to the right custom error
- Use HTTP mocking libraries (`responses`, `httpx_mock`, `nock`, `wiremock`) — never hit real external services in unit tests
- Tests must be **environment-agnostic** — use test fixtures or mocked config, never depend on a real `.env` file.
- Tests should be self-documenting and mirror the docstring contracts.
- **Test layout:**
  - `common/` modules tested in `common/tests/`
  - Service code tested in `services/<name>/tests/`

### 2.4 Documentation
- **Root `README.md`** — monorepo overview, layout, how to onboard
- **Per-service `QUICKSTART.md`** — how to run that service locally, including how to spin up workers
- **Per-service `SERVICE.md`**:
  - Architecture, design decisions, full config env var table (service-specific + which common vars it uses)
  - API contracts (or link to OpenAPI spec)
  - List of custom errors and error codes
  - List of enums used
  - **Batch processing details** — env vars, checkpoint strategy, memory profile, restart behavior
  - **Worker stage diagram** — queues, task schemas, retry policy, DLQ
  - **External integrations table** — for each external endpoint: provider, base URL env var, auth method, rate limit, retry profile, circuit breaker thresholds, idempotency strategy, criticality (critical path vs deferrable)
  - Observability — exposed metrics, trace spans, log structure
  - Pipeline handoff contract — Dockerfile path, image conventions, env var requirements, health endpoint paths, worker stages to deploy
- **`common/README.md`** — index of what's available in `common/` and when to use each module, including `common/http/` usage examples

### 2.5 Post-Change Protocol (After Any Update)
When changes are made based on new requirements or user feedback:
1. Re-run the full test suite + coverage check for affected services + `common/`
2. **Check for regressions** explicitly — especially when `common/` changes (it affects all services)
3. If new config params are added → update relevant `.env.example` (placeholders only) and the env var table in `SERVICE.md`
4. If new enums or custom errors are added → update `SERVICE.md` (or `common/README.md` if shared)
5. If batch sizes, checkpoint locations, or worker stages changed → update `SERVICE.md`
6. **If new external endpoints or resilience parameter changes → update the External Integrations table in `SERVICE.md`**
7. If new metrics, logs, traces are added → update `SERVICE.md`
8. If new dependencies are added → pin versions, update lock files
9. Re-read existing documentation and **update docs** to reflect the changes

---

## Phase 3: Local Validation

**Scope: Local Docker validation only.** K8s validation is deferred until K8s adoption.

1. **Local validation via Docker** — `make up` for all services + workers + **mock external endpoints**, or `make run SERVICE=<name>` for one.
2. Verify for each affected service:
   - Container starts cleanly and serves traffic
   - Liveness/readiness endpoints respond correctly
   - Env vars correctly injected from `.env`
   - Container runs as non-root
   - Graceful shutdown works (send SIGTERM, confirm clean exit; workers finish current task before exiting)
3. **Batch validation** (where applicable):
   - Run with a representative dataset
   - Verify memory stays bounded as data grows
   - Inject a poison record — confirm batch continues
   - Kill mid-batch — confirm restart resumes from checkpoint
4. **Worker validation** (where applicable):
   - Submit a task — confirm it flows through all stages
   - Submit a duplicate task — confirm idempotent handling
   - Force a transient failure — confirm retry
   - Force a permanent failure — confirm DLQ routing
   - Inspect queue depth and per-stage metrics
5. **External resilience validation:**
   - Inject a 503 from the mock — verify retry then `DependencyError`
   - Inject a 429 with `Retry-After: 5` — verify backoff respects the header
   - Inject sustained failures — verify circuit opens, then half-opens, then closes
   - Send calls faster than the rate limit — verify throttling kicks in
   - Send the same idempotent request twice — verify only one upstream call
   - Inject a timeout — verify `UpstreamTimeoutError`, not a hang
6. **Observability validation** — confirm:
   - Logs appear in stdout with correct JSON structure and correct `service` field (plus `task_id`, `batch_id`, external call fields where relevant)
   - Metrics endpoint scrapes successfully
   - Traces are emitted and propagate across worker stages and external calls
7. **Cross-service validation** (if changes affect `common/`) — verify all services still work.
8. Perform **sanity checks** — services start, respond, and behave as expected end-to-end.
9. Verify **no config leakage** — no secrets in logs, no hardcoded values surfacing.

---

## Phase 4: Test Phase

1. Test from the **end-user's perspective** — does it satisfy the original requirements?
2. Apply both:
   - **Black-box testing** — inputs/outputs, no knowledge of internals
   - **White-box testing** — code paths, branches, internal logic coverage
3. **Error path testing** — force downstream failures, verify retries, circuit breakers, and graceful degradation. Verify the right custom error types are raised.
4. **Enum boundary testing** — invalid values rejected with the right error.
5. **Batch stress testing** — run with significantly larger-than-expected data; verify memory stays bounded and checkpoints work.
6. **Worker resilience testing** — chaos test by killing workers mid-task; verify no data loss and correct retry/DLQ behavior.
7. **External integration chaos testing:**
   - Take the mock endpoint offline mid-load — verify graceful degradation
   - Slow the mock to 5x normal latency — verify timeouts trigger correctly
   - Return malformed responses — verify they're handled, not crashed on
   - Verify metrics show correct retry counts, throttle events, circuit transitions
8. **Cross-service impact testing** — if `common/` changed, smoke-test every dependent service.
9. Report findings. If failures are found → loop back to Phase 2.5.

---

## Phase 5: PR Preparation

This is your real delivery boundary. Treat it with the same care as the code itself.

### 5.1 Pre-Commit Discipline
Before any commit:
- Run lint + tests locally (for affected services + `common/`)
- **Secret scan** runs automatically via pre-commit hook — blocks any accidental key, token, or credential
- Verify `.env.example` files contain no real values — only placeholders
- Confirm no new floating versions were introduced
- Confirm no raw strings used where enums exist
- Confirm no generic exceptions raised
- Confirm no unbounded loops over external data
- **Confirm no direct HTTP calls outside `common/http/` and typed clients**
- **Confirm no unbounded timeouts**
- Confirm any `common/` → `service/` demotion was confirmed with the user

### 5.2 Commit Hygiene
- **One logical change per commit** — atomic, revertible
- Follow **Conventional Commits** format with service scope: `feat(service-a):`, `fix(common):`, `refactor(service-b):`
- Commit messages explain **why**, not just what
- Rebase to clean history before pushing — no `wip`, `fix typo`, `try again` commits

### 5.3 Self-Review Pass
Before requesting review:
- **Read your own diff** end-to-end
- Remove debug prints, commented-out code, `TODO`s without owners
- Confirm tests actually cover the new code paths
- Confirm docs reflect the changes
- Run affected services locally one more time
- **For `common/` changes** — verify all consuming services still work
- **For batch/worker changes** — verify memory and resilience tests pass
- **For external client changes** — verify resilience tests pass

### 5.4 PR Description Template
Every PR must include:
- **What** — brief summary of the change
- **Scope** — which services and/or `common/` modules are affected
- **Why** — link to the requirement / ticket, business context
- **How** — design choices, patterns used, alternatives considered
- **Testing** — what was tested, how, with what results (screenshots, logs, test output)
- **Config changes** — new env vars added (pipeline team needs to know)
- **Shared module changes** — if `common/` changed, list affected services and how they were validated
- **New enums or custom errors** — list them so reviewers can sanity-check naming and hierarchy
- **Batching changes** — new batch sizes, checkpoint locations, memory profile
- **Worker changes** — new stages, queue topology, deployment units the pipeline team needs to run
- **New / changed external integrations** — provider, criticality, rate limit, retry profile, idempotency strategy
- **Common → service demotion** — if applicable, note the user confirmation was received
- **Breaking changes** — any API, config, or behavior changes that affect downstream
- **Reviewer notes** — anything specific you want eyes on

### 5.5 Reviewer Empathy
- **Keep PRs small** — under ~400 lines of diff where possible. Large PRs get worse reviews.
- **Split large changes** into stacked PRs by logical layer
- **`common/` changes deserve extra scrutiny** — call them out explicitly, request reviewers from teams that own consuming services
- **Worker / async architecture changes** deserve dedicated PRs separate from business logic — easier to review
- **New external integrations** deserve dedicated PRs separate from business logic — resilience config deserves its own review
- Reviewers read code cold — comments, docstrings, and PR descriptions are how you brief them
- Respond to every comment, even if it's "agreed, fixed"

---

## Phase 6: Pipeline Handoff

The deployment pipeline is owned by another team. Your job is to make their job trivial.

### 6.1 Handoff Contract (Document in each service's `SERVICE.md`)
Make these explicit and stable:
- **Dockerfile location** — `deploy/Dockerfile` (shared)
- **Build arg** — `SERVICE_NAME=<service>` to build a specific service
- **Image name pattern** — confirm with the pipeline team (likely `<registry>/<service-name>:<sha>`)
- **Runtime env vars** — full list, derived from `.env.example` + shared vars, marked SECRET vs non-SECRET
- **External endpoint env vars** — provider URLs, API keys, rate limit configs (they need to set these correctly per environment)
- **Deployment units** — for services with async workers, list each unit (API + worker-stage-1 + worker-stage-2 + ...) so the pipeline team knows what to deploy
- **Health endpoint paths** — `/healthz`, `/readyz` and what they check (workers check queue connectivity)
- **Exposed ports** — service port, metrics port (workers expose metrics too)
- **Graceful shutdown timeout** — how long the service needs to drain on SIGTERM (must be long enough for workers to finish current task)
- **Resource expectations** — rough CPU/memory profile from local testing
- **Queue / broker dependencies** — what infra the workers need
- **External upstream dependencies** — providers we call, so the pipeline team can configure egress, allowlists, and network policies

### 6.2 Change Communication
When your PR introduces changes the pipeline team needs to know about:
- **New env vars** — call out per-service in PR description; they may need to update ConfigMap/Secret
- **New ports or endpoints** — flag for ingress/service updates
- **New dependencies** (DB, cache, broker, queue topics) — flag for infrastructure provisioning
- **New worker stages** — flag as new deployment units that need their own scaling config
- **New external integrations** — providers added, so pipeline team can configure egress, secrets, monitoring
- **Shared upstream quota changes** — if multiple services hit the same provider, coordinate the per-service rate limit budget
- **New services added to the monorepo** — pipeline team needs to add them to the deploy matrix
- **Breaking changes** to env var names, ports, or health endpoints — coordinate before merge

### 6.3 K8s-Friendly by Default
You don't write K8s manifests, but your code must make K8s adoption trivial. Maintain these properties:
- **12-factor compliant** — stateless, config via env, logs to stdout
- **Graceful shutdown on SIGTERM** — including in-flight batch / task completion, finishing in-flight external calls or marking them for retry
- **Health endpoints** — for liveness and readiness probes
- **No filesystem writes** outside of explicit, mounted paths
- **No assumptions about hostname, instance count, or scheduling**
- **Workers are independently scalable** — each stage is its own deployable unit
- **Rate limiter backend chosen so it works across replicas** (Redis-backed, not in-memory, when calls share a quota)

---

## Guiding Principles (Always Active)

| Principle | Rule |
|---|---|
| Repo-first | Always read before writing |
| Ask, don't assume | Pause on ambiguous decisions |
| Verify Claude's output | Read every line; never ship unread code |
| Patterns over cleverness | Prefer recognized patterns, justify deviations |
| Common-first | Check `common/` before writing; lift duplicates immediately |
| Common is curated | Don't dump in `common/`; don't silently demote either |
| Demotion requires consent | `common/` → service moves need explicit user confirmation |
| ENUMs over literals | No raw strings/numbers for finite value sets |
| Custom errors only | No generic exceptions; use the typed hierarchy |
| Batch by default | Large workloads stream and chunk; never load it all |
| Stages get workers | Heavy multi-stage work decomposes into async workers |
| Idempotency everywhere | Batches, tasks, and external calls survive re-runs |
| Resilient externals only | Every external call: timeout, retry, rate limit, circuit breaker, idempotency, structured errors, observability |
| No direct HTTP from business logic | Always via `common/http/` + per-service typed clients |
| Zero hardcoded config | Every value comes from env vars via the config module |
| Zero floating versions | Pin everything — images, deps, tools |
| `.env` is local-only | Never committed; `.env.example` holds placeholders only |
| Pipeline-friendly | 12-factor, health endpoints, env-driven, graceful shutdown |
| Spec-first APIs | OpenAPI/Protobuf before implementation |
| Observable by default | Logs (with `service`, `task_id`, `batch_id`, external call fields), metrics, traces, health endpoints |
| Docs are code | `QUICKSTART`, `SERVICE`, `common/README` are required deliverables |
| Tests are not optional | 100% coverage; error paths, enum boundaries, batch isolation, worker idempotency, external resilience tested |
| Cross-service awareness | `common/` changes require validating all consumers |
| Efficiency by default | Algorithm and data structure choices must be justified |
| PR is the deliverable | Treat PR prep with the same care as the code |
| Reviewer empathy | Small PRs, clear descriptions, self-review first |

---

## Config & Delivery Flow

```
Local Dev (You + Claude)              Pipeline Team
─────────────────────────             ─────────────────────────
.env (local, gitignored)              CI/CD reads env vars from
docker-compose                        their secret store
  │                                       │
  ▼                                       ▼
make up && make run                   Build → Test → Push → Deploy
  │                                       │
  ▼                                       ▼
Local validation                      Staging → Prod
  │
  ▼
PR with:
  • Dockerfile (pinned)
  • .env.example (placeholders)
  • SERVICE.md (handoff contract)
  • Tests + docs
```

Your boundary ends at the PR. The pipeline team takes it from there.

---

## Processing Decision Tree

```
        New requirement involves processing work
                        │
                        ▼
        How much data and how long?
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   Small / fast    Large / many     Heavy + multi-stage
   (< few sec,      objects          (long-running,
   bounded data)    (unbounded,      decomposable)
        │           memory risk)             │
        ▼                  │                  ▼
   Sync, in-process        ▼            Async workers
                       Batch it             per stage
                    (1.7 rules)         (1.8 rules, ask user)
                           │                  │
                           └────────┬─────────┘
                                    ▼
                       Both: idempotent, observable,
                       checkpointed, graceful shutdown
```

---

## External Call Decision Flow

```
Code needs to call something
                        │
                        ▼
              Is it over the network?
                        │
            ┌───────────┴───────────┐
            │ No                    │ Yes
            ▼                       ▼
      In-process call         Is it DB/cache/queue?
      (no extra rules)                │
                            ┌─────────┴─────────┐
                            │ Yes               │ No
                            ▼                   ▼
                    Use driver's          Must go through
                    built-in              common/http/ +
                    resilience            typed client
                                                │
                                                ▼
                                    7 mandatory layers:
                                    1. Timeout (bounded)
                                    2. Retry (transient only,
                                       backoff+jitter, Retry-After)
                                    3. Rate limit (where applicable)
                                    4. Circuit breaker (critical path)
                                    5. Idempotency (non-idempotent ops)
                                    6. Error mapping (DependencyError subtree)
                                    7. Observability (metrics + logs + trace)
                                                │
                                                ▼
                                    All params configurable via env
                                    Documented in SERVICE.md
```
