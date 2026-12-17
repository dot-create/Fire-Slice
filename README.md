# Slice & Fire — WhatsApp-First Restaurant Ordering & Automation Platform

> A self-hosted direct-ordering platform for independent restaurants, combining conversational commerce, mobile web ordering and kitchen operations.
>
> This repository is a documentation and product demonstration showcase. Application source code is not publicly included.

| Project profile | Details |
| --- | --- |
| Role | Solo full-stack developer |
| Domain | FoodTech · Conversational commerce · Business automation |
| Stack | Node.js, Express, SQLite, Vanilla JavaScript, WhatsApp Cloud API |
| Architecture | Event-driven, single-process application |
| Status | Feature-complete single-shop MVP; final production validation pending |
| Quality assurance | 361 passing automated assertions across 50+ scenarios, as reported in project documentation |

![Slice & Fire product workflow: guided chat, free-text chat, or mobile web cart converge on order validation, kitchen dashboard and WhatsApp updates](https://github.com/dot-create/Fire-Slice/raw/a4aa58445cbea6c859622f98d86132b583a3bb7b/assets/product-workflow.svg)

[Watch the demo](#product-demo) · [Chat ordering](#chat-ordering) · [Mobile web cart](#mobile-web-cart) · [Kitchen dashboard](#kitchen-dashboard) · [Order flow](#complete-order-flow) · [Architecture](#architecture) · [Testing](#testing-and-reliability)

## Product demo

Watch the original product walkthrough, presented in a compressed playback copy for GitHub's inline video player. The full-resolution original is preserved separately in the profile repository to maintain the existing download link.

https://github.com/user-attachments/assets/d729dfcd-dcbf-4059-9dfd-afbebe83879b

[Download the original MP4 (1080 × 1920, 56 seconds)](https://github.com/dot-create/dot-create/raw/refs/heads/main/slice-and-fire-demo.mp4)

## Business problem and solution

Independent restaurants often rely on phone orders or third-party delivery marketplaces. Manual order-taking creates friction during busy periods, while marketplace commissions can reduce order margins. Slice & Fire gives restaurants a direct-to-customer channel using an interface customers already know: WhatsApp.

The platform is designed to reduce manual order entry, simplify fulfillment and preserve direct customer relationships without a separate customer app or marketplace commission on orders placed directly.

## Product experience

### Customer ordering

- Interactive WhatsApp menu with food categories, image and guided prompts.
- Guided and free-text ordering with order review, pickup or delivery selection and confirmation.
- Returning-customer shortcuts, saved name and address, and last-order reordering.
- Optional shared location pin for configurable distance-based delivery pricing.
- Mobile-first web cart accessed from a tokenized WhatsApp link, with server-side menu validation.
- Automated order-status notifications and the option to request human assistance.

### Chat ordering

Customers can order within the same WhatsApp conversation through two complementary paths. Both share the same session, authoritative menu, cart, fulfillment rules and confirmation process.

| Path | Input method | Illustrated exchanges |
| --- | --- | --- |
| **[A1 — Guided ordering](#path-a1--guided-ordering)** | Step-by-step menu, size, quantity and fulfillment prompts | 9 customer/bot exchanges |
| **[A2 — Free-text ordering](#path-a2--free-text-ordering)** | One natural-language order with supported details extracted by a deterministic parser; prompts for missing information | 5 customer/bot exchanges |

The following illustrations reproduce the documented [conversation examples](#conversation-examples) using the same item, quantity, pricing and order IDs. Brackets denote UI actions or internal processing, not additional customer messages. The exchange counts describe these examples, not a universal message count.

#### Path A1 — Guided ordering

![Path A1 — complete guided WhatsApp ordering conversation](https://github.com/dot-create/Fire-Slice/raw/00f5a0d9c18c76bea8f7729458ed3d38355049ca/assets/chat-ordering-workflow.svg)

#### Path A2 — Free-text ordering

![Path A2 — complete free-text WhatsApp ordering conversation](https://github.com/dot-create/Fire-Slice/raw/00f5a0d9c18c76bea8f7729458ed3d38355049ca/assets/chat-ordering-free-text.svg)

The free-text parser is rule-based, not LLM-powered. Optional location pins, returning-customer shortcuts, order updates and staff handoff are available where applicable.

### Mobile web cart

![Path B — mobile checkout from WhatsApp link to order #43 confirmation](https://github.com/dot-create/Fire-Slice/raw/7643e960604a8ac0d0cbf776f416b0202d00bd42/assets/mobile-web-cart-workflow.svg)

**Path B — from WhatsApp to web checkout.** The customer receives a tokenized link, builds a live cart, enters pickup or delivery details and submits the order. The server checks token validity, authoritative menu prices and delivery eligibility. On success, it records the order, consumes the single-use link and sends a WhatsApp confirmation; the order appears in the kitchen dashboard. The illustration uses the same example as [Path B below](#conversation-examples).

| Checkout control | Behavior |
| --- | --- |
| Access | Per-customer single-use link, valid for 24 hours |
| Cart | Item, size and quantity selection; reactive totals |
| Fulfillment | Pickup or delivery, with optional location pin |
| Submission | Server-side revalidation, rate limiting and conditional token claim |
| Outcome | WhatsApp confirmation and a new kitchen order, or an error if validation fails |

### Restaurant operations

#### Kitchen dashboard

![Kitchen dashboard — order #42 from New to Preparing to Done, plus separate human handoff](https://github.com/dot-create/Fire-Slice/raw/e01dd4a5fe3a55886b4b80f824f6793f066747c6/assets/kitchen-dashboard-workflow.svg)

The kitchen dashboard is the shared operational view for chat and web orders. Staff authenticate using HTTP Basic auth; the interface polls for updates every five seconds.

| Order state | Staff action | Customer experience |
| --- | --- | --- |
| `new` | Review newly confirmed order and delivery details | Confirmation received when the order is placed |
| `preparing` | Start preparing | Automatic preparation notification |
| `done` | Mark order done | Automatic fulfillment update (e.g. on its way for delivery) |

A separate handoff pane handles `HELP` requests and two-way staff replies while automated conversation is paused. `MENU` lets the customer resume ordering. For delivery orders with shared coordinates, staff can open a map link.

## Complete order flow

Customers choose either conversational ordering inside WhatsApp or a mobile web form opened from a single-use link. Both paths converge on the same order management workflow.

```mermaid
flowchart TD
    A[Customer messages restaurant] --> B[Interactive menu and optional ordering link]
    B --> C{Ordering channel}
    C -->|WhatsApp| W{Chat ordering}
    W -->|Guided| D[Choose item, size and quantity using prompts]
    W -->|Free-text| T[Parse supported order details and prompt for missing fields]
    C -->|Web| E[Mobile cart via single-use link]
    D --> F[Review cart and fulfillment details]
    T --> F
    F --> H{Confirm chat order}
    H -->|Edit| F
    H -->|Confirm| G[Validate order: menu, delivery rules and totals]
    E --> V[Review cart and submit web order]
    V --> X[Validate single-use token]
    X --> G
    G --> I[Save order and send confirmation]
    I --> J[Kitchen dashboard: new]
    J --> K[Preparing]
    K --> L[Done]
    K --> M[WhatsApp status notification]
    L --> N[WhatsApp fulfillment notification]
```

### Conversation examples

The following are illustrative, sanitized examples based on the documented workflow, not live customer transcripts. Menu names, prices, delivery locations and order IDs are examples only.

<details>
<summary><strong>Path A1 — guided WhatsApp ordering</strong></summary>

```text
Customer: Hi
Bot: Welcome to Slice & Fire!
     [Menu image + Pizzas / Sides & Drinks]
     Order here in WhatsApp or open the mobile ordering form.

Customer: Pepperoni pizza
Bot: Select a pizza size.
     [Small] [Medium] [Large]

Customer: 2 large
Bot: Added 2 × Large Pepperoni ($20 each).
     Running total: $40
     [Add more] [Review]

Customer: [Review]
Bot: Your cart: 2 × Large Pepperoni — $40.
     What's your name?

Customer: Alex
Bot: [Pickup] [Delivery]

Customer: [Delivery]
Bot: What's your delivery address?

Customer: Example Street, Demo City
Bot: Share a location pin for distance-based delivery pricing.
     [Share location] [Skip]

Customer: [Shares example location pin]
Bot: Order summary
     2 × Large Pepperoni: $40
     Delivery: Free (within configured delivery zone)
     Total: $40
     [Edit] [Confirm]

Customer: [Confirm]
Bot: Order #42 confirmed. We'll keep you updated!
```

</details>

<details>
<summary><strong>Path A2 — free-text WhatsApp ordering</strong></summary>

```text
Customer: Hi
Bot: Welcome to Slice & Fire!
     [Menu image + grouped menu]

Customer: 2 large pepperoni pizzas for delivery to
          Example Street, Demo City. I'm Alex.

Bot: [Parses supported item, quantity, size and fulfillment details.
      Prompts for any required information it could not extract.]
     Cart: 2 × Large Pepperoni ($20 each)
     [Add more] [Review]

Customer: [Review]
Bot: [Checks any remaining delivery details]
     Share a location pin for distance-based delivery pricing.
     [Share location] [Skip]

Customer: [Shares example location pin]
Bot: Order summary
     2 × Large Pepperoni: $40
     Delivery: Free (within configured delivery zone)
     Total: $40
     [Edit] [Confirm]

Customer: [Confirm]
Bot: Order #45 confirmed. We'll keep you updated!
```

The exact prompts depend on which details the deterministic parser recognizes and the active conversation state. This example illustrates the intended shortcut rather than a recorded production transcript.

</details>

<details>
<summary><strong>Path B — mobile web ordering</strong></summary>

```text
Customer: Hi
Bot: [Menu + secure, single-use mobile ordering link]

Customer: [Opens link, selects items, reviews cart,
           enters delivery information and places order]

Bot: Order #43 confirmed.
     1 × Large Pepperoni — $20
     We'll notify you as your order progresses.
```

The link and confirmation account for approximately two outbound bot messages in this ordering path, excluding later status notifications and optional support interactions. The conversational path typically requires more exchanges; the actual total varies with the selections and prompts.

</details>

<details>
<summary><strong>Returning customer — quick reorder</strong></summary>

```text
Customer: LAST
Bot: Would you like to repeat your previous order?
     1 × Large Pepperoni — $20
     [Order again] [Start fresh]

Customer: [Order again]
Bot: Order #44 confirmed.
```

The shortcut can reuse saved customer and delivery information, including a previously shared location pin where applicable. Care must be taken to validate current pricing and delivery eligibility.

</details>

<details>
<summary><strong>Kitchen workflow and human support</strong></summary>

```text
Staff: [Moves order #42 to Preparing]
Bot: Your order #42 is being prepared.

Staff: [Marks order #42 as Done / Out for delivery]
Bot: Your order #42 is on its way.

Customer: HELP
Bot: I'll connect you with a team member.
Staff: [Replies directly from the handoff panel]
Customer: MENU
Bot: [Resumes automated ordering]
```

</details>

### Edge cases and recovery

| Scenario | Intended behavior |
| --- | --- |
| Outside opening hours | Reply with configured opening hours without advancing the order. |
| Unsupported delivery area or excessive distance | Offer pickup as an alternative. |
| Customer requests human assistance | Pause automated responses during the staff handoff and allow the customer to resume ordering. |
| Repeated or batched incoming webhooks | Serialize session updates per customer and deduplicate repeated deliveries. |
| Expired or consumed web-order link | Explain the link is no longer valid and direct the customer to request a fresh link. |

## Architecture

```mermaid
flowchart TD
    A[Customer on WhatsApp] --> B[WhatsApp Cloud API]
    B --> C[Express webhook signature verification]
    C --> D[Deduplication and per-customer serialization]
    D --> E[Deterministic conversation engine]
    E --> F[(SQLite WAL)]
    A --> G[Mobile web cart via tokenized link]
    G --> H[Token checks and server-side order validation]
    H --> F
    H --> K[Resilient WhatsApp client]
    F <--> I[Authenticated kitchen dashboard]
    I --> J[Order status and human handoff]
    J --> K
    E --> K
    K --> B
```

A single Node.js process uses SQLite in write-ahead logging (WAL) mode to persist sessions, orders, web-order tokens and handoff conversations. The framework-free frontend and prepared SQL statements minimize dependency and infrastructure overhead. No Redis, separate message broker, ORM or frontend build step is required by the current design.

| Component | Responsibility |
| --- | --- |
| Express webhook | Verify HMAC-SHA256 signatures and route incoming events |
| Conversation engine | Maintain per-customer session state, parse intent and generate responses |
| Web order form | Collect cart and fulfillment details; enforce token expiry, rate limits and menu validation |
| SQLite | Persist sessions, orders, order tokens and staff handoff messages |
| Kitchen interface | Poll orders, transition statuses and manage human support |
| WhatsApp client | Send confirmations and notifications with timeouts, fallback handling and per-recipient backoff |


## Engineering decisions

| Decision | Why it matters |
| --- | --- |
| Deterministic parser and 10-state conversation engine | Delivers predictable guided and free-text ordering without LLM inference costs or model availability dependencies. |
| Resilient WhatsApp API integration | Explicit request timeouts, fallback handling, per-recipient exponential backoff and credential-safe error logging address transient integration failures. |
| Per-customer asynchronous mutex | Serializes messages from each customer while allowing others to proceed concurrently, reducing session race conditions. Deduplication handles repeat deliveries separately. |
| Atomic single-use web-order tokens | Conditional database updates prevent multiple successful claims of one token; order creation and token consumption must remain transactionally consistent. |
| Haversine distance calculation | Computes configurable straight-line delivery tiers from shared coordinates without a paid mapping API. Straight-line distance is not driving distance. |
| Graceful shutdown | Handles server termination and closes the database cleanly, with a bounded shutdown fallback. |

## Security and data integrity

- HMAC-SHA256 verification authenticates incoming WhatsApp webhook requests.
- Expiring, single-use ordering tokens and rate limits reduce web-order abuse.
- Server-side validation checks items against the authoritative menu rather than trusting client-supplied prices.
- Authenticated staff dashboard and credential-safe integration logging protect operational access and secrets.
- Conditional token claims and per-customer concurrency control address key race conditions. Deduplication remains a separate safeguard.

Production deployment requires HTTPS, operational access controls, monitored backups and appropriate customer-data retention controls.

## Testing and reliability

The documented test suite reports **361 passing assertions across 50+ scenarios**. A single-process integration harness starts the Express application, simulates external API responses, exercises signed webhook requests, and verifies database state and outbound messages.

Coverage includes:

- Webhook signature verification, guided and free-text ordering, interactive buttons and image menus.
- Returning-customer information, reorder shortcuts, delivery-area rules, distance pricing and location pins.
- Staff handoffs, dashboard authentication and order-status transitions.
- Web ordering endpoints, token handling and batched webhook concurrency.
- API reliability handling and isolated test-data cleanup.

The harness is designed to run without live external service calls. These figures are reported in the supplied project documentation; they have not been independently rerun for this showcase. Production-number end-to-end tests, failure recovery, capacity testing and deployment checks remain important before a customer-facing rollout.

## Product value

The three ordering paths feed one operational workflow: fewer manual order-entry steps, direct repeat-customer communication and centralized fulfillment. The mobile cart offers a shorter conversational path, while the deterministic parser and distance calculation avoid paid LLM or mapping APIs. These are design benefits, not measured production outcomes.

## Technology stack

- **Backend:** Node.js, Express, Axios
- **Data:** SQLite (better-sqlite3), WAL, prepared statements
- **Frontend:** Mobile-first HTML, CSS and Vanilla JavaScript
- **Integration:** WhatsApp Cloud API, signed webhooks, REST interfaces
- **Documentation:** Pandoc and headless Chrome for the operator PDF manual

## Lessons learned

- Select the simplest architecture that satisfies product requirements: deterministic intent parsing avoids unnecessary inference dependencies.
- Design integrations for failure, not only successful API responses.
- Combine targeted unit tests with in-process integration tests to exercise real state transitions and database behavior.
- A lean frontend can support fast development and straightforward deployment without requiring a framework or build pipeline.

## Roadmap

**Near-term production readiness:** complete live-number acceptance tests, secure deployment, backup and restore drills, monitoring and capacity benchmarks.

**Future enhancements:**

- Operational analytics: order volume, average order value, repeat-customer rate and popular items.
- Kitchen ticket printing using ESC/POS-compatible hardware.
- Multi-tenant support: tenant-scoped data, isolated authorization, shop configuration, webhook routing and migrations.
- Localization and expanded Roman Urdu ordering support.

## Scope and confidentiality

This portfolio entry combines the product demonstration and author-provided technical description. It does not claim independently verified production traffic, revenue, performance or realized savings. Proprietary source code, credentials and customer information remain private. The product demonstration is available above, alongside sanitized text-based workflow examples.

[Back to Ahmad Raza's portfolio](https://github.com/dot-create)
