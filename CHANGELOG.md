# Changelog

All notable changes to KnowledgeForge will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [7.40.1] - 2026-12-14

### Changed

- `06_Quick_Reference.md` body refreshed: all Critic and Expert variants, the 15-contract registry, grader and role-budget metrics, and the module list. Re-upload that one file. The instructions file is unchanged.

---

## [7.40.0] - 2026-12-14

### Changed

- Instructions list the wiki frontmatter fields `21_Knowledge_Accretion.md` requires, ignore role-match routing (no Role Layer), and mark search, history, loop and gate files as specification only. About 11,750 characters. Re-paste them.
- `23_Taxonomy_Enforcement.md`: the approved tag count was wrong (49, not 57); added idempotency, retries, webhooks, payments, reliability, observability, security and error-handling (57 of the 60 cap).
- Knowledge files no longer carry HTML comments or trailing `# NEW` markers. `06_Quick_Reference.md` and `21_Knowledge_Accretion.md` wording fixed.
- Re-upload every changed file, at least `00_Orchestrator_Reference.md`, `04`, `06`, `07`, `16`, `19`, `21`, `23`, `25` and `03`; replacing all 28 is simplest.

---

## [7.39.3] - 2026-12-14

### Changed

- Removed the instruction that forbade recommending or proposing next actions after a review. It conflicted with the Recommendations and Next Steps sections of the Critic and Builder templates. Re-paste the instructions file (about 11,300 characters).

---

## [7.39.2] - 2026-12-14

### Changed

- Instructions now say that tools named in the knowledge files (`kf-grade`, `kf-route`, MemPalace, modules 27 to 29 and 31) do not exist in Claude Projects, so the agent reads them as specification and never claims to run them. The Completion Gate is spec only here. Re-paste the instructions file (about 11,400 characters).
- `06_Quick_Reference.md` title no longer says "7.2".

---

## [7.39.1] - 2026-12-14

### Changed

- Wiki entries are now created as artifacts (taxonomy frontmatter, `YYYY-MM-DD_slug.md`) for you to save to the repo's `wiki/<domain>/` folder. Project knowledge is flat, so the wiki is never uploaded. Re-paste the instructions file.

---

## [7.39.0] - 2026-12-14

### Changed

- **`00_Project_Instructions-Claude.md` is now about 10,000 characters** (was about 49,000) to fit the Claude Projects limit of 16,000 for Project instructions. It has no comments. Routing, classification, chaining, verification and the knowledge-file index are kept.
- **New knowledge file `00_Orchestrator_Reference.md`** holds the full orchestrator content (static rules, mode variants, examples, module table). Upload it with the other knowledge files: 28 files now, not 27.
- Re-paste the instructions file into Project Instructions when you update.

---

## [7.38.0] - 2026-12-14

### Changed

- Reconciled with the core line: M00 7.36.0, M03 7.9.0, M04 7.6.0, M07 7.9.0, M14 6.8.0,
  M16 7.6.0, M19 7.8.0, M20 7.3.0. Handoff Contract Registry now holds 15 contracts.
- Still 27 knowledge files (01 to 26 plus 30).

---

## [7.37.1] - 2026-12-14

### Added

- `30_Completion_Gate.md`: the Completion Gate spec. M00, M03, M07, M16, M19 and M20 all
  reference it, so the previous build had a dangling reference.

### Changed

- **License is now Apache-2.0**, matching the main repo (was "all rights reserved").
- Compiled from main repo 7.37.1: M00 7.25.2 and M22 7.4.2 reconcile the wiki-search status
  (this build runs phase 1; the phase 2 wrapper is specified but not shipped).

### Removed

- Stale `.kf-compile-manifest.json` (said 7.22.1).

## [7.37.0] - 2026-11-11

Catch-up entry covering 7.23.0 through 7.37.0. The compiled files were updated on every
release, but this file stopped at 7.22.0. Per-module detail lives in the main repo's
`CHANGELOG.md` and `kf.yaml`.

### Added

- **Completion Gate touchpoints (7.37.0)**: Contract F `hc-worker-to-grader` (M03 7.7.0, registry
  now 14), `kf-acceptance` AC block template (M04 7.5.0), Critic grader variant (M07 7.7.0),
  drift metrics 11 to 13 (M16 7.4.0), `grader_verdict_ledger` (M19 7.6.0), grader runner HIGH
  tier (M20 7.2.0). The full M30 spec and `tools/kf-grader/` live in the main repo.
- **`26_KF_Loop_Substrate.md` (7.34.0 to 7.36.0)**: evidence stratification, attempt ledger,
  Wilson-CI gate, five-loop catalog.
- **Mid-chain premise invalidation (7.27.0, M00 7.23.0)**.
- **Semantic wiki search (7.23.0, 7.36.1, M22 7.4.x)**: metadata pre-filter, score fusion,
  phase 2 success criteria.

### Changed

- Per-turn mode telemetry is off by default (7.28.0).
- Communications-analysis variants are stripped from the default build (7.29.0).
- `00_Project_Instructions-Claude.md` is M00 7.25.1; README rewritten for 7.37.0.

### Removed

- `VisionForge Engine Extraction — Architecture Handoff.md`: a project-specific working
  document that never belonged in the distribution.
- `scripts/happy-watchdog.sh`: a maintainer-local session script with hard-coded paths.

### Changed (docs)

- `EXPLORATION_PROMPTS.md` replaced with the current platform-neutral version from the main repo (was KF 6.2).

### Note

Claude Projects carries M00 through M26 as knowledge files. M27 to M29 (continuity, strategist
protocol, role layer) are not shipped here. (The missing `30_Completion_Gate.md` that M00
referenced is fixed in 7.37.1.)

---

## [7.22.0] - 2026-07-02

### Audit Remediation Batch — Six Findings from 2026-07-02 CP Review

Module 00 was deployed at v7.9.0 while core was at v7.21.0. Audit identified six
findings (two Sev 1, two Sev 2, two Sev 3). All resolved in this release wave.
Adversarial-critic pass surfaced two additional findings (grounding gate coverage gap,
missing cross-field degraded/ship prohibition in Contract E) — also fixed here.

Source: `knowledgeforge-core` `docs/planning/2026-07-02_kf-remediation-spec.md`

### Fixed

- **`00_Project_Instructions-Claude.md`** (M00 7.9.0 → 7.22.0) — Always-On Behavioral
  Patches and Per-Turn Mode Telemetry embedded in STATIC ZONE. Previously these sections
  lived only in `## CC Rules` (stripped from CP compiled output), meaning CP deployments
  lacked them entirely. Canonical text now in STATIC ZONE where it survives CP compilation.
  Version reconciled to match kf.yaml system version.

### Added

- **`03_Coordination_Patterns.md`** (M03 7.4.0 → 7.5.0) — Handoff Contract Registry
  expanded 10 → 13. Three new contracts:
  - `hc-expert-to-strategist` — Expert→Strategist chain for moat/ML-infra/security-priority
    cascades. Payload: `first_order_findings`, `adversarial_depth`, `design_implications`,
    `decision_type_exercised`. Three validation checks.
  - `hc-expert-research-to-expert-regular` — Research→Expert chain ("ground claim then
    analyze"). Payload carries `grounded_evidence_set` with per-claim grounding scores,
    composite score, `degraded` flag, `disposition` enum. Three validation checks.
  - `hc-expert-research-to-builder` — Research→Builder chain ("find evidence and build
    report"). Cross-field check `degraded_ship_prohibited` added (Sev1, route_to_navigator):
    `ship` disposition prohibited when `degraded=true`.
- **`16_Operational_Bounds.md`** (M16 7.2.0 → 7.3.1) — `expert.research` added to
  `mode_selection_accuracy.per_variant` tracking list. 9 variants total: 4 Critic
  (regular / linter / audit / adversarial) + 5 Expert (regular / infrastructure /
  ml_infrastructure / era / research). `rationale` text corrected: "Expert 4 variants"
  → "Expert 5 variants".

### Changed

- **`05_Expert_Agent_Example.md`** (M05 7.3.0 → 7.4.0) — Research variant `degraded_mode`
  extended with accretion boundary note (output at exactly `grounding=0.6` MUST NOT
  auto-file) and deployment note (environments without Asta/Alia Semantic Scholar MCP
  connected permanently operate soften/rebuild-only).
- **`21_Knowledge_Accretion.md`** (M21 7.4.0 → 7.5.0) — `grounding_gate` gains
  `at_threshold_degraded` clause: `grounding_score == 0.6 AND degraded == true` → surface
  with caveat, no auto-file. `above_threshold.condition` fixed from `>` to `>=` (coverage
  gap: `grounding_score == 0.6 AND degraded == false` previously matched no branch).

### Resolved Findings

| ID | Sev | Concern | Resolution |
|----|-----|---------|------------|
| Task 0 | — | M00 version at 7.9.0 vs core 7.21.0 | M00 version reconciled to 7.22.0 |
| Task 1 | 1 | `expert.research` missing from M16 per_variant | Added; 9 variants now tracked |
| Task 2 | 1 | 3 active handoff edges uncontracted in M03 | Contracts C/D/E added |
| Task 3 | 2 | Always-On Patches absent from CP output | Moved to STATIC ZONE |
| Task 4 | 2 | Grounding gate boundary undefined at exactly 0.6+degraded | `at_threshold_degraded` clause added |
| Task 5–6 | 3 | README stale (version badge, setup list, triggers) | README updated |
| Adv [1] | — | `above_threshold` `>` left coverage gap at 0.6+non-degraded | Fixed to `>=` |
| Adv [2] | — | Contract E missing `degraded_ship_prohibited` cross-field check | Fourth check added |
| Adv [3] | — | M16 rationale still said "Expert 4 variants" after research added | Corrected to "Expert 5 variants" |

---

## [7.2.0] - 2026-05-10

### 🛠️ Tool-Calling Architecture Audit — Typed Mode Handoffs, Mode-Selection Accuracy Metric

Cascade — ERA → Strategist → Builder → Critic. Source article: *"The Roadmap to Mastering
Tool Calling in AI Agents"* mapped through KF abstractions (modes-as-tools,
orchestrator-as-model). Audit trail in `knowledgeforge-core` at
`docs/planning/Typed_Mode_Calling/chain-log-{01..04}-tool-calling.md`.

### Added

- **`04_Specification_Templates.md`** — `Handoff_Contract` entity. Mode-to-mode contract
  template with required fields: `source_mode`, `source_variant`, `target_mode`,
  `target_variant`, `payload_schema`, `fallback_path`, `validation_checks`. Each contract
  requires ≥1 deterministic check. The `assertion` field must reduce to one of five
  canonical forms — field-presence, enum-membership, cardinality, schema-conformance,
  cross-field. Resolves ERA F2 + F5.
- **`04_Specification_Templates.md`** — `trigger_disambiguator` entity. Formal predicate-based
  resolution of ambiguous trigger phrases (`output_type_difference`, `domain_specificity`,
  `chain_context`, `user_disambiguation`). Default fallback is always `user_disambiguation`.
  Resolves ERA F1 root cause + F6.
- **`03_Coordination_Patterns.md`** — Handoff Contract Registry. 8 active mode-to-mode
  edges registered as `handoff_contract` instances: Builder→Critic auto-verify,
  Expert→Builder, Strategist→Builder, Synthesizer→Builder, Critic→Builder revision,
  Debugger→Strategist, Critic-audit→Strategist, Strategist→Calibrator. Resolves F2.
- **`16_Operational_Bounds.md`** — Metric #10 `mode_selection_accuracy`. Primary
  measurement: re-routing rate (`1 - re_routed_events / total_routing_events`) over
  rolling 100-event window, sourced from Module 19 `routing_decision_log`. Calibration:
  weekly Critic-adversarial sample of 20 decisions. Variant-aware thresholds: 90%
  overall, 95% per-variant. Drift rule: 5pp adversarial-vs-primary delta. Resolves F1 + F4.
- **`19_Memory_Architecture.md`** — `routing_decision_log` schema v1.0. Audit trail of
  every routing decision (separate concern from `routing_index` state). Retention:
  rolling 1000 entries + permanent re-route archive. Resolves F4.
- **`19_Memory_Architecture.md`** — `tier_2_metric_aggregates` schema. Weekly metric
  persistence beyond rolling window for metric #10 calibration after entries roll out.

### Changed

- **`05_Expert_Agent_Example.md`** — Expert `variants[]` formalized: `regular`,
  `infrastructure`, `ml_infrastructure`, `era`. Each variant declares trigger phrases,
  output format, output template, typical chain position, decision type, risk tier.
  `decision_type_exercised` (required since 6.6.1) now annotated with explicit enum
  constraint and `consumed_by: orchestrator_auto_verify_gate` note.
- **`07_Critic_Agent.md`** — Critic `variants[]` formalized: `regular`, `linter`,
  `audit`, `adversarial`. Adversarial variant declares explicit `chain_context`
  `activation_predicate`.
- **`04_Specification_Templates.md`** — Usage Notes table extended; KF 7.2 field
  summary table added.
- **`16_Operational_Bounds.md`** — Corrective Action Summary table extended with 5
  new rows for metric #10 thresholds.
- **`00_Project_Instructions-Claude.md`** — Static Zone updated. Orchestrator writes
  `routing_decision_log` entry on every mode activation and evaluates metric #10
  thresholds at chain completion. Identity string updated to 7.2.0.

### Wiki

Three accretion entries filed to `wiki/` in core (not propagated to CP project knowledge
— wiki entries live in core; CP consumes them via reference):

- `wiki/patterns/mode-variants-taxonomy.md`
- `wiki/diagnostics/handoff-payload-schema-gap.md`
- `wiki/methodologies/external-source-to-kf-mapping.md`

### Resolved Findings

| ID | Sev | Concern | Resolution |
|----|-----|---------|------------|
| F1 | 1 | Mode-label collisions | `variants[]` formalized; metric #10 variant-aware |
| F2 | 2 | Handoff payload schema gaps | `Handoff_Contract` entity + 8-edge registry |
| F3 | 2 | `decision_type_exercised` not on schema | Enum constraint + `consumed_by` |
| F4 | 2 | No routing-decision logging | `routing_decision_log` schema + orchestrator behavior |

Cascade exited with 0 unresolved Sev 1 findings.

---

## [6.6 — 7.1.x] — gap

These intermediate releases shipped to CP as compiled output from `knowledgeforge-core`
without per-release CHANGELOG entries here. The authoritative human-readable history
lives in `knowledgeforge-core/CHANGELOG.md`; per-module change history is in the
`changelog:` block at the top of each module file.

Highlights of the gap:

- **6.6 / 6.6.1 (Apr 13, 2026)** — Entity Relationship Analysis as standalone Module 25;
  ERA Specification Template (Module 04); ERA integration across 9 mode agents.
- **7.0.0 / 7.0.0-alpha (Apr 14, 2026)** — Established `knowledgeforge-core` as single
  source of truth. CC and CP variants now compiled from core via `kf-compile.py`.
  Compiler MVP shipped; 5 model profiles; phases 1–6 complete.
- **7.0.1–7.0.6 (Apr 16–30, 2026)** — Module 25 CC compile fix; loop_exit_protocol
  completion (Module 07); boundary scoring; dual fingerprinting (Module 03);
  deterministic-first meta-principle propagated to all variants.
- **7.1.0 (Apr 23, 2026)** — User education layer (`00_User_Quickstart.md`),
  Loop Detection (Module 01), `kf-fit-check` skill, disambiguation loop hint pattern.

---

## [6.5.1] - 2026-04-11

### 🔗 Entity Relationship Analysis — Module 25

Pre-routing analysis pass that extracts entities and relationship graphs from queries before mode execution, improving routing accuracy on multi-entity requests and enabling entity-scoped memory retrieval.

### Added

- **Module 25 — Entity Relationship Analysis** (`25_Entity_Relationship_Analysis.md`): Lightweight pre-routing pass that runs on Builder, Coordinator, Expert, Strategist, and Critic requests. Extracts entities (System, Actor, Concept, State, Artifact) and maps relationships (depends_on, produces, consumes, modifies, routes_to, monitors, conflicts_with, co_changes_with). Derives graph shape (linear chain, fan-out, diamond, mesh, isolated clusters) and generates routing escalation signals. Entity list feeds as scoped metadata filters into Tier 0 (Module 22) and Tier 3 (Module 24) retrieval. Conflict edges auto-escalate to HIGH risk tier. Mesh and diamond shapes trigger Coordinator routing. ERA adjusts but never downgrades routing decisions. Inspiration: James Hutchinson (github.com/anjinMeili) — A-RAG hierarchical retrieval architecture and multi-hop question answering patterns.

### Changed

#### `00_Project_Instructions-Claude.md`
- Added Module 25 to `related` list in module metadata
- Added ERA activation to Infrastructure Module Activation section
- Added M25 row to Module Reference table
- Changelog entry for 6.5.0 updated to note M25 addition

#### `06_Quick_Reference.md`
- Added Module 25 to `related` list
- Added "Infrastructure Modules (New in 6.5)" section covering M22–M25
- Changelog entry updated

### Upgrade Guide (v6.5.0 → v6.5.1)

1. **Upload one new module file** — `25_Entity_Relationship_Analysis.md`
2. **Replace two existing files** — `00_Project_Instructions-Claude.md`, `06_Quick_Reference.md`
3. **No behavioral change to existing modes** — ERA runs as a pre-routing pass; mode outputs are unchanged
4. **No new dependencies** — ERA is a reasoning pass, not a tool call; no new libraries required

---

## [6.5.0] - 2026-04-09

### 🧠 Memory Upgrade — Semantic Search, Taxonomy Enforcement, Verbatim History Mining

Three new modules completing the KF memory system from write-time vocabulary control through query-time semantic retrieval across both Tier 0 and Tier 3.

### Added

- **Module 22 — Semantic Wiki Search** (`22_Semantic_Wiki_Search.md`): Metadata-gated two-phase retrieval over wiki/ (Tier 0). Phase 1: domain/topic/tag pre-filter. Phase 2: vector similarity scoring over filtered candidates. Closes the 35-point recall gap: ~60% R@10 (no filter) → ~95% R@10 (hierarchical filter). Score fusion: 0.65 semantic + 0.20 importance + 0.15 recency-weighted decay. ChromaDB/LanceDB embedded backends. Grep fallback with mandatory logging.

- **Module 23 — Taxonomy Enforcement** (`23_Taxonomy_Enforcement.md`): Fixed controlled vocabulary enforced at write time. Three-tier hierarchy: domain → topic → tags. 10 domains, ~40 topics, 55 approved tags. Write-time rejection with nearest-match suggestions (Levenshtein). Vocabulary extension protocol requires justification, sample entries, version bump, and index rebuild. Prevents tag fragmentation that degrades Module 22 filter reliability.

- **Module 24 — Verbatim History Mining** (`24_Verbatim_History_Mining.md`): Tier 3 rewrite from grep-only to semantic vector search via MemPalace sidecar (`github.com/Drlordbasil/MemPalace`). Core finding: verbatim + semantic = 96.6% R@5; pre-summarized + semantic = 84.2% R@5 — 12.4-point permanent recall loss from pre-compression. Importance-weighted exponential decay with half-lives from 7 days (importance 1) to 90 days (importance 5). MCP tool integration: `store_memory`, `search_memories`, `update_importance`, `decay_stale`. Session-end flush protocol with importance threshold gate.

### Changed

#### `19_Memory_Architecture.md`
- Version bumped to 6.5.0
- Tier 3 description updated from "grep-only" to MemPalace sidecar with semantic retrieval
- Tier 3 now includes recall benchmarks: 96.6% R@5 (verbatim+semantic), 84.2% (pre-summarized), ~60% (grep)
- Verbatim storage principle added: "Store verbatim. Compress at delivery if requested. Never compress before storage."
- Related Modules extended with Modules 22, 23, 24

#### `21_Knowledge_Accretion.md`
- Version bumped to 6.5.0
- Filing protocol extended with two new gates before disk write:
  - **Gate 4a — Taxonomy:** Validate domain/topic/tags against Module 23 vocabulary. Reject on invalid term; provide nearest-match suggestion.
  - **Gate 4b — Embedding:** Compute and upsert into Tier 0 vector index (Module 22). Trigger index rebuild on new domain/topic combination.
- Filing to disk is now Step 5, after both gates pass
- Quality checklist updated with taxonomy and embedding checkboxes
- Tier 3 description in `memory_tiers` block updated to reflect MemPalace sidecar (Module 24)
- Related Modules extended with Modules 22, 23, 24

### Architectural Coherence

Modules 22, 23, and 24 share one design principle: fixed vocabulary at write, semantic retrieval at query, verbatim storage always. This principle is now consistent across Tier 0 (wiki) and Tier 3 (history).

Module 21 (accretion) is the write-time coordinator. Modules 22 and 24 are the query-time consumers. Module 23 is the shared vocabulary layer that makes both filters reliable. The same taxonomy field values appear in both wiki entries (Tier 0) and conversation turns (Tier 3), enabling true cross-tier metadata filtering.

### Upgrade Guide (v6.4.0 → v6.5.0)

1. **Upload three new module files** — `22_Semantic_Wiki_Search.md`, `23_Taxonomy_Enforcement.md`, `24_Verbatim_History_Mining.md`
2. **Replace two existing files** — `19_Memory_Architecture.md`, `21_Knowledge_Accretion.md`
3. **No behavioral change to existing modes** — Changes affect memory retrieval and accretion filing; mode routing and output format unchanged
4. **MemPalace setup (Claude Code only)** — Install MemPalace MCP sidecar for full Module 24 functionality; grep fallback is active until then
5. **Vector DB setup (Claude Code only)** — `pip install chromadb` for Module 22; index builds automatically on first accretion after upgrade

---

## [6.4.0] - 2026-04-07

### 🧬 Neuro-Symbolic Identity — Empirical Validation, Cost Observability, Knowledge Accretion

KnowledgeForge 6.4 establishes KF's architectural identity as a neuro-symbolic system and provides the empirical backing. Duggan et al. (ICRA 2026) independently validated the pattern: symbolic orchestration routing to neural execution outperforms end-to-end by ~3× on success rate and ~100× on energy efficiency. Three design decisions KF made on intuition now have peer-reviewed support.

### Added

- **Architectural Identity section** in `06_Quick_Reference.md` — neuro-symbolic pattern definition, empirical results table, KF design-decision mapping, full citation
- **Token Cost Per Mode metric (#9)** in `16_Operational_Bounds.md` — per-mode token tracking with 40% chain budget ceiling, rolling 20-activation average, corrective actions for disproportionate mode cost; rationale grounded in Duggan et al. energy efficiency finding
- **`wiki/architecture/neuro-symbolic-pattern-validation.md`** — accretion candidate filed to Tier 0 persistent knowledge; importance 4, grounding 0.85, staleness stable; contains KF mapping table and reuse context for external collaborator communications

### Changed

#### `06_Quick_Reference.md`
- Version bumped to 6.4.0
- Architectural Identity section inserted after The Meta-Principle

#### `16_Operational_Bounds.md`
- Version bumped to 6.4.0 (was 6.2.0)
- Token Cost Per Mode added as metric #9
- Corrective Action Summary table updated with mode cost row

### Upgrade Guide (v6.3.2 → v6.4.0)

1. **Replace two module files** — Upload updated `06_Quick_Reference.md` and `16_Operational_Bounds.md`
2. **No new module files required** — `wiki/` directory is for Claude Code filesystem context, not Claude Project uploads
3. **Architectural Identity section is immediately usable** — reference it in external proposals or when evaluating new mode additions

---

## [6.3.2] - 2026-04-07

### 🔧 Linter Fixes — Cross-Reference Integrity and Documentation Gaps

### Fixed

- **`17_Temporal_Knowledge.md`** — Removed verbatim duplicate of entire file (merge artifact from v6.3.1 pull); added `18_Salience_Allocation` to `related` field and Related Modules prose section
- **`18_Salience_Allocation.md`** — Added `21_Knowledge_Accretion` to `related` YAML field (broken reciprocal reference)
- **`06_Quick_Reference.md`** — Added 6.3.1 content to KF-6 section (decay formula, domain half-life table, pinning behavior) and KF-7 section (access-driven salience signal); bumped to 6.3.1
- **`README.md`** — Added v6.3 and v6.3.1 rows to Version History table; added "What's New in 6.3.1" section
- **`CHANGELOG.md`** — Added v6.3 and v6.3.1 rows to Version Philosophy table

### Upgrade Guide (v6.3.1 → v6.3.2)

Documentation and cross-reference fixes only. No behavioral changes. Replace updated files in your Claude Project knowledge base if you want the Quick Reference decay formula and correct cross-links.

---

## [6.3.1] - 2026-04-07

### 🧠 Knowledge Maintenance — Autonomous Decay, Pinning, and Consolidation

KnowledgeForge 6.3.1 extends the knowledge layer with production-grade maintenance mechanics. Temporal decay is now importance-weighted with domain-specific half-lives. Salience scoring gains an access-driven signal from wiki access logs. Knowledge Accretion gains an autonomous maintenance cycle with cost budgeting, lineage-safe consolidation, and rotating linter coverage guarantees.

### Changed

#### `17_Temporal_Knowledge.md`
- Added importance-weighted exponential decay model (importance 1–5 scales decay rate)
- Added knowledge pinning — pinned entries exempt from staleness pressure
- Added domain half-life table (code snippets decay fast; foundational concepts decay slowly)
- Added decay-staleness_risk consistency check (linter flags conflict between calculated decay and stated staleness_risk)
- Extended `temporal_entry` schema with `importance` (int 1–5) and `pinned` (boolean) fields

#### `18_Salience_Allocation.md`
- Added access-driven salience signal source from wiki access logs (Module 21 integration)
- Access frequency and recency now feed the salience score formula alongside goal_relevance and urgency

#### `21_Knowledge_Accretion.md`
- Added autonomous maintenance cycle with cost budgeting (heuristic-first, LLM-optional)
- Added access logging with LRU+LFU composite salience scoring
- Added lineage-safe consolidation protocol (merge with provenance, never delete entries with live lineage)
- Added rotating linter coverage guarantee (offset-based scheduling, coverage SLA)
- Extended `accretion_candidate` metadata with `importance` field (int 1–5, aligns with Module 17 decay model)

#### `00_Project_Instructions-Claude.md`
- Version bump to 6.3.1
- Module Reference updated for Modules 17, 18, 21

### Upgrade Guide (v6.3.0 → v6.3.1)

1. **Replace three module files** — Upload updated `17_Temporal_Knowledge.md`, `18_Salience_Allocation.md`, `21_Knowledge_Accretion.md`
2. **Replace orchestrator** — Upload updated `00_Project_Instructions-Claude.md`
3. **No behavior change for most interactions** — Changes affect knowledge base maintenance behavior; mode routing and output format unchanged

---

## [6.3.0] - 2026-04-05

### 🏗️ Infrastructure Planning — First-Class Triggers, Templates, and Domain Checklists

KnowledgeForge 6.3 adds infrastructure planning as a native capability. Four new mode triggers route infrastructure design, hosting audits, model deployment, and moat analysis to appropriate chains. Two new specification templates provide structured scaffolding. Three new Expert domain adaptations enforce adversarial depth on infrastructure-specific failure modes.

### Added

- **Infrastructure planning mode triggers** in `00_Project_Instructions-Claude.md`:
  - Infrastructure architecture design → Expert (infra domain) → Builder chain
  - Hosting audit / SPOF analysis / decomposition readiness → Critic (audit variant)
  - Self-hosted model deployment / GPU sizing / inference serving → Expert → Strategist → Builder chain
  - Competitive moat / defensibility analysis → Expert → Strategist chain

- **Infrastructure chain patterns** in Mode Chaining section:
  - "Audit infrastructure and design architecture" → Critic (audit) → Expert (infra) → Builder
  - "Plan model deployment and validate" → Expert → Strategist → Builder → Critic (adversarial)
  - "Design for competitive moat" → Expert → Strategist
  - "Inventory and decompose" → Critic (audit) → Strategist → Builder
  - "Size hardware for models" → Expert (ML infra) → Strategist

- **Infrastructure Architecture Specification template** in `04_Specification_Templates.md`:
  - Service catalog with criticality, model dependency, failover strategy, decomposition readiness
  - Networking topology (internal communication, auth, public/private surface, DNS)
  - Hardware plan (current + planned, with phase tracking and monthly cost)
  - Model-to-hardware mapping (VRAM, latency, throughput, time-sharing, fallback)
  - Hot-swap / failover strategies with revenue-critical pattern
  - Phased deployment with rollback plans per phase
  - Security model with sensitive data classification and tracking data isolation
  - Competitive moat analysis section (optional — for "hard to copy" architectures)
  - Monitoring per service and infrastructure

- **Hosting Audit & Decomposition Readiness template** in `04_Specification_Templates.md`:
  - Server inventory (specs, networking, services, cost, redundancy, backups)
  - Networking topology audit (private network, VPN, DNS, firewalls, TLS)
  - Database & state inventory with backup status and last tested restore date
  - Traffic & load profiling (requests/day, peak patterns, resource profile, capacity limits)
  - SPOF analysis — critical SPOFs, knowledge SPOFs, monitoring gaps
  - Decomposition readiness ratings: Ready / Needs Work / Tightly Coupled / Unknown
  - Extraction priority ranking (failure impact × extraction ease × resource benefit)
  - Provider capabilities assessment (private networking, internal-only servers, GPU, cost model)
  - Cost estimates for expansion options

- **Infrastructure domain adaptations for Expert** in `05_Expert_Agent_Example.md`:
  - `infrastructure_architecture` domain: compound failures (simultaneous host failures, GPU/CPU resource contention), blast radius (inference server loss, model weight corruption, network partition), assumption inversions (co-location, VRAM time-sharing, batch tolerance, internal auth), design implications (coupling that survives decomposition, hot-swap hidden dependencies, worse intermediate states)
  - `ml_infrastructure` domain: compound failures (routing model misclassification + API rate limit, VRAM competition under load), blast radius (fine-tuned model drift detection lag, inference engine crash failover latency), assumption inversions (CPU vs GPU latency, quantized VRAM at max context, batch latency tolerance), design implications (tier cliff, routing model as single point of intellectual failure)
  - `hosting_audit` domain: compound failures (shared server/db failure cascades), blast radius (actual vs documented recovery time, "non-critical" service reclassification), assumption inversions (backups never tested, hardcoded localhost, provider private networking cost), design implications (accidental vs deliberate colocation, untested service independence)

### Changed

#### `06_Quick_Reference.md`
- Added Expert (infra) row to Agent Modes table
- Added infrastructure chain patterns to Mode Combinations (5 new patterns)
- Added infrastructure planning flows to Integration Flows (4 new flows)
- Updated title and version references to 6.3

#### `04_Specification_Templates.md`
- Added Infrastructure Architecture and Hosting Audit rows to Usage Notes table
- Added KF 6.3 field summary (`decomposition_readiness`, `moat`)

### Upgrade Guide (v6.2 → v6.3)

1. **Replace updated files** — Upload updated versions of `00_Project_Instructions-Claude.md`, `04_Specification_Templates.md`, `05_Expert_Agent_Example.md`, `06_Quick_Reference.md` to your Claude Project knowledge base
2. **No new files required** — 6.3 adds content to existing modules, not new module files
3. **New triggers are active immediately** — Infrastructure planning requests will route correctly once the orchestrator file is updated
4. **Templates are available on demand** — The two new templates in Module 04 are used when Expert → Builder chains produce architecture documents

---

## [6.2.0] - 2026-04-04

### 🔁 Knowledge Accretion — Closing the Knowledge Evaporation Loop

KnowledgeForge 6.2 adds Module 21 and extends the memory architecture to four tiers. KF now gets smarter through use: mode outputs that contain reusable knowledge are detected, filed, and available in future sessions.

### Added

- **`21_Knowledge_Accretion.md`** — Cross-cutting knowledge persistence module.
  - Accretion signal detection across all modes (novelty + reuse value conditions)
  - Dual runtime: Claude Code (auto-file to Tier 0) vs. Claude Projects (surface to user as compilation candidate)
  - `ACCRETION_CANDIDATE` flag system with category tagging (patterns, frameworks, diagnostics, configs, domain-knowledge)
  - Knowledge base linter via Critic health check variant (contradiction detection, staleness flagging)
  - Grounding-gated accretion: candidates below 0.6 grounding require caveat before filing (Module 15 integration)
  - Temporal metadata on all accreted entries (Module 17 integration)
  - Permission-aware filing: MEDIUM base, HIGH for customer-facing knowledge bases (Module 20 integration)
  - Over-accretion monitoring via Metacognitive Monitor (Module 14 integration)
  - Tier 0 as accretion target layer, extending Module 19 to four tiers
  - Calibrated accretion quality for production knowledge bases (Module 12 integration)

### Changed

#### `19_Memory_Architecture.md`
- Extended from three-tier to four-tier model
- Added Tier 0 (persistent domain knowledge) as the accretion target layer
- Updated core approach to reflect cross-session knowledge continuity

#### `07_Critic_Agent.md`
- Added knowledge base linter variant for health checks
- Linter detects contradictions and staleness across accumulated knowledge
- Linter contradictions feed back as accretion candidates (self-correcting loop)

#### `08_Synthesizer_Agent.md`
- Added accretion check in Phase 4 — novel patterns flagged as ACCRETION_CANDIDATE

#### `12_Calibration_Layer.md`
- Added knowledge base accretion to always_calibrate triggers

#### `14_Metacognitive_Monitor.md`
- Added positive novelty detection — accretion signal (novel reusable output) complements existing confidence_degradation
- Added accretion monitoring profile (over-accretion, accretion drift)

#### `15_Grounding_Scores.md`
- Grounding scores gate accretion quality — candidates below 0.6 require caveat
- Added accretion-specific grounding rules

#### `17_Temporal_Knowledge.md`
- Accreted entries carry temporal metadata and staleness_risk scores

#### `20_Permission_Model.md`
- Added accretion permission rules (MEDIUM base, HIGH for customer-facing knowledge bases)

#### `02_Builder_Agent.md`, `05_Expert_Agent_Example.md`, `09_Debugger_Agent.md`, `10_Strategist_Agent.md`, `11_Calibrator_Agent.md`
- Added accretion checks — novel outputs flagged as ACCRETION_CANDIDATE (Module 21 integration)

#### `06_Quick_Reference.md`
- Added Module 21 (Knowledge Accretion) to module reference table
- Added KF-10 shorthand mapping (21_Knowledge_Accretion)
- Updated integration flows for accretion (Mode output → KF-10 accretion check → Tier 0 / surface / skip)
- Updated cross-linking matrix for Module 21

#### All Remaining Modules (01, 03, 04, 13, 16, 18)
- Version bumped to 6.2.0

### ChatGPT Support Discontinued

`00_Project_Instructions-ChatGPT.md` is no longer maintained. The 21-module framework exceeds ChatGPT Projects' 8,000 character limit for Project Instructions. Use Claude Projects with `00_Project_Instructions-Claude.md`.

### Upgrade Guide (v6.1 → v6.2)

1. **Add new file** — Upload `21_Knowledge_Accretion.md` to your Claude Project knowledge base
2. **Replace updated files** — Replace modules 19, 20, 07, 08, 12, 14, 15, 17 and all mode agents with updated versions
3. **Update Project Instructions** — Copy the new `00_Project_Instructions-Claude.md` content
4. **No behavior change for simple interactions** — Accretion signals fire only when novel, reusable knowledge is produced

---

## [6.1.0] - 2026-04-01

### 🏗️ Production-Tested Orchestration Architecture

KnowledgeForge 6.1 is the most comprehensive update since v4's simplification. Every module updated, two new modules added, and the orchestrator completely rewritten as a behavioral prompt.

The architectural directives implemented in this release come from analysis of production-tested patterns in Anthropic's own Claude Code infrastructure — the same orchestration architecture running at scale. The core insight: the moat in compound AI systems is the harness, not the model. Getting the routing logic, memory architecture, and verification patterns right is what separates systems that work from systems that degrade.

Every directive was right-sized for KF's use case, not cloned from Anthropic's scale.

### Added

- **`19_Memory_Architecture.md`** — Three-tier memory system for long-session routing accuracy.
  - Tier 1 (routing index): always loaded, ~150 chars/entry, max 30 entries — modes engaged, decisions made, task state, artifacts, expertise level, open items
  - Tier 2 (mode state): loaded on demand when a mode activates, swapped on transitions, one mode at a time
  - Tier 3 (history): never re-read in full — grep-only for specific identifiers
  - Skeptical verification rule: treat accumulated context as hints, not facts. Verify before acting on stale data.
  - Consolidation cycle: Orient → Gather → Consolidate → Prune. Output is a diff, not a silent rewrite.
  - Context pressure response at 75% / 80% / 85% utilization thresholds
  - Implements Directive 2 (Three-Tier Memory Architecture)

- **`20_Permission_Model.md`** — Layered risk classification and capability gates.
  - LOW (reckonings, routing, formatting): auto-approve
  - MEDIUM (evaluative judgments, 2-mode chains, artifact drafts): auto-approve with logging
  - HIGH (novel judgments, 3+ mode chains, irreversible recommendations): human confirmation required
  - Risk escalation rules: chain length ≥ 3 → minimum MEDIUM; confidence < 0.5 → tier +1; adversarial finding → HIGH
  - Capability profiles per mode for sub-agent deployment (read/write/escalate/restriction)
  - Sub-agent inheritance: cannot escalate own permissions
  - ODS-specific permission rules (profile read/update/assert/bridge tiers)
  - Circuit breakers: 3-failure threshold and 2-chain-step threshold
  - Blocking budgets for autonomous operation modes
  - Implements Directives 5 and 6 (Permission Model + Fork-Join Capabilities)

### Changed

#### `00_Project_Instructions-Claude.md` — Orchestrator
- Complete rewrite as behavioral prompt instructions. The orchestrator is now a single behavioral prompt with zero programmatic routing code — all classification, routing, and chaining decisions made by the model reading the prompt.
- Static/dynamic prompt boundary established: static zone (core rules, decision classification, mode triggers, quality gates, routing index) stays identical across all modes for cache preservation; dynamic zone changes per mode transition.
- Automatic adversarial verification added to qualifying chains: Builder output, Strategist recommendations, ODS profiles, any 3+ mode chain. Critic framed as "find what the producing agent missed — assume at least one significant flaw."
- Circuit breakers: mode fails 3 consecutive times → halt + surface diagnostics. Chain fails at same step twice → abort + surface partials.
- Routing index integration: every routing decision reads the index first; every completion updates it.
- Permission-aware output framing: LOW → direct answer, MEDIUM → confidence + assumptions, HIGH → explicit human-review flag.
- Implements Directives 1, 3, 4 (Prompt-Based Orchestration, Cache-Aware Switching, Adversarial Verification)

#### `03_Coordination_Patterns.md`
- Added automatic adversarial verification section with `verification_required` flag
- Yield tracking metric: healthy 20–80% range; below 20% = framing too soft; above 80% = rebuild not patch
- Added capability restrictions per mode in chains: per-mode read/write/escalate/restriction boundaries; cross-mode modification goes through orchestrator only
- Added mode transition cost heuristic: switch value should exceed context/cache cost
- Integrated with Module 19 (routing index for handoff context) and Module 20 (chain risk escalation)

#### `04_Specification_Templates.md`
- Added `capabilities_when_subagent` field to agent spec template (read/write/create/modify/escalate/restriction)
- Added `risk_tier` field to agent spec
- Added `verification_required` field for chain output specs
- Updated KF field summary table for modules 19–20

#### `06_Quick_Reference.md`
- Added Memory Architecture (Module 19) quick reference section
- Added Permission Model (Module 20) quick reference section
- Added anti-patterns section: don't build decoy/anti-distillation; don't optimize cache before correctness; don't copy exact gate counts; right-size everything to actual scale
- Updated integration flows with auto-verification chain patterns
- Updated cross-linking matrix for modules 19–20
- Added 4 new operational metrics: cache hit rate (≥80%), circuit breaker status (<3 failures), mode transition cost (<15% chain cost), consolidation efficiency (≥20% reduction)

#### `07_Critic_Agent.md`
- Added adversarial variant protocol: distinct activation triggers, framing ("assume at least one significant flaw exists, find it"), severity 2+ filter, yield tracking
- Healthy yield range 20–80%: below 20% = framing too soft, tighten; above 80% = artifact quality too low, flag for rebuild
- Integrated with Module 20 for risk tier escalation on findings

#### `14_Metacognitive_Monitor.md`
- Added user-side session health monitoring (Directive 7):
  - Repetition detection: user asks same question differently (routing wrong or answer insufficient)
  - Escalation signals: caps, emphasis, explicit dissatisfaction markers
  - Correction frequency: >2 corrections = mode selection or depth miscalibrated
- Response protocol: acknowledge + surface routing decision + offer alternative mode or depth. Shifts to shorter, more direct responses.
- Skeptical verification integration from Module 19

#### `16_Operational_Bounds.md`
- Added 4 new operational metrics with corrective actions:
  - Cache hit rate: target ≥80%; below → audit prompt changes for static-zone violations
  - Circuit breaker status: target <3 consecutive failures; triggered → halt, surface diagnostics
  - Mode transition cost: target <15% of chain cost; high → review chain design or handle inline
  - Consolidation efficiency: target ≥20% context reduction; low → close completed work, check Tier 2 retention

#### All Remaining Modules (01, 02, 05, 08, 09, 10, 11, 12, 13, 15, 17, 18)
- Version bumped to 6.1.0 across all modules
- Cross-links updated to reference Modules 19 and 20 where relevant
- Changelog entries added to module metadata
- Behavioral refinements aligned with meta-principle and new architectural patterns

### Architecture Directives Implemented

| Directive | What It Does | Module(s) |
|-----------|-------------|-----------|
| D1: Prompt-Based Orchestration | Orchestrator is a behavioral prompt — no code routing | 00 |
| D2: Three-Tier Memory | Routing index + mode state + history tiers | 19 |
| D3: Cache-Aware Mode Switching | Static/dynamic boundary preserves cache prefix | 00, 03 |
| D4: Adversarial Verification | Auto-fires on qualifying chains | 00, 03, 07 |
| D5: Permission Model | LOW/MEDIUM/HIGH risk tiers with human gates | 20 |
| D6: Fork-Join Capabilities | Least-privilege capability profiles per mode | 03, 04, 20 |
| D7: User-Side Health Monitoring | Frustration/repetition/correction detection | 14 |

### Anti-Patterns Documented (Not Implemented)

Per Directive 9 — patterns from the source analysis that don't apply to our use case:
- **Decoy/anti-distillation** — competitive defense, not applicable to B2B products
- **Cache optimization before correctness** — our scale doesn't justify the complexity
- **Exact six-layer permission gates** — Claude Code's threat surface (arbitrary bash exec) ≠ our threat surface (bad recommendations)
- **15-second blocking budget specifically** — right-size to your interaction patterns, not Anthropic's terminal UX

### Philosophy

> "The moat in compound AI systems is the orchestration harness, not the model."

---

## [6.0.0] - 2026-03-28

### 🧠 Cognitive Architecture Overhaul

KnowledgeForge's most significant architectural shift since v4's simplification. This release adds 7 cognitive infrastructure modules, redesigns the Navigator for precision firing, and establishes the meta-principle that KF modes patch weaknesses — not scaffold strengths.

### Added
- **12_Calibration_Layer.md** — Multi-run stability scoring and bias detection for high-stakes outputs
- **13_Decision_Classification.md** — Reckoning / evaluative / novel judgment routing (the Ozymandias Test)
- **14_Metacognitive_Monitor.md** — Self-monitoring, stuck state detection, and confidence tracking
- **15_Grounding_Scores.md** — Evidence quality scoring (0.0–1.0) and citation grounding
- **16_Operational_Bounds.md** — Scope constraints, guard rails, and context utilization targets (40–80%)
- **17_Temporal_Knowledge.md** — Knowledge cutoff awareness and recency weighting
- **18_Salience_Allocation.md** — Attention and detail weighting across response components

### Changed
- **Meta-principle established:** KF modes patch Claude's weaknesses, not scaffold its strengths — modes only activate when they prevent a known failure mode
- **Navigator redesigned** — Now fires only on genuine ambiguity; clear intents bypass entirely (eliminates unnecessary routing overhead)
- All agents updated to align with meta-principle: add overhead only when it prevents skipping hypotheses, hiding trade-offs, missing gaps, or over-engineering
- Decision classification runs on every request before routing: reckoning → direct answer < 50 tokens; evaluative/predictive → mode activation; novel → expanded reasoning + human review flag

### Philosophy
> "KF modes patch Claude's weaknesses, not scaffold its strengths."

---

## [5.1.0] - 2026-01-XX

### Calibrator Agent

### Added
- **11_Calibrator_Agent.md** — Generates complexity-appropriate AI coder configuration files (CLAUDE.md, .cursorrules, .windsurfrules); right-sizes guardrails so hobby projects don't get enterprise scaffolding

### Changed
- Refined existing agent modules based on real-world usage patterns
- Mode trigger documentation improved for Calibrator: "setup project", "CLAUDE.md", "configure AI"

---

## [5.0.0] - 2026-01-XX

### Expanded Agent Platform

### Added
- **07_Critic_Agent.md** — Systematic quality assurance; surfaces gaps, contradictions, unstated assumptions, and edge cases; read-only reviewer
- **08_Synthesizer_Agent.md** — Extracts reusable patterns from examples; every pattern requires anti-patterns; creates frameworks with applicability boundaries
- **09_Debugger_Agent.md** — Systematic problem diagnosis through hypothesis generation, testing, and elimination; requires >0.8 confidence before declaring root cause
- **10_Strategist_Agent.md** — Evaluates options with explicit trade-offs and reversibility assessment; forces prioritization — never recommends "do everything"

### Changed
- Expanded mode trigger table to cover new agents
- Mode trigger documentation updated to cover new agents

---

## [4.0.0] - 2024-01-XX

### 🎯 The Great Simplification

A complete architectural overhaul that proves less is more. Consolidated from 41 files down to 7, focusing on essential patterns that deliver maximum value.

### Added
- Unified agent mode structure across Navigator, Builder, QA, and Strategist
- Clear usage scenarios and examples in documentation
- Consistent UNDERSTAND → REASON → SPECIFY → NAVIGATE workflow
- Streamlined quick-start experience

### Changed
- **Major:** Consolidated 41 files into 7 focused components
- Simplified agent definitions to core behaviors only
- Restructured documentation for better scannability
- Refined core philosophy to emphasize practical application

### Removed
- Redundant configuration files
- Overlapping agent variations
- Excessive abstraction layers
- Documentation that restated rather than clarified

### Philosophy
> "Perfection is achieved not when there is nothing more to add, but when there is nothing left to take away." — Antoine de Saint-Exupéry

---

## [3.1.0] - Previous Release

### Overview
The comprehensive multi-file architecture. While feature-complete, real-world usage revealed opportunities for significant simplification.

### Structure
- 41 files across multiple directories
- Granular agent configurations
- Extensive documentation per component
- Multiple abstraction layers

### What We Learned
- More files ≠ more capability
- Users need guidance, not options
- Consistency beats flexibility
- Documentation should guide, not document

---

## [3.0.0] - Foundation Release

### Added
- Initial multi-agent framework
- Core reasoning patterns (UNDERSTAND → REASON → SPECIFY → NAVIGATE)
- Navigator, Builder, QA, and Strategist modes
- Claude Projects integration

### Notes
- Established the foundational concepts that remain central to v4+
- First implementation of specialized agent modes
- Proved the value of structured reasoning workflows

---

## [2.x] - Early Iterations

### Key Learnings
- Identified the four core agent modes that users actually need
- Discovered the importance of clear routing (Navigator)
- Established that quality review (QA) should be separate from creation (Builder)
- Recognized strategic thinking as a distinct mode, not a feature

---

## [1.0.0] - Initial Concept

### Added
- First proof of concept
- Single-agent reasoning enhancement
- Basic structured output patterns

### Notes
Where it all began — a simple idea that AI interactions could be more structured and consistent.

---

## Version Philosophy

| Version | Files | Focus |
|---------|-------|-------|
| 1.0 | ~3 | Proof of concept |
| 2.x | ~15 | Feature exploration |
| 3.0 | ~30 | Comprehensive coverage |
| 3.1 | 41 | Maximum features |
| **4.0** | **7** | **Essential simplicity** |
| **5.0** | **11** | **Expanded agent modes** |
| **5.1** | **12** | **Calibrator + refinements** |
| **6.0** | **19** | **Cognitive architecture overhaul** |
| **6.1** | **22** | **Production-tested orchestration** |
| **6.2** | **23** | **Knowledge Accretion — cross-session learning** |
| **6.3** | **23** | **Infrastructure Planning — first-class triggers, templates, Expert domain adaptations** |
| **6.3.1** | **23** | **Knowledge Maintenance — decay model, pinning, autonomous maintenance cycle** |
| **6.4** | **23** | **Neuro-symbolic identity — empirical validation, token cost observability, first wiki accretion** |

The journey from v1 to v6.1 shows that the best frameworks aren't built by adding — they're refined by removing everything that isn't essential, then expanded only when each addition patches a real failure mode.

---

## Upgrade Guide

### From v6.1 to v6.2

1. **Add new file** — Upload `21_Knowledge_Accretion.md` to your Claude Project knowledge base
2. **Replace updated files** — Replace all module files that have been updated (see [6.2.0] Changed section above)
3. **Update Project Instructions** — Copy the new `00_Project_Instructions-Claude.md` content
4. **Note:** ChatGPT variant is discontinued; use Claude Projects only

### From v6.0 to v6.1

1. **Add two new files** — Upload `19_Memory_Architecture.md` and `20_Permission_Model.md` to your Claude Project knowledge base
2. **Replace all existing files** — All 20 existing module files have been updated; replace them in your project
3. **Update Project Instructions** — Copy the new `00_Project_Instructions-Claude.md` content
4. **No behavior change for simple interactions** — The new architecture fires automatically; reckonings and simple requests are unaffected

### From v3.x to v4.0

1. **Replace all files** — v4 is a clean slate, not a patch
2. **Review new structure** — Familiarize yourself with the 7-file architecture
3. **Update prompts** — Agent modes work the same, but invocation may differ slightly

---

[6.5.0]: https://github.com/internexio/knowledgeforge-cp/compare/v6.4.0...v6.5.0
[6.4.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v6.4.0
[6.3.2]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v6.3.2
[6.3.1]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v6.3.1
[6.3.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v6.3.0
[6.2.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v6.2.0
[6.1.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v6.1.0
[6.0.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v6.0.0
[5.1.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v5.1.0
[5.0.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v5.0.0
[4.0.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v4.0.0
[3.1.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v3.1.0
[3.0.0]: https://github.com/internexio/knowledgeforge-cp/releases/tag/v3.0.0
