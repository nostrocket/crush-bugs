# Evidence ledger

```markdown
| Finding | Confirmation | Status | Fix | Regression | Prevention | Result |
|---:|---|---|---|---|---|---|
```

One closure row per finding; list all split-part locations. Cite symbols, trigger,
violated contract, observable prevention, and current result.

- `PASS`: direct proof.
- `WEAK`: copied/source-only test or unexecuted platform branch.
- `FAIL`: missing part, contradiction, build/gate failure.

Broad gates supplement rows; never replace them. Before completion verify exact
allocation, all parts, final focused/build/gates, `git diff --check`, scoped
worktree, no generated artifacts, current ledger.
