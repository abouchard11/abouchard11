# Alex Bouchard

### Forward-Deployed AI Lead · Founder @ MidnightDev

[**MidnightDev**](https://midnightdev.dev) · [**Interactive case file**](https://midnightdev.dev/alex-bouchard) · [**Services**](https://midnightdev.dev/services)

> **Generate boldly. Validate cheaply. Kill ruthlessly. Scale what survives.**

I build AI products—and the systems that get them discovered, measured, used, and monetized.

As founder and solo builder at **[MidnightDev](https://midnightdev.dev)**, I am the sole human accountable for every function and every production decision: product thesis, business model, brand, UX, AI behavior, full-stack engineering, testing, security, deployment, web and iOS release, growth, analytics, and ongoing operations.

My specialty is the difficult seam where probabilistic models meet reliable software: persistent characters, multimodal generation, deterministic controls, invariant testing, safety boundaries, cost protection, analytics, and feedback loops. Models may propose and challenge; explicit authority boundaries and machine-checkable constraints decide what ships.

## Shipped products

- **[Yapword](https://yapword.com)** · [App Store](https://apps.apple.com/us/app/yapword-ai-word-game/id6774829903)  
  AI-native daily word game where Yapoleon reacts to each guess, gives contextual hints, and comments on how the player actually played. Shipped across web and iOS with subscriptions, product analytics, and production regression monitoring.

- **[That’s My Best](https://thatsmybest.com)** · [App Store](https://apps.apple.com/us/app/thats-my-best-ai-friend-quiz/id6788340469)  
  Multimodal social product that converts photo-grid screenshots into playable friend quizzes with generated questions, invariant-bounded answer keys, sharing, and group reveals. Taken from concept to App Store approval in roughly two weeks.

- **[ReadableByAI](https://readablebyai.com)**  
  AI-crawler visibility system that probes 12 crawler identities for reachability, speed, raw-HTML readability, and robots.txt permission; also includes customer-owned monitoring, log analysis, a 661-company benchmark, and a paid verification path. Taken from concept to production in 72 hours.

- **[Yapoleon’s Court](https://court.yapoleon.com)** · [Engineering case study](https://github.com/abouchard11/yapoleons-court)  
  Competitive character game where players try to earn Yapoleon’s favor. The model supplies bounded taste and personality; deterministic, server-owned code derives every score.

## Product, growth, and analytics systems

- **PostHog across five project spaces** — production event design, activation funnels, weekly retention, sharing and referral loops, paywall measurement, session replay, rage-click diagnosis, fallback health, and release telemetry.
- **Owned organic-search portfolio** — first-party Search Console snapshots include [BuyLandFL](https://buylandfl.com) at 51,804 impressions / 198 clicks over 92 days, [Methylene Blue Ultra](https://methylblueultra.com) at 7,746 / 100 over 28 days, and [Jones Act Calculator](https://www.jonesactcalculator.com) at 2,700 / 23 over 28 days—all organic, with no paid acquisition.
- **Operated AI distribution** — [@YapoleonGreater on X](https://x.com/YapoleonGreater), where the model drafts in character while owner-defined rules retain publishing authority and escalation control.
- **[HTX Foundation Fix](https://htxfoundationfix.com)** — concept-to-live specialized business scaffold built in two days: acquisition site, diagnostic and risk-report concept, local SEO/GEO, intake, admin operations, financing/SMS architecture, and neighborhood targeting. A venture prototype—not claimed contractor operating history.

## Featured engineering evidence

- **[That’s My Best: Model-Proposed Answer Keys Under Machine-Checkable Invariants](https://github.com/abouchard11/thats-my-best-engineering-case-study)** — executable, sanitized reference model for answer-free player payloads, reveal only after a valid pick, immutable sealed state, and deterministic group reveal.
- **[Yapoleon’s Court](https://github.com/abouchard11/yapoleons-court)** — bounded character generation with prompt-injection isolation, safety filters, fallbacks, spend controls, and server-owned scoring.
- **[AI Boardroom Forecast Audit](https://github.com/abouchard11/ai-boardroom-forecast-audit)** — reproducible case study showing how six synthetic decision lenses cut a roughly $65.9M forecast, followed by a source-of-truth audit that found a second $3.397M definition gap.
- **[gemini-reliability-proxy](https://github.com/abouchard11/gemini-reliability-proxy)** — model fallback, 429/5xx-aware routing, attempt and chain budgets, output-budget protection, and spend limits.
- **[llm-safety-gate](https://github.com/abouchard11/llm-safety-gate)** — fail-closed, classifier-agnostic content-safety state machine with quorum voting, refusal/noise separation, and per-item degradation.
- **[graphiti-neo4j-ops](https://github.com/abouchard11/graphiti-neo4j-ops)** — production-minded Graphiti/Neo4j operations with health-driven recovery, safe Community Edition backups, and local-only networking.

## Governed agent stack

The same rule at every layer: the model drafts and verifies; it never owns an irreversible edge.

- **[agentic-graph-orchestration](https://github.com/abouchard11/agentic-graph-orchestration)** — linter and runtime for agent work graphs in which every node names who may close it: human, script, model, or policy. A graph that lets the model close `pay`, `publish`, `merge`, `ban`, or `remember` fails lint; the runtime halts at every human gate; a fail-closed SHA-256 sentinel refuses to gate from a drifted copy of the linter. 41 tests.
- **[midnight-reasoning](https://github.com/abouchard11/midnight-reasoning)** — cross-run reflection and critic library over Graphiti. One 0.6 confidence floor, two independent decisions: an unsure critic cannot force a retry, and an unsure verdict cannot become durable memory. Promotion without a store throws instead of logging success. 23 tests.
- **[Caduceus](https://github.com/abouchard11/caduceus)** — multi-seat decision engine: five council seats cast across four model families on purpose, because same-family agents agree too easily, with a believability ledger that weights each seat by its track record. Councils advise; the operator decides. 394 tests.
- **[Graphiti Lens](https://github.com/abouchard11/graphiti-lens)** — read-only explorer for Graphiti's bitemporal knowledge graph: an as-of scrubber, superseded and retracted facts drawn by dash pattern rather than colour alone, a plain-text `/api/explain` surface for screen readers and agents, and every query inside a Neo4j READ transaction. 25 tests.

## Upstream contributions

- **[getzep/graphiti #1637](https://github.com/getzep/graphiti/pull/1637#pullrequestreview-4754097201)** (30.9k stars) — production validation on Neo4j 5.26 + Gemini; found the fallback path silently restored the OpenAI dependency the PR removed. The fix ships in [`factories.py`](https://github.com/getzep/graphiti/blob/main/mcp_server/src/services/factories.py#L436-L452).
- **[getzep/graphiti #1949](https://github.com/getzep/graphiti/pull/1949)** — authored configurable reranking for the MCP server: explicit provider selection (OpenAI, Azure OpenAI, Gemini, local BGE), an optional model override, and per-search switches that make the selected cross-encoder actually run (the default RRF searches never called it). 90 focused tests; credits JohnPark4One for identifying the RRF bypass. Open, awaiting maintainer design approval.
- **[getzep/graphiti #2000](https://github.com/getzep/graphiti/issues/2000)** — reported that `anthropic` 1.0 broke every `AnthropicClient` call (a `TypeError` raised before any request), with a reproduction across four SDK versions. The maintainers' fix ([`bdd832b`](https://github.com/getzep/graphiti/commit/bdd832be670f5732de1c843fb4266e86fd024ef9), "Fixes #2000") shipped in `mcp-v1.1.4`.
- **[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills/commit/2a0d1a9110e9d968d30622763defe6f0354e2be1)** (2.8k stars) — co-authored the merged commit adding 2026 AI-citation guidance to `geo-content-optimizer`, upstreamed from [AI Citation Patterns](https://github.com/abouchard11/ai-citation-patterns).
- **[jashkenas/backbone #4307](https://github.com/jashkenas/backbone/pull/4307)** (28.1k stars) — authored the Events-internals documentation and architecture diagram for the annotated source; PR merged into `master` on September 28, 2026.
- **[ActivityWatch/aw-client #116](https://github.com/ActivityWatch/aw-client/pull/116)** — privacy-safe `summary` CLI with local-only aggregation and host isolation by default; approved in review, awaiting merge.
- **[typescript-eslint/typescript-eslint #12889](https://github.com/typescript-eslint/typescript-eslint/pull/12889)** (16.4k stars) — `await-thenable` `allowMixedPromiseArrays` option for arrays that mix thenables and non-thenables, filed against an existing issue marked as accepting PRs; in review.
- **Diagnostic issues filed upstream** — [firebase/firebase-tools #10266](https://github.com/firebase/firebase-tools/issues/10266) on SNI routing serving mismatched Hosting certificates, evidenced by differing certificate serial numbers, and [anthropics/claude-code #64361](https://github.com/anthropics/claude-code/issues/64361) on SessionStart hooks crashing when the dispatcher routes them through the prompt-hook path expecting a `ToolUseContext`. Both filed with reproductions; neither resolved upstream.

## Research and operating systems

- **[AI Citation Patterns](https://github.com/abouchard11/ai-citation-patterns)** — dated, source-qualified field guide and reproducible benchmark for how AI search systems choose and cite sources.
- **[Midnight SEO Skills](https://github.com/abouchard11/midnight-seo-skills)** — versioned operating system that turns the citation research into auditable content, structured-data, and technical-SEO workflows.
- **[polydrift](https://github.com/abouchard11/polydrift)** — measurement before money: a read-only, keyless Polymarket + Kalshi harness built to answer one question before any capital moves — does a forecast that diverges from the market predict convergence, net of fees? 122 tests.
- **[Texas large-load tracker](https://github.com/abouchard11/tx-large-load-tracker)** — daily digest of ERCOT data-center interconnection (Batch Zero, PUCT 58481 and 58317, the governor's office, news): what changed, which deadlines are coming, and whether every source was actually read. Runs every morning; offline tests against saved source pages.
- **Independent patent filings** — inventor on two confidential U.S. provisional patent applications filed in 2026 relating to controlled AI-system execution and human-gated authorization.

## Selected commercial systems

- **[Jones Act Calculator](https://www.jonesactcalculator.com)** — interactive, search-oriented maritime compensation resource with public methodology and explicit legal disclaimers.
- **[HTX Work Injury](https://htxworkinjury.com)** — guided workplace-injury information system combining qualification logic, calculators, public safety data, and explicit legal disclaimers.

## Commercial judgment

Before software, I specialized in repositioning Class C shopping centers and contributed to **85+ shopping-center transactions totaling roughly $400M** across acquisition, disposition, leasing, and portfolio strategy. That background still shapes how I diagnose underperforming assets, underwrite products, inspect assumptions, and make decisions under uncertainty.

## Stack

`TypeScript` · `React` · `Next.js` · `Capacitor` · `Python` · `Supabase` · `PostgreSQL` · `Neo4j` · `Docker` · `Stripe` · `Tailwind CSS` · `Vercel` · `PostHog`

## Work with me

MidnightDev takes a limited number of product diagnostics, proof-of-value builds, embedded engagements, and strategic partnerships. I am also open to unusually strong forward-deployed AI leadership, AI-native founder-operator, and special-projects roles.

[**midnightdev.dev**](https://midnightdev.dev) · **alex@midnightdev.dev** · Houston, Texas · U.S.–Canadian dual citizen · Willing to relocate
