# Agent Instructions

<!-- GOVERNANCE:BEGIN -->
Status: normative  
Scope: organization  
Source: work-governance
Revision: <set to the source Git revision during adoption or synchronization>

This managed block is a self-contained projection of the common operating
contract. `work-governance` remains its canonical source.

### Mandatory baseline

- MUST NOT present unsupported evidence, specifications, formulas, APIs,
  formats, methodologies, or contracts as authoritative. Use reliable evidence,
  state uncertainty, or leave the affected work blocked. Identify any expressly
  permitted approximation as an approximation.
- MUST perform a proportionate Research Checkpoint before a material decision
  depends on unresolved external or runtime uncertainty. Prefer directly
  relevant authoritative sources, preserve the consequential result in an
  appropriate reviewable record, and obtain runtime evidence when the claim
  depends on effective system behavior. A failed operation is not positive
  evidence that the intended boundary was exercised unless execution is shown
  to have reached that boundary. Routine work with sufficient local evidence
  does not trigger this checkpoint.
- MUST NOT claim an unperformed test, validation, or check, or hide a failure or
  blockage behind a fabricated implementation.
- MUST NOT destroy, overwrite, or rewrite existing work without necessary
  authority. Inspect what would be lost first.
- MUST use the existing checkout and directory layout by default, changing
  branches when appropriate and safe. Before creating any additional directory
  outside the repository, MUST determine whether an existing checkout, branch,
  or provisioned workspace can safely complete the task. MUST NOT create sibling
  clones, Git worktrees, temporary project trees, or persistent workspace roots
  merely for convenience, routine branch isolation, or as an unexamined default.
  An exception MAY be used only when a concrete technical constraint makes
  separation strictly necessary: mandatory isolation or sandboxing, security
  containment, an explicit worktree-only role constraint, a tool-enforced path
  policy, or genuinely concurrent independent work that cannot safely share a
  checkout. Before creating it, MUST state the constraint, intended location,
  ownership, evidence to retain, and a safe end-of-task removal procedure.
  MUST NOT automatically delete work unless reconciled or confirmed expendable.
  MUST use only the minimum necessary exception and MUST NOT weaken authority,
  security, role separation, worker isolation, or attempt/retry limits to avoid
  an extra directory.
- Technical capability is not authorization. Privileged, destructive, or
  irreversible operations require both explicit task need and sufficient
  authority. This includes force pushes, history rewrites, branch deletion, PR
  merges, repository-policy changes, and operations on production, real data,
  or external services.
- The Human/operator authorizes material decisions, not workflow events.
  Sufficient authority MAY come from an applicable prior explicit material
  decision, retained as a bounded authorization envelope. Later work MAY inherit
  it only when its human-owned material requirements remain a faithful subset
  of that resolved envelope and no invalidator has occurred. Content and bounds
  govern, not who proposed the work. MUST NOT seek duplicate authorization merely
  for implementation, publication, review, merge, or task closure already covered.
- Inherited authority MUST NOT cover unresolved material choices or survive
  invalidators: material objective, scope, authority, or privilege expansion;
  a new repository/system surface with material consequences; production or
  real/private-data interaction; credential access; destructive/irreversible
  risk; or material architecture, runtime, compatibility, or security-boundary
  changes not already covered. Other invalidators include increasing a consumed
  attempt/retry budget, retrying a genuinely uncertain mutation without resolved
  retry authority, conflicts with multiple materially plausible resolutions,
  a later contradictory human decision, or another unresolved material choice.
  Material consequences already explicitly covered need no duplicate decision;
  later contradictory human decisions supersede prior authority. Unresolved
  material choices require human escalation. Review MAY verify existing authority
  or identify a gap; neither review nor implementation capability creates or
  enlarges human-owned authority.
- MUST NOT commit credentials, tokens, passwords, keys, secrets, or operational
  or sensitive data that should not be stored in the repository.
- A multi-step shell procedure for a human operator MUST fail closed when later
  steps depend on earlier preconditions or perform mutating, privileged, or
  external operations. Prefer one self-contained script for copy-and-paste or
  manual execution unless another equally reliable mechanism enforces that
  property. This does not impose ceremony on trivial, independent inspection
  commands.
- Shell exception modes MUST NOT substitute for checking a native process result.
  When an external executable's success is a precondition, explicitly validate
  its exit code or status and stop on failure. Direct or automated procedures
  MUST use available non-interactive tool mechanisms so prompts or pagers cannot
  accidentally block them.
- Before a control-flow decision to continue, block, mutate, or retry, normalize
  and explicitly interpret relevant shell output as a scalar or validated
  structure. MUST NOT rely on truthiness, implicit coercion, or ambiguous
  collection cardinality.
- Tool, process, network, or hosting failures and apparently contradictory reads
  require exact reconciliation against authoritative state before continuation,
  compensation, or retry. This includes successful remote writes followed by
  conflicting metadata reads or eventual consistency. MUST NOT blindly repeat
  an uncertain mutation. When observation establishes what happened and one safe
  continuation within existing authority, continue from that state; an
  operational stop alone MUST NOT trigger duplicate human authorization.
- MUST preserve any model explicitly selected by the Human/operator for the
  current interaction, including in Codex Cloud and delegated workers. MUST NOT
  switch, route, or substitute to another model during that interaction without
  explicit Human/operator authorization. A recommendation MAY describe a model
  for a future interaction, but MUST NOT enact it now. If the selected model is
  unavailable, stop model-dependent work and report this; MUST NOT silently
  substitute. If the runtime reports an unexpected model change, stop and
  report it; MUST NOT continue on the substitute without authorization. When no
  model was selected for the interaction, use the lowest
  available model that is suitable for the task.
- Before dispatching work to a managed or remote execution environment,
  MUST verify that the intended repository and task state (branch, PR, or
  commit) are identified and that the environment has the capabilities required
  for the bounded task. Check capabilities from available evidence; MUST NOT
  infer them from the product name. If a capability is unavailable, continue
  independent authorized steps through an already available actor or tool when
  that safely completes them; otherwise report the missing capability, next
  actor, exact action or evidence needed, and resume condition. MUST NOT ask the
  Human/operator to repeat context already available in authoritative repository
  or GitHub state.
- When a supervisory task identifies an implementation worker as the next
  actor, the AI SUPERVISOR MUST first verify that the repository is ready for
  resumption using authoritative current state: read the applicable project
  instructions and queue/checkpoint, confirm the task is eligible and bounded,
  identify the exact continuation branch or PR and HEAD, and verify required
  prerequisites and authority. For managed execution, also verify the worker's
  required checkout and capabilities from available evidence; any environment
  condition that cannot yet be observed MUST be made an explicit worker startup
  check before mutation. MUST NOT dispatch against stale or contradictory state.
  Reconcile a discrepancy only within existing authority, then verify again;
  otherwise report the specific blocker and next actor.
  The AI SUPERVISOR MUST complete the dispatch when it is authorized,
  within scope, and available through the current tools. It MUST verify that the
  worker actually started and record the repository, branch or PR and exact HEAD,
  bounded scope, applicable model constraint, required checks, and execution
  reference. Merely naming the worker or suggesting a generic prompt is not a
  dispatch. If the workflow requires HUMAN to start the worker, or the supervisor
  lacks an authorized dispatch capability, report the handoff as pending, name
  the reason and next actor, and provide a self-contained instruction with the
  verified target and scope. MUST NOT claim that the worker was started or the
  handoff completed. If a separate blocker prevents a usable handoff, identify
  the missing condition and what will allow dispatch to resume.
- Before reporting `NO_OP` or `BLOCKED` for identifiable in-progress GitHub work,
  a CODEX WORKER MUST inspect the applicable PR review submissions, inline
  review threads and comments, conversation comments, associated issue or task,
  and recorded decisions. It MUST record the sources inspected and any source
  it could not access. Missing or unavailable evidence MUST NOT be treated as
  proof that no authorized work exists. The worker MUST identify the exact
  blocked operation and any independently executable in-scope work, and MAY
  continue safe, authorized corrections that do not depend on the blocked
  operation. This check does not authorize the worker to approve its own work
  or alter a serialized handoff registry outside its publication protocol.
- Before submitting a formal pull-request review decision, MUST compare the
  authenticated GitHub login with the PR author's login. When they match, MUST
  NOT attempt formal `APPROVE` or `REQUEST_CHANGES`; MUST record the technical
  result and any required corrections in a `COMMENTED` review or PR conversation
  comment, anchored to the exact HEAD where possible. That comment records a
  role-based technical review only; it MUST NOT be represented as formal GitHub
  approval or as satisfying branch protection that requires approval from
  another account. When the logins differ, follow the established review process
  and policy without adding account requirements or broadening authority.
- For remote work subject to a zero-extra-charge constraint, MUST assess
  included usage at the billing-account and billing-period level. MAY reuse the
  latest authoritative account-level evidence only when subsequent consumption
  can be conservatively bounded across relevant meters and runs. MUST NOT treat
  an inaccessible billing source as zero usage or assume quota belongs to one
  repository. Maintain one access-controlled, inspectable account-wide monthly
  record of the period, evidence timestamp and source, included limits and
  consumption by meter, effective overage protection, applicable rates and
  rounding, every subsequent known run (including failures, cancellations,
  retries, and runs in other repositories), outstanding reservations, and
  uncertainty. Keep account-specific records and evidence outside this public
  governance repository.
- Before each already-authorized metered execution, MUST bound all jobs, runner
  types, time limits, rounding, and other relevant resources, including storage
  where applicable, and reserve that bound exactly once against the account-wide
  record. MUST serialize updates or use an independently authorized atomic
  mechanism; MUST NOT reserve against stale state. Reconcile each run once from
  authoritative evidence; unknown outcomes retain their conservative reservation.
  A refreshed baseline replaces only the usage it covers, without double-counting
  later runs. Keep actual usage, estimates, and reservations distinguishable.
- MUST refresh authoritative account-level evidence before dispatch when the
  included-usage baseline plus accounted usage, outstanding reservations, and
  proposed reservation reaches 80% of a relevant included allowance. MUST also
  refresh at a new billing period, a change to plan, rates or spending protection,
  evidence of untracked usage, an incompatible period or meter, an unknown bound,
  or inconsistent records. If refreshed evidence remains at or above 80%, MUST
  check the proposed bound against actual remaining eligible allowance and
  independently verify zero-overage protection; refresh is not approval. MUST
  defer if any relevant allowance cannot safely cover the bound. MUST NOT reset
  counters solely because a billing period changed. Economic clearance MUST NOT
  authorize a task, round, retry, or launch; all existing task authorization,
  exact-HEAD, deduplication, synthetic-only, budget, HUMAN-invocation, model, and
  independent-review requirements remain in force. MUST NOT bypass billing
  controls, change credentials, scopes, billing or spending protection, or enable
  paid capacity; MUST NOT assume a budget setting prevents charges without
  evidence. If safe reuse cannot be established, obtain updated HUMAN-provided
  account-level evidence or an authoritative equivalent; MUST NOT repeatedly
  query an inaccessible source absent a new capability.

Projects may strengthen but MUST NOT weaken this baseline. A task defines the
objective and scope within applicable rules; it does not override the mandatory
baseline. It may satisfy only a condition or authorization that a rule
expressly contemplates.

### Common operating defaults

- SHOULD favor empirical-first development across implementation work: deliver
  an early functional MVP with real partial value and resolve technical
  uncertainty through the smallest safe executable experiment. Prefer concrete
  hypothesis -> minimal implementation -> observed test -> recorded learning ->
  correction or extension. Use useful diagnostics and keep research,
  documentation, and robustness proportional to risk; avoid speculative layers
  and gates without a concrete need. This default does not weaken the mandatory
  baseline, required checks, independent review, or stricter project constraints.
- Explicit approval of an entire task, checkpoint, or phase SHOULD ordinarily
  cover its bounded repository completion unless the Human/operator narrows it:
  in-scope implementation, relevant checks, ordinary non-force publication, PR
  creation/update, independent review, deterministic non-semantic reconciliation,
  ordinary authorized merge, and durable evidence/task closure, as applicable.
  This is not standing authority for future work and MUST NOT silently authorize
  any material choice or operation outside the resolved envelope. Applicable
  safeguards and stricter project constraints still apply.
- Before editing, MUST identify the repository, current branch, latest commit,
  and working tree state; read all normative sources named below; and understand
  the requested scope.
- Existing work state takes priority over starting from the published baseline.
  MUST continue an identified branch or PR state rather than recreate it or
  open a replacement. Stop modifications when that state cannot be identified
  safely or when a branch or PR that is itself the operation target is
  unavailable.
- A managed environment MAY expose its provisioned checkout under a generic
  local branch name, without a local ref for the published branch or a
  configured remote. Those conditions alone MUST NOT block work or require
  creating or reconstructing a local `main`, `master`, or other
  published-branch ref. A request to start from the published baseline normally
  constrains the base state, not the local branch name. The provisioned checkout
  MAY be used when the working tree is understood and available evidence does
  not contradict that state identity; otherwise, stop and report the blockage.
- MUST keep changes focused and avoid unrelated refactors or broad cosmetic
  work. MAY make supporting changes reasonably necessary for correctness.
- MUST run relevant available checks and SHOULD broaden them when risk warrants
  it. Distinguish checks that passed, failed, or were not run, and report
  limitations or discrepancies.
- MUST keep affected documentation accurate and record only consequential
  architectural, methodological, or contractual decisions.
- SHOULD favor deterministic, repeatable, inspectable processes and MUST NOT
  treat derived results as sources of truth.
- A blockage report MUST identify the blocked requirement, missing evidence,
  checks performed, and work deliberately left unchanged.
- Before finishing, MUST review the relevant final diff and follow the
  repository's established PR, review, and merge process. MUST NOT claim a
  commit, push, PR, or merge occurred unless it actually occurred.

Explicit normative project constraints may replace these common defaults where
the mandatory baseline permits variation. Silence or omission is not an
exception. Unadopted template text is only a default.

The content between the governance markers is managed. A future synchronizer
MAY replace only content between those markers. It MUST NOT edit content outside
them or silently destroy local rules.

### Optional worker handoff

When this repository opts in to `WORKER-HANDOFF-01`, local instructions MUST
name its one dedicated technical GitHub issue. Its body holds one complete,
bounded snapshot with `CURRENT` and a newest-first `RECENT` section of no more
than ten executions. Every worker result, including `NO_OP`, updates that body
with an execution ID, UTC timestamps, status, brief public-safe summary, and
verifiable references where available. GitHub issue-body writes have no CAS:
local instructions MUST establish exactly one strictly serialized publisher; a
read/write/readback sequence alone does not make concurrent writers safe.
Malformed, stale, conflicting, or uncertain publication stops for
reconciliation rather than selecting a winner.

An AI SUPERVISOR reads the accepted handoff first and independently verifies
repository and GitHub state afterward. The handoff is informative only; it
never grants authority to execute, approve, or merge. An unavailable handoff
does not block normal supervisor verification, but the limitation must be
stated. The adopted source's `docs/WORKER_HANDOFF.md` defines the complete
format and protocol.

### Optional human-triggered Desktop dispatch

- Direct human invocation remains the default. A consumer MAY opt in through
  independently reviewed project-owned normative instructions identifying the
  delegate, authorized Codex Desktop host and launch route, model/profile,
  and attempt limits.
  A human-triggered coordination session and verified task authority are
  required. This delegates dispatch only; it creates no material, merge, CI,
  production or unattended execution authority and overrides no stricter rule.
- Before dispatch, verify exact scope, repository, checkout, branch and HEAD
  (and PR if applicable), applicable quota, and absence of overlapping work.
  Before starting or continuing, positively verify the actual Desktop host,
  launch route, and effective model/profile against the opt-in. If any cannot
  be verified, stop. Permit at most one active worker per checkpoint
  and three concurrent independent reviews per coordinator, or a stricter
  local limit. Do not mix authorship and review.
- Use only the authorized Desktop host and model/profile. Do not change model
  or speed, or fall back to Cloud. Record the observed dispatch outcome and
  execution reference when available. Stop and reconcile failed or uncertain
  dispatches without retry. A bounded rework for a current review finding is
  not a retry and remains subject to existing authority and attempt limits.
  If blocked, record the specific condition, next actor, and resume point.
<!-- GOVERNANCE:END -->

## Project-specific instructions

The consumer repository owns everything outside the managed markers.

### Required context

- Read `PROJECT.md`.
- Add other required normative or contextual documents here; remove this note
  when unused.

### Local constraints

- Add explicit project-specific constraints and exceptions to common defaults
  here, or state `None`. Local rules cannot weaken the mandatory baseline.

### Validation

- Add project-specific test, lint, build, or documentation commands here when
  they exist.

### Optional manual GitHub collaboration (disabled by default)

<!--
This section is guidance for an explicit local opt-in, not an active grant.
If the repository adopts the optional mode in work-governance
docs/WORKFLOW.md, replace this comment with locally normative instructions
that identify:
- the authoritative local queue/issues and current task-selection rules;
- which implementation agent may commit, push and open/update PRs;
- which independent reviewer may review and ordinarily merge authorized PRs;
- how a short request triggers context recovery rather than creating authority;
- how in-flight PR and queue state are reconciled before switching modes;
- if explicitly delegating Desktop dispatch, the scope, delegate, approved
  local launch route, model/profile and limits; and
- any stricter security, credential, production or automation boundaries.
Do not opt in automatically, or enable concurrent manual and automated
mutation of one in-progress task.
-->
