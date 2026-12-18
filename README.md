# Scanrix — Ingredient Safety Engine (Backend)

Built by [Mohamed Jasam Abdul Salam](https://jasam-portfolio.vercel.app)

> **This is a showcase repository.** It holds the architecture, diagrams, design decisions and a few selected
> source files. The full source code is private. **Full source is available on request for interviews and
> code reviews.** See [About this repository](#about-this-repository).

**Scan a barcode or the ingredient list on a food or cosmetic product, and get an instant safety breakdown
with evidence.**

Most people can't read an ingredient list and know whether a product is safe for them. Scanrix is a mobile app
(Flutter) backed by this **FastAPI** service. It matches every ingredient against a knowledge base built from
public regulatory and scientific datasets. A deterministic rule engine then scores the product across several
dimensions. AI is only a fallback for ingredients the database doesn't know yet, and its answers are stored as
*unverified* until reviewed.

**Status:** the backend is in active development; the Flutter client is in progress.

---

## Highlights

- **Async Python REST API** (FastAPI): **31 endpoints** covering auth (JWT + Google Sign-In), barcode and OCR
  scanning, product details, scan history, favorites, routines and AI features.
- **Database-first safety engine:** bracket-aware ingredient parser → alias matching with RapidFuzz typo handling
  → facts lookup → versioned rule engine with a coverage score.
- **Knowledge base seeded from 7 public sources:** EU CosIng, ECHA CLP, the EU cosmetics inventory, FSSAI,
  WHO IARC, California Prop 65 and Open Food Facts taxonomies, each with version, licence and attribution.
- **MongoDB** (async Motor driver) with indexes; **Redis** for per-user rate limiting and 30-day caching of AI
  results.
- **AI fallback chain:** Redis cache → Groq → Gemini → static heuristic that always answers; AI output is
  sandboxed as `verified: false` and sent to an admin review queue.
- **211 automated tests** across 31 test files, using an in-memory fake MongoDB.
- **Docker** and **docker-compose** for a full local stack: API, MongoDB, Redis and a private SearXNG
  image-search service.

## Tech stack

- **Backend:** Python 3.11, FastAPI, Pydantic, Motor (async MongoDB), RapidFuzz, python-jose (JWT), passlib/bcrypt,
  google-auth.
- **Data:** MongoDB 7, Redis 7 (Upstash REST in production), Cloudinary for product images.
- **AI:** Groq (Llama 3.1), Google Gemini 2.5 Flash.
- **External APIs:** Open Food Facts, Open Beauty Facts.
- **Infra:** Docker, docker-compose, SearXNG.
- **Client:** Flutter (BLoC, Clean Architecture, Dio, get_it).

---

## System architecture

```mermaid
flowchart LR
  APP[Flutter app] -->|HTTPS + JWT| API[FastAPI<br/>async]
  API --> DB[(MongoDB<br/>products · ingredients<br/>aliases · facts · history)]
  API --> R[(Redis<br/>rate limits · AI cache)]
  API -->|barcode lookup| OFF[Open Food Facts<br/>Open Beauty Facts]
  API -->|unknown ingredients only| AI[Groq → Gemini]
  API -.->|product photos| CDN[Cloudinary]
  API -.->|alternative photos| SX[SearXNG]
  SEED[Seeding scripts] -->|7 regulatory datasets| DB
```

## Layered safety engine

Each layer is kept separate and versioned, so a result can always be traced back to its source.

```mermaid
flowchart TB
    subgraph L1["Layer 1 - Raw source snapshots"]
        S1["EU CosIng"]
        S2["IARC"]
        S3["Prop 65"]
        S4["Food additives - EFSA / FSSAI"]
        S5["Allergen lists"]
    end

    subgraph L2["Layer 2 - Normalization"]
        N1["Clean names, CAS numbers, E-numbers"]
        N2["Entity resolution - merge duplicates"]
    end

    subgraph L3["Layer 3 - Facts store - MongoDB"]
        F1["ingredients"]
        F2["aliases"]
        F3["facts"]
    end

    subgraph L4["Layer 4 - Rule engine"]
        R1["Versioned rules and weights"]
        R2["Context: position, product type, user profile"]
    end

    subgraph L5["Layer 5 - Result"]
        O1["Multi-dimension result plus coverage"]
    end

    S1 --> N1
    S2 --> N1
    S3 --> N1
    S4 --> N1
    S5 --> N1
    N1 --> N2
    N2 --> F1
    N2 --> F2
    N2 --> F3
    F1 --> R1
    F2 --> R1
    F3 --> R1
    R2 --> R1
    R1 --> O1
```

## Scan flow (runtime)

```mermaid
sequenceDiagram
    participant App as Flutter app
    participant API as FastAPI
    participant DB as MongoDB
    participant OFF as Open Food Facts API
    participant AI as Groq / Gemini

    App->>API: Send barcode or OCR text
    API->>DB: Product cached?
    alt Not cached
        API->>OFF: Fetch product by barcode (food + beauty in parallel)
        OFF-->>API: Ingredient text
        API->>DB: Cache product
    end
    API->>API: Parse and normalize ingredients
    API->>DB: Lookup aliases, then facts
    DB-->>API: Matches and facts
    opt Unknown ingredients remain
        API->>AI: Ask about unknown ones only
        AI-->>API: Draft info
        API->>DB: Save as verified false and add to review queue
    end
    API->>API: Rule engine builds result and coverage
    API-->>App: Dimensions, evidence tiers, coverage, disclaimer
```

Slow work never blocks the response. Recording unknown ingredients, AI analysis and copying product photos to
Cloudinary run as background tasks. See [`api/scan.py`](code-samples/api/scan.py).

## Ingredient matching

```mermaid
flowchart TD
    A["Raw ingredient text"] --> B["Clean: lowercase, strip brackets, split nested"]
    B --> C{"Exact match in aliases?"}
    C -- "Yes" --> D["Matched - high confidence"]
    C -- "No" --> E["Fuzzy match - rapidfuzz"]
    E --> F{"Score high enough?"}
    F -- "≥ 90" --> G["Matched - flag as fuzzy"]
    F -- "80 - 89" --> H["Suggest best guess, not accepted"]
    F -- "< 80" --> I["Unknown ingredient"]
    I --> J["AI fallback - verified false"]
    J --> K["Review queue"]
    D --> L["Continue to facts lookup"]
    G --> L
    H --> L
```

Aliases are held in an in-memory cache for sub-millisecond lookups. Fuzzy matching compares whole strings and
only applies to names of 6+ characters, so a short word inside a long chemical name is never a false match.
See [`engine/ingredient_matcher.py`](code-samples/engine/ingredient_matcher.py).

## Evidence tiers and result dimensions

```mermaid
flowchart TB
    subgraph T["Evidence tiers - highest trust first"]
        T1["Tier 1 - Regulatory bans and limits"]
        T2["Tier 2 - IARC-type classifications, Prop 65"]
        T3["Tier 3 - Expert reviews: CIR, SCCS"]
        T4["Tier 4 - AI generated, unverified"]
        T1 --> T2 --> T3 --> T4
    end

    subgraph R["Result returned to the app"]
        D1["Regulatory status"]
        D2["Cancer classification"]
        D3["Allergens"]
        D4["Irritation"]
        D5["Coverage - recognised / total"]
        D6["Evidence tier shown per finding"]
        D7["Disclaimer"]
    end

    T --> R
```

The rule engine is a **pure, deterministic function** driven by a versioned JSON ruleset
([`engine/rule_engine.py`](code-samples/engine/rule_engine.py),
[`engine/ruleset_v1.json`](code-samples/engine/ruleset_v1.json)): the same input always gives the same result,
and every result records the ruleset version that produced it.

## Data model

```mermaid
erDiagram
    SOURCE ||--o{ FACT : provides
    INGREDIENT ||--o{ ALIAS : has
    INGREDIENT ||--o{ FACT : has
    PRODUCT ||--o{ SCAN_RESULT : produces
    RULESET ||--o{ SCAN_RESULT : scores
    INGREDIENT ||--o{ AI_REVIEW_QUEUE : proposed_for

    SOURCE {
        string id PK
        string name
        string version
        string license
        date retrieved_at
    }
    INGREDIENT {
        string id PK
        string canonical_name
        string cas_number
        string category
    }
    ALIAS {
        string normalized_alias PK
        string ingredient_id FK
        string alias_type
    }
    FACT {
        string id PK
        string ingredient_id FK
        string source_id FK
        string dimension
        string severity
        string evidence_tier
        boolean verified
    }
    PRODUCT {
        string barcode PK
        string name
        string category
        string ingredients_raw
    }
    RULESET {
        string version PK
        string weights
        string thresholds
    }
    SCAN_RESULT {
        string id PK
        string barcode FK
        string ruleset_version FK
        float coverage
    }
    AI_REVIEW_QUEUE {
        string id PK
        string ingredient_name
        string proposed_facts
        string status
    }
```

## Design decisions

| Decision | Why |
| --- | --- |
| Database first, AI only as fallback | Answers come from cited regulatory sources, not model guesses. They're reproducible, fast and cheap. |
| AI output stored as `verified: false` + review queue | An AI answer can never silently become a "fact"; a human approves it first. |
| Multi-dimension result + coverage, not one verdict | Users see *why* (regulatory, cancer class, allergens, irritation) and how much of the list was recognised. |
| Versioned JSON ruleset | Weights and thresholds change without code changes, and old results stay explainable. |
| Fuzzy matches 80–89 are "suggested", not accepted | OCR typos are common, but a wrong match is worse than an honest "unknown". |
| Instant response, slow work in background tasks | The app answers in milliseconds; AI analysis and image copying finish afterwards. |
| Redis rate limits fail open | If Redis is down, scanning still works instead of locking every user out. |
| Every seeded source keeps version, licence and attribution | Open-data licences are respected and each fact is traceable. |

## Testing

- **211 automated tests** across 31 test files: parser, matcher, rule engine, seeding scripts, auth, rate
  limiting, history, favorites, routines and AI features.
- An **in-memory fake MongoDB** keeps tests fast and independent of a real database.
- **Regression tests** pin bugs found in end-to-end runs against real data. Example:
  [`tests/test_matcher_regressions.py`](code-samples/tests/test_matcher_regressions.py).

## About this repository

This repository is a **showcase**, not the full project. [`code-samples/`](code-samples/) holds a few selected
files, copied unchanged from the private source, to show how the key parts are built. On their own they don't make
a runnable service.

**Full source is available on request** for interviews and code reviews:
[LinkedIn](https://linkedin.com/in/jasam-abdulsalam-522676263) · [Portfolio](https://jasam-portfolio.vercel.app).

## License

Copyright © 2026 Mohamed Jasam Abdul Salam. **All rights reserved.** You may view this repository on GitHub.
You may not copy, modify, distribute or use any part of it without written permission. See [LICENSE](LICENSE).
