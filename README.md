# KnowledgeForge for Claude Projects

> A reasoning harness for Claude Projects. Every request is classified by decision type and
> routed to the mode built to prevent that type's usual failure: skipped hypotheses, hidden
> trade-offs, unreviewed specs, retry loops. Most requests need no mode and get a direct answer.

[![Version](https://img.shields.io/badge/version-7.40.1-blue.svg)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-Apache--2.0-green.svg)](LICENSE)
[![Files](https://img.shields.io/badge/knowledge%20files-27-green.svg)](#setup)

**This is the standalone Claude Projects build.** It is pre-compiled: paste one file into
Project Instructions, upload the rest to Project Knowledge, and you are done. No hooks, no file
system, no compiler. If you want the module specs, the compiler, or other platforms (ChatGPT
Projects, Codex CLI, VSCode), see the main repo:
[`internexio/knowledgeforge`](https://github.com/internexio/knowledgeforge). Using Claude Code
instead? Use [`knowledgeforge-cc`](https://github.com/internexio/knowledgeforge-cc).

---

## Why KnowledgeForge?

LLMs have predictable failure modes. Without structure, "what port does Postgres use?" and
"should we open-source our core product?" go through the same reasoning process. KF patches the
failures that matter:

| Failure mode | Without KF | With KF |
|---|---|---|
| **Wrong reasoning depth** | A novel strategic question gets the process of a factual lookup | Decision classification picks the depth before any mode fires |
| **Skipped hypotheses** | "The bug is in X" with no evidence | Debugger needs >0.8 confidence and documents each eliminated hypothesis |
| **Hidden trade-offs** | "Use option A" without what it costs | Strategist quantifies trade-offs and assesses reversibility |
| **Spec gaps** | Incomplete requirements ship | Critic runs a completeness check plus an adversarial pass that assumes at least one flaw |
| **Long-session drift** | Routing degrades as context fills | Four-tier memory keeps a small routing index always loaded |
| **Retry loops** | The same failing approach, again | Circuit breaker: three failures halt the loop and surface the pattern |
| **Rubber-stamp review** | "Looks good to me" | Qualifying chains get an automatic adversarial verification pass |

> **KF modes patch Claude's weaknesses, not scaffold its strengths.**
> Modes activate only when they prevent a known failure. Everything else routes directly.

### How it works

```
Request arrives
    │
    ▼
Decision classification (every request, silent)
    │
    ├── Reckoning (verifiable answer)  → answer directly, no mode
    ├── Evaluative (criteria exist)    → structured analysis with confidence
    ├── Predictive (future outcomes)   → explicit assumptions and ranges
    └── Novel (no precedent)           → expanded reasoning, flagged for human review
```

Modes chain automatically when a task needs more than one, and the chain is declared before
execution. The orchestrator is a behavioral prompt, not code: all routing is the model reading
the instructions, and the knowledge files are retrieved by Claude Projects as needed.

---

## Setup

> **Before re-uploading:** delete **all** existing KF knowledge files from the project first.
> Claude Projects appends rather than replaces. Duplicate filenames (for example
> `06_Quick_Reference__1_.md`) create a contradiction source that retrieval cannot resolve.

1. Create or open a Claude Project at [claude.ai](https://claude.ai).
2. **Project Instructions:** paste the full contents of
   [`00_Project_Instructions-Claude.md`](00_Project_Instructions-Claude.md).
3. **Project Knowledge:** upload all 28 files: `00_Orchestrator_Reference.md`, then `01_Navigator_Agent.md` through
   `26_KF_Loop_Substrate.md` plus `30_Completion_Gate.md`. The instructions file is about 10,000
   characters, under the Claude Projects limit of 16,000.
4. Start a conversation. Routing is automatic.

**The 28 knowledge files**

| Files | What they are |
|---|---|
| `00` | Orchestrator reference: the full orchestrator (static rules, mode variants, role layer, examples, module table). The instructions file is a compact kernel of it |
| `01` to `11` | The mode agents: Navigator, Builder, Coordination Patterns, Specification Templates, Expert, Quick Reference, Critic, Synthesizer, Debugger, Strategist, Calibrator |
| `12` to `25` | Cognitive infrastructure: calibration, decision classification, metacognitive monitor, grounding scores, operational bounds, temporal knowledge, salience, memory, permissions, knowledge accretion, semantic wiki search, taxonomy, verbatim history, entity relationship analysis |
| `26` | KF-LOOP substrate: iterative self-improvement loops |
| `30` | Completion Gate spec: independent grading with signed verdicts (the grader implementation is in the main repo) |

> **`25_Entity_Relationship_Analysis.md` is required.** The orchestrator runs ERA as a
> post-routing pass on Builder, Coordinator, Expert, Strategist, and Critic requests. Omit it
> and five routing paths lose their pre-execution check.

> **Expert research mode needs an external connector.** It uses the Asta (Semantic Scholar) MCP.
> Without it the research variant runs degraded (web-search fallback, grounding capped at 0.6,
> no ship disposition). Every other mode is unaffected.

### Saving what it learns

Project knowledge is flat, so the repo wiki cannot be uploaded here. When a session produces a
finding worth keeping, the agent creates the wiki entry as an artifact: a markdown document with
taxonomy frontmatter and a dated filename. Save it into your repo under `wiki/<domain>/`.

### What this build does not include

Claude Projects has no hooks and no file system, so these Claude Code features are not here:
the pre-prompt routing hook, session lifecycle hooks, slash commands, and the file-based wiki
tooling. The specs for the Project Continuity Layer (M27), Strategist Protocol (M28) and Role
Agent Layer (M29), and the Research Loop Protocol (M31), are not shipped as knowledge files,
which is why the numbering skips from 26 to 30. The Completion Gate spec (M30) is included, but
the grader implementation (`tools/kf-grader/`) lives in the main repo. Want everything? Use the Claude Code build or the
main repo.

---

## Modes

| Signal | Mode | Notes |
|--------|------|-------|
| "Create", "build", "generate spec", "implement", "scaffold" | **Builder** | PDIA method; auto-verified when it ends a chain |
| "Review", "validate", "find gaps", "audit", "LGTM?" | **Critic** | Regular, linter, audit, and adversarial variants |
| "Health check the knowledge base", "lint the wiki" | **Critic (linter)** | Staleness, contradictions, redundancy |
| "Hosting audit", "infrastructure inventory", "SPOF analysis" | **Critic (audit)** | Decomposition readiness |
| "Not working", "debug", "failing", "root cause" | **Debugger** | Hypothesis-driven; >0.8 confidence before a root cause |
| "Prioritize", "trade-offs", "should I", "which option", "ROI" | **Strategist** | Explicit trade-offs and reversibility |
| "Find patterns", "extract", "what do these have in common" | **Synthesizer** | Every pattern ships with an anti-pattern |
| "Setup project", "CLAUDE.md", "guardrails" | **Calibrator** | Right-sized config, no over-engineering |
| "Deep analysis", "blast radius", "threat model" | **Expert** | Regular, infra, ML infra, ERA, research variants |
| "Workflow", "multi-agent", "orchestrate", "fan out" | **Coordinator** | Dependency graph first, pattern second |
| Ambiguous intent where candidates produce different output types | **Navigator** | One targeted question, then routes |

Want to see it work? **[EXPLORATION_PROMPTS.md](EXPLORATION_PROMPTS.md)** has ready-to-paste
prompts that exercise specific behaviors (classification, chaining, adversarial verification,
risk framing), each with a "what to look for" guide.

---

## What's new

Full notes are in [CHANGELOG.md](CHANGELOG.md). Highlights since 7.22:

- **Mid-chain premise invalidation (7.27).** When a downstream step signals that an earlier
  step's premise was wrong, the chain halts and re-enters at that step instead of building on it.
- **KF-LOOP substrate, `26_KF_Loop_Substrate.md` (7.34 to 7.36).** Iterative self-improvement
  as an orchestration primitive, with evidence stratification, an attempt ledger, and a
  Wilson-CI gate.
- **Completion Gate, `30_Completion_Gate.md` (7.37).** Independent grading with signed
  verdicts, plus handoff contract F (`hc-worker-to-grader`, registry now 14), the
  `kf-acceptance` block template, a Critic grader variant, and drift metrics.
- **Semantic wiki search (M22 7.4).** This build runs phase 1 (duplicate-check gate with grep
  fallback). The phase 2 retrieval design is specified in M22 but its wrapper is not shipped.
- **Public-release defaults (7.28 to 7.33).** Per-turn telemetry is off by default, and the
  comms-analysis variants that depend on a paid external service are stripped from this build.

---

## Version history

| Version | Date | Focus |
|---------|------|-------|
| v1 to v3.1 | 2025 | Proof of concept, agent instructions, N8N integration |
| v4 | Dec 2025 | The Great Simplification: 41 files to 7 |
| v5 to v5.1 | Jan 2026 | Critic, Synthesizer, Debugger, Strategist, Calibrator |
| v6.0 to v6.5 | Mar to Apr 2026 | Cognitive architecture, adversarial verification, memory tiers, accretion, semantic search |
| v7.0 | Apr 2026 | Compiler pipeline: `knowledgeforge-core` as single source |
| v7.1 to v7.22 | Apr to Jul 2026 | ERA, typed handoffs, always-on patches, accretion gates, audit remediation |
| v7.23 to v7.26 | Jul 2026 | Wiki search phase 2, integration opt-in/out |
| v7.27 to v7.33 | Aug 2026 | Premise invalidation, public-release scrub, Apache-2.0 |
| v7.34 to v7.36 | Aug 2026 | KF-LOOP substrate (`26_KF_Loop_Substrate.md`) |
| v7.37 | Nov 2026 | Completion Gate (M30) |
| v7.37.1 | Dec 2026 | Release-readiness: Apache-2.0, M30 shipped to CP, wiki-search status reconciled |
| v7.38.0 | Dec 2026 | Reconciled with the core line: M00, M03, M04, M07, M14, M16, M19, M20 updated |
| v7.39.0 | Dec 2026 | Project instructions cut to about 10,000 characters (limit 16,000); full orchestrator moved to `00_Orchestrator_Reference.md` |
| v7.39.1 | Dec 2026 | Wiki entries are created as artifacts you save to the repo; project knowledge is flat |
| v7.39.2 | Dec 2026 | Instructions state that tooling named in the knowledge files (graders, hooks, search index) is not available here |
| v7.39.3 | Dec 2026 | Instructions no longer forbid next steps after a review; template Recommendations and Next Steps stand |
| v7.40.0 | Dec 2026 | Completeness-audit fixes: wiki frontmatter, taxonomy tag count and 8 new tags, spec-only notes, comment-free knowledge files |
| **v7.40.1** | **Dec 2026** | **Quick Reference refreshed to the current framework** |

---

## Core principles

1. **Decision classification first.** Every request is classified before any mode fires.
2. **Mode activation only when needed.** Patch weaknesses, don't scaffold strengths.
3. **Direct answers.** No preamble, no hedging, no overhead.
4. **Adversarial depth.** Qualifying chains get automatic adversarial review.
5. **Actionable outputs.** You can proceed without a follow-up.

---

## Contributing

This repo is compiler output. Please don't hand-edit the numbered files: changes are
overwritten on the next compile. Open module changes against the
[main repo](https://github.com/internexio/knowledgeforge) (see its `CONTRIBUTING.md`).
Issues with this build's setup instructions are welcome here.
Security reports: see the main repo's `SECURITY.md`.

## License

Apache-2.0, see [LICENSE](LICENSE). Copyright 2026 David Pedersen.
