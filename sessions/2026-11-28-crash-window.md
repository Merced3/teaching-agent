# 2026-11-28 — crash-window recall + session close

Model: Claude.

## What happened (11-25 .. 11-28 arc)

Daily single-question ping cadence continued. Events this arc:

- 11-25: sd/invariant re-verify — rule-vs-mechanism recalled unaided at 5d (asked for plainer phrasing afterward; distinction itself intact). Logged: recalled, unaided.
- 11-26: sd/invariant transferred unaided — learner invented own invariant for Socrates /ask-now ("never leaves OPEN without checkpoint on disk"); needed minor wording nudge (rule vs action phrasing). sd/state-machine applied spontaneously (CLOSING as crash witness). sd/thundering-herd explained unaided at 6d; sd/backoff + sd/jitter recalled unprompted inside the answer.
- 11-27: sd/purpose-of-tests explained unaided at 6d — own framing ("tests freeze world-assumptions; don't prove representativeness"), missed authorization-of-output half; supplied. Learner shared repos (github.com/Merced3/personal-context, /socratic-partner, both public) — NOT readable from this machine (no local clones, no fetch); asked learner to clone locally or paste READMEs.
- 11-28: sd/crash-window recall at 7d — located BOTH windows unaided, recalled keyed-receipt mechanism (forgot the name) and reconciliation-job unprompted, but concluded window 2 should prefer DUPLICATION — failed to distinguish local-write duplication (harmless, idempotent) from payment-call duplication (catastrophic, irreversible). Corrected in chat: window 2 = prefer loss of record, recover via receipt + reconciliation. Logged: crash-window recalled (partial win, re-check owed ~12-02); keyed-receipt + reconciliation-job recalled unaided.

## State

- Map fully fresh (all nodes ≤6d as of 11-28). Retention streak continues; one partial (crash-window window-2 pick).
- Learner mid VPS-deploy project; ping cadence: one question per slot, re-ask outstanding, never stack; "later" is an acceptable answer.

## Owed / next

- Re-check crash-window window-2 failure-mode reasoning ~2026-12-02 (was corrected 11-28).
- Oldest evidence: sd/idempotency + sd/timeout-unknown-state (11-22), sd/write-boundary (11-23).
- Next node per routing: sd/idempotency (rule 2 — oldest evidence) ~11-29.
- Boot note: sessions/NEXT-BOOT.md (written 11-28).
