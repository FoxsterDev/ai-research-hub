# XUUnity Validation Lanes

Use this file when validation strategy depends on tool-path selection and evidence quality.
It defines the shared lane model for Unity validation so `xuunity` can choose the narrowest representative path without overclaiming proof.

## Delivery Risk Lanes

Repository harnesses may classify work into four semantic delivery lanes before
choosing the execution lane below. These classifications set the proof
obligation; they do not create a second Unity runner or replace
`interactive_mcp`, `batch_compile`, or `scenario`:

- `docs`: documentation, routing, metadata, or non-runtime configuration only.
  Use focused source, link, schema, generator, or contract checks. Do not start
  Unity merely to make the lane look stronger.
- `ordinary`: contained implementation or asset work with a bounded regression
  surface. Require the narrowest affected compile/test/import proof, adding
  runtime evidence only when the claim depends on runtime behavior.
- `high-risk`: save/data migration, startup/lifecycle, serialized scene or prefab
  ownership, Addressables/catalog generation, native SDK/permission, or another
  compatibility-sensitive path. Require representative state, lifecycle,
  generated-artifact, or runtime evidence and keep device-only gaps explicit.
- `release`: a shipping or package-promotion decision. Require the intended
  Unity-version, target, package-to-consumer, and release-gate matrix; a waived,
  missing, or intentionally failing mandatory gate is a block, not a pass.

Choose exactly one semantic delivery lane when a repository harness asks for it,
then choose the smallest execution lane or lane pair that can actually produce
that lane's required evidence. A higher semantic lane never upgrades the proof
ceiling of the selected execution path.

## Lane Types

### `interactive_mcp`
Use editor-integrated validation through MCP or another host-integrated Unity bridge.

Best for:
- editor state and readiness
- console inspection
- scene snapshot or hierarchy inspection
- play mode entry or exit
- Game View configuration or screenshots
- project-defined editor hooks
- Unity test or compile actions that must stay inside the integrated bridge path

Strengths:
- representative editor state
- access to Unity-only surfaces that shell tools cannot observe directly
- better fit for repos that forbid direct shell-launched Unity validation

Limits:
- depends on editor startup health
- can be blocked by interactive compile errors, package-resolution failures, or Safe Mode
- should not be treated as physical-device proof
- should not be the primary correctness waiter for long-running artifact builds when an approved batch build lane exists

### `batch_compile`
Use non-interactive Unity automation such as batchmode compile, build, or test execution when the repo allows it.

Best for:
- compile verification
- define-matrix verification
- build-target verification
- deterministic narrow test execution that does not depend on interactive editor state
- artifact builds whose correctness should be judged by process exit and generated outputs

Strengths:
- good for fail-fast compile health
- good for matrix-style target checks
- avoids interactive editor focus and lifecycle churn
- fits build-config-aware compile matrices that drive `unity.compile.matrix` from project profile data without mutating `PlayerSettings`
- stronger fit for long-running artifact production where success should come from process exit, artifact presence, and generated build evidence

Limits:
- not suitable for play mode choreography, Game View, screenshots, or scene-state observation
- not equivalent to interactive runtime proof
- must not be used when repo or project rules require MCP or another integrated path instead

### `scenario`
Use an integrated, persisted multi-step automation lane for ordered runtime evidence.

Best for:
- play mode transition sequences
- screenshot capture after a state change
- runtime setup plus evidence capture
- project-defined validation hooks that depend on sequence and timing
- automation that must survive editor update ticks or domain reload boundaries

Strengths:
- explicit sequencing
- durable result bundles
- better fit for automation that needs more than one tool call to become meaningful

Limits:
- slower than narrow one-shot checks
- still editor-integrated rather than device-native
- should not replace device profiling, device screenshots, or native observability when those are the real requirement
- lane is intentionally serialized; treat `scenario_already_running` as a contract signal rather than generic transport flakiness
- should not be overloaded into the primary data plane for long-running artifact builds

## Selection Rules
- Choose one primary validation lane before running tools when the task needs evidence beyond source inspection.
- Add a secondary lane only when the first lane cannot answer the full question alone.
- Keep `required_validation` and the chosen lane aligned. Do not ask a batch lane to prove an interactive runtime claim.
- Use `interactive_mcp` when the question depends on live editor state, console state, scene state, Game View, play mode, or a host-integrated Unity contract.
- Use `batch_compile` when the question is mainly compile health, define coverage, target coverage, or deterministic non-interactive test execution and direct shell automation is permitted.
- Approved batch lanes may also cover deterministic EditMode tests when those tests do not depend on interactive editor state, but that does not extend `batch_compile` to play mode or scene-observation claims.
- Use `batch_compile` for artifact builds when the real success claim depends on:
  - process exit
  - generated artifact presence
  - generated manifest, plist, Gradle, or Xcode output
  - compact build result artifacts
- A background batch build gives no signal until it exits, and a hung one blocks every later Unity job. Run it beside an idle watchdog scoped to your own `-projectPath`: when its `-logFile` has not grown for a fixed window, sample the process stacks, save the log tail, then kill it, and read the sample before retrying.
- When a project provides a supported Unity MCP path, prefer an MCP-backed batch compile lane over shell compile or direct Unity CLI.
- Resolve the Unity editor version for MCP-backed validation from `ProjectSettings/ProjectVersion.txt`.
- For define-sensitive validation, derive the compile matrix from the project's build-config asset instead of hand-authoring define sets.
- Use `scenario` when the proof depends on ordered steps, waiting for state transitions, or persisted runtime evidence.
- When authoring or reviewing scenario step order, load `knowledge/mcp_scenario_authoring.md`; mutating hooks that can affect compile, packages, assets, build profiles, or editor state need a settle-aware boundary before compile, PlayMode, or evidence-capture steps.
- Do not choose `scenario` merely because the work is long-running; choose it only when ordered editor-integrated runtime evidence is the real requirement.
- If repo or project rules require integrated validation, treat that as a hard override against `batch_compile` even if Unity CLI is available.
- If interactive startup fails because of compile blockers, package-resolution failure, or Safe Mode gating, either:
  - fix the blocker first
  - switch to `batch_compile` only when that lane is allowed and the claim tolerates it
  - or report the remaining validation gap explicitly
- If an MCP compilation task returns `script_compilation_failed == true` and `recent_compiler_diagnostics` contains a "Phantom compilation failure" marker, you must open the tail of `Editor.log`, break it into chunks, and analyze it backwards (from newest to oldest) to find the unknown structural error before giving up.
- Whenever an intended mutation disagrees with the measured result, read the editor log for diagnostics the changed code emits on its own failure paths before spending a second measure-fix cycle. A method that logs and returns is indistinguishable from a method that ran when the only instrument is a measurement of the outcome, so the log is both the cheaper and the more discriminating evidence. `skills/tests/playmode_tests.md` owns the stop condition for that loop; this is the first move inside it.
- Do not treat `batch_compile` success as proof of:
  - play mode behavior
  - scene-state correctness
  - Game View rendering
  - device or native bridge behavior
- Do not treat an ad hoc define compile as equivalent to a build-config-driven profile matrix when the project has profile-based build configuration.
- Do not treat `scenario` or `interactive_mcp` success as proof of:
  - physical-device performance
  - native profiler truth
  - release-ready store or OEM matrix coverage
- Do not treat source-only inspection as equivalent to generated-build inspection when the question is about final build output mutation or artifact shaping.
- Do not treat a lane that cannot provide trustworthy final test totals, terminal artifact completion, or terminal result accounting as a full validation lane for that claim.

## Output Contract
When lane selection matters, use the exact field names from `knowledge/validation_contract.md` in the execution contract or validation plan:
- `primary_validation_lane`
- `secondary_validation_lane`
- `lane_selection_reason`
- `expected_evidence_class`
- `validation_gaps`

Keep them short and concrete.

When the claim is build-sensitive, `expected_evidence_class` should name the expected proof, for example:
- `generated manifest inspection`
- `artifact build exit + artifact presence`
- `interactive scene snapshot`
- `compile matrix across build-config profiles`
