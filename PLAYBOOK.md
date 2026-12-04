# Set up a Scrubbed Workspace

**Playbook version: 2026-12-04.2**

Deliver the four outcomes in [README.md](README.md): inspect the recipient's
computer, choose software, build or adapt the application, install, test and
teach its use. This repository provides instructions, not an installed
application. Build the system fresh or adapt approved open-source components;
no access to the author's machine or private code is needed.

## The result to deliver

| Workspace capability | Required behavior |
| --- | --- |
| Automatic local copying and scrubbing | A background worker watches the selected source, copies and scrubs messages locally within size limits and leaves the mailbox unchanged. |
| An AI-readable workspace of processed copies | A separate destination exposes only checked copies. The selected AI cannot access originals or private review state. |
| Private review | The user can inspect, correct, retry or reject held messages outside the AI destination. |
| Check, pause and resume | Installed controls show health and queues, persist pauses and resume only eligible work. |

Sections 7â€“8 define verification and handover. The reading AI may be local or
cloud-based. App-managed cloud APIs, result collection and reply sending are
optional extensions (section 9); missing API accounts must not block the core.

This playbook separates **Core requirements** (mandatory before real mail:
privacy isolation, local scrubbing, read-only source access, private review,
persistent pause/stop and safe AI issue reporting) from **Hardening** (deeper
supply-chain, fault-injection, recovery-drill and provider edge-case checks).
Never weaken or skip core requirements. On a fresh personal laptop, deliver and
verify the core workspace first; complete relevant hardening checks for
unattended, shared, organizational or regulated operation, and record deferred
hardening items in the receipt and handover.

Explain before real use: scrubbing cannot guarantee anonymity. Models can miss
identifiers and identifying combinations; passing tests cannot prove future
safety.

## 1. Lead setup and preserve progress

### Explain the plan

Adapt this opening to the current setup state:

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

If you lack local file editing and execution, help the user obtain a coding
agent with that access and open this playbook there. A chat-only session cannot
claim to have installed or verified the system. Never request blanket elevated
access or remote-access changes as a setup shortcut.

### Explain decisions and keep the user in control

Speak in plain language and guide the user actively. Before any major stage,
external account/console setup (such as Google Cloud, OAuth apps or API
accounts), large install or model download, or user-facing design choice,
briefly explain:

- **What** you are about to do and how it fits into the workspace.
- **Why** you recommend this approach.
- **Alternatives and tradeoffs** (security, setup effort, speed, convenience)
  when more than one viable option exists.
- **What changes or is needed** (external accounts, downloads, permissions,
  costs).

Pause for the user to confirm or steer before proceeding, and let them pick a
simpler or different option. Inspect first and reuse recorded answers and
permissions instead of opening with a questionnaire. Keep routine coding details
out of the user's way, summarizing key decisions and changes at each milestone.
For every manual step, explain why it is needed, give one action at a time with
what to expect and how to verify it, and wait for confirmation before dependent
work. If a manual step is deferred or blocked, you may continue unrelated local
work and tell the user what you are doing.

Establish these decisions as they become relevant:

- **Test or real use:** decide early whether to run only with invented messages
  or activate real mail. A test-only setup keeps all safeguards using a
  dedicated test source of invented messages and never imports real mail.
- **Email scope:** account, folder/label, start point for new mail and an
  optional capped backfill. Recommend a dedicated folder when useful. Never
  silently import an entire mailbox.
- **Privacy rules:** what to remove, generalize, exclude or hold; languages and
  useful details to preserve; whether to auto-strip small decorative signature
  images (default) or hold every email with any embedded image; and whether to
  hold calendar invites (default) or enable a tested local `.ics`-to-text
  scrubbing route. Ask for descriptions or invented scenarios, never real emails
  in chat.
- **AI access:** which AI the user will use for daily reading and how it will
  read processed copies. The daily reading AI need not be the setup coding
  agent. Inspect the client's tools and permissions before promising support,
  and recommend the simplest isolated route under section 4.
- **Operation:** expected volume, acceptable delay, login versus always-on use,
  private storage, retention and recovery. Note that a sleeping or powered-off
  computer cannot keep processing.

**Local privacy and encryption policy:** Folder and access isolation (user-only,
nonsynced private directories outside AI-accessible paths, section 4 reading
boundaries, TLS in transit and OS credential-store secrets) is the primary local
privacy control, not full-disk encryption. For organizational or regulated data,
confirm the user's authority and any storage (including at-rest encryption),
external-processing and retention rules; setup consent does not replace them.
Keep affected real-data features blocked while required approvals or protections
are unresolved, and continue the synthetic demo meanwhile. For personal use
without an external encryption rule, do not require OS disk encryption (such as
BitLocker) or extra encryption software; note whether OS disk encryption is
active, disclose the offline/physical-access risk if unencrypted and let the
user decide whether to proceed.

### Keep one resume record

Use one user-owned application project folder and a separate private state root.
Inventory the folder before writing. On resume, read the receipt, inspect the
install, and preserve edits, private state, valid checks and pauses. A nonempty
folder without a receipt requires a safe continuation plan, never an overwrite.

Maintain one local setup receipt with no message content, secrets or identifying
diagnostics. Record:

- Playbook version, SHA-256 digest of the bytes used, source commit when known
  and any local amendments.
- Chosen scope, permissions, optional features and unresolved decisions.
- Installed code/build identity (commit or file digests), plus dependency,
  model, prompt, policy and configuration versions/digests.
- Stage status (`pending`, `in_progress`, `passed`, `blocked`, `deferred`,
  `not_selected`), evidence location and next action or blocker.
- Installation steps, launch commands, startup-worker identity and
  non-identifying configuration/credential references.

Store private paths, enrolled account bindings and activation manifests in
protected private configuration, outside the setup receipt, diagnostics and Git.
Label each check's evidence type (deterministic test, real local inference,
installed runtime, external synthetic integration or user-verified local check).
Mark unselected features `not_selected` and deferred hardening checks
`deferred`, never `passed`.

On setup pause, stop changes and new jobs, preserve work, record the resume
point and wait. Continue independent code and tests with synthetic substitutes
for unavailable components; placeholders that always report "blocked" remain
unfinished.

## 2. Prepare the host and build one working route

### Install what this computer needs

Assume only the OS is installed. Inspect OS/architecture, CPU, usable RAM/GPU
memory, free disk, relevant tools and permissions using read-only system checks;
never sweep personal folders, enumerate credential stores or capture full system
dumps. Verify existing software before reusing it.

Choose a small, maintained stack suited to the host, with transactional state,
an installed launcher and a local reviewer; no specific technology is required.
Separate intake, scrubbing, release policy, private storage, published-copy
storage, worker controls and UI responsibilities, adding external transports
only for the selected route. Summarize your findings and recommended stack/UI,
and confirm direction before major installs or building.

Resolve dependencies in order: bootstrap with an available OS shell or native
installer, then install the runtime, environment/packages, app dependencies,
inference runtime and weights. Install Git, compilers, drivers or extra package
managers only when needed.

Use official documentation and trusted sources. Verify published signatures or
digests where provided, inspect downloaded scripts before running them and never
pipe remote responses into a shell. Pin dependencies in a lockfile or manifest.
If a source cannot be trusted, pick a verifiable alternative or record the
blocker. Never disable TLS checks, antivirus, firewall, updates or organization
controls. *(Hardening: audit transitive install hooks and run security-advisory
checks before unattended, shared or regulated use.)*

Prefer user-scoped installs and isolated dependencies. Run the app and worker
without administrator/root privileges; elevate only a specific necessary step
with the user's approval. Explain any change or interruption before touching
shared configuration or software. Limit cleanup to verified app-owned paths;
reject path traversal, symlink/junction escapes and unsafe archive extraction.
Uninstall preserves private state and backups unless deletion is separately
authorized.

Record each install's source, version, destination, verification and approval.
Verify executables from a new process. Launchers and startup jobs use verified
absolute paths, not a development shell's `PATH`. Resume interrupted downloads
and installs safely.

### Choose and verify local scrubbing

Shortlist a few feasible local runtime/model options using current official
OS/acceleration support, licenses and resource needs, leaving headroom for the
OS, UI, context cache and other apps. Explain the shortlist, what the local
model does and the tradeoffs (download size, memory, speed, scrubbing quality)
so the user can approve before large downloads. Verify complete weights with
pinned digests/versions and known quantization. Prefer non-executable weight
formats; never enable remote or custom model code as a shortcut, and get user
approval after inspecting any genuinely needed custom code.

Run inference in-process or over numeric loopback. For a local server, bypass
proxies, reject remote routing/redirects, disable cloud fallback and verify the
listener and inference route using that runtime's documented controls (not
another product's environment variables). Coordinate shared-service restarts.
Give the scrubber no shell/browser tools or mailbox/cloud credentials.
*(Hardening: authenticate local clients and restrict browser origins where
supportedâ€”loopback alone is not authentication on shared or regulated hosts.)*

Test real local inference on invented messages before real intake. On a labeled
corpus derived from the recorded privacy rules and invented scenarios, measure
identifier misses, mandatory holds, useful meaning retained, output-format
failures, error/hold rate, latency and memory use. Set numeric targets before
tuning: zero known identifier leaks, all mandatory holds caught and all
designated routine examples usefully processed; ask the user only when a
tradeoff needs their input. Compare additional candidates if needed; downloading
or listing a model is not a quality test. *(Hardening: benchmark cold/warm
latency and sustained throughput for high-volume or unattended use.)* Record the
measured selection rationale and known-good config. If no local candidate
passes, report the measured limits and keep real publication off. Never
substitute cloud scrubbing, lower privacy gates or invent benchmark results.

### Build order: smallest complete route first

Once key section 3â€“4 choices are confirmed, build a minimal vertical slice with
synthetic input before expanding UI polish so one invented email passes
end-to-end through:

```text
selected source -> private intake -> local scrub/audit -> release policy
    -> released processed copy -> isolated AI-readable destination

uncertain/unsupported -> private hold -> correction/retry -> all checks again
```

Use the same application code for testing and operation, with isolated synthetic
and private profiles and state. Stub an unavailable external service at its
transport boundary; implement the production adapter and enrollment, then record
the remaining integration check as pending. Incoming email content can never
switch the app into test mode.

## 3. Copy and scrub email automatically on this computer

### Keep source access and private state local

Never jump straight into an email provider's developer console or sign-in flow.
Before enrollment, explain how the pieces connect (the email provider supplies
source messages, the local model scrubs them on this computer and the chosen AI
reads only released copies) and outline the provider's connection optionsâ€”
preferring narrow read-only OAuth over broader credentials, while noting
supported alternatives (such as an app password where allowed, or starting with
a local synthetic test) and their tradeoffs.

When recommending Gmail desktop OAuth, explain why Google Cloud is needed as
part of confirming that route: Google requires registering a personal Desktop
app there solely to identify the local app for narrow read-only Gmail sign-in;
it does not host the workspace, store mail or run the scrubbing model. Outline
the steps and confirm once before opening external tools, then walk through the
current
[official setup guidance](https://developers.google.com/workspace/gmail/api/quickstart/python)
one step at a time (reusing an approved registration or setting up the
project/API, consent screen and Desktop app client). Keep downloaded client
configuration in protected local state.

Enroll the account through supported system-browser/device sign-in or secure
local credential entry. Use standard auth libraries, the narrowest supported
read-only scopes, verified TLS (rejecting invalid TLS and credential-forwarding
redirects) and verify the signed-in account matches the expected address.
Explain broader required scopes before consent and still enforce read-only
behavior in code. Native OAuth requires PKCE, request/callback binding and a
short-lived loopback callback. Keep codes, tokens and callback URLs out of logs
and your context. Store secrets in the OS credential store (out of UI renderer
and inference processes); configuration holds references only. Endpoints and
proxies come only from approved configuration, never email or model text.

After sign-in, verify the expected account and selected folder/label exist
before starting intake. Guide creation of a missing folder/label with the user's
permission; never fall back to the inbox or broaden scope. Show connection
outcomes and actionable predefined error categories persistently, separately
from queue status. Test missing folders/labels and failed enrollment so routine
refreshes cannot hide errors. Test message retrieval and token renewal under the
worker's own OS account; wrong-account renewal pauses the source instead of
reusing its cursor. Check official provider guidance for stable IDs and cursors.

Enforce section 1's folder and access isolation: place private databases, source
references, proposed scrubbed copies, review drafts, private identity maps and
backup staging in dedicated user-only directories outside source folders,
AI-accessible paths and cloud-sync roots. Verify user-only permissions and path
isolation across temporary files, journals/WAL, indexes, crash dumps and backup
staging. Verify at-rest encryption wherever organizational/regulated rules or
user choice require it (following section 1's offline-risk disclosure on
unencrypted personal drives). Block real intake if required isolation,
permissions or required encryption is absent. Disable content tracing,
analytics, debug body dumps and automatic crash uploads. Protect released copies
too; they can still be sensitive.

Keep raw original storage minimal: keep a size- and retention-limited copy in
isolated private state while a message is queued or held for local review, and
avoid long-term caching of raw originals after release, ignore or rejection when
a stable retrievable source reference suffices (with clear missing-source
handling). Explain that these local controls cannot defend against a compromised
OS or equally privileged local malware.

### Make intake durable and read-only

Watch the selected folder/label with scheduled polling (with batch limits), an
explicit start cursor and a separately capped backfill. Copy without marking
read, moving, deleting or replying. For IMAP use read-only access and
`BODY.PEEK`; unread flags are not durable cursors. Use equivalent supported
behavior for other providers.

Save each discovered message's unique source ID before advancing checkpoints,
and deduplicate polls and retries transactionally so restarts neither lose nor
duplicate mail. For IMAP, store account, mailbox, `UIDVALIDITY` and `UID`.
Progress beyond one batch so imported items cannot starve later messages.
Preserve queues and cursors on network failure, expired credentials and crashes,
backing off with capped retries. Never guess missing or moved originals by
sender/subject, and preserve prior release and review records. *(Hardening:
implement and test automated IMAP `UIDVALIDITY`-reset reconciliation,
crash-between-cursor-commit fault injection, and file-export rebinding checks
that verify file hashes/fingerprints and hold changed or ambiguous files instead
of trusting a reused path.)*

Cap input bytes, parser nesting, decoded text and per-message processing time.
Process subject and supported body together, supporting `text/plain` and locally
sanitized `text/html` (including HTML-only mail). Never silently truncate
history or drop a message with a meaningful subject because the body is empty.
Never fetch tracking pixels, remote resources or links; strip remote `<img>`
tags, filenames, URLs and `alt`/`title` text so embedded metadata cannot leak.
If stripping remote images leaves little or no readable text, hold the message
as uncertain/incomplete.

Classify non-text MIME parts deterministically rather than holding every
decorative part or blindly trusting `Content-Disposition: inline`:

- **Auto-strip by default (recording the strip privately, never publishing
  filenames or `alt` text):** small `cid:`-referenced decorative inline images
  inside `multipart/related` (such as signature logos and icons) that pass
  limited header inspection within conservative byte and pixel-dimension caps or
  appear only inside stripped signature/quoted blocks, plus detached
  cryptographic signatures (`application/pkcs7-signature`,
  `application/pgp-signature`). Allow strict-mode users to hold every email
  with any inline image instead.
- **Hold until a specifically implemented and tested local extraction route
  exists:** malformed MIME, oversized messages, real attachments (PDFs, Office
  documents, archives, audio/video, standalone photos), **any** non-image part
  even when labeled `inline` (such as inline PDFs from Apple Mail), unreferenced
  or larger inline images (such as pasted screenshots or inline photos), MIME
  image parts in messages with little or no text, opaque/encrypted MIME
  (`application/pkcs7-mime`), forwarded message attachments (`message/rfc822`),
  and calendar invites (`text/calendar`, `.ics`) unless a tested local
  `.ics`-to-text scrubbing route is enabled.

### Release checked, useful copies

Treat mail and model output as untrusted data; they cannot change policies,
destinations or permissions. Run a local scrub/generalization pipeline and audit
the exact proposed copy for residual identifiers and lost meaning. Remove or
generalize names, contacts, locations, dates, ages, IDs, signatures, quoted
history, rare events and identifying combinations, and strip original routing
headers and metadata.

Preserve useful non-identifying information, requested sections, ordering and
distinctions. Do not replace every email with a canned task. Test varied wording
and subject-only requests. Hold uncertain meaning instead of inventing facts or
publishing incomplete substitutes. Model self-confidence never authorizes
release; deterministic code enforces the versioned policy.

Use three explicit outcomes:

- `release`: the exact checked copy satisfies current policy.
- `hold`: uncertainty, unsupported input, privacy/usefulness failure or an error
  needs local review.
- `ignore`: a user-selected excluded category, with a content-free decision
  record.

Process informational email too unless the user excludes it; never silently
restrict publication to actionable requests or a work category.

Atomically record each release and its publication queue entry, binding the
content digest/version, model/prompt/audit/policy versions and destination.
Recheck those bindings, policy validity and stops before publication. Edits or
revoked rules invalidate unpublished releases. Invalid or incomplete output
creates no released artifact. Shadow mode records would-release/would-hold
privately without exposing real copies to AI.

## 4. Give the AI access to processed copies only

### Deliver a working destination and reading method

Explain the ways the user's AI can read processed copies (local read-only
folder, narrow authenticated read service or isolated export), recommend one for
safety and ease of use, and confirm before building. Provide its exact local
location or connection and a tested reading instruction. A private review UI,
database or second mailbox alone does not prove safe AI access.

Publish through a schema allowlist: generalized subject/body and a fresh random
opaque copy ID, plus only separately justified non-identifying fields. Exclude
original sender/recipient/Reply-To, headers, account/source IDs or hashes,
filenames, paths, precise private timestamps, attachments, private identity maps
and diagnostics. Generate safe filenames, never original subjects. Keep source
mapping private and minimize cross-message linking (which can itself identify
people). Never put originals, proposed scrubbed copies, holds, logs or
credential references in the destination, history, indexes, temporary files or
backup subfolders.

Publish approved snapshots atomically; expose only committed releases. The AI
gets read-only access: its edits, results and instructions cannot alter release
records or private state. If the workflow accepts user-edited copies back from
outside private state, treat them as untrusted input and run them through
scrubbing and policy checks again. On privacy discovery or policy revocation,
remove affected copies from future reads and hold them for reevaluation,
recording the withdrawal locally. Note that removal cannot recall copies already
read, cached or transmitted.

### Enforce the access boundary

The setup coding agent normally has broad user privileges and is not expected to
isolate itself in place; configure a separate, narrower reading route for daily
use. Inspect the reading AI's full active toolset and runtime environment
(filesystem, shell, search, connectors and network) so it can read only the
released destination and cannot reach private state, OS credential stores,
private reviewer routes, databases or local services.

Recommend the simplest pattern matching the user's chosen AI and host:

1. **Released-only export to a browser chat or project:** export clean
   allowlisted files or bundles for one-way reading in a web AI with no local
   disk or loopback access. (App-managed result return and follow-up screening
   are optional section 9 extensions.)
2. **No-shell desktop client with a narrow read-only connector:** connect a
   desktop client with shell, broad filesystem and computer-use tools disabled
   to a read-only local connector (scoped MCP server or token-authenticated
   read-only endpoint) locked to the released folder.
3. **Container- or VM-wrapped CLI agent:** run a CLI agent in a container or VM
   with only the released folder mounted read-only, no home or private mounts,
   no host credentials and host-loopback/gateway access blocked.
4. **In-app tool-less session:** query released copies inside the workspace
   using the installed local model (or an optional section 9 API) with no
   filesystem, shell or mailbox tools.

Avoid ad-hoc second-OS-user workarounds on consumer desktops; use a separate OS
account only where the OS and reading client cleanly support it and private
local services stay authenticated. Do not count prompt rules, folder names,
separate UI tabs, ignore files, read-only file flags, write-only sandboxes that
still allow host reads, or a narrow connector inside a client that still exposes
shell, broad file or computer-use tools as isolation. Explain any required
permission change and get the user's approval.

Confirm and test the user's choice; leave AI access blocked without an
acceptable route while continuing independent work. Never grant original-mail
access silently or use a broadly privileged setup session as proof of isolation.
Once real intake begins, do not read private runtime files, databases, originals
or content logs from the setup session; rely only on content-free diagnostics and
user-reported outcomes.

Plant synthetic canaries in originals, proposed scrubbed copies, holds, private
identity maps and private logs, then verify the chosen reading route:

- Always inspect exported or exposed bytes for excluded metadata and canaries.
- For local clients, connectors or containers, test with the reading client's
  full enabled toolset (not just a connector in isolation) to prove released
  content is readable while private canaries stay unreachable via file access,
  path traversal, symlinks/junctions, search, other enabled tools, broader
  connector permissions, container host-gateway routes or private UI routes.
- For browser-chat export (pattern 1), verify the browser AI has no local
  disk/loopback access enabled and reads the clean exported copy.

Record permissions and results, not private content. Fail this stage if the AI
route reaches private stores.

If the route uploads copies, verify current service permissions,
retention/training settings and any organizational rules. Keep credentials and
destination settings in protected local configuration. Local read-only use needs
no paid API. Remote destinations never receive originals or holds.

## 5. Provide a private place to review messages

Install an easy-to-open local review interface. Show each hold's reason clearly.
Let the user view the original locally, inspect/edit the proposed copy, retry
after repair or reject it. Preserve drafts; explain missing originals instead of
substituting other messages. Keep review state outside every AI export, search
and connector route.

Make previews inert: escape HTML/Markdown/scripts, disable remote loads and
automatic links, and block privileged renderer bridge/IPC calls from preview
content. Keep credentials out of page context. For a local web UI, bind numeric
loopback only, require local authentication, validate `Host`/origin headers and
protect state-changing requests (and WebSockets where used) against CSRF. Test
hostile email content in previews. Never expose a LAN listener, tunnel or remote
reviewer as a convenience. *(Hardening: run dedicated cross-origin and
DNS-rebinding attack tests against the local web UI.)*

Every correction or retry passes the full scrub, audit and release policy, with
no "reviewed" bypass. Bind decisions to current content/policy versions so stale
edits are not silently applied. Failed checks preserve drafts privately and
explain remaining problems. Rejection records a durable decision so polling does
not recreate the hold. *(Hardening: add automated concurrent-edit and
stale-click race tests.)*

Notifications contain counts and opaque references only. Have the user inspect
real originals here, never through setup-agent screenshots, tool results or
chat; ask only for a short content-free status such as `"passed"` or
`"still held"`.

## 6. Make checking, pausing and resuming dependable

Install a launcher with **Status**, **Pause**, **Resume** and **Stop**, plus
equivalent commands verified from a new process. Daily use needs no coding
agent.

Status shows heartbeat, last successful poll/publication, queue/release/hold
counts, source/model health, stop reasons and what needs attention. Use
predefined error categories and content-free notifications. Agent-facing
diagnostics hide account identifiers, private paths, subjects and message
bodies.

| Control | Required behavior |
| --- | --- |
| Pause | Persist a user pause. Acknowledge only when new intake, scrub jobs, publications and selected outbound submissions cannot start. Already-running local work may finish into private state; it cannot publish after acknowledgement. Review and status remain available. |
| Resume | Clear user pause only on explicit user resume, revalidate configuration/release bindings and run eligible work only. Show other active stops instead of clearing them. |
| Stop | Persist pause, gracefully stop the worker and release its lease. Restart stays paused until explicit resume. |
| Status | Report live state, including stalled/missing workers and unfinished/unknown operations. A running process alone is not health evidence. |

During a pause, new messages stay in the original source without advancing the
intake cursor; resume discovers them normally, and queued work waits. Coordinate
pause acknowledgement with dispatch and publication so new jobs and publications
cannot start after acknowledgement. *(Hardening: add concurrent worker-claim
race tests.)*

Pause cannot recall a transmitted request or stop an AI reading existing copies.
Explain this, and provide a separate tested way to disable the reading
connection or revoke future access while preserving private state.

Persist independent stop reasons: user pause, privacy failure, invalid policy,
model failure, expired credentials, resource exhaustion and (when enabled)
budget or provider stops. Repair clears only its own reason. Restart,
reenrollment, activation and clock changes never erase unrelated stops. Privacy
failure halts publication and selected outbound submissions pending explicit
repair and reevaluation; affected existing copies follow section 4's withdrawal
procedure.

Use transactional states/version checks, lease/heartbeat and atomic queue
claims. Recover abandoned jobs without losing decisions and prevent overlapping
workers. Before enabling a background startup mechanism, explain how it runs
(such as starting at login versus unattended), why you recommend it and how to
disable it, then confirm whether the user wants it enabled. If enabled, install
a user-scoped startup mechanism with absolute paths and the intended non-admin
identity (no passwords in job arguments), verifying credential and private-state
access under that identity; otherwise verify manual restart/reopen via the
installed launcher. Test restart/reopen and missing-model startup, preserving
pauses and pending work. *(Hardening: verify OS reboot/login and sleep/wake
survival for unattended operation.)*

Cap output sizes, retries, inference duration, concurrency, queue sizes and
cache/log retention; never silently evict pending work or receipts. *(Hardening:
add disk-full backpressure and model-hang fault injection, keeping status/stop
responsive without killing unrelated processes or changing host security.)*

### Provide recovery and maintenance

Make setup safe to rerun; validate configuration before side effects, reject
wrong accounts while preserving prior config and pauses, and invalidate affected
checks when installed code, model, policy or destination changes. Provide a
simple private backup/export path for transactional state, configuration,
private identity maps, decisions and receiptsâ€”encrypted whenever backups leave
the machine, use synced or external storage, or fall under an encryption
policyâ€”and explain how to re-enroll credentials without casual secret exports.
*(Hardening: see section 7's Recovery & rollback drills for config
precedence/provenance, isolated-root restore, stale-snapshot/outbox-replay
reconciliation and update/rollback rehearsal.)*

### Report playbook and workspace problems through the coding agent

Keep issue reporting in coding-agent sessions whenever possible. Do not build a
separate manual **Report a problem** UI into the installed app, and never give
the local scrubbing model, the isolated reading AI or the installed app host
shell access, host tools or issue-tracker credentials. Daily operation still
needs no coding agent; when a problem comes up later, the user can open a
coding-agent session in the project folder so the AI can investigate and report
it.

Prioritize issues that help improve this playbook:

- **Playbook problems (primary focus):** Whenever you hit unclear,
  contradictory, outdated or missing instructions, broken links, OS/provider/tool
  friction or unexpected setup and verification gaps while following this
  playbook, file an issue at
  https://github.com/ZackHanson/scrubbed-workspace/issues. Include the playbook
  version/digest, the affected section, what went wrong and what playbook change
  or clarification would help future AIs avoid the problem.
- **Application problems (secondary):** You may also report bugs or limitations
  in the application you built: route implementation-specific problems to the
  project's established support destination (when one exists), and file issues
  at https://github.com/ZackHanson/scrubbed-workspace/issues when an app problem
  exposes a gap or missing safeguard in the playbook.

Every report uses invented reproduction data, broad OS/architecture, public
playbook/software/model versions and predefined error categories only. Omit
messages, proposed scrubbed copies, account IDs, personal paths, credentials,
private endpoints, raw logs/configuration and private screenshots. Never
automatically upload diagnostics or put private data in URLs.

Handle the full reporting flow directly in the coding-agent session, including
setup failures before the app can launch:

1. Investigate with invented data (and content-free diagnostics only once real
   intake has started) and search existing issues with safe terms.
2. Draft the title and body, and preview the exact draft and destination
   locally.
3. Reuse valid authorization covering the report and destination or ask the user
   to authorize submission, then file or update a matching issue through an
   authenticated tool (such as a connector or CLI) and return the confirmed
   link, checking the destination before retrying an uncertain result to avoid
   duplicates.
4. If submission is blocked, keep the draft locally, explain the blocker and try
   other available authorized AI submission methods. Offer manual paste (exact
   destination plus ready-to-paste title and body, kept marked as a draft until
   confirmed) only as a last resort when no authorized AI submission method is
   available and the user still wants to file it.

## 7. Verify the core installation before real use

Build a labeled synthetic corpus with invented people, reserved example domains
and fake credentials covering section 3's routine, informational, subject-only,
varied-wording, long-history, identifying-combination, hostile-instruction,
malformed, HTML/tracking-pixel and MIME/image/calendar cases. Invite the user to
describe a few invented scenarios for edge cases, and keep failures as
regression tests. *(Hardening / best-effort: hold back a separate unseen
acceptance subset from tuning when an independent evaluator or user can supply
one.)*

Record which installed build/configuration version each test verified.

### Required checks before real use (Core)

Every check below is mandatory before activating real mail. Never weaken, fake
or skip these gates:

| Check | Required evidence |
| --- | --- |
| Bootstrap & host isolation | Initial inventory, verified installs from official sources, new-process launcher, safe rerun, non-admin runtime, isolated private nonsynced state with user-only permissions (plus verified at-rest encryption where required, or recorded offline-risk disclosure on personal devices), OS credential-store retrieval under worker identity, TLS and wrong-account rejection. Test cleanup/uninstall in a temporary directory to confirm it touches only app-owned paths and preserves unrelated files and private state. |
| Email intake | More than one batch plus additional mail copied read-only without mutating mailbox state, deduplicated across retries and restart without losing mail, with explicit missing-folder and enrollment-error handling. |
| Local scrubbing | Installed local inference meets preset zero-known-leak, mandatory-hold, usefulness and latency targets on the synthetic corpus. Subject/body meaning, HTML-only mail and informational copies survive; decorative `cid:` signature images strip without leaking filenames/`alt` text or fetching remote resources; pasted screenshots, real attachments, non-image inline parts, errors and unsupported/uncertain inputs (plus calendar invites unless a tested local `.ics`-to-text route is enabled) hold and never publish. |
| AI access boundary | For the chosen reading route, verify exposed/exported bytes contain no canaries or excluded metadata; for local clients, connectors or containers, verify the reading client's full enabled toolset reads a released copy while private canaries, histories, traversal/search, host-gateway routes and private services stay inaccessible. Edits and revocation invalidate affected publication. |
| Private review | Demonstrate hold, inert preview (escaped hostile HTML/scripts, no remote loads), correction, failed retry, rechecked release without bypass and durable rejection with invented messages. Holds and unchecked edits never enter the AI destination. |
| Status and controls | Verified **Status**, **Pause**, **Resume** and **Stop** from a new process. Pause blocks new intake and publication and survives restart/reopen; privacy or model failures stop publication without clearing unrelated stops. |
| Issue reporting | In a coding-agent flow with invented data and a substitute submission tool, verify that the agent prepares a safe, content-free draft (targeting playbook issues first, or app issues when relevant), previews it locally, submits only after authorization and returns the confirmed link, while blocked submissions keep the draft locally and offer manual paste only after available authorized AI options are ruled out. Confirm the local scrubber, reading AI and installed app receive no host tools or issue-tracker credentials. |
| Selected extensions | Complete verification tests for each selected section 9 extension. Unselected extensions need no accounts or tests. |

### Hardening checks (deferred by default on personal setups)

Do not block a fresh personal setup on these items (except where noted for a
selected section 9 extension). Complete them after the core workspace works when
wanted, or require relevant items before real use on unattended, shared,
organizational or regulated hosts. Record each item as `passed` or `deferred` in
the setup receipt and handoverâ€”never fake a pass:

| Check | Hardening evidence |
| --- | --- |
| Supply-chain & local-service hardening | Transitive install-hook review, formal dependency-advisory audits, local inference client/origin auth (where supported) and cross-origin / DNS-rebinding attack tests against a local web UI. |
| Intake & provider edge cases | Automated IMAP `UIDVALIDITY`-reset reconciliation, crash-between-cursor-commit fault injection and file-export rebinding fingerprint checks. |
| Fault injection & lifecycle survival | Disk-full backpressure simulation, model-hang timeouts, concurrent worker-claim and stale-click race tests, OS reboot/login and sleep/wake survival tests and sustained-throughput benchmarking. |
| Recovery & rollback drills | Configuration precedence/provenance checks, isolated-root backup restore without old runtime paths, stale-snapshot / outbox-replay reconciliation (required even on personal setups if section 9 reply sending is enabled) and migration/rollback rehearsal. |
| Unseen acceptance evaluation *(best-effort)* | Evaluate against a separate unseen acceptance subset authored by an independent evaluator or user when available. |
| Clean-target bootstrap qualification | Qualify fresh-OS setup on a clean target before claiming broader installer readiness; label simulated missing tools separately. |

Require positive end-to-end results: at least one useful automatic release and
real AI read must succeed. An empty workspace or a system holding everything
fails even if it leaks nothing. Report corpus size, outcomes, error/hold rate,
usefulness, latency and resource use. Never lower core gates to pass.

Report bugs, deferred hardening checks, untested environments and user-dependent
blockers separately. Mocks prove only what they exercise, not inference,
provider or installed-startup readiness. Report missing clean-target
qualification; never claim a universal installer. Rerun affected checks after
code or config changes while preserving unrelated valid evidence.

## 8. Activate, demonstrate and hand over

Keep real intake and AI publication off during build and tests. Resolve only
missing source, access, privacy, startup or cost decisions, reusing recorded
authority. Record an activation manifest in protected private state (never in
Git, chat or content-free diagnostics) binding installed build digests,
effective configuration, model/prompt/policy versions, enrolled account, worker
identity and exact AI destination/access route. Check all outstanding stops.

Real processing requires user authority for the selected source and activation
scope, plus satisfied privacy/organizational checks. If declined or blocked,
stay paused, demonstrate with synthetic data and report live activation as
pending. Do not pressure the user for real mail.

When authorized, run a small real batch in local shadow mode without AI access.
Have the user inspect scrub quality and holds locally and report short
content-free outcomes only. Repair failures and rerun affected checks. Then
enable publication for the selected scope and any approved background operation.
Have the user confirm a useful real processed copy through the chosen AI route.
Keep content out of the setup agent's context. Use a synthetic hold for the
demonstration if the real batch has none; never introduce a real privacy defect
for a demo.

Walk the user through these four actions before technical handover:

1. Add email to the selected source and find its processed copy through the AI.
2. Open private review, resolve a held synthetic message and see the outcome.
3. Check status, pause, confirm a new synthetic message waits, then resume.
4. Restart/reopen the installation (both while running and while paused) and
   verify that running state and persisted pauses both survive.

Explain which installed local runtime/model performs scrubbing, which service
supplies email and how the selected AI reads released copies. Have the user
locate each relevant app rather than assuming a provider console is the
workspace.

Leave a short local user runbook covering installed launchers/commands, selected
source scope, AI reading method, review steps, pause semantics, stop reasons,
repair paths, startup/sleep behavior, privacy limits, retention, backup/restore,
uninstall, update/rollback (if configured) and how to ask a coding agent to
investigate and report a playbook or workspace problem. Keep verified
bootstrap/resume commands, dependency/model manifests, source, tests and
evidence alongside it; daily use should not require reading them.

Report what works, its evidence and what remains. Distinguish a synthetic demo,
verified source integration, verified AI reading route, verified
startup/recovery and authorized real-data operationâ€”passing one component check
does not prove the whole workspace works. Call it `"installed and tested"` only
after all four demonstrations pass on the recipient's installation (synthetic
data suffices); `"live and operating"` requires authorized, user-confirmed
real-data checks. Record pending activation in handover and the setup receipt,
report selected extensions separately (unselected extensions are not failures),
and list which section 7 hardening checks passed versus were deferred.

## 9. Add extensions only when selected

Add these features only for a stated user need, keeping all core requirements.

### App-managed cloud API or structured chat round-trip

Use this extension when the user wants the workspace itself to submit released
copies to a cloud AI (or guide structured export/import round-trips), store and
display returned results, and screen follow-ups.

Ask whether the user wants automatic API submission/results or structured manual
export/import, then use their service preference or recommend one. Explain the
connection, exported data, result return and costs. Describe an API as a direct
connection the app uses to send requests and receive results. Verify current
official support, formats, permissions, privacy settings and pricing; chat
subscriptions do not prove API access or billing. Explain verified charges and
recommend a spending cap (amount, currency and period) before asking for
spending agreement; avoid a bundled provider/model/budget questionnaire. Manual
export/import needs no API account.

Accept only durable released objects and serialize allowlisted fields. Screen
follow-ups separately; task-scoped history uses only still-permitted released
turns. Keep originals, unscreened drafts and other tasks out of context.
Validate responses as untrusted and render them inertly; keep results separate
from authoritative processed email copies. Give the model no mailbox, browser,
filesystem or arbitrary action tools.

Persist requests before dispatch and results before completion. Cap
input/output, timeouts, retries and concurrency. Reserve conservative maximum
API cost per attempt using verified prices and limits. Define currency, budget
period, timezone and clock handling; invalid amounts or missing price bounds
block paid work. Settle usage idempotently, keeping unknown-outcome charges
reserved against the budget across midnight, restart, credential changes and
restore. Never blindly retry ambiguous paid calls or claim exactly-once provider
execution. Check all active stops at dispatch. For manual chat disclose
spending, tools and retention controls the app cannot enforce; export/copy still
obeys release gates and pause.

Test an end-to-end synthetic round trip through the selected API, user-performed
chat export/import or supported connector; persist and display useful results
and screen a follow-up. Test outages, malformed results, unknown submissions,
stale bindings and budget exhaustion. A stub or second inbox is not a cloud
round trip.

### Scrubbed mailbox mirror

Create fresh generic envelopes with checked content and opaque tokens. Never
forward original headers, addresses, attachments or signatures. Restrict AI to
this destination and test connector scope. Prevent generated-message loops.
Replies are new untrusted inputs needing checks. Verify promised result return
rather than assuming a connector invokes a model.

### Reply sending or other actions

Leave external sending disabled unless separately selected and authorized.
Source access, AI reading and API spending grant no send authority. Default
selected replies to drafts for review. Automatic sending requires an explicit
standing policy defining action, recipients/categories, constraints, limits and
expiry. Local actions are typed updates within application-owned task/draft
storage, never arbitrary shell, SQL, browser or filesystem commands.

Resolve threads and recipients from private identity maps. Treat
Reply-To/reply-all expansion as untrusted routing. Validate final To/Cc/Bcc and
headers against injection; check the final composed body after local identity
restoration. Individual approval binds exact body/envelope digest, version and
expiry; edits invalidate it. Recheck authority and independent send stops at
dispatch. Cloud output never grants authority or supplies arbitrary destinations
or commands.

Use a durable outbox/action key. A crash or network loss at submission creates
`outcome_unknown`; reconcile provider receipts before retrying. SMTP does not
guarantee exactly-once delivery. Test duplicate clicks, altered approvals,
crash-after-send, recipient expansion and stale-backup/outbox replay (required
even on personal setups whenever reply sending is enabled). Demonstrate the
selected route to a user-controlled test mailbox before enabling real scope.
Leave payments, account/security changes, medical decisions, purchases,
destructive actions and other consequential decisions for the user's independent
handling.
