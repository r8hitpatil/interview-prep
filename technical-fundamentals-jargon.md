# Technical Fundamentals & Interview Jargon Cheat Sheet

A quick-reference guide to the core concepts and technical jargon behind your resume and `D:\asaas\saas` project—designed for "What is X?", "Why X over Y?", and "How does X work under the hood?" interview questions.

---

## 1. Real-Time, Networking & Push

- **Short Polling vs. Long Polling:**
  - *Short Polling:* Client sends HTTP requests at fixed intervals (e.g., every 3s). Simple, but wastes bandwidth and server resources when there's no new data.
  - *Long Polling:* Client sends a request, and the server holds it open until new data arrives (or it times out), then the client immediately opens a new request. Lower latency than short polling, but still has HTTP header overhead per message.
- **SSE (Server-Sent Events):**
  - Unidirectional (server → client) streaming over a single long-lived HTTP connection (`Content-Type: text/event-stream`). Uses the browser's `EventSource` API with built-in auto-reconnect and `Last-Event-ID` support. Best for one-way live feeds (notifications, order status, stock tickers).
- **WebSockets:**
  - Full-duplex (bi-directional) persistent TCP connection upgraded from HTTP (`101 Switching Protocols`). Both client and server can push messages anytime with minimal framing overhead. Best for chat, live GPS tracking, multiplayer, or collaborative apps.
- **Socket.io vs. Raw WebSockets:**
  - Raw WebSockets give you just the basic pipe. **Socket.io** adds rooms/namespaces (`join-admin`, `join-driver`), automatic reconnection, heartbeats (`pingInterval`/`pingTimeout`), HTTP long-polling fallback, and horizontal scaling via adapters.
- **Redis Adapter (`@socket.io/redis-streams-adapter`):**
  - When you run multiple Socket.io server instances behind a load balancer, User A might be connected to Server 1 and User B to Server 2. The Redis adapter relays events/rooms across instances so `io.to(adminId).emit(...)` reaches sockets on *all* servers.
- **FCM (Firebase Cloud Messaging) & Service Workers:**
  - WebSockets die when a user closes the browser tab or app. **FCM** delivers OS/browser push notifications in the background via a registered **Service Worker**, waking up the client even when the app isn't open.

---

## 2. Authentication, Security & Access Control

- **Authentication (AuthN) vs. Authorization (AuthZ):**
  - *AuthN:* Proving **who** you are (login with email/password).
  - *AuthZ:* Checking **what** you're allowed to do (can this `VENDOR` edit this `Product`?).
- **Stateful Sessions vs. Stateless JWT:**
  - *Session ID:* Server stores session state in Redis/DB; cookie holds only an opaque ID. Instant revocation, but requires a lookup on every request.
  - *JWT (JSON Web Token):* Self-contained, cryptographically signed token (Header.Payload.Signature). Verified without a DB hit using `JWT_SECRET` (`HS256` symmetric) or public/private keys (`RS256` asymmetric). Downside: hard to revoke before expiry unless you also check DB/Redis (like your `ban` check in `requireAdmin`/`requireVendor`).
- **Cookie Security Flags (`httpOnly`, `secure`, `sameSite`):**
  - `httpOnly`: Blocks `document.cookie` access in JavaScript, protecting against **XSS** token theft.
  - `secure`: Cookie is only sent over HTTPS.
  - `sameSite: "lax"`: Prevents the cookie from being sent on cross-site POST requests, mitigating **CSRF** attacks while still allowing normal top-level link navigation.
- **XSS vs. CSRF:**
  - *XSS (Cross-Site Scripting):* Attacker injects malicious JS into your page to steal data or act as the user.
  - *CSRF (Cross-Site Request Forgery):* Attacker tricks a logged-in user's browser into sending an unwanted authenticated request to your backend.
- **Hashing vs. Encryption (Argon2 vs. bcrypt vs. SHA-256):**
  - *Encryption* is two-way (reversible with a key). *Hashing* is one-way.
  - Fast hashes like SHA-256 are bad for passwords (easy to brute-force with GPUs). **Argon2** (winner of the Password Hashing Competition) and **bcrypt** are slow, salted, memory-hard/CPU-hard algorithms designed to resist GPU/ASIC cracking.
- **RBAC vs. ReBAC vs. ABAC:**
  - *RBAC (Role-Based Access Control):* Permissions tied to roles (`SUPER_ADMIN`, `ADMIN`, `VENDOR`, `DRIVER`, `CUSTOMER`).
  - *ReBAC (Relationship-Based Access Control):* Permissions based on object relationships (e.g., *User X is `owner` of ParkingLot Y* — what you used **OpenFGA** for in **Parkcade**).
  - *ABAC (Attribute-Based Access Control):* Policies based on attributes (e.g., user department, IP, time of day).
- **Zero-Trust Architecture:**
  - "Never trust, always verify." Even if an edge middleware (`proxy.ts`) checks a JWT, every server action (`requireDriver`, `requireVendor`) re-verifies identity, `ban` status, `status === ACCEPTED`, and resource ownership against the database.

---

## 3. Databases, SQL & Concurrency

- **ACID Properties (Transactions):**
  - **Atomicity** (all-or-nothing), **Consistency** (valid state transitions/constraints), **Isolation** (concurrent transactions don't corrupt each other), **Durability** (committed data survives crashes).
  - Example in your code: `prisma.$transaction` in `addToCart` ensures stock check + cart upsert happen atomically.
- **Race Condition:**
  - A bug where the outcome depends on the timing/order of concurrent operations (e.g., two drivers tapping "Accept" on the same order simultaneously).
- **Optimistic vs. Pessimistic Locking:**
  - *Pessimistic Locking:* Locks the row up front (`SELECT ... FOR UPDATE`) so others wait. Good for high contention.
  - *Optimistic / Conditional Update:* No upfront lock; updates only if the expected state still holds (`WHERE id = ? AND driverId IS NULL AND dispatchStatus = 'SEARCHING'`), checking `count === 0` to detect if someone else won the race. (Used in `driverAcceptOrder`).
- **SQL View vs. Materialized View:**
  - *View (`AvailableProduct`):* A saved SQL query executed dynamically on read—always up to date, simplifies complex joins/computed flags (`isAvailable`), zero extra storage.
  - *Materialized View:* Caches the query result on disk for fast reads, but requires explicit refreshing (`REFRESH MATERIALIZED VIEW`) and can be stale.
- **Database Index (B-Tree & Composite Keys):**
  - A data structure (usually B-Tree) that speeds up `WHERE`, `JOIN`, and `ORDER BY` lookups at the cost of slightly slower writes and extra storage.
  - *Composite Unique Key:* `@@unique([cartId, productId])` on `CartItems` both enforces uniqueness and acts as a fast lookup index.
- **N+1 Query Problem:**
  - Fetching 1 parent list (1 query) and then looping in JS to fetch a relation for each item (N queries). Solved by SQL `JOIN`s, Views, or Prisma `include` / `select` batching.
- **ORM (Prisma) & Connection Pooling:**
  - ORMs map TypeScript types to SQL tables and prevent SQL injection via parameterized queries. Connection pooling (via `pg` / `@prisma/adapter-pg`) reuses open DB connections instead of paying the TCP+TLS handshake cost on every request.

---

## 4. Caching, Message Queues & Distributed Systems

- **Cache-Aside (Lazy Loading) vs. Write-Through:**
  - *Cache-Aside:* App checks Redis first → on miss, reads DB, writes to Redis with a **TTL** (Time-To-Live), returns data. Most common pattern.
  - *Write-Through:* App writes to cache and DB together so cache stays warm, at the cost of higher write latency.
- **Multi-Layer Caching (`CDN → SSR → Redis → DB` from your Shellel internship):**
  - Requests hit the outermost/fastest layer first: **CDN** (edge static/cached HTML) → **SSR** (server-rendered page/data cache) → **Redis** (in-memory key-value store) → **DB** (disk-backed source of truth). Each layer absorbs traffic to protect the database.
- **Cache Invalidation:**
  - Keeping cached data fresh when underlying data changes—either via **TTL expiration** (eventual consistency) or **explicit invalidation/deletion** on writes.
- **Message Queue (BullMQ) vs. Pub/Sub:**
  - *Message Queue:* Point-to-point—a job is consumed by **one** worker, persisted in Redis, and supports **delayed jobs**, **retries**, **exponential backoff**, and **dead-letter/failed job retention** (`removeOnFail: false`).
  - *Pub/Sub:* Fire-and-forget broadcast—all active subscribers receive the message, and if nobody is listening, the message is lost.
- **Exponential Backoff:**
  - Waiting progressively longer between retries (e.g., 1s → 2s → 4s) when a downstream service (like FCM) fails, preventing a retry storm.
- **Idempotency:**
  - An operation that produces the same result even if executed multiple times (e.g., using deterministic `jobId`s like `vendor-timeout-${orderId}` in BullMQ so duplicate jobs aren't scheduled, or checking `orderStatus === 'PLACED'` before auto-cancelling).

---

## 5. Frontend, Next.js & React Fundamentals

- **CSR vs. SSR vs. SSG vs. ISR:**
  - *CSR (Client-Side Rendering):* Browser downloads empty HTML + JS bundle, fetches data, and renders. Slower initial paint, worse SEO.
  - *SSR (Server-Side Rendering):* Server renders HTML per request. Fast First Contentful Paint (FCP) and great SEO.
  - *SSG (Static Site Generation):* HTML built once at build time. Fastest, best for static content.
  - *ISR (Incremental Static Regeneration):* Static pages revalidated in the background after a set time.
- **React Server Components (RSC) vs. Client Components (`'use client'`):**
  - *Server Components:* Run only on the server, never ship their JS to the browser, and can directly query databases/cookies.
  - *Client Components:* Hydrated in the browser; required for `useState`, `useEffect`, event handlers (`onClick`), and browser APIs like `socket.io-client` or MapLibre.
- **Hydration:**
  - The process where React attaches event listeners and state to the server-rendered HTML on the client so it becomes interactive.
- **Next.js Server Actions vs. REST APIs:**
  - Server Actions (`'use server'`) are RPC-style async functions that run on the server and can be called directly from forms/components without manually writing `fetch` + route boilerplate. REST endpoints (`/api/...` or Express routes like `/live-drivers/:adminId`) are better when external services, mobile apps, or workers need to call them.
- **TanStack React Query vs. Zustand / Redux:**
  - *Server State (React Query):* Manages async data fetching, caching, background refetching, and stale-while-revalidate.
  - *Client/UI State (Zustand / Redux):* Manages synchronous local/global UI state (modals, cart drawer, selected filters).

---

## 6. Architecture, Validation & DevOps

- **Multi-Tenancy Models:**
  1. *Shared DB, Shared Schema (Row-Level Isolation):* All tenants share tables, separated by `companyId` / `adminId` / `storeId` (your project). Cheapest and easiest to migrate, but requires strict query scoping.
  2. *Shared DB, Separate Schemas:* One Postgres DB, separate schema per tenant.
  3. *Separate Databases:* Strongest physical isolation, highest cost and operational overhead.
- **Runtime Validation vs. TypeScript (`Zod`):**
  - TypeScript types disappear at compile time—they don't protect against malformed `req.body` or tampered client payloads at runtime. **Zod** validates and parses untrusted input at runtime (`safeParse`) and infers TypeScript types from the same schema.
- **Geospatial Distance (Haversine vs. PostGIS):**
  - *Haversine Formula:* Pure math calculating great-circle distance between two `(lat, long)` points on a sphere (`R = 6371 km`). Fast in memory for filtering a small set of online drivers.
  - *PostGIS / Geohash:* Database-level spatial indexes (R-Tree / GiST) needed when querying millions of locations directly in SQL.
- **Docker & Docker Compose:**
  - *Docker* packages an app and its dependencies into a portable **image** and runs it as an isolated **container**. *Docker Compose* orchestrates multi-container local/dev stacks (e.g., PostgreSQL + Redis) with a single `docker compose up -d`.
- **Nginx (Reverse Proxy & Load Balancer):**
  - Sits in front of backend services to terminate SSL/TLS, serve static assets, route traffic (`/api` → Next.js, `/socket.io` → Socket server), and distribute load across multiple instances.
