# Lecture 34: HTTPS over QUIC (HTTP/3)

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers **HTTPS over QUIC (HTTP/3)** — how QUIC replaces TCP and collapses the connection handshake and TLS handshake into a single round trip. It walks through why TCP and TLS were historically separate (different eras, encryption wasn't always assumed), how QUIC combines them, QUIC's UDP-based datagrams that look like a stateful connection, certificate exchange, symmetric key derivation, and encrypted HTTP request/response.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. QUIC replaces TCP — moving from TCP to QUIC/UDP | ✅ Documented | Unit 1 |
> | 2. Combined handshake — connection + TLS in 1 RTT | ✅ Documented | Unit 2 |
> | 3. Why TCP and TLS were separate historically | ✅ Documented | Unit 3 |
> | 4. QUIC over UDP — datagrams that look like a stateful connection | ✅ Documented | Unit 4 |
> | 5. Symmetric key + encrypted HTTP (GET → 200 OK over QUIC) | ✅ Documented | Unit 5 |
>
> | Unit | Content |
> |---|---|
> | **1** | **QUIC replaces TCP** — QUIC replaces TCP as the transport, HTTP/3 runs on QUIC not TCP |
> | **2** | **Combined handshake** — QUIC connection handshake + TLS handshake merged into 1 RTT |
> | **3** | **Historical separation** — TCP invented before TLS/encryption was a concern; separate handshakes were a historical accident |
> | **4** | **QUIC over UDP** — UDP datagrams, but looks like a stateful connection from client/server perspective |
> | **5** | **Encrypted HTTP** — certificate exchange, symmetric key, encrypted GET request and response |

---

## Unit 1 — QUIC Replaces TCP

### Direct Answer

HTTP/3 (referred to as "QUIC" in the transcript) replaces **TCP** as the transport protocol. HTTP/3 does not run over TCP at all — it runs over QUIC, which runs over UDP.

```
HTTP/3:  Client → QUIC → UDP → Internet
HTTP/2:  Client → TCP → TLS → Internet
```

**What it does:** This is the fundamental architectural change. Instead of TCP's reliable byte stream, QUIC builds its own reliability, ordering, and connection semantics on top of UDP datagrams.

---

## Unit 2 — Combined Handshake: Connection + TLS in 1 RTT

### Direct Answer

QUIC merges the transport connection handshake and the TLS cryptographic handshake into **a single round trip**. Instead of doing TCP (1 RTT) then TLS (1 RTT) separately, QUIC does both at once.

### Chunk 1 — The old way: separate handshakes

With TCP + TLS:

```
TCP handshake:     SYN → SYN-ACK → ACK     (1 RTT)
TLS handshake:     Client Hello → Server Hello → Finished (1 RTT)
Total:             2 RTT before encrypted data
```

### Chunk 2 — The QUIC way: one merged handshake

```
QUIC handshake:    Client Initial (connection + crypto) → Server Initial (connection + crypto) → Finished (1 RTT)
Total:             1 RTT before encrypted data
```

**What it does:** The client sends connection setup and cryptographic parameters together. The server responds with connection confirmation, certificate, and its crypto parameters together. Both sides derive the symmetric key after 1 RTT.

### Chunk 3 — Why combine them

The transcript's reasoning: "The reason we had a separate three-way handshake for TCP and a separate handshake for TLS is because they were invented in different era. TCP was invented first and then came TLS because we didn't care about encryption back then. But then in this era it's like, of course we want to encrypt all the time. Why not? Right? So as a result, if you encrypt, then everything is. Why not establish the connection and encrypt at the same time?"

**What it does:** In the modern internet, encryption is the default, not an add-on. QUIC was designed with this assumption — combine connection setup and encryption into one handshake.

---

## Unit 3 — Why TCP and TLS Were Separate Historically

### Direct Answer

TCP was invented in an era when the internet didn't prioritize encryption. TLS was bolted on afterward as a separate layer. This historical separation meant two handshakes, two round trips, two distinct protocols with separate concerns.

### Chunk 1 — Different eras

```
1970s-80s:    TCP invented (reliable transport, no encryption built-in)
1990s:        TLS invented (encryption layered on top of TCP)
2010s+:       QUIC invented (encryption + transport combined from the start)
```

**What it does:** TCP's job was reliable delivery. TLS's job was encryption. They were separate because encryption wasn't part of the original TCP design goals. QUIC was designed when encryption was already assumed to be necessary.

---

## Unit 4 — QUIC Over UDP: Datagrams That Look Stateful

### Direct Answer

QUIC is built on top of **UDP**, which is connectionless and stateless. Each QUIC message is technically a UDP datagram. However, QUIC builds **connection state** at the endpoints, so from the client and server perspective, it looks and behaves like a stateful connection.

### Chunk 1 — UDP underneath

```
QUIC message = UDP datagram
No built-in ordering, no built-in reliability, no built-in connections (at the UDP layer)
```

### Chunk 2 — QUIC adds state on top

QUIC implements at the application/transport layer what TCP provides at the transport layer:
- Connection IDs (to identify connections independent of IP:port)
- Stream multiplexing
- Per-stream reliability and ordering
- Congestion control
- Connection migration

**What it does:** The network sees UDP datagrams. The client and server see a stateful, encrypted, multiplexed connection. The state is maintained at the endpoints, not in the network.

---

## Unit 5 — Symmetric Key + Encrypted HTTP

### Direct Answer

After the single QUIC+TLS handshake, both client and server share a symmetric key. Certificate exchange happens during the handshake. Then HTTP request/response flows encrypted over the QUIC connection.

### Chunk 1 — Certificate exchange

During the QUIC handshake, the server sends its certificate (just like TLS 1.2/1.3). The client validates it (CA chain, hostname, expiration).

### Chunk 2 — Symmetric key derivation

Both client and server derive the same symmetric key from the handshake key exchange. This key is never transmitted — it's derived locally on both sides.

### Chunk 3 — Encrypted GET request → encrypted 200 OK

```
Client → Server: [QUIC-encrypted] GET /index.html HTTP/3
Server → Client: [QUIC-encrypted] HTTP/3 200 OK + body
```

**What it does:** Nobody in the middle can sniff or understand the traffic. The GET request is encrypted with the symmetric key, sent over QUIC. The server decrypts, processes, encrypts the response with the same key, and sends it back.

### Chunk 4 — Stateful from the application perspective

Even though it's UDP datagrams on the wire, the client and server track connection state (sequence numbers, stream IDs, encryption keys, etc.) just like a TCP connection.

---

### Assembly Order — Lecture 34 Complete

1. **Unit 1** — QUIC replaces TCP; HTTP/3 runs over QUIC/UDP, not TCP
2. **Unit 2** — Combined handshake: QUIC connection + TLS merged into 1 RTT
3. **Unit 3** — Historical reason: TCP invented before encryption concern; QUIC designed when encryption is default
4. **Unit 4** — QUIC over UDP: datagrams on wire, stateful connection at endpoints
5. **Unit 5** — Certificate exchange, symmetric key derivation, encrypted GET → 200 OK over QUIC

*Status: Complete*
