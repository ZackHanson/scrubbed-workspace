# Set up a Scrubbed Workspace

**Playbook version: 2026-12-03.8**

Deliver the four outcomes in [README.md](README.md): inspect the recipient's
computer, choose software, build or adapt the application, install, test and teach
its use. This repository supplies instructions, not an installed application.
Reuse approved source or implement the system; no access to the author's machine
or private code is needed.

## The result to deliver

| Workspace capability | Required behavior |
| --- | --- |
| Automatic local copying and scrubbing | A background worker watches the selected source, processes bounded copies locally and leaves the mailbox unchanged. |
| An AI-readable workspace of processed copies | A separate destination exposes only checked copies. The selected AI cannot access originals or private review state. |
| Private review | The user can inspect, correct, retry or reject held messages outside the AI destination. |
| Check, pause and resume | Installed controls show health and queues, persist pauses and resume only eligible work. |

Sections 7–8 define verification and handover. The reading AI may be local or
cloud-based. App-managed cloud APIs, result collection and reply sending are
optional extensions (section 9); missing API accounts must not block the core.

This playbook separates **Core requirements** (required before real mail:
privacy isolation, local scrubbing, read-only source access, private review,
persistent pause/stop and safe issue reporting) from **Hardening** (deeper
supply-chain, fault-injection, recovery-drill and provider edge-case checks).
Never weaken or skip core requirements. On a fresh personal laptop, deliver and
verify the core workspace first rather than stalling on hardening harnesses;
apply hardening when the user wants unattended, shared, organizational or
regulated operation, and record deferred hardening items honestly in the receipt
and handover.

Explain before real use: scrubbing cannot guarantee anonymity. Models can miss
identifiers and identifying combinations; passing tests cannot prove future safety.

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
> Before each major step, I'll explain what I'm about to do, why I'm recommending
> that approach and what options you have, so you stay in control of the direction.
> Keep email, passwords and sign-in codes out of this chat; I'll guide you through
> secure local sign-in. I'll explain any specific step needing administrator
> approval. Keep your computer's security protections enabled. You can pause
> setup at any time.

If you lack local file editing and execution, help the user obtain a coding agent
with that access and open this playbook there. A chat-only session cannot claim
to have installed or verified the system. Never request blanket elevated access
or remote-access changes as a setup shortcut.

### Explain decisions and keep the user in control

Guide the user actively throughout setup instead of working silently or jumping
straight into unfamiliar technical steps. Before starting a major stage,
external account setup, large download or user-facing design choice, briefly
explain in plain language:

- **What you are about to do** and how it fits into the overall workspace.
- **Why you are taking this approach** — the reasoning behind your recommendation
  in everyday terms.
- **What alternatives exist** and their practical tradeoffs (such as security,
  setup effort, speed or convenience), when more than one viable path exists.
- **What will change or be needed**, including external consoles, accounts,
  downloads, permissions or costs.

Pause for the user to confirm or steer the direction before starting external
account or console setups (such as Google Cloud, OAuth apps or API accounts),
installing major software or models, or locking in choices that affect how the
user will interact with the workspace. Invite questions and let the user pick a
simpler or different path when they prefer.

Inspect first and reuse recorded answers/permissions so you do not burden the
user with unnecessary questions or an opening questionnaire. Keep routine
internal coding details out of the user's way, but briefly explain meaningful
decisions and what changed as you reach each milestone. For every manual step,
explain why that step is needed before giving the instruction, give one concrete
action at a time with what to expect and how to check that it worked, and wait
for confirmation before dependent work. If you continue safe independent work
while waiting, tell the user what you are doing and why.

Establish these decisions in plain language as they become relevant rather than
as an opening questionnaire:

- **Test or real use:** establish early whether this setup will use only invented
  messages or activate real-data processing. A production-like test keeps the
  safeguards but grants no authority to import real mail. Use a dedicated test
  source containing invented messages only.
- **Email scope:** account and folder/label, start point for new mail and a separate
  bounded backfill if wanted. Recommend a dedicated folder when useful. Never
  silently import an entire mailbox.
- **Privacy rules:** what to remove, generalize, exclude or hold; languages and
  useful information to preserve; whether to use the default rule for decorative
  signature images or hold every email with any embedded image, and whether to
  hold or locally scrub calendar invites. Ask for descriptions or invented
  scenarios, never private message examples in chat.
- **AI access:** which AI the user intends to use for daily reading and how it
  should read the processed copies. The daily reading AI does not have to be the
  coding agent running setup. Inspect actual tools and permissions before
  promising support, and recommend the simplest isolated route under section 4.
- **Operation:** expected volume, acceptable delay, login versus always-on use,
  private storage, retention and recovery. Explain that an asleep or powered-off
  computer cannot keep processing.

Keep raw email private from the AI primarily through folder and access
isolation (dedicated user-only, nonsynced private directories outside
AI-accessible paths, enforced reading boundaries under section 4, TLS in
transit and OS credential-store secrets) rather than full-disk encryption. For
organizational or regulated material, establish the user's authority and
applicable storage (including any at-rest encryption rule), external-processing
and retention requirements. Setup consent does not replace those requirements.
Keep affected real-data features blocked when required approval or protection
is unresolved, and continue the synthetic demonstration meanwhile. For personal
use with no external encryption policy, do not require an OS disk-encryption
feature (such as BitLocker) or add extra encryption software as a setup
prerequisite; note whether OS disk encryption is active, briefly disclose the
remaining offline/physical-access risk if the drive is unencrypted and let the
user decide whether to proceed.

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
- Stage status (`pending`, `in_progress`, `passed`, `blocked`, `deferred`),
  evidence location and specific next action or dependency.
- Installation steps, launch commands, startup-worker identity and protected
  configuration/credential references.

Keep private paths/account bindings in protected local configuration, outside
public diagnostics and Git. Label evidence as deterministic tests, actual local
inference, installed runtime, external synthetic integration or user-local
observation. Mark unselected features `not_selected` and deferred hardening
checks `deferred`, not passed.

Report progress, key decisions made, blockers and next steps at meaningful
stages so the user always knows where setup stands and why. On setup pause,
stop changes/new jobs, preserve work, record the resume point and wait. Continue
independent code/tests with synthetic substitutes for unavailable components;
placeholders that always report "blocked" remain unfinished.

## 2. Prepare the host and build one working route

### Install what this computer needs

Assume only the operating system is available. Inspect OS/architecture, CPU,
usable RAM/GPU memory, free disk, relevant tools and permissions using read-only,
content-free probes. Avoid personal-folder sweeps, credential-store enumeration
and full system dumps. Verify existing software before reusing it.

Choose a small, maintained stack suited to the host, with transactional state,
an installed launcher and a local reviewer; no specific technology is required.
Separate intake, scrubbing, release policy, private storage, published-copy
storage, worker controls and UI responsibilities. Add external transports only
for the selected route. After inspecting the host, share a brief plain-language
summary of what you found, the software stack and interface style you recommend,
and why it fits this computer; confirm the user is comfortable with that
direction before installing major runtimes or building out the application.

Resolve dependencies in order. Bootstrap with an available OS shell or native
installer, not a missing interpreter. Install the runtime before its environment
and packages, then application dependencies, inference runtime and weights.
Install Git, compilers, drivers or extra package managers only when needed.

Use current official documentation and trusted sources. Verify published
signatures or digests where provided, inspect downloaded scripts before running
them and never pipe remote responses directly into a shell. Pin dependencies in
a lock/manifest. If a source cannot be trusted, select a verifiable alternative
or record the blocker. Never disable TLS checks, antivirus, firewall, updates or
organization controls. *(Hardening: audit transitive dependency install hooks
and run formal security-advisory checks before unattended, shared or regulated
use.)*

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
the OS, UI, context cache and other applications. Before installing the runtime
or downloading large model weights, explain in plain language why you
shortlisted those candidates, what the chosen local model does on the computer
and any practical tradeoffs (such as download size, memory use, speed or
scrubbing accuracy) so the user can approve or adjust the choice. Verify
complete weights with pinned artifact identity and quantization. Prefer
non-executable weight formats; do not enable remote/custom model code as a
shortcut. Inspect and obtain applicable authorization for genuinely necessary
custom code.

Run inference in-process or over a local loopback transport. For a server, bind
numeric loopback, bypass proxies, reject remote routing/redirects, disable cloud
fallback and verify the actual listener and inference route. Use that runtime's
documented controls, not another product's environment variables. Coordinate
shared-service restarts. Give the scrubber no shell/browser tools or
mailbox/cloud credentials. *(Hardening: restrict/authenticate local clients and
browser origins where the runtime or a local proxy supports it—loopback alone is
not authentication on shared or regulated hosts.)*

Test real inference using invented messages before real intake. On the same
labeled corpus, measure identifier misses, mandatory holds, useful meaning
retained, schema failures, exception rate, practical latency and memory use. Set
thresholds before tuning: zero known identifier leaks in the suite, all
mandatory holds caught and all designated routine examples usefully processed.
Derive labeled release/hold/ignore cases from the recorded privacy rules and
invented workload scenarios. Record concrete latency and exception-rate targets
before tuning; ask only for unresolved user tradeoffs. Compare additional
candidates as needed; a download/listing is not a quality test. *(Hardening:
benchmark cold/warm latency and sustained throughput when high-volume or
unattended operation is planned.)*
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

## 3. Copy and scrub email automatically on this computer

### Keep source access and private state local

Never dive straight into an email provider's developer console or sign-in setup.
Before starting enrollment, explain in plain language what this stage does and
how the pieces fit together: the email provider supplies source messages, the
local runtime/model scrubs them on this computer, and the chosen AI reads only
released copies. Explain the practical connection options for the user's email
provider and the reasoning behind your recommendation — preferring narrow
read-only OAuth access over broader credentials, while noting supported
alternatives (such as an app password where allowed, or starting with a local
synthetic test first) and their tradeoffs in security and setup effort. Confirm
which route the user wants before opening external account tools.

For Gmail desktop OAuth, before asking the user to open Google Cloud, explain
why Google Cloud is involved at all: Google requires registering a personal
Desktop app there simply to identify the local app for narrow read-only Gmail
sign-in; it does not host the workspace, store mail or supply the scrubbing
model. Outline the few steps involved and confirm the user wants to continue,
then follow the current
[official setup guidance](https://developers.google.com/workspace/gmail/api/quickstart/python)
one step at a time, explaining the purpose of each step (reusing an approved
registration or setting up the project/API, consent screen and Desktop app
client) as you go. Keep downloaded client configuration in protected local state.

Enroll the selected account through supported system-browser/device sign-in or
secure local credential entry. Use established authentication libraries, narrowest
supported read-only scopes, verified TLS and expected-account binding. Explain
broader required scopes before consent and still enforce read-only behavior in
code. Native OAuth requires
PKCE, request/callback binding and a short-lived loopback callback. Keep codes,
tokens and callback URLs out of logs and your context. Use the platform credential
store; configuration holds references, not secrets.

After sign-in, verify the expected account and selected folder/label exist before
starting intake. Guide creation of a missing folder/label with applicable user
authority; never fall back to the inbox or broaden scope. Show connection outcome
and actionable fixed errors persistently, separately from inbox/queue status.
Test missing folders/labels and failed enrollment so routine refreshes cannot
hide errors.

Test retrieval/renewal under the actual worker account. Wrong-account renewal
pauses the source instead of reusing its cursor. Check official provider guidance
for enrollment, stable IDs and cursors. Endpoints/proxies come from approved
configuration, never email/model text. Reject invalid TLS and redirects that
could forward credentials to unexpected origins.

Keep private data isolated by location and permissions: put private databases,
source references, candidates, review drafts, maps and backup staging in
dedicated user-only directories outside source folders, AI-accessible paths and
cloud-sync roots. Verify user-only permissions and path isolation across
temporary files, journals/WAL, indexes, crash dumps and backup staging. Verify
at-rest encryption only where an organizational/regulated requirement or user
choice calls for it; on a personal computer without OS disk encryption,
disclose the offline/physical-access risk instead of blocking real intake or
adding custom encryption software. Block real intake if required isolation,
permissions or applicable encryption protection is absent. Disable content
tracing, analytics, debug body dumps and automatic crash uploads. Protect
released data too; it can still be sensitive.

Avoid caching originals when stable retrievable references suffice. Keep any
necessary cache inside the isolated private state with bounded retention,
missing-source behavior and at-rest encryption when required. Keep credentials
in the platform credential store and out of renderer/inference processes.
Explain that these controls cannot protect against a compromised OS or equally
privileged local malware.

### Make intake durable and read-only

Watch the selected folder/label with bounded polling, an explicit start cursor
and separately bounded backfill. Copy without marking read, moving, deleting or
replying. For IMAP use read-only access and BODY.PEEK; unread flags are not durable
cursors. Use supported equivalent behavior for other providers.

Persist unique source identity/discovery before advancing checkpoints, and
deduplicate polls/retries transactionally so restarts neither lose nor duplicate
mail. For IMAP, store account, mailbox, `UIDVALIDITY` and `UID`. Progress beyond
one batch: imported items must not starve later messages. Preserve
queues/cursors on network failure, expired credentials and crashes; back off
with bounded retries. Never guess missing or moved originals by sender/subject,
and preserve prior release/review records. *(Hardening: implement and test
automated IMAP `UIDVALIDITY`-reset reconciliation, crash-between-cursor-commit
fault injection, and export-rebinding byte/fingerprint reconciliation—holding
changed or ambiguous files rather than accepting a new file because it occupies
the old path.)*

Bound input bytes, parser nesting, decoded text, queue size and processing time.
Process subject and supported body together, supporting `text/plain` and locally
sanitized `text/html` (including HTML-only mail). Never silently truncate history
or ignore a substantive subject because the body is empty. Never fetch tracking
pixels, remote resources or links automatically; strip remote image tags,
filenames, URLs and `alt`/`title` text so embedded metadata cannot leak.

Classify non-text MIME parts deterministically rather than holding every
decorative email part or blindly trusting `Content-Disposition: inline`:

- **Auto-strip by default (recording the strip privately, never publishing
  filenames or `alt` text):** small `cid:`-referenced decorative inline images
  inside `multipart/related` (such as signature logos and icons) that pass
  bounded header inspection within conservative byte and pixel-dimension limits
  or appear only inside stripped signature/quoted blocks, plus detached
  cryptographic signatures (`application/pkcs7-signature`,
  `application/pgp-signature`). Allow strict-mode users to hold every email
  with any inline image instead.
- **Hold until a specifically implemented and tested local extraction route
  exists:** malformed MIME, oversized messages, real attachments (PDFs, Office
  documents, archives, audio/video, standalone photos), **any** non-image part
  even when labeled `inline` (such as inline PDFs from Apple Mail), unreferenced
  or larger inline images (such as pasted screenshots or inline photos), images
  in messages with little or no text, opaque/encrypted MIME (`application/pkcs7-mime`),
  forwarded message attachments (`message/rfc822`), and calendar invites
  (`text/calendar`, `.ics`) unless a tested local `.ics`-to-text scrubbing route
  is enabled.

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

Process informational email too, unless the user explicitly excludes it; never
silently restrict publication to actionable requests or a work category.

Atomically record release and its publication queue entry, binding exact content
digest/version, model/prompt/audit/policy versions and destination. Recheck those
bindings, policy validity and stops before publication. Edits/revoked rules
invalidate unpublished releases. Invalid/incomplete output creates no released
artifact. Shadow mode records would-release/would-hold privately without exposing
real copies to AI.

## 4. Give the AI access to processed copies only

### Deliver a concrete destination and reading method

Explain the practical ways the user's AI can read processed copies (such as a
local read-only folder, a narrow authenticated read service or an isolated
export), why you recommend one route for safety and ease of use, and confirm the
user's preference before building it. Provide its exact local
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

The coding agent running setup normally has broad user privileges and is not
expected to isolate itself in place; configure a separate, narrower reading route
for daily use. Inspect the reading AI's full active toolset and runtime
environment (filesystem, shell, search, connectors and network) so it can read
only the released destination and cannot reach private state, OS credential
stores, private reviewer routes, databases or local services.

Recommend the simplest pattern that matches the user's chosen AI and host:

1. **Released-only export to a browser chat or project:** export clean allowlisted
   files or bundles for a web AI with no local disk or loopback access.
2. **No-shell desktop client with a narrow read-only connector:** connect a desktop
   client that has shell, broad filesystem and computer-use tools disabled to a
   read-only local connector (such as a scoped MCP server or token-authenticated
   read-only endpoint) locked to the released folder.
3. **Container- or VM-wrapped CLI agent:** launch a CLI agent in a container or VM
   with only the released folder mounted read-only, no home or private mounts and
   host-loopback/gateway access blocked.
4. **In-app tool-less session:** query released copies inside the workspace using
   the installed local model (or an optional section 9 API) with no filesystem,
   shell or mailbox tools.

Avoid ad-hoc second-OS-user workarounds on consumer desktops; use a separate OS
account only where the OS and reading client cleanly support it and private
local services stay authenticated. Do not count prompt rules, folder names,
separate UI tabs, ignore files, read-only file flags, write-only sandboxes that
still allow host reads, or a narrow connector inside a client that still exposes
shell, broad file or computer-use tools as isolation. Explain any required
permission change and obtain applicable authority.

Obtain and test the user's choice; leave access blocked without an acceptable
route and continue independent implementation. Never grant original-mail access
silently or use a broadly privileged setup session as proof of isolation.
Separate that session from private runtime content before real intake; use
content-free diagnostics and user-local support checks.

Plant synthetic canaries in originals, candidates, holds, maps and private logs.
Test with the actual reading client's full enabled toolset, not just a connector
in isolation. Prove released content is readable and private canaries cannot be
retrieved through file access, traversal, symlinks/junctions, search, other
enabled tools, connector expansion, container host-gateway routes or private UI
routes. Inspect exported bytes for excluded metadata. Record permissions/results,
not private content. Fail this stage if the AI route reaches private stores.

If the route uploads copies, verify current service permissions, retention/training
settings and relevant organizational conditions. Keep credentials/destinations
local. Local read-only use needs no paid API. Remote destinations never receive
originals or holds.

## 5. Provide a private place to review messages

Install an easy-to-open local review interface. For each hold show the reason in
everyday language. Let the user view the original locally, inspect/edit the
proposed copy, retry after repair or reject it. Preserve drafts; explain missing
originals instead of substituting other messages. Keep review state outside every
AI export, search and connector route.

Make previews inert: escape HTML/Markdown/scripts, disable remote loads and
automatic links, and prevent privileged renderer bridge calls. Keep credentials
out of page context. For a local web UI, bind numeric loopback only, require
local authentication, validate `Host`/origin headers and protect state-changing
requests (and WebSockets where used) against CSRF. Test hostile email content in
previews. Do not expose a LAN listener, tunnel or remote reviewer as a
convenience. *(Hardening: run dedicated cross-origin and DNS-rebinding attack
tests against the local web UI.)*

Every correction/retry passes the full scrub, audit and release policy, without
a "reviewed" bypass. Bind decisions to current content/policy versions so stale
edits are not silently applied. Failed checks preserve drafts privately and
explain remaining problems. Rejection records a durable decision so polling does
not recreate the hold. *(Hardening: add automated concurrent-edit and
stale-click race tests.)*

Notifications contain counts/opaque references only. Have the user inspect real
originals here, never through setup-agent screenshots, tool results or chat.
Request a fixed outcome such as "passed" or "still held".

## 6. Make checking, pausing and resuming dependable

Install a launcher with **Status**, **Pause**, **Resume** and **Stop**, plus
equivalent commands verified from a new process. Daily use needs no coding agent.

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
waits. Coordinate pause acknowledgement with worker dispatch/publication so new
jobs and publications cannot start after acknowledgement. *(Hardening: add
concurrent worker-claim race tests.)*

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
Before installing a background startup mechanism, explain how it will run (for
example, starting at login versus running unattended), why you recommend that
option and how the user can stop or disable it, then confirm they want it
enabled. Install the appropriate user-scoped startup mechanism with absolute
paths and the intended non-admin identity, verifying credential and
private-state access under that identity. No passwords in job arguments. Test
restart/reopen and missing-model startup, preserving pauses and pending work
throughout. *(Hardening: verify full OS reboot/login and sleep/wake survival
where unattended operation is expected.)*

Bound input/output sizes, retries, inference duration, concurrency, queues and
cache/log retention; never silently evict pending work or receipts. *(Hardening:
add disk-full backpressure and model-hang fault injection, keeping status/stop
responsive without killing unrelated processes or changing host security.)*

### Provide recovery and maintenance

Make setup idempotent; validate effective configuration before side effects,
reject wrong accounts while preserving prior configuration and pauses, and
invalidate affected checks when installed code, model, policy or destination
changes. Provide a simple private backup/export path for transactional state,
configuration, maps, decisions and receipts—encrypted whenever backups leave the
local machine, use synced or external storage, or are covered by an encryption
requirement—and note how to re-enroll credentials without casual secret exports.

**Hardening (deferred on personal laptops until needed for unattended,
long-running or regulated use):** define formal configuration
precedence/provenance checks, test isolated-root restore without the old runtime
directory (with intake, publication, external submissions and startup workers
disabled, verifying restored holds and source bindings), reconcile stale
snapshots against newer surviving records/provider history so old outboxes or
approvals never replay automatically, and rehearse update migrations and
compatible rollbacks before upgrades.

### Report problems during setup and daily use

Split issue reporting cleanly between coding-agent sessions and standalone daily
use so daily operation still needs no coding agent and neither the local
scrubbing model nor the isolated reading AI ever receives shell/CLI tools or
issue-tracker credentials. Route playbook problems to
https://github.com/ZackHanson/scrubbed-workspace/issues and implementation
problems to the implementation's established support destination.

Every draft—whether prepared by a coding agent or by the app—uses invented
reproduction data, broad OS/architecture, public versions and fixed error
categories only. Omit messages, candidates, account IDs, personal paths,
credentials, raw logs/configuration and private screenshots. Never automatically
upload diagnostics or put private data in URLs.

- **During setup or an agent-assisted support session:** the coding agent
  handles reporting directly, including setup failures before the workspace can
  launch. It investigates with invented data, searches existing issues using
  safe terms, prepares the title and body, and shows the exact draft and
  destination in a local preview. It reuses valid authorization covering the
  report and destination or asks the user to authorize submission, then verifies
  access and files the issue or updates a matching issue through an
  authenticated tool (such as a connector or CLI). Confirm the result and give
  the user the issue link; if the result is uncertain, check the destination
  before retrying to avoid duplicate posts. If submission is blocked, keep the
  draft locally, explain the blocker and try other available authorized
  submission methods; offer manual submission only as a last resort after ruling
  out available authorized AI options, giving the exact destination and
  ready-to-paste title and body while keeping the report marked as a draft until
  submission is confirmed.
- **During ongoing daily use (inside the installed app):** **Report a problem**
  runs deterministically with plain app code—no coding agent, scrubber tools,
  issue-tracker credentials or automatic network calls. It generates, previews
  and saves a safe local draft with the right destination and ready-to-paste
  title and body so the user can either hand that safe draft to a coding agent
  for AI-assisted filing or submit it directly at the listed destination.

## 7. Verify the core installation before real use

Build a labeled synthetic corpus with invented people, reserved example domains
and fake credentials. Include routine/informational email, subject-only
requests, varied wording, long history, identifying combinations, hostile
instructions, malformed inputs, HTML-only mail with remote tracking pixels,
decorative `cid:` signature logos (with identifying filenames/`alt` text),
pasted inline screenshots, inline and attached PDFs/photos, calendar invites,
detached cryptographic signatures and mandatory holds. Invite the user to
describe a few invented scenarios if they have specific edge cases, and keep
failures as regression tests. *(Best-effort / hardening: when an independent
evaluator or user can supply a separate unseen acceptance subset, hold it back
from tuning to measure generalization.)*

Bind evidence to installed bytes and effective configuration.

### Required checks before real use (Core)

Every check below is mandatory before activating real mail. Never weaken, fake
or skip these gates:

| Check | Required evidence |
| --- | --- |
| Bootstrap & host isolation | Initial inventory, verified installs from official sources, new-process launcher, safe rerun, non-admin runtime, isolated private nonsynced state with user-only permissions (plus verified at-rest encryption where required, or recorded offline-risk disclosure on personal devices), OS credential-store retrieval under worker identity, TLS and wrong-account rejection. Uninstall/cleanup preserves unrelated files and private state. |
| Email intake | More than one batch plus additional mail copied read-only without mutating mailbox state, deduplicated across retries and restart without losing mail, with explicit missing-folder and enrollment-error handling. |
| Local scrubbing | Actual installed inference meets preset zero-known-leak, mandatory-hold, usefulness and acceptable-latency checks on the synthetic corpus. Subject/body meaning, HTML-only mail and informational copies survive; decorative signature images strip without leaking filenames/`alt` text or fetching remote resources; pasted screenshots, inline/attached files, errors and unsupported/uncertain inputs hold and never publish. |
| AI access boundary | Actual reading client's full enabled toolset reads a released copy; private canaries, excluded metadata, histories, traversal/search, host-gateway routes and private services stay inaccessible. Edits and revocation invalidate affected publication. |
| Private review | Demonstrate hold, inert preview (escaped hostile HTML/scripts, no remote loads), correction, failed retry, rechecked release without bypass and durable rejection with invented messages. Holds and unchecked edits never enter the AI destination. |
| Status and controls | Verified **Status**, **Pause**, **Resume** and **Stop** from a new process. Pause blocks new intake and publication and survives restart/reopen; privacy or model failures stop publication without clearing unrelated stops. |
| Issue reporting | Verify both modes with invented data: (1) in the installed app, **Report a problem** deterministically generates and saves a safe, content-free local draft and destination without a coding agent, scrubber tools, credentials or network uploads; (2) in a coding-agent flow with a substitute submission tool, the agent previews a safe draft, submits it after authorization and returns the confirmed issue link, while blocked submissions keep the draft and offer manual submission only after available authorized AI options are ruled out. |
| Selected extensions | Complete section 9's applicable real synthetic integrations, fault, budget and authority tests. Unselected extensions need no accounts/tests. |

### Hardening checks (deferred by default on personal setups)

Do not block a fresh personal setup on these items. Complete them after the core
workspace works when wanted, or require applicable items before real use on
unattended, shared, organizational or regulated hosts. Record each item honestly
as `passed` or `deferred` in the setup receipt and handover—never fake a pass:

| Check | Hardening evidence |
| --- | --- |
| Supply-chain & local-service hardening | Transitive install-hook review, formal dependency-advisory audits, local inference client/origin auth (where supported), and cross-origin / DNS-rebinding attack tests against a local web UI. |
| Intake & provider edge cases | Automated IMAP `UIDVALIDITY`-reset reconciliation, crash-between-cursor-commit fault injection, and export-rebinding byte/fingerprint reconciliation. |
| Fault injection & lifecycle survival | Disk-full backpressure simulation, model-hang timeouts, concurrent worker-claim and stale-click race tests, full OS reboot/login and sleep/wake survival tests, and sustained-throughput benchmarking. |
| Recovery & rollback drills | Isolated-root backup restore without old runtime paths, stale-snapshot / outbox-replay reconciliation, and migration/rollback rehearsal. |
| Unseen acceptance evaluation *(best-effort)* | Evaluate against a separate unseen acceptance subset authored by an independent evaluator or user when available. |
| Clean-target bootstrap qualification | Qualify fresh-OS setup on an actual clean target before claiming broader installer readiness; label simulated missing tools separately. |

Require positive traffic: a useful automatic release and actual AI read must
succeed. An empty workspace or a system holding everything fails even if it leaks
nothing. Report corpus size, outcomes, exception rate, usefulness, latency and
resource use. Never lower core gates to obtain a pass.

Separate bugs, deferred hardening checks, unverified qualifications and
user-dependent blockers. Mocks prove only what they exercise, not inference,
provider or installed-startup readiness. Report missing clean-target
qualification; never claim a universal installer. Recheck affected behavior
after changes, preserving unrelated evidence.

## 8. Activate, demonstrate and hand over

Keep real intake and AI publication off during build/tests. Resolve only missing
source, access, privacy, startup or cost decisions, reusing recorded authority.
Record an activation manifest binding installed bytes, effective configuration,
model/prompt/policy versions, enrolled account, worker identity and exact AI
destination/access route. Check all outstanding stops.

Real processing requires authority for the selected source/activation scope and
satisfied privacy/organizational checks. If declined or blocked, stay paused,
demonstrate with synthetic data and report live activation as pending. Do not
pressure the user for real mail.

When authorized, run a small real batch in local shadow mode without AI access.
Have the user inspect scrub quality/holds locally and report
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

Explain which installed local runtime/model performs scrubbing, which service
supplies email and how the selected AI reads released copies. Have the user locate
each relevant application rather than assuming a provider console is the workspace.

Leave a short local user runbook with installed launchers/commands, selected
source scope, AI reading method, review steps, pause semantics, stop reasons and
repair paths. Include startup/sleep behavior, privacy limits, retention,
backup/restore, update/rollback/uninstall and how to report a problem (using
the app's **Report a problem** draft or asking a coding agent to file it). Keep
exact verified bootstrap/resume commands, dependency/model manifests,
developer source, tests and evidence alongside it. Daily operation should not
require reading them.

Report what works, the supporting evidence and what remains to be done.
Distinguish a local synthetic demo, verified source integration, verified AI reading route,
verified startup/recovery and authorized real-data operation. A component milestone
does not establish that the complete workspace is ready; local review alone
does not verify that the AI can read processed copies. Synthetic testing may
complete all four demonstrations without real-data activation. Call it
"installed and tested" only after all four demonstrations pass on the recipient's
installation; "live and operating" requires authorized, user-confirmed real-data
checks. Record pending activation in handover and receipt. Report selected
extensions and their checks separately; unselected extensions are not failures.
Also report which section 7 hardening checks were completed versus intentionally
deferred for a personal setup; deferred hardening checks do not block a personal
"installed and tested" or "live and operating" workspace, but applicable
hardening must be completed before relying on unattended, shared or regulated
operation.

## 9. Add extensions only when selected

Add these features only for a stated user need, keeping all core requirements.

### Cloud work or manual chat export

Ask whether the user wants automatic submission/results or to move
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
