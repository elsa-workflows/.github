# Issue Bus Lite — coordination protocol v1.0

Status: proposed. The owner-approved canonical merge establishes v1.0. Worker procedures become effective only for the explicitly authorized pilot or after owner-approved rollout and restart. This evolves Issue Bus Lite, not a new queue. GitHub issue and PR comments, exact commits, labels, and recorded decisions remain the durable cross-harness channel. Read [AGENTS.md](../AGENTS.md), including its existing review, outage, identity, and stop rules, and the target repository's instructions. All actions remain subject to existing permissions, review/CI and owner exceptions.

## 1. Identity, role and decision rights

A **principal** is the actual authenticated GitHub user or installed App login shown by GitHub. A **role** is an owner-assigned responsibility scoped to a program/repository/issue; a **harness** (Codex, Claude, GrokBot, Copilot, Rakazo, another client) is a way of running a worker, not an identity or authority. A display name, prompt, claimed role, mention, bot-authored impersonation marker, model, branch name or local session ID cannot grant authority.

Prefer one authorized worker App per harness per organization (for example a future `elsa-grokbot[bot]`, not an authorized identity yet); keep the independent Code Review App separate. Transfer roles by owner-approved registry updates, not App renames or credentials. Preserve incumbent principal and claim validity; role or App changes do not transfer an active claim without verified continuation/handoff under the existing rules.

The authoritative incumbent principals and allowed account exceptions are the [Identities](../AGENTS.md#identities) and [Mentions](../AGENTS.md#mentions) sections. Do not replace or broaden them in this revision. The human owner and verified human maintainer release authority are defined in [Claim](../AGENTS.md#claim). A reviewer-only principal cannot claim work. An app credential for one organization does not authorize writing in another.

Maintain an owner-approved role/decision-rights registry in a durable GitHub issue, project record or committed repository doc, accessible to the relevant participants. Preserve incumbent named owners, human assignments and scoped decisions. New roles, representational authority, scope or changes to a delegation require a link to the explicit owner approval; existing permission and repository gates still apply. A registry is governance evidence, not a GitHub permissions grant. A role may be performed by a human or an agent working under its own authorized principal. A shared app login does not establish which role/session acted; bind the stable worker identifier to its actual harness, authenticated principal and scoped role in the registry, verify the binding and exact claim receipt, and retain review provenance. The text envelope is attribution, not authentication. Shared-App workers must be bound to their registered identities by the authorized harness; a copied attribution is not proof of worker identity. If the binding, actor or authority cannot be verified, stop. If role or principal attribution is ambiguous, stop before writing or transferring work.

| Decision right | Current authority; no new grant |
| --- | --- |
| Product scope, owner exception or changes to governance | Sipke (or explicitly scoped, recorded owner delegation); a session cannot grant itself authority |
| Architecture/initiative approval | Named approvers in the applicable decision/initiative record; technical advice is not approval |
| Coordination, triage and priorities | Recorded program/initiative owner or delegate; maintainers retain requeue/release authority |
| Implementation | Winning exact claim or explicitly assigned human; issue acceptance controls scope |
| Review, acceptance and merge | Existing independent reviewers, CI, named gates and exceptions in AGENTS and repo instructions; no self-approval |
| Release/deployment or permission change | Existing explicit owner authority only; never implied by a claim, role or passed review |

Registration template (one record per scoped role or delegation):

```text
Role: <role / human or agent>
Authenticated GitHub principal: <exact verified login; installation scope if app>
Harness: <actual harness; human for a directly acting human>
Stable worker identifier: <unique persistent identifier within the registry, independent of role>
Scope: <org/repository/program/issue>
Decision rights: <explicit actions; exclusions; independent gates>
Owner approval: <GitHub decision URL>
Effective: <date / end condition / revocation record>
```

For any owner-account fallback, record the named worker, actual harness, explicit allowed actions, scope, authorization link and end condition; role-tagged worker actions are never human maintainer actions. Do not grant unknown identities by filling a template. In particular, no Copilot/Rakazo identity or new role is registered merely by onboarding. Keep permissions and identity mapping unchanged unless Sipke authorizes a separate change.

## 2. Claims and events

Use the current Issue Bus Lite syntax and existing labels. No new service, label, lease, auto-assignment or polling queue. The exact claim comment URL/ID identifies a unit of ownership, even when many work sessions share the same app.

Replay the issue's complete chronological comment history and relevant PR/assignment/label state. Compare candidate claims by GitHub creation time and, on equal timestamp, numeric comment ID ascending. Only authenticated eligible claims count. Existing validity is preserved as of the recorded claim (do not retroactively invalidate claims on mere harness/role changes). Apply authorized exact-reference releases and existing outage rules; legacy bare releases retain the old interpretation. A valid claim never expires, including when the issue or PR is reopened. If evidence is incomplete, ambiguous or inaccessible, do not guess or take over. Re-read before editing, pushing, commenting about ownership, requeueing or merging; an incumbent that has lost the exact winning claim stops writing.

Every new v1 worker coordination comment must include one explicit attribution line `[Role | Harness | worker:id]` (for example `[Elsa 4 Lead | GrokBot | worker:lead-01]`). For structured events in the table, put the exact event on the first line and the attribution on the second line; for ordinary worker comments use attribution first. Preserve an existing required leading `[Role]` owner-account tag or `On behalf of` marker, with attribution immediately following that first line. Direct human maintainer actions retain their existing authenticated form. Worker attribution never turns their comment into a human maintainer decision.

The parser must validate the authenticated principal, registry binding, scoped authority and exact event syntax, not extract arbitrary embedded `claim:` text. Record the activation boundary per scope; recognize pre-activation event bodies and owner-account tags under their original rules, but require the envelope for new v1 worker receipts. For example, the new app-authored claim is exactly two lines:

```text
claim: codex starting
[Elsa 4 Engineer | Codex | worker:engineer-01]
```

For explicitly authorized owner-account claims, the first line instead retains the existing `[Role] claim: <worker> starting` form; the second line is the same attribution envelope. The event line (including `<worker>` lane/name, exact claim URLs and tie-break) is unchanged; the added line never changes ownership. For shared-App releases require the original worker and exact claim or explicitly verified continuation under the original authenticated principal; old claims without attribution need retained receipt evidence, not retroactive re-tagging. Preserve the exact bare review-router command if the router requires it: immediately precede that transport-only command with an attributed review-request comment from the same authenticated worker identifying the PR/head. It grants no additional authority. Verify actual router and receipt-reader compatibility before activation; if any active reader cannot handle v1, keep v1 writers paused in that scope and preserve legacy claims. Do not rewrite old receipts.

The following comments are compact, human-readable receipts. Angle brackets denote placeholders; use actual GitHub URLs and dates. Progress and heartbeat are advisory and never claim or release work.

| Event | Comment body | Result |
| --- | --- | --- |
| Claim | `claim: <worker> starting` | Existing claim race and readiness rules |
| Progress | `checkpoint: <claim-url> <state> <issue/PR/head and concise evidence/next step>` | Durable resumption context; not a new claim |
| Heartbeat | `heartbeat: <claim-url> <working, waiting or review> <optional PR/head>` | Exact-claim liveness only |
| PR | `pr: <url>` | Existing same-issue PR receipt |
| Blocked / decision | `blocked: <reason and dependency/decision question>` | Existing label/remove-readiness and exact release procedure |
| Voluntary release | `claim-abandoned: <claim-url>` | Only the exact claim's authorized author (including verified same-principal continuation) releases it |
| Maintainer release | `claim-released: <claim-url>` | Verified human maintainer; reason recorded |
| Outage takeover | `claim-takeover: <claim-or-PR-url> (outage: <issue-url>)` | Existing owner-declared outage procedure only |
| Completion | `completed: <claim-url> <PR/merge or evidence-issue URL> <exact revision, review, checks, remaining gates>` | Evidence only; issue closure and acceptance follow existing rules |

Comments from an unregistered principal/role, copied markers or another shared-app session do not confer rights. A deleted or edited receipt whose original meaning cannot be verified is ambiguous; pause for a maintainer's disposition. No claim inference from branch names, assignments alone, activity logs or elapsed time.

## 3. Liveness and stale work

For the approved [#19 pilot](https://github.com/elsa-workflows/.github/issues/19#issuecomment-7359518102), a currently working session posts an exact-claim heartbeat approximately every 30 minutes when able, on significant checkpoints and before a deliberate pause. After two missed intervals (60 minutes), the coordinator may mark it **suspected stale** in a comment. Do not remove readiness, release, reassign, force-push, cancel jobs or take over because of elapsed time. Existing claims without heartbeats are valid; no retrospective stale classification or forced migration. A missed heartbeat alone is insufficient evidence of abandonment: check exact claim, PR/branch/head, prior checkpoint, known holds and outage. A paused worker, queued CI or review can explain it.

A worker unable to heartbeat need not invent a scheduler or another permission. When returning, read the complete state and verify its own claim. A blocked worker follows the existing blocked/release rules; a routine wait while its work is in review/CI remains claimed. A coordinator records suspected-stale evidence and asks the incumbent or a verified maintainer to resolve it. Recovery without cooperative acknowledgement uses the existing explicit maintainer release/outage process. Never auto-requeue.

## 4. Cooperative handoff (one issue, one branch, one PR)

This is an explicit opt-in to an existing task, not pickup, outage or broad owner authorization. Both participants must be permitted for the repository and scope. A cross-lane handoff or human assignment change needs the maintainer's recorded approval; preserve all review/CI holds and existing PR authorship attribution. Workers sharing an app login must distinguish the registered worker and exact claim ID, not just that login. If an existing branch or PR cannot be attributed or the receiving principal cannot write it through normal permissions, stop for the maintainer. Do not create a replacement PR, force-push, or transfer credentials.

1. Incumbent posts `handoff-offer: <old-claim-url> <receiver registered worker ID, scoped role and authorized principal> <existing PR/branch or no PR> <exact head or no commits> <progress, checks, remaining work>`. Remove readiness if present; stop editing/pushing, but keep the old claim active. If the offer is withdrawn, record `handoff-cancelled: <offer-url>` before resuming; receiver must abandon any reservation first.
2. Receiver verifies the old claim, offer, authority, exact head, all comments/holds and actual ability to continue the existing branch/PR. Under this narrow handoff exception only, post a normal claim comment as a **reservation** on the non-ready issue, then `handoff-ack: <offer-url> (claim: <receiver-claim-url>)`. Explicitly state acceptance of the same branch/PR and head. Do not edit while the incumbent's claim is active. This exception does not authorize taking a different lane or changing a human assignment.
3. Old claimant validates the acknowledgement and re-reads all claims, PR/head and holds. If the receiver's reservation will be the earliest remaining valid claim and the head is unchanged, explicitly release only its own claim with `claim-abandoned: <old-claim-url>`, then record `handoff-completed: <offer-url> (claim: <receiver-claim-url>) <release-url>` on the issue and link the handoff on the existing PR. Never add readiness between these steps. If ambiguity, competing earlier reservation, changed head or hold arises, keep ownership and ask the maintainer; the receiver releases its reservation if the handoff is cancelled.
4. Receiver verifies the explicit release AND completed handoff receipt (linked on the existing PR when present), that its own exact claim now wins, and the unchanged branch/PR/head, then continues the same branch/PR. No second PR. If receipts are interrupted, neither side writes until a verified participant resolves the missing step. The previous worker stops; its return must check ownership. A handoff does not make prior contributions non-author contributions, waive code review, or confer standing self-merge authority on a different principal.

Ordinary workers outside this explicit exchange still abandon losing claims and stop. Existing clients may ignore new checkpoint/offer/ack comments. The claim/release and non-ready/open-PR guards protect ordinary pickup, but old own-app PR-first routines can still service that PR. Before starting handoff require every affected writer/routine capable of touching it to acknowledge v1 or be verified paused; use cooperative handoff only when both participants acknowledge v1. Otherwise use the existing maintainer/outage path after confirming competing writers stopped.

Example: a working claim A offers branch B/PR P at H to an eligible reviewer-approved worker with authority to implement (not a review-only principal). The receiver reserves claim C, acknowledges H, and makes no changes. A releases A after verifying C is the next eligible claim and records the completed handoff/link on P. C verifies both receipts, its winning claim and unchanged head before resuming P. A missing acknowledgement leaves A active; no one takes P by timeout.

## 5. Completion and review

Keep all review rules, exceptions, independent named gates, CI and branch protection in AGENTS and each repo. Different worker IDs or roles on a shared author App never establish independent review or expand standing self-merge eligibility; the existing author/contributor and review-App rules still apply. Do not edit an accepted revision without renewed review as required. An issue closure, green PR or prior design approval does not certify a later main build, packaged result or incomplete acceptance. Evidence should identify the exact head, review/CI, merge commit, resulting-main CI or pending status, acceptance/qualification coverage and residual work. Report untested cases and separately tracked gates. A merged issue is complete only within its actual acceptance.

Unsuccessful or incomplete work remains visibly recorded; no silent replacement, open PR duplication or claim timeout. After an authorized release/requeue, the next worker follows the normal claim race. For still-pending pilot or rollout evidence, leave the tracking issue open rather than implying completion via a closing keyword.

## 6. Adoption and migration

The canonical version is this document and AGENTS at the approved merge SHA. Existing adopting repositories continue to use the same labels, claims and repo-specific rules. New event syntax is additive; no change to existing decisions or retroactive claim validity. Sipke directs a coordinated stand-down before any live label or queue migration: incumbents checkpoint and stop starting or writing work, without releasing claims or changing assignments. The narrowly authorized protocol migration team may prepare canonical and adoption changes. Do not execute queue/label changes until all affected harnesses acknowledge stand-down and the exact migration map is reviewed. Existing scheduled pickup remains one task per run; align those routines only after ratification, not a second queue or per-repo job.

Adoption is explicit: a maintainer approves the repository scope and link (or confirms the existing link), records the applicable policy version, verified principals and retained local requirements, and authorizes the integration. Do not edit unrelated repositories or names absent from the owner-approved inventory. Do not adopt off-limits repositories listed in AGENTS. During the controlled rollout, start with a low-risk #19 pilot using two independent sessions (including shared-app identity), no production work, observing claim race, missing heartbeat, paused work, handoff acknowledgement, release/recovery, and completion. Record actual observed outcomes; pilot acceptance and routine changes remain open until verified.

See [onboarding and rollout checklist](ONBOARDING.md). No permission changes or auto-timeout takeover are included.
