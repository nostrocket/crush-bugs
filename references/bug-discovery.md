# Bug discovery

## Candidate record

```markdown
### Candidate: concise failure title

- Scope/introduction: commit, diff hunk, or existing subsystem
- Location: production file and symbol
- Trigger: smallest input, state, platform, or interleaving
- Expected: contract from caller, specification, format, or invariant
- Actual: observable wrong result, crash, leak, corruption, bypass, or rejection
- Impact: affected user/data/security/resource behavior
- Severity: critical | high | medium | low
- Reachability: call path and required configuration
- Existing coverage gap: why current tests/gates pass
- Proof: reproduction command/output or decisive code reasoning
- Status: CONFIRMED | NEEDS_PROOF | REJECTED
```

## Discovery lenses

- State: partial mutation, rollback, retries, cache invalidation, stale state.
- Inputs: malformed syntax, numeric boundaries, truncation, duplicates,
  ambiguity, encoding, path separators, symlinks.
- Modes: source/legacy, strict/compatibility, locale fallback, platform branches,
  empty/missing/partial configurations.
- Resources: per-item versus aggregate caps, allocation before validation,
  integer overflow, unbounded reads, decompression/serialization amplification.
- Filesystem: check/use races, containment, canonicalization, case sensitivity,
  recursive discovery, replacement after validation.
- Parity/validators: validator-runtime disagreement, incomplete enumeration,
  semantic data ignored, quantization/normalization mismatch.
- Concurrency: unsynchronized shared state, lifetime races, transaction boundaries.
- APIs: caller assumptions, error-state guarantees, ownership, nullability,
  fallback precedence.
- Tests: assertions too narrow, skipped locales/platforms, hard-coded samples,
  broad green gate masking uncovered behavior.

## Confirmation bar

Confirm only when all are known:

1. reachable production path;
2. violated contract or invariant;
3. concrete triggering conditions;
4. observable harmful behavior;
5. non-duplicate scope;
6. fixable production responsibility.

Use `NEEDS_PROOF` when any item is missing. Never inflate count with style,
maintainability, theoretical undefined behavior lacking reachable inputs, or
test-only concerns unless gate itself promises correctness it does not check.

## Lane construction

1. Build map from confirmed finding to every required production file.
2. Merge findings touching same production files into one cohesive lane.
3. Split only cross-file findings whose parts can be implemented independently.
4. Reserve shared build files, runners, and evidence documents for integration.
5. Order waves by API/data dependency, not finding number.
6. Verify every confirmed finding appears exactly once at closure level.
