# MIGRATION.md - vibeos-package-registry

## Module Identity
- module_id: vibeos-package-registry
- module_class: static-registry-fallback
- target_repo_slug: brasalabs6/vibeos-package-registry
- migration_decision: decision-needed
- status: legacy-fallback-undecided

## Objective
Document the current fallback role and force an explicit decision on whether this repository remains in-scope for the active VibeOS extraction/cutover program.

## Current State Snapshot
- Repository serves static browser-readable fallback artifacts.
- Primary MVP registry is stated as Cloudflare R2.
- This repository appears to be legacy/fallback-oriented and not a primary package publishing target.

## Decision Needed
- Confirm whether `vibeos-package-registry` is:
  1. kept as explicit legacy fallback with bounded support policy, or
  2. excluded from active docs-alignment scope and frozen, or
  3. promoted back to active first-class distribution surface.

## Blockers
- No explicit task-contract decision found in this repository defining active ownership level versus legacy fallback status.

## Temporary Scope Handling
Until decision is explicit, this repository is treated as **decision-needed** and not assumed equivalent to the package repositories using BrasaLabs Verdaccio.
