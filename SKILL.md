---
name: crush-bugs
description: Find, confirm, and resolve bugs through parallel code/change auditing, reproducible finding evidence, conflict-free implementation lanes, focused regression tests, independent review, centralized integration, and repository gates. Use when Codex must audit a commit range, branch, diff, subsystem, security boundary, or whole repository for real bugs and then fix every confirmed finding without overlapping file ownership or declaring success from broad tests alone; also use for existing numbered audits or defect ledgers.
---

# Parallel Bug Audit Fix

Discover real bugs, turn them into an evidence-backed audit, then drive every
confirmed finding to verified closure.

Read [evidence-ledger.md](references/evidence-ledger.md) before integration or
completion audit. Read [bug-discovery.md](references/bug-discovery.md) before
starting discovery.

## 1. Define audit target

1. Identify target: commit range, branch diff, subsystem, security boundary, or
   whole repository.
2. Establish baseline and tip for change audits. Inspect current worktree
   separately so pre-existing edits are not attributed to target. When dirty
   files overlap target, audit committed baseline/tip blobs and use current text
   only as separately labeled context.
3. Read repository instructions, architecture, build/test entry points, and
   relevant specifications.
4. Define exclusions and success condition. Do not invent a finding quota;
   report all confirmed bugs found within target.
5. Create live plan with discovery, confirmation, lane planning,
   implementation, integration, gates, and completion audit.

## 2. Discover bugs

Keep discovery read-only. Use maximum safe worker concurrency and partition by
non-overlapping subsystem, risk class, or changed-file group.

For change audits:

1. inspect full diff and surrounding call/data flow;
2. compare new behavior with baseline contracts and callers;
3. trace inputs through validation, parsing, storage, and output boundaries;
4. inspect new tests and gates for blind spots or false parity;
5. test platform branches, mode combinations, fallback order, failure rollback,
   resource limits, race windows, containment, encoding, and malformed input.

For repository audits, prioritize externally controlled inputs, persistence,
parsers, file/network boundaries, authorization, concurrency, memory ownership,
and high-complexity/hot-path code.

Each candidate must include severity, exact location, triggering input/state, expected
behavior, actual failure, impact, and why existing tests miss it. Reproduce with
small non-mutating probe when safe. Build probes only in unique temporary
directories and remove their artifacts after capturing evidence. Reject style
concerns, unsupported hypotheticals, duplicates, and behavior contradicted by
authoritative requirements.

## 3. Confirm and publish audit

Independently review candidates. Use different worker/reviewer when available;
otherwise perform a separate confirmation pass from original sources without
reusing candidate conclusions. Mark:

- `CONFIRMED`: concrete reachable failure with code evidence and reproduction or
  decisive reasoning.
- `NEEDS_PROOF`: plausible but missing reachability, contract, or trigger.
- `REJECTED`: duplicate, intended behavior, unreachable, or non-bug.

Only `CONFIRMED` findings enter implementation scope. Number them stably and
record introduction commit when auditing changes. Group them into conflict-free
lanes by exclusive production-file ownership. Split cross-file findings into
named parts but keep one closure-level finding.

Write audit to user-specified path, existing project audit location, or
`docs/BUG_AUDIT.md` by default. Include scope, methodology, confirmed findings, rejected/uncertain
candidate summary, conflict-minimized lane plan, dependencies, focused-test
expectations, repository gates, and finding allocation proving exact coverage.

Platform-specific bugs may be confirmed without local execution only when
official platform contracts plus reachable code prove trigger and failure.
Otherwise retain `NEEDS_PROOF`; dirty-tree fixes or common platform folklore are
supporting context, not confirmation.

## 4. Establish implementation scope

1. Read generated or supplied audit, referenced specifications, and current
   worktree.
2. Extract:
   - numbered findings and split parts;
   - lane-to-finding allocation;
   - exclusive production files;
   - dependency waves;
   - shared integration files;
   - focused tests and repository gates;
   - required evidence and cleanliness rules.
3. Verify allocation covers every finding exactly once at closure level. Treat
   split findings as open until every part closes.
4. Record existing dirty-tree files. Preserve unrelated changes.
5. Classify existing dirty files as scoped, unrelated, generated, or unknown.
   Treat claimed fixes and dated PASS text as unverified until current evidence
   proves them. Workers may amend scoped edits but must not rewrite unrelated or
   unknown edits.
6. Choose evidence destination before work: append to audit when it is a working
   ledger; otherwise create one dedicated evidence document beside audit.
7. Discover exact full-build and gate commands from repository instructions,
   CI, Makefiles, and audit. Record them in live plan.
8. Update live plan with lane states: pending, active, blocked, completed.

Do not narrow scope because some fixes or tests already exist.

## 5. Schedule implementation lanes

Use maximum available worker concurrency when subagents are available and task
requests parallel work.

1. Reserve primary agent for scheduling, evidence, and conflict control.
2. Dispatch one worker per conflict-free lane, up to remaining slots.
3. Assign exact exclusive production files and uniquely named new test files.
4. Tell every worker:
   - fix every assigned finding completely;
   - add focused behavioral regression tests;
   - avoid shared build files, runners, and other lanes' files;
   - preserve unrelated work and concurrent edits;
   - run focused builds/tests only, not state-resetting global gates;
   - report changed files, results, evidence per finding, and dependencies;
   - do not commit unless user requested commits.
5. When slot frees, dispatch next pending lane immediately.
6. Never allow active workers to edit same file.
7. Do not create commits or checkpoints unless user requested them. Use plan,
   worker reports, and diff inspection as recovery state.

Prefer behavioral tests using real production code and filesystem/process
boundaries. Source-text assertions or copied-helper harnesses are weak evidence;
use only when full linkage is impractical, state limitation, and add integration
coverage.

## 6. Review each wave

After lanes finish, reuse idle workers for read-only review. Reviewer must differ
from implementer for reviewed lane.

Review production correctness, boundary cases, platform behavior, test
directness, cross-lane contracts, and accidental changes. Classify each finding:

- `PASS`: production fix and direct prevention evidence.
- `WEAK`: fix appears correct but evidence is indirect or platform-limited.
- `FAIL`: concrete defect, regression, missing scope, or contradiction.

Send concrete defects back under exclusive ownership. Add regressions for every
found defect. Repeat review until no `FAIL` remains. A `WEAK` finding may close
only when stronger local proof is infeasible, limitation is explicit, and user
or authoritative audit permits platform-qualified evidence. Otherwise strengthen
it. Do not count broad gate success as finding closure.

## 7. Execute dependent waves

Start later waves only after prerequisite implementation and corrections finish.
Pass cross-lane behavior changes explicitly, especially serialization,
encoding, schema, parser, or decoder contracts.

For parity work:

- enumerate complete inventory dynamically;
- enforce reviewed expected counts where omission must fail;
- compare complete decoded/serialized payloads;
- mutate every covered payload and require rejection or mismatch;
- reject malformed and oversized boundary cases.

Derive expected inventory counts from authoritative shipped assets or an
approved manifest. When implementation changes count, document old/new
inventory and require explicit review in evidence; never silently update count
to make test pass.

## 8. Centralize integration

Assign one integration owner. Only integration owner edits shared Makefiles,
project files, runners, common fixtures, and evidence document.

Later-wave ownership transfers explicitly at completion. For example, when a
payload lane owns a shared runner, integration owner may edit that runner only
after payload worker reports completion and becomes inactive.

Integration owner must:

1. inventory all lane changes and new tests;
2. wire every focused test into one repeatable repository command;
3. resolve cross-lane interfaces without weakening findings;
4. repair newly exposed shipped-data inconsistencies instead of relaxing strict
   validation, unless audit explicitly requires compatibility;
5. build/link full project;
6. run all focused tests;
7. record evidence for every finding using reference ledger;
8. remove generated artifacts and flag unrelated changes.

## 9. Run gates sequentially

Run gates only after integration. Follow repository-required order. Never run
state-resetting runtime gates concurrently.

Typical sequence:

1. focused regression suite;
2. static validator/parity or asset gate;
3. simulation/smoke gate;
4. rendering/UI gate when display code changed;
5. `git diff --check` and worktree audit.

On failure:

1. preserve exact artifacts in repository-defined test artifact directory or a
   uniquely named temporary directory; record path and shortest decisive error;
2. parallelize read-only diagnosis by independent phase;
3. identify primary failure before treating downstream failures as separate;
4. assign one exclusive fix owner per implicated file set;
5. add focused regression;
6. rebuild and rerun failed gate;
7. rerun every required gate affected by final change.

Never dismiss first failure as flaky without evidence. Check reset collisions,
partial worlds/databases, and cascade failures.

## 10. Prove completion

Audit current worktree, not worker reports.

For every numbered finding confirm:

- discovery/confirmation evidence;
- production fix location;
- regression-test location;
- concrete behavior preventing original failure;
- focused test pass;
- any platform qualifier;
- split-part closure.

Then confirm:

- every finding has evidence;
- all focused tests pass after final edit;
- all repository gates pass;
- full build/link passes;
- diff check passes;
- no accidental generated or unrelated changes remain;
- evidence ledger matches current code;
- no required work remains.

Mark complete only after all conditions hold. Report changed scope, finding
count, focused suite, gates, known platform qualifiers, evidence document, and
commit status.

Generated artifacts include bytecode caches, temporary harness binaries,
coverage output, core dumps, screenshots outside required gate artifacts, and
runtime state not intentionally retained by repository workflow. Remove only
explicitly identified generated paths; never clean broad directories or
unrelated user files.
