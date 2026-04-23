# EC2 Design

Due Date: April 15, 2026 → April 23, 2026
Status: In progress

---

## Functional Requirements

**Core Requirements**

- user can create/start/stop/terminate/list instances
    - instance list includes: instance_id, instance_type, state (pending, running, rebooting, stopping, stopped, terminated), health_status, launch time
    - lifecycle control: create, start, stop, terminate, reboot
- state transitions: requested → provisioning → running → stopping → stopped → terminated
    - reboot: running → rebooting → running (billing does not pause; instance remains reserved)
- there are several instance types: CPU, memory, price defined per type
- billing is usage-based
    - billing starts: when instance enters RUNNING
    - billing stops: when instance enters STOPPED or TERMINATED
    - billing occurs monthly, and you are charged at the end of each month based on your actual usage
- handling payment failure: user is notified

**Below the line (out of scope)**

- user can select availability zone
- user can set public ip and dns
- user can set saving plans, security group name

## Non-Functional Requirements

**Core Requirements**

- scalability: system manager can add server easily
- availability > consistency
    - instance state may be briefly stale

**Below the line (out of scope)**

- failure handling
- security isolation
- billing precision

## Core Entities

- **User**: user_id, email, payment_method_id, billing_anchor_day, billing_method, created_at
- **PaymentMethod**: payment_method_id, user_id, provider_token, last_four, created_at
    - last_four is for displaying part of a card number
- **InstanceType**: type_id, cpu_cores, memory_gb, price_per_hour
- **Instance**: instance_id, user_id, instance_type_id, state (requested | provisioning | running | rebooting | stopping | stopped | terminated), health_status, launched_at, stopped_at, host_id
    - stopping vs stopped. stopping is waiting for confirmation
    - Billing → ends when stopped, not stopping
- **Host**: host_id, capacity_cpu, capacity_memory_gb, available_cpu, available_memory_gb, status
- **StateTransitionEvent**: event_id, instance_id, from_state, to_state, transitioned_at, reason

Billing

- **BillingRecord**: record_id, parent_record_id, instance_id, user_id, price_per_hour, started_at, ended_at, amount_due, payment_event_id
- **PaymentEvent**: event_id, user_id, billing_period_start, billing_period_end, total_amount, status (success | failed | pending), attempted_at, notified_at

## API or System Interface

User see instance list

- GET /instances
- GET /instances/{instance_id}

User create instance

- POST /instances
    - { “instance_type_id”: “t2.micro” }

User start, stop, reboot, terminate instance

- start, stop, reboot, terminate are commands/actions. not state assignments
- POST /instances/{instance_id}/start
- POST /instances/{instance_id}/stop
- POST /instances/{instance_id}/reboot
- DELETE /instances/{instance_id} # terminate

User see instance types

- GET /instance-types

Billing

- GET /billing/records
- GET /billing/payments
- GET /billing/payments/{event_id}

Payment Method

- POST /users/payment-method # add payment method
- GET /users/payment-method # get current payment method
- PUT /users/payment-method # update payment method
- DELETE /users/payment-method # remove payment method

---

## High Level Design

![High Level Architecture](EC2%20Design/high-level-architecture.svg)

```yaml
State transitions are triggered from multiple sources:

  ┌─────────────────────────────────────────────┬────────────────────────┐
  │                   Source                    │       Transition       │
  ├─────────────────────────────────────────────┼────────────────────────┤
  │ User command (POST /stop)                   │ running → stopping     │
  ├─────────────────────────────────────────────┼────────────────────────┤
  │ User command (POST /reboot)                 │ running → rebooting    │
  ├─────────────────────────────────────────────┼────────────────────────┤
  │ Provisioner (VM started on host)            │ provisioning → running │
  ├─────────────────────────────────────────────┼────────────────────────┤
  │ Host agent heartbeat (VM died unexpectedly) │ running → stopping     │
  ├─────────────────────────────────────────────┼────────────────────────┤
  │ Host agent (stop confirmed)                 │ stopping → stopped     │
  ├─────────────────────────────────────────────┼────────────────────────┤
  │ Host agent (reboot confirmed)               │ rebooting → running    │
  └─────────────────────────────────────────────┴────────────────────────┘
```

### (1) How User can create/terminate instance - User Interface API

**Challenges**

- prevent invalid state transition (e.g. provisioning → stopping (skip running) )
- state transition must be idempotent
    - state transition must be atomic: succeed → move to next state, fail → stay at current state
- pick the appropriate host for running vm

![Instance Service Flow](EC2%20Design/instance-service-flow.svg)

- Instance Service
    - POST /instances, POST /instances/{id}/stop, start, …
    - Returns 202 Accepted immediately — command received, not yet applied
    - Client polls for state change
- State Machine Service
    - Centrally enforces valid transitions: requested → provisioning → running → stopping → stopped → terminated, running → rebooting → running
    - CAS (Compare-And-Swap)
- Provisioner / Scheduler
    - Scheduler: bin-packing to pick best host, reserves resources
    - Provisioner: instructs host agent to start VM
    - emit state transition events
        - provisioning → running
        - stopping → stopped

### (2) How can I make the user pay only for their usage of computing resources - Billing API

**Challenges**

- user should pay only for their usage of computing resource (hour based)
- Billing occurs monthly, and user is charged at the end of each month based on actual usage

open/close billing records when the instance state changes

![Billing Record Lifecycle](EC2%20Design/billing-record-lifecycle.svg)

cron job for bill calculation

![Billing Job Flow](EC2%20Design/billing-job-flow.svg)

```yaml
  Core Flow (3 stages)

[1] Usage Tracking        [2] Bill Calculation       [3] Payment
  State transitions    →    Periodic billing job   →   Payment Service
  open/close records        aggregate + compute         charge + notify
```

- Billing Service : open/close billing record
- Billing Job
    - split billing record: Each billing record should contain one month’s worth of billing details.
    - calculate total_amount billing from aggregated closed records

---

# Potential Deep Dives

## (1) Design DB Schema

```yaml
  Users & Payment

  User
  ─────────────────────────────────────
  user_id              UUID        PK
  email                VARCHAR     UNIQUE NOT NULL
  payment_method_id    UUID        FK → PaymentMethod
  billing_anchor_day   INT         NOT NULL  -- 1-28
  billing_method       ENUM        NOT NULL  -- postpaid
  created_at           TIMESTAMP   NOT NULL

  PaymentMethod
  ─────────────────────────────────────
  payment_method_id    UUID        PK
  user_id              UUID        FK → User
  provider_token       VARCHAR     NOT NULL  -- stripe token etc
  last_four            CHAR(4)
  created_at           TIMESTAMP   NOT NULL

  ---
  Instance & Host

  InstanceType
  ─────────────────────────────────────
  type_id              VARCHAR     PK   -- e.g. "t2.micro"
  cpu_cores            INT         NOT NULL
  memory_gb            DECIMAL     NOT NULL
  price_per_hour       DECIMAL     NOT NULL

  Host
  ─────────────────────────────────────
  host_id              UUID        PK
  capacity_cpu         INT         NOT NULL
  capacity_memory_gb   DECIMAL     NOT NULL
  available_cpu        INT         NOT NULL
  available_memory_gb  DECIMAL     NOT NULL
  status               ENUM        NOT NULL  -- active | suspect | inactive

  Instance
  ─────────────────────────────────────
  instance_id          UUID        PK
  user_id              UUID        FK → User
  instance_type_id     VARCHAR     FK → InstanceType
  host_id              UUID        FK → Host  NULLABLE  -- null until provisioned
  state                ENUM        NOT NULL
    -- requested | provisioning | running | rebooting | stopping | stopped | terminated
  health_status        ENUM        NOT NULL  -- healthy | unhealthy | unknown
  launched_at          TIMESTAMP   NULLABLE
  stopped_at           TIMESTAMP   NULLABLE

  StateTransitionEvent
  ─────────────────────────────────────
  event_id             UUID        PK
  instance_id          UUID        FK → Instance
  from_state           ENUM        NOT NULL
  to_state             ENUM        NOT NULL
  transitioned_at      TIMESTAMP   NOT NULL
  reason               VARCHAR

  ---
  Billing

  BillingRecord
  ─────────────────────────────────────
  record_id            UUID        PK
  parent_record_id     UUID        FK → BillingRecord  NULLABLE  -- previous period's record
  instance_id          UUID        FK → Instance
  user_id              UUID        FK → User
  price_per_hour       DECIMAL     NOT NULL    -- snapshotted at started_at
  started_at           TIMESTAMP   NOT NULL    -- entered RUNNING (or prev period_end)
  ended_at             TIMESTAMP   NULLABLE    -- entered STOPPED/TERMINATED, or period_end
  amount_due           DECIMAL     NULLABLE    -- null until closed by billing job
  payment_event_id     UUID        FK → PaymentEvent  NULLABLE  -- null until billed

  PaymentEvent
  ─────────────────────────────────────
  event_id             UUID        PK
  user_id              UUID        FK → User
  billing_period_start TIMESTAMP   NOT NULL
  billing_period_end   TIMESTAMP   NOT NULL
  total_amount         DECIMAL     NOT NULL
  status               ENUM        NOT NULL  -- pending | success | failed
  attempted_at         TIMESTAMP   NOT NULL
  notified_at          TIMESTAMP   NULLABLE  -- null until notification sent

  ---
  Relationships

  User ──────────────< Instance
  User ──────────────< BillingRecord
  User ──────────────< PaymentEvent
  User ──────────── PaymentMethod

  Instance >────────── InstanceType
  Instance >────────── Host
  Instance ──────────< StateTransitionEvent
  Instance ──────────< BillingRecord

  StateTransitionEvent ──triggers──► BillingRecord (open/close)
  BillingRecord        >───────────── PaymentEvent (many records → one event)
  BillingRecord        ○───────────── BillingRecord (parent chain for long-running)

  ---
  Key Indexes

  -- Instance queries
  CREATE INDEX ON instance (user_id, state);           -- list user's instances
  CREATE INDEX ON instance (host_id);                  -- host → VMs lookup

  -- Billing job
  CREATE INDEX ON billing_record (user_id, started_at, payment_event_id);
  CREATE INDEX ON billing_record (payment_event_id);

  CREATE INDEX ON payment_event (user_id, status, attempted_at);

  -- State audit
  CREATE INDEX ON state_transition_event (instance_id, transitioned_at);

  -- Provisioner timeout watcher
  CREATE INDEX ON instance (state, launched_at)
    WHERE state = 'provisioning';                      -- find stuck instances
```

## (2) How can you charge users based on their monthly usage?

The key challenge is tracking **which portion of a BillingRecord has already been billed** when an instance runs across multiple billing periods. Two approaches:

---

### Option A: Proactive Split

Close and open a new BillingRecord atomically at the billing anchor day. Each record is bounded to exactly one billing period.

#### BillingRecord Lifecycle

**Open (provisioning → running):**

```sql
INSERT BillingRecord (
  parent_record_id = null,
  started_at       = transitioned_at,
  ended_at         = null,
  payment_event_id = null
)
```

**Close (running → stopped | terminated):**

```sql
UPDATE BillingRecord
  SET ended_at = transitioned_at
WHERE instance_id = ? AND ended_at IS NULL
```

**Split at billing anchor day (instance still running):**

```sql
BEGIN;

  -- Close current period's record
  UPDATE billing_record
    SET ended_at   = :period_end,
        amount_due = CEIL(EXTRACT(EPOCH FROM (:period_end - started_at)) / 3600.0) * price_per_hour
  WHERE record_id = :open_record_id
    AND ended_at IS NULL;

  -- Open next period's record (no gap)
  INSERT INTO billing_record
    (parent_record_id, instance_id, user_id, price_per_hour, started_at)
  VALUES
    (:open_record_id, :instance_id, :user_id, :price_per_hour, :period_end)
  ON CONFLICT (instance_id, started_at) DO NOTHING;  -- idempotency guard

COMMIT;
```

#### Billing Job

The job must be idempotent — it may crash and restart. Track each run with a `billing_job_run` table:

```
billing_job_run
─────────────────────────────────────
user_id        UUID
period_end     TIMESTAMP
status         ENUM  -- pending | done
PRIMARY KEY (user_id, period_end)
```

Job flow:
1. Claim the run: `INSERT INTO billing_job_run ... ON CONFLICT DO NOTHING`
2. Find all open BillingRecords for the user: `WHERE user_id = :user_id AND ended_at IS NULL`
3. Split each record atomically (transaction above)
4. Aggregate all closed records in the period → calculate `total_amount`
5. INSERT PaymentEvent → call Payment Service
6. Mark run as `done`

On crash and restart: skip `(user_id, period_end)` pairs already marked `done`.

#### Charged Duration Query

Each record is bounded to one period, so the formula is simple:

```sql
SELECT
  r.record_id,
  r.price_per_hour,
  r.started_at                              AS charge_from,
  COALESCE(r.ended_at, :period_end)         AS charge_to
FROM billing_record r
WHERE r.user_id    = :user_id
  AND r.started_at >= :period_start
  AND r.started_at <  :period_end
  AND r.payment_event_id IS NULL
```

```
amount = CEIL((charge_to - charge_from).hours) * price_per_hour
total  = SUM(amount) across all records
```

#### Full Timeline Example

```
Mar 1  10:00  instance starts               → open  Record A (started=Mar1)
Mar 15 00:00  billing anchor day            → close Record A (ended=Mar15, billed)
                                            → open  Record B (started=Mar15, parent=A)
Mar 20 14:00  user stops instance           → close Record B (ended=Mar20)
Mar 22 09:00  user restarts instance        → open  Record C (started=Mar22, parent=B)
Apr 15 00:00  billing anchor day            → close Record C (ended=Apr15, billed)
                                            → open  Record D (started=Apr15, parent=C)

Chain: A → B → C → D   (parent_record_id links)

Mar PaymentEvent covers: Record A (Mar1→Mar15)
Apr PaymentEvent covers: Record B (Mar15→Mar20) + Record C (Mar22→Apr15)
```

---

### Option B: Lazy Split (no record splitting)

Never split records. Instead, add a `billed_through` cursor to each BillingRecord to track how far it has been billed. The billing query caps the duration at `period_end`.

#### Schema Change

Replace `payment_event_id` on `BillingRecord` with `billed_through`. `parent_record_id` is also not needed.

```
BillingRecord
─────────────────────────────────────
...
billed_through   TIMESTAMP  NULLABLE   -- null = never billed; advances each billing cycle
```

#### BillingRecord Lifecycle

**Open and Close** — same as Option A. No split step.

#### Charged Duration Query

```sql
SELECT
  r.record_id,
  r.price_per_hour,
  COALESCE(r.billed_through, r.started_at)        AS charge_from,
  LEAST(COALESCE(r.ended_at, NOW()), :period_end)  AS charge_to
FROM billing_record r
WHERE r.user_id = :user_id
  AND (r.billed_through IS NULL OR r.billed_through < :period_end)
  AND (r.ended_at IS NULL OR r.ended_at > COALESCE(r.billed_through, r.started_at))
```

After charging, advance the cursor:

```sql
UPDATE billing_record
  SET billed_through = :period_end
WHERE record_id = :record_id
```

#### Full Timeline Example

```
Mar 1  10:00  instance starts     → open  Record A (started=Mar1, billed_through=null)
Mar 15 00:00  billing job runs    → charges Mar1→Mar15
                                     UPDATE billed_through = Mar15 on Record A
Mar 20 14:00  user stops instance → Record A closed (ended_at=Mar20)
Mar 22 09:00  user restarts       → open  Record B (started=Mar22, billed_through=null)
Apr 15 00:00  billing job runs    → charges Record A: Mar15→Mar20 (closed, unbilled portion)
                                  → charges Record B: Mar22→Apr15 (still running)
                                     UPDATE billed_through = Apr15 on Record B

Apr PaymentEvent covers: Record A (Mar15→Mar20) + Record B (Mar22→Apr15)
```

No splits. No parent chain.

---

### PaymentEvent Lifecycle (same for both options)

```
Billing Job:
  1. Aggregate all BillingRecords for user in period → total_amount
  2. INSERT PaymentEvent (status = pending)
  3. Call Payment Service

  success:
    UPDATE PaymentEvent SET status = 'success'

  failure:
    UPDATE PaymentEvent SET status = 'failed'
    → Notification Service sends email
         UPDATE PaymentEvent SET notified_at = now()
```

---

### Comparison

| | Option A (Proactive Split) | Option B (Lazy Split) |
|---|---|---|
| Record per billing period | Yes (explicit boundary) | No (one record, cursor advances) |
| Schema field to track billing | `payment_event_id` | `billed_through` |
| `parent_record_id` needed | Yes (chains split records) | No |
| Billing job complexity | High (split + job tracking table) | Low |
| Query complexity | Simple (each record is one period) | Slightly more complex (boundary capping) |
| Crash risk | Present (mitigated by tx + job table) | Low (`billed_through` update is idempotent) |

**Choose Option A** if you need per-period audit records or support per-period dispute resolution.
**Choose Option B** if you want simpler job logic and fewer records in the DB.

## (3) Provisioner Failure: Resource Leak

- Scheduler: reserved 2 CPU, 4GB on Host A ✓
- Provisioner: sent start command to Host A agent… timeout ✗

Now Host A’s resources are reserved but no VM is running. Host A capacity is leaked until fixed.

Provisioner:

1. Send start command to host agent
2. Set a deadline (e.g., 5 minutes)
3. If host agent confirms within deadline → emit provisioning → running
4. If deadline exceeded:
    1. Release capacity on Host A (`UPDATE hosts SET available_cpu += ...`)
    2. Set instance state back to requested
    3. Re-publish ProvisionRequest to Kafka

provisions table:

- instance_id, host_id, reserved_at, deadline_at, status
- A background job scans for rows where `deadline_at < now AND status = 'pending'` and triggers rollback

## (4) Provisioner Failure: Ghost VM

- Provisioner → “start VM” → Host Agent ✓ (VM started)
- Provisioner ← confirmation ← Host Agent ✗ (lost / provisioner crashed)

→ Ghost VM: VM is actually running but system doesn’t know it

Solution

- Host agent publishes to Kafka (not direct response to Provisioner)
    - Host agent emits `vm.started { instance_id, host_id }` to Kafka
    - State Machine consumes it → updates state to running
    - Survives Provisioner crash — event is durable
- Heartbeat / Reconciliation (safety net)
    - Host agent periodically publishes all running VMs
    - Reconciliation job compares: DB says running vs Host reports running
    - Ghost VM (host has, DB missing) → claim it, set state = running
    - Dead VM (DB has, host missing) → trigger stopping → stopped