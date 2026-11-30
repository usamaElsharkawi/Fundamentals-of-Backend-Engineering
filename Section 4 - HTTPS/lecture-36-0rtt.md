# Lecture 36: HTTPS over TCP with TLS 1.3 and 0-RTT

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers **HTTPS over TCP with TLS 1.3 and 0-RTT (Zero Round Trip Time)** — a repeat-connection optimization where the client sends encrypted application data immediately on the first flight, using a pre-shared key (PSK) from a prior TLS 1.3 connection. It walks through why TCP 3-way handshake is still needed, how the PSK extension works, how the client sends Client Hello + GET request together, how the server responds, the latency savings, and the replay attack risk of 0-RTT data.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. TCP 3-way handshake still required | ✅ Documented | Unit 1 |
> | 2. Pre-shared key (PSK) from prior connection | ✅ Documented | Unit 2 |
> | 3. Client sends Client Hello + PSK extension + encrypted GET in first flight | ✅ Documented | Unit 3 |
> | 4. Server responds with Server Hello + decrypted/encrypted response | ✅ Documented | Unit 4 |
> | 5. Latency savings — cutting the "waiting game" | ✅ Documented | Unit 5 |
> | 6. Replay attack risk on 0-RTT data | ✅ Documented | Unit 6 |
>
> | Unit | Content |
> |---|---|
> | **1** | **TCP 3-way handshake still required** — SYN/SYN-ACK/ACK still happens |
> | **2** | **Pre-shared key (PSK)** — shared from prior TLS 1.3 connection, client sends key hint |
> | **3** | **0-RTT first flight** — Client Hello + PSK extension + encrypted GET request together |
> | **4** | **Server response** — Server Hello, accepts PSK, decrypts request, sends encrypted response |
> | **5** | **Latency savings** — no waiting for handshake before data; cuts RTT |
> | **6** | **Replay attack risk** — 0-RTT data can be replayed by attackers; not safe for all operations |

---

## Unit 1 — TCP 3-Way Handshake Still Required

### Direct Answer

0-RTT runs **over TCP**, so the TCP three-way handshake (SYN → SYN-ACK → ACK) still happens first. You cannot skip TCP connection establishment.

```
TCP handshake:
Client → Server: SYN
Server → Client: SYN-ACK
Client → Server: ACK
       [stateful TCP connection established]
```

**What it does:** 0-RTT optimizes the TLS/application layer, not the transport layer. TCP still costs 1 RTT. The innovation is that TLS + application data can piggyback on the first flight after a prior connection.

---

## Unit 2 — Pre-Shared Key (PSK) from Prior Connection

### Direct Answer

0-RTT requires a **prior TLS 1.3 connection** between the same client and server. During that first connection, a **pre-shared key (PSK)** was established. The server shares this key (or a reference to it) with the client, and the client stores it for future connections.

### Chunk 1 — How the PSK is established

On the first TLS 1.3 connection:
```
Client → Server: Client Hello
Server → Client: Server Hello + Certificate + Finished
Client → Server: Finished
       [TLS 1.3 session established, PSK derived and stored by both sides]
```

Both sides now have a shared symmetric key material they can reference later.

### Chunk 2 — Client sends PSK hint

On a repeat connection, the client includes a **PSK extension** in the Client Hello, referencing the previously established key. The server looks up the corresponding PSK.

**What it does:** The client says "I have a key we used before — here's a hint to find it." The server validates the hint and, if it has the matching PSK, can proceed with 0-RTT.

---

## Unit 3 — 0-RTT First Flight: Client Hello + PSK + Encrypted GET

### Direct Answer

This is the core of 0-RTT. Instead of waiting for the TLS handshake to complete before sending data, the client sends the **Client Hello, PSK extension, and encrypted application data** all in the first flight.

```
Client → Server: SYN + Client Hello (with PSK extension) + [TLS-encrypted] GET /index.html
```

**What happens:**
1. Client encrypts the GET request using the PSK-derived symmetric key
2. Client sends it immediately with the Client Hello — no waiting
3. Server receives the Client Hello, sees the PSK extension, validates the key hint
4. Server decrypts the GET request immediately using the same PSK

**What it does:** Application data flows in the first packet. The client doesn't wait for Server Hello or Finished messages before sending its request.

---

## Unit 4 — Server Response: Server Hello + Encrypted Response

### Direct Answer

If the server accepts the PSK, it responds immediately:

```
Server → Client: SYN-ACK + Server Hello (accepts PSK) + [TLS-encrypted] 200 OK + body
```

**What happens:**
1. Server validates the PSK hint against its stored keys
2. Server decrypts the client's GET request using the shared symmetric key
3. Server processes the request
4. Server encrypts the response with the same symmetric key
5. Server sends Server Hello + encrypted response together

The client receives the response, decrypts it, and has the result — all without waiting for a separate handshake round trip.

**What it does:** The server confirms trust ("I trust you, I understood what you're talking about") and delivers the response in the same flight where it accepts the 0-RTT data.

---

## Unit 5 — Latency Savings: Cutting the "Waiting Game"

### Direct Answer

The lecture's core point: **latency is the waiting game.** Round trip time is the problem — you send a request and wait for a response before doing anything. 0-RTT cuts that wait.

### Chunk 1 — The waiting game

```
Standard TLS 1.3 (repeat connection):
RTT 1: Client → Server: Client Hello
       Server → Client: Server Hello + Finished
RTT 2: Client → Server: [encrypted] GET /index.html
       Server → Client: [encrypted] 200 OK + body
Total: 2 RTT before client has the response
```

```
TLS 1.3 + 0-RTT (repeat connection):
RTT 1: Client → Server: Client Hello + PSK + [encrypted] GET /index.html
       Server → Client: Server Hello + [encrypted] 200 OK + body
Total: 1 RTT before client has the response
```

**What it does:** 0-RTT saves 1 RTT on repeat connections. On a 100ms RTT network, that's 100ms saved per request. On a 600ms RTT satellite link, 600ms saved.

### Chunk 2 — Why it matters

The transcript: "This time is the time that kills us. The waiting game, the roundtrip time is the problem. We want to cut that. So if I can cut that and instead of having the send the client on the server, hello and then send waiting, all this time I send the request before."

**What it does:** By sending data before the handshake fully completes, you overlap the handshake with the application request, eliminating idle waiting time.

---

## Unit 6 — Replay Attack Risk on 0-RTT Data

### Direct Answer

0-RTT data (the first flight's GET request) is **vulnerable to replay attacks**. An attacker who captures the 0-RTT packet can replay it to the server, and the server will process it again — because the server decrypts and processes 0-RTT data before the handshake fully confirms the client.

### Chunk 1 — Why replay is possible

```
Attacker captures: Client → Server: [0-RTT encrypted] GET /transfer?amount=1000
Attacker replays:  Client → Server: [same 0-RTT encrypted] GET /transfer?amount=1000
Server processes:  Processes the transfer again (if idempotency not enforced)
```

The server has to decrypt and process 0-RTT data before it knows for certain the client is legitimate (handshake not fully complete). If the same packet is replayed, the server may process it twice.

### Chunk 2 — Mitigation

0-RTT should only be used for **idempotent operations** (GET requests that don't change state) or operations where the application layer handles replay protection (e.g., nonces, sequence numbers, idempotency keys). Non-idempotent operations (POST, DELETE, state-changing requests) should not use 0-RTT.

**What it does:** 0-RTT trades a small security risk for latency savings. It's safe for read-only requests, risky for state-changing ones.

---

### Assembly Order — Lecture 36 Complete

1. **Unit 1** — TCP 3-way handshake still required (SYN/SYN-ACK/ACK)
2. **Unit 2** — PSK from prior TLS 1.3 connection, client sends key hint
3. **Unit 3** — Client sends Client Hello + PSK + encrypted GET in first flight
4. **Unit 4** — Server responds with Server Hello + encrypted response
5. **Unit 5** — Latency savings: 1 RTT vs 2 RTT, cutting the waiting game
6. **Unit 6** — Replay attack risk: 0-RTT data can be replayed; use only for idempotent ops

*Status: Complete*
