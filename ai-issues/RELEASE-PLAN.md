# Build and release plan

**Release means pushing the already verified commit to `main`. That is the only publication action.** Do not schedule unverified work, and do not run build acceptance, request approval, reconcile branches, or rebuild when a release comes due. The hosting service follows `main`; deployment observation is separate and never a prerequisite for the scheduled push.

## Build agent owns readiness

When Codex, Claude, or another agent builds or updates this site, plan the work under `ai-issues/` and complete acceptance **as part of the same build task**, not as a preflight handed to the scheduler. Reuse prior evidence when it actually covers the exact candidate. Integrate onto the expected production predecessor, test the finished scope through the user-facing entry points (block live ads in QA), resolve issues in development, and push only the exact verified release branch. Record the branch, exact commit, expected predecessor, evidence, and actual dependencies here or in the linked project ledger. Do not advance `main` during build work.

Only then assign a release date. Keep just one independently useful scope per site per slot. Put unfinished or dependent work back into development without holding up another independently ready release. Do not batch or replay the backlog. At the slot, the publisher does only the non-force push to `main` for the recorded commit and records the result. An actual rejected write or stale target is a development incident, not a request for the publisher to perform verification or repair.

## Project-specific planning

[Recovery execution plan](https://github.com/suhas-sunder/rent-converter/blob/planning/rc2-recovery-2026-12/ai-issues/RENTCONVERTER_2_0_RECOVERY_EXECUTION.md). Keep independently useful slices moving; cumulative review branches are not release targets.

Use the [shared exact release handoff](https://github.com/suhas-sunder/website-build-guidelines-for-personal-projects/blob/main/projects/release-readiness/scheduler-handoff.json) for existing publication ownership and exact due targets. This note does not activate a schedule or authorize a deployment. Carry this note into the next suitable build candidate during development; do not change an already locked release commit just to add it.

## Finish built releases first

All existing implemented scopes cleared build verification. Keep the tested R09 fallback explicitly unscheduled; no unresolved near-finished package was counted as new roadmap work.

[Portfolio development priorities](https://github.com/suhas-sunder/website-build-guidelines-for-personal-projects/blob/main/projects/release-readiness/development-first.md).
