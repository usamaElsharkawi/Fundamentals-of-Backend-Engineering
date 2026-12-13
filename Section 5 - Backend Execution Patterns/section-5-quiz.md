# Section 5 Quiz — Backend Execution Patterns

## Instructions

- **25 MCQ** (multiple choice, single answer) + **25 Essay** (short answer)
- Ordered by coverage sequence: Lectures 38 → 50
- Self-contained — answers can be derived from the lecture files
- Covers: intro/roadmap, process vs thread, connections, socket IO, listener/acceptor/reader roles, single listener-acceptor-reader, single listener-acceptor-multiple-readers, message load balancing, multiple accepter threads, socket sharding, idempotency, Nagle's algorithm, when to use threads

---

## Part 1 — Multiple Choice Questions (25)

### Lecture 38 — Intro/Roadmap

**Q1.** What is the primary focus of Section 5 (Backend Execution Patterns)?

A) TLS handshake variants and cipher suites  
B) How backend processes handle connections, threads, and execution patterns  
C) HTTP/2 stream multiplexing and HPACK compression  
D) gRPC service definition and code generation

**Q2.** Which lectures in Section 5 cover thread execution patterns for connection handling?

A) Lectures 38–40 only  
B) Lectures 43–47 only  
C) Lectures 40–50  
D) Lectures 31–37

---

### Lecture 39 — Process vs Thread

**Q3.** What is a process in backend execution?

A) A lightweight unit of execution sharing memory with other processes  
B) A compiled program in motion with an isolated virtual memory space and PID  
C) A static binary on disk waiting to be executed  
D) A kernel queue for incoming TCP connections

**Q4.** Which of the following is true about process memory isolation?

A) Processes share the same heap by default  
B) Each process has its own isolated virtual memory space  
C) Processes can directly access each other's heap without IPC  
D) Process memory is managed by the client, not the OS

**Q5.** What happens to a process when it performs blocking I/O?

A) It continues executing on the CPU without interruption  
B) It is preempted by the CPU scheduler and waits for I/O completion  
C) It automatically spawns a new thread to handle the I/O  
D) It transfers its memory to another process

**Q6.** How does a process differ from a program?

A) A program is active; a process is static on disk  
B) A program is a static compiled binary on disk; a process is a program in motion  
C) They are identical; the terms are interchangeable  
D) A process is on disk; a program is in memory

---

### Lecture 40 — Connections

**Q7.** What does HTTP/1.1 keep-alive allow?

A) Multiple requests and responses over a single TCP connection  
B) Only one request per connection, then the connection closes  
C) Automatic encryption without TLS  
D) Server-initiated connections to the client

**Q8.** What is head-of-line (HOL) blocking in HTTP/1.1 pipelining?

A) The server cannot send responses until all requests are received  
B) A slow request blocks all subsequent requests on the same connection  
C) The client cannot send new requests until the server acknowledges  
D) TCP segments are reordered by the kernel

**Q9.** Approximately how many concurrent connections does a browser allow per domain in HTTP/1.1?

A) 1  
B) 6  
C) 50  
D) Unlimited

---

### Lecture 41 — Socket IO

**Q10.** What does `read()` return on a connected socket?

A) Parsed HTTP headers  
B) Raw TCP bytes from the client  
C) A complete HTTP request object  
D) JSON-decoded data

**Q11.** What is the difference between socket IO and file IO regarding async behavior?

A) Socket IO is always blocking; file IO is always async  
B) Socket IO is async via epoll/select; file IO may be blocking  
C) Both are always blocking  
D) Both are always async

---

### Lecture 42 — Listener, Acceptor, Reader

**Q12.** What three system calls does a listener perform?

A) `read()`, `write()`, `close()`  
B) `socket()`, `bind()`, `listen()`  
C) `accept()`, `recv()`, `send()`  
D) `connect()`, `read()`, `write()`

**Q13.** What does `accept()` return?

A) The same listening socket file descriptor  
B) A new connected socket file descriptor  
C) The client's IP address only  
D) Nothing — it just queues the connection

**Q14.** Can `read()` be called on a listening socket fd?

A) Yes, it reads incoming connection requests  
B) No, `read()` is only for connected socket fds  
C) Only if `listen()` has not been called yet  
D) Only in non-blocking mode

**Q15.** What is the role of a reader/writer?

A) Creates and binds the listening socket  
B) Calls `accept()` on the listening socket  
C) Calls `read()`/`write()` on connected socket fds  
D) Manages the kernel accept queue

---

### Lecture 43 — Single Listener, Acceptor, Reader

**Q16.** In the single listener/acceptor/reader pattern, how many threads perform all three roles?

A) One thread  
B) Two threads  
C) N threads (one per core)  
D) Zero threads — it's async only

**Q17.** How does Node.js implement the single listener/acceptor/reader pattern?

A) Multiple threads, one per connection  
B) Single-threaded event loop backed by epoll  
C) One process per connection  
D) Blocking I/O on every connection

**Q18.** What is the main problem with a single thread under high load?

A) It cannot drain OS queues fast enough; throughput collapses  
B) It uses too much memory  
C) It cannot bind to port 8080  
D) It cannot use epoll

**Q19.** What is the solution to the single-thread load problem in Node.js?

A) Use blocking I/O  
B) Clustering — multiple single-threaded processes, one per CPU core  
C) Use only HTTP/1.1  
D) Disable epoll

**Q20.** In Node.js clustering, how are connections distributed across workers?

A) Round-robin by the application  
B) By the kernel load-balancing across workers on the shared port  
C) Randomly by the primary process  
D) Only the primary process accepts connections

---

### Lecture 44 — Single Listener, Acceptor, Multiple Readers

**Q21.** In the single listener, single acceptor, multiple readers pattern, what does the acceptor do?

A) Reads and writes data on all connections  
B) Only accepts connections and hands off connected socket fds to reader threads  
C) Creates the listening socket but never calls accept()  
D) Runs a separate event loop per reader thread

**Q22.** What is the key problem with this pattern?

A) The acceptor cannot bind to a port  
B) No true load balancing — a greedy HTTP/2 connection can pin one reader thread while others idle  
C) Reader threads cannot read from sockets  
D) The listening socket cannot accept multiple connections

**Q23.** Why does a greedy HTTP/2 connection pin a reader thread?

A) HTTP/2 uses only one stream per connection  
B) HTTP/2 multiplexes many streams over one connection, keeping the thread busy  
C) HTTP/2 does not use TCP  
D) HTTP/2 connections are rejected by the acceptor

---

### Lecture 45 — Message Load Balancing

**Q24.** In the message load balancing pattern, what does the acceptor hand off to worker threads?

A) Connected socket file descriptors  
B) Parsed request messages (not raw sockets)  
C) Listening socket file descriptors  
D) Kernel accept queues

**Q25.** What additional work does the acceptor perform in message load balancing compared to Lecture 44?

A) Only `accept()` — nothing additional  
B) Reads raw bytes, decrypts, parses into request messages  
C) Creates new listening sockets  
D) Runs the business logic

**Q26.** What is the remaining bottleneck in message load balancing?

A) Worker threads execute too slowly  
B) The single acceptor does all decryption and parsing — a single point of failure  
C) The listening socket cannot bind  
D) Worker threads cannot communicate with each other

**Q27.** What is required to implement message load balancing effectively?

A) A high-level language with garbage collection only  
B) Protocol-aware acceptor, ownership of the full stack, low-level language (C/Rust)  
C) Only HTTP/1.1 support  
D) No socket-level control needed

---

### Lecture 46 — Multiple Accepter Threads

**Q28.** In the multiple accepter threads pattern, how many listening sockets are there?

A) One per thread  
B) One shared by all threads  
C) Zero — connections are handler by the kernel only  
D) Two — primary and backup

**Q29.** What problem occurs when two threads call `accept()` on the same socket simultaneously?

A) Both get the same connected socket fd  
B) They stomp on each other's toes — a mutex/contention problem  
C) The kernel merges the two connections  
D) One thread gets the listening socket, the other gets the connected socket

**Q30.** How does Nginx solve the accept contention problem?

A) By using only one accepter thread  
B) With an accept mutex — lock before `accept()`, unlock after  
C) By rejecting concurrent connections  
D) By using separate ports per thread

**Q31.** After a thread accepts a connection, what does it do?

A) Hands the socket to a random other thread  
B) Owns the connection — reads, writes, and closes it  
C) Closes the socket immediately  
D) Returns it to the accept queue

---

### Lecture 47 — Socket Sharding

**Q32.** What socket option enables multiple listeners on the same IP:port?

A) SO_REUSEADDR  
B) SO_REUSEPORT  
C) SO_KEEPALIVE  
D) TCP_NODELAY

**Q33.** What happens without SO_REUSEPORT when two processes bind the same IP:port?

A) The OS creates separate accept queues  
B) EADDRINUSE — address already in use error  
C) The kernel load-balances automatically  
D) The second process silently replaces the first

**Q34.** With SO_REUSEPORT, how does the OS distribute connections?

A) All connections go to the first process that called listen()  
B) Separate accept queues per listener, distributed by hash/near round-robin  
C) Round-robin by the application layer  
D) Random assignment

**Q35.** What prevents port hijacking with SO_REUSEPORT?

A) Application-level authentication  
B) The Linux kernel requires a special key; unauthorized processes are blocked  
C) SO_REUSEADDR blocks hijackers  
D) Firewall rules

**Q36.** Which tools enable socket sharding by default?

A) Only Node.js  
B) Nginx and Envoy  
C) Only Apache  
D) None — it's never used in production

**Q37.** What load balancing problem remains after socket sharding?

A) Connections are not distributed at all  
B) Load balancing is by connection, not by connection cost — expensive QUIC connections can overload one shard  
C) The kernel cannot create accept queues  
D) SO_REUSEPORT only works with one thread

---

### Lecture 48 — Idempotency

**Q38.** What is idempotency?

A) Executing a request once produces a different result than executing it N times  
B) Executing the same request once or N times produces the same backend state  
C) Automatically retrying failed requests  
D) Caching responses in a CDN

**Q39.** Why is idempotency critical for payment systems?

A) Duplicate payments are merely annoying  
B) Duplicate payments cause financial loss, disputes, and compliance issues  
C) Payments are never retried  
D) Idempotency slows down payments

**Q40.** What is the Idempotency-Key used for?

A) Encrypting the request body  
B) Uniquely identifying a request so the server can detect retries  
C) Compressing the response  
D) Routing to the correct server

**Q41.** What are the two main implementation approaches for idempotency?

A) Caching and compression  
B) Idempotency-Key + lookup table, and upsert (insert-or-update)  
C) Retrying and timeouts  
D) Load balancing and sharding

**Q42.** Is GET naturally idempotent?

A) No, GET always mutates state  
B) Yes, GET is read-only and side-effect free  
C) Only when used with Idempotency-Key  
D) Only over HTTPS

**Q43.** Why should you never use GET to write to the backend?

A) GET cannot carry a request body  
B) Browsers, CDNs, and proxies freely retry and cache GET, causing unintended duplicates  
C) GET is slower than POST  
D) GET requires TLS

---

### Lecture 49 — Nagle's Algorithm

**Q44.** What is Nagle's algorithm designed to solve?

A) Encryption overhead in TLS  
B) Wasting 40 bytes of TCP/IP header on 1-byte writes (Telnet keystrokes)  
C) DNS resolution delays  
D) HTTP/2 stream prioritization

**Q45.** Under what condition does Nagle's algorithm send data immediately without buffering?

A) When the segment reaches MSS  
B) When there is no unacknowledged data in flight  
C) When an ACK is received  
D) When the buffer is half full

**Q46.** What is the main problem with Nagle's algorithm?

A) It sends data too quickly  
B) Random, non-deterministic delays — trailing partial segments wait for an ACK  
C) It cannot work with TLS  
D) It requires SO_REUSEPORT

**Q47.** How do you disable Nagle's algorithm?

A) SO_REUSEPORT  
B) TCP_NODELAY socket option  
C) SO_KEEPALIVE  
D) HTTP/2 multiplexing

**Q48.** Is TCP_NODELAY a sender-side or receiver-side setting?

A) Receiver-side only  
B) Sender-side only  
C) Both sides must set it  
D) Neither side — it's a kernel-wide setting

**Q49.** When did curl make TCP_NODELAY the default?

A) 2010  
B) 2016  
C) 2020  
D) Never

---

### Lecture 50 — When to Use Threads

**Q50.** What are the three properties that make threads beneficial?

A) IO blocking, heavy CPU bound, large volume of small tasks  
B) Encryption, compression, caching  
C) Socket sharding, idempotency, Nagle's algorithm  
D) HTTP/1.1, HTTP/2, HTTP/3

**Q51.** Why is logging often done on a secondary thread?

A) File reads/writes may block the main thread  
B) Logs need encryption  
C) Logs are sent over UDP  
D) The main thread cannot write strings

**Q52.** Can io_uring eliminate the need for threading in file IO?

A) No, io_uring requires threads  
B) Yes, io_uring provides async file IO without blocking threads  
C) Only on Windows  
D) Only for socket IO

**Q53.** Why is socket IO different from file IO regarding threading?

A) Socket IO is always blocking  
B) Socket IO is already async via epoll/select — threads aren't needed for async socket handling  
C) Socket IO uses more memory  
D) Socket IO cannot use io_uring

**Q54.** When is a thread beneficial for CPU-bound work?

A) Never — CPU work should always be on the main thread  
B) When the task starves the rest of the process; offload to a thread on a different core  
C) Only on single-core machines  
D) Only when the task takes less than 1ms

**Q55.** Why use multiple threads for accepting a large volume of connections?

A) One thread cannot accept fast enough; multiple threads increase accept throughput  
B) The kernel only accepts on one thread  
C) Connections cannot be queued  
D) Threads reduce TCP overhead

**Q56.** What can be combined with multiple accepter threads to avoid accept mutex locking?

A) TCP_NODELAY  
B) SO_REUSEPORT (socket sharding)  
C) Idempotency-Key  
D) HTTP/2

**Q57.** Do the challenges of threads (safety, locking, shared state) go away when you decide to use them?

A) Yes, they disappear automatically  
B) No, they persist — threads are only worth it when the benefits justify the complexity  
C) Only on Linux  
D) Only with SO_REUSEPORT

---

## Part 2 — Essay Questions (25)

### Lecture 38 — Intro/Roadmap

**E1.** What is the goal of Section 5 (Backend Execution Patterns), and what execution patterns does it cover from Lecture 38 to Lecture 50?

### Lecture 39 — Process vs Thread

**E2.** Define a process and explain how it differs from a program and from a thread. Include memory isolation and PID in your answer.

**E3.** What happens when a process performs blocking I/O, and how does the CPU scheduler handle it?

---

### Lecture 40 — Connections

**E4.** Explain HTTP/1.1 keep-alive and head-of-line blocking. How do they affect connection usage?

**E5.** Why do browsers limit concurrent connections to about 6 per domain in HTTP/1.1?

---

### Lecture 41 — Socket IO

**E6.** What does `read()` return on a connected socket, and how does this differ from parsed application data?

**E7.** Contrast socket IO and file IO in terms of blocking/asynchronous behavior. Why is socket IO already async while file IO may block?

---

### Lecture 42 — Listener, Acceptor, Reader

**E8.** Describe the three roles in connection handling: listener, acceptor, and reader/writer. What system calls does each use?

**E9.** Can `read()` be called on a listening socket fd? Why or why not?

**E10.** Explain how file descriptor handoff works between threads in the same process versus between processes (SCM_RIGHTS).

---

### Lecture 43 — Single Listener, Acceptor, Reader

**E11.** Draw and explain the flow of a single-threaded Node.js server handling three concurrent clients using epoll. Include fd numbers (fd=3 listening, fd=4/5/6 connected).

**E12.** Why does a single thread get "chatty" under load, and what happens to OS queues when the thread can't drain them fast enough?

**E13.** Explain Node.js clustering: how does the primary process fork workers, how do workers share a port, and how does the kernel load-balance across them?

---

### Lecture 44 — Single Listener, Acceptor, Multiple Readers

**E14.** In the single listener, single acceptor, multiple readers pattern, what does the acceptor do, and what do the reader threads do?

**E15.** Explain why this pattern lacks true load balancing. Use the example of an HTTP/2 connection versus simple HTTP/1.1 connections.

---

### Lecture 45 — Message Load Balancing

**E16.** How does message load balancing differ from connection load balancing (Lecture 44)? What does the acceptor hand off to workers?

**E17.** What additional protocol work does the acceptor perform in message load balancing, and what is the remaining bottleneck?

**E18.** Why is message load balancing difficult to implement in high-level languages like Go or Node.js? What language characteristics are needed?

---

### Lecture 46 — Multiple Accepter Threads

**E19.** In the multiple accepter threads pattern, all threads share one listening socket fd. What contention problem arises, and how does Nginx's accept mutex solve it?

**E20.** After a thread accepts a connection, what happens to that connection? Does the thread hand it off to another thread?

**E21.** Despite the accept mutex overhead, why are multiple accepter threads beneficial under high connection rates?

---

### Lecture 47 — Socket Sharding

**E22.** What is socket sharding, and what socket option enables it?

**E23.** With SO_REUSEPORT, how does the OS create separate accept queues, and how does this eliminate the accept mutex problem?

**E24.** How does the Linux kernel prevent port hijacking with SO_REUSEPORT?

**E25.** What load balancing problem remains after socket sharding, particularly with HTTP/3 QUIC?

---

### Lecture 48 — Idempotency

**E26.** Define idempotency and explain why retries are inevitable in backend systems.

**E27.** Walk through a complete idempotent request flow: client sends POST with Idempotency-Key, server processes first time, client retries, server returns cached result without mutating state again.

**E28.** Compare the two implementation approaches: Idempotency-Key + lookup table versus upsert (insert-or-update). What are the trade-offs?

**E29.** Why is GET naturally idempotent while POST is not? Give an example of a dangerous GET use case.

**E30.** Why do browsers, CDNs, and proxies retry GET freely? What is the consequence of using GET for writes?

---

### Lecture 49 — Nagle's Algorithm

**E31.** What problem did Nagle's algorithm solve in the Telnet days? Quantify the overhead of sending a 1-byte keystroke.

**E32.** Explain the exact decision logic of Nagle's algorithm: when does it send immediately, and when does it buffer?

**E33.** Using a 5000-byte write with MSS=1460, explain why the last 620-byte segment experiences a delay, and how that delay scales with RTT.

**E34.** What is TCP_NODELAY, when should it be enabled, and is it sender-side or receiver-side?

**E35.** Why did curl make TCP_NODELAY the default in 2016?

---

### Lecture 50 — When to Use Threads

**E36.** Define threads, processes, and programs. How do threads share memory, and what complexity does that introduce?

**E37.** Why should threads generally be avoided? List the specific challenges.

**E38.** Explain the IO blocking use case for threads. Why is logging done on a secondary thread, and how does io_uring change the equation?

**E39.** Explain the heavy CPU bound use case. How does offloading to a thread on a different core help the main process?

**E40.** Explain the large volume of small tasks use case. Why does a single process have limited accept throughput, and how do multiple threads help?

**E41.** How does SO_REUSEPORT combine with multiple accepter threads to avoid accept mutex locking?

**E42.** When should you NOT use threads, even if they seem applicable?

---

## Answer Key (MCQ)

| Q | Answer |
|---|--------|
| 1 | B |
| 2 | C |
| 3 | B |
| 4 | B |
| 5 | B |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | B |
| 10 | B |
| 11 | B |
| 12 | B |
| 13 | B |
| 14 | B |
| 15 | C |
| 16 | A |
| 17 | B |
| 18 | A |
| 19 | B |
| 20 | B |
| 21 | B |
| 22 | B |
| 23 | B |
| 24 | B |
| 25 | B |
| 26 | B |
| 27 | B |
| 28 | B |
| 29 | B |
| 30 | B |
| 31 | B |
| 32 | B |
| 33 | B |
| 34 | B |
| 35 | B |
| 36 | B |
| 37 | B |
| 38 | B |
| 39 | B |
| 40 | B |
| 41 | B |
| 42 | B |
| 43 | B |
| 44 | B |
| 45 | B |
| 46 | B |
| 47 | B |
| 48 | B |
| 49 | B |
| 50 | A |
| 51 | A |
| 52 | B |
| 53 | B |
| 54 | B |
| 55 | A |
| 56 | B |
| 57 | B |

---

*End of Section 5 Quiz*
