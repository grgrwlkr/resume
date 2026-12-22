# Resume workspace

_Last updated: 2026-12-22 +0300_

## Deliverables

Identify the requested change and which outputs it affects. The factual source is `cv.master.yaml`. A review produces findings. A positioning change adjusts emphasis without creating new facts. A factual correction propagates to every published-language source. Do not publish or replace a production page merely to show a prototype.

## Source of truth & propagation

1. For facts, update `experience`, `projects`, `skills`, `education` or `certifications` in the master first. Never invent titles, roles, dates, metrics, team sizes, stack or achievements. Record missing information under `verification` and keep visible placeholders in drafts. Do not turn an unknown into a landing-page claim.
2. For positioning, use `positioning`, `targetProfiles` and the draft summaries. Read [.codex/resume-writing.md](.codex/resume-writing.md) before editing prose, headings, skills, certifications or positioning.
3. Reflect factual changes in both `resume-examples/*.en.md` and `resume-examples/*.ru.md`, both languages of `docs/index.html` and the affected stat cards. Refresh Summary / Профиль and Selected Impact / Ключевые результаты in both drafts and matching landing strings when scope, leadership level or impact changes.

## Acceptance

Compare the changed dates, names, evidence, metrics and tense in both languages against the master. Repair inconsistencies at their source and check all affected outputs again. Keep editorial choices separate from unresolved facts. Landing, PDF and share-card changes also follow [docs/AGENTS.md](docs/AGENTS.md).

Review the final Russian and English copy as a recruiter would see it. Keep internal verification notes, source disputes and editing instructions out of public outputs. If evidence is missing, retain the question in the master and the placeholder in the draft. Flag the affected claim before publication.

## File placement

- Drafts belong in `resume-examples/`, analysis and reviews in `reviews/`. Reserve `ai/` for materials produced by other AIs.
- `docs/` is the GitHub Pages production root. `prototypes/` stays outside it. Copy a redesign into production only when requested.
- The root PDFs `Gregory_Agapov_Resume.pdf` and `Gregory Agapov Results.pdf` are references when recovering over-compressed details. Resolve conflicts before changing the factual record.

<!-- shared-instruction-standard:start -->
## Shared agent instructions

`AGENTS.md` and its nested guides own project rules. `CLAUDE.md` only imports `@AGENTS.md`. Keep project skills in `.agents/skills/`. Client folders may contain only operational adapters, with no duplicate rules or skills. Read the relevant shared references, including those under `.codex/`. Use actual client capabilities. A guide grants no additional authority.
<!-- shared-instruction-standard:end -->
