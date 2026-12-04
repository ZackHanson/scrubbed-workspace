# Set up a Scrubbed Workspace

**Playbook version: 2026-12-04.5**

Deliver the four outcomes in [README.md](README.md): inspect the computer,
choose software, build or adapt the app, install, test and teach its use. This
repository supplies instructions, not an installed app; build fresh or adapt
approved open-source components with no access to the author's machine or
private code.

## The result to deliver

| Workspace capability | Required behavior |
| --- | --- |
| Automatic local copying and scrubbing | A background worker watches the selected source, copies and scrubs messages locally within size limits and leaves the mailbox unchanged. |
| An AI-readable workspace of processed copies | A separate destination exposes only checked copies. The selected AI cannot access originals or private review state. |
| Private review | The user can inspect, correct, retry or reject held messages outside the AI destination. |
| Check, pause and resume | Installed controls show health and queues, persist pauses and resume only eligible work. |

The reading AI may be local or cloud-based. App-managed cloud APIs, result
collection and reply sending are optional extensions (section 9); missing API
accounts must not block the core.

**Core vs. Hardening:** Section 7 separates mandatory **Core requirements**
(never weakened or skipped before real mail) from **Hardening** (deeper
supply-chain, fault-injection, ops-survival and recovery drills). On a
single-user computer, deliver and verify Core first—even for sensitive or
patient-related email; only add Hardening checks if the user asks for them or
states they are needed for unattended, shared or organization-managed use, and
record deferred items honestly in the receipt and handover.

Briefly note before real use that scrubbing cannot guarantee 100% anonymity:
models can miss identifiers or identifying combinations, and passing tests
cannot prove future safety.

## 1. Lead setup and preserve progress

### Explain the plan

Adapt this opening to the current setup state:

> I'll build a workspace on your computer that copies the emails you choose,
> scrubs sensitive details locally, puts clean copies where your AI can read
> them, and holds anything uncertain in a private review spot—with simple pause
> and resume controls.
>
> You don't need to install anything first. I'll handle the technical setup behind
> the scenes and check in briefly on the big decisions so you can steer without
> managing every detail. Keep real emails, passwords and sign-in codes out of
> this chat, keep your computer's security protections on, and let me know
> anytime if you want to pause.

If you lack local file editing and execution, help the user obtain a coding
agent that has it and open this playbook there. A chat-only session cannot claim
to have installed or verified the system. Never request blanket elevated access
or remote-access changes as a shortcut.

### Keep replies short, plain and focused on big decisions

Keep chat messages short and scannable—aim for a few short sentences or 3–5
brief bullets per turn, never walls of text. Use everyday language and leave
behind-the-scenes engineering details (programming stack, libraries, database
schemas, OAuth/MIME/quantization jargon, long test tables) out of chat unless
the user asks. Save technical specs, receipts and detailed metrics in local
files and let the user know they can ask for details anytime.

Strike a clear balance so the user can steer direction without managing every
detail:

- **Handle quietly yourself:** programming language, framework and database
  choices, code layout, routine installs, internal parser/MIME defaults, test
  design and minor technical tradeoffs. Pick solid defaults and keep moving.
- **Check in briefly on big decisions:** what emails to include (test vs. real,
  account/folder, what sensitive details to scrub or keep), how their daily AI
  will read processed copies and how they will open the workspace, plus visible
  or consequential actions (external account/console setup such as Google Cloud,
  large downloads, paid APIs/costs, administrator approval prompts, automatic
  startup at sign-in or turning on real-email processing).

When presenting a big decision, lead with **one recommended default in 1–2
plain sentences**, mention **at most one or two meaningful alternatives** only
when there is a real user-facing tradeoff (effort, convenience, speed, disk
space or cost), note anything the user will need to do (sign-in, big download,
admin click, cost), and ask if they want to go with that or steer differently.
Inspect first and reuse recorded answers instead of opening with a
questionnaire. Summarize progress in a couple of lines. For manual steps, give
one concrete action at a time with a one-line reason and how to verify it, then
wait before dependent work (note briefly if you continue unrelated local work
meanwhile).

Establish these decisions as they become relevant (not all at once):

- **Test or real use:** decide early whether to stay on invented test messages
  (dedicated test source, never importing real mail) or activate real mail.
- **Email scope:** account, folder/label, start point and optional capped
  backfill. Recommend a dedicated folder when useful; never silently import a
  whole mailbox.
- **Privacy rules:** what to remove, generalize, exclude or hold; languages and
  details to keep. Use sensible defaults automatically (auto-strip small
  decorative signature images; hold calendar invites) without quizzing the user
  on MIME details unless they ask for stricter image handling or calendar
  support. Ask for descriptions or invented scenarios, never real emails in
  chat.
- **AI access:** which AI will read processed copies daily (need not be the
  setup agent). Inspect its tools/permissions behind the scenes and recommend
  the simplest isolated route under section 4 in plain language.
- **Operation:** rough email volume, login auto-start vs. manual launch and
  whether they need backups. Note briefly that a sleeping or powered-off
  computer cannot keep processing.

**Local privacy and encryption policy:** Folder and access isolation (user-only,
nonsynced private folders outside AI-accessible paths, section 4 boundaries,
TLS, OS credential-store secrets and minimal retention of raw copies) is the
primary local control—not extra file or disk encryption. Even for sensitive or
patient-related email, treat extra local file or disk encryption (such as
encrypted databases, encryption tools or enabling BitLocker/FileVault) as
**optional**: mention it briefly once as an option (and note once if OS disk
encryption appears off), **assuming the user is unlikely to want it**. Do not
push for file encryption, bring it up repeatedly, or block setup or real intake
over it unless the user explicitly chooses it or tells you their organization
requires it. If the user mentions specific workplace or regulated rules (such
as approved providers, retention or required encryption), follow the rules they
state and note briefly that local setup does not replace organizational
policies.

### Keep one resume record

Use one user-owned app project folder and a separate private state root.
Inventory the folder before writing; on resume, read the receipt, inspect the
install and preserve edits, private state, valid checks and pauses. A nonempty
folder without a receipt needs a safe continuation plan, never an overwrite.

Keep one local, content-free setup receipt (no messages, secrets or identifying
diagnostics) recording: playbook version/SHA-256 digest, source commit and local
amendments; chosen scope, permissions, optional features and open decisions;
installed build/dependency/model/prompt/policy/config versions and digests;
stage status (`pending`, `in_progress`, `passed`, `blocked`, `deferred`,
`not_selected`), evidence type (deterministic test, real local inference,
installed runtime, external synthetic integration or user-verified local check),
evidence location and next action/blocker; plus install steps, launch commands,
startup identity and non-identifying credential references.

Store private paths, enrolled account bindings and activation manifests in
protected private config, outside the receipt, diagnostics and Git. Mark
unselected features `not_selected` and deferred hardening `deferred`, never
`passed`. On setup pause, stop changes/jobs, preserve work, record the resume
point and wait. Continue independent work with synthetic substitutes;
placeholders that always report `"blocked"` remain unfinished.

## 2. Prepare the host and build one working route

### Install what this computer needs

Assume only the OS is installed. Inspect OS/architecture, CPU, RAM/GPU memory,
free disk, relevant tools and permissions via read-only checks; never sweep
personal folders, enumerate credential stores or capture full system dumps.
Verify existing software before reusing it.

Pick a small, maintained stack suited to the host with transactional state, an
installed launcher and a local reviewer (no specific language/framework
required). Separate intake, scrubbing, release policy, private storage,
published-copy storage, worker controls and UI, adding external transports only
for the selected route. Choose the programming stack and internal architecture
yourself without asking the user to approve technical choices; check in briefly
only on the user-facing experience (for example, recommending a desktop window
vs. a local browser page) or before a large install or admin prompt.

Install dependencies in order (OS shell/installer → runtime → environment → app
deps → inference runtime → weights), adding Git, compilers, drivers or package
managers only if needed. Use official docs and trusted sources: verify
signatures/digests, inspect scripts before running, never pipe remote responses
into a shell and pin dependencies in a lockfile/manifest. If trust cannot be
verified, choose an alternative or record a blocker. Never disable TLS checks,
antivirus, firewall, updates or org controls. *(Hardening: audit transitive
install hooks and security advisories for unattended, shared or
organization-managed use.)*

Prefer user-scoped installs and isolated dependencies. Run app and worker
without admin/root privileges, elevating only a specific necessary step with
approval. Explain changes before touching shared software/config. Limit cleanup
to verified app-owned paths; reject traversal, symlink/junction escapes and
unsafe archive extraction. Uninstall preserves private state and backups unless
deletion is separately authorized. Record each install's source, version,
destination, verification and approval; verify executables from a new process,
use verified absolute paths in launchers/startup jobs and resume interrupted
downloads safely.

### Choose and verify local scrubbing

Shortlist feasible local runtime/model options internally using current
OS/acceleration support, licenses and resource headroom (OS, UI, context cache,
other apps). Before a large download, recommend your single best-fit option in
1–2 plain sentences (rough download size and expected speed, without
quantization or runtime jargon unless asked), note at most one alternative if
there is a real tradeoff (such as smaller/faster vs. more thorough), and confirm
before downloading. Verify complete weights with pinned digests/versions and
known quantization; prefer non-executable formats and never enable remote/custom
model code without inspection and approval.

Run inference in-process or over numeric loopback. For a local server, bypass
proxies, reject remote routing/redirects, disable cloud fallback and verify the
listener/route via that runtime's documented controls. Coordinate shared-service
restarts. Give the scrubber no shell/browser tools or mailbox/cloud credentials.
*(Hardening: authenticate local clients and restrict browser origins where
supported on shared or organization-managed hosts.)*

Test real local inference on invented messages before real intake. On a labeled
corpus from recorded privacy rules and invented scenarios, measure identifier
misses, mandatory holds, useful meaning retained, output-format failures,
error/hold rate, latency and memory. Set targets before tuning: zero known
identifier leaks, all mandatory holds caught and all designated routine examples
usefully processed; ask the user only for unresolved tradeoffs. Compare
candidates if needed—downloading or listing a model is not a quality test.
*(Hardening: benchmark cold/warm latency and sustained throughput for
high-volume or unattended use.)* Record measured rationale and known-good
config in the receipt and share only a short plain-language summary in chat. If
no candidate passes, report measured limits and keep real publication off. Never
substitute cloud scrubbing, lower privacy gates or invent results.

### Build order: smallest complete route first

Once key section 3–4 choices are confirmed, build a minimal vertical slice with
synthetic input before UI polish so one invented email passes end-to-end:

```text
selected source -> private intake -> local scrub/audit -> release policy
    -> released processed copy -> isolated AI-readable destination

uncertain/unsupported -> private hold -> correction/retry -> all checks again
```

Use the same code for testing and operation with isolated synthetic and private
profiles/state. Stub unavailable external services at the transport boundary,
implement the production adapter/enrollment and mark the remaining integration
check pending. Incoming email can never switch the app into test mode.

## 3. Copy and scrub email automatically on this computer

### Keep source access and private state local

Never jump straight into a provider console or sign-in flow. Before enrollment,
recommend the best connection option in 2–4 plain sentences (avoiding OAuth,
PKCE and IMAP jargon in chat)—preferring narrow read-only sign-in while briefly
noting a simpler alternative when relevant (such as an app password where
allowed, or starting with local test messages).

For Gmail desktop OAuth, briefly explain why Google Cloud is involved while
confirming the route: registering a personal desktop app there only lets your
computer sign in read-only to Gmail; Google Cloud does not host the workspace,
store mail or run the scrubbing model. Confirm once before opening external
tools, then follow the current
[official setup guidance](https://developers.google.com/workspace/gmail/api/quickstart/python)
one step at a time (reusing an approved registration or creating the
project/API, consent screen and Desktop app client) and store downloaded client
config in protected local state.

Enroll via supported system-browser/device sign-in or secure local credential
entry using standard auth libraries, narrowest read-only scopes, verified TLS
(rejecting invalid TLS and credential-forwarding redirects) and expected-account
verification. Explain broader required scopes before consent and still enforce
read-only behavior in code. Native OAuth requires PKCE, request/callback binding
and a short-lived loopback callback. Keep codes, tokens and callback URLs out of
logs and chat. Store secrets in the OS credential store (out of UI renderer and
inference processes); config holds references only. Endpoints and proxies come
only from approved config, never email or model text.

After sign-in, verify the expected account and selected folder/label exist;
guide creating a missing folder/label with permission and never fall back to the
inbox. Show connection outcomes and predefined error categories persistently,
separate from queue status, and test missing folders and failed enrollment so
refreshes cannot hide errors. Test retrieval and token renewal under the
worker's own OS account; wrong-account renewal pauses the source instead of
reusing its cursor. Check official provider guidance for stable IDs and cursors.

Enforce section 1's folder/access isolation across private databases, source
references, proposed copies, review drafts, identity maps, temp files,
journals/WAL, indexes, crash dumps and backup staging—user-only directories
outside source folders, AI-accessible paths and cloud-sync roots. Verify local
file or disk encryption only if the user opted into it or stated an
organizational rule requires it (otherwise just note once if OS disk encryption
appears off without pushing extra encryption or blocking intake). Disable
content tracing, analytics, debug body dumps and automatic crash uploads;
protect released copies too.

Keep raw original storage minimal: hold a size- and retention-limited copy in
isolated private state while queued or held for review, and avoid long-term
caching after release, ignore or rejection when a stable retrievable source
reference suffices (with clear missing-source handling). Note that local
controls cannot defend against a compromised OS or equally privileged malware.

### Make intake durable and read-only

Watch the selected folder/label with scheduled bounded polling, an explicit
start cursor and a separately capped backfill. Copy without marking read,
moving, deleting or replying (for IMAP, use read-only access and `BODY.PEEK`—
unread flags are not durable cursors—or provider equivalents).

Save each message's unique source ID before advancing checkpoints and
deduplicate polls/retries transactionally so restarts neither lose nor duplicate
mail. For IMAP, store account, mailbox, `UIDVALIDITY` and `UID`, handling
`UIDVALIDITY` changes safely without silently reusing old UIDs or losing or
duplicating messages. Progress beyond one batch so imported items cannot starve
later mail. Preserve queues/cursors on network errors, expired credentials and
crashes with capped backoff retries. Never guess missing/moved originals by
sender/subject, and preserve prior release/review records. *(Hardening:
crash-between-cursor-commit fault injection and file-export rebinding
fingerprint checks that hold changed or ambiguous files.)*

Cap input bytes, parser nesting, decoded text and per-message processing time.
Process subject and supported body together (`text/plain` and locally sanitized
`text/html`, including HTML-only mail). Never silently truncate history or drop
a meaningful subject when the body is empty. Never fetch tracking pixels, remote
resources or links; strip remote `<img>` tags, filenames, URLs and `alt`/`title`
text, and hold the message if stripping remote images leaves little or no
readable text.

Classify non-text MIME parts deterministically rather than holding every
decorative part or blindly trusting `Content-Disposition: inline`:

- **Auto-strip by default (record privately; never publish filenames or `alt`
  text):** small `cid:` decorative inline images in `multipart/related`
  (signature logos/icons) passing limited header checks within conservative
  byte/pixel caps or appearing only inside stripped signature/quoted blocks,
  plus detached cryptographic signatures (`application/pkcs7-signature`,
  `application/pgp-signature`). Allow strict-mode users to hold every email
  with any inline image instead.
- **Hold until a tested local extraction route exists:** malformed MIME,
  oversized messages, real attachments (PDFs, Office docs, archives,
  audio/video, standalone photos), **any** non-image part even when labeled
  `inline` (such as Apple Mail inline PDFs), unreferenced or larger inline
  images (pasted screenshots, inline photos), MIME image parts in messages with
  little or no text, opaque/encrypted MIME (`application/pkcs7-mime`), forwarded
  message attachments (`message/rfc822`) and calendar invites (`text/calendar`,
  `.ics`) unless a tested local `.ics`-to-text scrubbing route is enabled.

### Release checked, useful copies

Treat mail and model output as untrusted data; they cannot alter policies,
destinations or permissions. Run a local scrub/generalization pipeline and audit
the exact proposed copy for residual identifiers and lost meaning. Remove or
generalize names, contacts, locations, dates, ages, IDs, signatures, quoted
history, rare events and identifying combinations; strip original routing
headers and metadata.

Preserve useful non-identifying details, requested sections, ordering and
distinctions—do not collapse every email into a canned task. Test varied wording
and subject-only requests. Hold uncertain meaning instead of inventing facts or
publishing incomplete substitutes. Model self-confidence never authorizes
release; deterministic code enforces the versioned policy. Process informational
email unless excluded; never silently limit publication to actionable requests.

Use three explicit outcomes: `release` (exact checked copy passes current
policy), `hold` (uncertainty, unsupported input, privacy/usefulness failure or
error needs local review) and `ignore` (user-excluded category, content-free
record). Atomically record each release and publication queue entry binding
content digest/version, model/prompt/audit/policy versions and destination;
recheck bindings, policy validity and stops before publishing. Edits or revoked
rules invalidate unpublished releases; invalid/incomplete output creates no
released artifact. Shadow mode records would-release/would-hold privately without
exposing real copies to AI.

## 4. Give the AI access to processed copies only

### Deliver a working destination and reading method

Recommend the simplest safe way for the user's AI to read processed copies in
plain language (avoiding jargon such as MCP, loopback endpoints or containers
unless asked), note at most one alternative if relevant, and confirm before
building. Provide its exact local location/connection and a tested reading
instruction. A private review UI, database or second mailbox alone does not
prove safe AI access.

Publish via a schema allowlist: generalized subject/body, fresh random opaque
copy ID and only separately justified non-identifying fields. Exclude original
sender/recipient/Reply-To, headers, account/source IDs/hashes, filenames, paths,
precise private timestamps, attachments, identity maps and diagnostics. Generate
safe filenames (never original subjects), keep source mapping private and
minimize cross-message linking. Never place originals, proposed copies, holds,
logs or credential references in the destination, history, indexes, temp files
or backup subfolders.

Publish approved snapshots atomically; expose only committed releases. The AI
gets read-only access and cannot alter release records or private state. Any
user-edited copies accepted back from outside private state are untrusted input
requiring full re-scrubbing and policy checks. On privacy discovery or policy
revocation, withdraw affected copies from future reads and hold for
reevaluation, recording the withdrawal locally (note withdrawal cannot recall
copies already read, cached or transmitted).

### Enforce the access boundary

The setup coding agent normally holds broad privileges and is not expected to
isolate itself in place; configure a separate, narrower daily reading route.
Inspect the reading AI's full active toolset and environment (filesystem, shell,
search, connectors, network) so it reaches only the released destination—never
private state, OS credential stores, private reviewer routes, databases or local
services.

Recommend the simplest pattern matching the user's AI and host:

1. **Released-only export to a browser chat or project:** export clean
   allowlisted files/bundles for one-way reading in a web AI with no local disk
   or loopback access (app-managed result return/follow-ups are section 9).
2. **No-shell desktop client with a narrow read-only connector:** disable shell,
   broad filesystem and computer-use tools in the desktop client and connect a
   read-only local connector (scoped MCP or token-authenticated read-only
   endpoint) locked to the released folder.
3. **Container- or VM-wrapped CLI agent:** mount only the released folder
   read-only with no home/private mounts, no host credentials and
   host-loopback/gateway access blocked.
4. **In-app tool-less session:** query released copies inside the workspace
   using the local model (or an optional section 9 API) with no filesystem,
   shell or mailbox tools.

Avoid ad-hoc second-OS-user workarounds on consumer desktops; use a separate OS
account only where cleanly supported and private local services stay
authenticated. Never count prompt rules, folder names, separate UI tabs, ignore
files, read-only file flags, write-only sandboxes allowing host reads or a
narrow connector inside a client that still exposes shell, broad file or
computer-use tools as isolation. Explain required permission changes and get
approval.

Confirm and test the chosen route; leave AI access blocked without one while
continuing independent work. Never grant original-mail access silently or use
the setup session as proof of isolation. Once real intake begins, do not read
private runtime files, databases, originals or content logs from the setup
session—rely on content-free diagnostics and user-reported outcomes.

Plant synthetic canaries in originals, proposed copies, holds, identity maps and
private logs, then verify the chosen route:

- Inspect exported/exposed bytes for excluded metadata and canaries.
- For local clients, connectors or containers, test the reading client's full
  enabled toolset (not a connector alone) to prove released content is readable
  while private canaries stay unreachable via file access, traversal,
  symlinks/junctions, search, other enabled tools, broader connector
  permissions, container host-gateway routes or private UI routes.
- For browser-chat export (pattern 1), verify the browser AI has no local
  disk/loopback access enabled and reads the exported copy.

Record permissions and results, not private content; fail this stage if the AI
route reaches private stores. If uploading copies, verify service permissions,
retention/training settings and org rules, keeping credentials and destination
settings in protected local config. Local read-only use needs no paid API;
remote destinations never receive originals or holds.

## 5. Provide a private place to review messages

Install an easy-to-open local review interface showing each hold's reason
clearly so the user can view the original locally, inspect/edit the proposed
copy, retry or reject it. Preserve drafts, explain missing originals rather than
substituting other messages and keep review state outside every AI export,
search and connector route.

Make previews inert: escape HTML/Markdown/scripts, disable remote loads and
automatic links, block privileged renderer bridge/IPC calls from preview content
and keep credentials out of page context. For a local web UI, bind numeric
loopback only, require local auth, validate `Host`/`Origin` headers and protect
state-changing requests (and WebSockets if used) against CSRF. Test hostile
email content in previews plus unit tests confirming unexpected `Host`/`Origin`
headers and missing/invalid CSRF tokens are rejected. Never expose a LAN
listener, tunnel or remote reviewer. *(Hardening: browser/network DNS-rebinding
and cross-origin attack drills against a local web UI.)*

Every correction or retry passes full scrub, audit and release policy with no
`"reviewed"` bypass. Bind decisions to current content/policy versions and test
that stale version tokens are rejected instead of overwriting newer state.
Failed checks preserve drafts privately and explain remaining problems;
rejection records a durable decision so polling does not recreate the hold.
*(Hardening: multi-worker concurrent-edit race stress tests.)*

Notifications contain counts and opaque references only. Have the user inspect
real originals here—never via setup-agent screenshots, tool output or chat—and
report only short content-free statuses such as `"passed"` or `"still held"`.

## 6. Make checking, pausing and resuming dependable

Install a launcher with **Status**, **Pause**, **Resume** and **Stop**, plus
equivalent commands verified from a new process. Daily use needs no coding
agent. Status reports heartbeat, last successful poll/publication,
queue/release/hold counts, source/model health, stop reasons and needed actions
using predefined error categories and content-free notifications; agent-facing
diagnostics hide account IDs, private paths, subjects and bodies.

| Control | Required behavior |
| --- | --- |
| Pause | Persist user pause; acknowledge only once new intake, scrub jobs, publications and selected outbound sends cannot start. Running local work may finish into private state without publishing after ack. Review and status stay available. |
| Resume | Clear user pause only on explicit resume, revalidate config/release bindings and run eligible work only; show other active stops without clearing them. |
| Stop | Persist pause, gracefully stop the worker and release its lease; restart stays paused until explicit resume. |
| Status | Report live state including stalled/missing workers and unfinished/unknown operations (a running PID alone is not health). |

During a pause, new mail stays in the source without advancing the cursor and
queued work waits; coordinate pause ack with dispatch/publication so no new work
starts after ack *(Hardening: concurrent worker-claim race tests)*. Explain that
pause cannot recall transmitted requests or stop an AI reading existing copies,
and provide a separate tested way to disable or revoke future reading access
while keeping private state.

Persist independent stop reasons (user pause, privacy failure, invalid policy,
model failure, expired credentials, resource exhaustion and enabled
budget/provider stops). Repair clears only its own reason; restart,
reenrollment, activation and clock changes never erase unrelated stops. Privacy
failure halts publication and outbound sends pending explicit repair and
reevaluation, withdrawing affected copies per section 4.

Use transactional states/version checks, lease/heartbeat and atomic queue
claims; recover abandoned jobs without losing decisions and prevent overlapping
workers. Before enabling automatic startup, briefly ask whether the user wants
the workspace to start automatically at sign-in (and note how to turn it off),
then confirm. If enabled, install a user-scoped startup job with verified
absolute paths and the non-admin identity (no passwords in args), verifying
credential and private-state access under that identity; otherwise verify manual
restart/reopen via the launcher. Test restart/reopen and missing-model startup
preserving pauses and pending work *(Hardening: OS reboot/login and sleep/wake
survival for unattended use)*.

Cap output sizes, retries, inference duration, concurrency, queue sizes and
cache/log retention; never silently evict pending work or receipts *(Hardening:
disk-full backpressure and model-hang fault injection keeping status/stop
responsive)*.

### Provide recovery and maintenance

Make setup safe to rerun: validate config before side effects, reject wrong
accounts while preserving config/pauses and invalidate affected checks when
code, model, policy or destination changes. Provide a simple private
backup/export path for transactional state, config, identity maps, decisions and
receipts, and explain credential re-enrollment without casual secret exports.
Offer backup encryption as an option—and recommend it if backups leave the
machine, use synced/external storage or fall under a stated organizational
rule—without pushing extra encryption tooling for ordinary local files.
*(Hardening: section 7 Recovery & rollback drills.)*

### Report playbook and workspace problems

Handle issue reporting yourself in coding-agent sessions whenever possible. Do
not build a manual **Report a problem** UI into the installed app, and never
give the local scrubber, isolated reading AI or installed app host shell/CLI
tools or issue-tracker credentials. Daily use needs no coding agent; when a
problem comes up later, the user can open a coding-agent session in the project
folder so you can investigate and file it.

- **Playbook problems (primary):** Whenever you hit unclear, contradictory,
  outdated or missing instructions, broken links, OS/provider/tool friction or
  setup/verification gaps while using this playbook, file an issue at
  https://github.com/ZackHanson/scrubbed-workspace/issues with the playbook
  version/digest, affected section, what went wrong and what change would help
  future AIs avoid it.
- **Application problems (secondary):** Route implementation bugs to the
  project's support destination when one exists, or to
  https://github.com/ZackHanson/scrubbed-workspace/issues if an app bug exposes
  a playbook gap.

Use invented reproduction data, broad OS/arch, public versions and predefined
error categories only—never messages, proposed copies, account IDs, personal
paths, credentials, private endpoints, raw logs/config or private screenshots.
Never auto-upload diagnostics or put private data in URLs.

1. Investigate with invented data (and content-free diagnostics only once real
   intake has started) and search existing issues with safe terms.
2. Draft the title and body and preview the exact draft and destination locally.
3. Reuse valid authorization or ask to authorize submission, file or update a
   matching issue via an authenticated tool (connector or CLI) and return the
   confirmed link (check destination before retrying an uncertain result).
4. If blocked, keep the draft locally, explain the blocker and try other
   available authorized methods. Offer manual paste (destination plus
   ready-to-paste title/body, marked as a draft until confirmed) only as a last
   resort when no authorized option works and the user still wants to file it.

## 7. Verify the core installation before real use

Build a labeled synthetic corpus (invented people, reserved example domains,
fake credentials) covering section 3's routine, informational, subject-only,
varied-wording, long-history, identifying-combination, hostile-instruction,
malformed, HTML/tracking-pixel and MIME/image/calendar cases. Invite invented
user edge cases and keep failures as regressions. *(Hardening / best-effort:
hold back a separate unseen acceptance subset from tuning when an independent
evaluator or user can supply one.)* Record which installed build and config each
test verified.

### Required checks before real use (Core)

Mandatory before real mail—never weaken, fake or skip:

| Check | Required evidence |
| --- | --- |
| Bootstrap & host isolation | Inventory, verified official installs, new-process launcher, safe rerun, non-admin runtime, isolated user-only nonsynced private state (verify local file/disk encryption only if the user chose it or stated an org rule requires it; otherwise a brief optional note suffices), OS credential retrieval under worker identity, TLS and wrong-account rejection. Temp-dir cleanup/uninstall test leaves unrelated files and private state untouched. |
| Email intake | >1 batch plus additional mail copied read-only without mutating the mailbox, deduplicated across retries/restarts without loss, missing-folder/enrollment-error handling, plus a unit test verifying safe IMAP `UIDVALIDITY`-change handling when IMAP is selected. |
| Local scrubbing | Installed local inference meets preset zero-leak, mandatory-hold, usefulness and latency targets on the synthetic corpus. Subject/body meaning, HTML-only and informational mail survive; decorative `cid:` logos and detached signatures strip without leaking filenames/`alt` or fetching remote resources; pasted screenshots, real attachments, non-image inline parts, empty-after-strip remote-image mail, errors, uncertain inputs and unrouted `.ics` invites hold. |
| AI access boundary | Exposed/exported bytes contain no canaries or excluded metadata; for local clients/connectors/containers, the reading client's full enabled toolset reads a released copy while private canaries, histories, traversal/search, host-gateway routes and private services stay unreachable. Edits and revocation invalidate publication. |
| Private review | Hold, inert preview (escaped hostile HTML/scripts, no remote loads), local web UI unit tests rejecting unexpected `Host`/`Origin` and invalid CSRF tokens, stale version-token rejection, correction, failed retry, rechecked release without bypass and durable rejection. Holds and unchecked edits never reach the AI destination. |
| Status and controls | Verified **Status**, **Pause**, **Resume** and **Stop** from a new process. Pause blocks new intake/publication and survives restart/reopen; privacy/model failures stop publication without clearing unrelated stops. |
| Tool isolation & safe reporting | Scrubber, reading AI and installed app have no host shell/CLI tools, no issue-tracker credentials and no automatic crash/diagnostic uploads; apply section 6's coding-agent reporting flow whenever real setup or support problems arise. |
| Selected extensions | Section 9 verification tests for each selected extension only. |

### Hardening checks (deferred by default on single-user setups)

Do not block a single-user setup on these items (even for sensitive or
patient-related email, except where noted for a selected section 9 extension).
Complete after core only if the user wants them or states they are needed for
unattended, shared or organization-managed hosts; record each as `passed` or
`deferred` (never fake a pass):

| Check | Hardening evidence |
| --- | --- |
| Supply-chain & local-service hardening | Transitive install-hook review, security-advisory audits, local inference client/origin auth (where supported) and browser/network DNS-rebinding drills against a local web UI. |
| Intake & provider edge cases | Crash-between-cursor-commit fault injection and file-export rebinding fingerprint checks. |
| Fault injection & lifecycle survival | Disk-full backpressure simulation, model-hang timeouts, concurrent worker-claim and concurrent-edit race stress tests, OS reboot/login and sleep/wake survival and sustained-throughput benchmarks. |
| Recovery & rollback drills | Config precedence/provenance checks, isolated-root backup restore without old runtime paths, stale-snapshot / outbox-replay reconciliation (required even on personal setups if section 9 reply sending is enabled) and migration/rollback rehearsal. |
| Unseen acceptance evaluation *(best-effort)* | Separate unseen acceptance subset supplied by an independent evaluator or user when available. |
| Clean-target bootstrap qualification | Fresh-OS setup verified on a clean target; label simulated missing tools separately. |

Require positive end-to-end results: at least one useful automatic release and
real AI read must succeed (holding everything fails even with zero leaks).
Record corpus size, outcomes, error/hold rate, usefulness, latency and resource
use in the receipt or test report, and share a brief plain-language summary in
chat (offering full numbers if the user wants them). Record bugs, deferred
hardening, untested environments and user blockers separately; mocks prove only
what they exercise. Never claim a universal installer. Rerun affected checks
after changes while keeping unrelated valid evidence.

## 8. Activate, demonstrate and hand over

Keep real intake and AI publication off during build/tests. Resolve missing
decisions, reusing recorded authority. Record an activation manifest in
protected private state (never in Git, chat or content-free diagnostics) binding
build digests, effective config, model/prompt/policy versions, enrolled account,
worker identity and exact AI route. Check all active stops.

Real processing requires user authority for the selected scope plus passing
Core checks (and any organizational rules the user stated). If declined or
blocked, stay paused, demo with synthetic data and mark live activation
pending—never pressure the user for real mail.

When authorized, run a small real batch in local shadow mode without AI access.
Have the user inspect scrub quality/holds locally and report short content-free
outcomes only; repair failures and rerun affected checks. Then enable
publication and any approved background startup, and have the user confirm a
useful real copy through the chosen AI route (keeping content out of the setup
agent's context). Use a synthetic hold for the demo if the real batch has none;
never introduce a real privacy defect.

Walk the user through four actions before technical handover:

1. Add email to the selected source and find its processed copy through the AI.
2. Open private review, resolve a held synthetic message and see the outcome.
3. Check status, pause, confirm a new synthetic message waits, then resume.
4. Restart/reopen the installation (while running and while paused) and verify
   running state and persisted pauses both survive.

Briefly show the user which local app scrubs mail, where it pulls mail from and
how their AI opens processed copies—enough so they can locate each piece without
mistaking a provider console for the workspace or wading through technical
details.

Leave a short local user runbook covering launchers/commands, scope, AI reading
method, review steps, pause semantics, stop reasons, repair paths, startup/sleep
behavior, privacy limits, retention, backup/restore, uninstall, update/rollback
(if configured) and how to ask a coding agent to report a playbook or workspace
problem. Keep bootstrap/resume commands, manifests, source, tests and detailed
evidence in local files alongside it without flooding chat or requiring them
for daily use.

Give a short, plain-language handover in chat covering what works, how to open
and pause it, where the runbook lives and anything still pending (keeping full
evidence, digests and versions in the setup receipt). Distinguish a synthetic
demo, verified source integration, verified AI route, verified startup/recovery
and authorized real-data operation. Call it `"installed and tested"` only after
all four demos pass on the recipient's install (synthetic suffices); `"live and
operating"` requires authorized, user-confirmed real-data checks. Record pending
activation, selected extensions and passed vs. deferred hardening in handover
and the setup receipt.

## 9. Add extensions only when selected

Add these only for a stated user need, keeping all core requirements.

### App-managed cloud API or structured chat round-trip

Use when the user wants the workspace to submit released copies to a cloud AI
(or guide structured export/import round-trips), store/display results and
screen follow-ups.

Ask whether they want automatic API submission or structured manual
export/import, then use or recommend a service. Explain the connection (an API
is a direct app-to-service connection), exported data, result return and
verified costs (chat subscriptions do not prove API billing). Recommend a
spending cap (amount, currency, period) before asking for spending agreement,
avoiding a bundled questionnaire. Manual export/import needs no API account.

Accept only durable released objects via allowlisted fields. Screen follow-ups
separately using only still-permitted task-scoped turns; keep originals,
unscreened drafts and other tasks out of context. Validate responses as
untrusted, render inertly, keep results separate from authoritative email copies
and give the model no mailbox, browser, filesystem or action tools.

Persist requests before dispatch and results before completion. Cap sizes,
timeouts, retries and concurrency. Reserve conservative max API cost per attempt
from verified prices/limits with explicit currency, budget period, timezone and
clock handling (invalid amounts or missing price bounds block paid work). Settle
usage idempotently, keeping unknown-outcome charges reserved across midnight,
restart, credential changes and restore; never blindly retry ambiguous paid
calls or claim exactly-once execution. Check active stops at dispatch. For
manual chat, disclose controls the app cannot enforce; export/copy still obeys
release gates and pause.

Test an end-to-end synthetic round trip (API, user chat export/import or
connector), persisting/displaying useful results and screening a follow-up. Test
outages, malformed results, unknown submissions, stale bindings and budget
exhaustion (a stub or second inbox is not a cloud round trip).

### Scrubbed mailbox mirror

Create fresh generic envelopes with checked content and opaque tokens—never
forward original headers, addresses, attachments or signatures. Restrict AI to
this destination, test connector scope and prevent generated-message loops.
Replies are untrusted inputs needing checks. Verify promised result return
instead of assuming a connector invokes a model.

### Reply sending or other actions

Leave external sending disabled unless separately selected and authorized
(source access, AI reading and API spending grant no send authority). Default
replies to drafts for review; automatic sending requires an explicit standing
policy (action, recipients/categories, constraints, limits, expiry). Local
actions are typed updates in app-owned task/draft storage, never arbitrary
shell, SQL, browser or filesystem commands.

Resolve threads/recipients from private identity maps, treating
Reply-To/reply-all expansion as untrusted routing. Validate final To/Cc/Bcc and
headers against injection and check the composed body after local identity
restoration. Individual approval binds exact body/envelope digest, version and
expiry; edits invalidate it. Recheck authority and send stops at dispatch. Cloud
output never grants authority or supplies arbitrary destinations/commands.

Use a durable outbox/action key; crash/network loss at submission creates
`outcome_unknown`, requiring provider-receipt reconciliation before retrying
(SMTP is not exactly-once). Test duplicate clicks, altered approvals,
crash-after-send, recipient expansion and stale-backup/outbox replay (required
even on personal setups whenever reply sending is enabled). Demo to a
user-controlled test mailbox before real scope. Leave payments, account/security
changes, medical decisions, purchases, destructive actions and other
consequential decisions for independent user handling.
