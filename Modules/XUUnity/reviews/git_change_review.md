# XUUnity Review: Git Change

## Goal
Review a concrete git change set as a production-risk surface, not only as isolated code snippets.

Use this review when the user wants:
- a review of current staged or unstaged changes
- a review of commits on the current branch
- a review of a feature branch against `develop`
- a judgment on whether the change is safe to move toward production

## Diff Source Rule
Choose the review scope in this order:
1. If the user names specific commits, a commit range, or another explicit comparison target, review that explicit git scope.
2. Otherwise, review the branch change against `develop` using the merge base.
3. If staged or unstaged local changes also exist, review them as an additional uncommitted delta unless the user explicitly asked for committed changes only.
4. If `develop` does not exist or the repository uses another integration branch, detect the intended integration branch. If that remains ambiguous, stop and ask instead of assuming the wrong base.

Default expectation:
- if instructions do not say otherwise, evaluate the change relative to `develop`
- if local working-tree changes exist, call them out separately from the committed branch diff

Do not silently review the wrong comparison base or mix unrelated local edits into the main verdict.

## Review Angle
Treat the change as something that may:
- regress existing behavior
- break critical flows
- degrade startup, runtime, ANR, or battery posture
- violate project boundaries or shared patterns
- be technically correct but still not production-ready

Prefer critical review over approval-seeking summary.

## Load First
- `tasks/code_review.md`
- `knowledge/review_quality_scoring.md`
- `knowledge/review_evidence_provenance.md`
- `knowledge/change_complexity_budget.md`
- `reviews/feature_code_review.md`
- `reviews/architecture_review.md` when boundaries or ownership changed materially
- `reviews/release_readiness_review.md` when rollout or production safety is in question
- relevant `skills/` based on the changed code surface

## Required Checks

### Diff Integrity
- identify the actual files changed
- identify the effective comparison base
- distinguish branch-vs-`develop` changes from local working-tree changes
- exclude unrelated local edits from the main verdict when they are outside the intended review scope
- call out when review confidence is reduced because the diff scope may be incomplete
- if the branch diff is too large for a trustworthy single-pass review, split it into review areas, state reduced confidence, and avoid giving a false-green release verdict

### Branch-Derived Truth
- compare project memory, design notes, tests, and review artifacts added or modified by the change with the comparison-base truth
- treat branch-authored memory as candidate intent, not an independent acceptance contract
- do not award project-fit or architecture credit merely because implementation and memory created in the same change agree
- name any explicit independent approval that makes a new branch contract authoritative; otherwise record `none`

### Large Diff Triage
Use explicit triage when the branch diff is broad enough that a single verdict would be shallow.
Signals include:
- many files across multiple subsystems
- mixed protocol, tooling, project-router, and product-code changes in one branch
- a diff size large enough that line-by-line review confidence is obviously reduced

When this happens:
- partition the review by change area first
- name which areas were reviewed deeply versus only sampled
- lower `release_readiness` when full review coverage is not yet credible
- prefer `needs another review pass` over a confident production-safe verdict

### Risk Review
- behavior regressions
- critical flow risk
- crash and ANR exposure
- async, callback, and lifecycle safety
- allocation, performance, and startup cost
- architecture and ownership drift
- missing tests or weak validation
- code style and maintainability issues
- project-pattern compliance
- project-native capability discovery by semantics before custom lifecycle, binding, shared-operation, caching, or synchronization machinery
- complexity delta: state owners, coordination primitives, wrappers, root-owner growth, call-hopping, duplicated lifecycle, and production test seams
- writer/thread evidence for every synchronization primitive or thread-safety claim
- a reachability trace for every guard or fallback the change marks `introduced`; a guard whose state the boot or call contract makes unreachable is a Low finding to delete, never a safety positive
- feature and core-flow breakage probability
- whether any issue is a deterministic bug versus a probabilistic regression risk
- what manual QA must verify before release confidence is credible
- shared-source blast radius: when the diff touches a package or folder other projects consume, apply the Package boundary consumer list in `reviews/post_implementation_impact_review.md`; one project's diff does not bound the verdict
- whether the reviewer can already propose strong manual or automated test cases

### Severity Calibration
- Before assigning `Critical` or `High` severity to a flagged code path, trace the full call chain from each call site to the flagged function. Account for any guards, early returns, gates, or preconditions that already exist on the way in. A vulnerability that is theoretically reachable but currently gated at every call site is at most `Medium` until the gate is removed, with a defense-in-depth recommendation rather than an exploit narrative.
- If a defense-in-depth fix is still warranted (e.g. the gate can be silently dropped in a future refactor), say so explicitly: the recommendation stands on top of the existing guard, not in its absence.
- When the call chain is too large to trace fully in one pass, downgrade the finding severity AND note the trace gap. Do not assign the higher severity on a partial trace.
- Serialized-data migration claims (renamed fields, `FormerlySerializedAs`, prefab-instance overrides, importer upgrades) cannot be settled by reading code or YAML. Until a probe in the target editor version reads the deserialized value, rate them at most `Medium` and name the probe in the finding: a batch method that loads the asset and logs the field. A defect the probe proves keeps its full severity.

### Production Readiness
- can this go to production as-is
- what blocks release confidence
- what requires staged rollout, guardrails, or extra validation
- what is acceptable technical debt versus unacceptable release risk

## Required Output
1. Findings first, ordered by severity.
2. Concrete file references and why the issue matters.
3. Suggested fixes or safer alternatives.
4. A scorecard.
5. Feature and core-flow risk assessment.
6. QA manual validation recommendations.
7. Candidate test cases when evidence is sufficient.
8. A release recommendation.

For any saved review artifact, include the base metadata from `reviews/review_artifact_metadata.md`, plus:
- `Review scope`

## Review Artifact Contract
- Follow `reviews/review_artifact_contract.md`.
- Use `utilities/report_export.md` for the destination map.

The saved review artifact should be concise and PR-friendly:
- review scope
- comparison base
- included local delta, if any
- top findings
- feature and core-flow risk summary
- QA validation summary
- quality score section using `knowledge/review_quality_scoring.md`
- release recommendation

Use the canonical short template:
- `AIRoot/Templates/XUUNITY_GIT_CHANGE_REVIEW_TEMPLATE.md`

Preferred saved review artifact shape:

```md
# XUUnity Git Change Review Report

## Review Metadata
- Date:
- Repo:
- Target project:
- Branch:
- Commit:
- Review scope:
- Comparison base:
- Included local delta:
- Comparison-base project memory:
- Branch-derived candidate evidence:
- Independent approval:
- Unresolved evidence conflicts:

## Findings
- `Severity | File | Issue | Why It Matters | Recommended Fix`

## Scorecard
- Risk:
- Architecture:
- Quality:
- Code style:
- Project fit:
- Release readiness:
- Core-flow safety:
- QA readiness:

## Feature And Core-Flow Risk Assessment
- `Flow | What Changed | Breakage Probability | Risk Class | User Impact | Reasoning`

## QA Manual Validation Recommendations
- `Priority | Scenario | Variants | What To Verify | Failure Signal`

## Candidate Test Cases
- `Title | Level | Preconditions | Steps | Expected Result`

## Release Recommendation
- Verdict:
- Why:
- Required next actions:
```

Use collision-safe filenames.
Preferred shape:
- `YYYY-MM-DD_HH-MM-SS_git_change_review_<branch_slug>_vs_<base_slug>.md`

Normalization rules:
- replace spaces and slashes with `_`
- keep branch and ref names short but recognizable
- if the review includes local uncommitted changes, append `_with_local_delta`
- if branch or base names are unavailable, use stable fallbacks such as `working_tree` or `unknown_base`

Do not overwrite an earlier review report from the same day.
Each run should produce its own timestamped file so the project keeps a review trail for later PR work.

## Scorecard
Use `knowledge/review_quality_scoring.md` as the canonical scorecard model.

For git change reviews:

- score the reviewed change surface if landed, not the whole repository
- state that scope explicitly
- use reweighting when some dimensions are clearly out of scope
- include:
  - overall score
  - distance from top tier
  - scoring confidence
  - dimension breakdown
  - short product-owner interpretation

## Supplementary Change-Review Lenses
After the canonical score, also include this git-change-specific supplementary view.

These are not a replacement for the shared scoring model.
They are additional reviewer lenses that are especially useful for diffs.

Score each supplementary area from `0` to `100`:

- `core_flow_safety`
- `project_fit`
- `qa_readiness`

Interpretation:

- `90-100`
  - strong
- `75-89`
  - acceptable with visible caveats
- `60-74`
  - risky, should not move forward without fixes
- `<60`
  - not production-ready

Anchors:

- `core_flow_safety`
  - lower when the diff touches startup, monetization, save/load, ad flow, IAP, auth, notifications, deep links, scene transitions, reward paths, or other core flows with visible breakage risk
- `project_fit`
  - lower when the change conflicts with established project patterns, memory, or protocol expectations
- `qa_readiness`
  - lower when the review cannot map clear manual validation scenarios, or when risky scenarios are visible but not yet covered by tests or explicit QA checks

Output rule:

- present these three scores after the canonical quality score
- if one of the three is not meaningfully applicable, say why instead of faking a number

## Feature And Core-Flow Risk Scoring
For each changed feature or core flow, include:
- `breakage_probability`
  - `0-100`
- `risk_class`
  - `low`
  - `moderate`
  - `high`
  - `confirmed bug`
- `impact`
  - what the player, operator, or release process loses if this breaks
- `reasoning`
  - why the score was assigned

Anchors:
- `0-24`
  - low visible breakage chance
- `25-49`
  - plausible regression, should be checked
- `50-74`
  - likely breakage under realistic usage
- `75-99`
  - very likely breakage or release pain
- `100`
  - use only when the current change proves a deterministic bug or guaranteed failure under stated conditions

Do not claim `100% bug` from intuition alone.
State the exact assumption if the bug is deterministic only under a specific lifecycle, platform, or config.

## QA Validation Layer
For the changed area, include:
- priority manual scenarios
- environment variants that matter
- what to verify on success
- what failure signal QA should watch for

If you can derive strong tests from the code, propose them directly.
If writing them would be high leverage but needs user approval or more context, say that explicitly.

## Release Recommendation
End with one of:
- `safe to proceed`
- `proceed after targeted fixes`
- `needs another review pass`
- `not ready for production`

## Output Format
Use:
- Findings
- Open questions or assumptions
- Scorecard
- Feature and core-flow risk assessment
- QA manual validation recommendations
- Candidate test cases when useful
- Release recommendation
