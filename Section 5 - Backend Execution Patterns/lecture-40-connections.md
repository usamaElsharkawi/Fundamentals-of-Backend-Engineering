# Lecture 40: How the Backend Accepts Connections

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers how TCP connections are established, how the kernel manages the handshake and connection queues, how the backend process accepts connections via `accept()`, and the distinction between sockets and connections. It walks through the TCP three-way handshake, listening on address+port, SYN queue vs accept queue, file descriptors, and real-world issues like SYN flooding and backlog sizing.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. TCP three-way handshake (SYN → SYN-ACK → ACK), kernel performs handshake, four-tuple, socket vs connection | ✅ Documented | Unit 1 |
> | 2. Listening on address + port, network interfaces, 0.0.0.0 vs specific IP, security risk | ✅ Documented | Unit 2 |
> | 3. Kernel queues: SYN queue, accept queue, backlog, connection lifecycle | ✅ Documented | Unit 3 |
> | 4. Socket vs connection, listening socket vs connected socket, file descriptor, 10K connection problem | ✅ Documented | Unit 1 |
> | 5. Queue full scenarios: SYN flooding, SYN cookies, small backlog, backpressure | ✅ Documented | Unit 3 |
>
> | Unit | Content |
> |---|---|
> | **1** | **TCP handshake, kernel role, four-tuple, socket vs connection** |
> | **2** | **Listening on address+port, interfaces, 0.0.0.0 security** |
> | **3** | **Kernel queues, backlog, SYN flooding, accept queue full** |

---

## Unit 1 — TCP Handshake, Kernel Role, Four-Tuple, Socket vs Connection

### Direct Answer

TCP is stateful. Before any data flows, client and server synchronize initial sequence numbers via a **three-way handshake** (SYN → SYN-ACK → ACK). The **kernel** performs this handshake on both sides — not the application. The application only initiates (`connect()` / `listen()`) and later retrieves the completed connection (`accept()` on the server). A connection is identified by a **four-tuple** (source IP, source port, destination IP, destination port). A **socket** is the application's file-descriptor handle; a **connection** is the live TCP circuit the kernel maintains. One listening socket can produce many connected sockets, each tied to one connection.

---

### Chunk 1 — TCP Three-Way Handshake (SYN → SYN-ACK → ACK)

**What happens:**

TCP is stateful, so both sides must agree on starting sequence numbers before sending data. These numbers let each side track which bytes it has received and detect missing or out-of-order packets.

```text
CLIENT                                                  SERVER
  |                                                         |
  |--- SYN (seq=x) ---------------------------------------> |  "I want to connect. My initial sequence number is x."
  |                                                         |
  |<--- SYN-ACK (seq=y, ack=x+1) -------------------------- |  "My initial sequence is y. I received yours; next I expect x+1."
  |                                                         |
  |--- ACK (ack=y+1) -------------------------------------> |  "Received yours. Next I expect y+1."
  |                                                         |
  |================ ESTABLISHED ============================|  Connection open; data can flow
```

**Step by step:**

1. **SYN:** Client sends a packet with the SYN flag set and its initial sequence number (`x`). This says: "I want to connect; here's my starting sequence number."
2. **SYN-ACK:** Server replies with SYN-ACK, its own sequence number (`y`), and acknowledges the client's (`ack=x+1`). This says: "I accept; here's my sequence number; I got yours."
3. **ACK:** Client acknowledges the server's sequence number (`ack=y+1`). This says: "I got yours. We're synced."

After this, both sides know each other's starting sequence numbers. As data flows, these numbers increment with every byte sent. If they go out of sync (missing/duplicate packets), TCP detects it and can retransmit or reset.


---

### Chunk 2 — The Kernel Performs the Handshake, Not the App

**The key separation:**

Your backend application does **not** send SYN or SYN-ACK packets. The kernel/TCP stack does.

```text
CLIENT APPLICATION              CLIENT KERNEL                      SERVER KERNEL              SERVER APPLICATION
  |                                 |                                   |                                 |
  |--- connect(ip, port) ---------> |                                   |                                 |
  |                                 |--- SYN --------------------------> |                                 |
  |                                 |<--- SYN-ACK ----------------------- |                                 |
  |                                 |--- ACK ----------------------------> |                                 |
  |<--- connect() returns --------- |                                   |                                 |
  |                                 |                                   |<--- listen(ip, port) ------------ |
  |                                 |                                   |--- (waits in accept queue) ------ |
  |--- send()/recv() -------------> |                                   |                                 |
  |                                 |--- data --------------------------> |                                 |
  |                                 |                                   |--- accept() ----------------------> |
  |                                 |                                   |<--- connected socket (fd) ------- |
```

**Server-side flow:**

1. Server app calls `socket()`, `bind(ip, port)`, `listen(ip, port)`. It tells the kernel: "I'm listening on this address and port."
2. Kernel handles all incoming SYN packets, performs the handshake, and stores completed connections in the **accept queue**.
3. Server app calls `accept()`. Kernel removes a completed connection from the accept queue and returns a new **connected socket** (file descriptor) to the app.
4. The app now reads/writes using that file descriptor.

**Client-side flow:**

1. Client app calls `connect(ip, port)`. Kernel sends SYN, completes handshake, returns when connection is established.
2. Client app can immediately `send()`/`recv()` on its socket.

**Lecture's key point:** The kernel does the networking work so your backend process doesn't have to manage packets directly.

---

### Chunk 3 — Four-Tuple: Identifying a Connection

**The four-tuple:**

| | Source | Destination |
|---|---|---|
| **IP** | Client's IP (chosen by OS from outgoing interface) | Server's IP (passed to `connect()`/`listen()`) |
| **Port** | Client's ephemeral port (chosen by OS, e.g., 54321) | Server's port (e.g., 80) |

```text
Client app: connect("192.168.1.3", 80)
             ↑ destination IP    ↑ destination port
             Kernel adds: source IP = 10.0.0.5 (client's IP)
             Kernel adds: source port = 54321 (ephemeral)

Four-tuple: (10.0.0.5, 54321) → (192.168.1.3, 80)
```

The `listen()` socket on the server matches incoming packets by destination IP:port. After the handshake, the new connection is identified by the full four-tuple so the server can distinguish many clients connecting to the same port.


---

### Chunk 4 — Socket vs Connection

**Socket:** An OS file descriptor that your application uses to talk to the network. It's the API endpoint / handle.

**Connection:** The actual TCP relationship between two hosts — state stored in the kernel (sequence numbers, window sizes, buffers). Identified by the four-tuple.

| | Socket | Connection |
|---|---|---|
| **What it is** | File descriptor / handle | TCP state + circuit |
| **Who owns it** | Your application process | The kernel (TCP stack) |
| **Listening socket** | Exists before any client connects | Not a connection yet |
| **Connected socket** | One per active client | One per four-tuple |
| **Created by** | `socket()` | Kernel completes handshake |
| **Returned by** | `socket()`, `accept()` | Implied by established TCP state |

**Listening socket vs connected socket:**

| | Listening socket | Connected socket |
|---|---|---|
| **Identified by** | Local IP:port (two-tuple) | Four-tuple |
| **Purpose** | Waits for incoming connections | Talks to one specific client |
| **One per...** | One per service (e.g., port 80) | One per client connection |

```text
LISTENING SOCKET (one per service)
    │
    ├─ accept() ─────────────→ Connected Socket 1 ──→ Connection 1 (four-tuple A)
    ├─ accept() ─────────────→ Connected Socket 2 ──→ Connection 2 (four-tuple B)
    ├─ accept() ─────────────→ Connected Socket 3 ──→ Connection 3 (four-tuple C)
    └─ ...still listening...
```

**In one sentence:** A socket is your app's handle (file descriptor); a connection is the live pipe the kernel maintains between two endpoints. One listening socket can spawn many connected sockets, each tied to one connection (four-tuple). A connection is effectively an instance of a connected socket.

---



### Assembly Order — Unit 1

1. **Chunk 1** — TCP three-way handshake: SYN → SYN-ACK → ACK, sequence number synchronization
2. **Chunk 2** — Kernel performs handshake; app calls `connect()`/`listen()`/`accept()`; separation of app vs kernel work
3. **Chunk 3** — Four-tuple identifies a connection; client ephemeral port assigned by kernel
4. **Chunk 4** — Socket vs connection; listening socket vs connected socket; one socket → many connections

---

## Unit 2 — Listening on Address + Port, Interfaces, 0.0.0.0 Security

### Direct Answer

You never listen on just a port — you always listen on an **address + port** combination. A server machine has multiple network interfaces (NICs), each with its own IP address (loopback `127.0.0.1`, private LAN `192.168.x.x`, public internet IP). Binding to `0.0.0.0` means listening on **all** interfaces, which exposes your service to the public internet by default. This is how databases like Elasticsearch and MongoDB get leaked. Admin/internal APIs should bind only to `127.0.0.1` or the private NIC IP.

---

### Chunk 1 — Multiple NICs, Multiple IP Addresses

**What a server machine looks like:**

Each network interface card (NIC) gets its own IP address:

```text
SERVER MACHINE
├─ NIC 1: Loopback        → 127.0.0.1 / ::1           (only this machine)
├─ NIC 2: Private LAN     → 192.168.1.3               (your local network)
├─ NIC 3: Public internet → 74.0.9.3.128              (the whole internet)
└─ NIC 4: VPN / cloud     → 10.0.0.5                  (virtual private cloud)
```

**Why this matters:** When your app calls `listen()`, it must choose which NIC(s) to accept connections on. Listening on all NICs means anyone who can reach any of those IPs can try to connect.

---

### Chunk 2 — 0.0.0.0 Means "All Interfaces"

**What happens when you don't specify an IP:**

```javascript
// Node.js example - BAD PRACTICE
server.listen(8080);  // binds to 0.0.0.0:8080 by default
```

`0.0.0.0` is a wildcard that means "every local IP address on this machine." Your process becomes reachable on:

| Interface | IP | Reachable from |
|---|---|---|
| Loopback | 127.0.0.1 | Only this machine |
| Private LAN | 192.168.1.3 | Your local network |
| Public internet | 74.0.9.3.128 | Anyone on the internet |

**Why this is bad practice:** You might intend an admin API to be used only from this machine (via `127.0.0.1`). But if you bind to `0.0.0.0:8080`, that admin API is reachable from the public internet too.

```text
GOOD:  listen("127.0.0.1", 8080)   → only localhost
GOOD:  listen("192.168.1.3", 8080) → only LAN
BAD:   listen("0.0.0.0", 8080)    → EVERYTHING, including public internet
BAD:   listen(8080)               → usually defaults to 0.0.0.0 (Node.js, etc.)
```

---

### Chunk 3 — Real-World Consequence: Publicly Leaked Databases

**The Elasticsearch / MongoDB pattern in the news:**

```text
WHAT HAPPENS:
├─ Engineer spins up Elasticsearch or MongoDB on a cloud VM
├─ Default config listens on 0.0.0.0:9200 (or 27017)
├─ No authentication enabled by default
├─ Service is now reachable at <public-ip>:9200 from anywhere
├─ Attackers scan the internet, find open ports, read/modify/delete data
├─ Headline: "Elasticsearch database leaked, millions of records exposed"
```

**This is DB 101:** A database has no business being exposed to the public internet. It should live in a private network, accessed only through a reverse proxy or bastion host, with authentication and network-level firewalling.

**What you should do instead:**

```text
IDEAL ARCHITECTURE:
├─ Public internet → Reverse Proxy (Nginx/Envoy) on public NIC
├─ Reverse Proxy → Backend App on private NIC (192.168.x.x)
├─ Backend App → Database on private NIC (192.168.x.y)
├─ Database listens only on 127.0.0.1 or private IP, never 0.0.0.0
```

---

### Assembly Order — Unit 2

1. **Chunk 1** — Multiple NICs, each with its own IP (loopback, private LAN, public)
2. **Chunk 2** — 0.0.0.0 = all interfaces; default `listen(port)` often binds to 0.0.0.0
3. **Chunk 3** — Security risk: publicly leaked databases; bind admin APIs to 127.0.0.1 or private IP only

---

## Unit 3 — Kernel Queues: SYN Queue, Accept Queue, Backlog, Connection Lifecycle

### Direct Answer

The kernel maintains two queues for incoming connections: the **SYN queue** (half-open connections waiting for the client's ACK) and the **accept queue** (fully established connections waiting for the app to call `accept()`). The `backlog` parameter limits how many completed connections can wait. If the accept queue fills, new connections are dropped or not acknowledged. If the SYN queue fills (SYN flood), legitimate clients are blocked. `accept()` removes a completed connection from the accept queue and returns a connected socket (file descriptor) to the process — the kernel still owns the TCP state.

---

### Chunk 1 — SYN Queue: Half-Open Connections

**What the SYN queue holds:**

The SYN queue (incomplete connection queue) holds **half-open connections** — connections where the server received the client's SYN, sent SYN-ACK, and is waiting for the client's ACK.

```text
CLIENT                                                  SERVER KERNEL
  |                                                         |
  |--- SYN (seq=x) ---------------------------------------> |  [SYN QUEUE] Entry created:
  |                                                         |  src IP:port, dst IP:port, seq=x
  |                                                         |  State: SYN-RECEIVED
  |                                                         |  Reply: SYN-ACK (seq=y, ack=x+1)
  |<--- SYN-ACK (seq=y, ack=x+1) -------------------------- |
  |                                                         |  Entry stays in SYN QUEUE
  |                                                         |  waiting for ACK...
  |--- ACK (ack=y+1) -------------------------------------> |  [ACCEPT QUEUE] Handshake complete,
  |                                                         |  entry moved here. State: ESTABLISHED
```

**Key corrections from your understanding:**

- The SYN queue entry is created **after** the kernel sends SYN-ACK, not before.
- It sits in the SYN queue **only until the ACK arrives**. Once ACK arrives, the handshake is done.
- The SYN queue has a finite size. If it fills up (SYN flood), the kernel drops new SYNs or uses SYN cookies.
- **Both queues live in kernel space**, not in your process's memory.

---

### Chunk 2 — Accept Queue: Completed Connections Waiting for the App

**What the accept queue holds:**

The accept queue holds **fully established (completed) connections** — handshake done, waiting for your application to call `accept()`.

```text
SERVER KERNEL                                         BACKEND PROCESS
  |                                                         |
  |--- [SYN QUEUE] Half-open: waiting for ACK -------------- |
  |                                                         |
  |--- [ACCEPT QUEUE] Fully established: waiting for accept()|
  |   Conn 1: (10.0.0.5:54321 → 192.168.1.3:80) ESTABLISHED |
  |   Conn 2: (10.0.0.6:54322 → 192.168.1.3:80) ESTABLISHED |
  |   Conn 3: (10.0.0.7:54323 → 192.168.1.3:80) ESTABLISHED |
  |                                                         |
  |<--- accept() ------------------------------------------ |  App calls accept()
  |                                                         |
  |   Removes Conn 1 from accept queue, returns             |
  |   connected socket (fd=4) to process                    |
  |                                                         |
  |--- [ACCEPT QUEUE] Conn 2, Conn 3 remaining ------------- |
```

**Step by step:**

1. Client sends SYN → kernel creates entry in **SYN queue**, sends SYN-ACK
2. Client sends ACK → kernel completes handshake, moves entry from **SYN queue → accept queue**
3. Connection now sits in **accept queue** (fully established, but app hasn't touched it yet)
4. App calls `accept()` → kernel removes one entry from accept queue, returns a **connected socket** (file descriptor)
5. App reads/writes using that file descriptor

**Key corrections:**

| Your understanding | Correction |
|---|---|
| Connection moves to accept queue after ACK | ✅ Correct |
| `accept()` removes it from the queue | ✅ Correct (from accept queue specifically) |
| Process "owns" the connection | ❌ Kernel owns TCP state; process gets a file descriptor handle |
| Removed from SYN queue by accept() | ❌ Already left SYN queue when handshake completed |

**What happens if the app doesn't call `accept()` fast enough:**

The accept queue has a finite size (set by `backlog` in `listen()`). If it fills up:
- New completed connections have nowhere to go
- The kernel may not send the final ACK to the client
- The client's `connect()` hangs or times out
- This is backpressure: the backend isn't accepting connections fast enough

---

### Chunk 3 — Backlog, Queue Full, SYN Flooding, SYN Cookies

**Backlog:**

The `backlog` parameter in `listen(ip, port, backlog)` sets the maximum length of the **accept queue** (and often the SYN queue too, implementation-dependent). It's the number of completed connections the kernel will hold waiting for your app to call `accept()`.

---

**Scenario A: Accept Queue Full (Backend Too Slow)**

```text
SERVER KERNEL                                         BACKEND PROCESS
  |                                                         |
  |--- [ACCEPT QUEUE] FULL (backlog=10) ------------------- |
  |   Conn 1..10: all ESTABLISHED, waiting for accept()     |
  |                                                         |
  |--- Client 11 completes handshake ---------------------> |
  |   No room in accept queue                               |
  |   Kernel does NOT send final ACK (or drops it)          |
  |   Client 11's connect() hangs / times out               |
  |                                                         |
  |--- Browser: "Loading..." forever ---------------------> |
```

**Result:** New clients cannot establish connections at all. From the user's perspective: "Chrome is just waiting."

**Lecture's point:** This is the #1 problem reverse proxies (Nginx, Envoy) solve. They accept connections as fast as possible at the edge, then forward to backend — shielding the backend from connection-establishment pressure.

---

**Scenario B: SYN Queue Full (SYN Flooding)**

Shady clients send SYN but never send the ACK:

```text
SHADY CLIENT A                                      SERVER KERNEL
  |--- SYN -------------------------------------------> |  [SYN QUEUE] Entry 1 (waiting for ACK)
  |--- [never sends ACK]                              |  [SYN QUEUE] Entry 2 (waiting for ACK)
SHADY CLIENT B                                      |  [SYN QUEUE] Entry 3 (waiting for ACK)
  |--- SYN -------------------------------------------> |  ...
  |--- [never sends ACK]                              |  [SYN QUEUE] FULL (backlog=10)
SHADY CLIENT C                                      |
  |--- SYN -------------------------------------------> |  SYN QUEUE FULL
  |   (legitimate client!)                            |  Legitimate SYN dropped
  |   [never gets SYN-ACK]                            |  Client hangs
```

**SYN Flooding attack:** Fill the SYN queue with half-open connections so legitimate clients can't connect.

**SYN Cookies (the fix):** Instead of storing state in the SYN queue, the kernel encodes the connection state into a cryptographic cookie in the SYN-ACK's sequence number. When the client returns the ACK, the kernel validates the cookie and reconstructs the state — no SYN queue entry needed. Makes the handshake effectively stateless.

```text
WITHOUT SYN COOKIES:                          WITH SYN COOKIES:
├─ Store state in SYN queue                   ├─ Encode state in SYN-ACK sequence number
├─ Queue fills up under attack                ├─ No queue entry needed
├─ Legitimate clients dropped                 ├─ Legitimate clients served
├─ Vulnerable to SYN flood                    ├─ Resistant to SYN flood
```

---

**Scenario C: Small Backlog**

If `backlog` is too small (e.g., 5 or 6):

```text
backlog=5:  Accept queue holds 5 connections
            6th completed connection → dropped / not ACKed
            Burst of 10 simultaneous clients → 5 served, 5 fail
```

**Default:** Linux often defaults to ~128 or higher (some say 1000+). But increasing backlog costs memory (each queue entry is a kernel data structure). Trade-off: more backlog = more memory, more connections queued, but longer wait times for clients sitting in queue.

---

**Diagnosis Symptoms:**

| Symptom | Likely Cause |
|---|---|
| Browser "Loading..." forever, TCP dump shows no ACK from server | Accept queue full or SYN queue full |
| Connection established but request never gets processed | Backend CPU saturated, not accepting/reading fast enough |
| Connection refused immediately | No listener on that address:port |
| Connection times out | SYN queue full, firewall dropping packets |

---

### Assembly Order — Unit 3

1. **Chunk 1** — SYN queue: half-open connections waiting for client ACK
2. **Chunk 2** — Accept queue: completed connections waiting for `accept()`; process gets file descriptor, kernel owns TCP state
3. **Chunk 3** — Backlog limit; accept queue full → backpressure; SYN queue full → SYN flood; SYN cookies fix; small backlog trade-off

---
