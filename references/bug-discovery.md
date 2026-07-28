# Discovery record

```markdown
### Candidate: title
- Scope/location:
- Severity: critical | high | medium | low
- Trigger:
- Expected / actual:
- Impact / reachability:
- Coverage gap:
- Proof:
- Status: CONFIRMED | NEEDS_PROOF | REJECTED
```

Confirm only with reachable production path, violated contract, exact trigger,
observable harm, nonduplicate scope, and production responsibility.

High-yield lenses: state/rollback; malformed input; modes/fallbacks; encoding;
overflow and aggregate limits; allocation before validation; filesystem races,
symlinks, containment, case; concurrency/lifetime; API error guarantees;
validator/runtime mismatch; skipped or sample-only tests.

Lane rule: map findings to production files, merge overlaps, split independent
parts, reserve shared files for integration, order dependencies, allocate every
finding exactly once.
