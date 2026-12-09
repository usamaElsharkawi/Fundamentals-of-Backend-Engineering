# Lecture 41: Reading and Sending Socket Data

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers what happens after a TCP connection is established: how data flows from the client into the backend process and back out. It walks through receive buffers, kernel acknowledgment and flow control, `read()` copy cost, TLS decryption in userspace, HTTP request parsing, async I/O models (blocking, epoll, io_uring), send buffers, Nagle's algorithm, sliding window, and backpressure when receive buffers fill up.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. Receive path: receive buffer, kernel ACK + window update, `read()` copies kernel→process, copy cost, delayed ACK | ✅ Documented | Unit 1 |
> | 2. TLS decryption: raw bytes encrypted, backend library decrypts with symmetric key, kernel does NOT do TLS | ✅ Documented | Unit 2 |
> | 3. Request parsing: library parses raw bytes into HTTP request object, backend developer gets the object | ✅ Documented | Unit 3 |
> | 4. Async I/O: blocking `read()` vs epoll/io_uring/select, readiness vs completion model, zero-copy with io_uring | ✅ Documented | Unit 4 |
> | 5. Send path: send buffer, kernel copies process→kernel, MSS, Nagle's algorithm, sliding window, ACK | ✅ Documented | Unit 5 |
> | 6. Backpressure: receive buffer full → kernel drops packets → client slows down | ✅ Documented | Unit 6 |
>
> | Unit | Content |
> |---|---|
> | **1** | **Receive path: buffer, ACK, window, read() copy, delayed ACK** |
> | **2** | **TLS decryption in userspace, symmetric key** |
> | **3** | **HTTP request parsing from raw bytes** |
> | **4** | **Async I/O: blocking vs epoll/io_uring/select, zero-copy** |
> | **5** | **Send path: send buffer, MSS, Nagle's, sliding window** |
> | **6** | **Backpressure: full receive buffer drops packets** |

---

## Unit 1 — Receive Path: Buffer, ACK, Window, read() Copy, Delayed ACK

### Direct Answer

After a TCP connection is established, the client can send data. The NIC receives the frame, the OS parses the IP packet and TCP segment, and the kernel places the payload into a **receive buffer** dedicated to that connection. The kernel acknowledges the data and advertises a flow-control window telling the client how much buffer space remains. Your backend process calls `read()` to copy data from the kernel receive buffer into its own process memory. Each copy costs CPU cycles; the kernel is exploring zero-copy optimizations. The kernel may use **delayed ACK** to avoid acknowledging every byte individually.

---

### Chunk 1 — Data Arrival: NIC → Kernel Receive Buffer

**What happens when the client sends data:**

1. The client writes to its socket file descriptor.
2. The NIC on the server receives the Ethernet frame destined for its MAC address.
3. The NIC passes the frame to the OS kernel.
4. The kernel parses the IP packet (destination IP:port) and the TCP segment (destination port).
5. The kernel matches the four-tuple to the correct connection and its **receive buffer**.
6. The kernel copies the data into the receive buffer for that connection.

```text
CLIENT                                              NIC        SERVER KERNEL                         BACKEND PROCESS
  |                                                    |              |                                                |
  |--- write(socket, data) --------------------------->|              |                                                |
  |                                                    |--- frame --->|                                                |
  |                                                    |              |--- parse IP packet (dst IP:port)              |
  |                                                    |              |--- parse TCP segment (dst port)               |
  |                                                    |              |--- match four-tuple to connection              |
  |                                                    |              |--- copy data into receive buffer               |
  |                                                    |              |   (kernel space)                               |
  |                                                    |              |--- ACK + update window                          |
  |                                                    |              |                                                |
  |                                                    |              |<--- read() ----------------------------------- |
  |                                                    |              |   copy kernel → process memory                   |
  |                                                    |              |                                                |
```

**What it does:** The kernel receives data **without the application asking for it**. It just takes the data and places it in the receive buffer, ready for the process to consume. This is a kernel-side courtesy — otherwise your backend would have to manage packet reception directly.

---

### Chunk 2 — Kernel ACK and Flow-Control Window

**What happens after data lands in the receive buffer:**

The kernel sends an ACK back to the client and updates the **receive window** — the amount of buffer space still available.

```text
RECEIVE BUFFER STATE:
├─ Total buffer size:    1000 bytes
├─ Data received:         500 bytes (sitting in buffer, not yet read by app)
├─ Available space:       500 bytes (minus metadata overhead)
├─ Kernel tells client:   "I have 500 bytes left — here's my ACK and window=500"
├─ Client sends:          500 more bytes
├─ Buffer now full:       1000 bytes
├─ Next client packet:    DROPPED — no space left
```

**Delayed ACK:** Instead of acknowledging every single byte immediately, the kernel may wait briefly to accumulate more data and acknowledge it all at once with one ACK. This saves bandwidth but adds slight latency.

**Why this matters:** The window tells the client how much it can send before the buffer fills. If the backend process is lazy and doesn't call `read()` to drain the buffer, the window shrinks toward zero, and the client must slow down or stop sending.

---

### Chunk 3 — `read()` Copies Kernel → Process Memory

**What happens when your app calls `read()`:**

The backend process calls `read(socket_fd, buffer, size)`. The kernel copies data from its receive buffer (kernel space) into your process's memory (user space). After the copy, the kernel can discard its copy.

```text
BEFORE read():
├─ Kernel receive buffer: [H E L L O   W O R L D]  ← 11 bytes
├─ Process memory:        [empty]
├─ Kernel still owns the data

AFTER read():
├─ Kernel receive buffer: [empty]  ← kernel can discard
├─ Process memory:        [H E L L O   W O R L D]  ← 11 bytes
├─ Process now owns the data
```

**Copy cost:** Copying is expensive — each copy takes microseconds, but it adds up when you're copying constantly between kernel and userspace. The lecture notes: "If you end up copying most of the time, it's just being spent copying."

**Zero-copy optimization (Linux, in development as of Oct 2022):** Kernel developers are working on zero-copy where the process points to a shared memory location instead of copying data. Not yet widely deployed.

---

### Assembly Order — Unit 1

1. **Chunk 1** — NIC → kernel receive buffer; kernel matches four-tuple, stores data without app asking
2. **Chunk 2** — Kernel ACKs and updates receive window; delayed ACK batches acknowledgments
3. **Chunk 3** — `read()` copies kernel→process memory; copy cost; zero-copy in development

---

## Unit 2 — TLS Decryption in Userspace

### Direct Answer

The bytes that arrive in the receive buffer are **raw TCP bytes**. If the connection is encrypted (HTTPS/TLS), those bytes are encrypted. The kernel does **not** decrypt them — that is the backend application's job, performed by a TLS library (OpenSSL, LibreSSL, wolfSSL, etc.) running in userspace. The library decrypts using the symmetric key established during the TLS handshake, then hands plaintext to the HTTP parser.

---

### Chunk 1 — Raw Bytes Are Encrypted

**What the backend actually receives:**

```text
NETWORK → KERNEL RECEIVE BUFFER → PROCESS MEMORY
  [encrypted TLS bytes]        [encrypted TLS bytes]    [encrypted TLS bytes]
  (opaque ciphertext)          (opaque ciphertext)      (opaque ciphertext)
  You cannot read this directly. You need the symmetric key.
```

The kernel treats TLS-encrypted bytes like any other TCP payload — it stores them, ACKs them, updates the window, but it does **not** look inside or decrypt them.

---

### Chunk 2 — The Backend Library Decrypts

**Decryption flow:**

```text
PROCESS MEMORY                          TLS LIBRARY                          PLAINTEXT
[encrypted bytes] ───────────────────→ [OpenSSL / wolfSSL] ───────────────→ [HTTP request]
                                               │
                                               └─ uses symmetric key
                                                  (from TLS handshake)
```

**Key point:** "The TLS is done by the backend, right? It's not the kernel's job. It's not doing it as far as what we know so far."

Your application (or its HTTP/HTTPS library) imports a TLS library. Even if you think you never called OpenSSL directly, your HTTPS library (Node.js `https`, Python `ssl`, etc.) uses OpenSSL/LibreSSL/wolfSSL under the hood.

```javascript
// Node.js example - HTTPS uses TLS library internally
const https = require('https');  // uses OpenSSL/node:crypto under the hood
https.createServer(options, (req, res) => {
  // req is already decrypted plaintext by the time you see it
});
```

**CPU cost:** Decryption is CPU-intensive. The symmetric key decrypts the TLS records, which is pure computation on the CPU.

---

### Assembly Order — Unit 2

1. **Chunk 1** — Raw bytes from kernel are encrypted TLS ciphertext; kernel does not decrypt
2. **Chunk 2** — Backend TLS library (OpenSSL etc.) decrypts using symmetric key; CPU-intensive; happens in userspace

---

## Unit 3 — HTTP Request Parsing from Raw Bytes

### Direct Answer

After decryption, you still have **raw bytes** — not an HTTP request. The backend library (HTTP parser, Express, etc.) parses these bytes byte-by-byte to find the method, path, headers, and body. It uses `Content-Length` or `Transfer-Encoding` to know how many bytes to read. Once parsed, it creates a request object (e.g., Express `req`) and passes it to your application code. This is where the kernel's job ends and the backend process's real work begins.

---

### Chunk 1 — Raw Bytes → Parsed HTTP Request

**What the library sees after decryption:**

```
GET /about HTTP/1.1\r\n
Host: example.com\r\n
Content-Length: 10\r\n
\r\n
hello world
```

The library reads byte-by-byte:
1. Find `GET` → method
2. Find `/about` → path
3. Find `HTTP/1.1` → version
4. Parse headers until `\r\n\r\n`
5. Read `Content-Length: 10` → read exactly 10 bytes for body
6. Body: `hello world`

```text
RAW BYTES                              HTTP LIBRARY                          REQUEST OBJECT
[GET /about...Content-Length: 10...] → [parse method, path, headers, body] → { method: 'GET', url: '/about', headers: {...}, body: 'hello world' }
```

---

### Chunk 2 — Content-Length and Body Reading

**Knowing when the request is complete:**

```text
HEADERS: Content-Length: 10
BODY:    [h][e][l][l][o][ ][w][o][r][l][d]  ← exactly 10 bytes
                         ↑
                  stop reading here
```

If `Content-Length` is missing, the library may use `Transfer-Encoding: chunked` or read until connection close.

---

### Chunk 3 — From Request Object to Your Code

**The library hands you the object:**

```javascript
// Express example
app.get('/about', (req, res) => {
  // req.method = 'GET'
  // req.url = '/about'
  // req.body = 'hello world' (if body parser ran)
  // You didn't parse any bytes yourself — the library did it
  res.send('received');
});
```

**The lecture's point:** "Did you see all the work we went through just to get that stinking request? A lot of work." Your backend developer only sees the final request object. Everything before it (NIC, kernel, TCP, TLS, HTTP parsing) was done by the kernel and libraries.

---

### Assembly Order — Unit 3

1. **Chunk 1** — Raw decrypted bytes parsed byte-by-byte into method, path, headers, body
2. **Chunk 2** — Content-Length tells parser how many body bytes to read
3. **Chunk 3** — Library produces request object (Express `req`) for your application code

---

## Unit 4 — Async I/O: Blocking vs epoll/io_uring/select, Zero-Copy

### Direct Answer

If you call `read()` on an empty receive buffer, your process **blocks** — the OS removes it from the CPU and it waits until data arrives. To avoid blocking, backends use async I/O models: `select`/`poll` (readiness notification), `epoll` (Linux scalable readiness), or `io_uring` (Linux submission/completion with shared memory and zero-copy potential). The process only reads when the OS signals that data is ready.

---

### Chunk 1 — Blocking `read()` Problem

**What happens when the buffer is empty:**

```text
PROCESS                                          OS KERNEL
  |                                                 |
  |--- read(fd, buf) -----------------------------> |
  |                                                 |  receive buffer empty?
  |                                                 |  YES
  |   [BLOCKED - removed from CPU]                  |  remove process from CPU
  |   [cannot execute anything]                     |  wait for data...
  |                                                 |
  |   [data arrives later]                          |  data arrives
  |                                                 |  wake up process
  |<--- read() returns data ----------------------- |  copy data to process
  |   [back on CPU]                                 |
```

**Problem:** While blocked, your process cannot handle any other connections. One slow client stalls your entire single-threaded backend.

---

### Chunk 2 — Async I/O Models

**Blocking (traditional):**
```text
read() → blocks until data available → process sleeps
```

**select / poll (readiness model):**
```text
// "Tell me which of these fds are ready to read"
select(fds, timeout);
// OS returns: fd 3 is ready
read(fd 3);  // won't block, data is there
```

**epoll (Linux, scalable readiness):**
```text
// Register interest in fds once, then wait for events
epoll_wait(epfd, events);
// OS notifies: fd 3 has data ready
read(fd 3);
```

**io_uring (Linux, submission/completion + shared memory):**
```text
// Submit read request to shared ring buffer
io_uring_submit(read, fd, buf);
// OS performs read asynchronously, posts completion to shared ring
// Process checks ring: "read complete, data at buf"
// Zero-copy possible because data is in shared place between kernel and userspace
```

**Readiness vs completion:**
- **Readiness (select/poll/epoll):** OS tells you "fd is ready, you can read now without blocking." You still do the read/copy yourself.
- **Completion (io_uring):** OS tells you "read is complete, data is already here." The kernel did the work.

---

### Chunk 3 — Zero-Copy with io_uring

**Why io_uring enables zero-copy:**

```text
TRADITIONAL read():                        io_uring:
├─ Process calls read()                    ├─ Process submits read to shared ring
├─ Kernel copies kernel→process            ├─ Kernel reads into shared buffer
├─ Copy cost every time                    ├─ Process reads from shared buffer
├─ No shared memory                        ├─ No copy (zero-copy) possible
├─ Only readiness notification             └─ Completion notification in shared ring
```

**Lecture's note (Oct 2022):** Zero-copy patches were in development for the Linux kernel but not yet widely deployed. io_uring is the closest practical path to zero-copy today because completed tasks are placed in a shared place between kernel and userspace.

---

### Assembly Order — Unit 4

1. **Chunk 1** — Blocking `read()` removes process from CPU when buffer empty
2. **Chunk 2** — select/poll/epoll (readiness) vs io_uring (completion + shared memory)
3. **Chunk 3** — io_uring enables zero-copy via shared ring buffer between kernel and userspace

---

## Unit 5 — Send Path: Send Buffer, MSS, Nagle's Algorithm, Sliding Window

### Direct Answer

When your backend wants to send a response, it writes data (e.g., `res.end()` or `send()`). Your HTTP/TLS library prepares and encrypts the bytes, then calls the OS `send()`. The kernel copies data from process memory into a **send buffer** (kernel space), then dispatches TCP segments to the client. The kernel waits to fill the **Maximum Segment Size (MSS)** for efficiency — this is **Nagle's algorithm**, which trades latency for efficiency. The client acknowledges received data, and the kernel uses a **sliding window** to track what has been acknowledged and can be removed from the send buffer.

---

### Chunk 1 — Data Leaves the Process: `send()` and Send Buffer

**What happens when your app sends data:**

```javascript
// Application code
res.end('hello world');  // or socket.send(data)
```

```text
PROCESS MEMORY                          KERNEL SEND BUFFER                      NETWORK
[hello world] ────────────────────────→ [hello world] ───────────────────────→ [TCP segment]
   (your app)                               (kernel space)                          (wire)
                                            │
                                            └─ copy cost: process → kernel
```

**Steps:**
1. Your HTTP/TLS library prepares the response, encrypts with TLS (if HTTPS).
2. Library calls OS `send()` syscall.
3. Kernel copies data from process memory into kernel **send buffer**.
4. Kernel packages into TCP segments and sends to client.
5. Client ACKs received data.
6. Kernel removes acknowledged data from send buffer.

---

### Chunk 2 — MSS and Nagle's Algorithm

**Maximum Segment Size (MSS):** The largest amount of data the kernel puts in a single TCP segment (typically ~1460 bytes over Ethernet). Sending tiny segments is wasteful because each has ~40 bytes of TCP/IP headers.

**Nagle's Algorithm:** The kernel waits to accumulate enough data to fill a segment before sending, rather than sending tiny segments immediately.

```text
WITHOUT NAGLE:                            WITH NAGLE:
├─ send("H") → segment: [H] + 40 bytes header   ├─ send("H") → wait...
├─ send("e") → segment: [e] + 40 bytes header   ├─ send("e") → wait...
├─ send("l") → segment: [l] + 40 bytes header   ├─ send("l") → enough data?
├─ send("l") → segment: [l] + 40 bytes header   │  no, buffer it
├─ send("o") → segment: [o] + 40 bytes header   ├─ send("o") → now send [Hello]
├─ 5 segments, 200 bytes header overhead        └─ 1 segment, 40 bytes header
├─ Wasteful                                     ├─ Efficient, but delayed
```

**Why people disable Nagle:** It adds latency. If you're sending small interactive messages (e.g., curl, chat, real-time updates), waiting for MSS fill feels sluggish.

```text
CURL disables Nagle:  "I'm sending few bytes, don't wait — send now."
Backend choice:       Efficiency (Nagle on) vs Latency (Nagle off / TCP_NODELAY)
```

**TCP_NODELAY:** Socket option to disable Nagle's algorithm. Send immediately, even if segment is small.

---

### Chunk 3 — Sliding Window and ACK on Send Side

**After the kernel sends data:**

```text
SEND BUFFER STATE:
├─ Data sent but not yet ACKed: [seg 1][seg 2][seg 3]
├─ Data ACKed by client:        [seg 1 ✓][seg 2 ✓]  ← can be removed from buffer
├─ Data waiting to be sent:     [seg 4][seg 5]
├─ Sliding window moves right as ACKs arrive
├─ Once seg 1 is ACKed, kernel frees that memory
```

**Flow:** The kernel sends segments, waits for client ACKs. When an ACK arrives, the kernel knows the client received that data and can safely remove it from the send buffer. The send buffer has finite size — if it fills, `send()` may block or return partial writes.

**Async sending:** Data you `send()` is not guaranteed to be on the wire immediately. The kernel buffers it and sends when ready (MSS fill, timer, etc.).

---

### Assembly Order — Unit 5

1. **Chunk 1** — `send()` copies process→kernel send buffer; library encrypts/prepares first
2. **Chunk 2** — MSS segment sizing; Nagle's algorithm waits for full segment; TCP_NODELAY disables it
3. **Chunk 3** — Sliding window; client ACKs remove data from send buffer; async sending

---

## Unit 6 — Backpressure: Full Receive Buffer Drops Packets

### Direct Answer

If the backend process doesn't call `read()` fast enough, the kernel receive buffer fills. Once full, the kernel cannot accept more data from the client. It drops incoming packets (or stops acknowledging them), the client's send buffer fills, and the client slows down or stalls. This is **backpressure** — pressure propagating backward from a slow backend to the client through full kernel buffers.

---

### Chunk 1 — Receive Buffer Full

**What happens when your backend is lazy:**

```text
BACKEND PROCESS (not calling read())          KERNEL RECEIVE BUFFER          CLIENT
  |                                                    |                      |
  |   [buffer: 1000/1000 FULL]                         |                      |
  |                                                    |--- client sends data --->|
  |                                                    |  "No space! Dropping!"   |
  |                                                    |--- drop packet / no ACK  |
  |                                                    |                      |
  |                                                    |<--- client window → 0 ---|
  |                                                    |   client slows down      |
```

**Consequences:**
- New client packets are dropped because there's no memory to store them.
- The kernel advertises window = 0 to the client.
- The client's TCP stack slows its sending rate or stops entirely.
- From the user's perspective: "Chrome is just waiting" or connection appears hung.

**Lecture's point:** "Application must call read as quickly as possible to remove data from the receive queue."

---

### Chunk 2 — The Chain Reaction

**Backpressure propagates backward:**

```text
CLIENT APP                                      CLIENT KERNEL                      NETWORK                      SERVER KERNEL                    SERVER APP
  |                                                    |                                |                          |                     |
  |--- send(data) -----------------------------------> |--- copy to send buffer      |                              |                     |
  |                                                    |   (filling up...)           |                              |                     |
  |                                                    |--- send segments ----------->|                          |                     |
  |                                                    |                             |--- packets dropped      |                     |
  |                                                    |                             |   (server buffer full)  |                     |
  |                                                    |<--- no ACK / window=0 ------|                          |                     |
  |   [client blocks/slows]                            |   [client send buffer full] |                          |                     |
```

The slow backend causes the server kernel's receive buffer to fill → server stops ACKing → client's send buffer fills → client's `send()` blocks or returns errors → client application slows down.

---

### Chunk 3 — Diagnosis Symptoms

| Symptom | Likely Cause |
|---|---|
| Browser "Loading..." forever | Accept queue full or receive buffer full (backpressure) |
| Connection established but request never processed | Backend CPU saturated, not calling `read()` |
| TCP dump shows no ACK from server | Receive buffer full, window = 0 |
| Connection refused immediately | No listener on address:port |
| High latency on small requests | Nagle's algorithm delaying, or delayed ACK |

---

### Assembly Order — Unit 6

1. **Chunk 1** — Receive buffer full → kernel drops packets, window = 0, client slows down
2. **Chunk 2** — Backpressure chain reaction: server buffer → client buffer → client app blocks
3. **Chunk 3** — Diagnosis symptoms for full queues and backpressure

---

