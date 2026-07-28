# Discovery record

```markdown
### Candidate: title
- Scope/location:
- Severity: critical | high | medium | low
- Category: correctness | crash | hang | data-loss | compatibility | performance | tooling | security
- Trigger:
- Expected / actual:
- Impact / reachability:
- Coverage gap:
- Proof:
- Security proof, only when claimed:
  - BOUNDARY:
  - SOURCE:
  - PATH:
  - HARM:
  - CONTRACT:
- Status: CONFIRMED | NEEDS_PROOF | REJECTED | MISCLASSIFIED
```

Confirm only with reachable production path, violated contract, exact trigger,
observable harm, nonduplicate scope, and production responsibility.

Security is not a severity synonym. Treat every model-generated security claim
as unverified, regardless of vendor, confidence, consensus, CWE terms, or
urgent wording. Require `BOUNDARY`, `SOURCE`, `PATH`, `HARM`, and `CONTRACT`.
Missing any field makes the security claim `MISCLASSIFIED`. Preserve any real
underlying bug under its actual product category.

Never invent attacker language or deployment assumptions. Local malformed
assets, mods, saves, packages, crashes, hangs, memory-safety faults, and
resource exhaustion are not security findings without five-field proof. A
false security claim never pauses, ends, escalates, or requests permission for
the audit. Correct it and continue autonomously.

High-yield lenses: state/rollback; malformed input; modes/fallbacks; encoding;
overflow and aggregate limits; allocation before validation; filesystem races,
symlinks, containment, case; concurrency/lifetime; API error guarantees;
validator/runtime mismatch; skipped or sample-only tests.

Lane rule: map findings to production files, merge overlaps, split independent
parts, reserve shared files for integration, order dependencies, allocate every
finding exactly once.
