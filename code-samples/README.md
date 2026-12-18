# Code samples

Selected files from the private Scanrix backend, copied unchanged. They show how the key parts are built.
On their own they don't make a runnable service: config, models, CRUD, most services and the seeded data
are not included.

| File | What it shows |
| --- | --- |
| [`engine/rule_engine.py`](engine/rule_engine.py) | Deterministic, pure-function rule engine: severity per dimension, evidence tiers, coverage score, driven by a versioned ruleset. |
| [`engine/ruleset_v1.json`](engine/ruleset_v1.json) | The versioned weights and thresholds the rule engine reads. |
| [`engine/ingredient_matcher.py`](engine/ingredient_matcher.py) | Exact + RapidFuzz fuzzy matching over an in-memory alias cache, with accept / suggest / unknown confidence tiers. |
| [`api/scan.py`](api/scan.py) | The scan endpoint: database first, concurrent Open Food Facts / Open Beauty Facts lookups with `asyncio.gather`, background tasks for slow work. |
| [`api/deps.py`](api/deps.py) | FastAPI dependencies: JWT bearer auth and a per-user Redis rate limit that fails open. |
| [`data-pipeline/seed_prop65.py`](data-pipeline/seed_prop65.py) | One of 7 seeding scripts: parses a public dataset, normalises names and synonyms, and upserts ingredients, aliases and facts with source licence and version. |
| [`tests/test_rule_engine.py`](tests/test_rule_engine.py) | Rule engine tests: determinism, coverage and severity ranking. |
| [`tests/test_matcher_regressions.py`](tests/test_matcher_regressions.py) | Regression tests for matching bugs found in an end-to-end run against real alias data. |
| [`infra/Dockerfile`](infra/Dockerfile) | API container image. |
| [`infra/docker-compose.yml`](infra/docker-compose.yml) | Local stack: API, MongoDB 7, Redis 7 with a REST bridge, and SearXNG. |

Copyright © 2026 Mohamed Jasam Abdul Salam. All rights reserved. See [LICENSE](../LICENSE).
