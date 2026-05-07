# Safety System Map

## Purpose

This graph maps safety notes to future release review.

## Mermaid Diagram

```mermaid
flowchart LR
    safety["civic-ai-safety-notes<br/>published / scaffolded"]:::public
    model["Future model review"]:::workflow
    dataset["Future dataset review"]:::workflow
    space["Future Space review"]:::workflow
    claim["Public claim review"]:::workflow
    released["Released artifact<br/>only after review"]:::release

    safety --> model
    safety --> dataset
    safety --> space
    safety --> claim
    model --> released
    dataset --> released
    space --> released
    claim --> released

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Safety scaffolds inform release review but do not certify artifacts.
- Public claims require evidence and limits.

## Boundary Notes

- Forbidden data and sealed details are excluded.
- No emergency, school, model, dataset, or demo reliability claim exists by default.

## Follow-Up Actions

- Add artifact-specific safety notes before release.
- Review limitation language after rendered HF pages exist.
