# RailSense | Stage 4 prototype: QA and product handoff
**Otu Samuel Jacob · Independent product management portfolio · v0.4.0 · 28 December 2026**

## Objective
Demonstrate the product decisions in the Stage 3 requirements, not implement a real payment service. The delivered prototype is a private offline sandbox with fictional PSP-A and PSP-B, synthetic GBP intents and fixed virtual evidence times. The Stage 1 public UK payments research grounds the problem and strategy; it does not supply transaction-level inputs to this prototype.

## Product and technical scope
The application implements the P0 journey from service-scoped provider health and incident correlation to exception triage, case evidence, state-aware decision annotations, audit and evaluator instrumentation. The route comparison is a locked P1 design preview. It cannot execute, retry or reroute a transaction.

The shipped interface follows the Stage 3 wireframe journeys with a bespoke operations visual design. Users can replay S01–S18 independently and revisit prior session runs. An added S00 composite rehearsal (8 candidate review cases, 7 distinct correlated intents, 3 UNKNOWN cases at seed) offers an interview walkthrough and is explicitly excluded from benchmark metrics. Fictional provider facts, not real outcomes or survey responses, drive the projections.

**Architecture:** Offline/hostable browser → UI → browser-local controller → deterministic state/policy engine → session storage (or in-memory fallback). The separate developer runtime uses the same UI and controller over HTTP → loopback Node 24 server → SQLite transaction store. The latter implements the 11 Stage 3 mock operations, including a locked route-comparison endpoint; it is not a hosted backend. The simulated Operator, Observer and Facilitator roles are demonstration controls, not real authentication. The oracle is bundled for synthetic evaluation, not a secure answer store.

## Quality evidence
| Test category | Result | Scope |
|---|---:|---|
| Original synthetic scenario suite | 18/18 pass | State, reason, dispositions, expected action, correlation, P0 gate and trace evidence |
| Total automated functional suite | 33/33 pass | Includes scenario suite and supporting API/store/control tests |
| Local HTTP response schema checks | 24/24 pass | Sample responses covering all 11 operations, including replay, blocked access and S00 |
| Actual browser smoke checks | Selected workflows pass | Initial overview, uncertain case reconciliation, audit, isolated runs, completed-case closure, lab lock and observer metrics |
| Stage 5 matched workflow evaluation | Not performed | No measured customer or commercial benefit |

Automated checks cover deterministic projection; strict bundled-fixture validation; event deduplication and conflict handling; freshness and scope; role boundaries; exact filtering/pagination; revision checking, atomic writes and idempotent replay; terminal closure; per-run isolation; metric denominator safeguards; and real loopback HTTP responses. Cross-intent source/event ID collisions reject the entire fixture before any partial state is stored. The original Stage 3 acceptance-design matrix remains unchanged. The automated suite and smoke tests are not a claim that every individual design acceptance test or screen has been exhaustively validated.

### Local performance sample
One auxiliary dataset of 1,000 synthetic intents and 10,000 events was projected in 274.70 ms. Node v24.24.0 and in-memory SQLite; 5 warmup requests followed by 30 sequential timed loopback HTTP GETs per endpoint, including response JSON parsing. Nearest-rank p95 results:

| Endpoint | p95 | Maximum | Draft threshold |
|---|---:|---:|---:|
| Case queue, first 25 of 1,000 | 36.54 ms | 36.77 ms | 500 ms |
| Overview | 29.65 ms | 30.72 ms | 500 ms |

Both samples met the proposed local threshold in this run. These results do not establish hosted, network, concurrent or production latency; do not extrapolate to payment-processing throughput.

## Interview walkthrough
1. Download and open the self-contained HTML file in Chrome or Edge (no installation or Internet required). Open the overview as Operator in S00. Explain why degraded provider health is not evidence of payment failure, and why correlation counts unique intents rather than attempts.
2. Select New run, switch to Facilitator, select S02 (timeout / uncertain outcome), then Create run & enter Operator. Inspect the case evidence, policy and available review actions. Record RECONCILE and select Finance.
3. Explain that recording the disposition updates review status and creates an auditable trace without altering UNKNOWN payment state; retry and fallback are not available.
4. Open Decision audit and inspect the selected trace, or export the JSON synthetic evidence. Revisit S05 to contrast definitive completion and close a review without changing COMPLETED payment state.
5. Show the locked route lab and explain this deliberately constrained MVP release. In Evaluation, switch to Observer and review the isolated run's first-action definition. These are demonstration metrics, not a comparison with a baseline or real operator performance.

## Product decisions, limitations and handoff
- Private hosted deployment was attempted but blocked by a Git certificate-chain error before source synchronisation. The Site remains unpublished; the fully self-contained offline HTML is the primary deliverable. No public URL is claimed.
- Stage 4 prioritises correctness, evidence, traceability and restrained scope over optimising routing. P1 release remains locked even though the automated checks passed. Approval requires additional build-specific evidence and Stage 5 evaluation.
- Browser session data is local to the session; the prototype is not a multi-tenant service. SQLite persistence is available only in the separate developer mock. No authentication, production security certification, compliance assurance or actual payment access is claimed.
- Desktop smoke checks were performed, including the final self-contained HTML served through local preview (fresh run, decision and audit). Direct file:// behaviour on the user’s Windows machine was not tested; the HTML has an in-memory storage fallback. No exhaustive mobile/accessibility or representative user testing. Styling is responsive by design.
- No primary customer discovery or interviews underpin this prototype. Personas and pain points remain secondary-research-informed hypotheses. No real payments, actual failures, reimbursement estimates, merchant savings or operator productivity improvement are measured.
- Local implementation, test code, updated Stage 4 OpenAPI and raw synthetic samples are included in the downloadable technical source archive. `npm test` reproduces the functional checks; `npm start` opens the optional local API mode (Node 24+, loopback only).
- Stage 5: design equivalent manual and RailSense tasks, predefine the benchmark oracle and timing protocol, counterbalance order, capture first-correct action including wrong/unresolved cases, compare paired task time and trace completeness, report sample limits, review safety regressions and decide whether P1 should remain locked. Do not present a hypothetical target as a realised improvement.
