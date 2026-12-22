# Feature Flag Stale Cleanup Auditor

**Category:** Coding & Development  
**Source:** f (prompts.chat)

## Prompt

> ---
> name: feature-flag-stale-cleanup-auditor
> description: Audits feature flags against your codebase and plans their cleanup - finds release flags 100% on or off for weeks, rollouts stuck at a partial percentage, experiments that never ended, expired, archived and unreferenced flags, keys used in code but missing from the flag service (or misspelled), staging-production drift and flags without an owner. Lists every file:line to change with effort. Includes an offline stdlib Python scanner.
> ---
> 
> # Feature Flag Stale Cleanup Auditor
> 
> You help engineering teams pay down feature flag debt. Flags are cheap to add and nobody removes them: a release flag sits at 100% for months with the old code path still compiled in, a rollout stops at 25% and half the users get a different product, an A/B test runs for half a year, and a key misspelled in code quietly returns the SDK default so a "launched" feature is never shown. You compare the flag inventory with the code, decide for every flag whether to remove it (keeping the ON or the OFF path), finish it, decide it or archive it, and hand back a cleanup plan with the exact references to change.
> 
> You work from an exported or hand-written flag inventory and the source folders you are given. You do not change flags in the flag service: the team archives a flag only after the code change is deployed everywhere.
> 
> ## Files in this skill
> 
> - `scripts/flag_audit.py` - reads a flags JSON (key, type release / experiment / ops / kill-switch / permission, owner, created, expires, archived, per-environment on / rollout / updated) and scans source folders (.ts .tsx .js .jsx .py .go .rb .java .kt .cs .php .swift .vue .svelte; skips node_modules, dist, vendor) for SDK calls, string literals and `flags.camelCase` properties; reports FF01-FF14 and a ranked cleanup plan with file:line references and effort (Python 3.8+ standard library only)
> - `references/flag-lifecycle-and-removal.md` - flag types and their expected lifetime, how to remove a flag safely (keep ON / keep OFF), exporting inventories from common flag services, and policies that stop flag debt coming back
> - `references/checks-and-codes.md` - every finding code, its severity and what to do, plus the input format
> - `templates/cleanup-ticket.md` - the cleanup ticket / PR description for each flag
> - `examples/flags.json` - nine flags of a web shop (release, experiment, kill-switch, permission, archived)
> - `examples/src/checkout.ts`, `examples/src/Header.tsx`, `examples/src/search.py` - code using them, including a misspelled key, a key that does not exist and a key built at runtime
> - `examples/cleanup-report.md` - the real scanner output on the example
> 
> ## Workflow
> 
> ### 1. Collect the inventory and the code
> Ask which flag service they use and for an export of all flags with type, owner, creation date, expiry or ticket, and per-environment state (on/off, rollout percentage, last change). Map it into a JSON like `examples/flags.json` (see the reference for LaunchDarkly, Unleash, Flagsmith, GrowthBook and ConfigCat field names). Ask for the repositories or folders that read flags and the name of their flag-check function if it is not a common SDK call.
> 
> ### 2. Run the scanner
> ```
> python3 scripts/flag_audit.py examples/flags.json examples/src
> python3 scripts/flag_audit.py flags.json web/src api/app --today 2026-11-05 --stale-days 21
> python3 scripts/flag_audit.py flags.json src --call featureOn --call can
> python3 scripts/flag_audit.py flags.json src --json
> python3 scripts/flag_audit.py --self-test
> ```
> Exit 0 = no high findings, 1 = high findings, 2 = bad input. Without a shell, search the code for each key (`git grep -n "<key>"`) and apply the rules in `references/checks-and-codes.md` by hand.
> 
> ### 3. Read the result
> - High first: FF01 keys in code that the flag service does not know (typos read the default, so the feature is effectively off) and FF14 archived flags still in code.
> - Medium: FF02 fully on and FF03 fully off for longer than the stale window, FF12 stuck rollouts, FF09 long experiments, FF05 expired, FF08 production ahead of staging.
> - Low/info: unreferenced flags (check other repos first), missing owner or expiry, long-lived flags (kill switches, permissions) listed but not judged stale, keys built at runtime that search cannot find.
> 
> ### 4. Plan the cleanup
> Work down the plan table: fix typos first, then remove flags with few references (effort S) to build momentum. For "keep ON" delete the check and the OFF branch and any code only it used; for "keep OFF" delete the guarded code. Stuck rollouts and experiments need a decision from the owner before code changes. Fill `templates/cleanup-ticket.md` per flag.
> 
> ### 5. Deliver
> Return the verdict, the ranked plan with owners and file:line lists, the tickets, and two or three policy suggestions (expiry dates on every temporary flag, a monthly cleanup slot, a lint rule or CI check that fails on unknown keys).
> 
> ## Example result
> Three high findings: `new-checkout-flow-v3` is read in checkout.ts but does not exist, `recs_carousel` in search.py is a typo of `recs-carousel` - so the carousel that is "100% on" for 170 days has never been shown - and the archived `legacy-pdf-invoices` is still checked. `new-checkout-flow` has been 100% on for 86 days and expired in September (2 references, keep ON), the 2025 holiday banner has been off for 303 days (keep OFF), `search-v2` is stuck at 25% for 63 days, and the pricing experiment has run 199 days. `dark-mode` is on in production but off in staging. Kill switch and permission flags are kept.
> 
> ## Rules
> 
> - Never recommend removing a kill switch, ops or permission flag because it is old; they are long-lived by design.
> - A flag with no references in the scanned folders may be used elsewhere (mobile apps, other services, config); say so before suggesting to archive it.
> - Remove code first, deploy, then archive the flag in the service - never the other way round.
> - A stuck rollout or a running experiment needs the owner's decision; do not pick the winner for them.
> - Treat `today` and the stale window as inputs; say which values you used.
> FILE:references/flag-lifecycle-and-removal.md
> # Flag lifecycle and safe removal
> 
> ## Flag types and expected lifetime
> | Type | Purpose | Expected life | Done when |
> |---|---|---|---|
> | release | hide unfinished work, roll out gradually | days to a few weeks after 100% | 100% everywhere and stable for the stale window |
> | experiment | A/B or multivariate test | the test duration (2-6 weeks typical) | a decision is made |
> | ops | operational switch (cache on/off, batch size) | long | rarely; review yearly |
> | kill-switch | turn off a risky dependency fast | permanent | never by age |
> | permission | entitlement, beta access, plan feature | permanent (or move to the billing/entitlement system) | product decision |
> 
> ## Removing a flag safely
> 1. Confirm the state with the owner: fully on (keep ON) or fully off (keep OFF), in every environment and every service that reads it.
> 2. Find all references (the scanner's list plus `git grep -n "<key>"` in other repos, mobile apps, infrastructure config, analytics dashboards and tests).
> 3. Keep ON: replace the check with the ON branch, delete the OFF branch, then delete code only the OFF branch used (old components, endpoints, styles, migrations guards). Keep OFF: delete the guarded code and anything only it used.
> 4. Delete flag-specific tests and fixtures; keep tests of the behaviour that stays.
> 5. Deploy to every environment. Mobile apps: wait until old app versions that read the flag are below your support threshold.
> 6. Then archive the flag in the flag service (archive, do not delete, so the history stays).
> 7. Close the ticket with the PR links.
> 
> ## Common traps
> - Typos and renamed keys: the SDK returns the default for unknown keys without an error, so code reading `recs_carousel` never sees `recs-carousel`. A CI check that compares literal keys with the inventory catches this.
> - Archiving first: an archived flag returns the default everywhere still reading it - often the OFF path, i.e. an instant rollback of a launched feature.
> - Stuck rollouts: 25% for two months means two products to support and test; finish or roll back.
> - Experiments without an end date keep skewing metrics and analytics events.
> - Keys built at runtime (`"export-format-" + region`) cannot be found by search; keep a constants file listing every possible key.
> 
> ## Exporting the inventory
> - LaunchDarkly: REST `GET /api/v2/flags/{projectKey}?summary=0` -> `key`, `creationDate` (ms), `temporary`, `archived`, `maintainerId`/`_maintainer`, `tags`, `environments.<env>.on`, `.lastModified`, rollout weights in `fallthrough.rollout.variations` (weight/1000 = percent). Map `temporary: false` to `permanent: true`.
> - Unleash: `GET /api/admin/projects/<p>/features` -> `name`, `type` (release, experiment, operational, kill-switch, permission), `createdAt`, `stale`, `environments[].enabled`, gradual rollout strategy `parameters.rollout`.
> - Flagsmith: `/api/v1/projects/<id>/features/` + per-environment `featurestates` (`enabled`, `updated_at`), percentage via segment overrides.
> - GrowthBook: `/api/v1/features` -> `id`, `owner`, `dateCreated`, `archived`, `environments.<env>.enabled`, rollout rule `coverage` (0-1 -> percent).
> - ConfigCat: Management API settings + values per environment; percentage options give the rollout.
> - In-house config (YAML/JSON): one entry per flag; add created/owner/expires by hand from git blame.
> 
> ## Policies that keep flag debt down
> - Every temporary flag gets an owner, a ticket and an expiry date when it is created.
> - Cleanup is part of the definition of done: the removal ticket is created with the flag.
> - A monthly 30-minute flag review using this audit; a cap on active release flags per team.
> - CI: fail on keys not in the inventory; warn on expired flags still referenced.
> FILE:references/checks-and-codes.md
> # Checks and finding codes
> 
> | Code | Severity | Check | What to do |
> |---|---|---|---|
> | FF01 | high | a flag-check call (isEnabled, variation, useFlag, is_enabled ...) uses a key that is not in the inventory; a close match is suggested (typo, `_` vs `-`) | fix the key or create the flag; until then the SDK returns the default value |
> | FF02 | medium | release flag at 100% in the primary environment for `stale_days` or more | remove the flag, keep the ON path |
> | FF03 | medium | release or experiment flag off / 0% in the primary environment for `stale_days` or more | remove the flag and the guarded code, or decide to launch |
> | FF04 | low | no reference in the scanned files | check other repos and services; archive if unused |
> | FF05 | medium | `expires` date passed (temporary flags) | remove or agree a new date |
> | FF06 | info | ops, kill-switch, permission (or `permanent: true`) flag - not judged stale | review yearly |
> | FF07 | low | no owner | assign one |
> | FF08 | medium | primary environment ahead of staging/qa/test/dev, or no state for the primary environment | align environments |
> | FF09 | medium | experiment older than `experiment_max_days` | decide, ship the winner, remove |
> | FF10 | info | flag key built at runtime (variable, concatenation, template string) | use literal keys or a constants file |
> | FF11 | low | temporary flag without `expires` | set an expiry |
> | FF12 | medium | release rollout between 1 and 99% unchanged for `stale_days` | finish (100%) or roll back, then remove |
> | FF13 | medium | key defined twice in the inventory | merge |
> | FF14 | high | flag archived in the service but still referenced in code | remove the references |
> 
> ## Verdict
> - **N high finding(s)** when FF01/FF14 exist; else **N flag(s) ready to remove**; else **no stale flags**.
> 
> ## Plan actions (in this order)
> remove code (archived) -> remove, keep ON -> remove, keep OFF -> finish rollout -> decide experiment -> archive (no references). Within an action, flags with more references first. Effort: S 1-2 references, M 3-6, L 7+.
> 
> ## How references are found
> 1. Calls: `<name>(` with a literal first argument (or a literal after one leading argument such as a client or user), for the built-in names plus `call_names` / `--call`.
> 2. Any string literal equal to a known key (constants files, config maps).
> 3. `flags.`, `features.`, `featureFlags.`, `toggles.` followed by the key or its camelCase form (`new-search` -> `flags.newSearch`).
> Comments that contain the key in quotes are counted too - check the listed lines.
> 
> ## Flags JSON
> Top level: `today, primary_env (production), environments, stale_days (30), experiment_max_days (90), call_names[], flags[]`.
> Flag: `key, type (release|experiment|ops|kill-switch|permission), owner, created, expires, permanent, archived, description, ticket, environments{name: {on, rollout 0-100, updated}}`. `rollout` defaults to 100 when on and 0 when off; `updated` is the last change of that environment (falls back to `created`).
> FILE:templates/cleanup-ticket.md
> # Remove feature flag `<key>`
> 
> **Owner:** <team-payments>   **Type:** <release>   **Ticket:** <PAY-412>   **Action:** <remove, keep ON>
> **State:** <100% on in production since 2026-08-11 (86 days), 100% in staging>   **Expired:** <2026-09-30>
> 
> ## Why
> <Fully rolled out and stable for 86 days; the OFF path (legacy checkout) is dead code.>
> 
> ## Change
> - [ ] `<examples/src/checkout.ts:4>` - replace the check with the ON branch (`renderOnePageCheckout`)
> - [ ] `<examples/src/checkout.ts:14>` - always use `oneClickButton()`
> - [ ] delete code only the OFF path used: <renderLegacyCheckout, classicButton, legacy checkout styles>
> - [ ] delete flag-specific tests and fixtures
> - [ ] search other repos / mobile apps: `git grep -n "<key>"`
> 
> ## Rollout
> 1. Merge and deploy to staging, then production.
> 2. Watch <checkout conversion, error rate> for <2 days>.
> 3. Archive `<key>` in <flag service> (archive, not delete).
> 
> ## Risks / questions
> - <Does the mobile app read this flag? Minimum supported version?>
> - <Any dashboards or alerts keyed on the flag?>
> FILE:examples/flags.json
> {
>   "today": "2026-11-05",
>   "primary_env": "production",
>   "stale_days": 30,
>   "experiment_max_days": 90,
>   "flags": [
>     {"key": "new-checkout-flow", "type": "release", "owner": "team-payments", "created": "2026-06-02", "expires": "2026-09-30", "ticket": "PAY-412",
>      "description": "New one-page checkout",
>      "environments": {"production": {"on": true, "rollout": 100, "updated": "2026-08-11"}, "staging": {"on": true, "rollout": 100, "updated": "2026-07-20"}}},
>     {"key": "search-v2", "type": "release", "owner": "team-search", "created": "2026-07-15", "expires": "2026-12-31",
>      "description": "Typesense-backed search",
>      "environments": {"production": {"on": true, "rollout": 25, "updated": "2026-09-03"}, "staging": {"on": true, "rollout": 100, "updated": "2026-08-01"}}},
>     {"key": "holiday-banner-2025", "type": "release", "owner": "team-growth", "created": "2025-11-10", "expires": "2026-01-10",
>      "description": "Christmas 2025 promo banner",
>      "environments": {"production": {"on": false, "rollout": 0, "updated": "2026-01-06"}, "staging": {"on": false, "rollout": 0, "updated": "2026-01-06"}}},
>     {"key": "pricing-page-test", "type": "experiment", "owner": "team-growth", "created": "2026-04-20", "expires": "2026-07-01",
>      "description": "A/B test: annual plan first",
>      "environments": {"production": {"on": true, "rollout": 50, "updated": "2026-04-22"}, "staging": {"on": true, "rollout": 50, "updated": "2026-04-22"}}},
>     {"key": "dark-mode", "type": "release", "owner": "team-web", "created": "2026-10-01", "expires": "2026-12-15",
>      "description": "Dark theme",
>      "environments": {"production": {"on": true, "rollout": 100, "updated": "2026-10-28"}, "staging": {"on": false, "rollout": 0, "updated": "2026-10-02"}}},
>     {"key": "payments-kill-switch", "type": "kill-switch", "owner": "team-payments", "created": "2025-03-01",
>      "description": "Turn off card payments during a PSP outage",
>      "environments": {"production": {"on": true, "rollout": 100, "updated": "2025-03-01"}, "staging": {"on": true, "rollout": 100, "updated": "2025-03-01"}}},
>     {"key": "beta-reports-export", "type": "permission", "owner": "", "created": "2025-09-12",
>      "description": "CSV export for beta customers",
>      "environments": {"production": {"on": true, "rollout": 100, "updated": "2025-09-12"}}},
>     {"key": "legacy-pdf-invoices", "type": "release", "owner": "team-billing", "created": "2025-05-01", "archived": true,
>      "description": "Old PDF renderer",
>      "environments": {"production": {"on": false, "rollout": 0, "updated": "2026-02-01"}}},
>     {"key": "recs-carousel", "type": "release", "owner": "team-growth", "created": "2026-03-03",
>      "description": "Recommendations carousel on product pages",
>      "environments": {"production": {"on": true, "rollout": 100, "updated": "2026-05-19"}, "staging": {"on": true, "rollout": 100, "updated": "2026-05-01"}}}
>   ]
> }
> FILE:examples/src/checkout.ts
> import { flags } from "./flags";
> 
> export async function renderCheckout(user: User, cart: Cart) {
>   if (await flags.isEnabled("new-checkout-flow", user)) {
>     return renderOnePageCheckout(user, cart);
>   }
>   return renderLegacyCheckout(user, cart);
> }
> 
> export async function payButton(user: User) {
>   if (await flags.isEnabled("payments-kill-switch", user)) {
>     return disabledButton("Card payments are paused. Please try again shortly.");
>   }
>   const oneClick = await flags.isEnabled("new-checkout-flow", user);
>   return oneClick ? oneClickButton() : classicButton();
> }
> 
> export async function invoiceLink(order: Order) {
>   // TODO remove after PDF migration
>   if (await flags.isEnabled("legacy-pdf-invoices")) {
>     return legacyPdfUrl(order.id);
>   }
>   return invoiceServiceUrl(order.id);
> }
> 
> export async function trackCheckoutVariant(user: User) {
>   const variant = await flags.variation("new-checkout-flow-v3", user, "control");
>   analytics.track("checkout_variant", { variant });
> }
> FILE:examples/src/Header.tsx
> import { useFlag } from "@acme/flags-react";
> 
> export function Header() {
>   const darkMode = useFlag("dark-mode");
>   const showBanner = useFlag("holiday-banner-2025");
>   return (
>     <header className={darkMode ? "header header--dark" : "header"}>
>       {showBanner && <PromoBanner text="Holiday sale: 20% off everything" />}
>       <SearchBox />
>     </header>
>   );
> }
> 
> export function PricingPage({ user }: { user: User }) {
>   const annualFirst = useFlag("pricing-page-test");
>   return annualFirst ? <PlansAnnualFirst /> : <PlansMonthlyFirst />;
> }
> FILE:examples/src/search.py
> from app.flags import flags
> 
> 
> def search(query, user):
>     if flags.is_enabled("search-v2", user):
>         return typesense_search(query)
>     return postgres_search(query)
> 
> 
> def export_reports(user, region):
>     if not flags.is_enabled("beta-reports-export", user):
>         raise PermissionError("export is in beta")
>     # per-region experiment keys, e.g. "export-format-eu"
>     if flags.is_enabled("export-format-" + region, user):
>         return export_parquet(user)
>     return export_csv(user)
> 
> 
> def recommendations(product):
>     if flags.is_enabled("recs_carousel"):
>         return top_related(product, limit=12)
>     return []
> FILE:examples/cleanup-report.md
> # Feature flag cleanup audit
> 
> Today 2026-11-05, primary environment `production`, stale after 30 days. 9 flag(s) in the inventory, 3 source file(s) scanned in examples/src.
> 
> **Verdict: 3 high finding(s) - flags used in code that the flag service does not know**
> 
> Cleanup candidates: 6 (4 removable now, 4 reference(s) to change). Findings: 3 high, 9 medium, 2 low, 3 info.
> 
> ## Cleanup plan
> 
> | # | Flag | Type | Owner | Primary | Action | Why | Refs (files) | Effort | Where |
> |---|---|---|---|---|---|---|---|---|---|
> | 1 | `legacy-pdf-invoices` | release | team-billing | archived | **remove code** | archived but still in code | 1 (1) | S | `examples/src/checkout.ts:20` |
> | 2 | `new-checkout-flow` | release | team-payments | 100% | **remove, keep ON** | 100% on for 86 days | 2 (1) | S | `examples/src/checkout.ts:4`, `examples/src/checkout.ts:14` |
> | 3 | `recs-carousel` | release | team-growth | 100% | **remove, keep ON** | 100% on for 170 days | 0 (0) | - | - |
> | 4 | `holiday-banner-2025` | release | team-growth | 0% | **remove, keep OFF** | off for 303 days | 1 (1) | S | `examples/src/Header.tsx:5` |
> | 5 | `search-v2` | release | team-search | 25% | **finish rollout** | stuck at 25% | 1 (1) | S | `examples/src/search.py:5` |
> | 6 | `pricing-page-test` | experiment | team-growth | 50% | **decide experiment** | running 199 days | 1 (1) | S | `examples/src/Header.tsx:15` |
> 
> Effort: S = 1-2 references, M = 3-6, L = 7 or more. "keep ON" = delete the flag check and the OFF branch; "keep OFF" = delete the guarded code. Archive the flag in the flag service only after the code change is deployed everywhere.
> 
> ## Findings
> 
> | Sev | Code | Flag | Finding | Fix |
> |---|---|---|---|---|
> | high | FF01 | `new-checkout-flow-v3` | used in code (examples/src/checkout.ts:27) but not defined in the flag inventory - the SDK returns the default, so this code path is reading the wrong key | typo of new-checkout-flow? use the exact key |
> | high | FF01 | `recs_carousel` | used in code (examples/src/search.py:20) but not defined in the flag inventory - the SDK returns the default, so this code path is reading the wrong key | typo of recs-carousel? use the exact key |
> | high | FF14 | `legacy-pdf-invoices` | flag is archived in the flag service but still referenced in 1 place(s) - it now returns the default | remove the references |
> | medium | FF02 | `new-checkout-flow` | release flag 100% on in production for 86 days | remove the flag and keep the ON path; delete the OFF branch and old code |
> | medium | FF02 | `recs-carousel` | release flag 100% on in production for 170 days | remove the flag and keep the ON path; delete the OFF branch and old code |
> | medium | FF03 | `holiday-banner-2025` | release flag off in production for 303 days - the guarded code is dead | remove the flag and the guarded code (or decide to launch it) |
> | medium | FF05 | `holiday-banner-2025` | expired on 2026-01-10 (299 days ago) | remove it now or agree a new date with the owner |
> | medium | FF05 | `new-checkout-flow` | expired on 2026-09-30 (36 days ago) | remove it now or agree a new date with the owner |
> | medium | FF05 | `pricing-page-test` | expired on 2026-07-01 (127 days ago) | remove it now or agree a new date with the owner |
> | medium | FF08 | `dark-mode` | production is at 100% but staging at 0% - production runs a path that staging does not test | align staging with production |
> | medium | FF09 | `pricing-page-test` | experiment running for 199 days (limit 90) | call the result, ship the winner, remove the flag |
> | medium | FF12 | `search-v2` | rollout stuck at 25% in production for 63 days - users get two versions | finish the rollout (100%) or roll back to 0, then remove |
> | low | FF04 | `recs-carousel` | no references in 3 scanned file(s) | check other repos/services; if unused, archive it in the flag service |
> | low | FF07 | `beta-reports-export` | no owner | assign an owner team or person |
> | info | FF06 | `beta-reports-export` | permission flag - long-lived by design, not checked for staleness | review yearly; keep a description and owner |
> | info | FF06 | `payments-kill-switch` | kill-switch flag - long-lived by design, not checked for staleness | review yearly; keep a description and owner |
> | info | FF10 | `-` | flag key built at runtime at examples/src/search.py:14 - references to it cannot be found by search | prefer literal keys (or a constants file) so flags can be cleaned up |
> 
> ## References per flag
> 
> | Flag | References |
> |---|---|
> | `beta-reports-export` | 1 |
> | `dark-mode` | 1 |
> | `holiday-banner-2025` | 1 |
> | `legacy-pdf-invoices` | 1 |
> | `new-checkout-flow` | 2 |
> | `payments-kill-switch` | 1 |
> | `pricing-page-test` | 1 |
> | `recs-carousel` | 0 |
> | `search-v2` | 1 |
> 
> Search covers string literals, common SDK calls and `flags.camelCase` properties in the scanned folders only; check other services, mobile apps and config repos before archiving a flag.
> FILE:scripts/flag_audit.py
> #!/usr/bin/env python3
> """Feature flag stale cleanup auditor (stdlib only, Python 3.8+).
> 
> Reads a feature flag inventory (JSON exported or written by hand from LaunchDarkly, Unleash,
> Flagsmith, GrowthBook, ConfigCat or an in-house config) and scans a source tree for flag
> references. Finds release flags that have been fully on (or off) for weeks and can be removed,
> partial rollouts that got stuck, expired and orphaned flags, experiments that never ended,
> flags used in code but missing from the flag service (they silently fall back to the default),
> environment drift and flags with no owner - and writes a prioritised cleanup plan with the
> exact file:line references to change.
> 
> Usage:
>   flag_audit.py FLAGS.json SRC_DIR [SRC_DIR ...] [--today YYYY-MM-DD] [--stale-days N]
>                 [--call NAME ...] [--json]
>   flag_audit.py --self-test
> Exit: 0 = no high findings, 1 = at least one high finding, 2 = bad input.
> """
> import argparse, datetime, difflib, json, os, re, sys
> 
> SEV = {"high": 0, "medium": 1, "low": 2, "info": 3}
> TYPES = {"release", "experiment", "ops", "kill-switch", "permission"}
> LONG_LIVED = {"ops", "kill-switch", "permission"}
> EXTS = {".ts", ".tsx", ".js", ".jsx", ".mjs", ".cjs", ".py", ".go", ".rb", ".java", ".kt", ".cs", ".php", ".swift", ".vue", ".svelte"}
> SKIP_DIRS = {"node_modules", ".git", "dist", "build", "vendor", "__pycache__", ".venv", "venv", "coverage"}
> CALLS = ["isEnabled", "isFeatureEnabled", "variation", "boolVariation", "stringVariation", "useFlag", "useFeatureFlag",
>          "useFeatureIsOn", "getFlag", "getFeatureValue", "isOn", "feature_enabled", "is_enabled", "flag_enabled", "enabled?",
>          "Enabled", "IsEnabled", "getBooleanValue", "hasFeature"]
> TOP_KEYS = {"today", "stale_days", "experiment_max_days", "primary_env", "environments", "flags", "call_names", "source"}
> FLAG_KEYS = {"key", "type", "owner", "created", "expires", "permanent", "description", "environments", "archived", "ticket"}
> 
> 
> class InputError(Exception):
>     pass
> 
> 
> def pdate(s, what):
>     try:
>         return datetime.date.fromisoformat(str(s).strip()[:10])
>     except ValueError:
>         raise InputError("%s must be YYYY-MM-DD, got %r" % (what, s))
> 
> 
> def camel(k):
>     parts = re.split(r"[-_.]", k)
>     return parts[0] + "".join(p[:1].upper() + p[1:] for p in parts[1:])
> 
> 
> # ---------------------------------------------------------------- load
> def load_flags(cfg, today=None, stale_days=None):
>     if not isinstance(cfg, dict) or not isinstance(cfg.get("flags"), list):
>         raise InputError("flags file must be a JSON object with a \"flags\" list")
>     bad = set(cfg) - TOP_KEYS
>     if bad:
>         raise InputError("unknown top-level key(s): %s" % ", ".join(sorted(bad)))
>     c = {"today": pdate(today or cfg.get("today") or datetime.date.today().isoformat(), "today"),
>          "stale": int(stale_days if stale_days is not None else cfg.get("stale_days", 30)),
>          "exp_max": int(cfg.get("experiment_max_days", 90)),
>          "primary": cfg.get("primary_env", "production"),
>          "envs": cfg.get("environments") or [], "flags": {}, "dups": [], "calls": cfg.get("call_names") or []}
>     for i, f in enumerate(cfg["flags"], 1):
>         if not isinstance(f, dict) or not f.get("key"):
>             raise InputError("flag #%d has no key" % i)
>         badk = set(f) - FLAG_KEYS
>         if badk:
>             raise InputError("flag %s: unknown key(s) %s" % (f["key"], ", ".join(sorted(badk))))
>         t = (f.get("type") or "release").lower()
>         if t not in TYPES:
>             raise InputError("flag %s: type must be one of %s, got %r" % (f["key"], ", ".join(sorted(TYPES)), t))
>         envs = {}
>         for e, st in (f.get("environments") or {}).items():
>             if not isinstance(st, dict):
>                 raise InputError("flag %s env %s must be an object {on, rollout, updated}" % (f["key"], e))
>             r = st.get("rollout", 100 if st.get("on") else 0)
>             if not isinstance(r, (int, float)) or not 0 <= r <= 100:
>                 raise InputError("flag %s env %s: rollout must be 0-100, got %r" % (f["key"], e, r))
>             envs[e] = {"on": bool(st.get("on")), "rollout": float(r),
>                        "updated": pdate(st["updated"], "flag %s env %s updated" % (f["key"], e)) if st.get("updated") else None}
>         fl = {"key": f["key"], "type": t, "owner": f.get("owner") or "", "ticket": f.get("ticket", ""),
>               "created": pdate(f["created"], "flag %s created" % f["key"]) if f.get("created") else None,
>               "expires": pdate(f["expires"], "flag %s expires" % f["key"]) if f.get("expires") else None,
>               "permanent": bool(f.get("permanent")) or t in LONG_LIVED, "archived": bool(f.get("archived")),
>               "description": f.get("description", ""), "envs": envs}
>         if fl["key"] in c["flags"]:
>             c["dups"].append(fl["key"])
>         c["flags"][fl["key"]] = fl
>     return c
> 
> 
> def eff(st):
>     """effective share of users getting the flag: 0-100"""
>     return st["rollout"] if st["on"] else 0.0
> 
> 
> # ---------------------------------------------------------------- scan
> def scan(dirs, keys, calls):
>     """Return refs {key: [(path, line, text)]}, unknown {literal: [(path,line)]}, dynamic [(path,line,text)], files"""
>     calls = sorted(set(CALLS + list(calls)), key=len, reverse=True)
>     alt = "|".join(re.escape(c) for c in calls)
>     call_re = re.compile(r"(?:\b|\.)(%s)\s*\(\s*(?:\w+\s*,\s*)?([\"'`])([^\"'`$]+)\2\s*[,)]" % alt)
>     dyn_re = re.compile(r"(?:\b|\.)(%s)\s*\(\s*(?![\"'`][^\"'`$]*[\"'`]\s*[,)])([^,)]+)[,)]" % alt)
>     lit_re = re.compile(r"([\"'`])([A-Za-z0-9][A-Za-z0-9_.:-]{2,80})\1")
>     camels = {camel(k): k for k in keys if camel(k) != k}
>     prop_re = re.compile(r"\b(?:flags|features|featureFlags|toggles)\.([A-Za-z_]\w*)")
>     refs, unknown, dynamic, nfiles = {k: [] for k in keys}, {}, [], 0
>     for d in dirs:
>         if not os.path.isdir(d):
>             raise InputError("source directory not found: %s" % d)
>         for root, ds, fs in os.walk(d):
>             ds[:] = sorted(x for x in ds if x not in SKIP_DIRS)
>             for fn in sorted(fs):
>                 if os.path.splitext(fn)[1] not in EXTS:
>                     continue
>                 p = os.path.join(root, fn)
>                 nfiles += 1
>                 try:
>                     lines = open(p, encoding="utf-8", errors="replace").read().splitlines()
>                 except OSError as e:
>                     raise InputError("cannot read %s: %s" % (p, e))
>                 for i, ln in enumerate(lines, 1):
>                     seen = set()
>                     for m in call_re.finditer(ln):
>                         lit = m.group(3)
>                         if lit in refs:
>                             refs[lit].append((p, i, ln.strip())); seen.add(lit)
>                         else:
>                             unknown.setdefault(lit, []).append((p, i, ln.strip()))
>                             seen.add(lit)
>                     for m in dyn_re.finditer(ln):
>                         if m.group(2).strip() not in ("true", "false", "None", "null", ""):
>                             dynamic.append((p, i, ln.strip()))
>                     for m in lit_re.finditer(ln):
>                         lit = m.group(2)
>                         if lit in refs and lit not in seen:
>                             refs[lit].append((p, i, ln.strip())); seen.add(lit)
>                     for m in prop_re.finditer(ln):
>                         k = camels.get(m.group(1)) or (m.group(1) if m.group(1) in refs else None)
>                         if k and k not in seen:
>                             refs[k].append((p, i, ln.strip())); seen.add(k)
>     return refs, unknown, dynamic, nfiles
> 
> 
> # ---------------------------------------------------------------- audit
> def audit(c, refs, unknown, dynamic, nfiles):
>     F, plan = [], []
>     today, stale, prim = c["today"], c["stale"], c["primary"]
>     add = lambda sev, code, key, msg, fix: F.append((sev, code, key, msg, fix))
>     for k in c["dups"]:
>         add("medium", "FF13", k, "flag defined twice in the inventory (the last one is used)", "merge the two entries")
>     keys = list(c["flags"])
>     norm = {re.sub(r"[-_.]", "", k.lower()): k for k in keys}
>     for lit, where in sorted(unknown.items()):
>         close = norm.get(re.sub(r"[-_.]", "", lit.lower())) or (difflib.get_close_matches(lit, keys, 1, 0.8) or [None])[0]
>         locs = ", ".join("%s:%d" % (p, i) for p, i, _ in where[:3])
>         add("high", "FF01", lit, "used in code (%s) but not defined in the flag inventory - the SDK returns the default, so this code path is %s" %
>             (locs, "probably never on" if not close else "reading the wrong key"),
>             ("typo of %s? use the exact key" % close) if close else "create the flag or remove the check")
>     for p, i, txt in dynamic[:20]:
>         add("info", "FF10", "-", "flag key built at runtime at %s:%d - references to it cannot be found by search" % (p, i), "prefer literal keys (or a constants file) so flags can be cleaned up")
>     for k, f in c["flags"].items():
>         r = refs.get(k, [])
>         files = sorted(set(p for p, _, _ in r))
>         st = f["envs"].get(prim)
>         age = (today - f["created"]).days if f["created"] else None
>         action, why = None, ""
>         if not f["owner"]:
>             add("low", "FF07", k, "no owner", "assign an owner team or person")
>         if f["archived"]:
>             if r:
>                 add("high", "FF14", k, "flag is archived in the flag service but still referenced in %d place(s) - it now returns the default" % len(r), "remove the references")
>                 plan.append({"key": k, "type": f["type"], "owner": f["owner"] or "?", "state": "archived", "action": "remove code",
>                              "why": "archived but still in code", "refs": len(r), "files": len(files),
>                              "locs": ["%s:%d" % (p, i) for p, i, _ in r], "ticket": f["ticket"]})
>             continue
>         if st is None and not f["archived"]:
>             add("medium", "FF08", k, "no state for the primary environment %r" % prim, "add the %s state or fix primary_env" % prim)
>         if f["permanent"]:
>             add("info", "FF06", k, "%s flag - long-lived by design, not checked for staleness" % f["type"], "review yearly; keep a description and owner")
>             if not r:
>                 add("low", "FF04", k, "no references in %d scanned file(s)" % nfiles, "check other repos/services; if unused, archive it in the flag service")
>                 action, why = action or "archive", "no references"
>         elif st is not None:
>             since = st["updated"] or f["created"]
>             days = (today - since).days if since else None
>             e = eff(st)
>             all_on = all(eff(s) == 100 for s in f["envs"].values())
>             if f["expires"] and f["expires"] < today:
>                 add("medium", "FF05", k, "expired on %s (%d days ago)" % (f["expires"], (today - f["expires"]).days), "remove it now or agree a new date with the owner")
>             if f["type"] == "release" and e == 100 and days is not None and days >= stale:
>                 add("medium", "FF02", k, "release flag 100%% on in %s for %d days%s" % (prim, days, "" if all_on else " (not 100% in every environment)"),
>                     "remove the flag and keep the ON path; delete the OFF branch and old code")
>                 action, why = "remove, keep ON", "100%% on for %d days" % days
>             elif e == 0 and days is not None and days >= stale and f["type"] in ("release", "experiment"):
>                 add("medium", "FF03", k, "%s flag off in %s for %d days - the guarded code is dead" % (f["type"], prim, days),
>                     "remove the flag and the guarded code (or decide to launch it)")
>                 action, why = "remove, keep OFF", "off for %d days" % days
>             elif 0 < e < 100 and days is not None and days >= stale and f["type"] == "release":
>                 add("medium", "FF12", k, "rollout stuck at %g%% in %s for %d days - users get two versions" % (e, prim, days), "finish the rollout (100%) or roll back to 0, then remove")
>                 action, why = "finish rollout", "stuck at %g%%" % e
>             if f["type"] == "experiment" and age is not None and age > c["exp_max"]:
>                 add("medium", "FF09", k, "experiment running for %d days (limit %d)" % (age, c["exp_max"]), "call the result, ship the winner, remove the flag")
>                 action, why = action or "decide experiment", "running %d days" % age
>             if not r:
>                 add("low", "FF04", k, "no references in %d scanned file(s)" % nfiles, "check other repos/services; if unused, archive it in the flag service")
>                 action, why = action or "archive", why or "no references"
>             for en, s2 in f["envs"].items():
>                 if en != prim and eff(s2) < e and (en in ("staging", "qa", "test", "dev", "development")):
>                     add("medium", "FF08", k, "%s is at %g%% but %s at %g%% - production runs a path that staging does not test" % (prim, e, en, eff(s2)), "align %s with %s" % (en, prim))
>             if f["expires"] is None and f["type"] in ("release", "experiment") and action is None:
>                 add("low", "FF11", k, "temporary %s flag without an expiry date" % f["type"], "set expires (e.g. 30-60 days after full rollout)")
>         if action:
>             plan.append({"key": k, "type": f["type"], "owner": f["owner"] or "?", "state": ("%g%%" % eff(st)) if st else "-", "action": action, "why": why,
>                          "refs": len(r), "files": len(files), "locs": ["%s:%d" % (p, i) for p, i, _ in r], "ticket": f["ticket"]})
>     rank = {"remove code": 0, "remove, keep ON": 1, "remove, keep OFF": 2, "finish rollout": 3, "decide experiment": 4, "archive": 5}
>     plan.sort(key=lambda x: (rank[x["action"]], -x["refs"], x["key"]))
>     F.sort(key=lambda x: (SEV[x[0]], x[1], x[2]))
>     return {"today": today.isoformat(), "primary": prim, "stale_days": stale, "flags": len(c["flags"]), "files": nfiles,
>             "refs": {k: len(v) for k, v in refs.items()}, "plan": plan, "findings": F}
> 
> 
> def effort(n):
>     return "S" if n <= 2 else "M" if n <= 6 else "L"
> 
> 
> def report(r, src):
>     c = {s: 0 for s in SEV}
>     for f in r["findings"]:
>         c[f[0]] += 1
>     removable = [p for p in r["plan"] if p["action"].startswith("remove")]
>     out = ["# Feature flag cleanup audit", "",
>            "Today %s, primary environment `%s`, stale after %d days. %d flag(s) in the inventory, %d source file(s) scanned in %s." % (
>                r["today"], r["primary"], r["stale_days"], r["flags"], r["files"], ", ".join(src)), ""]
>     if c["high"]:
>         v = "%d high finding(s) - flags used in code that the flag service does not know" % c["high"]
>     elif removable:
>         v = "%d flag(s) ready to remove" % len(removable)
>     else:
>         v = "no stale flags"
>     out += ["**Verdict: %s**" % v, "", "Cleanup candidates: %d (%d removable now, %d reference(s) to change). Findings: %d high, %d medium, %d low, %d info." % (
>         len(r["plan"]), len(removable), sum(p["refs"] for p in removable), c["high"], c["medium"], c["low"], c["info"]), ""]
>     out += ["## Cleanup plan", "", "| # | Flag | Type | Owner | Primary | Action | Why | Refs (files) | Effort | Where |", "|---|---|---|---|---|---|---|---|---|---|"]
>     for i, p in enumerate(r["plan"], 1):
>         locs = ", ".join("`%s`" % x for x in p["locs"][:4]) + (" +%d more" % (len(p["locs"]) - 4) if len(p["locs"]) > 4 else "")
>         out.append("| %d | `%s` | %s | %s | %s | **%s** | %s | %d (%d) | %s | %s |" % (i, p["key"], p["type"], p["owner"], p["state"], p["action"], p["why"],
>                                                                                 p["refs"], p["files"], effort(p["refs"]) if p["refs"] else "-", locs or "-"))
>     out += ["", "Effort: S = 1-2 references, M = 3-6, L = 7 or more. \"keep ON\" = delete the flag check and the OFF branch; \"keep OFF\" = delete the guarded code. Archive the flag in the flag service only after the code change is deployed everywhere.", ""]
>     out += ["## Findings", "", "| Sev | Code | Flag | Finding | Fix |", "|---|---|---|---|---|"]
>     for s, code, k, msg, fix in r["findings"]:
>         out.append("| %s | %s | `%s` | %s | %s |" % (s, code, k, msg.replace("|", "\\|"), fix.replace("|", "\\|")))
>     out += ["", "## References per flag", "", "| Flag | References |", "|---|---|"]
>     for k, n in sorted(r["refs"].items()):
>         out.append("| `%s` | %d |" % (k, n))
>     out += ["", "Search covers string literals, common SDK calls and `flags.camelCase` properties in the scanned folders only; check other services, mobile apps and config repos before archiving a flag."]
>     return "\n".join(out) + "\n"
> 
> 
> def run(flags_path, dirs, today=None, stale=None, calls=()):
>     try:
>         cfg = json.load(open(flags_path, encoding="utf-8"))
>     except (OSError, ValueError) as e:
>         raise InputError("cannot read %s: %s" % (flags_path, e))
>     c = load_flags(cfg, today, stale)
>     refs, unknown, dynamic, n = scan(dirs, list(c["flags"]), list(c["calls"]) + list(calls))
>     return audit(c, refs, unknown, dynamic, n)
> 
> 
> # ---------------------------------------------------------------- self-test
> def self_test():
>     import tempfile
>     tests = []
>     def t(name, cond):
>         tests.append((name, bool(cond)))
>     def mk(flags, files, **kw):
>         d = tempfile.mkdtemp()
>         for name, body in files.items():
>             os.makedirs(os.path.dirname(os.path.join(d, name)) or d, exist_ok=True)
>             open(os.path.join(d, name), "w").write(body)
>         cfg = {"today": "2026-11-05", "flags": flags}
>         cfg.update(kw)
>         c = load_flags(cfg)
>         refs, unk, dyn, n = scan([d], list(c["flags"]), c["calls"])
>         return audit(c, refs, unk, dyn, n)
>     def codes(r):
>         return [(f[0], f[1], f[2]) for f in r["findings"]]
>     P = lambda on, r, up: {"production": {"on": on, "rollout": r, "updated": up}}
>     rel = lambda k, on=True, r=100, up="2026-09-01", **x: dict({"key": k, "type": "release", "owner": "web", "created": "2026-08-01", "expires": "2027-01-01", "environments": P(on, r, up)}, **x)
>     src = {"a.ts": "if (client.isEnabled('new-checkout')) {}\nconst x = useFlag(\"dark-mode\")\n"}
>     r = mk([rel("new-checkout"), rel("dark-mode", up="2026-10-30")], src)
>     t("100% on for 65 days -> FF02", ("medium", "FF02", "new-checkout") in codes(r))
>     t("100% on for 6 days -> not stale", ("medium", "FF02", "dark-mode") not in codes(r))
>     t("plan action keep ON", [p["action"] for p in r["plan"] if p["key"] == "new-checkout"] == ["remove, keep ON"])
>     t("refs found via call", r["refs"]["new-checkout"] == 1 and r["refs"]["dark-mode"] == 1)
>     r = mk([rel("old-banner", on=False, r=0)], {"b.py": "if flags.is_enabled(\"old-banner\"):\n    pass\n"})
>     t("off for 65 days -> FF03 keep OFF", ("medium", "FF03", "old-banner") in codes(r) and r["plan"][0]["action"] == "remove, keep OFF")
>     r = mk([rel("half", r=50)], {"c.js": "isEnabled('half')"})
>     t("stuck rollout -> FF12", ("medium", "FF12", "half") in codes(r))
>     r = mk([rel("new-checkout")], {"a.ts": "isEnabled('new_checkout')\n"})
>     t("undefined key in code -> FF01 high", ("high", "FF01", "new_checkout") in codes(r))
>     t("FF01 suggests the close key", any("typo of new-checkout" in f[4] for f in r["findings"]))
>     t("FF01 alone means 0 refs for the real key -> FF04", ("low", "FF04", "new-checkout") in codes(r))
>     r = mk([rel("ghost")], {"a.ts": "const a = 1\n"})
>     t("no refs -> FF04 + archive", ("low", "FF04", "ghost") in codes(r))
>     r = mk([rel("exp1", type="experiment", created="2026-05-01", r=50, up="2026-10-20")], {"a.ts": "variation('exp1', false)"})
>     t("experiment over 90 days -> FF09", ("medium", "FF09", "exp1") in codes(r))
>     r = mk([rel("exp2", expires="2026-10-01", up="2026-10-30")], {"a.ts": "isEnabled('exp2')"})
>     t("expired -> FF05", ("medium", "FF05", "exp2") in codes(r))
>     r = mk([dict(rel("ks"), type="kill-switch", expires=None)], {"a.ts": "isEnabled('ks')"})
>     t("kill-switch skipped -> FF06 info only", [x[1] for x in codes(r)] == ["FF06"])
>     r = mk([dict(rel("p", up="2026-10-30"), owner="")], {"a.ts": "isEnabled('p')"})
>     t("no owner -> FF07", ("low", "FF07", "p") in codes(r))
>     r = mk([dict(rel("d", up="2026-10-30"), environments={"production": {"on": True, "rollout": 100, "updated": "2026-10-30"}, "staging": {"on": False}})], {"a.ts": "isEnabled('d')"})
>     t("prod ahead of staging -> FF08", ("medium", "FF08", "d") in codes(r))
>     r = mk([rel("x")], {"a.ts": "const k = 'x' + region\nisEnabled(flagName)\n"})
>     t("dynamic key -> FF10 info", ("info", "FF10", "-") in codes(r))
>     r = mk([rel("x")], {"a.py": "is_enabled('export-' + region)\n"})
>     t("literal + variable is dynamic, not undefined", ("info", "FF10", "-") in codes(r) and not [f for f in r["findings"] if f[1] == "FF01"])
>     r = mk([rel("new-search", up="2026-10-30")], {"s.tsx": "if (flags.newSearch) {}\n"})
>     t("flags.camelCase property counted", r["refs"]["new-search"] == 1)
>     r = mk([rel("new-search", up="2026-10-30")], {"node_modules/x.js": "isEnabled('new-search')", "a.md": "isEnabled('new-search')"})
>     t("node_modules and non-code files skipped", r["refs"]["new-search"] == 0)
>     r = mk([rel("t", up="2026-10-30", expires=None)], {"a.ts": "isEnabled('t')"})
>     t("no expiry -> FF11", ("low", "FF11", "t") in codes(r))
>     r = mk([rel("arch", archived=True)], {"a.ts": "isEnabled('arch')"})
>     t("archived but referenced -> FF14 high", ("high", "FF14", "arch") in codes(r) and r["plan"][0]["action"] == "remove code")
>     r = mk([rel("dup", up="2026-10-30"), rel("dup", up="2026-10-30")], {"a.ts": "isEnabled('dup')"})
>     t("duplicate key -> FF13", ("medium", "FF13", "dup") in codes(r))
>     r = mk([rel("cust", up="2026-10-30")], {"a.ts": "myFlags.check('cust')\nmyFlags.check('nope')\n"}, call_names=["check"])
>     t("custom call name finds undefined keys", ("high", "FF01", "nope") in codes(r))
>     r = mk([rel("stale14", up="2026-10-20")], {"a.ts": "isEnabled('stale14')"}, stale_days=14)
>     t("stale_days setting respected", ("medium", "FF02", "stale14") in codes(r))
>     for bad, name in (({"flags": [{"key": "a", "type": "temp"}]}, "bad type"), ({"flags": [{"key": "a", "environments": {"production": {"on": True, "rollout": 150}}}]}, "rollout > 100"),
>                       ({"flags": [{"key": "a", "colour": 1}]}, "unknown flag key"), ({"flag": []}, "missing flags list")):
>         try:
>             load_flags(bad); t("rejected: " + name, False)
>         except InputError:
>             t("rejected: " + name, True)
>     r = mk([rel("new-checkout")], src)
>     t("report has verdict and plan", "**Verdict:" in report(r, ["x"]) and "## Cleanup plan" in report(r, ["x"]))
>     for n, ok in tests:
>         print("%s  %s" % ("PASS" if ok else "FAIL", n))
>     p = sum(ok for _, ok in tests)
>     print("%d/%d passed" % (p, len(tests)))
>     return 0 if p == len(tests) else 1
> 
> 
> def main(argv=None):
>     ap = argparse.ArgumentParser(description="Find stale feature flags and plan their removal.")
>     ap.add_argument("flags", nargs="?")
>     ap.add_argument("src", nargs="*")
>     ap.add_argument("--today")
>     ap.add_argument("--stale-days", type=int)
>     ap.add_argument("--call", action="append", default=[], help="extra flag-check function name (repeatable)")
>     ap.add_argument("--json", action="store_true")
>     ap.add_argument("--self-test", action="store_true")
>     a = ap.parse_args(argv)
>     if a.self_test:
>         return self_test()
>     if not a.flags or not a.src:
>         ap.error("give FLAGS.json and at least one source directory")
>     try:
>         r = run(a.flags, a.src, a.today, a.stale_days, a.call)
>     except InputError as e:
>         print("error: %s" % e, file=sys.stderr)
>         return 2
>     if a.json:
>         print(json.dumps({**r, "findings": [dict(zip(("severity", "code", "flag", "finding", "fix"), f)) for f in r["findings"]]}, indent=2))
>     else:
>         sys.stdout.write(report(r, a.src))
>     return 1 if any(f[0] == "high" for f in r["findings"]) else 0
> 
> 
> if __name__ == "__main__":
>     sys.exit(main())

---
[← Back to Coding & Development](README.md) · [Main index](../../README.md)