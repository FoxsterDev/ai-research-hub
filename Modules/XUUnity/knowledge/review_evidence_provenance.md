# XUUnity Knowledge: Review Evidence Provenance

## Purpose
Prevent a change from validating itself through branch-authored memory, review reports, tests, or design notes.

## Evidence Order
For a change review, prefer evidence in this order:

1. explicit user requirements and independently approved product or platform contracts;
2. current source and runtime/build evidence for current behavior;
3. project memory and established exemplars from the comparison base;
4. independently reviewed external specifications where relevant;
5. memory, design notes, tests, and review artifacts added or changed by the target change.

Lower-ranked evidence may explain intent. It does not override contradictory higher-ranked evidence.

## Branch-Derived Evidence Rule
- Treat project memory added or modified in the reviewed change as a candidate design record, not an independent acceptance contract.
- Compare branch memory with the comparison-base version when one exists.
- Do not award project-fit or architecture credit because implementation and branch-authored memory agree with each other.
- Treat generated review artifacts in the same branch as historical reasoning, not proof that the design is approved or correct.
- Tests added by the change prove only the behavior they exercise; they do not independently justify production abstractions created mainly to make those tests possible.
- A gate that compares copies with a shared reference proves that they are the same, not that the reference is right. When the change adds or edits the reference, check it against the consumer's own requirement (build pipeline, platform, store) and against fixes to the same files on other active branches. If the consumer cannot be inspected, record a validation gap, not a verified non-issue. A reference that is the consumer's own unmodified output needs no such check.
- If the user or an architecture owner explicitly approves the new contract, record that approval as the authority instead of laundering it through branch memory.

## Finding Attribution Rule
- Before claiming that a member, type, or return value is unused, search for that exact symbol across production code and the relevant indirect-use surfaces. A sibling-member search is not evidence about the symbol that was not searched. Exact text search is necessary evidence, not sufficient proof when reflection, serialization, inspector wiring, generated code, or native entrypoints may consume it.
- Before claiming that a component does not log, emit, or send something, confirm the searched view covers that output's level, retention window, and destination. A level-filtered or time-truncated export is evidence of absence only for what it includes; query the authoritative sink first when one exists.
- Before attributing a defect to the reviewed change, inspect the comparison-base version of the same behavior. Label the issue `introduced`, `inherited`, or `reduced by the change`, and cite both base and target evidence when that classification affects the verdict.

## Aggregate-Metric Rule
- An aggregate score (similarity, coverage, containment, pass rate) does not establish a specific yes/no fact about an artifact. Check the concrete token, symbol, or setting directly.
- Before a new detector's verdict changes a config flag or overturns an earlier owner decision, run it on an artifact whose state is already known (positive control). Without that run, label the verdict `inferred hypothesis`, not ground truth.
- Example of the failure: a high literal-containment score was read as "string encryption was off" and a release flag was flipped; the encryptor removes literals rather than adding ciphertext, so containment stayed high either way, and a known-encrypted build showed the same missing literals.

## Current-Behavior Rule
Current source and representative runtime/build evidence win over stale memory for what the product does now. Memory remains relevant for intended boundaries, but a reviewer must report the drift instead of choosing whichever source makes the change look stronger.

## Output Requirement
When branch-derived evidence materially affects a verdict, state:

- comparison-base truth used;
- branch-derived candidate evidence used;
- independent authority, or `none`;
- any unresolved contradiction.
