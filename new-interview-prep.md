# Technical Interview Prep Guide — Codebase & Resume Deep-Dive

> **Codebase:** `D:\asaas\saas` (excluding `demo/`)  
> **Resume:** `e:\revise\Rohit Patil Resume.pdf`  
> **Format:** Hands-on, project-based conceptual & architectural prep (55 questions across 10 areas, plus Top 10, Resume Caveats, and 5 Whiteboard Diagrams).

---

## Step 1: Codebase & Resume Audit Summary

### What Actually Exists in `D:\asaas\saas`
- **Framework:** Next.js `16.4.0` (App Router, React `19.3.0`, Turbopack, `cacheComponents: true`, `partialPrefetching: true`) using **Server Actions** (`'use server'`) in `app/api/*/action.ts` and `app/actions/orders.ts`—no separate NestJS backend in this repo.
- **Database & ORM:** PostgreSQL with **Prisma `7.10.0`** (`@prisma/adapter-pg`, `pg`), custom generated client in `app/generated/prisma`, and a PostgreSQL `VIEW` (`AvailableProduct` in `prisma/views.sql`).
- **Auth & Security:** `argon2` password hashing, `jose` (`HS256`, 7-day JWT) in an `httpOnly`, `sameSite: "lax"` cookie (`access_token`), edge/route protection in `proxy.ts`, and DB-backed role guards in `app/libs/auth.ts` & `app/api/auth/action.ts`.
- **Multi-Tenancy & RBAC:** 5-tier `Role` enum (`SUPER_ADMIN`, `ADMIN`, `VENDOR`, `DRIVER`, `CUSTOMER`), `Company` model, self-referencing `User` relations (`adminId` for vendors, `adminDriverId` for drivers), and 1:1 `Store` per `VENDOR`.
- **Real-Time & Push:** Standalone **Express + Socket.io (`4.8.4`)** server (`app/workers/socket.ts` on port `3002`) with `@socket.io/redis-streams-adapter` (no SSE in this codebase). Background push via **Firebase Cloud Messaging (`firebase-admin` / `firebase`)** and `public/firebase-messaging-sw.js`.
- **Background Jobs:** **BullMQ (`6.5.3`)** + `ioredis` (`app/libs/queue/delivery.queue.ts`, `app/workers/delivery.worker.ts`) with `@bull-board/express` UI on port `3001` (`app/workers/dashboard.ts`).
- **Frontend & Maps:** Tailwind CSS v4, `shadcn/ui`, `@tanstack/react-query`, `@tanstack/react-table`, `zustand`, `react-hook-form`, `zod`, `maplibre-gl` + `react-map-gl`.
- **Infra:** `docker-compose.yml` runs `redis:7-alpine` (`--appendonly yes`) and `redis-commander`.

### Resume Claims vs. Codebase Reality
- **Backed by code:** 5-tier RBAC, multi-tenant isolation, BullMQ + Redis event-driven dispatch, Haversine geospatial driver matching, Next.js 16 + Zod end-to-end validation, Argon2 + `jose` JWT, PostgreSQL + Prisma.
- **Not backed by `D:\asaas\saas` (be careful!):**
  - Resume lists **NestJS** as the backplane for this project—`D:\asaas\saas` uses **Next.js 16 Server Actions + Express/Socket.io + BullMQ workers**, not NestJS.
  - Resume lists **Kubernetes, Nginx, Parkcade (OpenFGA), Shellel (Angular SSR, MongoDB, CDN → SSR → Redis → DB)**—those are from other projects/internships, not inside `D:\asaas\saas`.

---

## Area 1: Architecture (6 Questions)

### 1. Walk me through the high-level architecture of your Quick Commerce system.
- **Answer:** The system is split into three cooperating processes sharing PostgreSQL and Redis. The primary web app is Next.js 16 handling SSR/Server Components and all business mutations via Server Actions. A separate BullMQ worker process handles delayed order timeouts, multi-round driver dispatch, and Firebase push notifications. A third Express + Socket.io process on port `3002` maintains live WebSocket connections for driver GPS coordinates and real-time admin/driver alerts.
- **File path(s):** `D:\asaas\saas\package.json`, `D:\asaas\saas\app\workers\index.ts`, `D:\asaas\saas\app\workers\socket.ts`
- **Follow-up:** *Why split Socket.io and BullMQ out of the Next.js server?*  
  Next.js App Router/Server Actions are designed for short-lived request/response cycles, whereas Socket.io needs persistent TCP connections and BullMQ workers run continuous blocking Redis listeners.
- **Weak spot:** The Next.js app and worker communicate with the Socket.io server via hardcoded `http://localhost:3002` fetch calls (`getLiveDrivers`, `/admin-alert`, `/driver-alert`). Frame it as a local/single-host setup that would be replaced by an environment variable (`SOCKET_SERVER_URL`) and internal service DNS in production.

### 2. Why did you model the order pipeline at the `OrderItem` level instead of the `Order` level?
- **Answer:** In a multi-vendor marketplace, a single customer checkout (`Order`) can contain items from multiple different `Store`s. By attaching `orderStatus`, `dispatchStatus`, `driverId`, `vendorOtp`, and `customerOtp` to `OrderItem`, each vendor can independently accept or reject their item and get a dedicated driver dispatched. If status lived only on `Order`, one slow vendor would block items from other stores in the same cart.
- **File path(s):** `D:\asaas\saas\prisma\schema.prisma` (`Order`, `OrderItem`)
- **Follow-up:** *What happens if two items in the same `Order` come from the same store?*  
  Right now each `OrderItem` still dispatches independently, which is a trade-off.
- **Weak spot:** Two items from the *same* store in one checkout would trigger two separate driver searches. Acknowledge this honestly: a production improvement would be grouping `OrderItem`s by `storeId` into a `SubOrder` or `Shipment` entity.

### 3. How does a customer checkout flow trigger background dispatch?
- **Answer:** When the customer calls `orderProducts`, a `prisma.$transaction` validates stock, creates the `Order` and `OrderItem` rows (generating random 4-digit `vendorOtp` and `customerOtp` per item), atomically decrements `Product.quantity`, and clears the cart. Immediately after the transaction commits, it loops over the created `orderItems` and calls `vendorAcceptOrderAction(item.id)`. That transitions `dispatchStatus` to `SEARCHING`, queries live drivers, sends FCM offers, and schedules BullMQ timeout jobs.
- **File path(s):** `D:\asaas\saas\app\api\customer\action.ts` (`orderProducts`), `D:\asaas\saas\app\actions\orders.ts` (`vendorAcceptOrderAction`)
- **Follow-up:** *Wait—why does `orderProducts` call `vendorAcceptOrderAction` immediately instead of waiting for the vendor?*  
  Look closely at `orderProducts` lines 318–320: it currently auto-triggers `vendorAcceptOrderAction` right after checkout (likely to streamline testing/flow), while `scheduleVendorTimeout` exists in `delivery.queue.ts` for manual vendor acceptance.
- **Weak spot:** `orderProducts` bypasses the `PLACED` → vendor-acceptance wait by calling `vendorAcceptOrderAction` directly, and if `vendorAcceptOrderAction` fails after the DB transaction, the order exists without dispatch. Frame it as a deliberate shortcut for end-to-end flow testing, and explain you'd move dispatch triggering into an outbox/queue event right after checkout.

### 4. How is your project structured to separate validation, auth, database access, and business logic?
- **Answer:** Each role (`admin`, `super-admin`, `vendor`, `driver`, `customer`, `auth`) has its own folder under `app/api/<role>/` containing `schema.ts` for Zod input schemas and `action.ts` for Server Actions. Shared infrastructure lives in `app/libs/` (`prisma.ts`, `auth.ts`, `jwt.ts`, `errors.ts`, `zod-error.ts`, `queue/`). Route-level access control is centralized in `proxy.ts`.
- **File path(s):** `D:\asaas\saas\app\api\vendor\schema.ts`, `D:\asaas\saas\app\api\vendor\action.ts`, `D:\asaas\saas\app\libs\auth.ts`, `D:\asaas\saas\proxy.ts`
- **Follow-up:** *Why put Server Actions inside `app/api/` if they aren't REST `route.ts` handlers?*  
  It's purely a folder-naming convention used to colocate backend actions and Zod schemas away from `app/dashboard/` UI components.
- **Weak spot:** Calling the folder `app/api/` can confuse Next.js developers who expect `route.ts` HTTP endpoints there. Explain it as a project convention to separate server-side action modules from UI routes.

### 5. What happens when no drivers accept an order automatically?
- **Answer:** Driver dispatch runs in up to 3 expanding-radius rounds via BullMQ (`DRIVER_ROUND_TIMEOUT`). If Round 3 expires and the order is still not `ASSIGNED` or `MANUALLY_ASSIGNED`, the worker updates `dispatchStatus` to `NEEDS_ADMIN`. It then sends a POST request to `/admin-alert` on the Socket.io server, which emits `admin-urgent-order` to that specific admin's room so an urgent manual-assignment modal pops up on their dashboard.
- **File path(s):** `D:\asaas\saas\app\workers\delivery.worker.ts` (lines 162–187), `D:\asaas\saas\app\workers\socket.ts` (lines 86–93)
- **Follow-up:** *What if a driver accepts an order and then cancels it mid-way?*  
  `cancelDriverOrderStatus` resets `driverId` to `null`, sets `dispatchStatus` to `NEEDS_ADMIN`, fires `/admin-alert`, and also queues an FCM push notification to the admin.
- **Weak spot:** If the admin's browser tab is closed when Round 3 expires, the `/admin-alert` socket event is missed (unlike `cancelDriverOrderStatus`, Round 3 expiry in `delivery.worker.ts` doesn't queue an FCM push to the admin). Mention you'd add `queuePushNotification` for the admin there too, plus `getOrdersNeedingAdmin` loads any missed ones on page refresh.

### 6. How do you handle graceful shutdown for your background workers?
- **Answer:** In `app/workers/index.ts`, the worker entrypoint listens for `SIGINT` and `SIGTERM` OS signals. When triggered, it runs `Promise.all([dispatchWorker.close(), notificationWorker.close()])` before calling `process.exit(0)`. This tells BullMQ to stop picking up new jobs and wait for currently active jobs to finish before closing the Redis connection.
- **File path(s):** `D:\asaas\saas\app\workers\index.ts`
- **Follow-up:** *What happens if a worker is killed with `SIGKILL` (`kill -9`) mid-job?*  
  The job's Redis lock (`lockDuration: 300000` ms) eventually expires, and BullMQ marks it stalled and retries it.
- **Weak spot:** `app/workers/socket.ts` does not have a `SIGINT`/`SIGTERM` handler to cleanly close `io` and `httpServer`. Frame it as something easy to add alongside `index.ts`.

---

## Area 2: Multi-Tenancy (5 Questions)

### 7. How did you implement multi-tenancy in PostgreSQL?
- **Answer:** I used a **shared database, shared schema (row-level logical isolation)** model. At the top is the `Company` model, and `User` rows link to it via `companyId`. Below `Company`, I added self-referencing relations on `User`—`adminId` (`AdminVendors`) and `adminDriverId` (`AdminDrivers`)—so each `ADMIN` manages an isolated slice of vendors and drivers, and each `VENDOR` owns a single `Store`.
- **File path(s):** `D:\asaas\saas\prisma\schema.prisma` (`Company`, `User`, `Store`)
- **Follow-up:** *Why shared schema instead of separate databases or separate Postgres schemas per tenant?*  
  Shared schema keeps Prisma migrations simple, connection pooling efficient, and onboarding a new company/admin an instant row insert rather than provisioning infrastructure.
- **Weak spot:** Shared schema relies on every query remembering to filter by `adminId`/`companyId` (no Postgres Row-Level Security policies are enabled). Be upfront: RLS or a Prisma client extension would be the next step to prevent accidental cross-tenant leaks.

### 8. How are live driver GPS feeds and urgent alerts isolated per tenant?
- **Answer:** In Socket.io, each `ADMIN` joins a room named after their `adminId` (`socket.join(adminId)`). When drivers connect or send `driver-status` / `driver-location`, their `socket.data.adminId` is attached to the socket. `GET /live-drivers/:adminId` filters `io.fetchSockets()` by `s.data.adminId === adminId`, and `/admin-alert` emits only `io.to(adminId).emit(...)`.
- **File path(s):** `D:\asaas\saas\app\workers\socket.ts` (lines 23–84)
- **Follow-up:** *Can a driver from Company A ever be dispatched to a vendor in Company B?*  
  No, because `vendorAcceptOrderAction` and `delivery.worker.ts` intersect live sockets with `storeAddress.vendor.admin.drivers` from PostgreSQL, which is scoped to that vendor's `adminId`.
- **Weak spot:** Socket.io rooms (`join-admin`, `join-driver`) currently accept any `adminId`/`driverId` string from the client without verifying the JWT in a Socket.io handshake middleware. Acknowledge this honestly: in production, you'd validate the `access_token` cookie inside `io.use(...)` before allowing `socket.join()`.

### 9. How do you enforce tenant scoping when an Admin manages vendors or orders?
- **Answer:** Every admin Server Action starts with `await requireAdmin()`, which returns `{ adminId, companyId }` fetched from PostgreSQL for the logged-in user. Queries like `getVendors`, `approveVendor`, and `getOrdersNeedingAdmin` then pass `adminId` and `companyId` into the Prisma `where` clause. That prevents an admin from viewing or modifying another tenant's vendors or escalated orders.
- **File path(s):** `D:\asaas\saas\app\api\admin\action.ts` (lines 22–120), `D:\asaas\saas\app\api\auth\action.ts` (`requireAdmin`)
- **Follow-up:** *What about `adminAssignDriverOrder` in `driver/action.ts`—does it check tenant ownership?*  
  It calls `requireAdmin()`, but its `updateMany` `where` clause only checks `id: orderItemId, driverId: null, dispatchStatus: NEEDS_ADMIN` without filtering by `adminId`.
- **Weak spot:** That's a real gap in `adminAssignDriverOrder`—an admin who guessed another tenant's `orderItemId` could assign their driver to it. Frame it honestly: you'd add the `product: { storeProducts: { vendor: { adminId: admin.adminId } } }` filter (just like `getOrdersNeedingAdmin` has).

### 10. Can a single Vendor belong to multiple Admins or Companies?
- **Answer:** No, by schema design a vendor belongs to one `Admin` (`adminId String?`) and one `Company` (`companyId String?`), and owns at most one `Store` (`vendorId String @unique`). This keeps delivery radius (`admin.range`), fleet pooling, and billing/escalation boundaries unambiguous.
- **File path(s):** `D:\asaas\saas\prisma\schema.prisma` (`User`, `Store`)
- **Follow-up:** *Notice the comment on line 59 of `schema.prisma`: `// this must be adminVendorId not adminId wrong annotation`. Why is that there?*  
  Because `adminId` and `adminDriverId` are both self-references on `User`; `adminId` specifically links a vendor to their managing admin, and `adminVendorId` would have been clearer.
- **Weak spot:** Having `adminId` and `companyId` nullable (`String?`) on `User` means a vendor could exist without a tenant if signup validation misses it. Explaining that `CUSTOMER`s don't have a `companyId` (that's why it's nullable on `User`) is the right defense.

### 11. How does your 5-tier RBAC hierarchy map to your multi-tenant model?
- **Answer:** `SUPER_ADMIN` sits above all tenants and creates `Company` and `ADMIN` accounts. `ADMIN` is the tenant operator who approves `VENDOR`s, creates `DRIVER`s, sets the dispatch `range`, and handles escalated orders. `VENDOR` manages their single `Store` and `Product` catalog, `DRIVER` fulfills assigned `OrderItem`s, and `CUSTOMER` is global across available stores.
- **File path(s):** `D:\asaas\saas\prisma\schema.prisma`, `D:\asaas\saas\app\api\super-admin\action.ts`, `D:\asaas\saas\app\api\admin\action.ts`
- **Follow-up:** *Are `CUSTOMER`s tied to a specific `Company`?*  
  No, `homePageProducts` queries `AvailableProduct` globally across all accepted, unbanned vendors.
- **Weak spot:** Because `homePageProducts` has no geospatial or company filter, a customer sees products from all stores regardless of distance. Frame it as an MVP catalog view where you'd add Haversine/PostGIS store filtering by customer `Address` next.

---

## Area 3: Auth & Security (7 Questions)

### 12. Why did you choose Argon2 over bcrypt or SHA-256 for password hashing?
- **Answer:** SHA-256 is a fast general-purpose hash, so attackers can brute-force leaked hashes at billions of guesses per second on GPUs. Argon2 is memory-hard as well as CPU-hard, making GPU/ASIC parallel cracking significantly more expensive than bcrypt. In `auth/action.ts`, `argon.verify` and `argon.hash` are used for login and user creation.
- **File path(s):** `D:\asaas\saas\app\api\auth\action.ts` (line 39), `D:\asaas\saas\app\api\super-admin\action.ts` (line 79)
- **Follow-up:** *Which variant of Argon2 does the `argon2` npm package use by default?*  
  `argon2id` (since `argon2` v0.31+), which combines `argon2i` (side-channel resistance) and `argon2d` (GPU resistance).
- **Weak spot:** None on the hashing choice itself—just make sure not to claim custom memory/time cost parameters unless you configured them (you used the library defaults).

### 13. How do you sign and store JWTs, and how does that protect against XSS and CSRF?
- **Answer:** On login, `createToken` uses `jose`'s `SignJWT` with `HS256` and a 7-day expiration, embedding `{ sub: user.id, role, email }`. The token is stored in a cookie named `access_token` with `httpOnly: true`, `sameSite: "lax"`, and `secure: true` in production. `httpOnly` blocks JavaScript (`document.cookie`) from reading the token (mitigating XSS theft), while `sameSite: "lax"` blocks cross-site POST requests from attaching the cookie (mitigating CSRF).
- **File path(s):** `D:\asaas\saas\app\libs\jwt.ts`, `D:\asaas\saas\app\api\auth\action.ts` (lines 45–58)
- **Follow-up:** *Why use `jose` instead of `jsonwebtoken` (even though `jsonwebtoken` is in `package.json`)?*  
  `jose` uses Web Crypto APIs, so it works in Edge runtimes (like Next.js middleware/`proxy.ts`), whereas `jsonwebtoken` relies on Node's `crypto` module.
- **Weak spot:** A 7-day stateless JWT without a refresh token or token blacklist means a stolen cookie is valid for 7 days unless the user is banned in the DB. Frame it as a simplicity trade-off for MVP, with short-lived access tokens + refresh rotation as the production upgrade.

### 14. Why do you verify auth in BOTH `proxy.ts` and inside every Server Action?
- **Answer:** `proxy.ts` acts as the first line of defense for page navigation—redirecting unauthenticated users to `/login` and keeping roles inside their own `/dashboard/<role>` routes. However, Next.js Server Actions can be invoked directly via POST requests, bypassing page-level redirects. Therefore, every Server Action calls a guard like `requireAdmin()` or `requireVendor()` to enforce zero-trust authorization at the data layer.
- **File path(s):** `D:\asaas\saas\proxy.ts`, `D:\asaas\saas\app\libs\auth.ts`, `D:\asaas\saas\app\api\auth\action.ts`
- **Follow-up:** *Why does `requireAdmin()` query PostgreSQL on every call if the JWT already contains `role` and `sub`?*  
  Because JWTs are stateless—if a `SUPER_ADMIN` bans an account or a vendor is still `PENDING`, the DB check catches `ban: true` or `status !== "ACCEPTED"` immediately rather than waiting 7 days for the JWT to expire.
- **Weak spot:** Querying `prisma.user.findUnique` on every single Server Action adds a DB round-trip per action. Frame it honestly: at higher scale, you'd cache user `ban`/`status` in Redis with short TTL and invalidate on ban/approval.

### 15. How do you protect the OTP handover flow against brute-force guessing?
- **Answer:** Each `OrderItem` has a 4-digit `vendorOtp` (pickup) and `customerOtp` (delivery), plus `wrongAttempts` and `cooldownUntil` columns. In `verifyVendorOtp` and `verifyCustomerOtp`, any wrong guess increments `wrongAttempts`; on the 3rd wrong attempt, `cooldownUntil` is set to 30 seconds in the future and subsequent requests are rejected with the remaining seconds. Once the 30-second cooldown expires, `wrongAttempts` resets to `0` while keeping the same OTP.
- **File path(s):** `D:\asaas\saas\app\api\driver\action.ts` (lines 269–479), `D:\asaas\saas\prisma\schema.prisma`
- **Follow-up:** *What happens if a driver enters the wrong `vendorOtp` twice, then enters the wrong `customerOtp` once?*  
  Both functions share the same `wrongAttempts` and `cooldownUntil` columns on `OrderItem`, so the 3rd failure across either stage triggers the cooldown, and a successful `verifyVendorOtp` resets `wrongAttempts` to `0` before delivery.
- **Weak spot:** There's no hard cap on *total* cooldown cycles (a patient attacker could try 3 guesses every 30 seconds). Acknowledge that adding a max-lockout escalation (e.g., alert admin after 3 cooldowns) would harden it further.

### 16. How do you handle input validation and prevent malformed data from reaching Prisma?
- **Answer:** Every mutation Server Action accepts `body: unknown` and validates it at runtime using Zod's `.safeParse(body)` before touching the database. If validation fails, `zodError(res.error)` extracts the first issue message and returns `{ success: false, message }` cleanly without throwing an unhandled exception.
- **File path(s):** `D:\asaas\saas\app\libs\zod-error.ts`, `D:\asaas\saas\app\api\vendor\action.ts` (lines 10–13)
- **Follow-up:** *Why use Zod if you already have TypeScript?*  
  TypeScript types are erased at compile time and don't validate untrusted network payloads coming from the browser into Server Actions.
- **Weak spot:** Not every single action uses a Zod schema—for instance `addToCart(prodId, quantityToAdd)` and `verifyVendorOtp` rely on TypeScript parameter types and manual `isNaN` checks instead of Zod. Be ready to say you'd standardize Zod across all actions.

### 17. How do you prevent sensitive database errors from leaking to the client?
- **Answer:** Server Actions wrap their logic in `try/catch` and pass errors to `handleActionError(error)`. It logs the full error on the server, maps known Prisma codes like `P2002` (unique constraint violation) to a friendly `"A record already exists"` message, and returns a uniform `{ success: false, message }` object.
- **File path(s):** `D:\asaas\saas\app\libs\errors.ts`
- **Follow-up:** *Does `handleActionError` hide internal `Error` messages?*  
  No—line 13 returns `error.message` directly when `error instanceof Error`, which works for intentional business errors (`"Insufficient stock"`) but could expose raw Prisma error text for unhandled DB errors.
- **Weak spot:** Returning raw `error.message` for non-`P2002` Prisma errors can leak schema/query details to the client. Frame it as a dev convenience you'd tighten in production with a custom `AppError` class.

### 18. Why does `loginAction` return `"User not found"` vs `"Invalid credentials"`?
- **Answer:** In `loginAction`, it first queries by case-insensitive email; if no user exists, it returns `"User not found"`, and if `argon.verify` fails, it returns `"Invalid credentials"`. That gives clearer feedback during development/testing.
- **File path(s):** `D:\asaas\saas\app\api\auth\action.ts` (lines 31–43)
- **Follow-up:** *What security risk does returning `"User not found"` introduce?*  
  **User enumeration**—an attacker can probe which emails are registered in the system.
- **Weak spot:** Returning distinct messages enables account enumeration. Frame it honestly: in production, both cases should return `"Invalid email or password"`.

---

## Area 4: Database (7 Questions)

### 19. How do you prevent two drivers from accepting the same order at the same time?
- **Answer:** In `driverAcceptOrder`, instead of reading the order first and then updating it (which creates a check-then-act race condition), I use a single atomic `prisma.orderItem.updateMany` with `where: { id: orderItemId, dispatchStatus: DispatchStatus.SEARCHING, driverId: null }`. PostgreSQL's row-level write lock guarantees only one concurrent request matches `driverId: null` and transitions it to `ASSIGNED`. Any losing driver gets `result.count === 0` and receives `"This order was already accepted by other driver"`.
- **File path(s):** `D:\asaas\saas\app\api\driver\action.ts` (`driverAcceptOrder`, lines 52–87)
- **Follow-up:** *Why `updateMany` instead of `update`?*  
  Prisma's `.update()` only accepts unique fields (`id`) in `where`, whereas `.updateMany()` lets you filter on non-unique state columns (`dispatchStatus` and `driverId: null`) atomically in one SQL `UPDATE`.
- **Weak spot:** None on concurrency—this is a clean optimistic conditional-update pattern.

### 20. How do you guarantee inventory consistency during cart updates and checkout?
- **Answer:** Both `addToCart` and `orderProducts` wrap stock checks and mutations inside `prisma.$transaction`. During `orderProducts`, after verifying `item.product.quantity >= item.quantity`, it runs `tx.product.updateMany` with `where: { id: item.productId, quantity: { gte: item.quantity } }` and `decrement: item.quantity`. If `updated.count !== 1`, it throws an error and rolls back the entire order creation.
- **File path(s):** `D:\asaas\saas\app\api\customer\action.ts` (`addToCart`, `orderProducts`)
- **Follow-up:** *What happens to `Product.quantity` if the vendor times out and the order is auto-cancelled?*  
  In `delivery.worker.ts` (`VENDOR_RESPONSE_TIMEOUT`), it updates `orderStatus` to `CANCELLED`, but does **not** increment `Product.quantity` back.
- **Weak spot:** Auto-cancelled orders don't currently restore decremented inventory. Acknowledge that gap directly and say you'd wrap the cancellation + `quantity: { increment: order.quantity }` in a transaction inside the worker.

### 21. What is the `AvailableProduct` view in your Prisma schema, and why use a SQL View?
- **Answer:** `AvailableProduct` is a PostgreSQL `VIEW` defined in `prisma/views.sql` and enabled via Prisma's `views` preview feature. It joins `Product`, `Store`, `User`, and `StoreAddress` in the database, flattens `storeName`, and computes `isAvailable` as `(p.quantity > 0 AND NOT u.ban AND u.status = 'ACCEPTED')`. The customer feed (`homePageProducts`) queries `prisma.availableProduct.findMany({ where: { isAvailable: true } })` in one clean call.
- **File path(s):** `D:\asaas\saas\prisma\views.sql`, `D:\asaas\saas\prisma\schema.prisma` (lines 163–172), `D:\asaas\saas\app\api\customer\action.ts` (lines 10–25)
- **Follow-up:** *Why a regular `VIEW` instead of a `MATERIALIZED VIEW`?*  
  Inventory (`p.quantity`) and vendor ban status change in real time; a regular view is always up to date without needing `REFRESH MATERIALIZED VIEW` triggers.
- **Weak spot:** Views aren't automatically managed by `prisma migrate` (you have a separate `prisma/apply-views.ts` script). Frame it as requiring a two-step migration in CI/CD (`prisma migrate deploy` + `apply-views.ts`).

### 22. How does your cart prevent duplicate product rows per user?
- **Answer:** `CartItems` defines a composite unique constraint `@@unique([cartId, productId])`. That guarantees a product can only appear once per cart at the database level, and lets `addToCart` use Prisma's `upsert` on `cartId_productId` to either increment `quantity` or insert a new row.
- **File path(s):** `D:\asaas\saas\prisma\schema.prisma` (lines 181–191), `D:\asaas\saas\app\api\customer\action.ts` (lines 84–99)
- **Follow-up:** *What if two `addToCart` requests for the same user hit at the exact same time when no `Cart` row exists yet?*  
  In `addToCart`, `cart.findUnique` + `cart.create` runs *outside* the `$transaction`, so two concurrent first-time requests could hit a `P2002` unique constraint error on `Cart.userId`.
- **Weak spot:** `Cart` creation should use `prisma.cart.upsert` (or be inside the transaction) to avoid a first-time race condition.

### 23. Why do you snapshot `price` onto `OrderItem` at checkout time?
- **Answer:** In `orderProducts`, `OrderItem.price` is saved as `e.product.discountedPrice ?? e.product.price` at the moment of purchase. That ensures historical order totals never change later if the vendor updates a product's price or removes a discount.
- **File path(s):** `D:\asaas\saas\app\api\customer\action.ts` (line 282), `D:\asaas\saas\prisma\schema.prisma` (`OrderItem`)
- **Follow-up:** *Why store `price` as `Int` instead of `Float` or `Decimal`?*  
  Using `Int` (whole currency units or smallest unit like paise/cents) avoids IEEE-754 floating-point rounding bugs like `0.1 + 0.2 !== 0.3`.
- **Weak spot:** If you ever need fractional prices (e.g., ₹49.50) without storing paise, `Int` can't represent decimals—clarify whether it represents smallest currency unit or whole rupees.

### 24. How do you find "non-busy" drivers in PostgreSQL during dispatch?
- **Answer:** When querying `admin.drivers` in `vendorAcceptOrderAction` and `delivery.worker.ts`, Prisma uses a relational `none` filter on `driverOrders`. It checks `Role: DRIVER`, `status: ACCEPTED`, `ban: false`, and `driverOrders: { none: { dispatchStatus: { in: [ASSIGNED, MANUALLY_ASSIGNED] }, orderStatus: { notIn: [DELIVERED, CANCELLED] } } }`. That excludes any driver currently carrying an active order in a single SQL query.
- **File path(s):** `D:\asaas\saas\app\actions\orders.ts` (lines 50–69), `D:\asaas\saas\app\workers\delivery.worker.ts` (lines 127–146)
- **Follow-up:** *What if a driver is `ACCEPTED` in Postgres but offline?*  
  The DB query is intersected with `getLiveDrivers(adminId)` from the Socket.io server, so only drivers with an active WebSocket and valid `lat`/`long` are notified.
- **Weak spot:** That driver-eligibility query is duplicated in both `orders.ts` and `delivery.worker.ts`—good candidate to extract into a shared helper.

### 25. Why are `lat` and `long` stored as `String` in `Address` and `StoreAddress` instead of `Float` or PostGIS `geometry`?
- **Answer:** Storing `lat` and `long` as `String` in `Address` and `StoreAddress` makes form handling and Prisma schema management straightforward, and they are cast with `Number(...)` when running the Haversine calculation in TypeScript. Since the fleet per admin is filtered in memory after fetching live sockets, we didn't need PostGIS spatial extensions.
- **File path(s):** `D:\asaas\saas\prisma\schema.prisma` (lines 94–95, 114–115), `D:\asaas\saas\app\workers\delivery.worker.ts` (lines 200–201)
- **Follow-up:** *When would `String` coordinates + in-memory Haversine break down?*  
  If you needed to query thousands of stores or drivers directly in SQL by bounding box or nearest-neighbor index (where PostGIS `GEOGRAPHY` + GiST index is needed).
- **Weak spot:** `String` doesn't enforce numeric ranges at the DB level (though Zod validates inputs). Frame it as an intentional MVP choice to avoid PostGIS setup overhead.

---

## Area 5: APIs & Server Actions (6 Questions)

### 26. Why did you use Next.js Server Actions instead of traditional REST API routes?
- **Answer:** With Server Actions (`'use server'`), client components call typed async functions directly without manually maintaining REST URL paths, HTTP methods, or `fetch` boilerplate. Combined with Zod validation and `handleActionError`, every mutation returns a consistent `{ success, message, data? }` shape. We only used Express REST routes in `app/workers/socket.ts` where external processes (the Next.js server and BullMQ worker) need to talk to the Socket.io server.
- **File path(s):** `D:\asaas\saas\app\api\vendor\action.ts`, `D:\asaas\saas\app\workers\socket.ts`
- **Follow-up:** *What happens if you later build a native mobile app (React Native / Flutter) for drivers?*  
  Server Actions are tied to Next.js's internal RPC protocol, so for a native mobile app you'd expose standard REST `route.ts` endpoints (or a separate API) calling the same service logic.
- **Weak spot:** Putting business logic directly inside `'use server'` functions couples it to Next.js. Extracting core logic into `app/services/` would make adding REST endpoints trivial.

### 27. How does `socket.ts` expose HTTP endpoints alongside WebSockets on the same port?
- **Answer:** `app/workers/socket.ts` creates an Express `app`, wraps it with Node's `createServer(app)`, and attaches Socket.io `new Server(httpServer, ...)` to that same HTTP server on port `3002`. That lets it serve Socket.io WebSocket upgrades and Express REST routes (`/live-drivers/:adminId`, `/admin-alert`, `/driver-alert`) from one process and one port.
- **File path(s):** `D:\asaas\saas\app\workers\socket.ts` (lines 8–18, 68–108)
- **Follow-up:** *Why use Express HTTP POSTs (`/admin-alert`) instead of having the BullMQ worker emit directly through Redis?*  
  It's simpler to debug and guarantees an immediate HTTP acknowledgment, though `@socket.io/redis-emitter` could emit directly via Redis without an HTTP hop.
- **Weak spot:** `/live-drivers/:adminId`, `/admin-alert`, and `/driver-alert` have no internal API key or auth header—anyone who can reach port `3002` can query live drivers or trigger alerts. Frame it honestly: in production, port `3002`'s internal routes should be behind a private network/VPC and protected with a shared internal secret header.

### 28. How do you handle `cache: "no-store"` when querying `/live-drivers/:adminId`?
- **Answer:** In both `orders.ts` and `delivery.worker.ts`, `getLiveDrivers` calls `fetch(..., { cache: "no-store" })`. Because Next.js extends `fetch` with caching behavior, `no-store` ensures we never get stale driver GPS coordinates from a cached response when dispatching an order.
- **File path(s):** `D:\asaas\saas\app\actions\orders.ts` (lines 10–20), `D:\asaas\saas\app\workers\delivery.worker.ts` (lines 13–23)
- **Follow-up:** *What happens if the Socket.io server on port `3002` is down during dispatch?*  
  `getLiveDrivers` catches the error and returns `[]`, so the order doesn't crash—the worker logs no drivers found and schedules the next round (or escalates to admin).
- **Weak spot:** In `orders.ts` (lines 125–128), if `liveDrivers` is empty (`shouldWeSend === false`), `scheduleDriverRoundTimeout` is **not** called, so the order can sit in `SEARCHING` without escalating! Good catch to mention if asked about edge cases.

### 29. How does `getCart` calculate totals safely on the server?
- **Answer:** `getCart` never trusts prices or totals sent from the frontend. It queries the user's `CartItems` joined with `Product` in PostgreSQL, computes `unitPrice = item.product.discountedPrice ?? item.product.price`, multiplies by `item.quantity`, and reduces `totalAmount` on the server.
- **File path(s):** `D:\asaas\saas\app\api\customer\action.ts` (`getCart`, lines 176–246)
- **Follow-up:** *What if a vendor changes a product's price while it's sitting in a customer's cart?*  
  Because `CartItems` only stores `productId` and `quantity`, `getCart` and `orderProducts` always read the live `Product.price` until checkout snapshots it onto `OrderItem`.
- **Weak spot:** None—never trusting client-side prices is best practice.

### 30. How do `updateDriverOrderStatus` and `verifyVendorOtp` ensure a driver can't modify someone else's order?
- **Answer:** Both actions first extract `driverId` from `await requireDriver()` (which verifies the JWT and DB record), and then include `driverId` in the Prisma `where` clause (`where: { id: orderItemId, driverId }`). Even if a driver sends another driver's `orderItemId`, the query matches zero rows.
- **File path(s):** `D:\asaas\saas\app\api\driver\action.ts` (lines 131–151, 269–295)
- **Follow-up:** *Does `updateDriverOrderStatus` enforce valid state-machine transitions (e.g., preventing `PLACED` → `DELIVERED` directly)?*  
  No, it updates `orderStatus` to whatever `nextStatus` is passed.
- **Weak spot:** `updateDriverOrderStatus` doesn't validate allowed transitions or prevent skipping OTP-gated states like `DELIVERED`. Acknowledge that you'd restrict `updateDriverOrderStatus` to non-OTP transitions or enforce an explicit state transition map.

### 31. How do you handle `fcmToken` registration from the client?
- **Answer:** The driver dashboard calls `saveDriverFcmToken(fcmToken)`, which verifies the driver via `requireDriver()`, trims and checks that the token is non-empty, and persists it on `User.fcmToken` in PostgreSQL. Later, if Firebase rejects a token as expired/unregistered, `notificationWorker` clears `fcmToken: null`.
- **File path(s):** `D:\asaas\saas\app\api\driver\action.ts` (lines 25–50), `D:\asaas\saas\app\workers\delivery.worker.ts` (lines 319–327)
- **Follow-up:** *What if a driver logs in on two devices (phone + laptop)?*  
  `User.fcmToken` is a single string column, so the newer device overwrites the older token.
- **Weak spot:** Supporting multiple devices per user would require a separate `DeviceToken` table (`userId`, `token`, `platform`) instead of a single column on `User`.

---

## Area 6: Real-Time / SSE / WebSockets / Push (6 Questions)

### 32. What is SSE (Server-Sent Events), and why did you use Socket.io instead of SSE here?
- **Answer:** SSE is a unidirectional HTTP streaming protocol (`text/event-stream`) where the server pushes events to the browser's `EventSource` API over a single HTTP connection. We didn't use SSE in this project because driver tracking requires **bi-directional** communication—drivers continuously stream `driver-location` and `driver-status` *up* to the server, while the server pushes `location-update` and urgent alerts *down* to admin/customer/driver rooms. With SSE, drivers would still need separate HTTP POST requests for every GPS ping.
- **File path(s):** `D:\asaas\saas\app\workers\socket.ts`, `D:\asaas\saas\app\libs\socket.ts`
- **Follow-up:** *Where in this app would SSE actually be a good fit?*  
  For the customer's live order-status timeline (`PLACED` → `VENDOR_ACCEPTED` → `OUT_OF_DELIVERY` → `DELIVERED`), since the customer only receives updates and never streams data back.
- **Weak spot:** Make sure you clearly state "this codebase uses Socket.io + FCM, not SSE" so you never pretend SSE is implemented when it isn't.

### 33. How does your Socket.io client avoid connecting before a user is ready?
- **Answer:** In `app/libs/socket.ts`, the Socket.io client is initialized with `autoConnect: false`. That prevents unauthenticated or non-driver/admin pages (like the landing page or login page) from opening unnecessary WebSocket connections on mount; components explicitly call `socket.connect()` only when needed.
- **File path(s):** `D:\asaas\saas\app\libs\socket.ts`
- **Follow-up:** *What happens if the connection drops briefly on a driver's mobile network?*  
  Socket.io's `pingInterval: 5000` and `pingTimeout: 5000` in `socket.ts` detect dead connections within ~5–10 seconds, fire `disconnect` (marking the driver offline to the admin), and auto-reconnect on the client.
- **Weak spot:** `socket.ts` hardcodes `"http://localhost:3002"` and CORS `origin: "http://localhost:3000"`. In production, both must come from `NEXT_PUBLIC_SOCKET_URL` and `FRONTEND_URL` env vars.

### 34. How does the Redis Streams adapter help your Socket.io server?
- **Answer:** `@socket.io/redis-streams-adapter` connects Socket.io to Redis (`redisConnection`). If you run multiple Socket.io server instances behind a load balancer, `io.to(adminId).emit(...)` or `io.fetchSockets()` on Instance A will still reach sockets connected to Instance B via Redis Streams.
- **File path(s):** `D:\asaas\saas\app\workers\socket.ts` (lines 4, 17)
- **Follow-up:** *Why Redis Streams adapter instead of the classic Redis Pub/Sub adapter?*  
  Redis Streams persists messages briefly in a stream, allowing connection state recovery and better reliability than fire-and-forget Pub/Sub.
- **Weak spot:** Notice `socket.ts` shares the single `redisConnection` singleton, which in `redis.ts` has `maxRetriesPerRequest: null` (meant for BullMQ). Calling out that Socket.io adapter usually works fine with it, or prefers dedicated pub/sub clients if needed, shows depth.

### 35. How do drivers receive delivery requests when they aren't actively looking at the web tab?
- **Answer:** Delivery offers are sent via **Firebase Cloud Messaging (FCM)** queued in BullMQ's `DELIVERY_QUEUES.NOTIFICATIONS`. The `notificationWorker` calls `getAdminMessaging().send(...)` with `webpush.headers.Urgency: "high"` and `requireInteraction: true`, and `public/firebase-messaging-sw.js` handles background push delivery in the browser. Clicking the notification links to `/dashboard/driver`.
- **File path(s):** `D:\asaas\saas\app\workers\delivery.worker.ts` (lines 272–337), `D:\asaas\saas\public\firebase-messaging-sw.js`
- **Follow-up:** *Why queue FCM notifications in BullMQ instead of calling `firebase-admin` directly inside `vendorAcceptOrderAction`?*  
  If you find 10 nearby drivers, calling FCM synchronously in a loop would block the HTTP response and fail without retries on transient network errors; BullMQ sends them asynchronously with `concurrency: 10` and 3 retries.
- **Weak spot:** If a driver's browser doesn't grant Notification permissions or `fcmToken` is `null`, `notificationWorker` simply skips the push (`return;`)—so that driver won't get offers unless they also listen on Socket.io.

### 36. How does `socket.ts` handle driver presence (online vs. offline)?
- **Answer:** When a driver goes online, they emit `driver-status` with `{ driverId, adminId, status: true }`. The server stores `driverId` and `adminId` on `socket.data`, joins the driver's room, and broadcasts `status-update` to `adminId`. When the socket disconnects, the `disconnect` listener reads `socket.data` and automatically emits `status-update` with `status: false` to the admin.
- **File path(s):** `D:\asaas\saas\app\workers\socket.ts` (lines 46–65)
- **Follow-up:** *What happens if a driver opens two tabs and closes one?*  
  Because `disconnect` emits `status: false` as soon as *any* socket with `socket.data.driverId` disconnects, closing one tab could falsely mark the driver offline even if the second tab is open.
- **Weak spot:** Tracking presence per-socket instead of checking `io.in(driverId).fetchSockets().length === 0` before emitting `status: false` is a classic edge case you can mention.

### 37. How does `join-driver` immediately sync a driver's location?
- **Answer:** When a client (e.g., customer or admin tracking map) emits `join-driver` with a `driverId`, the server joins that room and immediately emits `ping-driver-location` to `io.to(driverId)`. That prompts the driver's client to send a fresh `driver-location` GPS ping right away instead of waiting for the next interval.
- **File path(s):** `D:\asaas\saas\app\workers\socket.ts` (lines 28–32)
- **Follow-up:** *Is `driver-location` broadcast to the admin room or the driver room?*  
  In `socket.ts` line 40, `io.to(data.driverId).emit("location-update", ...)` emits to the `driverId` room, which anyone tracking that driver (admin/customer) joined via `join-driver`.
- **Weak spot:** Anyone who knows a `driverId` can emit `join-driver` and subscribe to their live GPS coordinates—no authorization check verifies whether that customer actually has an active order with that driver.

---

## Area 7: Performance & Caching (5 Questions)

### 38. How does TanStack React Query optimize client-side data fetching in your dashboards?
- **Answer:** `QueryProvider` wraps the app with a `QueryClient` configured with `staleTime: 60 * 1000` (1 minute) and `refetchOnWindowFocus: false`. That prevents redundant Server Action/network calls every time a user switches browser tabs or remounts a component within 60 seconds, keeping the UI snappy while reducing load on PostgreSQL.
- **File path(s):** `D:\asaas\saas\app\provider\QueryProvider.tsx`
- **Follow-up:** *Why set `refetchOnWindowFocus: false`?*  
  During active operations (like an admin or driver switching between maps/tabs), aggressive focus refetching creates unnecessary DB spikes; real-time updates are already pushed via Socket.io.
- **Weak spot:** Because `staleTime` is 60s, mutations (like approving a vendor or accepting an order) must explicitly call `queryClient.invalidateQueries(...)` on success, otherwise the UI can show stale data for up to a minute.

### 39. What Next.js 16 performance flags did you enable in `next.config.ts`?
- **Answer:** `next.config.ts` enables `cacheComponents: true`, `partialPrefetching: true`, and `turbopack` with `@tailwindcss/turbopack`. `cacheComponents` enables Next.js 16's component-level caching/PPR model, while `turbopack` speeds up local compilation and CSS bundling.
- **File path(s):** `D:\asaas\saas\next.config.ts`
- **Follow-up:** *How do you keep dynamic user-specific dashboards from being statically cached?*  
  Reading `cookies()` inside `getSession()` opts those server renders into dynamic per-request rendering automatically.
- **Weak spot:** Don't overclaim custom `"use cache"` directives unless you used them—stick to explaining what `next.config.ts` enables.

### 40. How do you prevent PostgreSQL connection exhaustion in Next.js development and serverless environments?
- **Answer:** In `app/libs/prisma.ts`, I use the `globalThis.prisma` singleton pattern alongside `@prisma/adapter-pg`. In Next.js dev mode, hot-reloading re-executes module files; caching the `PrismaClient` instance on `globalThis` when `NODE_ENV !== "production"` prevents creating a new connection pool on every file save.
- **File path(s):** `D:\asaas\saas\app\libs\prisma.ts`
- **Follow-up:** *Why did you do the same `global.globalRedisClient` pattern in `redis.ts`?*  
  Same reason—to avoid leaking open `ioredis` TCP connections across Next.js hot reloads.
- **Weak spot:** In a multi-worker or serverless deployment (e.g., Vercel), each lambda still opens its own pool, so you'd add PgBouncer / Prisma Accelerate in front of Postgres.

### 41. How does BullMQ manage memory in Redis so completed jobs don't fill up RAM?
- **Answer:** Both `dispatchQueue` and `notificationQueue` set `removeOnComplete: true` in `defaultJobOptions`. Once a timeout or push notification succeeds, BullMQ immediately deletes the job data from Redis so memory stays bounded. Meanwhile, `removeOnFail: false` keeps failed jobs so we can inspect and retry them in Bull Board.
- **File path(s):** `D:\asaas\saas\app\libs\queue\delivery.queue.ts` (lines 14–15, 27–28)
- **Follow-up:** *What happens if thousands of jobs fail and `removeOnFail: false` fills Redis?*  
  In production, you'd change `removeOnFail` to `{ count: 1000 }` or `{ age: 7 * 24 * 3600 }` so failed jobs are capped/aged out.
- **Weak spot:** Unbounded `removeOnFail: false` can eventually grow Redis memory if an external service like FCM has a prolonged outage.

### 42. Why did you offload Haversine distance sorting to Node.js/TypeScript instead of running it in SQL?
- **Answer:** For a given `adminId`, we only care about drivers who are *currently online* in Socket.io (`/live-drivers/:adminId`) and not busy. That list is typically small (dozens to low hundreds of drivers), so computing `getDistanceInKm` in JS and sorting in memory takes microseconds and avoids keeping live GPS coordinates updated in PostgreSQL every 5 seconds.
- **File path(s):** `D:\asaas\saas\distance.ts`, `D:\asaas\saas\app\workers\delivery.worker.ts` (lines 197–211)
- **Follow-up:** *If your platform scaled to 50,000 online drivers in one city, how would you optimize this?*  
  Store live driver coordinates in **Redis Geo (`GEOADD` / `GEOSEARCH`)** so Redis filters by radius in O(N + log M) without transferring all 50,000 coordinates over HTTP to the worker.
- **Weak spot:** Fetching *all* `io.fetchSockets()` and returning every driver's coordinates over HTTP works for small fleets, but Redis `GEOSEARCH` is the clear scaling upgrade.

---

## Area 8: Infra & Deployment (5 Questions)

### 43. What does your `docker-compose.yml` run, and why is `--appendonly yes` enabled on Redis?
- **Answer:** `docker-compose.yml` runs `redis:7-alpine` on port `6379` with a persistent volume `redis_data`, plus `rediscommander/redis-commander` on port `8081` for inspecting Redis keys in the browser. `--appendonly yes` enables Redis AOF (Append-Only File) persistence, ensuring BullMQ's delayed dispatch jobs survive a Redis container restart instead of vanishing from RAM.
- **File path(s):** `D:\asaas\saas\docker-compose.yml`
- **Follow-up:** *Where is PostgreSQL hosted since it's not in `docker-compose.yml`?*  
  PostgreSQL is configured externally via `DATABASE_URL` in `.env` (e.g., a local Postgres install or managed cloud Postgres).
- **Weak spot:** `docker-compose.yml` only covers Redis, not the Next.js app, Socket server, or BullMQ workers—so full containerized deployment would need Dockerfiles/services for those three processes too.

### 44. How do you monitor and debug background queues in development?
- **Answer:** `app/workers/dashboard.ts` spins up an Express server on port `3001` mounting `@bull-board/express` at `/admin/queues`. It connects `BullMQAdapter(dispatchQueue)` and `BullMQAdapter(notificationQueue)` so you can visually inspect waiting, delayed, active, completed, and failed jobs, view stack traces, and manually retry jobs.
- **File path(s):** `D:\asaas\saas\app\workers\dashboard.ts`, `D:\asaas\saas\package.json` (`dashboard:dev`)
- **Follow-up:** *Is `/admin/queues` protected by authentication?*  
  No, right now it's an unauthenticated local dev dashboard on port `3001`.
- **Weak spot:** Never expose Bull Board on a public port in production without Basic Auth / VPN / admin middleware.

### 45. Why does `redis.ts` set `maxRetriesPerRequest: null` and `enableReadyCheck: false`?
- **Answer:** BullMQ workers use blocking Redis commands (`BRPOPLPUSH` / `BZPOPMIN`) to wait for jobs. By default, `ioredis` throws an error after 20 failed retries per command, which crashes BullMQ workers during brief Redis blips; setting `maxRetriesPerRequest: null` is explicitly required by BullMQ so workers wait indefinitely for Redis to recover.
- **File path(s):** `D:\asaas\saas\app\libs\queue\redis.ts` (lines 7–8)
- **Follow-up:** *What's the downside of `maxRetriesPerRequest: null` if you share that same `redisConnection` with normal non-worker code?*  
  Normal Redis reads/writes on that connection would hang indefinitely instead of failing fast if Redis is down, so in production you'd use separate `ioredis` connections for BullMQ workers vs. fast-fail API caching.
- **Weak spot:** Sharing one `redisConnection` across BullMQ queues, BullMQ workers, and the Socket.io adapter means all three inherit `maxRetriesPerRequest: null`.

### 46. How are `FIREBASE_PRIVATE_KEY` formatting issues handled in your deployment config?
- **Answer:** Environment variables often wrap PEM keys in quotes or escape newlines as literal `\n`. In `app/libs/firebase-admin.ts`, the initializer trims whitespace, strips surrounding quotes/commas, and replaces `\\n` with actual `\n` characters before calling `cert(...)`, and caches the initialized app via `getApps().length > 0`.
- **File path(s):** `D:\asaas\saas\app\libs\firebase-admin.ts`
- **Follow-up:** *What happens if Firebase env vars are missing when the worker boots?*  
  It throws a clear error inside `getAdminMessaging()` when a notification job runs, rather than silently failing.
- **Weak spot:** Because `getFirebaseAdminApp()` is lazy-called inside `notificationWorker`, missing env vars won't be caught at startup until the first notification job actually executes.

### 47. How many processes need to be running for the full system to work?
- **Answer:** Four processes (plus PostgreSQL and Redis): `pnpm dev` / `next start` for the Next.js app (port `3000`), `pnpm worker:dev` for BullMQ workers (`app/workers/index.ts`), `pnpm socket:dev` for the Socket.io + HTTP server (port `3002`), and optionally `pnpm dashboard:dev` for Bull Board (port `3001`).
- **File path(s):** `D:\asaas\saas\package.json` (lines 6–17)
- **Follow-up:** *How would you run these in production?*  
  Package them as separate containers (or PM2/systemd processes) behind Nginx/a load balancer, with sticky sessions or WebSocket upgrade rules for `/socket.io` and horizontal scaling for the Next.js and worker containers.
- **Weak spot:** In dev, `pnpm worker:dev` and `pnpm socket:dev` use `tsx watch`, which isn't meant for production—you'd compile or run with `node` / `tsx` without `watch`.

---

## Area 9: Decisions & Trade-Offs (4 Questions)

### 48. Why use BullMQ delayed jobs for timeouts instead of a cron job polling PostgreSQL every 10 seconds?
- **Answer:** A cron job polling Postgres every 10 seconds wastes DB queries when there are no pending orders and introduces up to 10 seconds of jitter. BullMQ stores exact delayed timestamps in Redis sorted sets and fires the worker right when the delay expires (e.g., 180s vendor timeout or 30s driver round timeout). Plus, `cancelVendorTimeout` can cancel a pending timeout in O(log N) by its deterministic `jobId` (`vendor-timeout-${orderId}`).
- **File path(s):** `D:\asaas\saas\app\libs\queue\delivery.queue.ts`
- **Follow-up:** *What if `cancelVendorTimeout` is called right after the timeout job already started executing?*  
  The worker's `VENDOR_RESPONSE_TIMEOUT` handler checks `if (order && order.orderStatus === "PLACED")` before cancelling, making the job **idempotent** and race-safe.
- **Weak spot:** Notice `orders.ts` schedules `scheduleDriverRoundTimeout(..., 10)` (10s) for Round 1, while `delivery.worker.ts` schedules `30`s for Rounds 2 & 3, and `delivery.queue.ts` defaults to `60`s. Be ready to explain those numbers were tuned for fast local testing.

### 49. Why store live driver locations in Socket.io memory (`socket.data`) instead of writing GPS pings to PostgreSQL?
- **Answer:** Drivers emit GPS pings every few seconds. Writing every ping to PostgreSQL would generate massive write IOPS, table bloat (dead tuples from frequent `UPDATE`s), and unnecessary WAL growth for ephemeral data that is stale 5 seconds later. Keeping coordinates in `socket.data` (in-memory on the Socket.io server) gives zero-DB-overhead reads via `/live-drivers/:adminId`.
- **File path(s):** `D:\asaas\saas\app\workers\socket.ts` (lines 34–44, 68–84)
- **Follow-up:** *What's the trade-off of keeping coordinates in `socket.data`?*  
  If the Socket.io server restarts, driver coordinates are lost until drivers reconnect and send their next ping—and `io.fetchSockets()` across multiple nodes has cross-node serialization overhead compared to Redis `GEOADD`.
- **Weak spot:** Mentioning Redis `GEOADD` with a 30-second TTL as the natural next step shows strong systems judgment.

### 50. Why did you choose a two-OTP handover (`vendorOtp` + `customerOtp`) instead of a single delivery OTP?
- **Answer:** A single OTP only proves the customer received *something*, not that the right driver picked it up from the vendor. Splitting it into `vendorOtp` (verified at store pickup → moves order to `OUT_OF_DELIVERY`) and `customerOtp` (verified at doorstep → moves order to `DELIVERED`) creates an auditable chain of custody at both handoffs.
- **File path(s):** `D:\asaas\saas\prisma\schema.prisma` (`OrderItem`), `D:\asaas\saas\app\api\driver\action.ts`
- **Follow-up:** *How are those OTPs generated—are they cryptographically random?*  
  They use `Math.floor(1000 + Math.random() * 9000)`.
- **Weak spot:** `Math.random()` is not cryptographically secure (`crypto.randomInt(1000, 10000)` is better), and notice `OrderItem` also has a legacy unused `otp Int?` field alongside `vendorOtp` and `customerOtp`.

### 51. What is the biggest architectural bottleneck in this codebase right now if traffic 100x'd?
- **Answer:** Three things: (1) `requireAdmin`/`requireVendor`/`requireDriver` hitting PostgreSQL on every single Server Action instead of caching user `ban`/`status` in Redis; (2) `io.fetchSockets()` fetching all sockets on `/live-drivers/:adminId` instead of Redis `GEOSEARCH`; and (3) `homePageProducts` returning all `AvailableProduct` rows with no pagination or geospatial filtering.
- **File path(s):** `D:\asaas\saas\app\api\auth\action.ts`, `D:\asaas\saas\app\workers\socket.ts`, `D:\asaas\saas\app\api\customer\action.ts`
- **Follow-up:** *Which one would you fix first?*  
  Pagination + geospatial filtering on `homePageProducts` (since customer reads are the highest-traffic path) and Redis caching for auth status checks.
- **Weak spot:** Being able to proactively critique your own bottlenecks is a huge green flag in interviews.

---

## Area 10: Resume Deep-Dives (4 Questions)

### 52. Your resume says "Architected a modular NestJS backplane" for this project, but the repo is Next.js 16—how do you explain that?
- **Answer:** Be honest and clear: the architecture concepts on the resume (multi-tenant isolation, 5-tier RBAC, BullMQ + Redis choreography, Haversine dispatch, Zod contracts) are all implemented in `D:\asaas\saas`, using **Next.js 16 Server Actions + Express/Socket.io + BullMQ workers** as the backend rather than NestJS. (If you also built or prototyped a NestJS version elsewhere, state that briefly without bluffing.)
- **File path(s):** `e:\revise\Rohit Patil Resume.pdf`, `D:\asaas\saas\package.json`
- **Follow-up:** *How would you map this codebase's structure to NestJS if we asked you to migrate it?*  
  Each `app/api/<role>/` folder maps cleanly to a NestJS Module (`AuthModule`, `VendorModule`, `DriverModule`, `AdminModule`), `require*` guards map to NestJS `Guards`, and `zodError` maps to a NestJS `ValidationPipe` / `ExceptionFilter`.
- **Weak spot:** Never claim `D:\asaas\saas` is NestJS if they are looking at your GitHub repo—own the stack transparently.

### 53. On your resume, you mention "deterministic transaction locks" in Parkcade—how does that compare to how you handled concurrency here?
- **Answer:** In Parkcade (parking bookings), preventing double-booking requires locking or serializing concurrent booking writes in PostgreSQL. In `D:\asaas\saas`, I solved the exact same class of race condition in two ways: `prisma.$transaction` with conditional stock decrement (`quantity: { gte: item.quantity }`) during checkout, and atomic conditional `updateMany` (`driverId: null, dispatchStatus: SEARCHING`) when drivers race to accept an order.
- **File path(s):** `e:\revise\Rohit Patil Resume.pdf`, `D:\asaas\saas\app\api\driver\action.ts`, `D:\asaas\saas\app\api\customer\action.ts`
- **Follow-up:** *When would you use `SELECT ... FOR UPDATE` (pessimistic locking) instead of conditional `updateMany` (optimistic)?*  
  When contention on the exact same row is extremely high and retries are expensive—like a hot parking spot or flash-sale SKU—pessimistic locking queues transactions cleanly rather than failing them.
- **Weak spot:** Parkcade isn't in `D:\asaas\saas`, so only speak to Parkcade details you can genuinely back up.

### 54. Your Shellel internship mentions a multi-layer caching pipeline (`CDN → SSR → Redis → DB`). How does that compare to caching in this project?
- **Answer:** At Shellel, public-facing pages benefited from CDN and SSR caching in front of Redis and DB. In `D:\asaas\saas`, most views are authenticated, role-scoped dashboards with real-time order state, so aggressive CDN caching doesn't fit; instead, caching is handled on the client via TanStack React Query (`staleTime: 60s`), in PostgreSQL via the `AvailableProduct` view, and in Next.js 16 via `cacheComponents: true`.
- **File path(s):** `e:\revise\Rohit Patil Resume.pdf`, `D:\asaas\saas\app\provider\QueryProvider.tsx`, `D:\asaas\saas\next.config.ts`
- **Follow-up:** *Where could you add a Redis cache layer in `D:\asaas\saas`?*  
  Caching `AvailableProduct` feed results with short TTL (invalidated on product/stock updates) and caching `User.ban`/`User.status` for `require*` auth checks.
- **Weak spot:** Don't claim `D:\asaas\saas` has a Redis read-through cache for products—Redis here is used for BullMQ queues and the Socket.io Streams adapter.

### 55. Your resume highlights "end-to-end type safety via Zod to prevent schema drift"—how is that actually wired up here?
- **Answer:** Every role's `schema.ts` defines Zod schemas (like `createStoreSchema`, `productBodySchema`, `loginUserSchema`) which validate incoming `unknown` payloads in `action.ts` via `safeParse`. On the frontend, `react-hook-form` uses `@hookform/resolvers` with those same Zod schemas, and Prisma generates strict TypeScript types from `schema.prisma`, keeping form, API boundary, and DB aligned.
- **File path(s):** `D:\asaas\saas\app\api\vendor\schema.ts`, `D:\asaas\saas\package.json` (`@hookform/resolvers`, `zod`)
- **Follow-up:** *What happens if you add a required column in `schema.prisma` and forget to update your Zod schema?*  
  `prisma.<model>.create` inside `action.ts` will immediately fail TypeScript compilation (`tsc`), catching the drift before runtime.
- **Weak spot:** As noted earlier, a few actions (`addToCart`, `driverAcceptOrder`) take primitive arguments without a Zod schema.

---

## Step 3: Extras

### Top 10 Questions You're Most Likely to Get
1. **Walk me through the architecture of your Quick Commerce system.** (Q1)
2. **How did you make this application multi-tenant?** (Q7, Q8)
3. **What is SSE, how does it differ from WebSockets/Socket.io, and why did you use Socket.io here?** (Q32)
4. **How do you prevent two drivers from accepting the same order simultaneously?** (Q19)
5. **Walk me through your authentication & 5-tier RBAC flow—why re-query Postgres if you have a JWT?** (Q13, Q14)
6. **Why use BullMQ + Redis instead of `setTimeout` or cron jobs for dispatch and timeouts?** (Q48)
7. **How does your expanding-radius Haversine driver dispatch work, and what happens if all 3 rounds fail?** (Q5, Q42)
8. **How do you prevent negative inventory / overselling during checkout?** (Q20)
9. **Why use both Socket.io AND Firebase Cloud Messaging (FCM)?** (Q35)
10. **Your resume says NestJS, but this repo is Next.js Server Actions—why?** (Q52)

---

### Resume Claims to Be Careful About
- **"Architected a modular NestJS backplane"** on the Quick Commerce project: `D:\asaas\saas` is **Next.js 16 Server Actions + Express/Socket.io + BullMQ**, not NestJS. Be ready to explain this cleanly without getting defensive.
- **Kubernetes & Nginx** listed under DevOps & Tools: Neither Kubernetes manifests nor an `nginx.conf` exist in `D:\asaas\saas` (only `docker-compose.yml` for Redis). Only claim hands-on Kubernetes/Nginx experience if you've actually deployed with them elsewhere.
- **Redis (Caching/Sessions)** on Skills: In `D:\asaas\saas`, Redis is used for **BullMQ job queues** and **Socket.io Redis Streams adapter**, *not* for JWT session storage or DB query caching.
- **Auto-accept / vendor timeout nuance:** `orderProducts` currently calls `vendorAcceptOrderAction` right after checkout, so the `VENDOR_RESPONSE_TIMEOUT` job is only triggered if an order is created in `PLACED` state without auto-accepting.

---

### 5 Things You Should Be Able to Draw on a Whiteboard

#### 1. Multi-Process System Architecture
```text
[Browser: Customer / Vendor / Driver / Admin]
       │                         ▲
       │ Server Actions          │ WebSocket (GPS, Status, Urgent Alerts)
       ▼                         ▼
[Next.js 16 App :3000] ◄──HTTP──► [Express + Socket.io :3002]
       │                                    │
       ├──► [PostgreSQL (Prisma 7)]         │ @socket.io/redis-streams-adapter
       │         ▲                          ▼
       └──► [Redis :6379] ◄────────── [BullMQ Workers]
            (BullMQ + Streams)              │
                                            ▼
                                   [Firebase FCM Push]
```

#### 2. Multi-Tenant & 5-Tier RBAC Hierarchy
```text
SUPER_ADMIN (Platform)
   └── creates Company ──► creates ADMIN (sets dispatch `range`)
                                ├── AdminVendors (`adminId`) ──► VENDOR ──► 1:1 Store ──► Products
                                └── AdminDrivers (`adminDriverId`) ──► DRIVER ──► OrderItems
CUSTOMER (Global) ──► browses AvailableProduct VIEW ──► places Order ──► OrderItems
```

#### 3. Order & Expanding-Radius Dispatch Lifecycle
```text
[Checkout $transaction]
   │  Check stock → Create Order + OrderItems (vendorOtp, customerOtp) → Decrement stock → Clear cart
   ▼
[SEARCHING] ──► Query Socket.io /live-drivers/:adminId ∩ DB non-busy drivers
   │            Filter & sort via Haversine (distance.ts) → Queue FCM Round 1
   ▼
[BullMQ: DRIVER_ROUND_TIMEOUT]
   ├── Round 1 expires (range/3) ──► Round 2 (2*range/3)
   ├── Round 2 expires           ──► Round 3 (full range)
   └── Round 3 expires           ──► NEEDS_ADMIN + POST /admin-alert (Urgent Modal)
```

#### 4. Driver Race Condition & Two-Stage OTP Handover
```text
Driver A & B tap "Accept" simultaneously
   │
   ▼  Atomic SQL: UPDATE OrderItem SET driverId=?, dispatchStatus='ASSIGNED'
   │              WHERE id=? AND dispatchStatus='SEARCHING' AND driverId IS NULL
   ├── Driver A: count === 1 (Wins!)
   └── Driver B: count === 0 ("Already accepted")
   │
   ▼  At Store: verifyVendorOtp()   [3 wrong attempts → 30s cooldownUntil] ──► OUT_OF_DELIVERY
   ▼  At Door:  verifyCustomerOtp() [3 wrong attempts → 30s cooldownUntil] ──► DELIVERED
```

#### 5. Zero-Trust Auth Request Flow
```text
Request to /dashboard/admin/*
   │
   ▼  1. Edge/Route Check (proxy.ts): Verify `access_token` cookie (jose HS256) + role path match
   ▼  2. Server Action (requireAdmin): Re-query PostgreSQL (`ban: false`, `companyId` present)
   ▼  3. Zod `.safeParse(body)` ──► Scoped Prisma query (`where: { adminId, companyId }`)
```
