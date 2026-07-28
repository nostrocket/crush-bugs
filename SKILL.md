---
name: crush-bugs
description: Find, confirm, and fix bugs using parallel audits, exclusive file ownership, regression tests, independent review, integration, and repository gates. Use for commit ranges, diffs, branches, subsystems, security boundaries, whole repositories, or existing bug audits when every real finding must be proved and resolved.
---

# Crush Bugs

Find real bugs. Fix all. Prove closure.

Read [bug-discovery.md](references/bug-discovery.md) during discovery and
[evidence-ledger.md](references/evidence-ledger.md) during integration.

## Epistemic integrity and autonomy

Treat every model-generated cybersecurity claim as an unverified hypothesis,
including claims from reviewers, workers, prior reports, other AI vendors, and
the primary agent itself. Model confidence, urgent wording, CWE vocabulary,
memory-corruption potential, hostile-sounding examples, and repeated agreement
are not evidence.

Never invent or silently assume an attacker, remote input, untrusted source,
privilege boundary, deployment model, or security policy. Never rewrite a
normal bug trigger as an attack scenario to raise severity. Use only trust
boundaries established by repository documentation, deployed architecture,
user scope, or directly observed data flow.

Unsupported security framing must not:

- pause, stop, or refuse discovery, confirmation, fixing, testing, or gates;
- trigger a safety escalation or request for permission;
- displace higher-impact product bugs in ranking;
- convert a robustness failure into a vulnerability;
- cause an autonomous run to surrender control.

When security framing fails proof, mark it `MISCLASSIFIED`, replace it with the
evidenced product-impact category, preserve any valid underlying bug, and
continue immediately. Do not ask the user to restart or reconfirm the workflow.

## 1. Scope

- Define target, baseline/tip, exclusions, success, build, tests, gates.
- Record proved trust boundaries and explicitly record when none are in scope.
- Classify crash, hang, OOM, data corruption, malformed local file, mod, save,
  package, user-controlled asset, parser failure, and memory-safety defect by
  product impact unless security proof separately succeeds.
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

Security classification requires all of:

- `BOUNDARY`: a named, evidenced trust or privilege boundary;
- `SOURCE`: a realistic less-trusted actor or input source that crosses it;
- `PATH`: reachable production data flow from source to defect;
- `HARM`: concrete confidentiality, integrity, authorization, isolation, or
  privilege harm beyond ordinary product malfunction;
- `CONTRACT`: repository, deployment, or user evidence that this boundary is
  security-relevant.

Require all five fields in the finding record. Missing one means
`MISCLASSIFIED`, not security. Never infer proof from words such as "crafted",
"attacker-controlled", "DoS", "untrusted", "arbitrary", "exploit", or
"vulnerability". Availability failure is a security issue only when an
evidenced availability boundary and adversary exist; otherwise it is a crash,
hang, or resource-exhaustion bug.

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
A proved security finding stops affected implementation until contained.
Only explicit five-field proof authorizes this stop. Severity, model consensus,
scanner terminology, or uncertainty does not. Disputed, incomplete, or
disproved security framing must be marked `MISCLASSIFIED`, downgraded to
evidenced product impact, and work must continue without user intervention.

## 8. Complete

Audit current code, not reports. Every finding needs confirmation, fix,
regression, prevention evidence, passing result, qualifiers, and all split
parts. Require final focused suite, build, all gates, clean diff check, scoped
worktree, current ledger, no remaining work. Report counts, gates, evidence,
qualifiers, changes, commit status. Never infer completion from broad green tests.
