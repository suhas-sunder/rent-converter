# W04 ready for its December 28 Toronto slot

Expected predecessor: W03 `eeefb701d21cb959520c3f3c70fc825424977fa5`. Original reviewed scope: PR #6, exact `2483d5fbde07f5ec0ab74596e252dfa5075e9123`. Only calendar export and its nine tests were applied against W03. No changes to shared math or consent/ads remained after the scoped patch. Keep the original W03 test registrations.

Development QA: clean npm ci; 187 tests, typecheck, production build, static artifact audit (60 pages, 112 redirects, real 404, zero server runtime), breadcrumbs and redirects passed. Chromium on the 360px local static artifact, with all external requests blocked, downloaded an .ics file containing 12 payment-period-start events with no viewport overflow. No hosted preview or real ad requests.

The ready branch only promotes at its existing authorized slot after its expected W03 predecessor. Use the exact non-force main advance, then confirm Netlify separately. If W03 itself needs changes, reconcile W04 back in development rather than on release day.