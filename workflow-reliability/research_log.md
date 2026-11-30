# Research log — durable workflow architecture

**Question:** which workflow runtime and architecture should Karax/Fin9 adopt to make client-money workflows faster to build, more stable, model-agnostic and maintainable?

**Evidence cut-off:** 30 November 2026, 05:30 IST.
**Deliverable:** `report.html` (self-contained), `sources.json`, `candidates.json`, this log.
**Author stance:** independent; no vendor reviewed or commissioned the report.

---

## 1. Phase 0 — audit of supplied files

Read both files completely:

1. `WORKFLOW_RUNTIME_AUDIT.html` (29 Nov 2026, 2,174 lines, 146 KB). Extracted text to a scratch file and read all 1,773 non-empty lines.
2. `Fin9_Workflow_Quality_Control_Decision_Report.pdf` (30 Nov 2026, 6 pages). Extracted full text.

### Extracted constraints

| Constraint | Evidence |
|---|---|
| Python backend (FastAPI/Django) | Audit §13; Fin9 p.4 |
| MySQL system of record; at most one new Postgres | Audit §17 |
| Client-money outputs; deterministic numbers | Audit §12, ADR-005; Fin9 §01 |
| Immutable version pinned per run | Audit §09, §11 |
| Application-owned ledger, replay without runtime | Audit §11, trust conditions 02/05 |
| Human approval as durable step, multi-day | Audit §03 cond. 04; Fin9 p.2/p.5 |
| Model/tool pinning, no runtime router/search | Audit §05 causes 01–03 |
| Permissive, self-hostable OSS | Fin9 p.3; engagement constraint |
| Small team, low ops | Fin9 p.3 |

### Diagnosis

Five root causes, four from the audit plus one created by its proposed fix:

1. Decisions deferred to run time (model router, tool search, planner).
2. No immutable identity for a run (no AutomationVersion/spec hash).
3. No application-owned ledger; run state dies with the runtime.
4. No blocking exactness gate; schema-valid prose can carry invented numbers.
5. **New:** the proposed DBOS layer has no named recovery owner and no version-pinning policy. On defaults, DBOS recovers only its own executor's PENDING work, and a code-hash app version refuses to resume runs started on the old version. This is the same failure class one layer down.

### Prior-report claims marked stale or incomplete

- OTel GenAI "no tagged releases" → false as of 21 Nov 2026; v0.1.0 exists, still 0.x.
- DBOS risk framed only as "young vendor" → incomplete; distributed recovery is Conductor-only, and deploy versioning strands runs by default.
- Hatchet "natural second option" → conditional; approval-gated runs stalled at scale, issue #4969 closed without a visible fix.
- LangGraph 2.0 claims on blogs → false; PyPI latest is 1.2.24 (20 Nov 2026).

---

## 2. Phase 1 — method and coverage

### Tools

- GitHub REST API via authenticated `gh` (5,000 requests/hour): 51 repositories for stars, licence, push date, release, contributors, 52-week commit participation.
- PyPI JSON API: 19 Python packages for exact version and upload date.
- NVD and GitHub advisories: 6 CVE records.
- Primary documentation: 26 pages.
- Independent benchmark: Cenna (28 Oct 2026), read in full.
- Adopter postmortems: Nango, Daylight, Magnitude.
- Vendor material: DBOS case studies, pricing, funding announcements.
- Regional sources: four Chinese analyses.
- **Aether MCP browser:** after an initial pass with HTTP extraction, the user challenged the method; the six load-bearing pages were re-read live through the real browser (Cenna, DBOS recovery, Hatchet #4969, Temporal pricing, Hatchet v2, Pydantic AI overview). Numbers and issue states matched. The Aether tab was used for final visual QA of the report as well.

### Counts

- 51 repositories, 75 sources (including 8 research papers), 19 package versions, 8 issue threads, 6 CVEs, 6 funding/ownership events.
- 10 scored finalists, 16 eliminated candidates.

---

## 3. Phase 2 — candidate universe and cuts

Longlist covered eight categories:

- Embedded libraries: DBOS, Absurd, pgtask, custom Postgres journal.
- Server engines: Temporal, Hatchet, Restate, Conductor OSS, Cadence.
- Orchestrators: Prefect, Airflow, Dagster, Flyte, Kestra, Argo, Windmill.
- Agent layers: Pydantic AI, LangGraph, OpenAI Agents SDK, Google ADK, Microsoft Agent Framework, CrewAI, Agno, LlamaIndex, Haystack, DSPy, Mastra, BAML.
- Visual/low-code: n8n, Dify, Langflow, Flowise, Activepieces, Node-RED.
- Serverless durable: Vercel WDK, Cloudflare Workflows, AWS Lambda durable functions, Azure Durable Functions.
- Model edges: LiteLLM, any-llm, Bifrost, Portkey, OpenRouter.
- Observability/eval: OTel GenAI, Langfuse, Phoenix, promptfoo, Inspect, OpenLLMetry.

### Elimination rules applied

1. License gate first: SSPL (Inngest), BSL (Restate, Golem), Sustainable Use (n8n), modified Apache multi-tenant restriction (Dify), Elastic License (Phoenix), proprietary (Camunda, Cloudflare, AWS, Trigger.dev cloud features).
2. Language gate: TypeScript-first (Vercel WDK, Mastra, Trigger.dev, Cloudflare) out of the Python money path.
3. Abstraction gate: data/batch orchestrators (Airflow, Dagster, Flyte, Kestra, Argo) out; DAG scheduling is not an agent approval loop.
4. Durability gate: checkpointers and result caches (LangGraph, Prefect) are persistence, not a side-effect journal; kept as agent/orchestrator alternatives, not substrates.
5. Maturity gate: Absurd, pgtask, Microsoft Agent Framework, pgtask — watch, not adopt.

### Finalists

DBOS, Temporal, Hatchet, Restate, Prefect, Inngest, Pydantic AI + DBOS, LangGraph, n8n, thin Postgres journal.

---

## 4. Rounds and saturation

### R1 — broad engine and framework sweep

Queries: durable execution, workflow engine Python, Temporal alternatives, Postgres workflow engine, agent framework production, visual workflow builder, serverless durable functions.

Yield: 26 candidates; four architecture families; no single winner.

### R2 — agent layer, model edge, telemetry

Queries: Pydantic AI durable execution, LangGraph checkpointer, LiteLLM alternatives, OTel GenAI status, MCP/A2A.

Yield: the decisive pattern — Pydantic AI's nine-engine adapter. Also the OTel v0.1.0 release and MCP 2026-07-28 stateless revision.

### R3 — negatives, postmortems, issue trackers

Queries: "why we left Temporal", "Temporal cost", "Hatchet production", "DBOS production", "Inngest self-hosted issues", "Prefect pause approval bug", "LangGraph durability issue".

Yield: the independent Cenna benchmark; DBOS replica/deploy gaps; Hatchet stuck approvals; Inngest memory/routing leaks; Prefect pause skip; LangGraph write-loss issues. This round changed the recommendation from "DBOS is obvious" to "DBOS with three hard conditions, Temporal as the certified exit".

### R4 — licences, funding, CVEs, archived repos

Queries: LICENSE files for 13 repos, funding rounds, CVEs, Flowise status, Conductor fork.

Yield: Inngest is SSPL; Restate/Golem BSL; Dify multi-tenant restriction; n8n SUL; Flowise archived; Netflix Conductor archived; Hatchet CVE; Pydantic AI CVE. No new candidate.

### R5 — regional sources, standards, pricing, finalist re-verification

Queries: Chinese durable execution comparisons, Temporal pricing, MCP/A2A releases, OTel release.

Yield: regional analyses reached the same trilemma; no new candidate or pattern. Confirmation only.

### R6 — Aether live re-read

Pages: Cenna, DBOS recovery, Hatchet #4969, Temporal pricing, Hatchet v2 announcement, Pydantic AI overview.

Yield: numbers and issue states matched; no new candidate, pattern or risk. Confirmation only.

**Saturation met:** R4–R6 produced no new candidate and no new architectural pattern; R5–R6 produced no new material risk. Remaining uncertainty is disclosed in report §13.

---

## 5. Key facts verified live

| Fact | Value | Source |
|---|---|---|
| DBOS Python version | 3.7.0, 24 Nov 2026 | PyPI / S60 |
| DBOS licence | MIT library; Conductor proprietary | S60, S65 |
| DBOS recovery | per-executor; recover_workflows; Conductor automates | S03 |
| DBOS deploy default | code-hash app version; old runs do not resume | S04, S07 |
| Temporal server / SDK | 1.32.2 / 1.37.0 | GitHub / PyPI |
| Temporal Cloud price | $50 per million actions; $0.042/GBhr active storage | S12 |
| Temporal funding | $550M at $12.55B; ~$250M ARR; 4,300 customers | S43 |
| Hatchet engine / Python SDK | 0.120.24 / 1.46.0 (2.0 alpha) | GitHub / PyPI |
| Hatchet #4969 | closed 15 Oct 2026, no visible fix | S08 |
| Hatchet benchmark | 41% of 500 runs stuck after accepted approval | S07 |
| Pydantic AI | 2.77.0; nine durability engines | S16 |
| Pydantic AI CVE | fixed in 2.66.0 | S18 |
| LangGraph | 1.2.24; no 2.0 | S32 |
| OTel GenAI | v0.1.0, 21 Nov 2026, breaking | S48 |
| MCP | 2026-07-28, stateless core, Tasks extension | S49 |
| Inngest licence | SSPL 1.0 | S22 |
| Restate licence | BSL 1.1 | S19 |
| Flowise | archived Aug 2026 | S41 |

---

## 6. PoC — DBOS 3.7 crash recovery

### Setup

- Windows 11, Python 3.12.10, `uv` venv.
- `dbos==3.7.0`, SQLite system database (`sqlite:///poc.sqlite`).
- 133-line workflow: `load_holdings → compute_drift → draft_brief → verify → DBOS.recv("approval") → send_email`.
- Hard kill: `os._exit(17)` inside `draft_brief`, after a side-effect marker and before the step checkpoint.

### Observed sequence

1. First process: workflow start; `load_holdings`; `compute_drift`; `draft_brief`; `os._exit(17)`.
2. Second process: `DBOS.launch()` logs "Recovering 1 workflows"; workflow body starts again; `load_holdings` and `compute_drift` are **not** re-executed; `draft_brief` re-runs (in-flight); `verify` runs; waits on approval.
3. `DBOS.send(WF_ID, "approved", "approval")` from a third process; the recovered run receives it and continues.
4. `send_email` writes one outbox row; a second call with the same `run:step` key is suppressed.
5. DBOS journal lists `DBOS.recv`, `DBOS.sleep`, and `send_email` as completed functions.

### Measured

| Metric | Value |
|---|---|
| Workflows recovered | 1 |
| Completed steps re-executed | 0 |
| In-flight step re-executed | 1 |
| Outbox rows after duplicate | 1 |
| Code size | 133 lines |
| SQLite size | 236 KB |
| External service | none |

### Defect found

The verifier checked that placeholder keys existed in the figures map, but the renderer substituted only one of three. The delivered body still contained `{{fig:equity_target}}` and `{{fig:equity_drift}}`, and the run passed. Lesson: verify the rendered artifact for leftover tokens, literal numbers and recomputed totals — not the draft object.

### Not run

- Replica loss (needs two processes + watchdog).
- Deploy with waiting runs (needs pinned version rehearsal).
- Temporal / Hatchet / Restate / Prefect recovery (need servers/binaries).
- Live model calls (no key spent).
- Pydantic AI agent-level crash test (adapter installed and API verified, test not completed).

---

## 7. Scoring

- Ten criteria, weights from the requirements matrix: 22, 16, 10, 10, 10, 7, 4, 7, 8, 6.
- 1–5 per criterion, one-line evidence in the report.
- Totals are weighted averages ×20.
- Sensitivity profiles: base, stability-first, small-team, speed-first, license-hard.
- Results: DBOS 85.6 vs Temporal 85.2 base; Temporal wins stability-first and license-hard; DBOS wins small-team and speed-first. The tie is the finding.

Exact numbers are in `candidates.json`.

---

## 7b. Research papers added for the future-facing view

Eight 2025–2026 papers were read at abstract and framing level, then screened for relevance to the proof layer:

| ID | Paper | Why it matters here |
|---|---|---|
| S68 | Maraschi & Collina, upgrade risk in durable workflows (arXiv 2607.13617) | Deploy risk is measurable; supports a per-run upgrade-risk feature. |
| S69 | El Hattami et al., SKILL.nb gated execution (arXiv 2606.08049) | Evidence decides code vs language; supports the transform/agent split and drift gates. |
| S70 | Xavier et al., Agentproof static verification (arXiv 2603.20356) | Human-gate violations are statically detectable; supports publish-time proof. |
| S71 | Wang et al., provenance survey (arXiv 2606.04990) | Tamper-evident provenance is an open gap; Karax's ledger can fill it. |
| S72 | Wang et al., Lean4Agent (arXiv 2606.06523, NeurIPS 2026) | Verified workflows outperform unverified ones by 11.94%. |
| S73 | Das, LangGraph checkpoint compatibility (Zenodo, Nov 2026) | Checkpoint compatibility is unsolved; supports immutable versions plus replay tests. |
| S74 | Mohammadi et al., agent evaluation survey (KDD 2025) | Enterprise reliability guarantees are under-served; supports certification as a product. |
| S75 | Kim, human-in-the-loop as a first-class event (TechRxiv, Jan 2026) | Approval should be a durable step, not a chat confirmation. |

Caveat: S68–S72 are arXiv preprints; S72 is accepted at NeurIPS 2026; S73–S75 are non-peer-reviewed. They are used for direction and framing, not as proof of product performance.

## 8. Limitations

1. No conference transcripts or peer-reviewed papers. Not load-bearing; noted as a gap.
2. Only DBOS was executed. Findings for Temporal, Hatchet, Restate and Prefect are documentary.
3. No live model calls; provider portability is API-level, not quality-measured.
4. The Cenna benchmark is one team, one agent, one Postgres; treated as a comparison, not capacity planning.
5. No legal review of BSL/SSPL/fair-code terms.
6. SQLite was used for the PoC; production must use Postgres.

---

## 8b. Audience rewrite

The first draft was written for engineers. After feedback that the audience is a non-technical CEO, the report was restructured:

- Added a board brief (00) with six decision cards, a five-sentence script, a glossary and an explicit ask.
- Made simple view the default: code, raw criterion scores, meters and detailed tables are hidden until "Full detail".
- Rewrote the executive summary, section titles and deep-dive leads in plain language.
- Added a "Why this makes Karax different" section and a 2026 research radar.
- Kept the evidence tables in the full-detail layer so the rigor is still auditable.

## 9. File inventory

| File | Purpose |
|---|---|
| `report.html` | Self-contained decision report (inline CSS/JS, offline, light/dark, print). |
| `sources.json` | 75 sources with URL, type, access date, support, confidence. |
| `candidates.json` | Ten scored stacks, sixteen cuts, weights, sensitivity ranks. |
| `research_log.md` | This log. |
| `part1.html` … `part5.html` | Source fragments used to build the report. |
| `poc/poc.py` | Runnable DBOS crash-recovery PoC. |
| `poc/executions.log` | Observed step and crash log. |
| `poc/outbox.jsonl` | Single external write; duplicate suppressed. |
| `poc/verify_after_render.py` | Demonstrates the unrendered-token defect. |
| `github_facts.json` | 51-repo snapshot: stars, licence, release, contributors, commits. |

---

## 10. Decision trail

- Initial hypothesis: DBOS, consistent with the two prior reports.
- R3 broke the confidence: DBOS lost runs on replica loss and deploy on defaults; Hatchet stalled approvals; the engine choice was a near-tie.
- R2 supplied the hedge: Pydantic AI's durability adapters make the engine replaceable.
- R4 supplied the hard eliminations: SSPL, BSL, multi-tenant restrictions, archived projects.
- R6 confirmed the numbers through the live browser.
- Final: adopt DBOS with three non-negotiable settings, keep Temporal certified behind the same adapter, own the ledger and verifier in Karax.
