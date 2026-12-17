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

![Slice & Fire product workflow: guided chat, free-text chat, or mobile web cart converge on order validation, kitchen dashboard and WhatsApp updates](https://github.com/dot-create/Fire-Slice/raw/423cc71b13dfb491051668c73ba91f1b4966081f/assets/product-workflow.svg)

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

Each illustration below follows its corresponding [conversation example](#conversation-examples) message by message. Bracketed annotations describe UI actions or internal processing, rather than additional live messages.

![Path A1 — complete guided WhatsApp ordering conversation](https://github.com/dot-create/Fire-Slice/raw/a5ed557ae4f0af118c33911936c9d45c36c895f7/assets/chat-ordering-workflow.svg)

![Path A2 — complete free-text WhatsApp ordering conversation](https://github.com/dot-create/Fire-Slice/raw/a5ed557ae4f0af118c33911936c9d45c36c895f7/assets/chat-ordering-free-text.svg)

Customers can order in the same WhatsApp conversation through two complementary paths. They share the same session, menu, cart and confirmation workflow; no separate customer app is required.

| Guided ordering | Free-text ordering |
| --- | --- |
| **Best for:** first-time customers or anyone who prefers step-by-step choices. | **Best for:** customers who already know what they want. |
| Choose a menu item, select a size and specify quantity using prompts and available interactive buttons. | Type an order in natural language, for example `2 large pepperoni pizzas`. |
| Review the cart, provide name and pickup/delivery details, then confirm. | The deterministic parser extracts supported order details and the bot prompts for any remaining required information before review and confirmation. |

Both paths use authoritative menu prices, fulfillment rules and the same order confirmation process. Optional delivery location pins, returning-customer shortcuts, order updates and staff handoff remain available where applicable. Free-text ordering is rule-based rather than LLM-powered; it is not unrestricted natural-language understanding.

### Mobile web cart

![Illustrated web ordering: open WhatsApp link, select items and sizes, review delivery or pickup, submit for server-side validation and receive confirmation](https://github.com/dot-create/Fire-Slice/raw/423cc71b13dfb491051668c73ba91f1b4966081f/assets/mobile-web-cart-workflow.svg)

The mobile form is an alternative to ordering through chat. A per-customer, single-use link expires after 24 hours; the customer selects items and sizes, reviews the live cart and provides fulfillment details. The server revalidates menu prices and delivery eligibility, applies token checks and confirms successful orders via WhatsApp. The dashboard receives orders through the same workflow.

### Restaurant operations

#### Kitchen dashboard

![Illustrated kitchen dashboard workflow: new order, preparing, done, WhatsApp notifications and two-way human handoff](https://github.com/dot-create/Fire-Slice/raw/423cc71b13dfb491051668c73ba91f1b4966081f/assets/kitchen-dashboard-workflow.svg)

- Authenticated browser-based kitchen dashboard with periodic refresh and a clear order-state workflow: **new → preparing → done**.
- One-click status transitions with corresponding WhatsApp notifications.
- Separate two-way customer support handoff, allowing staff to respond without automated conversation interference.
- Map links for delivery orders with shared coordinates.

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
    E --> F
    F --> G[Validate items, delivery eligibility and totals]
    G --> H{Confirm order}
    H -->|Edit| F
    H -->|Confirm| I[Save order and send confirmation]
    I --> J[Kitchen dashboard: new]
    J --> K[Preparing]
    K --> L[Done or out for delivery]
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
    A --> G[Tokenized mobile web ordering]
    G --> H[Server-side order validation]
    H --> F
    F --> I[Kitchen dashboard]
    I --> J[Order status and human handoff]
    J --> K[Resilient WhatsApp client]
    E --> K
    K --> B
```

A single Node.js process uses SQLite in write-ahead logging (WAL) mode to persist sessions, orders, web-order tokens and handoff conversations. The framework-free frontend and prepared SQL statements minimize dependency and infrastructure overhead. No Redis, separate message broker, ORM or frontend build step is required by the current design.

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

## Business value

- Provides a direct ordering channel without marketplace commissions on directly placed orders.
- Reduces manual transcription and coordination through guided ordering and a centralized kitchen workflow.
- Retains direct customer communication and repeat-ordering opportunities.
- Offers a low-friction mobile web alternative designed to reduce conversational message exchanges.
- Minimizes infrastructure and external API dependencies without paid mapping or LLM inference requirements.

These are product design benefits; realized improvements depend on live deployment and customer usage.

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

- Operational analytics: order volume, average order value, repeat-customer rate and popular items.
- Kitchen ticket printing using ESC/POS-compatible hardware.
- Multi-tenant support: tenant-scoped data, isolated authorization, shop configuration, webhook routing and migrations.
- Localization and expanded Roman Urdu ordering support.
- Production readiness: complete live-number acceptance tests, secure deployment, backup and restore drills, monitoring and capacity benchmarks.

## Scope and confidentiality

This portfolio entry combines the product demonstration and author-provided technical description. It does not claim independently verified production traffic, revenue, performance or realized savings. Proprietary source code, credentials and customer information remain private. The product demonstration is available above, alongside sanitized text-based workflow examples.

[Back to Ahmad Raza's portfolio](https://github.com/dot-create)
