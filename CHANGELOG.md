# Changelog

All notable changes to this skill. Rule IDs are stable: new rules get new numbers, retired rules are never reused.

## 1.10.0 — 2026-12-10
- New rule `BNM-17`: every consumed API lives in its own `<Name>_IS` module and every exposed API in its own `<Name>_API` module, never in CS, BL, CW or Front_End.

## 1.9.0 — 2026-12-10
- New rule `BNM-16`: folders are named after the module's entities, and each element goes in the folder of the entity its name is closest to.

## 1.8.0 — 2026-12-10
- New module hygiene rules `BNM-09`…`BNM-15`: every Server/Service Action in a named folder; SweetAlert Forge component instead of custom JS; no Entity Diagrams; fonts, CSS and classes only in the Front_End theme; no screens, login page or favicon in CW; no empty folders; OutSystems Multilingual locales instead of resource JSON files. Added to SKILL.md, `references/naming-and-structure.md` §8, the review checklist and the cleanup step.

## 1.7.0 — 2026-12-10
- New rule `BLG-15` (Blocker): on every build, change or review, report to the user every cyclic, side or upward dependency at application and module level (level, names, direction, kind), pre-existing ones included; report only, no changes to other teams' modules without a go-ahead. Added to SKILL.md, `references/business-logic.md` §10d and the review checklist.

## 1.6.0 — 2026-12-10
- New rule `BLG-14` (Blocker): the fixed layer chain BL → CS, CW → BL only, Front_End → CW only, never reversed, skipped or reordered; the CW ↔ BL contract uses purpose-built BL Structures only, with no entity or entity-record types in the signatures the CW calls. Added to SKILL.md, `references/business-logic.md` §10c and the review checklist.

## 1.5.0 — 2026-12-10
- "Building backend logic" adds a cleanup step: after the work, delete every unused element and resolve every TrueChange warning in the modules you changed (public elements only after `getReferrers` shows no consumer), republish, and report any warning left with the reason.

## 1.4.0 — 2026-11-22
Cross-skill review: recent OutSystems changes (Convert to Reactive GA, Performance Analytics Beta, OutSystems UI 3.0 GA, Code Quality as the current name of AI Mentor Studio, O11 MCP contract 2 and governance) and lessons from agent-driven projects.
- New rules: `BSC-12`, `BLG-13`.
- SKILL.md points to the shared Service Studio MCP reference (architecture `OPS-10`) with this domain's MCP pitfalls.
- Companion table adds **outsystems-ai-mentor** for end-to-end delivery.

## 1.3.0 — 2026-11-22
Ideas adopted, after review, from a third-party OutSystems standards collection (maiurnarendra/outsystems-ai-skills, MIT; paraphrased, house rules kept where they differ).
- New rules: `BLG-11` flow layout and labels, `BLG-12` built-ins and List actions before loops and JavaScript, `BDA-14` static entity ids not auto-number + `IsActive` + keeping Created* on update, `BDA-15` opt-in SQL style, `BIN-12` IS outputs limited to used attributes in real types + review severities, `BAS-10` kill switch per batch, no-progress guard, one-off timers, Effective Schedule.
- `lint-sql.mjs --style`: opt-in BDA-15 warnings (header comment, uppercase keywords, leading commas, explicit joins, descriptive aliases); new examples `sql-style-good` / `sql-style-bad` and tests.
- References: business-logic §10, data-access §1/§2/§5, async-processing §2, integrations §1; adapters updated.

### Also in this release: cross-skill delivery review (2026-11-22)
- Connected requirements, domain implementation and runtime evidence through stable IDs and versioned handoffs.
- Added domain acceptance guidance, template evidence fields and sourced review checks.

### Also in this release: reliability review (2026-11-22)
- Clarified platform facts versus house/project conventions and verification evidence.
- Added domain-specific reliability guidance, source provenance and acceptance cases.
- Added review/template checks and corrected over-broad or inconsistent claims.
- Extended repository consistency checks to the new reliability rule IDs and aligned contributor guidance with the full checkout.

## 1.2.0 — 2026-11-22
Prepared for public release on GitHub. No rule changes.
- README rewritten for public use: badges, install for Claude Code / Claude.ai / API / AGENTS.md readers / Cursor / Copilot / multi-agent, example prompts, layout, scripts, rule groups, sources, companion skills, disclaimer.
- Added CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, issue templates (inaccuracy, rule proposal), PR template.
- Added CI (consistency check, script tests, clean examples, evals JSON, packaging smoke test) and a tag-driven release workflow that publishes the packaged zip.
- Privacy scan: no client names, personal data, local paths or credentials.

## 1.1.0 — 2026-11-22
Research update: official O11/ODC documentation and community standards (Synobsys, OutSystems blog and forum, published API-security reports). Details in `research/assessment-2026-11.md`, sources in `research/sources.md`.
- **Corrected**: consumed-REST error handling (no "silencing"), integration logging levels and redaction, timer retries and concurrency (O11 vs ODC), the ODC section (libraries, read-only public entities, cross-app references without FK, events, workflows, settings), service-action exception wording now labelled by evidence.
- **New rules**: BNM-08 (REST resource design), BTX-07 (commit before hand-off), BIN-11 (never silence REST errors), BER-07 (no UI calls server-side), BER-08 (handlers in timer/process/API entry actions), BAS-07 (retries, concurrency, stale claims), BAS-08 (Light BPT constraints), BAS-09 (ODC events), BPF-08 (no single-aggregate wrapper actions), BPF-09 (cache behaviour), BSC-11 (exposed-API verification). Reworded: BIN-06.
- **Lessons**: BLL-19…22 (community-reported).
- **Scripts**: `check-backend.mjs` checks logging level without redaction, aggregate-only actions, shared timer schedules, timer actions without handlers, unverified exposed APIs; tests extended.
- **Docs**: GetForUpdate facts and semaphore pattern; database isolation differences; stale-claim recovery and jitter; service-account option for timers; ADR "comply or explain" governance; companion skills outsystems-bpt and outsystems-cmf.

## 1.0.0 — 2026-11-22
First release.
- `SKILL.md` with the backend placed on the 3-layer Architecture Canvas, Step 0, core conventions, how to build and review, most-broken rules.
- References: naming and structure, business logic and transactions, data access, integrations, errors and logging, async processing, performance/caching/configuration, server-side security, lessons learned (BLL-01…18), review checklist.
- Rule families: BNM, BLG, BTX, BDA, BIN, BER, BAS, BPF, BSC, BCF. Cross-references to the outsystems-architecture rule IDs.
- Templates: public action spec, integration spec, timer spec, backend review report.
- Scripts: `lint-sql.mjs` (SQL node linter), `check-backend.mjs` (inventory checker), `test.mjs`, `check_skill.mjs`.
- Adapters: core rules for AGENTS.md, Copilot and Cursor.
