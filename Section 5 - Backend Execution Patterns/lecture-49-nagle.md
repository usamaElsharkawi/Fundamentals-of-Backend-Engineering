# Lecture 49: Nagle's Algorithm and TCP_NODELAY

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers **Nagle's algorithm** — a TCP optimization that buffers small writes and delays sending until either the segment is full (MSS) or all outstanding data is acknowledged. Created in the Telnet days to avoid wasting 40 bytes of TCP/IP header overhead on 1-byte keystrokes, it works by: if there's no unacknowledged data in flight, send immediately; otherwise, buffer small writes until the segment fills to MSS or an ACK returns. The problem: this introduces random, non-deterministic delays — especially for trailing small segments (e.g., the last 620 bytes of a 5000-byte write) that wait for an ACK before being sent, with delay scaling with RTT. The fix is **TCP_NODELAY** — a socket option that disables Nagle's algorithm so data is sent immediately. curl disabled it by default in 2016 after debugging TLS handshake slowness. It's a sender-side only change (client or server, whoever sends).
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. What is Nagle's algorithm? (buffer small writes, wait for MSS full or ACK) | ✅ Documented | Unit 1 |
> | 2. Why was it created? (Telnet: 40-byte overhead for 1-byte keystrokes) | ✅ Documented | Unit 1 |
> | 3. How does it work exactly? (send if no unacked data; buffer until MSS full or ACK) | ✅ Documented | Unit 1 |
> | 4. What's the problem? (random non-deterministic delays; trailing segments wait for ACK) | ✅ Documented | Unit 1 |
> | 5. How to disable it? (TCP_NODELAY socket option; sender-side; curl default since 2016) | ✅ Documented | Unit 1 |
>
> | Unit | Content |
> |---|---|
> | **1** | **Nagle's algorithm** — definition, history, mechanics, the delay problem, TCP_NODELAY fix |

---

## Unit 1 — Nagle's Algorithm and TCP_NODELAY

### Direct Answer

**Nagle's algorithm** is a TCP optimization that buffers small writes and delays sending until either the TCP segment fills to Maximum Segment Size (MSS, typically 1460 bytes) or all previously sent data has been acknowledged. Created in the Telnet days to avoid sending 40 bytes of TCP/IP header overhead for a single 1-byte keystroke, it works on a simple rule: if there is no unacknowledged data in flight, send immediately; otherwise, buffer small writes and wait.

The problem: this introduces **random, non-deterministic delays**. A trailing partial segment (e.g., the last 620 bytes of a 5000-byte write) waits for an ACK before being sent, and that wait scales with network RTT. The fix is **TCP_NODELAY** — a socket option that disables Nagle's algorithm so data is sent immediately without buffering. It's a sender-side only setting (applies to whoever is sending — client or server). curl disabled Nagle by default in 2016 after debugging TLS handshake slowness caused by delayed small segments.

---

### Chunk 1 — What is Nagle's algorithm?

**Definition:** Nagle's algorithm (pronounced "NAY-gull", not "Nigel") is a TCP sender-side optimization that combines small writes into larger segments before transmitting, to reduce the number of small packets on the network.

```
Without Nagle:                    With Nagle:
  Write 1 byte ───► send          Write 1 byte ───► buffer
  Write 1 byte ───► send          Write 1 byte ───► buffer
  Write 1 byte ───► send          Write 1 byte ───► buffer ... → fill MSS → send
  (3 packets, 3×40 byte headers)  (1 packet, 1×40 byte header)
```

**The rule:**
- If **no unacknowledged data** is in flight → send immediately.
- If **unacknowledged data exists** → buffer new small writes; send only when segment reaches MSS or an ACK arrives freeing up the pipe.

**What it does:** Reduces packet count and header overhead by coalescing small writes into full segments, at the cost of potential latency for small trailing writes.

---

### Chunk 2 — Why it was created: the Telnet overhead problem

**The context:** In the Telnet era, users typed one character at a time. Each keystroke generated a TCP segment with:
- TCP header: 20 bytes
- IP header: 20 bytes
- Total overhead: **40 bytes**

**The waste:**
```
User types 'A' (1 byte) → send segment: 1 byte data + 40 bytes header = 41 bytes total
User types Enter (1 byte) → send segment: 1 byte data + 40 bytes header = 41 bytes total
```

**The ratio:** 40 bytes overhead for 1 byte of payload = 4000% overhead. Terrible bandwidth efficiency.

**Nagle's idea:** Don't send each keystroke immediately. Let the user type a full command (e.g., `ls`, directory listing) and buffer the bytes until the segment is full or an ACK confirms previous data was received.

**What it does:** Solves the interactive-typing bandwidth waste problem by coalescing tiny writes into segments worth sending.

---

### Chunk 3 — How it works exactly

**The decision logic at the sender:**

```
Application calls write() or send()
        │
        ▼
Is there unacknowledged data in flight?
        │
        ├─ NO ─────────────────► Send immediately (no buffering)
        │
        └─ YES ─────────────────► Buffer the data
                                      │
                                      ├─ Segment reaches MSS (1460 bytes) ──► Send
                                      │
                                      └─ ACK received for outstanding data ──► Send buffered data
```

**Key conditions:**

| Condition | Action |
|-----------|--------|
| No unacked data in flight | Send immediately, regardless of size |
| Unacked data exists + new write < MSS | Buffer, wait |
| Buffered data reaches MSS | Send the full segment |
| ACK received for outstanding data | Send any buffered data |

**The transcript's summary:** *"Nigel was designed to wait. When you are sender, whether a server or client, you wait for a full packet worth of MSS... While we have acknowledgement why we have data that is not acknowledged only that... if I don't have any data in transit, send immediately."*

**What it does:** The algorithm only delays when there's already outstanding unacknowledged data. If the pipe is clear, small writes go out immediately — so it's not a blanket delay on all traffic.

---

### Chunk 4 — The problem: random, non-deterministic delays

**The core issue:** Nagle's algorithm creates unpredictable latency, especially for the last partial segment of a larger write.

**Example: 5000 bytes, MSS = 1460**

```
5000 bytes ÷ 1460 = 3 full segments (4380 bytes) + 620 bytes remaining

Segment 1 (1460 bytes) ──► full ──► send immediately
Segment 2 (1460 bytes) ──► full ──► send immediately  
Segment 3 (1460 bytes) ──► full ──► send immediately
Segment 4 (620 bytes) ─────► partial ──► BUFFERED, waits for ACK
                                          │
                                          ▼
                                    Wait for ACK of segments 1-3
                                    (delay = RTT)
                                    Then send 620 bytes
```

**The delay:**
- The 620-byte trailing segment is held until an ACK returns.
- Delay = RTT (round-trip time) between sender and receiver.
- Higher RTT → longer delay.
- This is random and non-deterministic from the application's perspective — "the server is not receiving my packets" even though the network is fine.

**The transcript's point:** *"There is a random delays that is really not deterministic... The more latency you have between A and B, the larger the delay because you're going to wait for the act to come back."*

**Worse case — interactive request/response:**
```
Server runs SQL query → sends result row 1 (full segment) ──► send
                                          sends result row 2 (1 byte leftover) ──► BUFFERED
                                                                                  │
                                                                                  ▼
                                                                        Waits for client ACK of row 1
                                                                        Client can't ACK until it processes
                                                                        Deadlock-ish delay
```

**What it does:** Nagle's algorithm can stall small trailing segments for an entire RTT, causing mysterious latency spikes that are hard to debug because the network itself is healthy.

---

### Chunk 5 — How to disable it: TCP_NODELAY

**TCP_NODELAY socket option:** Disables Nagle's algorithm on a socket. When set, the sender transmits data immediately on every write() or send(), without waiting for MSS or ACKs.

```
Socket option: TCP_NODELAY = 1 (enabled)
Effect: Nagle's algorithm disabled → send immediately
Socket option: TCP_NODELAY = 0 (disabled)
Effect: Nagle's algorithm active (default on most OS)
```

**Sender-side only:** TCP_NODELAY is set on the sending socket. Both client and server can be senders — whichever side is transmitting data should set it if low latency is needed.

```
Client sets TCP_NODELAY on its socket ──► client sends immediately
Server sets TCP_NODELAY on its socket ──► server sends immediately
```

**Real-world example — curl:**
- Historically, curl had TCP_NODELAY as an optional setting.
- In 2016, curl flipped the default: **TCP_NODELAY enabled by default** (Nagle disabled).
- Commit message referenced "Badger" (Daniel Stenberg, curl maintainer) debugging TLS handshake slowness caused by delayed small segments.
- Quote: *"We now enable TCP no delay by default and allow applications to switch it off."*

**When to disable:**
- TLS handshakes (many small packets, latency-sensitive)
- Interactive protocols (SSH, Telnet, gaming)
- Request/response protocols where trailing ACKs cause stalls
- Any application where consistent low latency matters more than bandwidth efficiency

**When to keep Nagle enabled:**
- Bulk data transfers where packet count matters more than latency
- Interactive character-by-character protocols over slow links (original Telnet use case)

**What it does:** TCP_NODELAY trades bandwidth efficiency (more small packets, more header overhead) for consistent, low-latency delivery — the right trade-off for most modern backend and client applications.

---

### Assembly Order — Lecture 49 Complete

1. **Chunk 1** — Nagle's algorithm definition: buffer small writes, wait for MSS full or ACK before sending.
2. **Chunk 2** — History: created for Telnet to avoid 40-byte TCP/IP overhead on 1-byte keystrokes.
3. **Chunk 3** — Mechanics: send immediately if no unacked data; buffer and wait for MSS or ACK otherwise.
4. **Chunk 4** — Problem: random non-deterministic delays; trailing partial segments wait for ACK; delay scales with RTT.
5. **Chunk 5** — Fix: TCP_NODELAY socket option disables Nagle; sender-side setting; curl enabled by default in 2016.

**The pattern in summary:**

| Aspect | Behavior |
|--------|----------|
| Nagle's algorithm | Buffers small writes; waits for MSS full or ACK before sending |
| Trigger condition | Only delays when unacknowledged data is in flight |
| Delay source | Trailing partial segment waits for ACK; delay = RTT |
| Pronunciation | "NAY-gull" (not "Nigel") |
| Fix | TCP_NODELAY socket option = 1 |
| Scope | Sender-side only (client or server, whoever transmits) |
| curl default | TCP_NODELAY enabled by default since 2016 |

**When to disable:** TLS handshakes, interactive protocols, request/response services, any latency-sensitive backend.

**When to keep enabled:** Bulk transfers, slow interactive links where packet count dominates cost.

*Status: Complete*
