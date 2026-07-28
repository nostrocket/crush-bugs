# Evidence ledger

Maintain one row per closure-level finding. Split findings may list multiple fix
or test locations in same row only after all parts pass.

```markdown
| Finding | Confirmation evidence | Status | Fix location | Regression location | Prevention evidence | Verification |
|---:|---|---|---|---|---|---|
| 1 | Reachable failed reconfigure corrupts retained state | PASS | `path/file.cpp: symbol` | `path/test.cpp: case` | Rejected reconfiguration leaves prior state usable | focused test PASS |
```

## Evidence rules

- Cite symbol or precise file section, not intent.
- Preserve original trigger and violated contract from discovery.
- Describe observable prevention of original failure.
- Use `WEAK` for copied helpers, source-text assertions, unexecuted platform
  branches, or tests narrower than finding.
- Use `FAIL` for missing parts, contradictory behavior, broken build, or gate
  failure.
- Record broad gates separately; they supplement rows and never replace them.
- Update row after review fixes. Stale evidence is missing evidence.

## Completion checklist

```markdown
- [ ] Finding allocation covers full numbered range exactly once
- [ ] Every split finding has all parts
- [ ] Every row is PASS, or documented platform qualifier is unavoidable
- [ ] All focused tests pass after final edit
- [ ] Full build/link passes
- [ ] Required repository gates pass sequentially
- [ ] `git diff --check` passes
- [ ] Generated artifacts removed
- [ ] Worktree contains only scoped changes
- [ ] Evidence ledger reflects final code and test output
```
