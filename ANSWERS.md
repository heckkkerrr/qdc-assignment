---

# ANSWERS.md

## 1.

The current `OrdersService` in `server/src/orders/orders.service.ts` stores 
all data in a module-level `const ORDERS: Order[]` array. This works for a 
demo but has three critical problems at production scale:

First, **data loss on restart** — every server restart wipes all orders since 
nothing is persisted. Second, **no concurrency safety** — two simultaneous 
requests modifying `ORDERS` could corrupt data since JavaScript is single-threaded 
but async operations can interleave. Third, **no querying capability** — 
`findAll()` loads every order into memory regardless of how many exist.

For production I would introduce a **repository pattern**: create an 
`OrdersRepository` class that wraps a database client (PostgreSQL via TypeORM 
or Prisma), keeping `OrdersService` focused on business logic while the 
repository handles all data access. The `findAll()` method would accept 
pagination parameters, and `findOne()` would push the lookup to the database 
index rather than a JavaScript `.find()` scan. I would also add a 
`UpdateOrderStatus` method with optimistic locking to handle concurrent 
garment status updates safely.

## 2.

The current `GET /api/orders/:id` in `orders.controller.ts` returns either 
an `Order` object or `{ error: string }` with HTTP 200 in both cases. The 
core tradeoff is simplicity versus correctness — it is easy to implement but 
breaks every HTTP client that relies on status codes to detect failures. A 
client calling this endpoint cannot distinguish a found order from a not-found 
error without inspecting the response body structure.

For a real-world POS API I would use NestJS built-in exceptions. In 
`getOrder()` I would throw `throw new NotFoundException(\`Order \${id} not found\`)` 
which NestJS automatically serializes as HTTP 404 with a consistent error body. 
I would also add a global exception filter to ensure all errors return a 
uniform shape: `{ statusCode, message, timestamp, path }`. This makes the API 
predictable for frontend code and third-party integrations like billing systems.

## 3.

The current `App.tsx` has a single `useEffect` that calls 
`fetch('http://localhost:3001/api/orders')` directly. This works for one 
endpoint but becomes unmaintainable as the dashboard grows because API logic, 
loading state, and UI rendering are all mixed in one component.

I would restructure in three layers. First, extract all `fetch` calls into a 
dedicated `src/api/orders.ts` module with typed functions like 
`fetchOrders(): Promise<Order[]>` and `fetchOrderSummary(): Promise<StatusSummary>`. 
This keeps the hardcoded base URL in one place. Second, introduce custom hooks 
like `useOrders()` and `useGarmentSummary()` that manage loading/error/data 
state, so `App.tsx` just calls `const { orders, loading, error } = useOrders()`. 
Third, for filters and pagination, I would use URL search params via 
`useSearchParams` so the filter state is bookmarkable and shareable. This 
structure means adding a new API call never touches existing components.

## 4.

The current `Order` and `Garment` interfaces in `orders.service.ts` are minimal. 
Several real-world fields are missing that would cause problems in a live QDC 
environment:

On `Garment`: no `serviceType` (dry-clean vs wash-fold vs press-only), no 
`price`, no `notes` for special instructions, no `updatedAt` timestamp to 
track how long a garment has been in each status. A garment stuck in 
`in_cleaning` for 3 days with no timestamp is invisible to the business.

On `Order`: no `status` field at the order level (only garments have status), 
no `dueDate` for promised pickup time, no `paymentStatus` (unpaid/paid/prepaid 
package), no `phoneNumber` for SMS notifications when garments are ready.

Edge cases in the current model: what happens when only some garments in an 
order are `ready`? The order has no aggregate status. I would add a computed 
`orderStatus` derived from garment statuses — `ready` only when all garments 
are ready, `partial_ready` when some are. I would also add a `PrepaidPackage` 
entity linked to a customer to support package-based billing.

## 5.

The risk of AI-generated code in `OrdersService` and the frontend falls into 
three categories:

**Silent correctness bugs**: The `getGarmentStatusSummary()` method I added 
iterates nested arrays. AI-generated loops often have off-by-one errors or 
miss edge cases like empty `garments` arrays. I would write unit tests using 
Jest covering: empty ORDERS array, orders with zero garments, and all four 
status types present.

**Type safety gaps**: AI tools sometimes use `any` or loose types. In 
`orders.controller.ts` the return type `Order | { error: string }` is 
technically correct but loses type safety downstream. I would run 
`tsc --noEmit --strict` as a CI check to catch these.

**Security blind spots**: AI-generated code rarely adds input validation. 
The `:id` param in `getOrder()` is passed directly to `findOne()` with no 
sanitization. In a database-backed version this could enable injection attacks. 
I would add NestJS `ValidationPipe` globally and use class-validator DTOs for 
all inputs before shipping.

## 6.

The current architecture is pure REST — `GET /api/orders` is polled manually. 
To add real-time garment status updates I would evaluate two approaches:

**Server-Sent Events (SSE)**: NestJS supports SSE natively via `@Sse()` 
decorator. I would add a `GET /api/orders/events` endpoint that pushes a 
status update event whenever a garment transitions. The React frontend would 
use the browser's `EventSource` API to listen. SSE is unidirectional 
(server → client) which is sufficient for a status board, works over standard 
HTTP/2, and requires no additional infrastructure.

**WebSockets**: More powerful but heavier — requires `@nestjs/websockets` and 
socket.io, adds connection state management, and is harder to scale behind a 
load balancer without sticky sessions or a Redis adapter.

For a QDC garment status board I would choose **SSE** — the data flow is 
one-directional, the update frequency is low (status changes happen minutes 
apart), and it avoids the operational complexity of WebSockets. The tradeoff 
is SSE does not support binary data and has a browser connection limit of 6 
per domain, but neither matters for this use case.

---
