# Issue Bus Lite v1.0 — onboarding and rollout

The canonical [protocol](PROTOCOL.md) and [AGENTS.md](../AGENTS.md) govern work. This checklist does not enroll a repository, register an identity, grant write access, start a worker or change any review gate. A maintainer records the opt-in, exact protocol revision, existing local rules and actual GitHub identities first.

## Repository adoption

| Repository | Existing position / next step |
| --- | --- |
| [elsa-workflows/.github](https://github.com/elsa-workflows/.github) | Canonical owner; review protocol and pilot #19 before rollout. |
| [elsa-workflows/elsa-foundation](https://github.com/elsa-workflows/elsa-foundation) | Existing Issue Bus Lite link; resolve older wording that instructs agents to assign themselves against canonical app-claim/no-bot-assignment rules. Preserve initiative/architecture, QA and CI gates without resetting claims. |
| [elsa-workflows/elsa-core](https://github.com/elsa-workflows/elsa-core) | Existing org protocol link; retain stricter core reviewer rules. |
| [valence-works/packboat](https://github.com/valence-works/packboat) | Current AGENTS has no Issue Bus Lite link; explicit opt-in required. Retain product, architecture and rendered UX acceptance. |
| [valence-works/cshells](https://github.com/valence-works/cshells), [valence-works/nuplane](https://github.com/valence-works/nuplane) | Candidate opt-in; retain host/package contracts and repository review/test rules. |
| [valence-works/nuplane-image-builder](https://github.com/valence-works/nuplane-image-builder), [elsa-workflows/elsa-specifications](https://github.com/elsa-workflows/elsa-specifications), [elsa-workflows/elsa-package-catalog](https://github.com/elsa-workflows/elsa-package-catalog) | Adjacent package/composition candidates; confirm separately with owner. |
| [valence-works/minimalendpoints](https://github.com/valence-works/minimalendpoints), [valence-works/console-log-streaming](https://github.com/valence-works/console-log-streaming), [valence-works/loom](https://github.com/valence-works/loom) | Extracted-library candidates; confirm owner scope and existing gates. |

Private projects and other extracted packages: maintain the exact inventory in the owner's access-controlled coordination record, not a public repository. Confirm the Shared Application Foundation's actual repository/ownership before adding a link; do not guess. Off-limits repositories remain excluded; no security advisory workspace, fork, archived repository or unrelated project is enrolled.

Repo entrypoint example after explicit approval:

> Cross-harness agent work follows [Issue Bus Lite v1.0](https://github.com/elsa-workflows/.github/blob/main/coordination/PROTOCOL.md) and the canonical [AGENTS.md](https://github.com/elsa-workflows/.github/blob/main/AGENTS.md). This repository's existing scoped build, architecture, product, QA, CI/review, exceptions and release rules remain in force. Adoption/owner record: <link>; reviewed protocol revision: <commit>.

## Harness-neutral checklist (all workers)

1. Read canonical and target repo instructions. Verify adoption, actual harness, authenticated principal login, stable worker ID, repository scope and role decision rights against owner records. Prefer one worker App per harness per org; retain existing identities and separate incumbent merge App; independently verify the reviewer role and scope. If not verified, read-only or stop; do not impersonate a maintainer, use another worker's credentials or request broader permissions.
2. Read issue/PR history, native lifecycle status where available, current labels/assignments, active claims and pending review; a prior session's exact claim is not yours without confirmed resumption/handoff.
3. For a coordinated milestone, verify the one recorded coordinator, owner-scoped priority/dependency record, and existing GitHub backlog. Reconcile native status/readiness conflicts before new pickup; keep status separate from claim authority. Select one eligible item within your lane, scope, capability and capacity; honor dependencies and priority (oldest first fallback), and use the earliest valid claim. Verify the exact returned claim ID before any edit. Keep checkpoints and heartbeat on the issue/PR. Follow existing branch/PR and review rules; no external side effects outside scope.
4. If blocked, record dependency/evidence and apply existing label/release steps. For a cooperative handoff use exact offer/ack/release receipts; for a crash use the explicit maintainer/outage path. Never infer expiration or bypass permissions/CI.
5. For review, verify the registered independent reviewer role, exact-head request/start receipt, contributor independence and current scope. Do not merge under reviewer-only authority or wake paused workers; the existing merge actor and explicit exceptions remain. Verify current head, required independent approval, CI, merge and resulting qualification before calling work complete; distinguish untested/pending. Stop on an attributed hold or unresolved authority.

### Coordinator's optional triage routine

Register one scoped routine/owner and optional cadence per portfolio/org, not per worker harness. Check existing schedules for overlap before activation. Follow the [triage policy](PROTOCOL.md#triage-and-readiness): inspect the existing backlog, preserve incumbents, verify readiness/dependencies/scope/acceptance and prioritize, reassess blockers, route genuine decisions. Default to read-only unless issue-specific mutation authority is recorded; never auto-release/requeue, close/reopen, dispatch, or change claims. Readiness writes must not substitute for the existing maintainer requeue/blocking procedure. Keep native/project-status sync safeguards. Do not start the routine until the applicable rollout is verified and explicitly authorized.

| Harness | Onboarding difference only |
| --- | --- |
| Codex | Existing authorized org App and worker lane; one routine per worker; exact claim URL per session. |
| Claude | Existing authorized org App and worker lane; same protocol and review/CI gates. |
| GrokBot | Verify registered team App and scoped role; use the durable exact-head review request; legacy routing is optional and only verified when available. |
| GitHub Copilot | No claim/role authority inferred from a Copilot assignment or display name. Verify owner-approved principal and scope; maintain existing human assignment and review rules. If not eligible, read-only or advisory only as authorized. |
| Rakazo | No verified principal or role from the harness name. Owner registers exact authenticated principal and scoped authority separately; until verified, read-only/coordination only as authorized. No competing role transfer. |

Reusable prompt:

```text
You are the owner-authorized <role> in <repo/scope>, using <harness> as registered worker <stable worker ID>.
Read the canonical Issue Bus Lite AGENTS.md and coordination/PROTOCOL.md plus the repo's own instructions.
Verify your actual GitHub principal, harness/worker/role registry binding, repository adoption and current claims.
Use the required attribution envelope and exact event line; preserve legacy receipts; record durable exact-head review requests and use an optional verified router only when available and authorized.
Work only in the owner-activated scope on the given issue/PR or one eligible task from the existing backlog.
For a coordinated milestone, verify the registered coordinator, priorities, dependencies and overlap guards.
Preserve the earliest valid claim, existing assignments,
normal review/CI and owner exceptions. Use exact claim IDs for checkpoints, heartbeats and handoffs.
Never take over on timeout, create a duplicate PR, presume shared-login ownership, or change permissions.
If authority, pickup, scope or review gates are missing, report the precise blocker and stop.
Return exact issue/PR/head, evidence, remaining gates and ownership disposition.
```

## Coordinated stand-down, staged migration and restart

1. **Prepare (read-only inventory).** Record repo, canonical version pin, existing AGENTS, label definitions/IDs, open issues and label memberships, issue/PR claims/releases/handoffs and human assignments, branches/PR heads and dependencies, owner/role records and required review/CI. Detect active automation/workflow references to each affected label or worker selector (including scheduled routines outside the repo, Code Review auto-merge, PR-first repair routines, merge queues, stale/close/archival or branch-hygiene workflows and enforcement settings); record unresolved references and scope. Audit Foundation repo-hygiene.yml enforcement separately; do not assume it is disabled. No changes yet.
2. **Stand down.** Sipke sends the explicit instruction to every affected harness. Each incumbent acknowledges in GitHub on the existing issue/PR or owner coordination issue: authenticated principal, role, exact active claim, current branch/head/PR, change and test checkpoint, pending review/CI/decisions/dependencies, and confirmation it has stopped new pickup, PR-repair work, ordinary review/merge actions (including Code Review auto-merge) and writes. Human assignments and claims stay intact. Existing CI and security observability may finish normally; record resulting state and verify no unintended merge or archival. Resolve pending auto-merge/merge-queue and hygiene behavior with the owner before cutover; do not disable security/CI observability or change protections. Hold on missing/ambiguous acknowledgements; silence is not stand-down. Verify actual automation pause and preserve pending artefact/receipt availability where permitted. The migration assignment alone is exempt. Do not change native statuses or enable Project status sync merely by adoption; inspect actual mappings, open/closed discrepancies, custom options, built-in closure/reopen workflows and status-triggered repo/external workflows, webhooks and agent-dispatch automation. Keep affected writers paused or explicitly owner-cleared; stop on unresolved references. Require reviewed issue-specific disposition and separate owner approval before any status migration or sync change.
3. **Stage.** Obtain review of the canonical protocol and each explicitly approved repo's adoption link/local gate notes. Review a proposed label map per repository with exact source label IDs and memberships, canonical target names, automation and integration references, conflicting labels, and issue-specific exceptions. Stage reference updates and a restart prompt. Review the delta; no blanket deletion, job cancellation, branch/PR rewrite, claim wipe, identity/permission changes or protection bypass.
4. **Cutover (only after acknowledged stand-down and reviewed map).** Snapshot again; halt on any unexpected drift. For each affected issue/PR, add/verify the canonical equivalent label before removing an explicitly approved obsolete alias; preserve human assignments, valid claims, blocked/decision states, dependencies, PR/branch heads and receipt history. Never infer state from a label name or automatically requeue a claimed/blocked issue. Preserve all unrelated labels (severity, milestone, product, issue type, architecture, outage, review, self-merged). Remove an obsolete label definition only when no remaining membership or reference exists and the reviewed map explicitly authorizes deletion; otherwise retain it. Rename a label only with verified semantics and references; if meanings differ or an issue has conflicting labels, ask the owner. Check label IDs and memberships before and after, reconcile intended-only diffs and record every operation/result; on an error stop without repeating uncertain writes and restore only the approved state after verification.
5. **Verify and restart.** Re-read full repo state, exact claims and assignments, open PRs/heads and dependencies, labels/automation references and owner-approved role registry. Compare snapshots (only reviewed migrations changed); run the low-risk #19 pilot with two independent sessions, including shared-app claims, missed heartbeat, paused work, same-PR offer/ack/release, and returning former owner. Confirm no duplicate starts or automatic release. Existing scheduled routine updates and pilot evidence remain tracked on #19. Do not resume production pickup until the owner approves the verified restart packet. Start with a low-risk task; each worker first resumes its retained exact claim/PR or follows the normal claim race. No unconfirmed principal, no new permission or repo scope.

Before activation, inventory any proposed App consolidation/rename: old and candidate login, installation scope, worker IDs/roles, active claims/PRs, router and review dependencies, and explicit handoff/approval. Do not mutate Apps, permissions or existing claim history. Test v1 attributed events, legacy event replay, shared-App exact-claim isolation, owner-account fallback tagging and exact-head review requests, competing pickup, unavailable-reviewer reassignment, stale approval refusal, legacy optional routing and actual merge-actor separation before enabling v1 writers; if incompatible, keep the affected writers paused. A candidate login is not an authorized principal.

### Ready-to-send restart message (fill from verified records, do not send prematurely)

```text
Owner-authorized restart: Issue Bus Lite v1.0, canonical merge <SHA/link>.
Adopted repos and local rules: <verified repository/configuration record>.
Role and principal assignments: <owner-approved registry link>, including actual harness, exact GitHub principal, stable worker ID, scoped role and any explicit handoff.
Your retained work: <checkpoint/claim/PR/head link or no retained work>; follow any explicit handoff record.
Read AGENTS.md and coordination/PROTOCOL.md at the named revision and the target repo's AGENTS.
Before writing, verify your actual principal and scope, all current comments, exact winning claim, assignments,
labels, open PRs, dependencies and holds. Resume only your retained assignment/claim; otherwise use one eligible
ready task and the earliest-valid-claim procedure. No timeout takeover, duplicate PR, credential, permission,
review or CI bypass. Review only if independently registered and activated; use the durable exact-head request, no repeated adapter pings or reviewer merges. Report exact issue/PR/head, observed acceptance and blockers. Stop on ambiguity.
```

This message becomes sendable only after the named records, cutover verification and owner approval exist. Never fill unknown identities or claim that a proposed version has merged.
