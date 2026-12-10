# Lecture 42: The Listener, The Acceptor, and The Reader

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers how backend connection handling can be architected by separating three roles: the **listener** (binds socket to address+port, calls `listen()`, passively waits), the **acceptor** (calls `accept()` on the listening socket to get connected socket file descriptors), and the **reader/writer** (reads/writes data on established connections). A single backend process can perform all three roles, or you can split them — one listener, multiple acceptors, multiple readers — enabled by multithreading/multiprocessing.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. What is a listener? (calls socket(), bind(), listen(); passively waits; does nothing else) | ✅ Documented | Unit 1 |
> | 2. What is an acceptor? (has access to socket ID, calls accept() to get connection file descriptors) | ⬜ Pending | Unit 2 |
> | 3. What is a reader/writer? (reads/writes data on the connection; can be same or different from acceptor) | ⬜ Pending | Unit 3 |
> | 4. Can these roles be separated? (1 listener + N acceptors + M readers; enabled by threads/processes) | ⬜ Pending | Unit 4 |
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

```text
PROCESS (the listener thread)                    KERNEL
  |                                               |
  |--- socket() --------------------------------> |  creates socket data structure
  |                                               |
  |--- bind("192.168.1.3", 8080) --------------> |  binds socket to address+port
  |                                               |
  |--- listen() --------------------------------> |  marks socket as passive listener
  |                                               |
  |<--- listening socket ID (fd=3) ------------- |  fd refers to kernel socket
  |                                               |
  |   [JUST WAITS]                               |  kernel queues incoming SYNs
  |   (no accept, no read)                       |  in SYN queue / accept queue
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

```text
LISTENER                    ACCEPTOR                    READER/WRITER
  |                           |                           |
  |--- socket()               |                           |
  |--- bind()                 |                           |
  |--- listen()               |                           |
  |   [waits]                 |--- accept(fd=3) --------> |                           |
  |                           |<--- connected socket    |                           |
  |                           |   (fd=4, fd=5, ...)     |--- read(fd=4) ----------> |
  |                           |                           |--- write(fd=4) -------> |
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

```text
LISTENING SOCKET (fd=3, bound to 192.168.1.3:8080)
    │
    ├─ Client A connects (10.0.0.1:50001) ──→ acceptor accepts ──→ connected socket fd=4
    ├─ Client B connects (10.0.0.2:50002) ──→ acceptor accepts ──→ connected socket fd=5
    ├─ Client C connects (10.0.0.3:50003) ──→ acceptor accepts ──→ connected socket fd=6
    └─ ...still listening on fd=3, never changes
```

The listener socket (fd=3) represents the **service** (port 8080). Each accepted connection gets its own new socket (fd=4, 5, 6...) representing an individual client. The listener never changes and never handles individual client data.

---

### Assembly Order — Unit 1

1. **Chunk 1** — Listener calls `socket()`, `bind(address, port)`, `listen()`; gets back a listening socket ID
2. **Chunk 2** — Listener does not `accept()`, `read()`, or `write()`; it only passively waits
3. **Chunk 3** — One listening socket serves many clients; each accepted connection gets its own new socket

---