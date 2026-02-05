# Draft: Map Codebase

## Requirements (confirmed)
- Analyze existing codebase using parallel gsd-codebase-mapper agents.
- Produce 7 structured documents in `.planning/codebase/`:
  - STACK.md
  - INTEGRATIONS.md
  - ARCHITECTURE.md
  - STRUCTURE.md
  - CONVENTIONS.md
  - TESTING.md
  - CONCERNS.md
- Follow workflow `~/.opencode/get-shit-done/workflows/map-codebase.md`.
- Use maximum search effort and parallel agents.
- Verify documents exist with line counts.

## Technical Decisions
- Default mapper model profile: `balanced` (config not found).
- Create `.planning/codebase/` before mapping.

## Research Findings
- Workflow template loaded from `~/.opencode/get-shit-done/workflows/map-codebase.md`.

## Open Questions
- Need approval on how to proceed given planner write constraints for `.planning/codebase/`.
- Whether to refresh/update/skip if `.planning/codebase/` already exists (not found in initial check).

## Scope Boundaries
- INCLUDE: Codebase mapping outputs per workflow.
- EXCLUDE: Implementation changes outside `.planning/codebase/`.
