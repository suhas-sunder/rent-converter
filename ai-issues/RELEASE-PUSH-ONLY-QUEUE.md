# RentConverter release and development queue

**Release means push the exact accepted release commit to `main`. That's it.** Do not build, verify, reconcile, open PRs, approve, or manually deploy in the release window. Automatic host deployment follows the push; its actual outcome is a separate observation. Never force a rejected ref. Return that candidate to development.

All scoped build, verification, dependencies, approvals, exact predecessor SHA and rollback planning belong here in `ai-issues` during development, before scheduling. Push the tested release branch first. Keep the slot for an already tested, independently useful, authorized candidate if unrelated scope is still in development. Do not skip actual dependencies or assemble new scope on release day. No preview spend or third-party/ad requests during browser verification.

## Exact queue

- W01/W02: already contained in main. Old refs `e2a6295` and `68bfad2` never publish again.
- W03: integrated `eeefb701d21cb959520c3f3c70fc825424977fa5`; old head `5af2d23` superseded.
- W04: accepted `release/2026-12-28-w04-integrated` @ `b1d91b7e45c9894fc1a2f05b76ca250c4e6c1d4a` from `eeefb701`; [evidence](https://github.com/suhas-sunder/rent-converter/blob/b1d91b7e45c9894fc1a2f05b76ca250c4e6c1d4a/ai-issues/RC-2026-12-28_W04_RELEASE_READY.md). Old head `2483d5f` superseded.
- R04 W13/W14: accepted `release/2027-01-04-w13-w14-integrated` @ `979aeb38687b2602f468dfe23f333ad9d002860e`, expected predecessor `b1d91b7`. [Exact evidence](https://github.com/suhas-sunder/rent-converter/blob/979aeb38687b2602f468dfe23f333ad9d002860e/ai-issues/RC-2027-01-04_W13_W14_READY.md). W14 requires W04.
- R05 W09/W10: regional work can be isolated; both have exact reviewed feature refs. Their patches contain no dependency on R04 features. Verify the precise ready candidate against its expected predecessor.
- R06 W11/W12: W11 uses W03's actual paydays. W12's example and accessibility scope can be isolated if W11 is incomplete. Neither is certified from the raw historical branch.
- R07/R08 P1 and R10–R14: roadmap scope, not an accepted implementation. No implementation-specific release refs found. R08 additionally requires full route mapping and protected-winner approval; R13 also requires feasibility/demand evidence.
- R09 W15/W16: membership in aggregate PR #18 is not authorization to promote that aggregate. Exact reviewed independent sources exist; reconcile and verify separately against the accepted predecessor. If considered for an earlier slot, ensure an authorized ready-only ref and do not move schedules silently.
- R15: review only.

The original eight W09–W16 exact review branches share staging parent `ea76372657068902c21e013eb8be9515212140e8`. Extract only the feature delta from that parent; the raw branches include old staging, private planning and shared code that is not meant for publication. The current release tracker and this record govern readiness; dates in the broader recovery roadmap are provisional until an exact release head is accepted.
