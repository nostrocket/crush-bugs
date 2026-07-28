---
name: crush-bugs
description: Find, confirm, and fix bugs using parallel audits, exclusive file ownership, regression tests, independent review, integration, and repository gates. Use for commit ranges, diffs, branches, subsystems, security boundaries, whole repositories, or existing bug audits when every real finding must be proved and resolved.
---

# Crush Bugs

Find real bugs. Fix all. Prove closure.

Read [bug-discovery.md](references/bug-discovery.md) during discovery and
[evidence-ledger.md](references/evidence-ledger.md) during integration.

## 1. Scope

- Define target, baseline/tip, exclusions, success, build, tests, gates.
- Read repo instructions, architecture, contracts, current status.
- For dirty overlap, audit committed blobs; label current edits separately.
- Prove suspected pre-existing failures against baseline before excluding them.
- Classify dirty files: scoped, unrelated, generated, unknown. Preserve latter
  three.
- Maintain plan: discovery, confirmation, lanes, integration, gates, audit.

## 2. Discover

Keep discovery read-only. Parallelize by subsystem/risk/change group.

Inspect diff plus callers/data flow, baseline contracts, tests, validators, and:

- malformed/boundary input, encoding, duplicates, truncation;
- modes, fallbacks, locale/platform branches;
- rollback, caches, retries, concurrency, lifetime;
- overflow, aggregate limits, allocation/read amplification;
- paths, symlinks, containment, case, check/use races;
- validator/runtime and parity/enumeration gaps.

Candidate requires severity, location, trigger, expected/actual, impact,
reachability, coverage gap, proof. Use temporary probes only; clean them.
Reject style, duplicates, intended behavior, unreachable theories.

## 3. Confirm and plan

Independent reviewer classifies:

- `CONFIRMED`: reachable contract violation with concrete harm and proof.
- `NEEDS_PROOF`: missing trigger, reachability, contract, or proof.
- `REJECTED`: duplicate, intended, unreachable, non-bug.

Only confirmed bugs enter scope. Platform contracts may prove platform bugs
without local execution; folklore cannot.

Write user path, existing audit, or `docs/BUG_AUDIT.md`. Include scope,
method, findings, rejected/uncertain summary, lanes, dependencies, tests, gates,
and exact finding allocation.

Build lanes from production-file ownership. Merge overlapping findings. Split
cross-file parts only when independent; keep one closure finding. Reserve shared
build files/runners/evidence for integration. Order by dependency.

## 4. Fix lanes

Use maximum safe agents; primary counts as one slot and schedules. Give each worker:

- exact findings and exclusive production/test files;
- complete fix plus focused behavioral regressions;
- no shared files, global gates, unrelated edits, or commits;
- required report: files, results, evidence, dependencies.

Refill freed slots immediately. Never overlap active ownership. Start dependent
waves only after prerequisites and review fixes finish.
On interruption, revoke ownership before reassignment; inspect partial edits.

Prefer real production behavior. Copied helpers/source assertions are weak;
state limitation and add integration coverage.

## 5. Review

Different agent reviews each lane read-only: correctness, boundaries, platform,
test directness, contracts, accidental edits.

- `PASS`: direct fix and prevention proof.
- `WEAK`: plausible fix, indirect/platform-limited proof.
- `FAIL`: defect, regression, missing part, build/gate contradiction.

Return failures to exclusive owner; add regression; repeat. Close `WEAK` only
when stronger proof is infeasible and authoritative scope permits qualifier.

## 6. Integrate

One owner edits shared files after explicit ownership handoff:

1. inventory diffs/tests;
2. wire one focused suite;
3. resolve interfaces without weakening findings;
4. repair exposed shipped data rather than relax validation;
5. build/link;
6. run focused tests;
7. fill evidence ledger;
8. remove only identified generated artifacts.

Parity must enumerate full inventory, enforce reviewed counts, compare complete
payloads, mutate every item, and reject malformed/oversized cases.

## 7. Gate and debug

Run sequentially; never overlap state-resetting gates:

1. focused suite;
2. validator/parity/asset;
3. smoke/simulation;
4. render/UI when relevant;
5. full build, `git diff --check`, status.

Failure: preserve artifacts, parallelize read-only diagnosis, identify primary
cause before cascades, assign exclusive fix, add regression, rebuild, rerun
affected gates. Never call failure flaky without evidence.
Critical/security finding stops affected implementation until contained.

## 8. Complete

Audit current code, not reports. Every finding needs confirmation, fix,
regression, prevention evidence, passing result, qualifiers, and all split
parts. Require final focused suite, build, all gates, clean diff check, scoped
worktree, current ledger, no remaining work. Report counts, gates, evidence,
qualifiers, changes, commit status. Never infer completion from broad green tests.
