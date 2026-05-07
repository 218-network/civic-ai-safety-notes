# Claim Review Flow

## Purpose

This graph defines how public claims are checked before publication.

## Mermaid Diagram

```mermaid
flowchart LR
    draft["Draft claim"]:::workflow
    evidence["Evidence check"]:::workflow
    boundary["Boundary review"]:::workflow
    status["Status label check"]:::workflow
    publicClaim["Public-safe claim"]:::public

    draft --> evidence --> boundary --> status --> publicClaim

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Claims move through evidence, boundary, and status checks.
- Unsupported claims are removed or marked planned.

## Boundary Notes

- Foundation work cannot be used as company marketing.
- Templates do not create released artifacts.

## Follow-Up Actions

- Maintain a claim evidence register.
- Block claims without public evidence.
