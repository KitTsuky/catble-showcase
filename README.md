# catble

**Scan a fiscal receipt and see exactly where your money goes.** catble is a mobile app that turns receipts from Moldova into spending data for every product: what you bought, where, at what price and in which category.

Every fiscal receipt in Moldova has a QR code that links to its official copy. catble reads that copy, so store names, products and prices are exact and nothing has to be typed.

<p align="center">
  <img src="media/catble-demo.gif" width="720" alt="catble demo: monthly overview, categories, receipts, price history, shopping list and savings goal" />
</p>

<p align="center"><a href="media/catble-demo.mp4">Watch the demo in higher quality (MP4, 24 seconds)</a></p>

> The source code is private. This repository presents the product: features, architecture and engineering decisions. A demo is available on request.

## Features

- **Receipt scanning.** Point the camera at the QR code and the products appear, already sorted into categories.
- **Receipts without a QR code.** A photo is read by the phone's own text recognition, then checked by the user. The photo never leaves the phone.
- **Spending overview.** Totals by day, month and category, compared with earlier periods.
- **Price history.** How the price of a product changes over time and which store sells it for less.
- **Budgets and goals.** Monthly and daily budgets, recurring expenses and savings goals.
- **Shopping lists** with suggestions, expected prices and reminders.
- **Light and dark themes**, support for larger text sizes and accessible contrast.

## Screenshots

| Home | Receipt | Price history | Shopping list | Savings goal |
|:---:|:---:|:---:|:---:|:---:|
| <img src="media/home.png" width="160" /> | <img src="media/receipt.png" width="160" /> | <img src="media/product.png" width="160" /> | <img src="media/shopping-list.png" width="160" /> | <img src="media/goal.png" width="160" /> |

The demo and the screenshots show the real app with sample data. The interface is in Romanian.

<details>
<summary>Dark theme (interface design)</summary>
<br />
<img src="media/screens-dark.png" alt="Home, saved receipt and expenses screens in the dark theme" />
</details>

## Tech stack

| Area | Technologies |
|---|---|
| Mobile app | React Native, Expo, TypeScript, Expo Router, TanStack Query, React Hook Form, Zod |
| Backend | Go (`net/http`), sqlc, pgx, goose |
| Background jobs | River, backed by PostgreSQL |
| API contract | OpenAPI 3, with generated Go and TypeScript types |
| Database | PostgreSQL with `pg_trgm` |
| Authentication | Email and password, Google, Apple |
| CI | GitHub Actions: linting, tests, migrations, contract and vulnerability checks |
| Deployment | Docker, Railway |

## Architecture

```mermaid
flowchart LR
  QR[Receipt QR code] --> App
  subgraph Phone
    App[Expo app] --> View[Hidden WebView]
    App --> OCR[On-device text recognition]
  end
  View -->|opens| Tax[Official receipt page]
  App -->|REST, OpenAPI| API[Go API]
  API --> DB[(PostgreSQL)]
  API -->|queues a job| DB
  DB --> Worker[Go worker]
  Worker -->|parse, match, categorise| DB
```

### From QR code to categorised products

```mermaid
sequenceDiagram
  participant U as User
  participant M as Mobile app
  participant T as Official receipt page
  participant A as API
  participant W as Worker
  U->>M: Scan the QR code
  M->>T: Open the receipt on the device
  T-->>M: Receipt page
  M->>A: Receipt link and page
  A-->>M: Saved, processing
  A->>W: Queue the parsing job
  W->>W: Verify totals, match products, assign categories
  M->>A: Ask for the result
  A-->>M: Products, prices and categories
```

## Engineering decisions

**Read receipts on the phone, not on the server.** The official service has no public API. The app opens the receipt on the user's device as a direct result of the scan, and the backend never contacts that service. The parser then checks the store registration, number, date and total against the QR code.

**One contract for both sides.** The OpenAPI document is the source of truth. Go server types and the TypeScript client are generated from it, and CI rejects breaking changes, because installed apps cannot all be updated at once.

**The same product has many names.** Every cash register prints its own abbreviation. Names are normalised, transliterated and compared together with the package size. Products are linked only when the match is certain; uncertain pairs are recorded for tuning.

**Money is never a floating-point number.** Amounts are stored as integers in the smallest currency unit, and quantities in thousandths.

**A failed page does not lose the receipt.** If the products cannot be loaded, the receipt is saved from the values in the QR code and completed later.

**Privacy by design.** Shared price data shows the store and the date, never who scanned the receipt or at what time.

## Quality

- Unit and integration tests on the backend, including tests against a real PostgreSQL database.
- Component and logic tests in the mobile app.
- Automated linting, race detection, vulnerability scanning and checks for outdated generated code.
- Architecture Decision Records for every significant choice.

## My role

I worked across the whole product: mobile app, Go backend, database design, API contract, CI and deployment.

## Status

In active development, before public release.

## License

© 2026 Nikita Scotigor. All rights reserved.
This repository is for portfolio purposes only. The source code is private.
