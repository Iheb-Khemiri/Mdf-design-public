# Architecture

[Case study](README.md) ? [Code examples](examples.md)

## System overview

```mermaid
flowchart LR
    Guest[Visitor] --> Store[React storefront]
    Staff[Staff member] --> Admin[React administration]
    Store --> API[Express API]
    Admin --> API
    Contracts[Shared TypeScript contracts] -.-> Store
    Contracts -.-> Admin
    Contracts -.-> API
    API --> Rules[Validation and domain services]
    Rules --> Data[Sequelize repositories]
    Data --> DB[(MySQL)]
    Rules --> Images[Image processing]
    Images --> Media[(Media storage)]
```

The browser manages navigation, cart state and cached responses. The API checks permissions and publication status. Shared types describe the data exchanged between the two layers. Runtime validation still happens at the server boundary.

## Guest checkout

```mermaid
sequenceDiagram
    participant UI as Storefront
    participant API as Order service
    participant DB as Database
    UI->>API: Submit cart, delivery selection and idempotency key
    API->>DB: Begin transaction and check previous submission
    alt Matching completed request
        API-->>UI: Return existing result
    else New request
        API->>DB: Lock products and read current availability
        API->>DB: Read delivery rate
        API->>API: Validate stock and calculate total in millimes
        alt Valid order
            API->>DB: Save order, line snapshots and stock changes
            API->>DB: Commit
            API-->>UI: Return receipt
        else Unavailable item or invalid delivery
            API->>DB: Roll back
            API-->>UI: Request a correction
        end
    end
```

The diagram simplifies retries. The repository rechecks for a prior order after acquiring locks so a concurrent submission can be detected. Line snapshots preserve what was ordered even if catalog details change later.
