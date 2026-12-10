# Lecture 42: The Listener, The Acceptor, and The Reader

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers how backend connection handling can be architected by separating three roles: the **listener** (binds socket to address+port, calls `listen()`, passively waits), the **acceptor** (calls `accept()` on the listening socket to get connected socket file descriptors), and the **reader/writer** (reads/writes data on established connections). A single backend process can perform all three roles, or you can split them — one listener, multiple acceptors, multiple readers — enabled by multithreading/multiprocessing.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. What is a listener? (calls socket(), bind(), listen(); passively waits; does nothing else) | ✅ Documented | Unit 1 |
> | 2. What is an acceptor? (has access to socket ID, calls accept() to get connection file descriptors) | ✅ Documented | Unit 2 |
> | 3. What is a reader/writer? (reads/writes data on the connection; can be same or different from acceptor) | ✅ Documented | Unit 3 |
> | 4. Can these roles be separated? (1 listener + N acceptors + M readers; enabled by threads/processes) | ✅ Documented | Unit 4 |
>
> | Unit | Content |
> |---|---|
> | **1** | **What is a listener?** |
> | **2** | **What is an acceptor?** |
> | **3** | **What is a reader/writer?** |
> | **4** | **Role separation and architecture** |

---

## Unit 1 — What is a Listener?

### Direct Answer

A listener is the thread or process that creates a socket via `socket()`, binds it to a specific IP address and port via `bind()`, calls `listen()` to mark it as a passive waiting socket, and then does nothing else — it never accepts connections and never reads data. It simply holds the listening socket ID (file descriptor) while the kernel manages incoming connection requests in the background.

---

### Chunk 1 — Listener creates, binds, and listens

**What the listener does step by step:**

```mermaid
sequenceDiagram
    participant Proc as Listener Process/Thread
    participant K as Kernel

    Proc->>K: socket()
    K-->>Proc: socket fd
    Proc->>K: bind(address, port)
    K-->>Proc: bound
    Proc->>K: listen()
    K-->>Proc: fd=3 (listening socket)
    Note over Proc,K: Listener now holds fd=3<br/>and passively waits
```

**Three system calls:**

| Call | What it does |
|---|---|
| `socket()` | Creates a new socket; returns a file descriptor |
| `bind(address, port)` | Attaches the socket to a specific network interface and port |
| `listen()` | Tells the kernel "this socket will accept incoming connections" — makes it passive |

**After `listen()` returns:** The listener has a file descriptor (e.g., fd=3) but does nothing with it except hold it. The kernel now owns the work of matching incoming packets to this listening socket and queuing completed connections.

---

### Chunk 2 — The listener does not accept or read

**What the listener does NOT do:**

```mermaid
flowchart LR
    subgraph Roles
        L["Listener: socket() bind() listen() waits"]
        A["Acceptor: accept(fd=3)"]
        R["Reader/Writer: read(fd=4) write(fd=4)"]
    end
    L -->|never calls| A
    A -->|hands off fd=4| R
    style L fill:#e1f5e1
    style A fill:#fff4e1
    style R fill:#e1e1f5
```

The listener:
- ❌ Does **not** call `accept()`
- ❌ Does **not** call `read()` or `write()`
- ❌ Does **not** handle any client data
- ✅ Only holds the listening socket file descriptor

**Why separate this role?** Because accepting and reading are different kinds of work. The listener's job is cheap (just waiting). The acceptor's job is taking completed connections from the queue. The reader's job is processing actual data. You can assign these to different threads or processes.

---

### Chunk 3 — One listener, many connections

**The listening socket stays the same while many clients connect:**

```mermaid
flowchart LR
    subgraph LS["Listening Socket (fd=3, bound to 192.168.1.3:8080)"]
        L[fd=3<br/>Listening Socket]
    end
    C1[Client A<br/>10.0.0.1:50001]
    C2[Client B<br/>10.0.0.2:50002]
    C3[Client C<br/>10.0.0.3:50003]
    S4[Connected Socket<br/>fd=4]
    S5[Connected Socket<br/>fd=5]
    S6[Connected Socket<br/>fd=6]

    C1 -->|acceptor accepts| S4
    C2 -->|acceptor accepts| S5
    C3 -->|acceptor accepts| S6
    L -.->|still listening,<br/>never changes| S4
    L -.->|still listening,<br/>never changes| S5
    L -.->|still listening,<br/>never changes| S6
```

The listener socket (fd=3) represents the **service** (port 8080). Each accepted connection gets its own new socket (fd=4, 5, 6...) representing an individual client. The listener never changes and never handles individual client data.

---

### Assembly Order — Unit 1

1. **Chunk 1** — Listener calls `socket()`, `bind(address, port)`, `listen()`; gets back a listening socket ID
2. **Chunk 2** — Listener does not `accept()`, `read()`, or `write()`; it only passively waits
3. **Chunk 3** — One listening socket serves many clients; each accepted connection gets its own new socket

---

## Unit 2 — What is an Acceptor?

### Direct Answer

An acceptor is the thread or process that calls `accept()` on the **listening socket's file descriptor**. The kernel removes one completed connection from the accept queue and returns a **new connected socket file descriptor** (a different fd from the listening socket) to the acceptor. The acceptor does not read or write data — its only job is to take completed connections from the kernel queue and hand off the connected socket.

---

### Chunk 1 — Acceptor calls accept() on the listening socket fd

**What the acceptor does:**

```text
LISTENING SOCKET (fd=3)                    ACCEPTOR (thread/process)          KERNEL
  |                                               |                                         |
  |                                               |--- accept(fd=3) ----------------------> |
  |                                               |                                         |  accept queue:
  |                                               |                                         |  [Conn A][Conn B][Conn C]
  |                                               |                                         |
  |                                               |<--- connected socket (fd=4) ----------- |
  |                                               |   (NEW fd, different from fd=3)        |
  |                                               |                                         |
  |                                               |   [accept queue now has Conn B, Conn C] |
```

**Key points:**

- The acceptor calls `accept()` on the **listening socket's fd** (fd=3), not on a new socket.
- `accept()` returns a **brand-new file descriptor** (e.g., fd=4) that represents the connected socket for one specific client.
- The listening socket (fd=3) stays open and unchanged; it can accept more connections.
- Each call to `accept()` removes one completed connection from the accept queue.

---

### Chunk 2 — The acceptor does not read or write

**What the acceptor does NOT do:**

```text
ACCEPTOR                    READER/WRITER
  |                           |
  |--- accept(fd=3) --------> |                           |
  |<--- connected socket      |--- read(fd=4) ----------> |
  |   (fd=4)                  |--- write(fd=4) ---------> |
```

The acceptor:
- ❌ Does **not** call `read()` on the connected socket
- ❌ Does **not** call `write()` on the connected socket
- ❌ Does **not** handle any client data
- ✅ Only calls `accept()` and passes the connected socket fd to a reader (or keeps it for itself if it's also the reader)

**Why separate acceptor from reader?** Accepting is about taking connections from the queue; reading is about processing actual data payloads. These can be done by different threads or processes — the acceptor hands off the connected socket fd to a reader thread/process.

---

### Chunk 3 — Blocking behavior and queue interaction

**What happens when the accept queue is empty:**

```text
ACCEPTOR                                      KERNEL
  |                                             |
  |--- accept(fd=3) --------------------------> |
  |                                             |  accept queue empty?
  |   [BLOCKED - waiting]                       |  YES
  |   [cannot do anything else]                 |  remove acceptor from CPU
  |                                             |  wait for completed connection...
  |                                             |
  |   [handshake completes for a client]        |  connection moves to accept queue
  |                                             |  wake up acceptor
  |<--- accept() returns fd=4 ----------------- |  give connected socket to acceptor
```

**Key points:**
- If the accept queue is empty, `accept()` **blocks** — the OS removes the acceptor process from the CPU until a connection arrives.
- This is why high-performance backends use multiple acceptor threads or non-blocking/async `accept()`.
- Once `accept()` returns, the acceptor holds a connected socket fd (e.g., fd=4) and can pass it to a reader or read from it directly.

---

### Assembly Order — Unit 2

1. **Chunk 1** — Acceptor calls `accept()` on the listening socket fd; kernel returns a new connected socket fd
2. **Chunk 2** — Acceptor does not `read()` or `write()`; only takes connections from the queue
3. **Chunk 3** — `accept()` blocks when accept queue is empty; each call returns one connected socket fd

---

## Unit 3 — What is a Reader/Writer?

### Direct Answer

A reader/writer is the thread or process that calls `read()`/`write()` on a **connected socket file descriptor** (e.g., fd=4 returned by `accept()`), NOT on the listening socket fd. It reads incoming request data from clients and writes response data back to them. The reader/writer can be the same thread/process as the acceptor, or a different one.

---

### Chunk 1 — Reader calls read() on connected socket fd

**What the reader does:**

```text
ACCEPTOR                    READER/WRITER (thread/process)          KERNEL
  |                                             |                                         |
  |--- accept(fd=3) --------------------------> |                                         |
  |                                             |                                         |  accept queue:
  |                                             |                                         |  [Conn A][Conn B][Conn C]
  |                                             |                                         |
  |<--- connected socket (fd=4) --------------- |                                         |
  |   (pass fd=4 to reader)                     |                                         |
  |                                             |                                         |
  |                                             |--- read(fd=4) ----------------------> |
  |                                             |                                         |  receive buffer:
  |                                             |                                         |  [raw bytes from client]
  |                                             |                                         |
  |                                             |<--- [raw request bytes] --------------- |
  |                                             |                                         |
```

**Key points:**

- The reader calls `read()` on the **connected socket fd** (fd=4), which was returned by `accept()`.
- It never calls `read()` on the listening socket fd (fd=3).
- It reads **raw TCP bytes** — not yet parsed HTTP/JSON/etc. (covered in Lecture 41).
- `read()` can **block** if no data is available in the receive buffer.

---

### Chunk 2 — Writer calls write() on connected socket fd

**What the writer does:**

```text
READER/WRITER (thread/process)          KERNEL                              CLIENT
  |                                             |                                         |
  |--- write(fd=4, "HTTP 200 OK...") ---------> |                                         |
  |                                             |--- copy to send buffer                  |
  |                                             |--- package into TCP segment ------------->|
  |                                             |                                         |
  |                                             |<--- ACK --------------------------------- |
  |                                             |                                         |
```

**Key points:**

- The writer calls `write()`/`send()` on the **connected socket fd** (fd=4).
- It writes **raw bytes** — the HTTP/TLS library may encrypt/prepare them first (covered in Lecture 41).
- The kernel copies data from process memory into the kernel send buffer, then dispatches TCP segments.
- After `write()` returns, the data may still be buffered in the kernel — it's not guaranteed to be on the wire yet.

---

### Chunk 3 — Reader and writer can be the same or different

**Same thread/process (single role):**

```text
ONE PROCESS (listener + acceptor + reader + writer)
  |
  |--- socket(), bind(), listen()          [listener role]
  |--- accept(fd=3) → fd=4                  [acceptor role]
  |--- read(fd=4)  → request bytes           [reader role]
  |--- write(fd=4) → response bytes          [writer role]
  |--- close(fd=4)                           [cleanup]
```

**Different threads/processes (split roles):**

```text
THREAD 1 (acceptor)                    THREAD 2 (reader/writer)
  |                                       |
  |--- accept(fd=3) → fd=4                |                                       |
  |                                       |                                       |
  |--- pass fd=4 to Thread 2 -----------> |--- read(fd=4) → request bytes          |
  |                                       |--- write(fd=4) → response bytes        |
  |                                       |
  |--- accept(fd=3) → fd=5                |--- read(fd=5) → request bytes          |
  |                                       |--- write(fd=5) → response bytes        |
```

**Why split?** Because accepting is cheap (queue management) while reading/writing is expensive (data processing, parsing, business logic). You can have fewer acceptors and more readers to match the workload.

---

### Assembly Order — Unit 3

1. **Chunk 1** — Reader calls `read()` on connected socket fd; reads raw request bytes
2. **Chunk 2** — Writer calls `write()` on connected socket fd; writes response bytes
3. **Chunk 3** — Reader and writer can be same or different thread/process; split for scalability

---

---

## Full Flow — Complete Sequence Diagram (Listener → Acceptor → Reader/Writer)

### The Entire Relationship — All Three Roles

```text
CLIENT                                                  LISTENER              ACCEPTOR              READER/WRITER              KERNEL
  |                                                     (fd=3)                (fd=4,5,6...)         (fd=4,5,6...)
  |                                                                           |
  |--- TCP handshake (SYN/SYN-ACK/ACK) ------------------------------>|                                                   |  SYN queue → accept queue
  |                                                                   |                                                       |
  |                                                                   |   [listening on fd=3]                                 |   accept queue: [Conn A]
  |                                                                   |                                                       |
  |                                                                   |                                                     |<--- accept(fd=3) ----
  |                                                                   |--- accept(fd=3) ----------------------------------->|   remove Conn A from queue
  |                                                                   |                                                     |
  |                                                                   |<--- connected socket fd=4 -------------------------|   give fd=4 to acceptor
  |                                                                   |                                                     |
  |                                                                   |--- pass fd=4 to reader ---------------------------->|                                                     |
  |                                                                   |                                                     |
  |                                                                   |                                                     |--- read(fd=4) --->|
  |                                                                   |                                                     |   receive buffer: [HTTP request]
  |                                                                   |                                                     |
  |<--- [response bytes] ---------------------------------------------|                                                     |<--- [raw request bytes]
  |                                                                   |                                                     |
  |                                                                   |                                                     |--- write(fd=4, "HTTP 200") --->|
  |                                                                   |                                                     |   send buffer: [response bytes]
  |                                                                   |                                                     |
  |                                                                   |                                                     |   [kernel dispatches TCP segment to client]
  |                                                                   |                                                     |
  |                                                                   |                                                     |--- close(fd=4) ---->|
  |                                                                   |                                                     |
  |                                                                   |   [still listening on fd=3 for next client]         |                                                     |
```

### Step-by-step flow:

| Step | Actor | Action | Socket fd |
|------|-------|--------|-----------|
| 1 | Listener | `socket()`, `bind(ip, port)`, `listen()` | fd=3 (listening) |
| 2 | Client | TCP three-way handshake with server | — |
| 3 | Kernel | Completes handshake, moves to accept queue | — |
| 4 | Acceptor | `accept(fd=3)` | fd=3 → returns fd=4 |
| 5 | Acceptor | Passes fd=4 to reader/writer | fd=4 |
| 6 | Reader | `read(fd=4)` | reads request bytes |
| 7 | Writer | `write(fd=4, response)` | writes response bytes |
| 8 | Reader/Writer | `close(fd=4)` | closes connection |
| 9 | Listener | Still on fd=3, ready for next client | fd=3 unchanged |

---

### Role separation matrix

| Architecture | Listener | Acceptor | Reader/Writer | Use case |
|--------------|----------|----------|---------------|----------|
| Single process | Same thread | Same thread | Same thread | Simple backend, low concurrency |
| Split acceptor/reader | Thread A | Thread B | Threads C,D,E | High connection rate, heavy processing |
| 1 listener + N acceptors + M readers | 1 thread | N threads | M threads | Maximum throughput, multiprocessing |

---

### Assembly Order — Full Flow

1. Listener creates socket, binds, listens (fd=3)
2. Client performs TCP handshake; kernel queues completed connection
3. Acceptor calls `accept(fd=3)`; kernel returns connected socket fd=4
4. Acceptor passes fd=4 to Reader/Writer
5. Reader calls `read(fd=4)` to get request bytes
6. Writer calls `write(fd=4)` to send response bytes
7. Reader/Writer calls `close(fd=4)`
8. Listener continues on fd=3 for the next client

---

## Unit 4 — Can These Roles Be Separated?

### Direct Answer

Yes — the listener, acceptor, and reader/writer roles can be handled by different threads or processes. Because all threads in a process share the same memory space, passing a connected socket file descriptor (fd) between threads is trivial (just pass the integer). Between processes, fd passing requires IPC (Unix domain sockets with `SCM_RIGHTS`). You can run 1 listener, N acceptors, and M readers to match the workload: accepting is cheap, reading/writing is expensive.

---

### Chunk 1 — Same process, different threads (fd sharing is trivial)

**Threads share memory, so the connected socket fd is just an integer that can be passed directly:**

```mermaid
sequenceDiagram
    participant L as Thread 1: Listener
    participant A as Thread 2: Acceptor
    participant R as Thread 3: Reader
    participant K as Kernel

    L->>K: socket(), bind(), listen()
    K-->>L: fd=3 (listening)
    L->>A: share fd=3 (same memory)
    A->>K: accept(fd=3)
    K-->>A: fd=4 (connected)
    A->>R: pass fd=4 (shared memory)
    R->>K: read(fd=4)
    K-->>R: request bytes
    R->>K: write(fd=4, response)
    R->>K: close(fd=4)
```

**Key points:**
- All threads share the same file descriptor table — fd=3 and fd=4 are visible to all threads.
- The acceptor passes fd=4 to the reader by simply passing the integer.
- No IPC needed — zero overhead for fd handoff.

---

### Chunk 2 — Different processes (fd passing requires IPC)

**Processes do NOT share memory, so fd passing requires Unix domain sockets with `SCM_RIGHTS`:**

```mermaid
sequenceDiagram
    participant P1 as Process 1: Acceptor
    participant P2 as Process 2: Reader
    participant UDS as Unix Domain Socket
    participant K as Kernel

    P1->>K: accept(fd=3)
    K-->>P1: fd=4 (connected)
    P1->>UDS: sendmsg(fd=4, SCM_RIGHTS)
    UDS->>P2: recvmsg() receives fd=4
    P2->>K: read(fd=4)
    K-->>P2: request bytes
```

**Key points:**
- Processes have separate file descriptor tables — fd=4 in Process 1 is not the same as fd=4 in Process 2.
- `SCM_RIGHTS` ancillary message on a Unix domain socket transfers the actual open file description to the receiving process.
- The kernel creates a new fd number in the receiving process that refers to the same underlying connection.
- More overhead than thread-based fd sharing, but provides stronger isolation.

---

### Chunk 3 — Architecture patterns

**Pattern 1: Single process (all roles in one thread)**

```mermaid
flowchart LR
    subgraph P1["One Process / One Thread"]
        L["Listener: socket+bind+listen fd=3"]
        A["Acceptor: accept(fd=3) -> fd=4"]
        R["Reader/Writer: read/write fd=4"]
        C["close(fd=4)"]
    end
    L --> A --> R --> C
```

**Pattern 2: Split acceptor/reader (multiple threads)**

```mermaid
flowchart LR
    subgraph P2["One Process / Multiple Threads"]
        L["Thread 1: Listener fd=3"]
        A["Thread 2: Acceptor accept(fd=3)"]
        R1["Thread 3: Reader read(fd=4)"]
        R2["Thread 4: Reader read(fd=5)"]
        R3["Thread 5: Reader read(fd=6)"]
    end
    L --> A
    A --> R1
    A --> R2
    A --> R3
```

**Pattern 3: 1 listener + N acceptors + M readers (maximum throughput)**

```mermaid
flowchart LR
    subgraph P3["One Process / Many Threads"]
        L["Thread 1: Listener fd=3"]
        A1["Thread 2: Acceptor A1"]
        A2["Thread 3: Acceptor A2"]
        R1["Thread 4: Reader R1"]
        R2["Thread 5: Reader R2"]
        R3["Thread 6: Reader R3"]
        R4["Thread 7: Reader R4"]
    end
    L --> A1
    L --> A2
    A1 --> R1
    A1 --> R2
    A2 --> R3
    A2 --> R4
```

**Trade-off matrix:**

| Architecture | Threads/Processes | FD Passing | Complexity | Best for |
|---|---|---|---|---|
| Single process, single thread | 1 thread | N/A | Simple | Low traffic, simple logic |
| Split acceptor/reader | 2+ threads | Shared memory (trivial) | Low | Moderate traffic, CPU-heavy parsing |
| 1 listener + N acceptors + M readers | N+M+1 threads | Shared memory (trivial) | Medium | High connection rate, heavy processing |
| 1 listener + N acceptors + M readers (processes) | N+M+1 processes | SCM_RIGHTS via Unix socket | High | Need process isolation/crash safety |

---

### Assembly Order — Unit 4

1. **Chunk 1** — Same process threads share fd table; pass fd integer directly
2. **Chunk 2** — Different processes need `SCM_RIGHTS` via Unix domain socket to pass fd
3. **Chunk 3** — Architecture patterns: single thread, split acceptor/reader, 1+N+M; trade-off matrix

---
