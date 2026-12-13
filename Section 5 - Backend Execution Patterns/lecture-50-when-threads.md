# Lecture 50: When to Use Threads

## Status: Complete

> ### 📋 Read this before continuing
>
> This lecture covers **when to use threads** — the decision framework for choosing multithreading over single-threaded or single-process architectures. Threads are lightweight processes; processes are programs in motion; programs are static on-disk compiled binaries. Threads are generally avoided due to safety, complexity, shared state management, and locking issues — but they thrive in three specific cases: (1) **IO blocking** — file reads/writes that block the process; offload to a secondary thread so the main thread can continue (e.g., Node.js/libuv logging thread; io_uring can eliminate the need); socket IO differs because it's already async via epoll/select. (2) **Heavy CPU bound** — tasks that starve the rest of the process; offload to a thread on a different core so the main process continues. (3) **Large volume of small tasks** — e.g., accepting many connections; a single process has limited accept throughput, so multiple threads accept/read/process in parallel, ideally with SO_REUSEPORT to avoid accept mutex locking. Threads introduce challenges that don't disappear — they only become worth it when one of these three properties is present.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. What are threads vs processes? | ✅ Documented | Unit 1 |
> | 2. Why avoid threads? (safety, complexity, shared state, locking) | ✅ Documented | Unit 1 |
> | 3. When to use threads: IO blocking | ✅ Documented | Unit 1 |
> | 4. When to use threads: Heavy CPU bound | ✅ Documented | Unit 1 |
> | 5. When to use threads: Large volume of small tasks | ✅ Documented | Unit 1 |
> | 6. When threads are NOT worth it | ✅ Documented | Unit 1 |
>
> | Unit | Content |
> |---|---|
> | **1** | **When to use threads** — definition, avoidance rationale, three use cases (IO blocking, CPU bound, small task volume), when not to use |

---

## Unit 1 — When to Use Threads

### Direct Answer

**Threads** are lightweight processes; **processes** are programs in motion; **programs** are static on-disk compiled binaries. Threads share the same memory space within a process, which makes them efficient but also introduces safety, complexity, shared state management, and locking issues. Because of these costs, threads should be avoided unless the workload has one or more of these three properties:

1. **IO blocking** — file reads/writes that block the executing process until the kernel completes the operation. Offload to a secondary thread so the main thread can resume work (e.g., Node.js/libuv logging thread). io_uring can eliminate the need for threading in file IO. Socket IO differs — it's already async via epoll/select, so threading isn't needed for socket-level async.

2. **Heavy CPU bound** — tasks that consume so much CPU time they starve the rest of the process. Offload to a thread on a different core so the main process continues on its original core.

3. **Large volume of small tasks** — e.g., accepting many concurrent connections. A single process can only accept connections so fast; multiple threads increase accept/read/process throughput. Combine with SO_REUSEPORT (socket sharding) to avoid accept mutex locking.

Threads come with challenges that don't go away — they only become worth pursuing when one of these three cases applies.

---

### Chunk 1 — Threads vs processes vs programs

**The hierarchy:**

| Term | What it is | State |
|------|-----------|-------|
| Program | Static compiled binary on disk | Inactive |
| Process | Program in motion (loaded into memory, has PID, address space) | Active |
| Thread | Lightweight unit of execution within a process | Active (shares process memory) |

```
Program (on disk) ──► loaded ──► Process (in memory)
                               │
                               ├─ Thread 1
                               ├─ Thread 2
                               └─ Thread N
                        (all share process memory, fd table, address space)
```

**Key differences:**

| Aspect | Process | Thread |
|--------|---------|--------|
| Memory | Isolated virtual address space | Shares process memory |
| Creation cost | High (fork/exec, page tables) | Low (stack + context) |
| Communication | IPC needed (pipes, sockets, SCM_RIGHTS) | Direct shared memory access |
| Isolation | Strong (crash doesn't affect others) | Weak (one thread can corrupt shared state) |
| Context switch | Expensive (full address space switch) | Cheap (registers + stack pointer) |

**What it does:** Defines the relationship — threads are the lightweight execution units inside a process, sharing memory but introducing coordination complexity.

---

### Chunk 2 — Why avoid threads?

**The costs of threading:**

| Problem | What it means |
|---------|---------------|
| Safety | Race conditions, data corruption when multiple threads access shared state without synchronization |
| Complexity | Reasoning about interleaved execution is hard; bugs are non-deterministic and hard to reproduce |
| Shared state management | All threads see the same memory; you must carefully design what is shared and what isn't |
| Locking issues | Mutexes/semaphores introduce contention, deadlocks, priority inversion, and performance overhead |

**What it does:** Establishes the default position — threads are not the first choice. Single-threaded or single-process architectures are simpler and safer. Threads are an optimization, not a default.

---

### Chunk 3 — Use case 1: IO blocking

**The problem:** Some file system operations block the calling process. While the kernel performs disk read/write, the process cannot execute any more code.

```
Main thread:  read(file) ──► [BLOCKED waiting for disk]
              [cannot do anything else]
              [main process stalled]
```

**The solution:** Offload the blocking IO to a secondary thread.

```
Main thread:    spawn worker thread for file IO ──► continue serving requests
Worker thread:  read(file) ──► [BLOCKED] ──► write(result) ──► signal main thread
```

**Real-world example — Node.js / libuv:**
- Node.js runs a single-threaded event loop for JavaScript.
- File system operations (`fs.readFile`, `fs.writeFile`) are offloaded to libuv's thread pool.
- The main event loop never blocks on disk IO; worker threads handle it and callback when done.
- Logging is a classic example — write logs on a background thread so the request thread isn't stalled.

**The io_uring alternative:** If you can do file reads/writes asynchronously with io_uring (Linux), you technically don't need threading — the kernel submits and completes IO without blocking the process.

**Socket IO is different:** Socket IO is already asynchronous via epoll/select/kqueue/IOCP. The kernel notifies you when a socket is ready, so you don't need threads just to handle many sockets — one thread with epoll can manage thousands.

**What it does:** Use threads when a specific IO operation is blocking and you can't make it async — offload that work so the main process keeps running.

---

### Chunk 4 — Use case 2: Heavy CPU bound

**The problem:** A CPU-intensive task (encryption, image processing, video encoding, complex computation) consumes 100% of one core, starving the rest of the process.

```
Main thread:  encrypt(large_file) ──► [100% CPU for 5 seconds]
              [cannot handle new requests]
              [cannot respond to other clients]
              [process effectively frozen]
```

**The solution:** Offload the CPU-heavy task to a thread on a different core.

```
Core 1 (Main):    accept connections, handle requests, respond ──► keeps running
Core 2 (Worker):  encrypt(large_file) ──► [100% CPU on Core 2 only]
```

**Key point:** On a multi-core machine, a thread can run on a different core than the main thread. The CPU-bound work consumes Core 2 while Core 1 continues serving the process's normal workload.

**What it does:** Threads let you exploit multi-core parallelism for computation-heavy tasks without blocking the main process's responsiveness.

---

### Chunk 5 — Use case 3: Large volume of small tasks

**The problem:** A single process has limited throughput for accepting and processing many small, independent tasks. Example: accepting thousands of concurrent connections.

```
Single process accept loop:
  accept() → connection 1 → read → process → respond → accept() → connection 2 ...
  [one at a time, limited by single-thread throughput]
```

**The solution:** Spin up multiple threads to accept and process connections in parallel.

```
Thread 1: accept() → conn A → read → process
Thread 2: accept() → conn B → read → process
Thread 3: accept() → conn C → read → process
Thread N: accept() → conn N → read → process
```

**Combine with socket sharding (SO_REUSEPORT):** Multiple threads listen on the same port with separate accept queues, avoiding the accept mutex problem from Lecture 46. Each thread accepts from its own queue — no lock contention.

```
SO_REUSEPORT + N threads:
  Queue 1 ──► Thread 1 ──► accept() → conn → process
  Queue 2 ──► Thread 2 ──► accept() → conn → process
  Queue N ──► Thread N ──► accept() → conn → process
  (no accept mutex needed — each thread has its own queue)
```

**What it does:** Multiple threads increase throughput for high-volume small tasks by parallelizing accept, read, and process across cores. Socket sharding removes the accept bottleneck entirely.

---

### Chunk 6 — When threads are NOT worth it

**The challenges persist:**
- Race conditions still possible
- Shared state still needs management
- Locking still introduces overhead
- Debugging is still harder than single-threaded

**Decision framework:**

| Situation | Use threads? | Reason |
|-----------|-------------|--------|
| Blocking file IO without io_uring | ✅ Yes | Offload blocking work |
| Socket IO with epoll/select | ❌ No | Already async, threads add no value |
| CPU-heavy computation on multi-core | ✅ Yes | Offload to different core |
| Low-volume request handling | ❌ No | Single thread sufficient, threads add complexity |
| High-volume small independent tasks | ✅ Yes | Parallelize across threads |
| Shared mutable state everywhere | ❌ No | Locking complexity outweighs benefit |

**The transcript's bottom line:** *"Keep in mind threads come with challenges and problems so when it is not required. Those challenges don't just go away, it just becomes worth to pursue in these particular cases."*

**What it does:** Threads are a trade-off — only adopt them when one of the three properties (IO blocking, CPU bound, large small-task volume) makes the complexity worthwhile.

---

### Assembly Order — Lecture 50 Complete

1. **Chunk 1** — Threads vs processes vs programs: threads are lightweight execution units inside a process, sharing memory.
2. **Chunk 2** — Why avoid threads: safety, complexity, shared state management, and locking issues make threads the non-default choice.
3. **Chunk 3** — Use case 1: IO blocking — offload blocking file IO to secondary threads (Node.js/libuv pattern); io_uring removes the need; socket IO is already async via epoll.
4. **Chunk 4** — Use case 2: Heavy CPU bound — offload compute-heavy tasks to threads on different cores so the main process stays responsive.
5. **Chunk 5** — Use case 3: Large volume of small tasks — multiple threads accept/read/process in parallel; combine with SO_REUSEPORT to avoid accept mutex.
6. **Chunk 6** — When threads are NOT worth it: challenges persist; only use when one of the three properties justifies the complexity.

**The decision matrix in summary:**

| Property | Threads help? | Example |
|----------|--------------|---------|
| Blocking file IO | ✅ Yes | `fs.readFile` offloaded to libuv thread pool |
| Socket IO (epoll/select) | ❌ No | Already async — one thread handles many sockets |
| Heavy CPU bound | ✅ Yes | Encryption, encoding on separate core |
| Large volume of small tasks | ✅ Yes | Connection accepting with socket sharding |
| Simple low-volume service | ❌ No | Single thread is simpler and safer |

**When to use threads:** One or more of: IO blocking, heavy CPU bound, large volume of small tasks.

**When to avoid threads:** When the workload is simple, low-volume, or already async (socket IO with epoll).

*Status: Complete*
