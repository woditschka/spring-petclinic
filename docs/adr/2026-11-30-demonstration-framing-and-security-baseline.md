# Demonstration Framing and the Security Baseline

**Status:** Accepted

> Provenance: derived — the framing as `docs/prd.md` § Context and `docs/security-principles.md` § Language Realization state it.

## Context

The bootstrap survey found no authentication, no authorization, and no CSRF protection. It found every management endpoint exposed and database credentials with committed plaintext fallbacks. The code cannot say whether those absences are defects or the application's intended shape. A security review needs the answer before it can judge a change.

The answer was recorded in the pipeline's handoff log, which git ignores. This record gives the decision a committed home.

## Options Considered

> Provenance: not recoverable.

## Decision

The application is a demonstration, not a product with users (confirmed 2026-07-31). Its recorded security absences are the baseline: a reviewer does not raise them as defects.

The framing excuses nothing a change introduces. Every control in the security brief applies in full, and a change that leaves the application weaker than the baseline fails. A demonstration is read and copied, so a vulnerable pattern in it travels further than in a private product.

## Consequences

- The security review judges a change against the baseline in the system design's Security Context, never against a production posture.
- The absences stay visible: the system design's Security Context records them, and the PRD records NG-1.

## Implementation

**Requirements:** none directly — this decision frames the security review. NG-1 in `docs/prd.md` is its product-side counterpart.

## References

- [security-principles.md § Language Realization](../security-principles.md#language-realization) — the controls that bind every change
- [system-design.md § Security Context](../system-design.md#security-context) — the baseline as observed
- [prd.md § Context](../prd.md#context) — the demonstration framing and goal G-1
