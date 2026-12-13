# Lecture 48: Idempotency

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers **idempotency** — the property of a request being repeatable without changing backend state or causing trouble. After covering kernel sockets, TCP buffering, and thread execution patterns, this lecture focuses on what happens when a request is retried: how do you avoid executing the same request twice? It walks through why retries happen (client timeouts, layer-7 proxy retries, browser prefetch/refresh), why duplicates are merely annoying for comments but catastrophic for payments, and two implementation approaches: (1) Idempotency-Key header + server-side lookup table, and (2) upsert (insert-or-update via unique constraint). It also covers the GET vs POST distinction: GET is naturally idempotent (safe to retry/cache) while POST mutates state and requires explicit idempotency design. The golden rule: never use GET to write to the backend, because browsers and CDNs treat GET as freely retryable.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. What is idempotency? (repeatable without changing backend state) | ✅ Documented | Unit 1 |
> | 2. Why is idempotency critical? (retries create duplicates; comments=annoying, payments=catastrophic) | ✅ Documented | Unit 1 |
> | 3. How do you implement idempotency? (Idempotency-Key + lookup, or upsert) | ✅ Documented | Unit 1 |
> | 4. GET vs POST idempotency? (GET naturally safe; POST mutates and needs explicit design) | ✅ Documented | Unit 1 |
> | 5. Why do browsers/proxies retry GET freely? (GET is "safe" per HTTP spec; CDNs cache; proxies retry on 5xx) | ✅ Documented | Unit 1 |
>
> | Unit | Content |
> |---|---|
> | **1** | **Idempotency** — definition, why critical, implementation approaches, GET vs POST, browser/proxy retry behavior |

---

## Unit 1 — Idempotency

### Direct Answer

**Idempotency** is the property of a request where executing it once or N times produces the **exact same backend state** — no additional side effects, no duplicate rows, no "trouble." The first call mutates state; subsequent identical calls are recognized and either ignored or return the same cached result without mutating state again.

Retries happen constantly: client timeouts lose the response and the client resends; layer-7 proxies retry on 5xx/timeout without the client knowing; browsers prefetch and refresh GET requests. Without idempotency, a retried POST /comment creates duplicate comments — annoying. A retried POST /charge $100 charges the customer twice — catastrophic.

Two implementation approaches:
1. **Idempotency-Key + lookup table** — Client sends a unique key (UUID) in a request header; server checks if the key was already processed before executing; stores key + result after first execution; returns cached result on retry.
2. **Upsert (insert-or-update)** — Design the mutation as `INSERT ... ON CONFLICT DO NOTHING/UPDATE` using a unique constraint on the key; the database handles deduplication natively.

**GET vs POST:** GET is naturally idempotent (read-only, side-effect free) — browsers, CDNs, and proxies freely retry and cache it. POST mutates state and is **not** idempotent by default — it requires explicit design (Idempotency-Key or upsert). The golden rule: never use GET to write to the backend.

---

### Chunk 1 — What idempotency means

**Core definition:** An operation is idempotent if applying it once or N times yields the same backend state.

```
Request 1:  POST /comment "hello"   → INSERT INTO comments ... → row #1 created
Request 2:  POST /comment "hello"   → (idempotent) → no new row, return same result
Request 3:  POST /comment "hello"   → (idempotent) → no new row, return same result
```

**Without idempotency:**
```
Request 1:  POST /comment "hello"   → INSERT → row #1
Request 2:  POST /comment "hello"   → INSERT → row #2  (duplicate!)
Request 3:  POST /comment "hello"   → INSERT → row #3  (duplicate!)
```

**The key insight:** Idempotency is not about preventing retries — retries will happen due to network issues, timeouts, and proxy behavior. Idempotency is about making retries **harmless**: the backend detects the duplicate and does not apply the mutation a second time.

**What it does:** Defines the safety contract — same request, same state outcome, regardless of how many times it arrives.

---

### Chunk 2 — Why idempotency is critical

**Retries are inevitable:**
1. **Client timeout:** Client sends POST → server processes → response/Ack lost in network → client times out → client retries → server receives the same request again
2. **Layer-7 proxy retry:** Nginx/Envoy retries on 5xx or connection reset transparently, without client knowledge
3. **Browser refresh/prefetch:** User clicks back/forward, refreshes, or hovers — GET requests resend silently

**Impact spectrum:**

| Domain | Duplicate effect | Severity |
|--------|-----------------|----------|
| POST /comment | Duplicate comment row | Annoying, bad UX |
| POST /like | Duplicate like entry | Minor data corruption |
| POST /charge $100 | Customer charged twice | Financial loss, disputes, compliance |
| POST /transfer | Money sent twice | Catastrophic |

**The transcript's examples:**
- Comment: "That's not so bad if it's a post comment... you're going to end up with a new row."
- Payment: "Imagine this is a payment thing twice. No, sir, I'm not going to pay twice."

**What it does:** Idempotency is critical because retries are unavoidable infrastructure behavior, and the cost of duplicate mutations scales with the business impact of the operation.

---

### Chunk 3 — How to implement idempotency

**Approach 1: Idempotency-Key + lookup table**

```
Client generates UUID: uuid-550e8400
Client sends: POST /comment with header Idempotency-Key: uuid-550e8400
```

Server flow:
```
Receive request → Extract Idempotency-Key → LOOKUP key in idempotency store
    │
    ├─ KEY NOT FOUND (first time) ──► Execute mutation ──► Store key + result ──► Return result
    │
    └─ KEY FOUND (retry) ───────────► Return cached result ──► NO mutation executed
```

**Storage:** Persistent idempotency table (database or Redis), not in-memory, so it survives restarts.
```
idempotency_keys: key, result, created_at, expires_at
```

**TTL:** Keys expire after a window (e.g., 24 hours) so the table doesn't grow forever.

**Approach 2: Upsert (insert-or-update)**

Design the mutation with a unique constraint on the idempotency key:
```sql
INSERT INTO comments (user_id, text, idempotency_key)
VALUES (1, 'hello', 'uuid-550e8400')
ON CONFLICT (idempotency_key) DO NOTHING;
```

- First insert: row created.
- Retry with same key: conflict detected, no new row, no error.

**Trade-offs:**

| Approach | Where deduplication lives | Server logic | DB schema needed |
|----------|-------------------------|--------------|------------------|
| Idempotency-Key + lookup | Application code | Explicit check before execute | Idempotency keys table |
| Upsert | Database | Minimal (let DB handle conflict) | Unique constraint on key column |

**What it does:** Both approaches ensure that a retried request with the same key does not apply the mutation twice. Approach 1 is more flexible (can return cached results); Approach 2 is simpler at the application level but requires DB support for unique constraints and conflict resolution.

---

### Chunk 4 — GET vs POST idempotency

**GET is naturally idempotent (safe):**
```
GET /profile    GET /profile    GET /profile
   │              │              │
   ▼              ▼              ▼
Read data    Read data    Read data
   │              │              │
   ▼              ▼              ▼
No change    No change    No change
```

Reading a resource N times produces the same result and changes nothing. GET is "safe" per HTTP spec.

**POST is not idempotent by default:**
```
POST /charge $100   POST /charge $100   POST /charge $100
   │                     │                     │
   ▼                     ▼                     ▼
Debit $100          Debit $100          Debit $100
Balance: -$100      Balance: -$200      Balance: -$300
```

Each POST mutates state. Without Idempotency-Key or upsert, retries multiply the effect.

**The golden rule:** Never use GET to mutate backend state.
- `GET /log?event=purchase` → browser prefetch, CDN retry, refresh → fake/duplicate purchase logs
- Logs via GET are acceptable only if you don't rely on them as a source of truth.

**What it does:** GET is safe to retry by design; POST must be made idempotent explicitly. Using GET for writes breaks the idempotency contract because infrastructure will retry it freely.

---

### Chunk 5 — Why browsers and proxies retry GET freely

**1. HTTP spec marks GET as "safe"**
RFC 9110 defines GET as a safe method — intended only for retrieval, no state change. Clients are permitted to repeat GET without fear of side effects.

**2. Browser behavior**
| Behavior | What happens | User prompted? |
|----------|-------------|----------------|
| Link hover / prefetch | Browser silently GETs the destination to preload | No |
| Back/forward navigation | Re-sends GET | No |
| Refresh / reload | Re-sends GET | No |

None of these prompt the user because GET is assumed harmless.

**3. CDN behavior (Cloudflare, Fastly)**
CDNs cache GET responses by URL. On origin 5xx or timeout, the CDN edge may retry GET to origin or serve stale cache — transparently to the client.

**4. Reverse proxy behavior**
Layer-7 proxies (Nginx, Envoy, HAProxy) automatically retry idempotent methods (GET, HEAD, PUT, DELETE) on transient failures (timeout, connection reset, 5xx). They do **not** retry POST by default because it's not safe.

**5. Consequence of using GET for writes**
```
User hovers over "Buy" link → GET /purchase?id=123 → fake purchase logged
CDN retries on origin blip → GET /purchase?id=123 → duplicate purchase logged
User refreshes page → GET /purchase?id=123 → triple purchase logged
```

**What it does:** Browsers, CDNs, and proxies treat GET as freely retryable because the HTTP spec promises it's safe. This is exactly why you must never use GET to write to the backend — the infrastructure will retry it without asking, creating duplicates you cannot control.

---

### Assembly Order — Lecture 48 Complete

1. **Chunk 1** — Idempotency definition: same request N times = same backend state; retries are inevitable, must be harmless.
2. **Chunk 2** — Why critical: comments = annoying duplicates; payments = financial catastrophe; retries come from timeouts, proxies, browsers.
3. **Chunk 3** — Implementation: Idempotency-Key + lookup table (app checks key, stores result) or upsert (DB `ON CONFLICT DO NOTHING`).
4. **Chunk 4** — GET vs POST: GET naturally idempotent (safe to retry); POST mutates state and needs explicit idempotency design.
5. **Chunk 5** — Browser/proxy retry: GET is "safe" per HTTP spec; browsers prefetch/refresh, CDNs cache, proxies retry on 5xx — never use GET for writes.

**The pattern in summary:**

| Aspect | Behavior |
|--------|----------|
| Idempotent request | Executed once or N times → same backend state |
| Idempotency-Key | Client-sent UUID header; server checks before executing |
| Lookup table | Server stores key + result; returns cached result on retry |
| Upsert | `INSERT ... ON CONFLICT DO NOTHING` — DB deduplicates |
| GET | Naturally idempotent; browsers/CDNs/proxies retry freely |
| POST | Not idempotent by default; requires Idempotency-Key or upsert |
| Golden rule | Never use GET to mutate backend state |

**When to use:** Any mutating endpoint (POST, PUT, DELETE) where retries can occur — especially financial, inventory, and write-heavy operations.

**Limitation:** Requires client cooperation (sending unique keys) or DB schema support (unique constraints); idempotency keys need TTL cleanup to prevent unbounded table growth.

*Status: Complete*
