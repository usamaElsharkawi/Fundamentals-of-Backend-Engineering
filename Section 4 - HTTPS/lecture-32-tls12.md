# Lecture 32: HTTPS over TCP with TLS 1.2

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers **HTTPS over TCP with TLS 1.2** — the baseline HTTPS handshake. It walks through the TCP three-way handshake, why symmetric keys can't be sent in plaintext, the Client Hello / Server Hello key exchange (RSA, Diffie-Hellman, ECDHE), how both sides derive the same symmetric key, the Finished messages, and the transition to encrypted HTTP request/response.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. TCP three-way handshake (SYN → SYN-ACK → ACK) establishing stateful connection | ✅ Documented | Unit 1 |
> | 2. Symmetric key agreement — why plaintext key transmission fails | ✅ Documented | Unit 2 |
> | 3. Client Hello / Server Hello key exchange — negotiating ciphers and deriving shared key | ✅ Documented | Unit 3 |
> | 4. TLS 1.2 round trip count and Finished messages | ✅ Documented | Unit 4 |
> | 5. From handshake to encrypted HTTP (GET request → 200 OK) | ✅ Documented | Unit 5 |
>
> | Unit | Content |
> |---|---|
> | **1** | **TCP three-way handshake** — SYN, SYN-ACK, ACK; stateful connection on both sides |
> | **2** | **Symmetric key agreement problem** — why you can't send a symmetric key in plaintext |
> | **3** | **Client Hello / Server Hello key exchange** — cipher suite negotiation, key exchange algorithms, shared key derivation |
> | **4** | **TLS 1.2 round trip count** — how many round trips, what happens in each, Finished messages |
> | **5** | **Encrypted HTTP request/response** — symmetric key used to encrypt GET and decrypt response |

---

## Unit 1 — TCP Three-Way Handshake

### Direct Answer

Before any encryption or HTTP data, the client and server establish a reliable TCP connection using the **three-way handshake**: SYN → SYN-ACK → ACK. This creates a stateful connection tracked on both client and server.

### Chunk 1 — SYN: client initiates

```
Client → Server: SYN (synchronize)
```

The client sends a SYN packet with an initial sequence number (e.g., 1000). It's saying "I want to start a connection with you."

**What it does:** Opens the client side of the connection. The client now knows it wants to talk to this server, but the server doesn't know yet — it just received a packet.

### Chunk 2 — SYN-ACK: server acknowledges and initiates

```
Server → Client: SYN-ACK (synchronize-acknowledge)
```

The server receives the client's SYN. It does two things at once:

1. **ACKs the client's SYN** — acknowledges it received the client's initial sequence number (e.g., "I got your 1000, next I expect 1001")
2. **Sends its own SYN** — initiates its side of the connection with its own initial sequence number (e.g., 2000)

It's saying: "I received your request, and I also want to start a connection."

**What it does:** Opens the server side of the connection and confirms the client's SYN in a single packet. The server now knows the client wants to talk, but the client doesn't yet know the server received its SYN — it's waiting for this SYN-ACK.

### Chunk 3 — ACK: client acknowledges server's SYN

```
Client → Server: ACK (acknowledge)
```

The client receives the server's SYN-ACK. It now:

1. **ACKs the server's SYN** — acknowledges it received the server's initial sequence number (e.g., "I got your 2000, next I expect 2001")
2. Does **not** send its own SYN (it already sent one in step 1)

It's saying: "I received your SYN, connection established."

**What it does:** Completes the three-way handshake. The client confirms it received the server's SYN.

### Chunk 4 — Stateful connection

After the three-way handshake completes, both client and server maintain **connection state**:

```
Client state:   ESTABLISHED ← server IP:port
Server state:   ESTABLISHED ← client IP:port
```

Each side tracks:
- **Sequence numbers** — what's been sent and what's expected next
- **Window size** — how much data can be in flight
- **Buffers** — data waiting to be sent or acknowledged

The connection is "stateful" because each side remembers it's in an established conversation with the other. This enables TCP's reliable, ordered byte delivery — packets can arrive out of order, and TCP reassembles them using sequence numbers.

**What it does:** Enables reliable, ordered data transfer. Both sides know the connection is active and track its state.

### Chunk 5 — Unencrypted so far

At this point, the TCP connection exists but carries **plaintext**. Nothing is encrypted yet.

```
TCP connection: ESTABLISHED
Encryption:     NONE
Data sent:      nothing useful yet
```

Any data sent now could be sniffed by anyone on the network path (routers, ISPs, public Wi-Fi). The pipe is open, but it's transparent — like a postcard anyone can read.

**What it does:** Sets up the transport pipe but not the security. That's what TLS 1.2 is for next — layering encryption on top of this established TCP connection.

---

### Assembly Order — Unit 1

1. **Chunk 1** — Client sends SYN to initiate.
2. **Chunk 2** — Server replies SYN-ACK, acknowledging client and initiating its own side.
3. **Chunk 3** — Client sends ACK, acknowledging server's SYN.
4. **Chunk 4** — Both sides now hold connection state (stateful connection).
5. **Chunk 5** — Connection is established but unencrypted; ready for TLS handshake.

---

## Unit 2 — Symmetric Key Agreement Problem

### Direct Answer

HTTPS uses symmetric encryption (AES, ChaCha20) for the actual data — it's fast, but the **same key** encrypts and decrypts. Both client and server must possess the identical key. The problem: you can't send that key over the plaintext TCP connection, because anyone sniffing the network would get it and decrypt everything.

### Chunk 1 — Symmetric encryption: same key locks and unlocks

```
Plaintext + Key → Ciphertext
Ciphertext + Key → Plaintext
```

Both client and server must possess the **identical** key. Symmetric encryption is fast and efficient for bulk data, but it creates a bootstrap problem: how do two parties who have never met agree on the same secret key?

### Chunk 2 — The problem: you can't send the key in plaintext

If the client generates a symmetric key and sends it to the server over the plaintext TCP connection:

```
Client → Server: "Here's my key: K123"   ← plaintext, visible to anyone
```

Anyone on the network path (routers, ISP, public Wi-Fi, attacker) can sniff it. Once they have K123, they can decrypt all subsequent "encrypted" traffic.

**The key agreement problem:** How do two parties agree on the same secret key, without ever transmitting that key over the network?

---

## Unit 3 — Client Hello / Server Hello Key Exchange

### Direct Answer

Instead of transmitting the symmetric key, the client and server perform a **key exchange** during the TLS handshake. They exchange public parameters and mathematically derive the same shared secret independently. The symmetric key is never sent over the wire — it's **derived locally** on both sides from exchanged public values.

### Chunk 1 — Client Hello: what the client sends

After the TCP connection is established (plaintext), the client starts the TLS handshake with **Client Hello**:

```
Client → Server: Client Hello
```

It contains a "buffet" of what the client supports:

| Field | What it is |
|---|---|
| **TLS version** | e.g., TLS 1.2 (the highest the client supports) |
| **Random** | 32 bytes of randomness (used later in key derivation) |
| **Session ID** | empty for a new connection, or an ID to resume a previous session |
| **Cipher suites** | List of combinations the client supports: `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`, `TLS_RSA_WITH_AES_256_CBC_SHA`, etc. |
| **Compression methods** | (usually null in modern TLS) |
| **Extensions** | SNI (Server Name Indication — which hostname), supported groups, signature algorithms, etc. |

**SNI (Server Name Indication):** Tells the server which hostname the client is requesting. This matters because one IP can host many websites (virtual hosting), and the server needs to know which certificate to present.

**What it does:** The client says "Here's everything I can do — pick what works for you." No encryption yet, no keys sent.

### Chunk 2 — Server Hello: what the server responds with

```
Server → Client: Server Hello
```

The server picks one option from the client's "buffet" and responds with:

| Field | What it is |
|---|---|
| **TLS version** | The version to use (e.g., TLS 1.2) |
| **Random** | 32 bytes of server randomness |
| **Session ID** | Same as client's (new) or reused (resumed) |
| **Cipher suite** | **One** suite chosen from the client's list (e.g., `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`) |
| **Compression** | Usually null |
| **Extensions** | May include SNI echo, etc. |

**The critical choice:** The server selects exactly **one** cipher suite from the client's list. This determines:
- Key exchange algorithm (ECDHE, RSA, DH)
- Symmetric encryption (AES-128-GCM, ChaCha20-Poly1305, etc.)
- MAC/hash (SHA256, etc.)

**What it does:** The server says "I choose this cipher suite." The choice locks in both key exchange and symmetric encryption for this session.

### Chunk 3 — Key exchange algorithms: RSA vs Diffie-Hellman vs ECDHE

Once the cipher suite is chosen, the client and server perform key exchange to derive a shared symmetric key **without sending it**. Three common approaches in TLS 1.2:

#### A) RSA key exchange
```
Server sends its certificate (contains server's public key)
Client generates a "pre-master secret" (random)
Client encrypts pre-master secret with server's public key → sends to server
Server decrypts with its private key → gets pre-master secret
Both sides: master_key = f(pre-master_secret, client_random, server_random)
```
**Problem:** No forward secrecy. If the server's private key is later stolen, all past sessions can be decrypted.

#### B) Diffie-Hellman (DH) key exchange
```
Both agree on public numbers: g (generator) and p (prime)

Client: picks private a, sends A = g^a mod p
Server: picks private b, sends B = g^b mod p

Client computes: shared = B^a mod p = g^(ab) mod p
Server computes: shared = A^b mod p = g^(ab) mod p
→ Both arrive at same shared secret locally
```
**What it does:** Shared key is derived mathematically, never transmitted. An eavesdropper sees g, p, A, B but cannot compute g^(ab) without knowing a or b (discrete log problem).

#### C) ECDHE (Elliptic Curve Diffie-Hellman Ephemeral)
Same math as DH but on elliptic curves. "Ephemeral" means new key pairs per session — provides **forward secrecy** (compromising long-term keys doesn't expose past sessions). This is the modern recommended choice.

**What it does:** All three methods let client and server arrive at the same shared secret independently, without ever transmitting the key itself. The server's certificate authenticates the server (prevents man-in-the-middle), and the key exchange establishes the shared secret.

### Chunk 4 — Finished messages and round trip count

After key exchange, both sides send **Finished** messages to confirm the handshake succeeded and keys match:

```
Client → Server: Change Cipher Spec + Encrypted Finished
Server → Client: Change Cipher Spec + Encrypted Finished
```

The "Change Cipher Spec" says "I'm switching to encrypted mode now." The "Finished" message is encrypted with the new symmetric key and contains a hash of all handshake messages so far. If both sides can decrypt and verify each other's Finished, they know:
1. They derived the same keys
2. No one tampered with the handshake

**Round trip count for TLS 1.2 (full handshake):**

```
Round Trip 1:
Client → Server: Client Hello
Server → Client: Server Hello + Certificate + Server Key Exchange + Server Hello Done

Round Trip 2:
Client → Server: Client Key Exchange + Change Cipher Spec + Finished
Server → Client: Change Cipher Spec + Finished
```

**Total: 2 round trips** after the TCP handshake (1 RTT). Combined with TCP's 1 RTT, that's **3 RTT total** before encrypted HTTP data can flow.

### Chunk 5 — From handshake to encrypted HTTP (GET request → 200 OK)

Now both sides have the same symmetric key and have confirmed it via Finished messages. The encrypted channel is open.

**Client sends encrypted GET request:**
```
Client → Server: [TLS-encrypted] GET /index.html HTTP/1.1
                 Host: example.com
```

**Server decrypts, processes, responds:**
```
Server → Client: [TLS-encrypted] HTTP/1.1 200 OK
                 Content-Type: text/html
                 Content-Length: 2048
                 <html>...</html>
```

**What happens:**
1. Client serializes the HTTP request, encrypts it with the symmetric key (e.g., AES-128-GCM), wraps it in a TLS record, sends over the TCP connection.
2. Server receives the TLS record, decrypts with the same symmetric key, recovers the plaintext HTTP request.
3. Server processes the request (reads file, runs application logic), serializes the HTTP response, encrypts with the same symmetric key, sends back.
4. Client decrypts, gets the HTML body.

**What it does:** This is Pillar 3 (send data) — actual application data flows, now encrypted. All subsequent requests on this connection reuse the same symmetric key (no new handshake needed) until the connection closes.

---

## Unit 4 — TLS 1.2 Round Trip Count and Finished Messages

*(Covered within Unit 3, Chunks 4 — see above for full details.)*

**Total round trips:**
- TCP handshake: 1 RTT
- TLS 1.2 handshake: 2 RTT
- **Grand total: 3 RTT** before the first encrypted HTTP request can be sent

---

## Unit 5 — Encrypted HTTP Request/Response

*(Covered within Unit 3, Chunk 5 — see above for full details.)*

Once the symmetric key is established and confirmed via Finished messages, HTTP request/response flows encrypted over the same TCP connection:
- Client encrypts GET request with symmetric key → sends over TLS
- Server decrypts, processes, encrypts response → sends back over TLS
- Client decrypts, receives HTML/JSON/etc.

All subsequent requests reuse the same symmetric key and the same TCP connection (keep-alive) until the connection closes.

---

### Assembly Order — Lecture 32 Complete

1. **Unit 1** — TCP three-way handshake: SYN → SYN-ACK → ACK, stateful connection, unencrypted pipe
2. **Unit 2** — Symmetric key agreement problem: can't send key in plaintext, need key exchange
3. **Unit 3** — Client Hello / Server Hello key exchange: cipher suites, SNI, RSA/DH/ECDHE, shared key derivation
4. **Unit 4** — TLS 1.2 round trip count: 2 RTT for TLS + 1 RTT for TCP = 3 RTT total; Finished messages confirm keys match
5. **Unit 5** — Encrypted HTTP: GET → 200 OK over symmetric-key channel, connection reuse via keep-alive

*Status: Complete*
