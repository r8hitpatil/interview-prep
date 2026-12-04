# Interview Prep Guide — Multi-Vendor Quick Commerce & Hyperlocal Delivery System

Tailored to your codebase (`D:\asaas\saas`, excluding `demo/`) and your resume (`Rohit Patil Resume.pdf`). Focused on **architecture, design decisions, and hands-on "how did you build X?" questions** (no coding/DSA).

---

## 1. Real-Time & Communication (SSE vs. WebSockets vs. Push)

### Q1: What is SSE (Server-Sent Events), and how is it different from WebSockets (Socket.io)? Which one did you use and why?
- **What SSE is:** A unidirectional HTTP-based protocol (`Content-Type: text/event-stream`) where the server pushes updates to the client over a single long-lived HTTP connection, with built-in automatic reconnection (`EventSource` in the browser).
- **Why this project uses Socket.io instead of SSE:** In `app/workers/socket.ts`, communication must be **bi-directional**. Drivers continuously emit live GPS coordinates (`driver-location`) and online/offline status (`driver-status`) *to* the server, while the server broadcasts `location-update`, `status-update`, `admin-urgent-order`, and `driver-urgent-order` *back* to scoped rooms (`join-admin`, `join-driver`). SSE only supports server-to-client push, so you would still need separate HTTP POSTs for every GPS ping.
- **When you *would* use SSE:** For one-way feeds like a customer order-tracking timeline or live admin dashboard metrics where the client never streams data back.

### Q2: How do you scale Socket.io across multiple server instances, and how do you know which drivers are currently online?
- In `app/workers/socket.ts`, Socket.io uses `@socket.io/redis-streams-adapter` backed by Redis (`redisConnection`) so rooms and events work across horizontally scaled socket servers.
- Each driver socket stores `driverId`, `adminId`, `lat`, and `long` on `socket.data`. When the dispatch system needs online drivers, it calls `GET /live-drivers/:adminId`, which runs `await io.fetchSockets()` and filters by `s.data.adminId === adminId`.
- If a driver disconnects (`disconnect` event), the server immediately emits `status-update` (`status: false`) to their `adminId` room.

### Q3: Why do you use both Socket.io AND Firebase Cloud Messaging (FCM)?
- **Socket.io** handles live, in-app real-time updates (GPS pings every few seconds, urgent admin modal alerts) while the dashboard tab is open.
- **FCM** (queued via BullMQ in `app/workers/delivery.worker.ts`) handles background web-push notifications (`NEW_DELIVERY_OFFER`, `ORDER_CANCELLED_BY_DRIVER`, `ORDER_ASSIGNED_BY_ADMIN`) even when the driver or customer isn't actively looking at the tab.
- **Stale token cleanup:** If FCM returns `messaging/registration-token-not-registered` or `messaging/invalid-argument`, the notification worker automatically sets `fcmToken: null` for that user in PostgreSQL.

---

## 2. Multi-Tenancy & 5-Tier RBAC

### Q4: How did you make this application multi-tenant?
- **Shared database, logical tenant isolation** in `prisma/schema.prisma`:
  1. **Company-level isolation:** The `Company` model is the top-level tenant. `User` has a `companyId` foreign key linking Admins and users to their company.
  2. **Admin-scoped sub-tenancy (self-referencing relations):** On `User`, `adminId` (`AdminVendors`) and `adminDriverId` (`AdminDrivers`) scope vendors and drivers under a specific `ADMIN`. Each `ADMIN` only sees and dispatches to *their own* vendors and *their own* fleet of drivers—and in Socket.io, each admin joins a room named after their `adminId`, isolating live GPS feeds and urgent alerts per tenant.
  3. **Vendor-to-Store isolation:** Each `VENDOR` has a 1:1 `Store` (`vendorId @unique`), and `Product` rows are scoped to `storeId`.

### Q5: Walk me through how authentication and your 5-tier RBAC work end-to-end.
- **Roles:** `SUPER_ADMIN`, `ADMIN`, `VENDOR`, `DRIVER`, `CUSTOMER`.
- **Auth:** Passwords are hashed with **Argon2** in `app/api/auth/action.ts`. On login, `app/libs/jwt.ts` signs a 7-day `HS256` JWT using `jose` and stores it in an **`httpOnly`, `sameSite: "lax"` cookie** (`access_token`).
- **Two layers of enforcement (Zero-Trust):**
  1. **Edge/Route layer (`proxy.ts`):** Checks the cookie on `/dashboard/*` and `/login`, verifies the JWT, and redirects users to their role-specific dashboard (e.g., a `VENDOR` trying to hit `/dashboard/admin` gets redirected).
  2. **Server Action layer (`app/libs/auth.ts`, `app/api/auth/action.ts`):** Guards like `requireSuperAdmin()`, `requireAdmin()`, `requireVendor()`, and `requireDriver()` don't just trust the JWT—they **re-query PostgreSQL** to verify the user isn't banned (`ban: false`), is approved (`status === ACCEPTED`), and actually owns the `companyId` / `storeId` / `adminId` they're acting on.

### Q6: Why re-query the database in `requireAdmin` / `requireVendor` if you already verified the JWT?
- Because JWTs are stateless for 7 days. If a `SUPER_ADMIN` bans a vendor or rejects an admin mid-session, a pure JWT check wouldn't catch it until the token expired. Re-checking `ban` and `status` in PostgreSQL guarantees immediate revocation.

---

## 3. Event-Driven Dispatch, Queues & Geospatial Routing

### Q7: Why did you use BullMQ + Redis instead of `setTimeout` or cron jobs for order timeouts and driver dispatch?
- `setTimeout` lives in Node.js memory—if the server restarts or crashes, all pending vendor/driver timeouts are lost.
- In `app/libs/queue/delivery.queue.ts`, BullMQ persists delayed jobs in Redis with deterministic `jobId`s (e.g., `vendor-timeout-${orderId}`, `driver-round-${orderId}-${roundNumber}`):
  - **Auto-cancel:** When an order is placed, a 180s `VENDOR_RESPONSE_TIMEOUT` job is scheduled. If the vendor accepts in time (`app/actions/orders.ts`), `cancelVendorTimeout(orderId)` removes that specific job from Redis; otherwise, `app/workers/delivery.worker.ts` auto-cancels the order and notifies the customer.
  - **Retries & Backoff:** Failed jobs retry 3 times with exponential backoff (`2000ms` for dispatch, `1000ms` for notifications), and `removeOnFail: false` keeps failed jobs for debugging (inspectable via `@bull-board/express` in `dashboard:dev`).

### Q8: How does your expanding-radius driver dispatch algorithm work?
- When a vendor accepts an order, `dispatchStatus` becomes `SEARCHING`.
- Live driver coordinates are fetched from the Socket.io server (`/live-drivers/:adminId`) and intersected with DB-eligible drivers (`Role.DRIVER`, `status: ACCEPTED`, `ban: false`, and **not** currently assigned to any non-delivered/non-cancelled order).
- Using the **Haversine formula** (`distance.ts`, Earth radius `6371` km), the distance from the store's `lat`/`long` to each driver is calculated, filtered within the admin's `range`, and sorted nearest-first.
- If no driver accepts within the round timeout, `DRIVER_ROUND_TIMEOUT` in `app/workers/delivery.worker.ts` expands the radius in 3 steps (`totalRange / 3` per round, up to `totalRange`). If Round 3 expires with no driver, it sets `dispatchStatus = NEEDS_ADMIN` and fires `/admin-alert` to pop an urgent manual-assignment modal on the admin's dashboard.

---

## 4. Concurrency, Race Conditions & Database Design

### Q9: What happens if two drivers tap "Accept Order" at the exact same millisecond?
- In `driverAcceptOrder` (`app/api/driver/action.ts`), instead of doing a `findFirst` followed by an `update` (which has a race condition), you use an **atomic conditional `updateMany`**:
  ```ts
  where: { id: orderItemId, dispatchStatus: DispatchStatus.SEARCHING, driverId: null }
  ```
- PostgreSQL's row-level locking ensures only the first query matches `driverId: null` and transitions it to `ASSIGNED`. The second driver gets `result.count === 0` and sees `"This order was already accepted by other driver"`.

### Q10: How do you prevent negative inventory or cart race conditions, and how does your `AvailableProduct` view help?
- **Cart transactions:** `addToCart` and `removeFromCart` in `app/api/customer/action.ts` wrap the stock check (`product.quantity < currentInCart + quantityToAdd`) and `cartItems.upsert` inside `prisma.$transaction`.
- **PostgreSQL View:** `prisma/views.sql` defines `AvailableProduct`, which joins `Product`, `Store`, `User`, and `StoreAddress` in the database and computes `isAvailable` (`p.quantity > 0 AND NOT u.ban AND u.status = 'ACCEPTED'`). The customer feed queries this view directly instead of doing N+1 checks in application code.

### Q11: How does your two-stage OTP delivery verification prevent brute-forcing?
- Each `OrderItem` has `vendorOtp` (for store pickup -> `OUT_OF_DELIVERY`) and `customerOtp` (for final doorstep handover).
- In `verifyVendorOtp` / `verifyCustomerOtp` (`app/api/driver/action.ts`), `wrongAttempts` and `cooldownUntil` are tracked on the `OrderItem` row. After 3 wrong attempts, the driver is locked out for **30 seconds** (`Date.now() + 30 * 1000`). Once the cooldown expires, `wrongAttempts` resets to `0` while keeping the same OTP.

---

## 5. Quick "Resume vs. Codebase" Heads-Up

Keep these two points in mind if the interviewer compares your resume against your code:
1. **NestJS vs. Next.js Server Actions:** Your resume mentions *"Architected a modular NestJS backplane"* for this project, whereas `D:\asaas\saas` uses **Next.js 16 Server Actions** (`app/api/*/action.ts`) + a standalone **Express + Socket.io** worker (`app/workers/socket.ts`) + **BullMQ** workers (`app/workers/delivery.worker.ts`). Be ready to explain how Next.js Server Actions + separate worker processes act as your backend.
2. **Input Validation:** Your resume highlights end-to-end type safety via **Zod**—you can point directly to `safeParse` + `zodError()` in your `schema.ts` and `action.ts` files (`createStoreSchema`, `loginUserSchema`, `createUserAddress`, etc.).
