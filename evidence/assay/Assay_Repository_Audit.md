# Assay — repository and product audit
**Owner:** Otu Samuel Jacob | **Review date:** 28 December 2026 | **Scope:** Public repository snapshot, independent local unit and smoke checks, committed evaluation artefacts, desk research. This is not a penetration test, a code certification or a live pilot.

## Evidence boundary
- Repository: https://github.com/otujacob/Assay ; main commit 34b60fe6e2ed3026e280d5948113cdba623f8382, 5 October 2026. Downloaded public ZIP SHA-256 e5991c87d88e15a2a599c5b9b02c7514131478e422570939be196ce1a3cd32b2.
- CI: https://github.com/otujacob/Assay/actions/runs/37357492583 — run 16 succeeded for that commit (backend, web, secret scans); individual logs were sign-in restricted. Workflow specifies Python 3.12, Postgres 16, Ruff, pytest, pip-audit, gitleaks, npm audit, typecheck, test, build. It is not a browser E2E run.
- Independently ran npm ci --ignore-scripts, npm test (175 passed, 17 files), npm run typecheck and npm run build; Node 24.24.0/npm 11.21.0. 24 targeted smoke groups (trust, policy, ingestion, in-memory tenant scoping, dual approval, kill switch, hash chain and syntax of 149 Python files) passed in Python 3.12.16. Initial harness used the wrong positional order for policy approval; corrected the harness, not the repo. Full Python dependencies unavailable from the sandbox package index, so full pytest/Postgres, model fitting, SSO, browser E2E, accessibility and live app runtime were **not independently rerun**. Source README reports demo E2E; not independently verified.
- Reconciled 60 stored per-seed JSON reports. Original experiment claims remain synthetic, not raw-data reproduction or independent validation. No primary interviews, customer, deployment, real PII, revenue or live decisions claimed.
- Original repo unchanged. PRD v2.2 is referenced but not in reviewed source; this package supplies a proposed portfolio addendum, not a replacement for the original.

## Capability audit
| Capability | Evidence | Recruiter interpretation |
|---|---|---|
| Ingest, validate, deduplicate | backend/src/assay/ingestion, API app.py, smoke | Technical fluency; schema and idempotency |
| Risk and trust separation | backend/src/assay/trust, validation reports | Risk predicts fraud; provisional trust indicates evidence quality and risk of error, not probability of correctness |
| Human review | API review endpoints, web UI, tests | Decision support and reasoned dispositions; no automatic payment action |
| Explainability | explanation API, docs/governance/case-summary.md | TreeSHAP for boosted members, rule-written summary, on-demand diagnostic what-ifs; noncausal |
| Governance | policy, learning, migrations, docs/governance/model-lifecycle.md | Candidate shadowing, validation, second approval, canary, manual promotion; rollback/kill switch |
| Security design | db migrations, docs/security/* | PostgreSQL RLS, audit lineage, local envelope keys, stand-in SSO; controls in code, not production certification |
| Evidence culture | docs/validation/README.md + per-seed results | Failures retained; scope constrained; synthetic data |

## Priority gaps and exit criteria
Priority P0 = blockers before real data/decision-changing rollout or integrity of evidence. P1 = next milestone for stronger interview/demo or pilot readiness. P2 = later.
| ID | Priority | Finding and evidence | Resolution / test |
|---|---|---|---|
| A01 | P0 | README describes CI as unverified; public run 16 is green; validation README closing line calls V1 unbuilt although implementations exist. | Correct status, link commit/run, differentiate calibrated implementation from gate clearance; review against source. |
| A02 | P0 | No case-study narrative or accessible source PRD v2.2 in the snapshot. | Add one-page role/context and linked decision records; owner confirms actual contributions; publish sanitized PRD after review. |
| A03 | P0 | trust/index.py 85,93,154 has stale-reference guard; trust/assessor.py 129 supplies matured count but not reference age (default 0). Model-new gate defaults to 0 (OPD-5). | Carry measured reference timestamp from governed repository; absent/stale => INSUFFICIENT_EVIDENCE; configure validated min mature outcomes and exercise integration test. |
| A04 | P0 | Missing drift appears as zero exposure; monitoring quiet-window requires sufficient volume/time; asynchronous explanations cap High. Worker liveness is deployment-dependent. | Explicit unavailable/late states + alerting; test worker failure, stale drift and sparse cohorts, record supervisor SLA. |
| A05 | P0 | docs/security/gate-1-readiness.md explicitly not passed; demo proxy signs on user's behalf, stand-in IdP, local keys. | Genuine tenant SSO/MFA, least privilege, managed keys/rotation, RLS integration, pen test, secrets/dependency scans, backup/restore, incident and DR exercises, lawful processing agreement and DPIA before real data. |
| A06 | P0 | Synthetic Trust Index evidence weak vs B3; calibrated gates only 2/12 in both versions. No independent external outcomes. | Freeze policy/model/thresholds, validate on independent time-split verified outcomes with CI and subgroup/abstention metrics; no calibrated mode or decision automation. |
| A07 | P0 | Policy thresholds may differ from model evaluation threshold; routing replay measures volumes, not efficacy. | Evaluate exact bound model/policy version with mature labels; test kill switch precedence, audit provenance, nonharm at equal alert capacity. |
| A08 | P1 | No external analyst study or workload baseline. | Counterbalanced comparison with 6–8 qualified analysts; blinded gold dispositions, time-to-correct, override comprehension, errors per case; report small sample limits. |
| A09 | P1 | H4 clean-label gate fails, H6 non-ring nonharm gate fails. | Keep feedback filtering/candidate enablement gated, graph context-only; re-evaluate with independent, representative data. No employee performance ranking. |
| A10 | P1 | Repo claims browser checks; current CI does not execute browser E2E. | Add Playwright or existing script against local synthetic demo, keyboard/focus/contrast checks, pipeline artefacts. |
| A11 | P1 | Unverified fast path and operational SLA; no independently measured lifecycle throughput/end-to-end load. | Record p95/p99, cold/warm, worker/skew/memory/error, workflow latency separately; define capacity/impact tolerances. |
| A12 | P1 | No real buyer discovery or procurement economics. | Five analyst and five buyer/risk interviews, 2 design-partner candidates, written WTP hypotheses; no fabricated evidence. |
| A13 | P2 | Signed bundles still use pickle; package provenance and license not established for wider reuse. | Audit trust boundary, safer artifact format where practical, restricted signing/loading, dependency SBOM; owner selects license after IP review. |
| A14 | P2 | No stable publicly hosted authenticated demo; original local demo is not auth. | Provide read-only synthetic video or controlled demo; do not deploy signing proxy publicly. |

## Overall assessment
A technically credible pre-pilot case study with demonstrated frontend and targeted core checks, substantive synthetic experiments and explicit decisions to withhold risky capabilities. Not a launched regulated product. The most important improvement is to connect evidence to customer pain, buyer decisions, measurable outcomes and stage gates, not to add another dashboard. Technical audit is source-based; findings A03 and A04 should be confirmed by full-path tests. No actual fixes pushed in this review.
