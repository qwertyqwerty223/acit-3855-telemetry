# Step-by-Step Architecture & Data-Flow Walkthrough

Use this guide to walk your instructor (and yourself) through **the full journey of a single event** from the moment it enters your platform until it appears as a live metric, chart, and searchable log in Grafana.

---

## Visual Overview: The Journey of One Event

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client (Swagger / curl / JMeter)
    participant Rec as receiver (:8080)
    participant RP as redpanda (Kafka :9092)
    participant SW as storage-worker
    participant DB as db (MySQL :3306)
    participant Sto as storage (:8090 internal)
    participant PW as processing-worker (5s loop)
    participant Red as redis (:6379 AOF)
    participant Pro as processing (:8100)
    participant Obs as Prometheus / Alloy / Loki
    participant Graf as Grafana (:3000)

    Client->>Rec: POST /auth/login (JSON)
    Note over Rec: 1. OpenAPI schema validation<br/>2. Inject trace_id = time.time_ns()
    Rec->>RP: aiokafka send_and_wait (topic: login)
    RP-->>Rec: Ack (partition, offset)
    Rec-->>Client: 201 Created

    SW->>RP: consumer.poll(1.0s) [group: storage_worker_group]
    RP-->>SW: Message (JSON + trace_id)
    SW->>DB: INSERT INTO login_event (with DATETIME(fsp=6))
    DB-->>SW: Commit OK
    SW->>RP: Manual sync commit (offset++)

    loop Every 5 seconds (POLL_INTERVAL=5)
        PW->>Red: GET stats (read watermark: timestamp + last_id)
        PW->>Sto: GET /auth/login?after=<ts>&last_id=<id>
        Sto->>DB: SELECT new rows after watermark
        DB-->>Sto: New rows
        Sto-->>PW: JSON delta list
        Note over PW: Update totals, maxes & watermarks
        PW->>Red: SET stats (updated JSON)
    end

    Graf->>DB: SQL COUNT(id) (MySQL source)
    Graf->>Pro: GET /stats (Infinity source)
    Pro->>Red: GET stats
    Red-->>Pro: JSON stats
    Pro-->>Graf: 200 OK JSON
    Obs->>RP: Prometheus scrapes :9644 every 5s
    Obs->>Obs: Alloy tails Docker stdout -> pushes to Loki
    Graf->>Obs: PromQL (queue depth) + LogQL (trace_id logs)
```

---

## Guided Demo Script (Follow Steps 1 → 9 in Order)

### Step 1: Event Enters the Platform (`Client` → `receiver`)

**What to do on screen:**

- Open Receiver Swagger UI at **`http://localhost:8080/ui/`** → `POST /auth/login` → **Try it out** → send one event (or run `curl` / JMeter).

**What to say:**
> "Everything starts at the **Receiver** service (`receiver`, exposed on port `8080`). It's a Connexion/Uvicorn async REST API backed by an OpenAPI 3.0 spec ([receiver.yaml](../receiver/receiver.yaml))."

**What's happening under the hood ([receiver.py](../receiver/receiver.py#L61-L90)):**

1. **Strict OpenAPI validation:** Connexion automatically validates types, required fields (`user_id` UUID, `failed_attempts` int, `timestamp` ISO date-time), and rejects bad payloads with `400 Bad Request` before our Python code even runs.
2. **Trace ID injection:** `body["trace_id"] = str(time.time_ns())` stamps a nanosecond-unique `trace_id` onto the payload so we can trace this exact event across every downstream service and log.
3. **Structured logging:** Logs `INFO` ("Received 'login' event... | trace_id ...") to `stdout`.
4. **Decoupled async publishing:** Instead of calling the database directly, `receiver` uses an `AIOKafkaProducer` (started in the ASGI lifespan with `enable_idempotence=True`) to publish the JSON bytes to Redpanda topic **`login`** (or **`accessChecks`** for `/auth/access-check`) via `send_and_wait(..., timeout=5)`.
5. **Fast response / Degraded mode:** Once Redpanda acknowledges the write, `receiver` immediately returns **`201 Created`**. If Redpanda is unreachable or times out after 5s, it catches `(KafkaError, asyncio.TimeoutError)` and returns **`503 Service Unavailable`** instead of crashing.

**Prove it live:**

```bash
docker compose logs --tail=10 receiver
```

Point out the `trace_id`, partition, and offset in the log line (copy that `trace_id` — you'll use it in Step 9!).

---

### Step 2: Message Queuing & Buffering (`redpanda` + `redpanda-console`)

**What to do on screen:**

- Open Redpanda Console at **`http://localhost:8085/`** → **Topics** → click **`login`** (or **`accessChecks`**) → **Messages**.

**What to say:**
> "Redpanda is our Kafka-compatible message broker. It decouples ingestion from persistence. Even if MySQL or the storage worker goes down completely, Receiver keeps accepting traffic and Redpanda safely buffers every message on disk in the `redpanda` Docker volume."

**What's happening under the hood ([docker-compose.yml](../docker-compose.yml#L150-L207)):**

- Redpanda listens on two advertised addresses:
  - **`internal://redpanda:9092`** for containers inside the Docker network (`receiver`, `storage-worker`, `redpanda-console`).
  - **`external://localhost:19092`** for tools on your laptop.
- Topics **`login`** and **`accessChecks`** store ordered, immutable event logs with sequential offsets.
- Redpanda also exposes its Prometheus metrics endpoint internally on port **`9644`**.

**Prove it live:**

- Click the newest message in Redpanda Console and show the JSON payload containing the exact same `trace_id` from Step 1.

---

### Step 3: Asynchronous Persistence (`redpanda` → `storage-worker` → `db`)

**What to do on screen:**

- Show Redpanda Console → **Consumer Groups** → **`storage_worker_group`** (lag = `0`), and/or stream `storage-worker` logs.

**What to say:**
> "`storage-worker` is a standalone background consumer daemon separated from the HTTP API. It pulls messages from Redpanda, writes them into MySQL using SQLAlchemy, and only commits its Kafka offset **after** MySQL confirms the commit."

**What's happening under the hood ([storage_worker.py](../storage/storage_worker.py#L89-L173) & [models.py](../storage/models.py#L9-L59)):**

1. **Consumer setup:** Subscribes to `["login", "accessChecks"]` under `group.id: "storage_worker_group"` with `auto.offset.reset: "earliest"` and **`enable.auto.commit: False`**.
2. **Reliable DB writes:** `save_to_db_with_retry()` opens a SQLAlchemy session (engine configured with `pool_pre_ping=True` to drop dead connections), inserts a `LoginEvent` or `AccessCheck` row, and commits.
3. **Microsecond precision:** MySQL stores `recorded_timestamp` using **`DATETIME(fsp=6)`** so high-concurrency events don't collide on the same second.
4. **Manual offset commit (At-Least-Once Delivery):** `consumer.commit(message=msg, asynchronous=False)` runs **only** if `save_to_db_with_retry()` returns `True`.
5. **Fault tolerance built in:**
   - **DB outage (`OperationalError`):** Retries up to 5 times with exponential backoff (`2, 4, 8, 16, 30s`) without committing the offset.
   - **Duplicate redelivery (`IntegrityError`):** `trace_id` has a `UNIQUE` constraint in MySQL. If a message is redelivered, `storage-worker` catches `IntegrityError`, logs the duplicate, and commits the offset cleanly (idempotent).
   - **Poison pill (empty or malformed JSON):** Logs empty/invalid messages and commits their offsets so they can't block the queue forever.

**Prove it live:**

```bash
docker compose logs --tail=10 storage-worker
```

Point out `"Stored event 'login' from Kafka with trace_id: <trace_id>"`.

---

### Step 4: Storage Read API (`db` → `storage`)

**What to do on screen:**

- Run a quick internal query against `storage` (and explain why port `8090` isn't exposed publicly).

**What to say:**
> "The **Storage API** (`storage` on internal port `8090`) is a read/query layer over MySQL. Notice it's intentionally kept internal to the Docker network — clients can't hit it directly, only internal services like `processing-worker` can."

**What's happening under the hood ([storage.py](../storage/storage.py#L48-L135)):**

- Exposes `GET /auth/login?after=<ts>&last_id=<id>`, `GET /auth/access-check?after=<ts>&last_id=<id>`, `GET /status`, and `POST /reset`.
- **Watermark + tie-breaker filter:** Queries `(recorded_timestamp > after_dt) OR (recorded_timestamp == after_dt AND id > last_id)`. Even if two events get the exact same microsecond timestamp under JMeter load, `last_id` guarantees zero events are skipped or double-counted.
- **Degraded mode:** If MySQL is unreachable, catches `(OperationalError, SQLAlchemyError)` and returns **`503 Service Unavailable`**.

**Prove it live:**

```bash
docker compose exec storage curl -s http://storage:8090/status
```

Shows live `{"num_logins": ..., "num_access_checks": ...}` directly from MySQL.

---

### Step 5: Periodic Aggregation (`storage` → `processing-worker` → `redis`)

**What to do on screen:**

- Show `processing-worker` logs and inspect the raw JSON stored inside Redis.

**What to say:**
> "Rather than running expensive aggregate queries against MySQL every time someone checks stats, we split processing into a **background worker** (`processing-worker`) and a **fast read API** (`processing`), decoupled by **Redis**."

**What's happening under the hood ([processing/worker.py](../processing/worker.py#L62-L154)):**

1. Runs an infinite polling loop every **`POLL_INTERVAL=5`** seconds.
2. Reads the current `"stats"` JSON from Redis (falling back to its in-memory `cached_stats` if Redis is temporarily down).
3. Calls `GET http://storage:8090/auth/login` and `/auth/access-check` passing its saved watermarks (`latest_*_timestamp` + `last_*_id`) with a 5-second timeout.
4. If Storage returns `503` or fails, it logs a warning and **skips the cycle cleanly** without corrupting or resetting state.
5. When new events arrive, it incrementally updates:
   - `total_login_events`, `total_access_checks`
   - `max_failed_attempts`, `max_privilege_level`
   - New `(recorded_timestamp, id)` watermarks and `last_updated`
6. Writes the updated JSON string back to Redis key **`stats`**. Redis runs with **Append-Only File (`--appendonly yes --appendfsync everysec`)** mounted on the `redis_data` volume so stats survive container restarts.

**Prove it live:**

```bash
docker compose logs --tail=12 processing-worker
docker compose exec redis redis-cli GET stats | python3 -m json.tool
```

---

### Step 6: Serving Statistics (`redis` → `processing`)

**What to do on screen:**

- Open Processing Swagger UI at **`http://localhost:8100/ui/`** → `GET /stats` → **Try it out** → **Execute** (or `curl http://localhost:8100/stats`).

**What to say:**
> "The **Processing API** (`processing`, port `8100`) is a lightweight Connexion/Uvicorn service that keeps a persistent Redis connection pool via its ASGI lifespan. Calling `GET /stats` is an instant O(1) read from Redis."

**What's happening under the hood ([processing/app.py](../processing/app.py#L22-L66)):**

- Reads `"stats"` from `request.state.redis`.
- If the key doesn't exist yet, returns zeroed defaults (`200 OK`).
- If Redis is stopped, catches `redis.exceptions.RedisError` and returns **`503 Service Unavailable`**.

---

### Step 7: Metrics Collection (`redpanda` → `prometheus`)

**What to do on screen:**

- Open Prometheus at **`http://localhost:9090/targets`**.

**What to say:**
> "For time-series observability, **Prometheus** operates on a **pull model**. Every 5 seconds ([prometheus.yml](../prometheus/prometheus.yml)), it scrapes Redpanda's built-in metrics endpoint at `redpanda:9644`."

**What's happening under the hood:**

- Show the **`redpanda`** target is **`UP`**.
- Explain the queue-depth PromQL formula used in Grafana:

  ```promql
  sum(vectorized_cluster_partition_end_offset) - sum(vectorized_cluster_partition_start_offset)
  ```

  - `end_offset` = offset of the last message written.
  - `start_offset` = offset of the first retained message.
  - Subtracting them (and summing across partitions) gives the live number of messages in the Kafka topic(s).

---

### Step 8: Centralized Log Pipeline (`Docker Containers` → `alloy` → `loki`)

**What to do on screen:**

- Briefly open Alloy's debugging UI at **`http://localhost:12345/`** (shows the active component pipeline).

**What to say:**
> "Every microservice writes structured logs to `stdout` via `log_conf.yml`. Instead of SSHing into containers, **Grafana Alloy** reads the Docker socket (`/var/run/docker.sock:ro`), automatically discovers every container, relabels its metadata into clean `service` and `container` labels ([config.alloy](../prometheus/config.alloy)), and pushes all logs to **Loki** (`http://loki:3100/loki/api/v1/push`). Loki stays lightweight by indexing only those labels, not the full log text."

---

### Step 9: Unified Dashboard & End-to-End Verification (`grafana`)

**What to do on screen:**

- Open Grafana at **`http://localhost:3000/`** (`admin` / `password`) and show your main dashboard.

**What to say:**
> "Finally, **Grafana** ties the entire platform together in one operational view using **4 distinct data sources**:
>
> 1. **MySQL** — queries raw row counts directly from `events.login_event` and `events.access_check`.
> 2. **Infinity plugin** — polls `http://processing:8100/stats` and parses the JSON into live Stat panels (totals and max metrics).
> 3. **Prometheus** — graphs Redpanda/Kafka topic message counts over time.
> 4. **Loki** — streams live container logs right on the dashboard, filterable by `service`, fault-tolerance warnings, or `trace_id`."

**The "Mic-Drop" Finale:**

1. Point out **cross-layer data consistency**:
   > "Notice that our **Kafka message count** (Prometheus) = **MySQL row count** (MySQL) = **Processing total** (Infinity → Processing → Redis). That proves zero events were lost or duplicated across the entire pipeline."
2. Paste the **`trace_id`** you copied back in **Step 1** into your Grafana **Loki log panel** (or Explore):

   ```logql
   {service=~"receiver|storage-worker|storage"} |= "<trace_id>"
   ```

   > "And with that single `trace_id`, we can see the exact event arrive at `receiver`, get published to Kafka, and get persisted to MySQL by `storage-worker`."

---

## Quick "What If Something Breaks?" Segue

Right after Step 9, if the instructor asks about **fault tolerance**, you have a natural bridge:

- *"Because each stage is decoupled — Receiver from Storage via **Redpanda**, and Storage from Stats API via **Redis** — an outage in one layer doesn't cascade:"*
  - Stop `db` → `storage` returns `503`, `receiver` still returns `201` (Kafka absorbs the load), `processing` still serves cached Redis stats, and Loki immediately lights up with retry warnings.
  - Start `db` → `storage-worker` drains the buffered Kafka messages into MySQL without duplicates (`unique` `trace_id`), `processing-worker` catches up within 5s, and all Grafana numbers match again.
