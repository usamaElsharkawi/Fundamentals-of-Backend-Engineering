# Lecture 29: gRPC

## Status: In Progress

> ### 📋 Read this before continuing
>
> This lecture covers **gRPC** — Google's Remote Procedure Call framework built on HTTP/2. It walks through the motivation (client library problem), the four communication modes (unary, server streaming, client streaming, bidirectional), Protocol Buffers and code generation from `.proto` files, pros and cons, and when to use gRPC vs REST.
>
> | Question | Status | Covered in |
> |---|---|---|
> | 1. Motivation: the client library problem | ✅ Documented | Unit 1 |
> | 2. gRPC communication modes (unary, server streaming, client streaming, bidirectional) | ✅ Documented | Unit 2 |
> | 3. Protocol Buffers & code generation from `.proto` files | ✅ Documented | Unit 3 |
> | 4. gRPC pros and cons | ✅ Documented | Unit 4 |
> | 5. gRPC vs REST / when to use gRPC | ✅ Documented | Unit 5 |
>
> | Unit | Content |
> |---|---|
> | **1** | **Motivation: the client library problem** — protocol × language combinatorial explosion, maintenance burden, gRPC's one-library-per-language solution |
> | **2** | **gRPC communication modes** — unary (request/response), server streaming, client streaming, bidirectional streaming with use cases |
> | **3** | **Protocol Buffers & code generation** — `.proto` schema, protoc compiler, language-agnostic stubs |
> | **4** | **gRPC pros and cons** — fast binary, one library, streaming vs schema overhead, thick client, no browser support, TCP basket risk |
> | **5** | **gRPC vs REST / when to use** — microservices, service mesh, sidecar; Spotify Hermes → gRPC; when gRPC is overkill |

---

## Unit 1 — Motivation: The Client Library Problem

### Direct Answer

gRPC was invented to solve the **client library maintenance problem**. Every protocol (SOAP, REST, GraphQL, WebSockets, raw TCP/UDP) requires a separate client library per programming language. Enterprises supporting many protocols and languages end up maintaining a combinatorial explosion of libraries — patching, securing, and keeping them compatible becomes unmanageable.

gRPC's solution: **one client library per language**, auto-generated from a single language-agnostic `.proto` schema file via the protocol buffer compiler. You write the schema once, compile it, and get client/server stubs for your language (Node, Python, Go, C#, etc.) — the library is built for you.

### Chunk 1 — Protocol proliferation: every protocol × language needs its own library

```
Protocols:  SOAP, REST, GraphQL, WebSockets, TCP, UDP
Languages:  Node.js, Python, Go, C#, Java, Ruby
```

Each combination of (protocol × language) needs its own client library. If you use SOAP in Node, you need a SOAP Node library. If you use GraphQL in Python, you need a GraphQL Python library.

**What it does:** This creates a combinatorial explosion — the more protocols and languages you support, the more libraries you must maintain.

### Chunk 2 — The maintenance burden: combinatorial explosion

If you support 5 protocols × 6 languages = **30 client libraries** to maintain. Each one:

- Needs security patches when vulnerabilities are found
- Needs bug fixes and updates
- Must stay compatible with server-side protocol changes
- Requires developers who know both the protocol and the language

The lecture describes enterprise systems going "berserk" — maintaining batches of old libraries while adding features and fixing security becomes extremely hard.

**What it does:** Maintenance cost grows with every new protocol and every new language. Teams spend more time maintaining libraries than building features.

### Chunk 3 — gRPC's solution: one library per language, auto-generated

```
You write:  one .proto schema file (language-agnostic)
Compiler:   protoc generates stubs for each language
Result:     gRPC client library for Node, Python, Go, C#, etc.
```

You don't write the client library yourself. You define your service and messages in a `.proto` file, run the protocol buffer compiler, and it generates the client and server stubs in your target language.

**What it does:** Collapses the combinatorial explosion. One schema → many language stubs. Maintenance becomes: update the `.proto` file, regenerate stubs.

---

### Assembly Order

The gRPC motivation assembles like this:

1. **Chunk 1** — Protocol proliferation: every (protocol × language) combination needs its own client library.
2. **Chunk 2** — Maintenance burden: 30+ libraries to patch, secure, and keep compatible; enterprise systems go "berserk."
3. **Chunk 3** — gRPC's solution: one `.proto` schema → compiler generates stubs for every language; one library per language instead of many.

---

## Unit 2 — gRPC Communication Modes: Unary, Server Streaming, Client Streaming, Bidirectional

### Direct Answer

gRPC supports four communication modes over a single HTTP/2 connection. Unlike REST, which is essentially unary-only (one request → one response), gRPC treats streaming as a first-class feature. The mode is defined in the `.proto` file using the `stream` keyword.

| Mode | Client sends | Server sends | Proto signature |
|---|---|---|---|
| Unary | 1 request | 1 response | `rpc X(A) returns (B)` |
| Server streaming | 1 request | 0 to many responses | `rpc X(A) returns (stream B)` |
| Client streaming | 0 to many requests | 1 response | `rpc X(stream A) returns (B)` |
| Bidirectional streaming | Many | Many | `rpc X(stream A) returns (stream B)` |

---

### Chunk 1 — Unary (request/response)

Unary is the classic request/response pattern. The client sends exactly one request, the server processes it and sends back exactly one response, then the stream closes.

**The mental model:** It's a typed function call over the network.

```protobuf
// .proto definition
rpc CreateTodo(TodoRequest) returns (TodoItem);
```

**Client side:**
```javascript
client.createTodo({ text: "laundry" }, (error, response) => {
  // response = { id: 1, text: "laundry" }
});
```

**Server side:**
```javascript
function createTodo(call, callback) {
  const text = call.request.text;
  const id = todos.length + 1;
  callback(null, { id, text });
}
```

**What happens:**
1. Client serializes the `TodoRequest` object into protobuf binary.
2. gRPC wraps it in an HTTP/2 frame on a stream and sends it.
3. Server receives, deserializes, runs the handler, serializes the `TodoItem` response.
4. Server sends back one response on the same stream; stream closes.

**Use case:** Simple CRUD — create a todo, get a user profile, fetch a config value.

**Why it differs from REST unary:** gRPC uses protobuf binary (compact, fast) instead of JSON text, enforces a shared `.proto` schema, and runs on HTTP/2 (multiplexing, no head-of-line blocking).

---

### Chunk 2 — Server streaming

Server streaming: the client sends **one** request, and the server sends back **many** responses over time. The connection stays open until the server explicitly ends it.

**The mental model:** Opening a faucet instead of pouring a single glass of water.

```protobuf
// .proto definition — note the 'stream' keyword on the return type
rpc ReadTodosStream(VoidRequest) returns (stream TodoItem);
```

**Client side:**
```javascript
const stream = client.readTodosStream({});

stream.on('data', (item) => {
  console.log('Received item:', item.text);  // fires for every todo
});

stream.on('end', () => {
  console.log('Server done — no more todos coming');
});
```

**Server side:**
```javascript
function readTodosStream(call) {
  todos.forEach((todo) => {
    call.write(todo);  // send one todo at a time
  });
  call.end();  // close the stream
}
```

**What happens:**
1. Client opens an HTTP/2 stream with one request.
2. Server writes each `TodoItem` via `call.write()` — each write sends one protobuf message.
3. Client's `'data'` event fires for each item as it arrives; client processes immediately.
4. Server calls `call.end()`; client's `'end'` event fires.

**The problem it solves:** The unary `readTodos` returns the entire array at once. With 30,000 todos, the client waits for the whole response before doing anything. Server streaming lets the client show the first todo as soon as it arrives.

**Use cases:** Downloading a large file (chunks), job progress updates ("40% complete"), event feeds/logging, reading huge lists.

---

### Chunk 3 — Client streaming

Client streaming: the client sends **many** requests, and the server sends back **one** response.

**The mental model:** Uploading a file — you send many chunks, get one "done" confirmation.

```protobuf
// .proto definition — note the 'stream' keyword on the input type
rpc UploadTodo(stream TodoItem) returns (TodoResponse);
```

**Client side:**
```javascript
const stream = client.uploadTodo((error, response) => {
  console.log('Upload done:', response);
});

chunks.forEach((chunk) => stream.write(chunk));  // send many chunks
stream.end();  // tell server we're done sending
```

**Server side:**
```javascript
function uploadTodo(call, callback) {
  call.on('data', (chunk) => {
    // process each chunk as it arrives
    storeChunk(chunk);
  });
  call.on('end', () => {
    callback(null, { success: true });  // one response when done
  });
}
```

**Use case:** Uploading a large file, sending telemetry batches, importing CSV data row by row.

---

### Chunk 4 — Bidirectional streaming

Bidirectional streaming: client and server send **many** messages to each other, independently, over one open stream. Neither side waits for the other.

**The mental model:** A phone call — both parties can talk and listen at the same time.

```protobuf
// .proto definition — stream on both sides
rpc Chat(stream TodoItem) returns (stream TodoItem);
```

**Client side:**
```javascript
const stream = client.chat();

stream.write({ text: "hello" });  // client → server

stream.on('data', (msg) => {  // server → client
  console.log('Got:', msg.text);
});
```

**Server side:**
```javascript
function chat(call) {
  call.on('data', (msg) => {
    // process client message
    call.write({ text: "ack: " + msg.text });  // respond anytime
  });
}
```

**Use case:** Chat apps, live collaboration, real-time game state, tickers.

---

### Assembly Order — Communication Modes

1. **Chunk 1** — Unary: one request, one response, typed function call over HTTP/2.
2. **Chunk 2** — Server streaming: one request, many responses, client processes as they arrive.
3. **Chunk 3** — Client streaming: many requests, one response, useful for uploads.
4. **Chunk 4** — Bidirectional streaming: many messages both ways, independent, useful for chat/collaboration.

All four modes run over a single HTTP/2 connection, multiplexed by stream ID.

---

## Unit 3 — Protocol Buffers & Code Generation from `.proto` Files

### Direct Answer

gRPC doesn't require you to write client or server libraries by hand. You define your service and messages in a `.proto` file (Protocol Buffers schema), run the protocol buffer compiler (`protoc` / gRPC tools), and it generates client and server stubs in your target language. The schema is the single source of truth — both client and server compile from the same `.proto` file, guaranteeing type compatibility.

### Chunk 1 — The `.proto` schema file

A `.proto` file defines messages (data structures) and services (RPC methods):

```protobuf
syntax = "proto3";

package todo;

message TodoItem {
  int32 id = 1;
  string text = 2;
}

message TodoRequest {
  string text = 1;
}

message VoidRequest {}

message TodoItems {
  repeated TodoItem items = 1;
}

service TodoService {
  rpc CreateTodo(TodoRequest) returns (TodoItem);
  rpc ReadTodos(VoidRequest) returns (TodoItems);
  rpc ReadTodosStream(VoidRequest) returns (stream TodoItem);
  rpc UploadTodo(stream TodoItem) returns (TodoResponse);
  rpc Chat(stream TodoItem) returns (stream TodoItem);
}
```

**Key concepts:**
- `syntax = "proto3"` — the latest Protocol Buffers version.
- `package todo` — namespace to avoid name collisions.
- `message` — a data structure with typed fields (each field has a number, like `id = 1`).
- `repeated` — how protobuf does arrays (e.g., `repeated TodoItem items`).
- `service` — groups RPC methods.
- `rpc` — defines a method with input and output types.
- There is no `void` — use an empty message (like `VoidRequest`) for no input.

**What it does:** This is the contract. Client and server both read this file and agree on the exact shape of data.

---

### Chunk 2 — The protocol buffer compiler

You don't compile `.proto` files manually with raw `protoc` in the lecture's Node.js example. Instead, gRPC uses `grpc` + `@grpc/proto-loader` at runtime:

```javascript
const grpc = require('grpc');
const protoLoader = require('@grpc/proto-loader');

const packageDefinition = protoLoader.loadSync('./todo.proto', {});
const todoProto = grpc.loadPackageDefinition(packageDefinition);
const todoPackage = todoProto.todo;
```

**What happens:**
1. `protoLoader.loadSync` reads the `.proto` file and parses it into a package definition.
2. `grpc.loadPackageDefinition` converts it into a gRPC object with services and messages.
3. `todoPackage` gives you access to `TodoService`, `TodoItem`, etc.

**In other languages** (Go, Python, etc.), you'd run `protoc` with gRPC plugins to generate `.pb.go`, `_pb2.py`, etc. files. The Node.js approach loads at runtime instead of compile time.

**What it does:** Turns a text schema into usable client/server code without you writing serialization or network code.

---

### Chunk 3 — Language agnosticism

The same `.proto` file compiles to:
- Node.js → JavaScript stubs
- Python → Python stubs
- Go → Go stubs
- C# → C# stubs

A Go server can serve a Node.js client, or vice versa, because they both speak protobuf binary over HTTP/2, defined by the same schema.

**What it does:** This is the polyglot advantage — teams can use different languages for different services, and they all interoperate through the shared `.proto` contract.

---

### Assembly Order — Protocol Buffers & Code Generation

1. **Chunk 1** — Define messages and services in a `.proto` file (single source of truth).
2. **Chunk 2** — Load/compile the schema using proto-loader (Node) or `protoc` (other languages).
3. **Chunk 3** — Generated stubs give you typed client/server functions in your language; same schema works across languages.

---

## Unit 4 — gRPC Pros and Cons

### Direct Answer

gRPC is powerful but not a universal replacement for REST. Its advantages come from HTTP/2 + protobuf binary + one schema. Its disadvantages come from the schema requirement, thick client libraries, lack of native browser support, and operational complexity (proxies, timeouts, TCP basket risk).

---

### Chunk 1 — Pros

**Fast and compact:** Protobuf binary is smaller and faster to parse than JSON text. HTTP/2 binary framing is more efficient than HTTP/1.1 text.

**One client library instead of many:** One `.proto` schema generates stubs for every language. You don't maintain separate SOAP/REST/GraphQL libraries.

**Streaming is native:** Unary, server streaming, client streaming, and bidirectional streaming are all first-class over one connection.

**Request cancellation:** gRPC supports canceling in-flight requests using stream IDs — hard to do with REST (you'd need unique request IDs and backend opt-in).

**Protocol Buffers is powerful:** Strongly typed, schema-enforced, backward/forward compatible when you follow rules (e.g., don't reuse field numbers).

**Service mesh / sidecar friendly:** In cloud-native architectures, sidecar proxies (Envoy, Istio) can handle gRPC termination, load balancing, and retries so your application code doesn't need the gRPC library.

---

### Chunk 2 — Cons

**Schema required:** You must maintain `.proto` files. Some teams find this slows them down compared to REST's schema-less JSON. Breaking changes require discipline (e.g., never reuse field numbers).

**Thick client:** gRPC is a library with its own bugs and security surface. You must keep it updated.

**Proxies are tricky:** Layer-7 reverse proxies need to understand gRPC streams (not just TCP passthrough). It's been done (Nginx, Envoy) but is more complex than HTTP/1.1 proxying.

**No native error handling:** gRPC has status codes, but you must build your own error handling conventions on top.

**No native browser support:** Browsers don't expose low-level HTTP/2 stream APIs to JavaScript. You cannot write browser JS that says "use stream 5." You need a **gRPC-web proxy** that converts browser HTTP/1.1 or HTTP/2 requests to gRPC.

**All eggs in one TCP basket:** gRPC runs over HTTP/2 over TCP. If the TCP connection dies, all streams (unary, server streaming, bidirectional) on that connection die and must be reestablished. This is risky for long-running connections.

---

### Assembly Order — Pros and Cons

1. **Chunk 1** — Pros: fast binary, one library, native streaming, cancel requests, protobuf power, service-mesh friendly.
2. **Chunk 2** — Cons: schema overhead, thick client, proxy complexity, no native error handling, no browser support, TCP basket risk.

---

## Unit 5 — gRPC vs REST / When to Use gRPC

### Direct Answer

Choose gRPC when you control both client and server (especially microservices), need binary efficiency, or need streaming. Choose REST for public APIs, browser-native frontends, or simple use cases where the schema overhead isn't worth it.

---

### Chunk 1 — When to use gRPC

**Microservices (service-to-service):** This is gRPC's sweet spot. Services written in different languages (Go, Python, Node) interoperate through one `.proto` schema. Binary protobuf is efficient on internal networks.

**Streaming workloads:** Live logs, progress bars, chat, file uploads — gRPC's four streaming modes are built for this.

**Service mesh / sidecar:** If you use Istio, Envoy, or Linkerd, the sidecar can handle gRPC load balancing, retries, and TLS termination. Your app code doesn't even need the gRPC library.

**Polyglot teams:** One schema, many languages. The team that owns the schema publishes it; each service team generates stubs in their language.

**Example from the lecture:** Spotify built their own protocol called Hermes. It worked, but only they used it — every new hire had to learn Hermes. They moved to gRPC because "popularity wins": everyone knows gRPC, libraries exist, and the ecosystem is mature.

---

### Chunk 2 — When NOT to use gRPC (use REST instead)

**Browser-native frontend:** No native gRPC support in browsers. You'd need a gRPC-web proxy, adding complexity. REST/JSON works out of the box.

**Public third-party API:** External consumers prefer REST/JSON. They don't want to install a gRPC client or compile `.proto` files.

**Simple application:** If you're building a small CRUD app with few endpoints, gRPC is overkill. REST is simpler to set up and debug.

**Schema-averse teams:** If you want to change your API shape freely without maintaining `.proto` files and worrying about backward compatibility, REST's flexibility wins.

---

### Chunk 3 — The Spotify lesson: popularity matters

Spotify had Hermes, a custom protocol that was "fantastic and flawless" but only used internally. New engineers had to be taught Hermes from scratch. They moved to gRPC not because it was technically superior in every way, but because it's **popular and commonly used** — engineers already know it, libraries exist, and the ecosystem supports it.

**What it does:** Sometimes choosing the popular standard is better than building a perfect custom solution, because hiring, onboarding, and tooling are easier.

---

### Chunk 4 — Decision framework

| Situation | Recommendation |
|---|---|
| Microservices, polyglot, internal | **gRPC** |
| Need streaming (logs, chat, uploads) | **gRPC** |
| Service mesh with sidecar | **gRPC** (sidecar handles it) |
| Browser frontend | **REST** (or gRPC-web proxy) |
| Public API for external developers | **REST** |
| Simple app, few endpoints | **REST** |
| Team wants schema-free flexibility | **REST** |

---

## Gap Pass — Lecture 29 Complete

All units covered:

| # | Question | Status | Unit |
|---|----------|--------|------|
| 1 | Motivation: the client library problem | ✅ Documented | Unit 1 |
| 2 | gRPC communication modes (unary, server streaming, client streaming, bidirectional) | ✅ Documented | Unit 2 |
| 3 | Protocol Buffers & code generation from `.proto` files | ✅ Documented | Unit 3 |
| 4 | gRPC pros and cons | ✅ Documented | Unit 4 |
| 5 | gRPC vs REST / when to use gRPC | ✅ Documented | Unit 5 |

Key takeaways from the transcript:
- gRPC solves the client library maintenance problem: one `.proto` schema → stubs for every language via the proto compiler.
- Four communication modes: unary (1→1), server streaming (1→many), client streaming (many→1), bidirectional (many↔many) — all over one HTTP/2 connection.
- `.proto` file defines messages and services; `repeated` is protobuf's array; no `void` (use empty message).
- Node.js uses `@grpc/proto-loader` at runtime; other languages use `protoc` to generate stubs.
- Pros: fast binary, one library, native streaming, cancel requests, service-mesh friendly.
- Cons: schema required, thick client, proxy complexity, no native error handling, no native browser support, TCP basket risk (all streams die if connection dies).
- Use gRPC for microservices, streaming, polyglot teams; use REST for browsers, public APIs, simple apps.
- Spotify moved from custom Hermes to gRPC because popularity/e ecosystem wins over custom perfection.

*Status: Complete*
