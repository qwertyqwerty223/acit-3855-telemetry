# ACIT 3855 Project Defense Cheat Sheet — IAM Security Telemetry Platform

> [!TIP]
> Keep this open as a quick reference before and during your defense. Every URL, port, container name, credential, and command below matches your exact repository configuration.

---

## 1. The 30-Second Elevator Pitch (What Your Platform Does)

Your platform is an **event-driven IAM (Identity & Access Management) Security Telemetry Service**. It ingests, stores, aggregates, and monitors two security event types from web applications:

1. **Login Events (`POST /auth/login`)** — tracks user authentication attempts.
   - Required fields: `user_id` (UUID), `failed_attempts` (int — numeric metric), `timestamp` (ISO 8601).
   - Optional fields: `ip_address` (string), `status` (`"SUCCESS"` or `"FAILURE"`).
2. **Access Checks (`POST /auth/access-check`)** — tracks user authorization requests to protected paths.
   - Required fields: `user_id` (UUID), `privilege_level` (int — numeric metric, 1=User, 2=Manager, 3=Admin), `timestamp` (ISO 8601), `resource_path` (regex `^/[a-zA-Z0-9/_-]+$`), `access_granted` (bool).

Every incoming event gets a unique **`trace_id`** (`str(time.time_ns())`) injected by `receiver` so you can trace it end-to-end across Kafka, MySQL, and Loki logs.

### System Architecture

```mermaid
flowchart LR
    Client["JMeter / Swagger / curl"] -->|HTTP POST :8080| Receiver["receiver (Connexion)"]
    Receiver -->|"aiokafka (topics: login, accessChecks)"| Redpanda["redpanda (Kafka :9092)"]
    Redpanda -->|confluent-kafka| StorageWorker["storage-worker"]
    StorageWorker -->|SQLAlchemy| MySQL[("db (MySQL :3306)")]
    StorageAPI["storage (:8090 internal)"] -->|SQLAlchemy| MySQL
    ProcWorker["processing-worker (polls 5s)"] -->|HTTP GET ?after=&last_id=| StorageAPI
    ProcWorker -->|SET stats JSON| Redis[("redis (:6379, AOF)")]
    ProcAPI["processing (:8100)"] -->|GET stats| Redis

    Redpanda -.->|metrics :9644| Prometheus["prometheus (:9090)"]
    DockerSock["/var/run/docker.sock"] -.->|container stdout/stderr| Alloy["alloy (:12345)"]
    Alloy -.->|push logs| Loki["loki (:3100)"]

    MySQL -.-> Grafana["grafana (:3000)"]
    ProcAPI -.->|"Infinity plugin"| Grafana
    Prometheus -.-> Grafana
    Loki -.-> Grafana
    Redpanda -.-> Console["redpanda-console (:8085)"]
```

---

## 2. Quick Reference: URLs, Ports & Credentials

| Service                   | Host URL                                | Credentials / Notes                                            |
| :------------------------ | :-------------------------------------- | :------------------------------------------------------------- |
| **Receiver Swagger UI**   | `http://localhost:8080/ui/`             | `POST /auth/login`, `POST /auth/access-check`, `GET /status`   |
| **Processing Swagger UI** | `http://localhost:8100/ui/`             | `GET /stats`                                                   |
| **Storage API**           | _Internal only_ (`http://storage:8090`) | Not exposed to host by default (see Section 8)                 |
| **Redpanda Console**      | `http://localhost:8085/`                | Topics: `login`, `accessChecks`; Group: `storage_worker_group` |
| **Grafana**               | `http://localhost:3000/`                | `admin` / `password`                                           |
| **Prometheus**            | `http://localhost:9090/`                | Scrapes `redpanda:9644` every 5s                               |
| **Grafana Alloy UI**      | `http://localhost:12345/`               | Pipeline debugging UI for Docker log collection                |
| **Loki**                  | `http://localhost:3100/`                | Log store (no web UI; queried via Grafana)                     |
| **MySQL (`db`)**          | _Internal_ `db:3306`                    | DB: `events` \| User: `skibidi` \| Pass: `helpme`              |
| **Redis (`redis`)**       | _Internal_ `redis:6379`                 | Key: `stats` (JSON string), AOF persistence enabled            |

> [!WARNING]
> **Avoid `docker compose down` mid-demo unless you want MySQL wiped!**
> In [docker-compose.yml](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/docker-compose.yml), `redis_data`, `redpanda`, and `grafana-storage` use named volumes, so they survive `down`. However, `db` (MySQL) has no named volume, so `down` destroys its data while `stop`/`start`/`restart` preserve it.

---

## 3. Send a Single Event & Multiple Events (CLI / curl / JMeter)

### Send a Single Event (`curl`)

**Login event:**

```bash
curl -i -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "123e4567-e89b-12d3-a456-426614174000",
    "failed_attempts": 7,
    "timestamp": "2026-12-01T12:00:00Z",
    "ip_address": "192.168.1.105",
    "status": "FAILURE"
  }'
```

**Access check event:**

```bash
curl -i -X POST http://localhost:8080/auth/access-check \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "123e4567-e89b-12d3-a456-426614174000",
    "privilege_level": 3,
    "timestamp": "2026-12-01T12:00:05Z",
    "resource_path": "/admin/finance",
    "access_granted": false
  }'
```

Expected response: `HTTP/1.1 201 Created` (or `503 Service Unavailable` if Redpanda is stopped).
_(You can also send single events directly from Receiver Swagger UI at `http://localhost:8080/ui/`.)_

### Send Multiple Events with JMeter (CLI)

Your helper script [run_jmeter.sh](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/run_jmeter.sh) takes `<threads> <loops> [plan_file]`:

```bash
# Default: 10 threads x 1 loop = 10 logins + 10 access checks (20 total events)
./run_jmeter.sh

# Example: 10 threads x 5 loops = 50 logins + 50 access checks (100 total events)
./run_jmeter.sh 10 5

# Optional 3rd arg for alternate plans in tests/plans/:
./run_jmeter.sh 5 2 plan-login-only.jmx
```

HTML report is generated at `tests/reports/report/index.html`.

---

## 4. Run JMeter Manually (GUI) & Change Parameters / Random Ranges

### Launch the GUI with your main test plan

```bash
jmeter -t tests/plans/acit-3855-IAM-telemetry-test-plan.jmx
```

### What to click in the left tree (from [acit-3855-IAM-telemetry-test-plan.jmx](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/tests/plans/acit-3855-IAM-telemetry-test-plan.jmx))

1. **Change threads / ramp-up / loops:** Click **`REST-concurrent-requests`** (Thread Group):
   - _Number of Threads_: currently `${__P(threads, 10)}` — replace with a number (e.g., `5`) or change the default (`${__P(threads, 5)}`).
   - _Ramp-up period_: currently `1` second.
   - _Loop Count_: currently `${__P(loops, 1)}` — replace with a number or update the default.
2. **Change Login random ranges:** Click **`HTTP Request - Login Attempts`** -> **Body Data**:
   - `failed_attempts`: `${__Random(0,100,)}` -> change `0,100` to whatever range the instructor asks (e.g., `${__Random(50,500,)}` to prove `max_failed_attempts` updates!).
   - `ip_address`: `${__Random(1,255)}.${__Random(0,255)}...`
   - `status`: `${__jexl3(${__Random(0,1)} == 1 ? 'SUCCESS' : 'FAILURE')}`
3. **Change Access Check random ranges:** Click **`HTTP Request - Access Checks`** -> **Body Data**:
   - `privilege_level`: `${__Random(1,3,)}` (1=User, 2=Manager, 3=Admin) -> change to e.g. `${__Random(1,5,)}` if asked!
   - `resource_path`: `${__V(path_${__Random(1,20)})}` (draws from **`resource_path_list`** element right below the counters).
   - `access_granted`: `${__jexl3(${__Random(0,1)} == 1 ? true : false)}`
4. **Run & inspect:** Click the green **Play** button; check **`Summary Report`** (throughput, error %) and **`View Results Tree`** (individual 201/503 responses). Use the **Clear All (double broom)** icon between runs.

---

## 5. Stop, Start, and Rebuild Any Service

**Your 13 Docker Compose service names** (from [docker-compose.yml](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/docker-compose.yml)):

- **Custom-built services (have Dockerfiles):** `receiver`, `storage`, `storage-worker`, `processing`, `processing-worker`
- **Prebuilt image services:** `db`, `redis`, `redpanda`, `redpanda-console`, `prometheus`, `loki`, `alloy`, `grafana`

```bash
# Check status & healthchecks of all containers
docker compose ps

# Stop / Start / Restart a single service
docker compose stop <service>
docker compose start <service>
docker compose restart <service>

# Rebuild and recreate a custom service (e.g. receiver)
docker compose up -d --build <service>

# Force clean rebuild without Docker layer cache
docker compose build --no-cache <service> && docker compose up -d <service>

# Rebuild and start the entire stack
docker compose up -d --build
```

---

## 6. Show and Filter Logs for Docker Containers

All Python services load `log_conf.yml`, which logs `DEBUG`+ to `stdout` (captured by Docker & Alloy) and `INFO`+ to `app.log`, while quieting `uvicorn`, `uvicorn.access`, and `connexion` to `WARNING` so your application logs stay clean.

```bash
# Stream live logs for all services
docker compose logs -f

# Stream logs for one or more specific services
docker compose logs -f receiver storage-worker

# Show only the last 50 lines, or logs from the last 5 minutes
docker compose logs --tail=50 processing-worker
docker compose logs --since 5m -f storage

# Filter by a specific trace_id across the entire pipeline
docker compose logs receiver storage-worker storage | grep "<trace_id>"

# Filter for errors, warnings, retries, or 503s
docker compose logs -f | grep -iE "ERROR|WARNING|503|unavailable|retry|duplicate"
```

---

## 7. Fault Tolerance & Resilience Talking Points (Lab 10)

Reference: [docs/lab-10-resilience.md](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/docs/lab-10-resilience.md)

### The 5 Core Guarantees You Built

1. **Predictable Startup (No Crash Loops):**
   - `receiver` ([receiver.py](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/receiver/receiver.py)): `start_producer()` retries connecting to Redpanda with exponential backoff (1s -> 2s -> 4s ... capped at 30s) inside the ASGI lifespan.
   - `storage` & `storage-worker`: `init_db()` retries creating tables up to 10 times (2s apart) if MySQL isn't ready; `create_engine(..., pool_pre_ping=True)` discards stale connections automatically.
   - `processing`: non-fatal Redis `ping()` on startup; retries on every `GET /stats`.
2. **Graceful Degraded Mode (HTTP `503 Service Unavailable`, never crashes or 500s):**
   - **Redpanda down** -> `receiver` `send_and_wait()` times out after `5s` (`asyncio.wait_for`), catches `(KafkaError, asyncio.TimeoutError)`, returns **`503`**.
   - **MySQL (`db`) down** -> `storage` catches `(OperationalError, SQLAlchemyError)`, returns **`503`** on `/auth/login`, `/auth/access-check`, `/status`, `/reset`.
   - **Redis down** -> `processing` catches `RedisError`, returns **`503`** on `GET /stats`.
3. **Zero Data Loss (Kafka Buffering + Manual Synchronous Commits):**
   - If `db` or `storage-worker` is stopped, `receiver` **keeps accepting events (201)** and buffers them durably in Redpanda (`redpanda` volume).
   - `storage-worker` ([storage_worker.py](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/storage/storage_worker.py)) sets `enable.auto.commit: False` and calls `consumer.commit(message=msg, asynchronous=False)` **only after** `session.commit()` succeeds.
   - On `OperationalError`, `save_to_db_with_retry()` retries 5 times with exponential backoff (`2, 4, 8, 16, 30s` = ~60s window).
   - Malformed JSON messages are logged and committed so a "poison pill" doesn't stall the consumer forever.
4. **At-Least-Once Delivery + Idempotency (No Duplicates):**
   - Producer enables `enable_idempotence=True`.
   - MySQL enforces `trace_id` as `unique=True` in both `login_event` and `access_check` ([models.py](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/storage/models.py)).
   - If Kafka redelivers a message, `storage-worker` catches `IntegrityError`, logs `"Duplicate trace_id ... Skipping duplicate"`, treats it as success, and commits the offset.
5. **Resilient Processing & Watermarking (No Lost Events Under Concurrency):**
   - `processing-worker` ([worker.py](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/processing/worker.py)) skips the cycle cleanly if `storage` returns 503 or times out (5s timeout).
   - If `redis` is down, `processing-worker` keeps `cached_stats` and watermarks in memory without zeroing them out and persists once Redis returns (Redis also uses AOF `--appendonly yes --appendfsync everysec`).
   - MySQL uses microsecond timestamps `DATETIME(fsp=6)` **plus** an `(recorded_timestamp, id)` tie-breaker (`after` + `last_id`) so concurrent events with identical timestamps are never skipped.

### Outage Matrix (Quick Mental Cheat Sheet)

| If you stop...       | What fails / returns 503?                             | What keeps working?                                                                                   | Recovery behavior                                                                        |
| :------------------- | :---------------------------------------------------- | :---------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| **`redis`**          | `processing` `GET /stats` -> **503**                  | Receiver -> Kafka -> Storage -> MySQL all work normally                                               | `processing` & `processing-worker` auto-reconnect; stats catch up on next 5s poll        |
| **`db`**             | `storage` API -> **503**; `storage-worker` retries DB | `receiver` keeps accepting **201** & buffering in Kafka; `processing` still serves cached Redis stats | Bring `db` back -> `storage-worker` drains Kafka queue -> `processing-worker` catches up |
| **`storage-worker`** | Nothing returns 503                                   | `receiver` buffers in Kafka; `storage` & `processing` serve existing data                             | Start `storage-worker` -> drains buffered lag from Kafka                                 |
| **`redpanda`**       | `receiver` POST endpoints -> **503**                  | `storage` & `processing` serve existing data                                                          | Start `redpanda` -> `receiver` auto-resumes publishing                                   |

> [!CAUTION]
> **Subtle demo tip for stopping `db`:** `storage_worker.py` retries a single message 5 times (`2+4+8+16+30s` = ~60s). If you bring `db` back within ~60s, it drains immediately on its own. If `db` was down longer than 60s and uncommitted messages were polled past in-memory, a quick `docker compose restart storage-worker` immediately rewinds to the broker's last committed offset and drains 100% of them with zero duplicates (thanks to `unique=True` on `trace_id`).

---

## 8. Access & Interact with Swagger UI

Connexion serves Swagger UI automatically at `/ui/` for each OpenAPI YAML spec:

- **Receiver:** `http://localhost:8080/ui/` ([receiver.yaml](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/receiver/receiver.yaml))
  - Click an endpoint (e.g., `POST /auth/login`) -> **Try it out** -> edit JSON body -> **Execute**.
- **Processing:** `http://localhost:8100/ui/` ([processing.yaml](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/processing/processing.yaml))
  - Click `GET /stats` -> **Try it out** -> **Execute**.
- **Storage:** ([storage.yaml](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/storage/storage.yaml))
  - **Important:** `storage` is **intentionally not exposed** on a host port in [docker-compose.yml](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/docker-compose.yml) (internal-only on port `8090` for network isolation, since `POST /reset` is destructive!).
  - **If the instructor asks to open Storage's Swagger UI anyway**, add `ports: ["8090:8090"]` under `storage:` in `docker-compose.yml`, run `docker compose up -d storage`, and open **`http://localhost:8090/ui/`**.

---

## 9. Inspect Kafka Topics with Redpanda Console

1. Open **`http://localhost:8085/`**.
2. Go to **Topics** -> click **`login`** or **`accessChecks`**.
   - **Messages tab:** Inspect raw JSON messages, `trace_id`, partition, offset, and timestamp. You can filter/search by offset or text.
   - **Partitions / Offsets:** Shows start offset vs high watermark (end offset) = total messages in the topic.
3. Go to **Consumer Groups** -> click **`storage_worker_group`**:
   - Shows committed offsets and **lag** per topic (`0` when caught up; grows visibly if you stop `storage-worker` or `db` and send events, then drops back to `0` on recovery).

---

## 10. Inspect Raw Statistics for the Processing Service (Redis)

Your processing service stores its aggregate stats as a single JSON string under key **`stats`** in **Redis** (persisted via Append-Only File in `/data`).

```bash
# Pretty-print the raw JSON stored in Redis
docker compose exec redis redis-cli GET stats | python3 -m json.tool

# List all keys in Redis
docker compose exec redis redis-cli KEYS '*'

# Show Redis AOF persistence config & on-disk AOF files
docker compose exec redis redis-cli INFO persistence | grep aof_enabled
docker compose exec redis ls -la /data/appendonlydir
```

Fields stored in Redis `"stats"`:

- `total_login_events`, `total_access_checks`
- `max_failed_attempts`, `max_privilege_level`
- `latest_login_timestamp`, `last_login_id` (watermark + tie-breaker)
- `latest_access_check_timestamp`, `last_access_check_id` (watermark + tie-breaker)
- `last_updated`

---

## 11. Purge Data from Any Persistent Data Store

### A. Purge MySQL Database

```bash
# Option 1 (easiest — calls storage API's POST /reset to drop & recreate tables):
docker compose exec storage curl -X POST http://storage:8090/reset

# Option 2 (direct MySQL CLI):
docker compose exec db mysql -u skibidi -phelpme events \
  -e "TRUNCATE TABLE login_event; TRUNCATE TABLE access_check;"

# Verify counts are 0:
docker compose exec storage curl http://storage:8090/status
```

### B. Purge Kafka Topics (Redpanda)

- **Via Redpanda Console UI (`http://localhost:8085/`):** Topics -> `login` (and `accessChecks`) -> **Actions** -> **Delete Topic** (or Delete Records).
- **Via CLI (`rpk`):**

  ```bash
  docker compose exec redpanda rpk topic delete login accessChecks
  docker compose exec redpanda rpk topic create login accessChecks
  docker compose restart storage-worker
  ```

  _(Restarting `storage-worker` ensures the consumer re-subscribes cleanly to the recreated topics.)_

### C. Purge Processing Statistics (Redis)

```bash
docker compose exec redis redis-cli DEL stats
docker compose restart processing-worker
```

> [!IMPORTANT]
> **Always run `docker compose restart processing-worker` right after `redis-cli DEL stats`!**
> Because `processing-worker` holds `cached_stats` in memory (for resilience during Redis outages), deleting the Redis key alone will cause the worker to write its old in-memory totals back to Redis on the next new event. Restarting `processing-worker` resets `cached_stats` and re-initializes Redis `"stats"` to all zeros.

### D. Full Clean-Slate Reset (All 3 Stores Together)

Run in this exact order so nothing replays stale data:

```bash
docker compose stop storage-worker processing-worker
docker compose exec redpanda rpk topic delete login accessChecks
docker compose exec redpanda rpk topic create login accessChecks
docker compose exec storage curl -X POST http://storage:8090/reset
docker compose exec redis redis-cli DEL stats
docker compose start storage-worker processing-worker
```

---

## 12. Monitoring Setup (Prometheus, Alloy, Loki, Grafana)

### How the Observability Stack Works

1. **Prometheus (`http://localhost:9090/`):**
   - Pull-based time-series database configured in [prometheus/prometheus.yml](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/prometheus/prometheus.yml).
   - Scrapes every **`5s`** from job **`redpanda`** at target **`redpanda:9644`** (Redpanda's built-in Prometheus metrics endpoint).
   - **To show during defense:** Open `http://localhost:9090/targets` -> show `redpanda` target is **`UP`**.
2. **Grafana Alloy (`http://localhost:12345/`):**
   - Collector configured in [prometheus/config.alloy](file:///mnt/mmc-SR128_0x2b0935f3-part1/University%20Classes/BCIT/BCIT_term_4/ACIT_3855_service_based_architecture/courseProject/prometheus/config.alloy).
   - Mounts `/var/run/docker.sock:ro` to auto-discover all running Docker containers (`discovery.docker`).
   - Relabels Docker metadata into two clean labels (`discovery.relabel`):
     - `container` (container name with leading `/` stripped)
     - `service` (from `com.docker.compose.service`, e.g., `receiver`, `storage`, `storage-worker`, `processing`, `processing-worker`)
   - Tails container stdout/stderr (`loki.source.docker`) and pushes them to `http://loki:3100/loki/api/v1/push` (`loki.write`).
3. **Loki (`http://localhost:3100/`):**
   - Lightweight log aggregation database. Only indexes **labels** (`service`, `container`), not the full message text, keeping overhead low. Queried with **LogQL**.
4. **Grafana (`http://localhost:3000/`, `admin` / `password`):**
   - Persists dashboards & data sources in the `grafana-storage` Docker volume.
   - Installs the Infinity plugin via `GF_INSTALL_PLUGINS=yesoreyeram-infinity-datasource`.
   - Configured with **4 Data Sources** (check under **Connections -> Data sources**):
     1. **MySQL** -> `db:3306`, database `events`, user `skibidi`, password `helpme`
     2. **Infinity** -> queries live JSON from `http://processing:8100/stats`
     3. **Prometheus** -> `http://prometheus:9090`
     4. **Loki** -> `http://loki:3100`

### Explaining Your Grafana Dashboard Values

During your demo, show **end-to-end consistency** across the dashboard panels:

- **MySQL panels (Stat):** Row counts directly from `SELECT COUNT(id) FROM events.login_event` and `events.access_check`.
- **Processing panels (Infinity Stat):** Cumulative `total_login_events`, `total_access_checks`, `max_failed_attempts`, `max_privilege_level` fetched from `http://processing:8100/stats`.
- **Kafka queue panels (Prometheus Stat / Time series):** Message counts computed via PromQL:

  ```promql
  sum(vectorized_cluster_partition_end_offset{topic="login"}) - sum(vectorized_cluster_partition_start_offset{topic="login"})
  ```

  _(and similarly for `topic="accessChecks"`, or summed across topics)._
- **Consistency check to point out:** After running JMeter (`threads × loops`), **Kafka topic count = MySQL row count = Processing `total_*` count** (within the 5-second `POLL_INTERVAL` / Prometheus `scrape_interval`), and the max values match the random ranges you sent.

---

## 13. Using the Log Panels on Grafana (Loki / LogQL)

Your Grafana dashboard uses the **Loki** data source (fed by Alloy) so you can view and filter live container logs without touching a terminal.

### What to Demonstrate

1. **Trace a single event by `trace_id`:**
   - Send one event (or grab a `trace_id` from Receiver logs or Redpanda Console).
   - Type/paste that `trace_id` into your dashboard's search/textbox variable (or run it in **Explore -> Loki**):

     ```logql
     {service=~"receiver|storage-worker|storage"} |= "<trace_id>"
     ```

   - Show the event flowing from `receiver` ("Received 'login' event...") -> `storage-worker` ("Stored event 'login' from Kafka...")!
2. **Spot fault tolerance / outages live:**
   - Stop `db` or `redis` or `redpanda`, trigger requests, and filter logs for warnings/errors/retries:

     ```logql
     {service=~"receiver|storage|storage-worker|processing|processing-worker"} |~ "(?i)WARNING|ERROR|503|unavailable|retry|degraded|duplicate"
     ```

3. **Filter by a single service:**

   ```logql
   {service="storage-worker"}
   ```

---

## 14. 2-Minute Pre-Defense Sanity Checklist

Before walking into your presentation, run these 4 checks so there are zero surprises:

1. `docker compose up -d && docker compose ps` — verify all containers are **Up (healthy)**.
2. Open tabs ready to go:
   - Grafana: `http://localhost:3000/` (verify all 4 data sources & panels load, log panels show recent logs)
   - Redpanda Console: `http://localhost:8085/`
   - Prometheus Targets: `http://localhost:9090/targets` (verify `redpanda` is `UP`)
   - Receiver Swagger UI: `http://localhost:8080/ui/`
   - Processing Swagger UI: `http://localhost:8100/ui/`
3. Test one quick JMeter CLI run (`./run_jmeter.sh 2 1`) and confirm Grafana updates within ~5–10 seconds.
4. Make sure `jmeter` launches cleanly from your terminal so GUI mode won't stall if asked.
