# Lecture 31: HTTPS Communication Basics

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers the **three pillars of HTTPS communication** — establish connection, establish encryption (TLS), send data — plus connection teardown. It explains why each pillar is expensive (round trips, CPU) and why keeping connections open (keep-alive, multiplexing, QUIC) amortizes setup cost across many requests.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. The three pillars of HTTPS: establish connection, establish encryption, send data, close | ✅ Documented | Unit 1 |
> | 2. HTTPS over TCP with TLS 1.2 (and why HTTP/1.1 is skipped) | ✅ Documented | Unit 2 |
> | 3. The 7-configuration progression: 7 ways to communicate via HTTPS, pattern of minimizing round trips | ✅ Documented | Unit 3 |
> | 4. QUIC's collapsing role: how QUIC collapses transport + security steps compared to TCP+TLS | ✅ Documented | Unit 4 |
> | 5. Connection reuse economics: why keep connections open, why setup/teardown is expensive | ✅ Documented | Unit 5 |
> | 6. HTTPS over TCP with TLS 1.3 (Lecture 33) | ⬜ Pending | Lecture 33 |
> | 7. HTTPS over QUIC (HTTP/3) (Lecture 34) | ⬜ Pending | Lecture 34 |
> | 8. HTTPS over TCP Fast Open (TFO) with TLS 1.3 (Lecture 35) | ⬜ Pending | Lecture 35 |
> | 9. HTTPS over TCP with TLS 1.3 and 0-RTT (Lecture 36) | ⬜ Pending | Lecture 36 |
> | 10. HTTPS over QUIC with 0-RTT (Lecture 37) | ⬜ Pending | Lecture 37 |
>
> | Unit | Content |
> |---|---|
> | **1** | **Three pillars of HTTPS** — establish connection (TCP handshake), establish encryption (TLS handshake), send data (HTTP), close connection; why setup is expensive |
> | **2** | **HTTPS over TCP with TLS 1.2** — handshake flow, round trip cost, HTTP/1.1 deprecated |
> | **3** | **The 7-configuration progression** — 7 ways to communicate via HTTPS, the pattern of minimizing round trips |
> | **4** | **QUIC's collapsing role** — how QUIC collapses transport + security handshakes compared to TCP+TLS |
> | **5** | **Connection reuse economics** — why keep connections open, why setup/teardown is expensive |

---

## Unit 1 — The Three Pillars of HTTPS (plus close)

### Direct Answer

HTTPS communication is built on three pillars: **establish a connection** (TCP handshake), **establish encryption** (TLS handshake), and **send data** (HTTP request/response). A fourth step — **close the connection** — happens when absolutely done. Each pillar burns round trips and CPU, which is why the goal is to keep connections open as long as possible and amortize setup cost across many requests.

### Chunk 1 — Pillar 1: Establish a connection (TCP handshake)

Before any application data flows, the client must open a reliable pipe to the server. Over TCP, this is the **three-way handshake**:

```
Client → Server: SYN
Server → Client: SYN-ACK
Client → Server: ACK
```

Only after these three packets (roughly 1 round trip) is the TCP connection established. No HTTP or TLS bytes have been sent yet — you've only agreed that a pipe exists.

**What it does:** Establishes the transport-layer connection. Costs ~1 RTT before any encrypted or application data flows.

---

### Chunk 2 — Pillar 2: Establish encryption (TLS handshake)

Once the TCP pipe is open, it's still plaintext. To get HTTPS, you run a TLS handshake on top:

```
Client → Server: Client Hello (cipher suites, supported versions)
Server → Client: Server Hello + Certificate + Server Finished
Client → Server: Client Finished
       (encrypted channel established)
```

TLS 1.2 typically takes **2 round trips**; TLS 1.3 takes **1 round trip**. Until this completes, all data would be sent in the clear — so nothing useful is transmitted yet.

**What it does:** Negotiates cipher suites, authenticates the server via certificate, and derives symmetric encryption keys. Costs 1–2 RTTs before any encrypted application data flows.

---

### Chunk 3 — Pillar 3: Send data (HTTP request/response)

Now the pipe is open and encrypted. The client sends an HTTP request, and the server sends back an HTTP response:

```
Client → Server: GET /index.html HTTP/1.1 (over encrypted TLS)
Server → Client: HTTP/1.1 200 OK + HTML body
```

This is the actual useful work — delivering the resource the user requested.

**What it does:** Delivers the application payload. Can happen many times on the same connection (keep-alive / multiplexing) or once per connection (HTTP/1.0).

---

### Chunk 4 — Close the connection

When absolutely done, the connection is torn down:

```
TCP FIN / FIN-ACK / ACK   (or RST for abrupt close)
```

Reopening later means paying Pillar 1 + Pillar 2 all over again.

**What it does:** Releases OS resources (file descriptors, sockets) on both client and server.

---

### Chunk 5 — Why each pillar is expensive (and why we keep connections open)

The lecture's key point: **connection setup is expensive.** Each pillar burns round trips and CPU:

- **TCP handshake:** ~1 RTT, kernel socket allocation
- **TLS handshake:** 1–2 RTTs, certificate verification, asymmetric crypto (key exchange)
- **Sending data:** only useful work — but only possible after pillars 1–2 complete

If you open a new connection for every single request (the HTTP/1.0 model), you pay pillars 1+2 repeatedly. That's why HTTP/1.1 keep-alive, HTTP/2 multiplexing, and QUIC all try to **keep the connection alive** and amortize the setup cost across many requests.

**What it does:** Explains the motivation for the entire Section 4 — "we don't want to do them every time. We want to send a piece of data, and keep this as long as possible."

---

### Assembly Order — Q1

1. **Chunk 1** — TCP handshake establishes the pipe (~1 RTT, no app data yet).
2. **Chunk 2** — TLS handshake establishes encryption on top (1–2 RTT, no app data yet).
3. **Chunk 3** — HTTP request/response flows over the encrypted pipe.
4. **Chunk 4** — Connection teardown releases resources.
5. **Chunk 5** — Setup is expensive; keep connections open to amortize cost across many requests.

---

## Unit 2 — HTTPS over TCP with TLS 1.2

### Direct Answer

HTTPS over TCP with TLS 1.2 is the baseline configuration that dominated the web for years. It requires three distinct phases before any useful application data flows: (1) TCP three-way handshake to establish the connection, (2) TLS 1.2 handshake to establish encryption (~2 round trips), and (3) HTTP request/response over the encrypted channel. Total cost: approximately 3 round trips before the server sees the first HTTP request.

### Chunk 1 — The baseline configuration (three phases)

```
Phase 1 — TCP handshake (establish connection):
Client → Server: SYN
Server → Client: SYN-ACK
Client → Server: ACK
       [TCP connection established]

Phase 2 — TLS 1.2 handshake (establish encryption):
Client → Server: TLS Client Hello (cipher suites, versions)
Server → Client: TLS Server Hello + Certificate + Server Key Exchange + Server Hello Done
Client → Server: TLS Client Key Exchange + Change Cipher Spec + Encrypted Handshake Message
Server → Client: TLS Change Cipher Spec + Encrypted Handshake Message
       [encrypted channel established]

Phase 3 — HTTP over TLS (send data):
Client → Server: GET /index.html HTTP/1.1 (over encrypted TLS)
Server → Client: HTTP/1.1 200 OK + HTML body
```

**What it does:** This is HTTPS over TCP with TLS 1.2 — three distinct phases, each with its own round trips, before any useful application data flows.

---

### Chunk 2 — TLS 1.2 handshake takes ~2 round trips

TLS 1.2 is chatty. The full handshake in time:

```
Round Trip 1:
Client → Server: Client Hello (says "I support TLS 1.2, here are my cipher suites")
Server → Client: Server Hello + Certificate + Server Key Exchange + Server Hello Done

Round Trip 2:
Client → Server: Client Key Exchange + Change Cipher Spec + Finished
Server → Client: Change Cipher Spec + Finished
```

After those 2 round trips, symmetric keys are derived and the channel is encrypted. Only now can HTTP request/response happen.

**Why 2 round trips?** TLS 1.2 needs:
1. Client and server to agree on cipher suite and exchange certificates (RTT 1)
2. Client and server to exchange key material and confirm both sides have the same keys (RTT 2)

It uses **asymmetric cryptography** (RSA/DH key exchange) during the handshake, which is CPU-intensive, and requires the server to send its certificate chain so the client can verify identity.

**What it does:** Establishes an encrypted channel, but at the cost of 2 full round trips after the TCP handshake.

---

### Chunk 3 — Total cost: TCP + TLS 1.2 = 3 round trips before data

Counting from the very first byte:

```
TCP handshake:     1 RTT  (SYN, SYN-ACK, ACK)
TLS 1.2 handshake: 2 RTT   (Client Hello → Server Hello... → Finished)
                   
Total:             3 RTT before the first HTTP request can be sent
```

**What it does:** This is the baseline cost. For a user on a 3G network with 100ms RTT, that's 300ms of setup before the server even sees the HTTP request. On a slow satellite connection with 600ms RTT, it's 1.8 seconds of pure overhead.

---

### Chunk 4 — Why HTTP/1.1 is skipped entirely

The lecture says:

> "I'm not going to even mention one one because it's deprecated. Nobody uses anymore. Very few people use it."

**What it does:** The section focuses on modern HTTPS configurations. HTTP/1.1 (over TCP + TLS) is considered legacy in this context. The lecture starts at TLS 1.2 as the baseline because:
- TLS 1.0 and 1.1 are deprecated (security vulnerabilities, POODLE, BEAST, etc.)
- The lecture wants to show the evolution: TLS 1.2 → TLS 1.3 → QUIC → 0-RTT configurations
- The focus is on *transport+security handshake configurations*, not the HTTP version layered on top

**Important distinction:** HTTP/1.1 as an application protocol is still widely used, but in this section's context, the lecture is comparing transport+security handshake configurations, and TLS 1.2 over TCP is the starting point.

---

### Chunk 5 — The problem this baseline creates

3 round trips of setup before any data is sent is the problem the rest of Section 4 tries to solve:

| Configuration | Round trips before data |
|---|---|
| TCP + TLS 1.2 | 3 RTT |
| TCP + TLS 1.3 | 2 RTT (1 TCP + 1 TLS) |
| TCP + TFO + TLS 1.3 | 1 RTT (TFO eliminates TCP handshake on repeat) |
| TCP + TLS 1.3 + 0-RTT | 0 RTT (early data sent immediately on repeat) |
| QUIC | 1 RTT (collapses TCP + TLS into one) |
| QUIC + 0-RTT | 0 RTT |

**What it does:** Sets up the motivation for every subsequent lecture in Section 4 — each one tries to shave round trips off this 3-RTT baseline.

---

### Assembly Order — Q2

1. **Chunk 1** — The baseline: TCP handshake → TLS 1.2 handshake → HTTP data (three distinct phases).
2. **Chunk 2** — TLS 1.2 takes ~2 round trips (Client Hello/Server Hello in RTT 1, key exchange/Finished in RTT 2).
3. **Chunk 3** — Total: 3 RTT (1 TCP + 2 TLS) before the first HTTP request.
4. **Chunk 4** — HTTP/1.1 is skipped as deprecated; the lecture focuses on transport+security evolution.
5. **Chunk 5** — The 3-RTT cost is the problem; later lectures reduce it toward 0.

---

## Unit 3 — The 7-Configuration Progression

### Direct Answer

Section 4 lists 7 ways to communicate via HTTPS, arranged in a progression that progressively minimizes round trips. Each lecture builds on the previous one, collapsing or eliminating handshake steps:

| # | Configuration | Round Trips Before Data |
|---|---|---|
| 1 | HTTPS over TCP with TLS 1.2 (Lecture 32) | 3 RTT (1 TCP + 2 TLS) |
| 2 | HTTPS over TCP with TLS 1.3 (Lecture 33) | 2 RTT (1 TCP + 1 TLS) |
| 3 | HTTPS over QUIC / HTTP/3 (Lecture 34) | 1 RTT (collapses TCP + TLS into one QUIC handshake) |
| 4 | HTTPS over TCP Fast Open (TFO) with TLS 1.3 (Lecture 35) | 1 RTT (TFO eliminates TCP handshake on repeat visits) |
| 5 | HTTPS over TCP with TLS 1.3 and 0-RTT (Lecture 36) | 0 RTT on repeat visits (TLS 1.3 early data) |
| 6 | HTTPS over QUIC with 0-RTT (Lecture 37) | 0 RTT on repeat visits (QUIC + TLS 1.3 early data) |

### Chunk 1 — The pattern: minimizing round trips

The unifying theme across all 7 configurations is **reducing round trips before useful data can be sent**. Every handshake (TCP, TLS, QUIC) costs round trips during which no application data flows. The progression moves from:

```
3 RTT (TCP 1.2) → 2 RTT (TCP 1.3) → 1 RTT (QUIC or TFO) → 0 RTT (0-RTT)
```

**What it does:** Each step removes or collapses a handshake, reducing latency — especially on high-latency networks (mobile, satellite, international).

---

### Chunk 2 — The baseline vs the ideal

The baseline (Lecture 32, TCP + TLS 1.2) costs 3 RTT. The ideal (Lecture 37, QUIC + 0-RTT) costs 0 RTT on repeat visits — the client can send encrypted application data in the very first packet.

**What it does:** Shows the full range of optimization, from the traditional expensive handshake to near-instant reconnection.

---

## Unit 4 — QUIC's Collapsing Role

### Direct Answer

QUIC collapses the TCP handshake and TLS handshake into a **single handshake** over UDP. Instead of doing TCP (1 RTT) then TLS (1 RTT) separately, QUIC does both in 1 RTT total — cutting the handshake cost in half compared to TCP + TLS 1.3.

### Chunk 1 — TCP + TLS: two separate handshakes

With TCP + TLS 1.3:

```
TCP handshake:     SYN → SYN-ACK → ACK     (1 RTT)
TLS handshake:     Client Hello → Server Hello → Finished (1 RTT)
Total:             2 RTT before encrypted data
```

TCP and TLS are separate protocols with separate concerns. TCP handles reliability; TLS handles encryption. They don't know about each other.

### Chunk 2 — QUIC: one merged handshake

QUIC runs on UDP and owns the entire stack. It merges the transport handshake and the cryptographic handshake into one:

```
QUIC handshake:    Client Initial (includes crypto) → Server Initial (includes crypto) → Finished (1 RTT)
Total:             1 RTT before encrypted data
```

**What it does:** QUIC collapses two handshakes into one. Because QUIC is built on UDP and controls the full stack, it can negotiate encryption keys and establish the connection simultaneously.

### Chunk 3 — QUIC is secure by default

Unlike TCP + TLS where plaintext TCP is possible, QUIC is **always encrypted**. There's no plaintext QUIC mode — TLS 1.3 is built into the QUIC handshake from the start.

**What it does:** Removes the option of accidentally sending unencrypted traffic. Security is the default, not an opt-in layer.

---

### Assembly Order — Q4

1. **Chunk 1** — TCP + TLS 1.3 requires 2 separate handshakes (2 RTT).
2. **Chunk 2** — QUIC merges transport + crypto into 1 handshake over UDP (1 RTT).
3. **Chunk 3** — QUIC is secure by default; TLS 1.3 is integrated, not layered on top.

---

## Unit 5 — Connection Reuse Economics

### Direct Answer

The lecture's core economic argument: **connection setup is expensive, so keep connections open as long as possible.** Each new connection forces the client and server to repeat pillars 1 (TCP) and 2 (TLS), burning round trips and CPU for no application benefit.

### Chunk 1 — Why setup is expensive

Every new HTTPS connection costs:

- **TCP handshake:** ~1 RTT, kernel socket allocation, file descriptors on both sides
- **TLS handshake:** 1–2 RTTs, certificate verification, asymmetric crypto (key exchange), session setup
- **Zero application data** is transferred during setup — it's pure overhead

On a 100ms RTT network, TCP + TLS 1.2 = 300ms of setup before the first byte of HTML. On a 600ms RTT satellite connection, it's 1.8 seconds.

### Chunk 2 — The cost of tearing down and reopening

When a connection is closed, all that setup cost is lost. The next request must repeat the entire handshake sequence:

```
Connection 1:  TCP handshake → TLS handshake → send data → close
Connection 2:  TCP handshake → TLS handshake → send data → close   (all setup cost repeated)
Connection 3:  TCP handshake → TLS handshake → send data → close   (all setup cost repeated again)
```

### Chunk 3 — Why keep connections open

By keeping a connection alive (keep-alive, multiplexing, QUIC connection ID), you **amortize** the one-time setup cost across many requests:

```
Connection 1:  TCP handshake → TLS handshake → send data → send data → send data → ... → close
                                                   ↑ setup cost paid once, reused N times
```

**What it does:** The more requests you send on one connection, the lower the amortized setup cost per request. This is the economic rationale for HTTP/1.1 keep-alive, HTTP/2 multiplexing, and QUIC connection migration.

### Chunk 4 — The tradeoff

Keeping connections open consumes server resources (file descriptors, memory per connection). The lecture's point: don't open a new connection per request, but also don't keep millions of idle connections open forever. Find the balance based on your workload.

---

### Assembly Order — Q5

1. **Chunk 1** — Setup costs RTT and CPU with zero application benefit.
2. **Chunk 2 — Tearing down wastes the setup investment; reopening repeats it.
3. **Chunk 3** — Keep connections open to amortize setup cost across many requests.
4. **Chunk 4** — Balance: open connections are valuable, but idle connections consume server resources.

---

## Gap Pass — Section 4 Intro Complete

All 5 section-intro questions covered:

| # | Question | Status | Unit |
|---|----------|--------|------|
| 1 | The three pillars of HTTPS (establish connection, encrypt/TLS, send data + close), why each is expensive to repeat | ✅ Documented | Unit 1 |
| 2 | Why TCP + TLS 1.2 first; why HTTP/1.1 is skipped as deprecated | ✅ Documented | Unit 2 |
| 3 | The 7-configuration progression; pattern of minimizing round trips | ✅ Documented | Unit 3 |
| 4 | QUIC's collapsing role vs TCP+TLS | ✅ Documented | Unit 4 |
| 5 | Connection reuse economics; why setup/teardown is expensive | ✅ Documented | Unit 5 |

Key takeaways:
- HTTPS = 3 pillars: TCP connection, TLS encryption, HTTP data (+ close)
- TCP + TLS 1.2 = 3 RTT baseline (the expensive starting point)
- 7 configurations progress from 3 RTT down to 0 RTT
- QUIC collapses TCP + TLS into 1 RTT (secure by default)
- Keep connections open to amortize expensive setup cost

*Status: Complete*

