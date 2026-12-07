# Lecture 39: The Process and The Thread and How They Compete for CPU Time

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers the fundamental distinction between a process and a thread, how they compete for CPU time, and the execution models (single-threaded, multi-process, multithreading). It walks through what a process is, what a thread is, CPU scheduling and I/O wait preemption, execution pattern examples (Node.js, Nginx, Postgres/MySQL, Redis, SQL Server), and the rule of thumb for how many processes/threads to run.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. What is a process? (instructions, isolated memory/heap, PID, CPU scheduling, I/O wait preemption) | ✅ Documented | Unit 1 |
> | 2. What is a thread? (lightweight process/LWP, shared memory, own ID, mutex/locking) | ✅ Documented | Unit 2 |
> | 3. Execution models (single-threaded process, multiple processes, multithreading) | ✅ Documented | Unit 3 |
> | 4. Process/thread vs CPU competition (I/O bound vs CPU bound, context switching, scheduling, starving) | ✅ Documented | Unit 4 |
> | 5. How many processes/threads? (rule of thumb: cores = processes/threads) | ✅ Documented | Unit 5 |
> | 6. Real-world examples (Redis fork + copy-on-write, SQL Server race condition on clustered leaf page) | ✅ Documented | Unit 6 |
>
> | Unit | Content |
> |---|---|
> | **1** | **What is a process?** — compiled instructions, isolated virtual memory/heap, PID, CPU scheduling, I/O wait preemption |
> | **2** | **What is a thread?** — lightweight process, shares memory with parent, mutex/locking for shared memory |
> | **3** | **Execution models** — single-threaded (Node.js), multiple processes (Nginx), multithreading (Apache, Envoy, SQL Server) |
> | **4** | **CPU competition** — I/O bound vs CPU bound, context switching, scheduler, starving processes |
> | **5** | **How many processes/threads** — rule of thumb: hardware cores = processes/threads |
> | **6** | **Real-world examples** — Redis async snapshot with fork + CoW, SQL Server clustered key mutex contention |

---

## Unit 1 — What is a Process?

### Direct Answer

A process is a running instance of a program. From the CPU's perspective, it is a **set of machine instructions** executed serially, one at a time. It owns an **isolated virtual memory space** (code, data, heap, stack), has a unique **PID** assigned by the OS, and is **scheduled by the CPU** — but gets preempted (kicked off) when it needs to wait for I/O, so other starving processes can use the core.

---

### Chunk 1 — Process = set of compiled machine instructions executed serially

**What are instructions?**
Every program you write (JavaScript, Python, Go, C++, etc.) eventually gets translated into **machine code** — binary instructions the CPU can directly execute. For example, `x = x + 1` might compile to:

```
MOV EAX, [x]      ; load x into register EAX
ADD EAX, 1        ; add 1 to EAX
MOV [x], EAX      ; store result back to x
```

These are CPU instructions (opcode + operands). The CPU doesn't understand "variables" or "functions" — it understands opcodes like `MOV`, `ADD`, `JMP`, `CALL`, `PUSH`, `POP`.

**Where do they come from?**
- **Compiled languages** (Go, Rust, C++): Source → machine code binary at compile time
- **JIT-compiled** (JavaScript V8, Java JVM): Source → bytecode → machine code at runtime
- **Interpreted** (Python, Ruby): Source → bytecode → executed by a VM (which itself is a process running machine code)

Regardless of language, by the time the CPU runs your code, it's a sequence of machine instructions.

**Serial execution (one at a time)**
The CPU executes instructions **one at a time**, in order, unless a control-flow instruction (`JMP`, `CALL`, `RET`, conditional branch) changes the flow.

The CPU uses a **Program Counter (PC)** register that holds the address of the next instruction to execute:

```
PC = 0x1000:  MOV EAX, [x]      → PC advances to 0x1004
PC = 0x1004:  ADD EAX, 1        → PC advances to 0x1008
PC = 0x1008:  MOV [x], EAX      → PC advances to 0x100C
```

Each instruction takes a few clock cycles. The CPU fetches the instruction at PC, decodes it, executes it, then moves PC to the next instruction.

**The instruction cycle:**
1. **Fetch** — read instruction from memory at PC address
2. **Decode** — figure out what operation it is
3. **Execute** — perform the operation (ALU, memory access, etc.)
4. **Store** — write result back to register or memory

This happens millions/billions of times per second, but **always one instruction at a time per CPU core**.

---

### Chunk 2 — Isolated memory / heap

**What "memory" means for a process**

When the lecturer says a process has "isolated memory," it means each process gets its own **virtual address space** — a private range of memory addresses that the OS guarantees only that process can access. Process A cannot read or write Process B's memory directly.

This is enforced by the **MMU (Memory Management Unit)** and the OS page tables, which map virtual addresses (what the process sees) to physical RAM addresses (where data actually lives).

**The memory layout segments**

```
+----------------------+  <-- high addresses
|      Stack           |  <-- grows down; function calls, local vars
|                      |
|      (gap)           |
|                      |
|      Heap            |  <-- grows up; dynamic allocation (malloc/new)
|      [variables]     |
|                      |
|      Data            |  <-- global/static variables
|      Code (Text)     |  <-- compiled machine instructions (read-only)
+----------------------+  <-- low addresses
```

| Segment | Contents |
|---------|----------|
| **Code/Text** | The machine instructions (the "set of instructions" from Chunk 1) |
| **Data** | Initialized global/static variables |
| **Heap** | Dynamically allocated memory at runtime (objects, buffers, etc.) |
| **Stack** | Function call frames, local variables, return addresses |

**Heap example from the lecture — in-memory cache (Redis):**

```
Process: redis-server
Memory:
  Heap: { "key1": "value1", "key2": "value2", ... }  ← all cache data lives here
  Code: [get instruction, set instruction, delete instruction, ...]
  Stack: [handle_client(), process_command(), ...]
```

The cache's key-value pairs live in the **heap** — a dedicated chunk of memory that belongs only to that process. No other process can peek into Redis's heap and read its cached values.

**PID — Process Identifier**

Each process gets a unique **PID** assigned by the OS:

```
PID 1234:  redis-server  (owns heap at 0x55aa1000...)
PID 5678:  nginx          (owns heap at 0x7fff2000...)
```

The OS uses the PID to track the process, schedule it, and enforce memory isolation.

---

### Chunk 3 — CPU scheduling & getting kicked out on I/O wait

**The CPU is a scarce resource**

A CPU core can execute only one instruction stream at a time. On a 4-core machine, only 4 processes can actively execute at any instant. If you have 100 processes, 96 must wait.

**The scheduling deal**

The OS kernel makes a deal with each process:

> "As long as your process has instructions to execute, I'll schedule it on the CPU and give it a slice of CPU time."

But there's a catch:

> "The moment one of your instructions asks for something non-CPU — like reading from disk, waiting for network data, or fetching a large memory block — you get kicked out immediately."

**Why get kicked out?**

Because CPU cycles are precious. If Process A pauses to wait for disk I/O (which might take milliseconds — an eternity in CPU terms), it would be wasteful to let it hog the core while doing nothing. The kernel preempts Process A and gives the core to Process B, which actually has instructions ready to run.

**Context switching**

When Process A gets kicked out and Process B gets the core, the kernel performs a **context switch**:

1. Save Process A's state (registers, PC, stack pointer, etc.) to its process control block
2. Load Process B's saved state
3. Point the CPU at Process B's next instruction

This takes time and is itself overhead — but far less than letting a core sit idle waiting for disk.

**The lecture's key point:**

> "Getting kicked out of the CPU is something you don't want to happen to your process often. Your backend should stick to the CPU as much as possible."

If your backend is constantly doing I/O (disk, network), it gets context-switched out constantly, wasting cycles on switch overhead instead of useful work.

---

### Assembly Order — Unit 1

1. **Chunk 1** — Process = set of compiled machine instructions executed serially via fetch-decode-execute-store cycle, one instruction at a time per core
2. **Chunk 2** — Process owns isolated virtual memory (code/data/heap/stack segments), unique PID, heap holds runtime data (e.g., Redis cache)
3. **Chunk 3** — CPU schedules processes; I/O wait causes preemption and context switch so other processes can use the core

---

## Unit 2 — What is a Thread?

### Direct Answer

A thread is a **lightweight process (LWP)**. Like a process, it has its own serial stream of instructions and a unique ID (TID). Unlike a process, it does **not** own isolated memory — it inherits and shares the parent process's address space (heap, code, data). Because multiple threads read and write the same memory, access to shared variables must be serialized with a **mutex (lock)** to prevent race conditions.

---

### Chunk 1 — Thread = Lightweight Process (LWP) with shared memory

**What is a thread in Linux?**

Linux describes a thread as a **lightweight process (LWP)**. It is not a brand-new isolated memory entity like a process. Instead, it reuses the parent process's entire address space.

```text
PROCESS (PID 1001)                THREAD (TID 5001, child of PID 1001)
--------------                    ------------------------------------
Isolated virtual address space    Shares parent's address space
Own heap, code, data, stack       Own stack only (local variables)
                                  Heap, code, data shared with parent
PID assigned by OS                TID assigned by OS
Scheduled by CPU independently    Scheduled by CPU independently
```

**What it does:**

Creating a thread is far cheaper and faster than `fork()`-ing a process because the OS does not duplicate page tables or copy memory pages. The thread simply lives inside the parent's memory boundaries. The CPU schedules each thread independently, giving it its own slice of execution time.

**The mental model — office analogy:**

- **Process** = a private office with its own filing cabinet, desk, and phone line. Only the person inside can open its drawers. Renting a new office is expensive.
- **Thread** = a worker hired inside that same office. The worker brings their own notebook (stack) and works on their own task list (instruction stream), but shares the office's filing cabinet, desk, and supplies (memory) with everyone else in that office. Hiring a new worker is cheap — you just add a chair at the same desk.

**In one sentence:** A thread is a path of execution that carries its own ID and instruction stack but lives inside — and shares memory with — its parent process.

---

### Chunk 2 — Mutex / locking for shared memory contention

**The problem: race condition**

Because threads share the same heap memory, two threads can read and write the same variable simultaneously. Without protection, this creates a **race condition**: the final value depends on unpredictable timing, not logic.

```c
// SHARED MEMORY - visible to every thread in the process
int balance = 100;

// --- Thread A ---
read balance        // gets 100
balance = 100 - 50  // calculates 50
write balance       // stores 50

// --- Thread B (running at the same time) ---
read balance        // gets 100 (stale, doesn't see A's write yet)
balance = 100 - 50  // calculates 50
write balance       // stores 50

// RESULT: balance is 50, but should be 0 (two withdrawals of 50)
```

**The fix: mutex (mutual exclusion lock)**

A mutex lets only one thread enter the critical section at a time. Others block until the lock is released.

```c
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

// --- Thread A ---
pthread_mutex_lock(&lock);      // acquire lock
read balance;                   // gets 100
balance = 100 - 50;             // 50
pthread_mutex_unlock(&lock);    // release lock

// --- Thread B (waits here until A unlocks) ---
pthread_mutex_lock(&lock);      // blocks until A releases
read balance;                   // gets 50 (sees A's update)
balance = 50 - 50;              // 0
pthread_mutex_unlock(&lock);    // release lock

// RESULT: balance is 0. Correct.
```

**What it does:**

The mutex serializes access to shared memory. Thread A locks, reads, modifies, writes, and unlocks. Thread B cannot read the variable until A is done, so B always sees the most recent value. Without this, increments, decrements, or any read-modify-write on shared state produce corrupted data.

---

### Assembly Order — Unit 2

1. **Chunk 1** — Thread = lightweight process/LWP; inherits parent's address space, shares heap/code/data, has own TID and stack, scheduled independently by CPU
2. **Chunk 2** — Mutex/locking serializes access to shared heap memory to prevent race conditions between threads

---

## Unit 3 — Execution Models

### Direct Answer

There are three ways to structure execution: **single-threaded process** (one process, one thread, simple but one core at a time), **multiple processes** (N isolated processes, each on its own core, high memory overhead), and **multithreading** (one process, N threads sharing memory, lower overhead but mutex required). The choice determines how many CPU cores you can use and how much memory you consume.

---

### Chunk 1 — Three execution models

**Single-threaded process:** One process, one thread. Only one instruction stream executes at a time on one CPU core. No shared memory contention because there's only one thread — no mutex needed. Simple to write, but cannot exploit multiple cores for parallel work.

**Multiple processes:** N processes, each with its own isolated memory space. Each process can be pinned to a different CPU core and execute in parallel. More memory overhead (every process duplicates its address space). Processes can optionally share a separate memory pool, but by default they are isolated.

**Multithreading:** One process, N threads. All threads share the process's heap memory. Threads can be scheduled on different CPU cores and execute concurrently. Less memory overhead than multiple processes (no address space duplication), but threads contend for the same memory — mutexes required.

```text
SINGLE-THREADED PROCESS        MULTIPLE PROCESSES            MULTITHREADING
1 process                      N processes                   1 process
1 thread                       1 thread each                 N threads
Isolated memory                Isolated memory each          Shared memory (heap)
No mutex needed                No cross-process mutex        Mutex required
1 core used at a time          N cores usable (1 per proc)   N cores usable (1 per thread)
Simple                         Complex (IPC for comms)         Complex (locking)
Example: Node.js               Example: Nginx                Example: Apache, Envoy, SQL Server
```

---

### Chunk 2 — Real examples: Node.js, Nginx, Postgres/MySQL

**Node.js — single-threaded process:** Node.js runs one event loop on a single thread. All JavaScript executes on that one thread. It uses a small pool of background threads only for heavy I/O (file system, DNS, crypto), but your application code is single-threaded. No mutex needed for your app code because nothing runs in parallel.

```text
Node.js app
├─ 1 process
├─ 1 thread (event loop)
└─ Shared nothing — no race conditions in your JS code
```

**Nginx — multiple processes:** Nginx spins up multiple worker processes (one per CPU core by default). Each worker is an independent process with its own memory. A master process manages them. Workers don't share application memory — they communicate via shared memory zones only for specific things like rate limiting or caching.

```text
Nginx master (1 process)
├─ Worker 1 (isolated memory, core 1)
├─ Worker 2 (isolated memory, core 2)
├─ Worker 3 (isolated memory, core 3)
└─ Worker 4 (isolated memory, core 4)
```

**Postgres / MySQL — multiple processes with shared buffer pool:** Each connection is handled by a separate process (Postgres) or thread (MySQL, depending on config). All processes share a **shared buffer pool** — one blob of memory where disk pages (tables, indexes) are cached. This is shared memory separate from each process's private address space.

```text
Postgres
├─ Process A (private memory)
├─ Process B (private memory)
├─ Process C (private memory)
└─ SHARED BUFFER POOL (shared memory blob — table pages, index pages)
```

**Key difference:** Nginx workers are mostly isolated (private memory). Postgres/MySQL processes share a common buffer pool in addition to their private memory — giving parallelism on multiple cores while sharing cached data.

---

### Chunk 3 — Memory trade-off: multiple processes vs multithreading

**Multiple processes consume more memory:** Each process gets its own isolated address space — its own code, data, heap, and stack pages. If you spin up 100 processes, the OS must maintain 100 separate page tables and 100 private heaps.

**Multithreading consumes less memory:** All threads live inside one process and share one address space. One heap, one code segment, one set of page tables. Threads only need their own small stack. Spawning 100 threads is far cheaper than spawning 100 processes.

```text
MULTIPLE PROCESSES (e.g., 4 workers)
├─ Process 1: code + data + heap + stack  ≈ 50 MB
├─ Process 2: code + data + heap + stack  ≈ 50 MB
├─ Process 3: code + data + heap + stack  ≈ 50 MB
└─ Process 4: code + data + heap + stack  ≈ 50 MB
   Total: ~200 MB + 4 page tables

MULTITHREADING (e.g., 4 threads in 1 process)
├─ Process 1: code + data + heap          ≈ 50 MB (shared)
├─ Thread 1 stack                          ≈ 1 MB
├─ Thread 2 stack                          ≈ 1 MB
├─ Thread 3 stack                          ≈ 1 MB
└─ Thread 4 stack                          ≈ 1 MB
   Total: ~54 MB + 1 page table
```

**How multiple processes are created — `fork`:** The OS calls `fork()` to duplicate the parent process. The child gets an exact copy of the parent's memory (via copy-on-write optimization, but conceptually a full copy). Each forked process is independent.

**The trade-off:**

| | Multiple processes | Multithreading |
|---|---|---|
| Memory | High (each process duplicates address space) | Low (shared heap, separate stacks only) |
| Isolation | Strong (process A can't crash process B's memory) | Weak (any thread can corrupt shared heap) |
| Communication | IPC needed (pipes, sockets, shared memory) | Direct (read/write shared variables) |
| Safety | No cross-process race conditions | Mutex required for shared memory |
| Core usage | 1 process per core | 1 thread per core |

---

### Assembly Order — Unit 3

1. **Chunk 1** — Three execution models: single-threaded process vs multiple processes vs multithreading
2. **Chunk 2** — Real examples: Node.js (single-threaded), Nginx (multiple processes), Postgres/MySQL (multiple processes + shared buffer pool)
3. **Chunk 3** — Memory trade-off: processes consume more (fork, isolated address spaces), threads consume less (shared heap, separate stacks)

---

## Unit 4 — CPU Competition: I/O Bound vs CPU Bound, Context Switching, Starvation

### Direct Answer

CPU time is a scarce resource. Every process and thread competes for it. The OS scheduler decides who gets the core and for how long. A process that keeps the CPU busy with computation is **CPU bound**; a process that spends most of its time waiting for disk, network, or memory is **I/O bound** and gets preempted (kicked off the CPU) so other starving processes can run. Too many processes on too few cores causes constant context switching and starvation, where most processes sit idle waiting for CPU time that never comes.

---

### Chunk 1 — The CPU is scarce: scheduling deal and preemption

**The CPU is a scarce resource**

A CPU core executes one instruction stream at a time. On a 4-core machine, only 4 processes (or threads) can actively execute at any instant. If you have 100 processes, 96 must wait.

**The scheduling deal**

The OS kernel makes a deal with each process:

> "As long as your process has instructions to execute, I'll schedule it on the CPU and give it a slice of CPU time."

But there's a catch:

> "The moment one of your instructions asks for something non-CPU — like reading from disk, waiting for network data, or fetching a large memory block — you get kicked out immediately."

**Why get kicked out?**

CPU cycles are precious. If Process A pauses to wait for disk I/O (which takes milliseconds — an eternity in CPU terms), it would be wasteful to let it hog the core while doing nothing. The kernel preempts Process A and gives the core to Process B, which actually has instructions ready to run.

**Context switching**

When Process A gets kicked out and Process B gets the core, the kernel performs a **context switch**:

1. Save Process A's state (registers, PC, stack pointer, etc.) to its process control block
2. Load Process B's saved state
3. Point the CPU at Process B's next instruction

This takes time and is itself overhead — but far less than letting a core sit idle waiting for disk.

**The lecture's key point:** "Getting kicked out of the CPU is something you don't want to happen to your process often. Your backend should stick to the CPU as much as possible."

If your backend is constantly doing I/O (disk, network), it gets context-switched out constantly, wasting cycles on switch overhead instead of useful work.

---

### Chunk 2 — I/O bound vs CPU bound

**CPU bound**

A process is CPU bound when it spends most of its time executing instructions — math, hashing, encryption, compression, graphics algorithms.

```text
CPU bound work:
├─ hash write
├─ addition / multiplication
├─ crypto operations
├─ crop-top graphic algorithm
└─ Any tight loop of pure computation
```

These processes rarely get preempted because they don't ask for I/O. They hog the CPU until their time slice expires.

**I/O bound**

A process is I/O bound when it spends most of its time waiting for non-CPU resources — disk reads/writes, network requests, database queries.

```text
I/O bound work:
├─ read from disk
├─ write huge blob to disk
├─ network call (HTTP, RPC, database)
├─ wait for memory fetch from slow storage
└─ Any operation that blocks on external latency
```

These processes get kicked out of the CPU constantly. Each time they issue an I/O request, they're preempted so another process can use the core.

**What your backend actually does matters**

The lecturer's point: "What is your backend actually doing? That's what really matters." A backend doing pure math (CPU bound) behaves very differently from one doing constant database queries (I/O bound) when it comes to scheduling and core utilization.

---

### Chunk 3 — Starving processes, context switch overhead, and the rule of thumb

**Too many processes = starvation**

If you have a 4-core machine and spin up 100 processes:

```text
4 cores:    Core 1 | Core 2 | Core 3 | Core 4
Process:    P1     | P2     | P3     | P4     (executing)
Waiting:    P5-P100 (96 processes waiting in line)
```

Each process gets scheduled briefly, then context-switched out. Most processes spend more time waiting than executing. They are **starving** — ready to run but never getting enough CPU time to make progress.

**Context switch overhead**

Every preemption forces a context switch: save state, load state, flush caches, reload page tables. If you have 100 processes competing for 4 cores, context switches happen constantly. The CPU spends more time switching than computing.

**The rule of thumb**

> "Number of cores = number of processes/threads"

If you have a 4-core machine, spin up 4 processes (or 4 threads). Each gets a dedicated core. If you spin up 100, you don't get 25x performance — you get thrashing and starvation.

**Hyper-threading note**

If hyper-threading is enabled, a core can run 2 hardware threads in parallel. So a 4-core machine with hyper-threading might handle 8 threads. But without hyper-threading, it's 1:1 — one process per core.

---

### Assembly Order — Unit 4

1. **Chunk 1** — CPU is scarce; scheduling deal; preemption on I/O wait; context switch mechanics
2. **Chunk 2** — I/O bound vs CPU bound: definitions, examples, what your backend actually does
3. **Chunk 3** — Starving processes; context switch overhead; rule of thumb (cores = count); hyper-threading note

---

## Unit 5 — How Many Processes/Threads? Rule of Thumb

### Direct Answer

The rule of thumb: **number of hardware cores = number of processes/threads**. One core can execute one instruction stream at a time. If you match process/thread count to core count, every core stays busy without wasteful context switching. Spinning up far more processes than cores causes starvation — processes wait in line for CPU time that never comes. Hyper-threading lets a core run two hardware threads, so a 4-core machine with hyper-threading can handle ~8 threads.

---

### Chunk 1 — One core = one instruction stream at a time

**The hardware limit**

A single CPU core can execute only one instruction stream at any instant. It has one Program Counter, one set of registers, one ALU. It cannot truly run two processes simultaneously.

```text
1 core:
┌─────────────────────────────────────┐
│  PC  |  Registers  |  ALU  | Cache  │  ← ONE set
└─────────────────────────────────────┘
  Can execute: Process A OR Process B, not both at once
```

**What this means for process count**

On a 4-core machine:
- 4 processes = perfect fit (1 per core)
- 1 process = 3 cores idle (wasted)
- 100 processes = 96 waiting, constant context switching (thrashing)

The sweet spot is matching count to cores.

---

### Chunk 2 — Starvation when you exceed cores

**What happens with too many processes**

If you spin up 100 processes on 4 cores:

```text
4 cores:    Core 1 | Core 2 | Core 3 | Core 4
Executing:  P1     | P2     | P3     | P4
Waiting:    P5-P100 (96 processes in line)
```

Each process gets a brief time slice, then gets preempted. With 96 processes waiting, a process might wait a long time before its next turn. They are **starving** — ready to run but starved of CPU time.

**Throughput does not scale linearly**

You might think 100 processes = 25x faster than 4 processes. It's the opposite. More processes = more context switches = more overhead = less useful work per second.

```
Processes    Throughput (relative)
1            1x (3 cores idle)
4            4x (all cores busy, optimal)
100          <4x (thrashing, context switch overhead dominates)
```

---

### Chunk 3 — The rule of thumb and hyper-threading

**The rule**

> "Number of cores = number of processes/threads"

If you have a 4-core machine, spin up 4 processes or 4 threads. Each core gets one dedicated instruction stream. No idle cores, no starvation, minimal context switching.

**How engineers apply it**

- 4-core machine → 4 worker processes (Nginx, Postgres)
- 8-core machine → 8 worker processes
- 16-core machine → 16 worker processes

**Hyper-threading caveat**

If hyper-threading is enabled, each physical core presents 2 logical threads to the OS. The CPU can interleave two instruction streams on one core (one runs while the other waits for memory).

```
4 cores + hyper-threading = 8 logical threads
Rule becomes: 8 threads (or 8 processes) for 4 physical cores
```

But if hyper-threading is disabled, it's strictly 1:1 — one process per core. The lecturer assumes hyper-threading disabled for the baseline rule: **cores = count**.

---

### Assembly Order — Unit 5

1. **Chunk 1** — One core executes one instruction stream at a time; matching count to cores avoids idle cores and thrashing
2. **Chunk 2** — Too many processes cause starvation and throughput collapse; context switch overhead dominates
3. **Chunk 3** — Rule of thumb: hardware cores = processes/threads; hyper-threading doubles logical threads per core

---

## Unit 6 — Real-World Examples

### Direct Answer

Two real-world cases illustrate why process/thread design matters: **Redis** uses `fork()` + copy-on-write (CoW) to take async memory snapshots without blocking the master process, and **SQL Server** suffers mutex contention on clustered index leaf pages when multiple threads insert ordered rows concurrently.

---

### Chunk 1 — Redis: fork + copy-on-write for async snapshots

**The problem**

Redis is an in-memory cache (single process). It can persist data to disk via **asynchronous snapshots** — every few seconds it writes the entire in-memory dataset to disk. But writing 3 GB takes seconds. During that time, if a user changes a key, the snapshot would capture inconsistent data — a key backed up at one value, its related key at another.

```text
PROBLEM: Snapshot during active writes
├─ T=0s:   Snapshot starts, copies key1="A", key2="B"
├─ T=1s:   User changes key1="A" → key1="C"
├─ T=2s:   Snapshot writes key1="C", key2="B"
├─ RESULT: Inconsistent — key1 changed mid-snapshot, snapshot is corrupt
```

**Naive fix that doesn't work: lock memory during snapshot**

Redis could block all writes while snapshotting. But that kills throughput — a `SET` operation takes 3–5 seconds while the 3 GB snapshot writes to disk.

```text
LOCKED MEMORY APPROACH:
├─ User sends SET key1=C
├─ Blocked: "Snapshot in progress, wait 4 seconds"
├─ Throughput collapses, latency spikes
```

**Redis solution: fork + copy-on-write**

Redis forks a child process. The child gets a copy of the parent's memory (via CoW) and runs the snapshot on that copy. The master process keeps accepting writes unchanged.

```text
REDIS SNAPSHOT DESIGN:
├─ Master process (PID 1000): keeps accepting reads/writes, memory keeps changing
│
├─ fork()
│
└─ Child process (PID 2000): reads the frozen memory snapshot, writes to disk
   └─ Writes dump.rdb from copied memory
```

**Copy-on-write (CoW) — the OS trick**

When fork happens, parent and child initially point to the **same physical memory pages**. The OS marks those pages read-only. As long as both only read, no copying happens. The moment either process writes to a page, that page is copied (before the write) so each has its own version.

```text
COPY-ON-WRITE MECHANICS:
├─ T=0: fork() → parent and child share same physical pages (read-only)
├─ T=1: Master writes to key1 → OS copies that page for master, child keeps original
├─ T=2: Child reads key1 → sees original value (consistent snapshot)
├─ T=3: Child writes dump.rdb from its unchanged memory view
├─ RESULT: Snapshot is consistent; master never blocked
```

**The catch: memory cost**

If Redis has 10 GB of memory and the master keeps writing during the snapshot, CoW copies every page that gets modified. If 50% of memory changes during the snapshot, you temporarily need 15 GB (10 GB original + 5 GB copied). For large datasets, fork+CoW can be expensive or even OOM.

**Why this matters:** This is a real production trade-off. Redis chooses fork+CoW because it keeps the master available. The alternative (blocking writes) destroys throughput.

---

### Chunk 2 — SQL Server: clustered key mutex contention on leaf page

**The scenario**

SQL Server has a table with a **primary clustered key** (auto-incrementing ID by default). The clustered key determines physical row order — rows must be stored on disk pages in key order. The **leaf page** is the bottom-level B-tree page that actually contains the data rows.

Multiple application threads insert millions of rows concurrently via multiple connections.

**The problem: all threads write to the same leaf page**

Since inserts are ordered by the clustered key (1, 2, 3, 4, 5...), every new row goes to the same "hot" leaf page — the one at the end of the B-tree. All threads compete to write to that one page.

```text
CLUSTERED KEY INSERT CONTENTION:
├─ Thread 1: insert row ID=1 → goes to leaf page L
├─ Thread 2: insert row ID=2 → goes to leaf page L (same page, right after 1)
├─ Thread 3: insert row ID=3 → goes to leaf page L (same page)
├─ Thread 4: insert row ID=4 → goes to leaf page L (same page)
├─ ...
├─ ALL threads want the same leaf page L at the same time
```

**The race condition (same as the variable example)**

Each thread must:
1. Lock the page (mutex/latch)
2. Read current page state
3. Insert row
4. Write page back
5. Unlock

If two threads interleave without locking, one insert is lost — same `balance = 100; balance = 50` race condition, but at the page level.

**The fix: acquire a mutex (latch) on the page**

SQL Server acquires an exclusive latch on the leaf page. Only one thread writes at a time. Others wait.

```text
LATCH CONTENTION:
├─ Thread 1: latch page L → insert ID=1 → unlock
├─ Thread 2: wait for latch → latch page L → insert ID=2 → unlock
├─ Thread 3: wait for latch → latch page L → insert ID=3 → unlock
├─ ...
├─ All threads serialize on page L
```

**The cost: throughput collapse**

Latch contention is the database equivalent of mutex contention. Threads spend more time waiting than inserting. Throughput drops dramatically under high concurrent insert load.

**The workaround: single connection for writes**

The lecturer's team discovered: if all inserts come through **one connection** (one session), SQL Server uses a single thread for those inserts. One thread locks the page once, inserts all rows, then unlocks — no contention between threads.

```text
WORKAROUND: funnel writes through one connection
├─ 10 connections, 10 threads → 10 threads contend on leaf page → SLOW
├─ 1 connection, 1 thread → 1 thread inserts all rows sequentially → FAST
├─ But you can't always control which connection clients use
```

**SQL Server config: MAXDOP**

You can disable threading at the instance level using `MAXDOP = 1` (max degree of parallelism), forcing single-threaded execution. This eliminates the contention but sacrifices parallelism for other queries.

---

### Assembly Order — Unit 6

1. **Chunk 1** — Redis async snapshot: fork creates child with shared memory via CoW; master keeps accepting writes; child snapshots frozen memory; CoW copies only modified pages; memory cost trade-off
2. **Chunk 2** — SQL Server clustered key: all ordered inserts target same leaf page; race condition on page writes; exclusive latch serializes threads; throughput collapse; workaround: single connection or MAXDOP=1

---
