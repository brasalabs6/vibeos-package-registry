# SPECs.md - vibeos-package-registry

## Purpose
Define documentation and governance boundaries while `vibeos-package-registry` remains decision-needed.

## Documentation Contract
This repository MUST keep these files aligned:
- `README.md`: current role and distribution context.
- `SPECs.md`: active governance boundary and scope status.
- `MIGRATION.md`: decision-needed status and blockers.
- `TODO.md`: actions required to resolve scope.

## Active Boundary (Temporary)
- Repository is treated as static fallback registry metadata/artifact host.
- It is NOT assumed to be the primary VibeOS package distribution surface.
- Any promotion to primary role requires explicit decision update.

## Decision Gate
A maintainer decision is REQUIRED to set one of:
- legacy fallback (supported),
- out-of-scope/frozen, or
- active primary surface.
