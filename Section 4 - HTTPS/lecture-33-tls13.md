# Lecture 33: HTTPS over TCP with TLS 1.3

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers **HTTPS over TCP with TLS 1.3** — how TLS 1.3 improves on TLS 1.2 by reducing the handshake from 2 round trips to 1. It walks through the TCP handshake (still required), the changed Client Hello (client sends key share upfront), the changed Server Hello (server sends certificate + public parameters + cipher in one flight), symmetric key derivation after 1 RTT, certificate validation, and the recommendation to prefer TLS 1.3 unless backward compatibility is needed.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. TCP handshake still required in TLS 1.3 | ✅ Documented | Unit 1 |
> | 2. TLS 1.3 vs TLS 1.2: 1 RTT vs 2 RTT handshake | ✅ Documented | Unit 2 |
> | 3. Client Hello changes in TLS 1.3 | ✅ Documented | Unit 3 |
> | 4. Server Hello changes in TLS 1.3 | ✅ Documented | Unit 4 |
> | 5. Both sides derive symmetric key after 1 RTT | ✅ Documented | Unit 5 |
> | 6. Certificate validation in TLS 1.3 | ✅ Documented | Unit 6 |
> | 7. When to use TLS 1.3 vs TLS 1.2 | ✅ Documented | Unit 7 |
>
> | Unit | Content |
> |---|---|
> | **1** | **TCP handshake still required** — SYN/SYN-ACK/ACK, stateful TCP connection |
> | **2** | **TLS 1.3 vs TLS 1.2** — 1 RTT vs 2 RTT, 2 RTT vs 3 RTT total before data |
> | **3** | **Client Hello changes** — key share upfront, assumes algorithm, handful of exchange algorithms |
> | **4** | **Server Hello changes** — picks algorithm, sends cert + public params + cipher in one flight |
> | **5** | **Symmetric key derivation** — both sides derive key after 1 RTT using ECDHE public parameters |
> | **6** | **Certificate validation** — still happens, just like TLS 1.2 |
> | **7** | **TLS 1.3 vs TLS 1.2 recommendation** — prefer 1.3 unless backward compatibility needed |

---

## Unit 1 — TCP Handshake Still Required

### Direct Answer

TLS 1.3 runs **over TCP**, so the TCP three-way handshake (SYN → SYN-ACK → ACK) still happens first. The client and server establish a stateful TCP connection before any TLS handshake begins.

```
TCP handshake (unchanged from TLS 1.2):
Client → Server: SYN
Server → Client: SYN-ACK
Client → Server: ACK
       [stateful TCP connection established]
```

**What it does:** TLS 1.3 does not replace TCP. It still needs the reliable, ordered byte stream that TCP provides. The TCP handshake costs 1 RTT, same as in TLS 1.2.

---

## Unit 2 — TLS 1.3 vs TLS 1.2: 1 RTT vs 2 RTT

### Direct Answer

The headline difference: **TLS 1.3 completes its handshake in 1 round trip**, while TLS 1.2 takes 2 round trips. Combined with the TCP handshake, that's **2 RTT total** for TLS 1.3 vs **3 RTT total** for TLS 1.2 before encrypted data can flow.

### Chunk 1 — TLS 1.2: 2 RTT for TLS handshake

```
TCP:      1 RTT  (SYN, SYN-ACK, ACK)
TLS 1.2:  2 RTT  (Client Hello → Server Hello... → Client Key Exchange → Server Finished)
          Total: 3 RTT before encrypted data
```

### Chunk 2 — TLS 1.3: 1 RTT for TLS handshake

```
TCP:      1 RTT  (SYN, SYN-ACK, ACK)
TLS 1.3:  1 RTT  (Client Hello with key share → Server Hello with cert + key share)
          Total: 2 RTT before encrypted data
```

**What it does:** TLS 1.3 saves 1 full round trip by moving the client's key share into the first flight. On a 100ms RTT network, that's 100ms saved on every new connection; on a 600ms RTT satellite link, 600ms saved.

---

## Unit 3 — Client Hello Changes in TLS 1.3

### Direct Answer

In TLS 1.2, the Client Hello sends a "buffet" of cipher suites and waits for the server to pick. In TLS 1.3, the client is more proactive: it sends its **key share** (public parameters) upfront and assumes the server will support a modern algorithm.

### Chunk 1 — What the client sends

```
Client → Server: Client Hello (TLS 1.3)
```

It includes:

| Field | TLS 1.3 behavior |
|---|---|
| **Key share** | Client sends its ECDHE public parameters immediately (not waiting for server to pick) |
| **Cipher suites** | "Handful" of supported exchange algorithms (client assumes modern ones) |
| **Extensions** | SNI, supported groups, signature algorithms, etc. |
| **Assumption** | Client assumes the server supports ECDHE and a modern cipher |

The transcript describes it as: "How about since we're using TLS 1.3, I'm going to assume some exchange algorithm here. I have only this handful of exchange algorithm, so let's use the elliptic curve Diffie-Hellman. Here's my public parameters."

**What it does:** The client doesn't wait for the server to choose an algorithm before sending its key share. It sends both the algorithm preference and its public key material in the first flight.

---

## Unit 4 — Server Hello Changes in TLS 1.3

### Direct Answer

In TLS 1.2, the server picks a cipher suite and sends it back, then waits for the client's key exchange message. In TLS 1.3, the server picks the algorithm, generates its key share, and sends **everything back in one flight**: certificate + server public parameters + selected cipher.

### Chunk 1 — What the server sends

```
Server → Client: Server Hello (TLS 1.3)
```

It includes:

| Field | TLS 1.3 behavior |
|---|---|
| **Selected cipher suite** | One suite chosen from the client's list |
| **Certificate** | Server's certificate (for authentication) |
| **Server key share** | Server's ECDHE public parameters |
| **Finished** | Server's Finished message |

The transcript describes it: "The server generates its private parameters of the key exchange and then combine it with the public side of the client. So all of a sudden the server now has the symmetric key. One roundtrip. The server now turns around and send back the certificate... alongside with the selected cipher and alongside with the certificate as well."

**What it does:** The server computes the shared secret immediately (it has client's public parameters from Client Hello + its own private key), then sends back everything the client needs to derive the same key — all in one response.

---

## Unit 5 — Both Sides Derive Symmetric Key After 1 RTT

### Direct Answer

After the single TLS 1.3 round trip, both client and server have derived the same symmetric key locally, without ever transmitting it.

### Chunk 1 — How the client derives the key

1. Client sent its ECDHE public parameters in Client Hello
2. Server sends back its ECDHE public parameters in Server Hello
3. Client combines: `shared_key = f(client_private, server_public)`
4. Client now has the symmetric key

### Chunk 2 — How the server derives the key

1. Server received client's ECDHE public parameters in Client Hello
2. Server generated its own private key and public parameters
3. Server combines: `shared_key = f(server_private, client_public)`
4. Server now has the symmetric key (before even sending Server Hello)

**What it does:** Both sides arrive at the same shared secret through elliptic curve Diffie-Hellman math. An eavesdropper sees both public parameters but cannot compute the shared secret without the private keys.

### Chunk 3 — Encrypted data flows immediately

```
Client → Server: [TLS-encrypted] GET /index.html HTTP/1.1
Server → Client: [TLS-encrypted] HTTP/1.1 200 OK + body
```

Both sides encrypt/decrypt using the derived symmetric key. No additional handshake round trips needed.

---

## Unit 6 — Certificate Validation in TLS 1.3

### Direct Answer

Certificate validation still happens in TLS 1.3, just like TLS 1.2. The server sends its certificate in the Server Hello, and the client verifies it (CA chain, expiration, hostname match via SNI).

The transcript notes: "The client will, of course, need to verify that the certificate is actually valid, right? Just like it does with one point two."

**What it does:** Certificate validation prevents man-in-the-middle attacks. The client confirms it's talking to the real server, not an impostor, before trusting the derived symmetric key.

---

## Unit 7 — When to Use TLS 1.3 vs TLS 1.2

### Direct Answer

**Recommendation: Use TLS 1.3 unless you have a backward compatibility reason not to.**

### Chunk 1 — Why prefer TLS 1.3

- **Faster:** 1 RTT vs 2 RTT for TLS handshake (2 RTT vs 3 RTT total with TCP)
- **More secure:** Forward secrecy is mandatory (only ephemeral key exchanges allowed; no static RSA key exchange)
- **Simpler:** Removed obsolete features (compression, renegotiation, static RSA, etc.)

The transcript: "It's always a good idea to if you can upgrade to 1.3. I don't see any reason not to use 1.3 except compatibility reason."

### Chunk 2 — When to stick with TLS 1.2

- **Backward compatibility:** Old client libraries or servers that don't support TLS 1.3
- **Legacy systems:** Embedded devices, old browsers, outdated operating systems

**What it does:** If both client and server support TLS 1.3, use it. Only fall back to TLS 1.2 when you must interoperate with legacy systems.

---

### Assembly Order — Lecture 33 Complete

1. **Unit 1** — TCP handshake still required (SYN/SYN-ACK/ACK, stateful connection)
2. **Unit 2** — TLS 1.3 = 1 RTT vs TLS 1.2 = 2 RTT (2 RTT vs 3 RTT total)
3. **Unit 3** — Client Hello sends key share upfront, assumes algorithm
4. **Unit 4** — Server Hello sends cert + public params + cipher in one flight
5. **Unit 5** — Both sides derive symmetric key after 1 RTT via ECDHE
6. **Unit 6** — Certificate validation still happens
7. **Unit 7** — Prefer TLS 1.3 unless backward compatibility needed

*Status: Complete*
