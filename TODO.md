# TODO — vibeos-package-registry fallback registry decision backlog

## Source
- Source backlog: repo `README.md`, repo `MIGRATION.md`, repo `SPECs.md`, VibeOS docs-alignment task, and MVP registry context.
- Session folder: `/home/guilherme/brainstorm/specs/sessions/brasalabs6/vibeos/20260505-030000-vibeos-docs-alignment-audit`
- Target repo: `vibeos-package-registry`
- Generated at: `2026-05-05 03:10 -03`

## Operating Rules
- [ ] Preserve every source task; merged duplicates are listed in `Deduplication Notes`.
- [ ] Update this TODO after each completed, blocked, or re-planned item.
- [ ] Add newly discovered work before executing it.
- [ ] Validate each coherent documentation unit.
- [ ] Commit TODO updates according to repository rules.
- [ ] Do not promote this repo to primary registry without owner approval.

## Current State
- [x] VIBEOS_PACKAGE_REGISTRY-TODO-001 — Align required docs baseline as fallback/decision-needed.
  - Owner/action type: documentation / repo baseline
  - Status: done
  - Dependencies: none
  - Blocker status: none.
  - Acceptance criteria: `README.md`, `SPECs.md`, `MIGRATION.md`, and `TODO.md` describe the repo as fallback-oriented and decision-needed.
  - Validation required: `test -f README.md && test -f SPECs.md && test -f MIGRATION.md && test -f TODO.md`.
  - References:
    - `/home/guilherme/brainstorm/vibeos-package-registry/README.md:1`
    - `/home/guilherme/brainstorm/vibeos-package-registry/SPECs.md:1`
    - `/home/guilherme/brainstorm/vibeos-package-registry/MIGRATION.md:1`

## P0 — Decision Needed
- [ ] VIBEOS_PACKAGE_REGISTRY-TODO-002 — Decide fallback, frozen/excluded, or promoted status.
  - Owner/action type: user-only architecture decision
  - Status: decision-needed
  - Dependencies: owner decision.
  - Blocker status: human decision required before this repo can be treated as active rollout scope.
  - Acceptance criteria: maintainer records one explicit state: supported fallback, frozen/excluded, or promoted first-class distribution surface.
  - Validation required: linked issue, PR note, or completion report evidence.
  - References:
    - `/home/guilherme/brainstorm/worktrees/vibeos-registry-goals/.llms/tasks/20260505-vibeos-app-repo-docs-alignment.md:1`

- [ ] VIBEOS_PACKAGE_REGISTRY-TODO-003 — Define support policy if kept as fallback.
  - Owner/action type: operations / support policy
  - Status: pending
  - Dependencies: VIBEOS_PACKAGE_REGISTRY-TODO-002 chooses supported fallback.
  - Blocker status: blocked until fallback decision.
  - Acceptance criteria: support/SLO/update owner and source-of-truth relationship to `vibeos-registry` are documented.
  - Validation required: `README.md`, `SPECs.md`, and `MIGRATION.md` link the policy.

- [ ] VIBEOS_PACKAGE_REGISTRY-TODO-004 — Freeze and link replacement if excluded.
  - Owner/action type: documentation / deprecation path
  - Status: pending
  - Dependencies: VIBEOS_PACKAGE_REGISTRY-TODO-002 chooses frozen/excluded.
  - Blocker status: blocked until fallback decision.
  - Acceptance criteria: docs state no active rollout work occurs here and point to `brasalabs6/vibeos-registry`.
  - Validation required: docs diff confirms no active release claims remain.

## Newly Discovered Items
- [ ] VIBEOS_PACKAGE_REGISTRY-TODO-NEW-001 — Re-check this decision during registry implementation.
  - Owner/action type: documentation maintenance
  - Status: pending
  - Dependencies: `vibeos-registry` exists remotely and has CI evidence.
  - Blocker status: none until registry implementation resumes.
  - Acceptance criteria: fallback status agrees with registry implementation report.
  - Validation required: matrix report and repo docs review.

## Execution Log
- `2026-05-05 03:10 -03` — Materialized standardized repo TODO from docs-alignment source backlog using the `$create-todo` workflow boundary; no implementation tasks executed.

## Deduplication Notes
- Source items about fallback role and unresolved scope are represented by `VIBEOS_PACKAGE_REGISTRY-TODO-002`; support/freeze follow-ups remain separate because they depend on mutually exclusive owner decisions.

## References
- `/home/guilherme/brainstorm/worktrees/vibeos-registry-goals/.llms/tasks/20260505-vibeos-app-repo-docs-alignment.md:1`
- `/home/guilherme/brainstorm/vibeos/SPECs.md:1`
- `/home/guilherme/brainstorm/vibeos-package-registry/README.md:1`
- `/home/guilherme/brainstorm/vibeos-package-registry/SPECs.md:1`
- `/home/guilherme/brainstorm/vibeos-package-registry/MIGRATION.md:1`
