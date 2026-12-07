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
> | 3. Execution models (single-threaded process, multiple processes, multithreading) | ⬜ Pending | Unit 3 |
> | 4. Process/thread vs CPU competition (I/O bound vs CPU bound, context switching, scheduling, starving) | ⬜ Pending | Unit 4 |
> | 5. How many processes/threads? (rule of thumb: cores = processes/threads) | ⬜ Pending | Unit 5 |
> | 6. Real-world examples (Redis fork + copy-on-write, SQL Server race condition on clustered leaf page) | ⬜ Pending | Unit 6 |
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
