# Process flows

## Before

```mermaid
flowchart TD
    A[Recall is published] --> B[Coordinator notices it]
    B --> C[Checks the catalog by hand]
    C --> D[Emails each channel]
    D --> E[Stores]
    D --> F[Warehouse]
    D --> G[Online shop]
    E --> H{Did everyone reply?}
    F --> H
    G --> H
    H -->|Some| I[Chase by email]
    I --> H
    H -->|Assumed yes| J[Spreadsheet marked done, no proof]
```

| Weak point | Effect |
|---|---|
| Relies on someone noticing the recall | Late start |
| Catalog checked by hand | Missed products |
| No single owner per location | Nobody chases |
| "Done" is an email reply | No evidence for a regulator |

## After

```mermaid
flowchart TD
    A[Daily import at 06:00] --> B{Already saved and unchanged?}
    B -->|Yes| C[Skip]
    B -->|No| D[Create or update the recall case]
    D --> E{Every model code matches our catalog?}
    E -->|Yes| F[Ready]
    E -->|No or unsure| G[Coordinator reviews]
    G -->|We sell it| F
    G -->|We do not| H[Closed, no impact]
    F --> I[One task per product per affected location]
    I --> J[Location removes stock and records the result]
    I --> K{Past the deadline?}
    K -->|Yes| L[Alert location and coordinator once]
    L --> J
    J --> M{Any open task or linked report?}
    M -->|Yes| N[Closure refused]
    N --> J
    M -->|No| O[Coordinator closes the recall]
```

The two people steps are deliberate: a coordinator decides uncertain matches, and a coordinator closes the recall. The system never decides alone that a recall does not apply.

## Who does what

R = does the work, A = accountable, C = consulted, I = informed.

| Step | System | Coordinator | Location manager | Store staff | Compliance |
|---|---|---|---|---|---|
| Import recalls | R | A | | | |
| Decide uncertain matches | | R, A | | | |
| Create tasks and deadlines | R | A | I | | |
| Remove stock and record the result | | I | R, A | | |
| Report a recalled item found in store | | A | I | R | |
| Close the recall | | R, A | | | I |

## Recall case states

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready: every code matched
    New --> NeedsReview: anything uncertain
    NeedsReview --> Ready: coordinator confirms
    NeedsReview --> ClosedNoImpact: we do not sell it
    Ready --> InProgress: tasks created
    InProgress --> ClosedComplete: no open work
    ClosedNoImpact --> NeedsReview: republished with a product we sell
    ClosedComplete --> NeedsReview: republished with a new product or code
```
