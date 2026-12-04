## What it does

`ask-matt` is the concise router over this skill set. It tells you which flow and next command fit; it does no planning, implementation, integration, or push itself.

The router does not re-decide delivery shape. Within the existing Spec/Run flow, [to-spec](https://aihero.dev/skills-to-spec) is the sole authority for Single-Issue versus Multi-Issue Tracker [Specs](https://www.aihero.dev/ai-coding-dictionary/spec), so every downstream skill consumes one published route.

## When to reach for it

You invoke this by typing `/ask-matt` — the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) won't reach for it on its own.

Reach for it when you do not know where to enter or resume a flow. If you already know the exact skill, invoke it directly.

## The delivery route

Codebase-backed ideas normally move from [grill-with-docs](https://aihero.dev/skills-grill-with-docs), which binds one task to one proposed Spec and target and isolates accepted document writes, to [to-spec](https://aihero.dev/skills-to-spec). `to-spec` revalidates relevant facts against the latest target, commits or reuses the Planning Seal, and publishes one immutable handoff through its minimal operation-scoped transaction:

- Single-Issue Tracker Spec → `/run-issue-workflow <Spec-ID>`.
- Multi-Issue Tracker Spec → [to-tickets](https://aihero.dev/skills-to-tickets) to consume the completed `to-spec` handoff, use its minimal operation-scoped transaction, publish the Decomposition publication record and composite handoff, then `/run-issue-workflow <Spec-ID>`.
- Standalone Spec or explicit direct current-branch work → [implement](https://aihero.dev/skills-implement).

A Single-Issue Tracker Spec uses `/run-issue-workflow`; a Multi-Issue Tracker Spec uses `/to-tickets`; a Standalone Spec uses `/implement`. A cleared [wayfinder](https://aihero.dev/skills-wayfinder) map supplies exactly one recorded delivery route: keep deciding while fog remains, use [grill-with-docs](https://aihero.dev/skills-grill-with-docs) for missing codebase design or target context, use `/to-spec <map URL>` for Tracker delivery, or stop after a pure decision. Its decision tickets never directly start a Run or an Issue leaf. `execute-issue` remains the exact Issue leaf for a direct human invocation or an authorized coordinator, not the command published by `to-spec`. An explicitly published tracker-only, single-note, no-candidate Spec may use direct `/execute-issue <Issue-ID>` followed by `/close-issue <Issue-ID>` when a human chooses the leaf route; the leaves still validate every published authority boundary and do not manufacture a repository candidate.

Fresh `to-spec` and `to-tickets` operations create no target operational-plan checkpoint or prospective contribution record. Frozen legacy and profile-v1 producer operations retain exact resume behavior and may invoke [model](https://www.aihero.dev/ai-coding-dictionary/model)-invoked [attest-target-contribution](https://aihero.dev/skills-attest-target-contribution) only at their existing checkpoint stage; the helper needs no second confirmation and returns only the immutable record identity.

[execute-issue](https://aihero.dev/skills-execute-issue) automatically invokes [pre-execute-issue](https://aihero.dev/skills-pre-execute-issue) in the same authorized lane when one exact declared or unchanged-scope late prerequisite lacks a matching attestation. The prerequisite flow creates or reuses the Issue worktree, invokes `prepare-prerequisite-artifact` when needed, presents the committed Operator SQL, and returns one content-bound v2 identity for `APPLIED` or `NO_OP` after fresh checks. Direct `/pre-execute-issue <Issue-ID>` remains available but stops after read-back and never resumes implementation by itself.

[prepare-prerequisite-artifact](https://aihero.dev/skills-prepare-prerequisite-artifact) is model-invoked and not a public starting route. From an exact active prerequisite-preparation handoff, it uses the repository adapter to build one validated, independently reviewed, fail-closed Operator SQL candidate without executing it or touching an external [environment](https://www.aihero.dev/ai-coding-dictionary/environment).

Each new execution completion note records exact required non-contract `workflowArtifacts` with sources and purposes, or an empty list; this classifies scope without supplying coverage or verification authority. A narrow tracker-only completion also binds the complete note prose to its one explicit no-candidate receipt and writes no compatibility-adoption notes. Each completed Issue is then closed through [close-issue](https://aihero.dev/skills-close-issue). Repository-backed closeout acquires one repository close lease before its exact target mutation writer; tracker-only closeout acquires only the repository lease because it performs no target mutation. Advancing the target does not invalidate other completions. The same command closes a Multi-Issue parent only after every exact child is closed and reachable. Before push, [verify-target-before-push](https://aihero.dev/skills-verify-target-before-push) uses local-ahead completion-note reachability; already-pushed work requires an explicit merge request, pull request, or exact range. Both modes run the aggregate gate once. Across execution and target verification, only an exact-evidence **Confirmed code review finding** blocks; a **Code review advisory** remains visible without repair or waiver authority. A Confirmed aggregate finding points to a new human-created **Aggregate repair Issue** on the same target, and verification never creates or executes it, repairs product code, reopens an earlier Issue, or edits a completion note. After a coverage failure containing only eligible direct target contributions, it shows the complete exact record draft, obtains one human confirmation, invokes [attest-target-contribution](https://aihero.dev/skills-attest-target-contribution), and starts fresh from Entry. For one eligible closed historical completion-evidence failure, it proves one exact remedy, shows the complete reconciliation draft, obtains exact human confirmation, invokes [record-closed-issue-reconciliation](https://aihero.dev/skills-record-closed-issue-reconciliation), and likewise starts fresh from Entry. For one eligible historical command placeholder, it proves a descendant Issue recorded the exact full-suite command passing, reruns that command on the frozen target, obtains exact confirmation through the same helper, and starts fresh from Entry with the literal command in the aggregate set. Neither helper pushes, and no recovery adds a separate manual command. After a passing local-ahead gate writes current `push_ready`, the human invokes [push-target](https://aihero.dev/skills-push-target); it fetches the unique configured upstream, performs one ordinary non-force push of the exact verified target, and reads the exact remote ref back before reporting delivery.

The planning surface follows the accepted changes:

- Read-only design or tracker-only settled scope: no planning worktree.
- Accepted glossary or ADR writes: use the isolated lane and pass its exact ownership to `to-spec`.

Planning lanes and Issue worktrees may run concurrently. Only accepted Planning Seal writes and repository-backed closeout hold the target mutation writer; every closeout holds the repository close lease, while ordinary lane work and tracker publication hold neither.

Published Tracker Specs route through the separately installed authorized coordinator, while the individual `execute-issue` and `close-issue` leaves remain available to direct human invocation. The coordinator may use one valid **DAG Run Grant** to invoke those leaves without per-Issue approval. Each leaf revalidates that authority and keeps every existing worktree, review, merge, tracker, prerequisite, push, deploy, and scope boundary; the Codex-only coordinator is not promoted or packaged here.

A Windows empty directory held by completed-task helpers returns to the close owner's exact-process recovery from outside that Issue task. Verified physical cleanup permits the original close operation to continue; unknown ownership or failed recovery keeps the Issue open with its valid completion preserved.

Material security, data, concurrency, migration, contract, or cross-module risk requires [code-review](https://aihero.dev/skills-code-review) before integration.

The independent [wiki](https://aihero.dev/skills-wiki) and [remove-ron](https://aihero.dev/skills-remove-ron) controls remain outside Issue delivery. Use [confirm-understanding](https://aihero.dev/skills-confirm-understanding) to calibrate a mental model against named evidence, [explain-decision](https://aihero.dev/skills-explain-decision) for a read-only option comparison, and [grilling](https://aihero.dev/skills-grilling) to pressure-test a plan without creating docs. Use [to-questionnaire](https://aihero.dev/skills-to-questionnaire) when another person holds the missing knowledge, [wait-what](https://aihero.dev/skills-wait-what) when the last message did not land.

- Skill-catalog maintenance and retirement candidates: [skill-gardener](https://aihero.dev/skills-skill-gardener) for a read-only audit.
- Approved instruction, structure, or routing changes: [writing-for-agents](https://aihero.dev/skills-writing-for-agents).
- Simple wording edits: edit directly.


The personal Run route uses its retained installed package and a stateless native coordinator step. Every invocation reconstructs the Run from its journal plus current tracker, Git, worktree, and native run records; explicit Spec or batch re-entry therefore preserves matching Grants and packages without replay or duplicate lanes. Active members retain their worker limits, and the step returns bounded action metadata and artifact references. Approved pre-Run maintenance returns through its original Start; a request to write a Spec ends at planning/publication. A real pause names its exact owning instruction and remaining condition.

Known permissions and SQL prerequisites belong before Run-ready, through planning and [pre-execute-issue](https://aihero.dev/skills-pre-execute-issue). An explicit comma-separated Spec batch keeps separate Runs and Grants while rotating ready work within a shared worker bound. Healthy waits continue across observation windows. Recovery follows the diagnosed owner:

- Recoverable Issue defects transfer exclusive worktree ownership to a separate task for bounded repair.
- Failed integration keeps the merge, worktree and completion history until the exact changed inputs pass verification.
- Governing-workflow defects use a scoped source maintenance task and verified installation before same-Run reconciliation.

## Independent GitLab batch trial

For newly planned GitLab work, the in-progress `gitlab-batch` trial is a separate, human-chosen route. Type `/skill:gitlab-batch plan <requirement>` in Pi, then confirm publication and start. One batch retains one Orca worktree while bounded work segments use successive sessions in the same terminal. Whole-batch verification and restricted independent review precede separately confirmed local integration; nothing is pushed.

- New independent batch on macOS, Linux or WSL: explicitly load its skill and session-handoff extension using the instructions in the repository's [in-progress bucket](https://github.com/ron03wlb/skills/tree/features/ron/skills/in-progress). The extension's `/gitlab-batch-next <root-issue-ref>` asks whether to continue in a fresh session or pause.
- Existing Spec, Run or Issue delivery: keep its published route above. The trial does not migrate or adopt old work, call old planning/closeout owners, or replace their setup/install process.
- Production readiness: mock tests and dual-platform CI do not establish real Orca or interactive Pi smoke. Check the trial's recorded platform evidence before relying on it.

The trial is not promoted or shipped in the Claude plugin, and it has no published skill docs page. You learn one skill, not separate planning, execution and close skills.

## It's working if

- You get one route for the exact work in front of you, with the reason its authority and lifecycle fit.
- Existing tracker work stays on the published Spec and Issue path, while standalone work stays on the direct `implement` path; a deliberately selected new GitLab batch stays in its independent trial.
- Helpers and closeout steps appear only where their prerequisites and authority are already established.

## Other routes and phase boundaries

Choose the conversation by the gap in front of you:

- Vague needs or a solution-first idea: [clarify-needs](https://aihero.dev/skills-clarify-needs) confirms the goal, examines proposals from first principles, and converges on a Needs Summary when the evidence is sufficient.
- A plan to pressure-test through its decision tree: [grilling](https://aihero.dev/skills-grilling).
- Understanding to calibrate against specified evidence: [confirm-understanding](https://aihero.dev/skills-confirm-understanding).
- Repeated Codex task interruptions: manually invoke the personal `/workflow-retro` skill. It examines recent task evidence, distinguishes avoidable interruptions from necessary stops, and settles improvement decisions for a human `/to-spec` handoff. It performs diagnosis only and remains outside promoted packaging.

A Needs Summary creates shared understanding. Explicit authorization already given for subsequent work carries forward to the applicable flow.

For a new software project without a governing Spec, the personal `/start-project` skill gathers product, risk, architecture, and cost evidence. Its handoff depends on the available planning evidence:

- An existing matching Planning handoff packet goes to [to-spec](https://aihero.dev/skills-to-spec).
- Without that packet, [grill-with-docs](https://aihero.dev/skills-grill-with-docs) has its planning adapter allocate the lane and supplies it.
- A published Tracker Spec keeps its recorded next command.

`start-project` remains a personal skill, outside the promoted plugin.

For a personal daily reflection, use `/daily-journal`; it keeps reflection voice-first, scores the day out of 100, saves to Heptabase only after the user confirms the preview, and adds compact English practice after completion.

Use [to-questionnaire](https://aihero.dev/skills-to-questionnaire) when another person holds the missing decision, [wizard](https://aihero.dev/skills-wizard) for human-only dashboard or credential steps, and [wait-what](https://aihero.dev/skills-wait-what) when the last explanation needs a clearer second pass. [skill-gardener](https://aihero.dev/skills-skill-gardener) audits the skill catalog; [writing-for-agents](https://aihero.dev/skills-writing-for-agents) governs the approved instruction, structure, and routing changes that follow.

At a phase boundary, choose whether to continue, clear, create a [handoff](https://aihero.dev/skills-handoff), delegate a bounded subtask, or compact. Do not switch context strategies mid-phase unless the remaining work can be split cleanly.

## Where it fits

Missing tracker, labels or domain-document configuration routes to [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills). A missing concrete GitLab Spec or Decomposition producer routes to its separate personal-coordinator binding entry. Setup diagnoses those capabilities, and for a GitLab tracker it presents the project binding as one action of its approved plan; repeating it does not install an adapter. Once that binding matches the origin, the GitLab Run composition is the Run entry's own.

`ask-matt` is a reach-for-it-anytime router, not a chain step. Its most common neighbours are [grill-with-docs](https://aihero.dev/skills-grill-with-docs), [to-spec](https://aihero.dev/skills-to-spec), and [execute-issue](https://aihero.dev/skills-execute-issue); [ask-matt](https://aihero.dev/skills-ask-matt) remains the map of record.

An already-approved pre-Run workflow repair carries the original Start through the existing execution and closeout owners. The router preserves that handoff instead of asking for another human command; [its owner](https://github.com/ron03wlb/skills/blob/features/ron/docs/agents/references/approved-pre-run-workflow-maintenance.md) owns the exact boundary.
