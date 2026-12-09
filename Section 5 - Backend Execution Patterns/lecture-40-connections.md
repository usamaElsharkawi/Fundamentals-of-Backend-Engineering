# Lecture 40: How the Backend Accepts Connections

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers how TCP connections are established, how the kernel manages the handshake and connection queues, how the backend process accepts connections via `accept()`, and the distinction between sockets and connections. It walks through the TCP three-way handshake, listening on address+port, SYN queue vs accept queue, file descriptors, and real-world issues like SYN flooding and backlog sizing.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. TCP three-way handshake (SYN → SYN-ACK → ACK), kernel performs handshake, four-tuple, socket vs connection | ✅ Documented | Unit 1 |
> | 2. Listening on address + port, network interfaces, 0.0.0.0 vs specific IP, security risk | ⬜ Pending | Unit 2 |
> | 3. Kernel queues: SYN queue, accept queue, backlog, connection lifecycle | ⬜ Pending | Unit 3 |
> | 4. Socket vs connection, listening socket vs connected socket, file descriptor, 10K connection problem | ✅ Documented | Unit 1 |
> | 5. Queue full scenarios: SYN flooding, SYN cookies, small backlog, backpressure | ⬜ Pending | Unit 3 |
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
