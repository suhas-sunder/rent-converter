# RC-031 — Next Long-Running Codex Execution: W05–W08 Product Maturity + W09–W16 Hosted Release Recovery

**Status:** READY TO EXECUTE; no code or production release completed by this planning document.
**Evidence date:** November 14, 2026. Read the latest live GitHub/Netlify state; this document must not replace runtime verification.
**Recommended model:** Sol High for architecture and release integration, Sol Medium for bounded implementation after contracts are fixed; discover available model names and limits at runtime.

## Facts now verified by the reviewer

- PR #2 urgent and #7 security are accepted as candidates, but main remains `50c4647e5a61f05e1aeb4db04f4918bbfb6c1c5a`, Netlify production deployment `6ad02cf4ac34d1b203b9b866`, no automatic production merge authorized.
- W01–W04 live in separately staged draft PRs #3–#6, not on main.
- **W09–W16 are implemented as eight real scoped draft PRs #10–#17**, all based on `codex/rc028-browser-acceptance`, with exact heads from the live GitHub PR descriptions. W09–W16 are NOT on main. W09–W16 are not "empty" or "missing" and should not be rebuilt.
- Review-only PR #18 / `codex/rc030-integration` @ `310823e75d466a64ce2fc26d8fac0210248ab69a` has complete aggregate evidence, source checkpoint `d10791aa6379bd455f7e74bab6d072f1f2973f1a`. Its report `ai-issues/RC-030_INTEGRATION_ACCEPTANCE.md` documents 236 tests, 72 browser gates, 13 focused tests, 8 native zoom checks, 8 PDFs and zero registry advisories. These are **local** checks on recorded candidate source, not hosted preview acceptance. Do not merge PR #18 to main.
- **W05–W08 have not been implemented**. Prior detailed assignment: `planning/2026-11-rc27-next-waves/ai-issues/RC-029_W05-W08_CODEX_EXECUTION.md`; old 2027 roadmap in `ai-issues/RENTCONVERTER_2027_RELEASE_PROGRAM.md`. Four W05–W08 substantive product-quality upgrades are needed before W09 publication.
- Netlify project `rent-converter` site ID `496cf76e-f5ec-4810-824e-723ef0f8b6e9` is readable via connected Netlify; its available connector exposes project/deploy inspection but no upload operation. In the Codex local workspace, attempted CLI deploy returned `Unauthorized: could not retrieve project`. Because PR #10–#18 base a staging branch, no normal Netlify preview was generated; GitHub status checks empty for W09 and PR #18. **Do not represent local browser tests or old RC-028 preview as hosted W09/W16 acceptance.**

## Non-negotiable action boundaries
- Do not modify, merge, push, rebase or force-push `main`, and do not deploy production. Main automatically triggers Netlify.
- Do not disable existing Netlify build policies, change site ownership, generate a billable separate site, publish AdSense, resubmit AdSense or turn on paid services. No secret/token in logs, commits or owner reports.
- Preserve all existing owner work: read `git status --short --branch`, worktree list, remotes and current branch heads; isolate in clean worktrees. Preserve untracked files and QA artifacts, do not reset unrelated work.
- All new implementation must be in separate `build/` and `release/2027-W0X-...` branches with small coherent commits, draft PRs, correct **staging base**. No automatic merge.
- Before touching ads, read `ai-issues/AD-PLACEHOLDER-SAFETY.md`; do not change protected ad placement/lifecycle without verified behavior and owner gate.
- Use 6-month GSC/Bing export summary RC-002 as historical snapshot; GSC Wizard unavailable. Do not invent current URL rankings. Preserve strong older converter pages `/biweekly-to-weekly-rent-converter`, `/weekly-to-monthly-rent-converter`, `/pcm-to-pw-calculator`; no blanket deindex/redirect/delisting.

## What to do, not only document

### Phase A: reconcile current implementation and package ancestry
- Fetch and diff `main`, `codex/rc028-browser-acceptance`, `codex/rc030-integration`, planning PR #9, prior draft PRs #2–#8 and W09–W16 PRs #10–#17.
- Verify W09–W16 were built on an accepted integration baseline that includes RC-028 urgent/security and W01–W04, but **not** W05–W08; record precise branch parents and any differences between saved PR body and real heads.
- Verify the union of all tests and common file integration; identify the **overlap risk** with `GeneratedPages.tsx`, `generatedRouteConfigs.ts`, `package.json`, navigation, `app/routes/home.tsx` and global print/focus CSS.
- Establish a *development only* integration base that preserves accepted earlier work and W09–W16 source as optional verification context, but keep W05–W08 independently shippable, never fold future work into earlier release PRs. Document release dependency DAG / order.

### Phase B: IMPLEMENT W05 user-task navigation
- Start from real screenshots, built HTML and user journeys, not solely route metadata.
- Improve homepage and navigation to help users quickly find meaningful tasks (Convert / Compare Listings / Budget / Plan Payments / Split / Lease & Move-In). Keep all existing 60 canonical pages reachable via transparent full tool directory / sitemap without an SEO-carpet footer dominating the first screen.
- Create actual responsive navigation/component adjustments; never reduce no-JS navigation, screen reader semantics, crawlable link paths or core calculator discoverability.
- Run real tasks on 360,390,768,1280,1440 plus native 200% zoom, keyboard and no-JS. Compare before/after click paths, mobile first usable conversion, navigation focus and visual hierarchy.
- No new generic "landing pages" or route inventory expansion.

### Phase C: IMPLEMENT W06 primary converter functional maturity
- Improve actual conversion usability: formats and ambiguity, clearer period selection (weekly vs fortnightly vs every 4 weeks vs monthly), result understanding, instant comparison of period equivalents when appropriate, copying/printing of actionable outputs, input errors and assumptions. Preserve exact arithmetic and historical protected defaults.
- Do NOT duplicate W01 listing comparison, W03 payday planner or W09 UK conventions. Existing warnings and copy should not proliferate.
- Implement behavior and real regression tests across all supported frequencies and currencies, huge valid input/rounding, invalid grouping, 365-day vs 364-day, 28-day vs monthly.
- Mobile tool completion should be easy and not buried by ad placeholders; if ad layout is a problem, document safe option against protected policy, no unsupported ad lifecycle implementation.

### Phase D: IMPLEMENT W07 distinct page-purpose and formula accuracy
- Use actual per-route inventory `ai-issues/RC-001_EVIDENCE_LEDGER.md` and six-month GSC/Bing RC-002 with known query truncation. Inspect 8–12 most overlapping template pages, their nearest intent siblings and real functions.
- Add true differentiated calculation/application functionality or clearer next-step task connections where justified; examples must be derived from calculator math and checked by data-driven tests.
- Identify any pages with no unique utility in an owner decision table, but DO NOT bulk noindex, delete, redirect or change canonical/robots/sitemap without owner approval. Investigate intent, current indexing/crawl and URL-level search data before structural changes.
- Differentiate concise explanations/verified examples. Do not pad word count, create fake expert claims or doorway pages.

### Phase E: IMPLEMENT W08 trust, presentation, accessibility and site quality
- Audit and improve truthful About/contact/methodology/privacy/cookies statements, no-JS/hydration fallbacks, saved-state usability, printer PDF layouts, 200% zoom, dynamic a11y announcements, mobile forms and focused content near tool first viewport.
- An AdSense "Low value content" rejection cannot be cured through an SEO checklist. Build an honest human route-value review against actual competing workflows and evidence, with no guarantees of approval.
- Preserve correct country/region claims, avoid false authority. No ad settings/account changes or AdSense resubmission.
- Fix concrete browser/print/accessibility issues, not just create a quality memo.

### Phase F: solve hosted-preview blockage without affecting production
1. Verify local Netlify CLI version, whether `netlify status` identifies expected account/site, `netlify sites:list` (read only) and existing project linkage; compare with Netlify project ID. Do **not** print or log access tokens, cookies, env var values. Distinguish missing CLI login vs wrong team vs wrong site vs insufficient deploy role vs session expiration; record only sanitized diagnosis.
2. If local authentication can be repaired through normal user-approved login, do so without changing Netlify site settings. Determine the current CLI syntax from installed help/docs; construct a **draft/non-production deploy only** of verified `build/client`, using explicit site ID, no prod flag, and then confirm returned immutable deploy ID and uploaded exact source artifact. Never use `--prod`.
3. If login requires owner interaction, stop ONLY that auth step and request concrete user action; keep building W05–W08 and run local browser/QA. Do not print secret tokens or assume connected MCP read ability grants CLI deploy ability.
4. Safe alternative: use the existing repo's GitHub->Netlify **deploy-preview pipeline** with a truly isolated preview-only DRAFT PR targeting a branch that is configured for deploy previews, potentially `main` if necessary, but **never merge**. Do this only after verifying preview isolation and scope; beware any PR targeting `main` will show cumulative unshipped dependencies. Prefer isolated tested release source and no unrelated W09+ content, and explicitly document entire diff / dependency chain. Do not change global deploy settings or create a billable site.
5. For W09–W16 future releases, after W05–W08 are accepted, assemble one independent weekly package against current approved dependencies, obtain immutable hosted preview and check exact SHA. Do not allow "local tests passed" to stand in for hosted acceptance.

### Phase G: QA and independent review
For each of W05..W08 and later any hostable W09..W16:
- Clean install, typecheck, full unit tests, build, 60 canonical prerendered pages, 112 redirect rules, canonical/sitemap/robots/404/JSON-LD/internal links, actual HTTP audit.
- Run Playwright/Chromium new and existing scripts, tested at 360/390/768/1280/1440, true 200% zoom, keyboard/focus/live status, aXe + manual contrast, actual CSV/ICS where affected, JavaScript disabled, delayed hydration, stored-state failure, and printed PDF text extraction + rendering. Log unresolved native print and actual screen-reader speech as manual only.
- Capture accepted and rejected consent network requests from previews; no unapproved analytics/ad beacon. Compare protected winners and existing W01–W16 behaviors with source to detect regressions; test overlapping GeneratedPages edits.
- Use independent skeptical code/UX/editorial reviewer. Fix valid findings; no delete-tests-to-pass, no hand-wavy aggregate certification. Include objective before/after task value and risk.
- Package W05..W08 on **four distinct real feature branches** with exact final SHA, draft PR, preview URL if available, acceptance and rollback. Don't create empty branches or combine all into a main PR.
- Maintain ledger/report in `ai-issues/RC-031_W05-W08_ACCEPTANCE.md` and `RC-031_INTEGRATION.md` under a dedicated staging/review branch. Distinguish implemented, locally accepted, hosted accepted, owner approved, published. Do not claim any stage without evidence.

## Long-running execution requirement
The **definition of done** is (1) four substantive implemented W05–W08 packages, (2) full local browser and HTTP acceptance with independent review, (3) hosted previews where permissions allow, else sanitized blocker with owner-required login step and code/tests still complete, (4) dependency-integrity plan and preferably tested integrated source alongside existing W09–W16, (5) reliable acceptance ledger and an owner-readable 10–15 minute manual review. Stop after true resource/context limits only, not after a report or first working component. If one workstream is blocked, continue independent implementation; don't take the shortest path. No production merge/push/deployment. No ads account modifications. No paid changes.
