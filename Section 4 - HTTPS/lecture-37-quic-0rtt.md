# Lecture 37: HTTPS over QUIC with 0-RTT

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers **HTTPS over QUIC with 0-RTT** — the fastest possible HTTPS configuration. It combines QUIC's merged connection+TLS handshake with TLS 1.3's pre-shared key (PSK) 0-RTT, allowing the client to send encrypted application data in the very first flight ("same breath"). It walks through the QUIC handshake + TLS merge, PSK from prior connection, server approval and decryption, why this is the fastest possible configuration, and why it's rarely deployed (only Cloudflare mentioned as managing it effectively).
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. QUIC + 0-RTT: same concept as TLS 1.3 0-RTT but over QUIC | ✅ Documented | Unit 1 |
> | 2. Pre-shared key from prior connection enables 0-RTT | ✅ Documented | Unit 2 |
> | 3. Client sends QUIC handshake + TLS + encrypted GET in same breath | ✅ Documented | Unit 3 |
> | 4. Server approves PSK, decrypts GET, finishes QUIC handshake, replies | ✅ Documented | Unit 4 |
> | 5. Fastest possible configuration — "you cannot go faster than that" | ✅ Documented | Unit 5 |
> | 6. Deployment reality — rare, only Cloudflare mentioned | ✅ Documented | Unit 6 |
>
> | Unit | Content |
> |---|---|
> | **1** | **QUIC + 0-RTT concept** — QUIC version of TLS 1.3 0-RTT, pre-shared key over QUIC |
> | **2** | **Pre-shared key** — shared from prior QUIC/TLS connection, client knows about it |
> | **3** | **Same breath first flight** — QUIC handshake + TLS + encrypted GET all together |
> | **4** | **Server response** — approve PSK, decrypt GET, finish QUIC handshake, send response |
> | **5** | **Fastest possible** — cannot go faster; extreme response time |
> | **6** | **Deployment** — very hard to do; only Cloudflare mentioned as managing effectively |

---

## Unit 1 — QUIC + 0-RTT Concept

### Direct Answer

QUIC with 0-RTT applies the same 0-RTT concept as TLS 1.3, but over QUIC instead of TCP. The client uses a pre-shared key from a prior connection to send encrypted data immediately, while QUIC's merged handshake means the connection setup and cryptographic setup happen together in one flight.

```
QUIC + 0-RTT:
Client → Server: QUIC handshake + TLS (PSK) + [encrypted] GET /index.html   (same breath)
Server → Client: QUIC handshake complete + [encrypted] 200 OK + body
```

**What it does:** This is the culmination of Section 4 — QUIC's merged handshake + TLS 1.3's 0-RTT = zero additional round trips before application data flows.

---

## Unit 2 — Pre-Shared Key from Prior Connection

### Direct Answer

Just like TLS 1.3 0-RTT, QUIC 0-RTT requires a prior connection where a pre-shared key (PSK) was established. The client stores this key (or a reference/hint to it) and presents it on the next connection.

### Chunk 1 — Prior connection

On the first QUIC connection:
```
Client → Server: QUIC handshake + TLS handshake
Server → Client: QUIC handshake complete + TLS complete
       [PSK derived and stored by both sides]
```

### Chunk 2 — Client sends PSK hint

On repeat connections, the client includes the PSK reference in the first flight. The server looks up the matching key.

**What it does:** The client proves it has connected before and can resume encryption immediately without a full handshake.

---

## Unit 3 — Same Breath First Flight

### Direct Answer

The client sends everything in one packet: the QUIC connection setup, the TLS cryptographic parameters (using the PSK), and the encrypted GET request — all "in the same breath."

```
Client → Server: QUIC Initial + TLS Client Hello (PSK extension) + [TLS-encrypted] GET /index.html
```

**What happens:**
1. QUIC connection setup begins
2. TLS uses the PSK (no key exchange round trip needed)
3. GET request is encrypted with the PSK-derived symmetric key
4. All three are sent together in the first QUIC packet

**What it does:** No waiting. The client doesn't pause for the server to acknowledge the connection before sending its request. Everything flows in one flight.

---

## Unit 4 — Server Response: Approve PSK, Decrypt GET, Finish QUIC, Reply

### Direct Answer

The server receives the combined flight, validates the PSK, decrypts the GET request, finishes the QUIC handshake, and sends back the encrypted response.

```
Server → Client: QUIC handshake complete + [TLS-encrypted] 200 OK + body
```

**What happens:**
1. Server validates the PSK hint against stored keys
2. Server decrypts the GET request using the shared symmetric key
3. Server processes the request
4. Server finishes the QUIC handshake (connection now fully established)
5. Server encrypts and sends the response

**What it does:** The server confirms trust, processes the request, and delivers the response — the client gets its result without waiting for separate handshake round trips.

---

## Unit 5 — Fastest Possible Configuration

### Direct Answer

QUIC + 0-RTT is **the fastest you can go**. You cannot reduce round trips below this because:
- QUIC already merges connection + TLS into one handshake
- 0-RTT already sends data in the first flight
- There's nothing left to eliminate

The transcript: "This is the fastest that you can go. You cannot go faster than that... So far, only I say only Cloudflare can can manage to do this effectively in their environment. This is really hard to do."

**What it does:** This represents the theoretical minimum latency for HTTPS — the client sends data immediately and gets a response back in one round trip, with no handshake overhead.

---

## Unit 6 — Deployment Reality

### Direct Answer

QUIC + 0-RTT is extremely difficult to deploy effectively. The transcript notes it's "really hard to do" and only mentions Cloudflare as managing it effectively in their environment.

**What it does:** While theoretically optimal, practical deployment is limited. Most production systems use simpler configurations (TCP + TLS 1.3, QUIC without 0-RTT, etc.) due to complexity, replay attack concerns, and infrastructure requirements.

---

### Gap Pass — Section 4 Complete

All 7 lectures documented:

| # | Lecture | Status |
>|---|---------|--------|
>| 31 | HTTPS Communication Basics (3 pillars) | ✅ Complete |
>| 32 | HTTPS over TCP with TLS 1.2 | ✅ Complete |
>| 33 | HTTPS over TCP with TLS 1.3 | ✅ Complete |
>| 34 | HTTPS over QUIC (HTTP/3) | ✅ Complete |
>| 35 | HTTPS over TCP Fast Open (TFO) with TLS 1.3 | ✅ Complete |
>| 36 | HTTPS over TCP with TLS 1.3 and 0-RTT | ✅ Complete |
>| 37 | HTTPS over QUIC with 0-RTT | ✅ Complete |

**Section 4 progression — round trips before data:**
| Config | RTT |
|---|---|
| TCP + TLS 1.2 | 3 RTT |
| TCP + TLS 1.3 | 2 RTT |
| QUIC / HTTP/3 | 1 RTT |
| TCP + TFO + TLS 1.3 | ~1 RTT (repeat) |
| TCP + TLS 1.3 + 0-RTT | 1 RTT (repeat) |
| QUIC + 0-RTT | ~0-1 RTT (repeat, fastest) |

**Key theme:** Every configuration tries to minimize round trips before data flows. The progression moves from separate TCP+TLS handshakes (3 RTT) to fully merged QUIC+0-RTT (approaching 0 RTT).

*Status: Complete — Section 4 finished. Next section: Backend Execution.*
