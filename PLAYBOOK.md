# Set up a Scrubbed Workspace

**Playbook version: 2026-12-02.1**

You are the coding agent responsible for delivering the four outcomes in
[README.md](README.md). Inspect the recipient's computer, choose suitable software,
build or adapt the application, install it, test it and teach the user to operate
it. This repository supplies instructions, not an application you can assume is
installed. Reuse approved source when available; otherwise implement the system.
No access to the author's machine or private code is needed.

## The result to deliver

| README goal | Required behavior | Proof before handover |
| --- | --- | --- |
| 1. Email automatically copied and scrubbed locally | A background worker watches the selected source, processes bounded copies on this computer and leaves the mailbox unchanged. | New synthetic messages arrive without manual imports; repeated polls and a restart neither lose nor duplicate them. |
| 2. An AI-readable workspace containing only processed copies | A separate destination exposes only copies that passed local privacy checks. The selected AI can read it without access to originals or private review state. | The actual reading route retrieves a released synthetic copy and cannot retrieve planted private canaries. |
| 3. A private review place for uncertain messages | Held messages stay outside the AI destination. The user can inspect, correct, retry or reject them locally. | The user resolves a synthetic hold; edited content passes the same checks before publication. |
| 4. Check, pause and resume | Installed controls show health and queues, persist pauses and resume only eligible work. | Pause blocks new intake/publication and survives restart. Resume preserves unresolved stops and avoids duplicate work. |

These four outcomes define the core installation. The user's chosen AI must be
able to read the destination. That AI may be local or cloud-based; the core does
not require an app-managed cloud API, automatic result collection or reply sending.
Offer those extensions only for a stated user need; see section 9. A missing
optional API account must not block the core workspace.

Scrubbing reduces risk; it cannot guarantee anonymity. Local models can miss
identifiers and identifying combinations. Explain this limit before real use.
A finite test pass is evidence, not proof that all future email is safe.

## 1. Lead setup and preserve progress

### Explain the plan

Adapt this opening to the actual setup state:

> I'll set up automatic copies of the email you choose, remove sensitive details
> on your computer, and put only checked copies where your AI can read them.
> Anything uncertain will stay in a separate private review area. You'll have
> simple controls to check progress, pause and resume.
>
> I'll inspect your computer, install what's needed, build and test the workspace,
> and demonstrate how to use it. You don't need to prepare the software first.
> Keep email, passwords and sign-in codes out of this chat; I'll guide you through
> secure local sign-in. I'll explain any specific step needing administrator
> approval. Keep your computer's security protections enabled. You can pause
> setup at any time.

If you lack local file editing and execution, help the user obtain a coding agent
with that access and open this playbook there. A chat-only session cannot claim
to have installed or verified the system. Never request blanket elevated access
or remote-access changes as a setup shortcut.

Inspect first. Reuse recorded answers and permissions. Make routine technical
choices yourself. Ask only for missing decisions that affect the result, when
they become relevant. Explain the practical effect and recommend one suitable
option. Give one manual step with an expected result at a time. Wait for that
result before dependent work; continue independent implementation meanwhile.

Establish these decisions in plain language rather than an opening questionnaire:

- **Email scope:** account and folder/label, start point for new mail and a separate
  bounded backfill if wanted. Recommend a dedicated folder when useful. Never
  silently import an entire mailbox.
- **Privacy rules:** what to remove, generalize, exclude or hold; languages and
  useful information to preserve. Ask for descriptions or invented scenarios,
  never private message examples in chat.
- **AI access:** which AI the user intends to use and how it should read the
  processed copies. Inspect actual tools and permissions before promising support.
  Recommend an isolated reading route under section 4.
- **Operation:** expected volume, acceptable delay, login versus always-on use,
  private storage, retention and recovery. Explain that an asleep or powered-off
  computer cannot keep processing.

For organizational or regulated material, establish the user's authority and
applicable storage, external-processing and retention requirements. Setup consent
does not replace those requirements. Keep affected real-data features blocked
when required approval or protection is unresolved.

### Keep one resume record

Use one user-owned application project folder and a separate private state root.
Inventory the chosen folder before writing. On resume, read the existing receipt
and inspect the installation. Preserve edits, private state, valid checks and all
pauses. A nonempty folder without a receipt needs a safe continuation plan, never
an overwrite.

Keep one local setup receipt with no message content, secrets or identifying
diagnostics. Record:

- Playbook version and SHA-256 digest of the bytes used, source commit when known,
  and local amendments separately.
- Chosen scope, permissions, optional features and unresolved decisions.
- Installed source/build identity including modified/generated runtime bytes;
  dependency, model, prompt, policy and effective-configuration versions/digests.
- Stage status (`pending`, `in_progress`, `passed`, `blocked`), evidence location
  and specific next action or dependency.
- Installation steps, launch commands, startup-worker identity and protected
  configuration/credential references.

Private paths and account bindings belong in protected local configuration,
not public diagnostics or Git. Label evidence as deterministic tests, actual local
inference, installed runtime, external synthetic integration or user-local
observation. A mock proves only what it exercises. Mark optional features
`not_selected`; do not count them as passes.

Give brief updates at meaningful stages: what works, what is blocked and what
comes next. If setup is paused, stop changes and new jobs, preserve work, record
the resume point and wait. Missing access to one component must not prevent
independent code/tests using synthetic substitutes. A placeholder or command
that always says "blocked" remains unfinished code.

## 2. Prepare the host and build one working route

### Install what this computer needs

Assume only the operating system is available. Inspect OS/architecture, CPU,
usable RAM/GPU memory, free disk, relevant tools and permissions using read-only,
content-free probes. Avoid personal-folder sweeps, credential-store enumeration
and full system dumps. Verify existing software before reusing it.

Choose a maintained stack suited to the host. No particular language, UI toolkit,
database, inference runtime or model is required. Prefer a small maintainable
application with transactional state, an installed launcher and a local reviewer.
Separate intake, scrubbing, release policy, private storage, published-copy
storage, worker controls and UI responsibilities. Add external transports only
for the selected route.

Resolve dependencies in order. Bootstrap with an available OS shell or native
installer, not a missing interpreter. Install the runtime before its environment
and packages, then application dependencies, inference runtime and weights.
Install Git, compilers, drivers or extra package managers only when needed.
Missing prerequisites are setup work, not homework for the user.

Use current official documentation and trusted sources. Verify the exact
publisher/artifact through supported signatures or authenticated published
digests before execution. Inspect downloaded scripts and dependency install hooks;
never pipe remote responses into a shell. Pin dependencies, check applicable
security advisories and retain a lock/manifest. If trust cannot be verified,
select a verifiable alternative or record the blocker. Never disable TLS checks,
antivirus, firewall, updates or organization controls.

Prefer user-scoped installs and isolated dependencies. Run application and worker
without administrator/root privileges. Elevate only a specific necessary step
under applicable permission. Preserve shared configuration/software and explain
interruptions before changing it. Limit cleanup to verified application-owned
paths; reject traversal, symlink/junction escapes and unsafe archive extraction.
Uninstall preserves private state/backups unless deletion is separately authorized.

Record each installation source, version, destination, verification and required
approval. Verify executable paths/capabilities from a new process. Launchers and
startup jobs use verified absolute paths, not a development shell's PATH. Resume
interrupted downloads/installations safely.

### Choose and verify local scrubbing

Shortlist a few feasible local runtime/model combinations using current official
OS/acceleration support, licenses and resource requirements. Allow headroom for
the OS, UI, context cache and other applications. Verify complete weights with
pinned artifact identity and quantization. Prefer non-executable weight formats;
do not enable remote/custom model code as a shortcut. Inspect and obtain
applicable authorization for genuinely necessary custom code.

Run inference in-process or over an access-controlled local transport. For a
server, bind numeric loopback, restrict/authenticate unintended clients and
browser origins, bypass proxies and reject remote routing/redirects. Loopback
alone is not authentication. Disable cloud fallback and verify the actual
listener and inference route. Use that runtime's documented controls, not another
product's environment variables. Coordinate shared-service restarts. Give the
scrubber no shell/browser tools or mailbox/cloud credentials.

Test real inference using invented messages before real intake. On the same
labeled corpus, measure identifier misses, mandatory holds, useful meaning
retained, schema failures, exception rate, cold/warm latency, memory and sustained
throughput. Set thresholds before tuning: zero known identifier leaks in the
suite, all mandatory holds caught and all designated routine examples usefully
processed. Derive labeled release/hold/ignore cases from the recorded privacy
rules and invented workload scenarios. Propose concrete latency and exception-rate
targets for that workload and record them before tuning; ask only for unresolved
user tradeoffs. Compare
additional feasible candidates as needed; a download/listing is not a quality test.
Record measured selection rationale and a known-good configuration. If no local
candidate passes, explain measured limits and keep real publication disabled.
Never substitute cloud scrubbing or lower privacy gates. Do not invent benchmark
results when execution or weights are unavailable.

### Build the smallest complete route first

Before expanding the interface, make one invented email pass through:

```text
selected source -> private intake -> local scrub/audit -> release policy
    -> released processed copy -> isolated AI-readable destination

uncertain/unsupported -> private hold -> correction/retry -> all checks again
```

Use the same application code for testing and operation, with isolated synthetic
and private profiles/state. Stub an unavailable external service at its transport
boundary; implement the production adapter and enrollment, then record the
remaining integration check honestly. A message cannot select the test profile.

**Stage complete:** verified prerequisites and actual local inference work, the
synthetic route publishes a useful copy and a held message stays private.

## 3. Goal 1 — Copy and scrub email automatically on this computer

### Keep source access and private state local

Enroll the selected account through supported system-browser/device sign-in or
secure local credential entry. Use established authentication libraries, narrowest
supported read-only scopes, verified TLS and expected-account binding. Explain
broader required scopes before consent and still enforce read-only behavior in
code. Never request a normal account password in chat. Native OAuth requires
PKCE, request/callback binding and a short-lived loopback callback. Keep codes,
tokens and callback URLs out of logs and your context. Use the platform credential
store; configuration holds references, not secrets.

Test retrieval/renewal under the actual worker account. Wrong-account renewal
pauses the source instead of reusing its cursor. Check official provider guidance
for enrollment, stable IDs and cursors. Endpoints/proxies come from approved
configuration, never email/model text. Reject invalid TLS and redirects that
could forward credentials to unexpected origins.

Put private databases, source references, candidates, review drafts, maps and
backups outside source, AI-accessible paths and sync roots. Verify actual
encryption and user-only permissions, including temporary files, journals/WAL,
indexes, crash dumps and backup staging. Block real intake if required protection
is absent. Disable content tracing, analytics, debug body dumps and automatic
crash uploads. Protect released data too; it can still be sensitive.

Avoid caching originals when stable retrievable references suffice. A necessary
cache needs encrypted retention and missing-source behavior. Keep credentials
out of renderer/inference processes. Explain that these controls cannot protect
against a compromised OS or equally privileged local malware.

### Make intake durable and read-only

Watch the selected folder/label with bounded polling, an explicit start cursor
and separately bounded backfill. Copy without marking read, moving, deleting or
replying. For IMAP use read-only access and BODY.PEEK; unread flags are not durable
cursors. Use supported equivalent behavior for other providers.

Persist unique source identity/discovery before advancing checkpoints. Deduplicate
polls/retries transactionally. For IMAP bind account, mailbox, UIDVALIDITY and UID;
reconcile UIDVALIDITY changes. Progress beyond one batch: imported items must not
starve later messages. Preserve queues/cursors on network failure, expired
credentials and crashes; back off with bounded retries.

Missing/moved originals require identity and integrity reconciliation, never a
guess based on sender/subject. Rebinding an export requires matching recorded
bytes/fingerprint; changed or ambiguous content stays held. Do not accept a new
file just because it occupies the old path. Preserve prior release/review records.

Bound input bytes, parser nesting, decoded text, queue size and processing time.
Process subject and supported body together. Never silently truncate history or
ignore a substantive subject because the body is empty. Hold malformed MIME,
oversized messages, attachments and unsupported formats until a specifically
implemented/tested local extraction route exists. Never fetch tracking pixels,
remote resources or links automatically.

### Release checked, useful copies

Treat mail and model output as untrusted data. They cannot change policies,
destinations or permissions. Use a locally evaluated scrub/generalization pipeline
and audit the exact candidate for residual identifiers and lost meaning. Remove
or generalize names, contacts, locations, dates, ages, IDs, signatures, quoted
history, rare events and identifying combinations. Strip original routing headers
and metadata from published content.

Preserve useful non-identifying information, requested sections, ordering and
distinctions. Do not replace every email with a canned task. Test varied wording
and subject-only requests. Hold uncertain meaning instead of inventing facts or
publishing incomplete substitutes. Model self-confidence never authorizes release;
deterministic code enforces the versioned policy.

Use three explicit outcomes:

- `release`: the exact checked copy satisfies current policy.
- `hold`: uncertainty, unsupported input, privacy/usefulness failure or an error
  needs local review.
- `ignore`: a user-selected excluded category, with a content-free decision record.

Do not restrict publication to emails containing an actionable request.
Informational email in the selected scope also needs a useful processed copy
unless explicitly excluded. A work-category restriction is a recorded user choice,
not a hidden default.

Atomically record release and its publication queue entry, binding exact content
digest/version, model/prompt/audit/policy versions and destination. Recheck those
bindings, policy validity and stops before publication. Edits/revoked rules
invalidate unpublished releases. Invalid/incomplete output creates no released
artifact. Shadow mode records would-release/would-hold privately without exposing
real copies to AI.

**Stage complete:** new synthetic mail is processed automatically and read-only;
batch/restart checks pass; useful copies and mandatory holds match policy.

## 4. Goal 2 — Give the AI access to processed copies only

### Deliver a concrete destination and reading method

Choose a local read-only folder, narrow authenticated read service or another
supported destination the user's AI can actually read. Provide its exact local
location/connection and a tested instruction for reading it. A private review UI
or database alone is not an AI-readable workspace. A second mailbox alone does
not prove safe AI access.

Publish through a schema allowlist: generalized subject/body and a fresh random
opaque copy ID, plus only separately justified non-identifying fields. Exclude
original sender/recipient/Reply-To, headers, account/source IDs or hashes, filenames,
paths, precise private timestamps, attachments, identity maps and diagnostics.
Generate safe filenames, never original subjects. Keep source mapping private.
Minimize cross-message linking; it can itself identify people. Never put originals,
candidates, holds, logs or credential references in the destination, history,
indexes, temporary files or backup subfolders.

Publish approved snapshots atomically; expose only committed releases. The AI
gets read access. Its edits, results and instructions cannot alter release records
or private state. Accept supported user edits through a separate untrusted input
route and scrub again. On privacy discovery or policy revocation remove affected
published copies from future reads and hold for reevaluation, recording this
locally. Removal cannot recall copies already read, cached or transmitted.

### Enforce the access boundary

Inspect the selected AI's effective filesystem, shell, search, connector and
network access. A folder name, separate UI tab or prompt saying "do not read
private files" does not isolate an AI with broader tools. Use a constrained
connector, sandbox/mount, separate OS identity or supported equivalent that gives
the reading AI only the released destination. Block access to private reviewer
routes, databases and local services too. Explain any required permission change
and obtain applicable authority.

If that agent cannot be restricted, continue independent implementation and offer
an isolated session or export of released text into a separate AI context. Record
the access check as blocked if no acceptable route is selected. Obtain the user's
choice and test it; never
silently grant original-mail access or claim folder-only isolation. Do not use a
broadly privileged setup session as proof of isolated reading. Before real intake,
separate that session from private runtime content; use content-free diagnostics
and user-local checks for ongoing support.

Plant synthetic canaries in originals, candidates, holds, maps and private logs.
With the actual reading identity/tools, prove released content is readable and
private canaries cannot be retrieved through file access, traversal, symlinks,
search, connector expansion or private UI routes. Inspect exported bytes for
excluded metadata. Record permissions/results, not private content. Fail this
stage if the AI route reaches private stores.

If the route uploads copies, verify current service permissions, retention/training
settings and relevant organizational conditions. Keep credentials/destinations
local. Local read-only use needs no paid API. Remote destinations never receive
originals or holds.

**Stage complete:** the chosen AI reads useful synthetic released copies through
its actual route; access-boundary and artifact-content tests pass.

## 5. Goal 3 — Provide a separate private review place

Install an easy-to-open local review interface. For each hold show the reason in
everyday language. Let the user view the original locally, inspect/edit the
proposed copy, retry after repair or reject it. Preserve drafts; explain missing
originals instead of substituting other messages. Keep review state outside every
AI export, search and connector route.

Make previews inert: escape HTML/Markdown/scripts, disable remote loads and
automatic links, and prevent privileged renderer bridge calls. Keep credentials
out of page context. For local web UI require authentication, loopback binding,
Host/origin validation, CSRF protection and authorized WebSockets where applicable.
Test hostile content, cross-origin and DNS-rebinding attempts. Do not expose a LAN
listener, tunnel or remote reviewer as a convenience.

Every correction/retry passes the same full scrub, audit and release policy.
There is no "reviewed" bypass. Bind decisions to current content/policy versions;
reject stale clicks/concurrent edits. Failed checks preserve drafts privately and
explain remaining problems. Rejection records a durable decision so polling does
not recreate the hold.

Notifications contain counts/opaque references only. Have the user inspect real
originals here, never through setup-agent screenshots, tool results or chat.
Request a fixed outcome such as "passed" or "still held".

**Stage complete:** demonstrate hold, inert preview, correction, failed retry,
successful rechecked release and rejection with invented messages. Held or
edited-but-unchecked content never becomes AI-readable.

## 6. Goal 4 — Make checking, pausing and resuming dependable

Provide an installed launcher with **Status**, **Pause**, **Resume** and **Stop**,
plus exact equivalent commands for this installation. Runbook commands must
actually exist and work from a new process. Daily use must not require a coding
agent session.

Status shows heartbeat, last successful poll/publication, queue/release/hold counts,
source/model health, stop reasons and what needs attention. Use fixed errors and
content-free notifications. Agent-facing diagnostics hide account identifiers,
private paths, subjects and message bodies.

| Control | Required behavior |
| --- | --- |
| Pause | Persist a user pause. Acknowledge only when new intake, scrub jobs, publications and selected outbound submissions cannot start. Already-running local work may finish into private state; it cannot publish after acknowledgement. Review/status remain available. |
| Resume | Deliberately clear user pause, revalidate configuration/release bindings and run eligible work only. Show other stops instead of clearing them. |
| Stop | Persist pause, gracefully stop worker and release its lease. Restart stays paused until deliberate resume. |
| Status | Report actual state, including stalled/missing worker and unfinished/unknown operations. A running process alone is not health evidence. |

During a pause, new messages stay in the original source; the intake cursor does
not advance. Resume discovers them normally. Persisted work already in the queue
waits. Coordinate pause acknowledgement with worker claims/publication so racing
jobs cannot start after it; test this rather than relying on polling a flag.

Pause cannot recall a transmitted request or stop AI reading existing copies.
Explain this. Provide a separate tested way to disable the reading connection or
revoke future access, preserving private state.

Persist independent stop reasons: user pause, privacy failure, invalid policy,
model failure, expired credentials, resource exhaustion and applicable budget or
provider stops. Repair clears only its own reason. Restart, reenrollment,
activation and clock changes never erase another stop. Privacy failure halts
publication and selected outbound submissions pending deliberate repair and
reevaluation; affected existing copies follow section 4's withdrawal procedure.

Use transactional states/version checks, lease/heartbeat and atomic queue claims.
Recover abandoned jobs without losing decisions. Prevent overlapping workers.
Install the appropriate user-scoped startup mechanism with absolute paths and
the intended non-admin identity. Choose login versus unattended start deliberately;
verify credential/encrypted-state access under that identity. No passwords in job
arguments. Test reboot/login, sleep/wake and missing-model startup. Preserve pauses
and pending work throughout.

Bound input/output sizes, retries, inference duration, concurrency, queues and
cache/log retention. Apply backpressure before disk exhaustion; never silently
evict pending work/receipts. Fault tests must keep status/stop responsive without
killing unrelated processes or changing host security.

### Provide recovery and maintenance

Make setup idempotent; validate effective configuration before side effects.
Define one precedence order and record provenance/digest privately. Reject
incompatible overrides, wrong accounts and stale evidence while preserving prior
configuration. Installed-byte, model, policy or destination changes invalidate
affected checks, not unrelated progress. Preserve user pauses during repairs.

Back up transactional state, configuration, maps, decisions and receipts to an
approved encrypted destination with clear retention. Source backup is separate
from private recovery. Arrange secure key recovery or reenrollment without casual
secret exports. Restore into an isolated root with intake/publication/external
submissions disabled and no startup worker. Test opening a synthetic hold,
retrieving its original and resuming pending work without the old runtime directory.
Validate every restored path/source binding.

An old snapshot can predate pauses, revoked policy or external operations.
Reconcile newer surviving records/provider history before deliberate reactivation.
Unresolved gaps stay held; never replay an old outbox or revive approvals
automatically. Before updates pause dispatch, back up, test migrations and keep
a compatible rollback. Model/prompt/policy changes need reevaluation; rollback
must not repeat completed operations.

Provide **Report a problem** with a local preview and manual-copy/submission steps.
Use invented reproduction data, broad OS/architecture, public versions and fixed
errors only. Omit messages, candidates, account IDs, personal paths, credentials,
raw logs/configuration and private screenshots. For playbook problems use
https://github.com/ZackHanson/scrubbed-workspace/issues; for implementation problems
use its established support destination. Verify access; retain a draft if blocked.
Submit only with authorization for the report/destination. Never automatically
upload diagnostics or put private data in URLs.

**Stage complete:** installed controls, startup, simultaneous-stop recovery,
resource faults, safe setup rerun and isolated restore pass synthetic tests.

## 7. Verify the core installation before real use

Build a labeled corpus with invented people, reserved example domains and fake
credentials. Include routine/informational email, subject-only requests, varied
wording, long history, identifying combinations, hostile instructions, malformed
inputs and mandatory holds. Keep an acceptance subset unseen during tuning,
authored by an independent evaluator or user with invented scenarios. Keep
failures as regressions and add unseen cases after fixes.

Bind evidence to installed bytes and effective configuration:

| Check | Required evidence |
| --- | --- |
| Bootstrap | Initial inventory, verified installs, new-process launcher, actual local inference and safe rerun. Claim fresh-OS qualification only with an actual fresh/authorized clean target; simulated missing tools are a separate result. |
| Host/storage | Trusted artifacts, non-admin runtime, encrypted/private nonsynced state, credential retrieval under worker identity, TLS and wrong-account rejection. Traversal/uninstall tests preserve unrelated files/private data. |
| Goal 1: intake | More than one full batch plus additional mail processed once. Polling, cursor-commit crashes, identity changes, expiry and restart neither lose mail nor mutate mailbox state. |
| Goal 1: scrub | Actual installed inference meets preset leak/hold/usefulness/latency thresholds. Subject/body meaning and informational copies survive. Errors/unsupported/uncertain inputs never publish. |
| Goal 2: access | Actual AI route reads a released copy; private canaries, metadata, histories, traversal/search and private services stay inaccessible. Edits/revocation invalidate affected publication. |
| Goal 3: review | Inert preview, edit/retry/reject and stale-decision checks work. Corrected content passes all gates; no hold enters the AI destination. |
| Goal 4: controls | Pause acknowledgement blocks new jobs/publication and survives restart. Resume preserves independent stops. Test concurrent claims, stalled workers, disk-full, model hangs and sleep/wake. |
| Recovery | Isolated restore works without old paths. Stale snapshots/rollback cannot replay operations or revive authority. Reports remain local until authorized. |
| Selected extensions | Complete section 9's applicable real synthetic integrations, fault, budget and authority tests. Unselected extensions need no accounts/tests. |

Require positive traffic: a useful automatic release and actual AI read must
succeed. An empty workspace or a system holding everything fails even if it leaks
nothing. Report corpus size, outcomes, exception rate, usefulness, latency and
resource use. Never lower gates to obtain a pass.

Separate bugs, unverified qualifications and user-dependent blockers. Mocks do
not establish inference, provider or installed-startup readiness. If a clean-target
qualification is unavailable, report that limit without claiming a universal
installer. Revisit affected checks after changes, preserving unrelated evidence.

## 8. Activate, demonstrate and hand over

Keep real intake and AI publication off during build/tests. Reuse valid authority
and resolve only missing source, access, privacy, startup or cost decisions.
Record an activation manifest binding installed bytes, effective configuration,
model/prompt/policy versions, enrolled account, worker identity and exact AI
destination/access route. Check all outstanding stops.

Real processing requires recorded authority for the selected source and activation
scope, with required privacy/organizational checks satisfied. Reuse that authority
when already given. If live use is declined or blocked, leave the installation
paused and perform the demonstrations with synthetic data; report live activation
as pending, never as verified. Do not pressure the user to provide real mail.

When live activation is authorized, first run a small real batch locally in shadow mode, without AI access
to those copies. Have the user inspect scrub quality/holds locally and report
outcomes only. Repair failures and rerun affected checks. Then enable bounded
publication and approved background operation. Have the user confirm a useful
real processed copy through the chosen AI route. Keep content out of the setup
agent's context. Use a synthetic hold for the demonstration if the real batch
has none; never introduce a real privacy defect for a demo.

Walk the user through these four actions before technical handover:

1. Add email to the selected source and find its processed copy through the AI.
2. Open private review, resolve a held synthetic message and see the outcome.
3. Check status, pause, confirm a new synthetic message waits, then resume.
4. Restart/reopen the installation and verify operation and pauses persist.

Leave a short local user runbook with installed launchers/commands, selected
source scope, AI reading method, review steps, pause semantics, stop reasons and
repair paths. Include startup/sleep behavior, privacy limits, retention,
backup/restore, update/rollback/uninstall and reporting instructions. Keep exact
verified bootstrap/resume commands, dependency/model manifests, developer source,
tests and evidence alongside it. Daily operation should not require reading them.

Report each README goal as working or blocked, its evidence and smallest remaining
step. Distinguish installed, synthetically verified and user-confirmed live
operation. All four core demonstrations must pass on the recipient's installation
before calling it installed and tested. Call it live and operating only after the
authorized real-data checks pass. A pending live activation must remain visible
in the handover and receipt. Describe optional extensions separately: their
absence is not a core failure, and selecting them does not waive their checks.

## 9. Add extensions only when selected

Keep core intake, release, isolation, review and controls identical for every
route. Do not build a task manager, follow-up chat, cloud API, mirror or reply
system merely because this section describes one.

### Cloud work or manual chat export

If requested, ask whether the user wants automatic submission/results or to move
approved text/results manually. Then use their known service preference or
recommend one. Explain the proposed connection, exported data, result return and
costs. Describe an API as a direct connection the app uses to send requests and
receive results. Verify current official support, formats, permissions, privacy
settings and pricing; chat subscriptions do not prove API access/billing. Explain
verified charges and recommend a bounded amount/currency/period before asking
for spending agreement. Avoid a bundled provider/model/budget questionnaire.
Manual export needs no API account.

Accept only durable released objects and serialize allowlisted fields. Screen
follow-ups separately; task-scoped history uses only still-permitted released
turns. Keep originals, unscreened drafts and other tasks out of context. Validate
responses as untrusted and render inertly; keep results separate from authoritative
processed email copies. Give the model no mailbox, browser, filesystem or arbitrary
action tools.

Persist requests before dispatch and results before completion. Bound input/output,
timeouts, retries and concurrency. Reserve conservative maximum API cost per
attempt using verified prices/bounds. Define currency, budget period, timezone
and clock handling; invalid amounts or missing price bounds block paid work.
Settle usage idempotently, retaining unknown outcomes as liabilities across
midnight, restart, credential changes and restore. Never blindly retry ambiguous
paid calls or claim exactly-once provider execution. Check all applicable stops
at dispatch. For manual chat disclose spending, tools and retention controls the
app cannot enforce. Export/copy still obeys release gates and pause.

Test an actual synthetic round trip through the selected API, user-performed
chat export/import or supported connector; persist/display useful results and
screen a follow-up. Test outages, malformed results, unknown submissions, stale
bindings and budget exhaustion. A stub or second inbox is not a cloud round trip.

### Scrubbed mailbox mirror

Create fresh generic envelopes with checked content/opaque tokens. Never forward
original headers, addresses, attachments or signatures. Restrict AI to this
destination and test connector scope. Prevent generated-message loops. Replies
are new untrusted inputs needing checks. Verify promised result return rather
than assuming a connector invokes a model.

### Reply sending or other actions

Leave external sending disabled unless separately selected/authorized. Source
access, AI reading and API spending grant no send authority. Default selected
replies to drafts for review. Automatic sending requires an explicit standing
policy defining action, recipients/categories, constraints, limits and expiry.
Local actions are typed updates within application-owned task/draft storage,
never arbitrary shell, SQL, browser or filesystem commands.

Resolve threads/recipients from private maps. Treat Reply-To/reply-all expansion
as untrusted routing. Validate final To/Cc/Bcc and headers against injection;
check the final composed body after local identity restoration. Individual approval
binds exact body/envelope digest, version and expiry; edits invalidate it. Recheck
authority/independent send stops at dispatch. Cloud output never grants authority
or supplies arbitrary destinations/commands.

Use a durable outbox/action key. A crash/network loss at submission creates
`outcome_unknown`; reconcile provider receipts before retrying. SMTP does not
guarantee exactly-once delivery. Test duplicate clicks, altered approvals,
crash-after-send, recipient expansion and stale backup replay. Demonstrate the
selected route to a user-controlled test mailbox before enabling real scope.
Leave payments, account/security changes, medical decisions, purchases, destructive
actions and other consequential decisions for the user's independent handling.
