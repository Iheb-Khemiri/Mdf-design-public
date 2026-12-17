# MDF DESIGN
### Multilingual furniture commerce for Tunisia

A visitor shopping for a standard item needs a price, a delivery estimate and a way to place an order. A visitor planning a custom installation needs a conversation about requirements. MDF DESIGN supports both journeys in a single storefront.

| Journey | Customer experience | Engineering focus |
| --- | --- | --- |
| Ready-made furniture | Browse, estimate delivery, order as a guest and pay on delivery | Server-side totals, inventory consistency and safe retries |
| Custom projects | Explore completed work and request a quote | Separate inquiry workflow without a checkout charge |
| Multilingual browsing | Switch between French, Arabic and English | Locale routes, right-to-left layout and translation fallback |
| Staff operations | Manage content, inventory, orders and inquiries | Permissions enforced by the API and an audit trail |

## Two design decisions

**What happens when two shoppers want the last item?** The API locks product records and checks availability within the order transaction. Once the first purchase commits, the second request must use the updated stock. A retry of the first request can be recognized by its idempotency key.

**How do you represent a fraction of a dinar?** The system uses integer millimes. This keeps calculations exact and lets the interface choose the decimal separator and writing direction for each language.

## Explore the implementation

- [Architecture and checkout sequence](architecture.md) follows a request from the React interface to a committed order.
- [TypeScript examples](examples.md) shows how the project handles missing translations and fractional amounts.

Built with TypeScript, React, Express, Sequelize and MySQL. Tests use Vitest, Testing Library and Supertest. This standalone case study uses illustrative inputs and contains no runtime configuration or live records.

## Live website

https://mdfdesign.shop
