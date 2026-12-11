# Lecture 45: Single Listener, Acceptor, Reader with Message Load Balancing Execution Pattern

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers the **single listener, single acceptor, reader with message load balancing execution pattern** — the Ram Cloud design pattern where one process acts as listener+acceptor, accepts raw connections, decrypts and parses them into request messages, then distributes those messages across worker threads for execution. Unlike the previous lecture (multiple reader threads pinned to connections), this pattern does true **message-level load balancing**: the acceptor does the expensive protocol work once, then hands off only the logical request message to idle workers. The remaining problem: the single acceptor becomes a bottleneck/single point of failure since it does all decryption and request assembly. Scaling beyond it (multiple acceptors on the same port) is deferred to Lecture 46.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. What is message load balancing in this pattern? | ✅ Documented | Unit 1 |
> | 2. How does it differ from connection load balancing? | ✅ Documented | Unit 1 |
> | 3. What's the remaining bottleneck? | ✅ Documented | Unit 1 |
> | 4. What's required to implement this? | ✅ Documented | Unit 1 |
> | 5. How does it scale beyond the single acceptor? | ✅ Documented | Unit 1 |
>
> | Unit | Content |
> |---|---|
> | **1** | **Message load balancing** — acceptor decodes requests into messages, distributes messages to workers, clean worker thread model |
> | **2** | **Ram Cloud example** — single process, multiple threads, raw connections → messages → workers |
> | **3** | **Bottleneck and scaling** — single acceptor is the single point, multiple acceptors on same port (next lecture) |

---

## Unit 1 — Message Load Balancing Execution Pattern

### Direct Answer

In the **message load balancing** pattern, a **single process** acts as listener (`socket()`, `bind()`, `listen()`) and acceptor (infinite `accept()` loop). The acceptor reads raw connection bytes, **decrypts and parses them into request messages**, then distributes those messages across **worker threads** that execute the actual business logic. The key difference from connection load balancing: workers never see raw connections — they only execute already-parsed request messages. This achieves true load balancing by message cost rather than by connection count. The remaining problem: the single acceptor does all protocol work (decryption + parsing), so it becomes a bottleneck and single point of failure.

---

### Chunk 1 — Single listener + single acceptor (one process)

**The listener** creates the socket (`socket()`), binds it (`bind()`), marks it passive (`listen()`). It holds the listening socket fd (e.g., fd=3).

**The acceptor** calls `accept()` on fd=3 in an infinite loop. Each `accept()` returns a new connected socket fd (e.g., fd=4, fd=5, fd=6...).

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

**What it does:** One process creates the listening socket, binds it, listens, then runs an infinite `accept()` loop pulling completed connections from the kernel accept queue.

---

### Chunk 2 — Acceptor decodes connections into request messages

Unlike Lecture 44 where the acceptor hands off the raw connected socket fd to a reader thread, here the acceptor **reads and decrypts the connection, parses it into a request message**, then sends only that message to a worker thread.

```
┌─────────────────────────────────────────────────────────────┐
│   Single Process                                            │
│                                                             │
│  ┌─────────────┐                                           │
│  │  Acceptor   │                                           │
│  │  accept()   │───► reads fd=4 ───► decrypts ───► parses │
│  │  (fd=3)     │        (raw TLS/TCP)     (bytes)   (msg)   │
│  └─────────────┘                                           │
│        │                                                     │
│        └── passes REQUEST MESSAGE (not fd) ───► Worker 1    │
│        └── passes REQUEST MESSAGE (not fd) ───► Worker 2    │
│        └── passes REQUEST MESSAGE (not fd) ───► Worker 3    │
│                                                             │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐      │
│  │  Worker 1   │   │  Worker 2   │   │  Worker 3   │      │
│  │  execute    │   │  execute    │   │  execute    │      │
│  │  (msg A)    │   │  (msg B)    │   │  (msg C)    │      │
│  └─────────────┘   └─────────────┘   └─────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

**What the acceptor does beyond Lecture 44:**

| Step | Acceptor Action | Data handled |
|------|----------------|--------------|
| 1 | `accept(fd=3)` → connected socket fd | raw connection |
| 2 | `read(fd=4)` / `recv(fd=4)` | encrypted/raw bytes |
| 3 | Decrypt (if TLS) | plaintext bytes |
| 4 | Parse protocol (HTTP/gRPC/SDB) | request message object |
| 5 | Hand message to worker thread | logical request (no socket fd) |

**What it does:** The acceptor owns the full protocol stack — it reads, decrypts, and parses each connection into a self-contained request message, then dispatches that message to an available worker. Workers never touch sockets, decryption, or parsing — they only execute business logic.

---

### Chunk 3 — Worker threads execute request messages (clean worker thread model)

**Workers are clean:** Each worker receives a fully-formed request message and executes it. No socket handling, no decryption, no parsing — just business logic.

```
Worker Thread Pool:
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Worker 1   │  │  Worker 2   │  │  Worker 3   │
│  execute    │  │  execute    │  │  execute    │
│  msg A:     │  │  msg B:     │  │  msg C:     │
│  "GET /x"   │  │  "PUT /y"   │  │  "POST /z"  │
│  → result A │  │  → result B │  │  → result C │
└─────────────┘  └─────────────┘  └─────────────┘
       │               │               │
       └───────────────┴───────────────┘
              results back to clients
```

**Message dispatch:** The acceptor maintains a pool of idle worker threads. When a request message is ready, it hands it to the next available worker. Workers pull messages from a shared queue or receive them directly from the acceptor.

**What it does:** Worker threads specialize in execution only. They are "clean" — decoupled from I/O, protocol, and cryptography. This makes them simple to reason about, test, and scale independently.

---

### Chunk 4 — Message load balancing vs connection load balancing (Lecture 44)

**Connection load balancing (Lecture 44):** The acceptor hands off the connected socket fd to a reader thread. That thread owns the entire connection for its lifetime. If one connection is greedy (HTTP/2 with 50 streams), that thread is pinned while others idle.

**Message load balancing (Lecture 45):** The acceptor reads and parses each connection into discrete request messages, then distributes messages across workers. A single expensive connection produces multiple messages, but they can go to different workers. No thread is pinned by one greedy connection.

```
Lecture 44 (connection load balancing)          Lecture 45 (message load balancing)
┌─────────────────┐                             ┌─────────────────┐
│ Reader 1        │                             │ Acceptor        │
│  fd=4: HTTP/2   │                             │  reads+decodes  │
│  50 streams     │───────► PINNED 100% CPU     │  all conns      │
│                 │                             │  into messages  │
│ Reader 2        │                             └─────────┬───────┘
│  fd=5: HTTP/1.1 │                                       │
│  1 request      │───────► IDLE                          ▼
│                 │             IDLE                    ┌─────────────┐
│ Reader 3        │             IDLE                    │ Worker 1    │
│  fd=6: HTTP/1.1 │             IDLE                    │  msg A      │
│  1 request      │───────► IDLE                        │  msg B      │
└─────────────────┘                                     │  msg C      │
                                                        └─────────────┘
```

**Key differences:**

| Aspect | Lecture 44 (connection LB) | Lecture 45 (message LB) |
|--------|---------------------------|-------------------------|
| What's handed off | Connected socket fd | Parsed request message |
| Worker sees | Raw socket, must parse | Fully-formed request |
| Greedy connection | Pins one thread forever | Messages spread across workers |
| Load balancing unit | Connection | Individual request message |
| Protocol awareness | Not needed (just fd passing) | Required (must parse protocol) |

**The transcript's point:** *"There is no unfairness here... true load balancing here."* Messages are distributed by actual request cost, not by which connection they arrived on.

---

### Chunk 5 — The bottleneck: single acceptor is a single point of failure

**The problem:** The acceptor does **all** the protocol work — reading, decrypting, parsing — for every connection. While workers execute messages in parallel, there is only **one acceptor** doing all the upstream work.

```
                      ┌──────────────┐
     Many clients ───►│  ACCEPTOR    │───► messages ──► Worker 1
     (100s of conns)  │  (read+decrypt+parse) ───► Worker 2
                      │  SINGLE      │───► Worker 3
                      │  POINT       │
                      │  OF FAILURE  │
                      └──────────────┘
                          ▲
                          │
                    100% CPU on acceptor
                    workers may be idle waiting
```

**Why it's a bottleneck:**

1. **Single acceptor CPU bound:** All decryption and parsing happens on one thread/core. If clients send TLS-encrypted traffic, the acceptor decrypts every byte before any worker can start.
2. **Workers starve:** If the acceptor can't parse messages fast enough, workers sit idle even though they have capacity.
3. **Single point of failure:** If the acceptor crashes, no new connections are accepted and no messages are dispatched.

**The transcript's words:** *"This guy is busy doing all that stuff and this is not hard to solve. Of course you can just spin up multiple ones... Multiple processes... listen on the same port."*

**Deferred to Lecture 46:** Running multiple listeners/acceptors on the same port so the OS load-balances incoming connections across them, removing the single acceptor bottleneck.

---

### Chunk 6 — What's required to implement this (protocol-aware, full stack, low-level)

**Protocol-aware acceptor:** The acceptor must understand the application protocol (HTTP, gRPC, SDB, custom) well enough to:
- Read raw bytes from the socket
- Decrypt if needed (TLS)
- Frame/delimit messages (where does one request end and the next begin?)
- Parse into a structured request object
- Hand that object to a worker

**Own the whole stack:** You can't use an off-the-shelf web server because you need to intercept at the socket level, decrypt, parse, and hand messages to custom workers. You need control over the entire networking + protocol layer.

**Low-level language (C or Rust):** This pattern requires fine-grained control over sockets, memory, threads, and crypto. The transcript notes Go may not be suitable because of its runtime and abstraction layers.

```
Implementation requirements:
┌─────────────────────────────────────┐
│  Socket-level control               │  accept(), read(), write() on raw fds   │
│  Crypto control                     │  TLS decryption before parsing          │
│  Protocol parsing                   │  frame messages from byte streams       │
│  Thread pool                        │  dispatch messages to N workers         │
│  Low-level language                 │  C or Rust (manual memory, no GC pauses)│
└─────────────────────────────────────┘
```

**What it does:** This pattern is not something you build in a high-level managed language easily — you need direct control over every byte that enters the acceptor before workers see anything.

---

### Assembly Order — Lecture 45 Complete

1. **Chunk 1** — Single process is both listener (`socket()`, `bind()`, `listen()`) and acceptor (infinite `accept()` loop on fd=3).
2. **Chunk 2** — Acceptor goes beyond fd handoff: it reads raw bytes, decrypts, parses into request messages, then sends only the message (not the fd) to workers.
3. **Chunk 3** — Worker threads execute request messages only — clean worker thread model, no socket/protocol/crypto handling.
4. **Chunk 4** — Message load balancing vs connection load balancing: messages spread across workers, no thread pinned by one greedy connection.
5. **Chunk 5** — Bottleneck: single acceptor does all protocol work → single point of failure; scaling via multiple acceptors on same port is Lecture 46.
6. **Chunk 6** — Requirements: protocol-aware acceptor, own the full stack, low-level language (C/Rust).

**The pattern in summary:**

| Role | Who does it | What they do |
|------|-------------|--------------|
| Listener | Main process | `socket()`, `bind()`, `listen()` → holds fd=3 |
| Acceptor | Main process | `accept()`, `read()`, decrypt, parse → request message |
| Dispatcher | Acceptor | Hands request message to available worker thread |
| Worker | N worker threads | Executes business logic on request message |

**When to use:** When connections carry multiple requests, requests have uneven cost, and you want workers to execute parsed messages without touching sockets or crypto.

**Limitation:** Single acceptor bottleneck — all decryption/parsing on one thread. Scale beyond this requires multiple acceptors (Lecture 46).

*Status: Complete*
