# AGENTS.md

## Project context and authority

Read the current README, relevant Issue/PR, implementation, tests and applicable local instructions before working. Treat GitHub as the source of truth. For iOS, preserve the documented on-device Foundation Models, manual-entry fallback, transparent scoring, and privacy behavior. Do not infer investment guarantees from scores. Changes to product behavior, cloud data flow, credentials, signing, TestFlight distribution or releases require the applicable explicit authorization.

## Ambitious quality and evidence-based improvement

Aim for first-rate specialist results rather than merely adequate work (120–200 point ambition). Explore ambitious alternatives: 100x speed, halving code without regressions, turning historical bugs into regression/property tests, and proving or disproving implicit invariants. These are stretch questions, not numerical requirements or promises.

Prioritize simple, reliable design, accurate scoring and extraction, missing-data handling, accessibility, and useful tests of boundary conditions. Compare alternatives, identify root causes, verify with suitable tests and measurements, fix issues, and re-verify. Report actual results, uncertainty and deferred improvements. Preserve approved scope, data privacy, review independence and human approval gates. Do not add unnecessary dependencies, silently change scoring semantics or claim unmeasured improvements.

Use the repository's documented test commands for affected code; distinguish tests that ran from those blocked by the available environment.

## Routine repository merges

For routine PRs in this repository within the owner's request, no additional per-PR owner confirmation is needed once the diff demonstrably serves the request, all required validation, reviews and checks pass, and there are no conflicts or unresolved findings. Confirm the reviewed head and target immediately before a normal PR merge, revalidate any changed diff, and verify the result on main. Do not merge drafts, held work or anything with uncertain ownership or evidence.

This does not authorize releases, publication or deployment (including automatic effects of a merge), access, visibility or credential changes, destructive operations or other separately gated actions. All existing protections and review requirements remain in force. In particular, this is not approval to change scoring or product behavior, transmit user data, sign builds, distribute through TestFlight or publish an app.
