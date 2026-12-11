# Lecture 44: Single Listener, Acceptor and Multiple Readers Thread Execution Pattern

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers the **single listener, single acceptor, multiple readers execution pattern** — one process acts as both listener and acceptor (infinite `accept()` loop), then hands accepted connections off to multiple pre-spawned reader threads (typically matching CPU core count). It walks through how the acceptor does only accepting while reader threads do the reading/writing, and the key problem: no true load balancing because the acceptor assigns connections without knowing their cost (a greedy HTTP/2 connection pins one thread while simple HTTP/1.1 connections leave others idle).
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. What is the single listener, single acceptor, multiple readers pattern? | ✅ Documented | Unit 1 |
> | 2. How does it work? (acceptor hands off, readers read) | ✅ Documented | Unit 1 |
> | 3. What's the problem? (uneven load distribution, no true load balancing) | ✅ Documented | Unit 1 |
>
> | Unit | Content |
> |---|---|
> | **1** | **Single listener, single acceptor, multiple readers** — one process listens+accepts, N reader threads read/write, uneven load problem |

---

## Unit 1 — Single Listener, Single Acceptor, Multiple Readers Thread Execution Pattern

### Direct Answer

In this pattern, a **single process** acts as both the **listener** (`socket()`, `bind()`, `listen()`) and the **acceptor** (infinite `accept()` loop). The moment `accept()` returns a connected socket fd, the acceptor hands it off to one of **multiple pre-spawned reader threads** (typically matching the number of CPU cores). The acceptor does **not** read or write data — it only accepts connections and passes them to reader threads. The problem: the acceptor assigns connections without knowing their cost, so one reader thread can get pinned by a greedy HTTP/2 connection while other threads sit idle handling simple HTTP/1.1 requests — there's no true load balancing by workload cost.

---

### Chunk 1 — Single listener + single acceptor (one process does both)

**The listener** creates the socket (`socket()`), binds it to an address/port (`bind()`), and marks it as passive (`listen()`). It holds the listening socket fd (e.g., fd=3).

**The acceptor** calls `accept()` on that listening socket fd in an **infinite loop**: accept, accept, accept... Each call pulls a completed connection from the kernel's accept queue and returns a new connected socket fd (e.g., fd=4, fd=5, fd=6...).

**The key point:** In this pattern, the **same process** is both listener and acceptor. There's no separate listener thread and separate acceptor thread — one process owns both roles.

```
┌─────────────────────────────────────┐
│   Single Process                    │
│  ┌─────────────────────────────┐    │
│  │  Listener + Acceptor        │    │
│  │  socket()  bind()  listen() │    │
│  │       accept()  accept()    │    │
│  │       accept()  accept()    │    │  ← infinite loop
│  │      (fd=3)                 │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

**What it does:** One process creates the listening socket, binds it, listens, and then runs an infinite `accept()` loop to pull completed connections from the kernel queue.

---

### Chunk 2 — Multiple pre-spawned reader threads (acceptor hands off connections)

**The acceptor hands off, doesn't read**

After `accept()` returns a connected socket fd (e.g., fd=4), the acceptor **does not** read from it. Instead, it passes that fd to one of several **pre-spawned reader threads**.

```
┌─────────────────────────────────────────────────────┐
│   Single Process                                    │
│                                                     │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────┐   │
│  │  Acceptor   │───►│  Reader 1 │   │  Reader 2 │   │
│  │  accept()   │───►│  read(fd4)│   │  read(fd5)│   │
│  │  (fd=3)     │───►│  read(fd6)│   │  read(fd7)│   │
│  └─────────────┘   └─────────────┘   └─────────┘   │
│        │                                                │
│        └── passes fd=4 to Reader 1                      │
│        └── passes fd=5 to Reader 2                      │
└─────────────────────────────────────────────────────┘
```

**Pre-spawned threads:** The main process spins up `X` reader threads before any connections arrive — typically matching the number of CPU cores. These threads sit idle, waiting for the acceptor to hand them a connected socket fd.

**How fd handoff works:** Since all threads share the same process memory, they share the same file descriptor table. The acceptor passes the connected socket fd (just an integer, e.g., `4`) to a reader thread. The reader then calls `read(fd4)` and `write(fd4)` on that connection.

```
Acceptor:  accept(fd=3) → fd=4   → passes fd=4 →  Reader Thread 1
Acceptor:  accept(fd=3) → fd=5   → passes fd=5 →  Reader Thread 2
Acceptor:  accept(fd=3) → fd=6   → passes fd=6 →  Reader Thread 1
```

**What it does:** The acceptor specializes in only accepting connections (cheap, queue management). Reader threads specialize in reading/writing data (expensive, data processing). They're decoupled.

---

### Chunk 3 — The problem: no true load balancing (uneven distribution)

**The core issue:** The acceptor assigns connections to reader threads, but it has no idea how "expensive" each connection will be. One reader thread can get pinned by a "greedy" connection while others sit idle.

```
Reader Thread 1:              Reader Thread 2:              Reader Thread 3:
fd=4  HTTP/2 connection       fd=5  Simple HTTP/1.1         fd=6  Simple HTTP/1.1
    ├─ 50 streams active           ├─ 1 request, small           ├─ 1 request, small
    ├─ bidirectional data          ├─ response sent, done        ├─ response sent, done
    ├─ constant reading            │                             │
    └─ PINNED 100% CPU             └─ IDLE                       └─ IDLE
```

**The transcript's examples:**

| Connection Type | What it looks like | Load on reader thread |
|---|---|---|
| Simple HTTP/1.1 | `GET /index.html` → small response → done | Low, finishes quickly |
| HTTP/2 with multiplexing | 50+ streams, bidirectional, constant data | High, thread pinned for a long time |
| Large file upload | Client streaming megabytes of data | High, thread blocked reading |

**Why this happens:**

The acceptor uses a simple assignment strategy (e.g., round-robin or "next available thread"). It doesn't know:
- How much data the client will send
- Whether the connection uses HTTP/1.1 (one request/response) or HTTP/2 (many streams)
- Whether the client is "chatty" (constant bidirectional traffic)

So a thread assigned a greedy HTTP/2 connection does all the work while threads assigned simple HTTP/1.1 connections finish immediately and sit idle.

**The transcript's words:** *"One thread can be pinned doing all the work while other threads are just sitting there lazy by the water cooler and doing nothing."*

**Consequence:** You have N reader threads but effectively only 1–2 are doing work. The rest are wasted. Your multi-core machine isn't fully utilized because work isn't distributed by **actual cost**, just by connection count.

---

### Chunk 4 — Assembly Order: Single Listener, Single Acceptor, Multiple Readers

**The pattern assembles like this:**

1. **Chunk 1** — Single process is both listener and acceptor: `socket()`, `bind()`, `listen()`, then infinite `accept()` loop on fd=3.
2. **Chunk 2** — Main process spins up N pre-spawned reader threads (typically matching CPU core count). Acceptor passes connected socket fds to reader threads; acceptor does not read.
3. **Chunk 3** — Problem: acceptor assigns connections without knowing cost. A greedy HTTP/2 connection pins one thread while simple HTTP/1.1 connections leave others idle. No true load balancing by workload cost.

**The pattern in summary:**

| Role | Who does it | What they do |
|------|-------------|--------------|
| Listener | Main process | `socket()`, `bind()`, `listen()` → holds fd=3 |
| Acceptor | Main process | Infinite `accept(fd=3)` loop, hands off connected fds |
| Reader | N pre-spawned threads | `read()`/`write()` on assigned connected fds |

**When to use:** When accepting is cheap but reading/processing is expensive, and you want to decouple connection acceptance from data processing.

**Limitation:** No intelligent load balancing — assignment is by connection count, not by connection cost.

---
