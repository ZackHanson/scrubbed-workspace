# Agent Handbook - Scrubbed Workspace

## Purpose and success

Owner: Zack. This is the primary repository for the Scrubbed Workspace setup
playbook. README.md is the human starting point; PLAYBOOK.md instructs a
coding agent to build, install and test the complete workspace on the recipient's
computer. Choose software and local models for that computer.

## Boundaries

Keep private email, credentials, runtime state and personal diagnostics out of
Git and cloud agent prompts. Use synthetic data for development and verification.
Repository edits do not authorize live email processing, provider submissions,
software installation, background jobs or changes to private local data.

## Run and verify

For documentation changes, check local Markdown links, instructions, references
and git diff whitespace. This repository contains documentation only. Build and
test the application in the recipient project by following PLAYBOOK.md.

## Source workflow

Preserve the established T3 workspace and other branches/worktrees. Use task
branches and pull requests against main in ZackHanson/scrubbed-workspace.
Never commit or push directly to main. Push committed task-branch changes
straight to GitHub (`ZackHanson/scrubbed-workspace`) and confirm the remote
commit SHA before handing work back (use `gh` HTTPS credentials if SSH host
verification is unavailable). Preserve Git history and private data. Resolve
merge conflicts as they arise during project work, preserving intended changes
from both sides. Verify the thread's branch matches the Git checkout and check
PR mergeability before handing work back.

## Current work

December 4: playbook version 2026-12-04.5 on `docs/concise-plain-guidance-and-encryption`
tightens AI-to-user communication and encryption guidance across `PLAYBOOK.md`:
keeps chat replies short and scannable in plain language (storing technical
specs, receipts and detailed metrics in local files unless asked), clarifies
the steering-vs-burden boundary so the AI handles behind-the-scenes stack and
implementation details quietly while checking in briefly with one recommended
default on big user-facing decisions, and makes extra local file/disk
encryption strictly optional even for sensitive or patient-related email
(mentioning it briefly once while assuming the user is unlikely to want it,
without pushing or blocking setup/intake unless the user opts in or states an
organizational requirement).

December 4: playbook version 2026-12-04.4 on `neon-draft-1` drops the
self-mocking coding-agent submission-tool harness from section 7's Core table
(keeping the check that the scrubber, reading AI and installed app receive no
host tools, tracker credentials or automatic diagnostic uploads), pulls fast
deterministic unit tests (`Host`/`Origin` and CSRF rejection, stale
version-token rejection on private review edits, and IMAP `UIDVALIDITY`-change
handling when IMAP is selected) back into Core while keeping heavy environment
and fault-injection drills in Hardening, trims repeated prose across
`PLAYBOOK.md`, and capitalizes item 1 in `README.md`.

December 4: playbook version 2026-12-04.3 on `neon-draft-1` merges
`docs/issue-reporting-direct-voice` (`068197e`) into `neon-draft-1`, combining
direct imperative/second-person issue-reporting voice and UTF-8 en/em dash
repairs across `PLAYBOOK.md` with AI-handled coding-agent issue reporting
focused primarily on playbook feedback (no standalone in-app **Report a
problem** UI; workspace app issues secondary; manual paste only as a last
resort) and the aligned `.github/ISSUE_TEMPLATE/problem_report.md`.

December 4: playbook version 2026-12-04.2 on `neon-draft-1` makes issue
reporting AI-handled in coding-agent sessions whenever possible (removing the
standalone in-app **Report a problem** UI requirement while keeping manual paste
only as a last resort when no authorized AI submission method is available) and
focuses reporting primarily on problems AIs encounter while using `PLAYBOOK.md`
so the playbook can be improved, with workspace app issues as secondary; aligns
`.github/ISSUE_TEMPLATE/problem_report.md` accordingly.

December 4: playbook version 2026-12-04.1 on `neon-draft-1` resolves internal
contradictions, trims repeated boilerplate and replaces vague or misleading
jargon across `PLAYBOOK.md` (and aligns `.github/ISSUE_TEMPLATE/problem_report.md`):
reconciles container-wrapped reading CLI tools with section 6's host-tool/credential
ban, fixes section 4's "Keep credentials/destinations local" upload contradiction,
places activation manifests in protected private state rather than the content-free
receipt, makes background-startup installation conditional on user confirmation,
reconciles minimal raw-original caching with local review, clarifies section 4
one-way browser export vs section 9 app-managed cloud round-trips, scopes canary
checks to the chosen reading route, aligns `.ics` handling and reply-sending
stale-backup replay with section 7, merges duplicate Gmail OAuth confirmation,
clarifies non-destructive cleanup/uninstall testing and replaces confusing phrases
such as "fixed errors", "applicable", "bounded copies" and "positive traffic".

December 3: playbook version 2026-12-03.8 on `neon-draft-1` tiers requirements
and section 7 verification into **Core requirements** (mandatory before real
mail: privacy isolation, local scrubbing, read-only intake, private review,
persistent pause/stop and safe issue reporting) versus **Hardening** (deferred
by default on personal setups and required for unattended, shared,
organizational or regulated use: dependency-advisory audits, DNS-rebinding
tests, IMAP `UIDVALIDITY`-reset and export-rebinding drills, disk-full/model-hang
fault injection, sleep/wake survival, isolated-root backup/stale-snapshot replay
drills, and best-effort unseen acceptance evaluation).

December 3: playbook version 2026-12-03.7 on `neon-draft-1` splits issue
reporting in sections 6, 7 and 8 into two modes: coding-agent sessions handle
full AI-assisted investigation, preview, authorization and authenticated
submission (with manual paste as a last resort), while the installed app's
**Report a problem** action deterministically builds a safe local draft and
destination without requiring a coding agent or giving the local scrubber or
reading AI tools or credentials.

December 3: playbook version 2026-12-03.6 on `neon-draft-1` aligns sections 1,
3, 6 and 7 around folder and access isolation (user-only, nonsynced private
directories outside AI-accessible paths, TLS and OS credential-store secrets)
as the core local privacy control, making at-rest encryption required only when
organizational/regulated rules, user choice or off-machine/external backups
call for it instead of blocking personal laptops or prompting extra encryption
software.

December 3: playbook version 2026-12-03.5 on `neon-draft-1` combines the setup
decision-guidance update (previously on `docs/guide-user-decisions`), instructing
the AI to guide the user more closely through setup decisions — explaining what
it is about to do, why it recommends an approach, what alternatives exist, and
confirming direction before external account/console setups (such as Google
Cloud), major installs, model downloads or user-facing design choices.

December 3: playbook version 2026-12-03.4 on `neon-draft-1` clarifies MIME part
handling in sections 1, 3 and 7 so HTML-only mail, small decorative `cid:`
signature images and detached cryptographic signatures do not cause mass false
holds, while real attachments, inline non-image files, pasted screenshots,
malformed MIME and unrouted `.ics` invites still hold.

December 3: playbook version 2026-12-03.3 on `neon-draft-1` adds concrete,
vendor-neutral AI isolation patterns to section 4, separates setup-agent access
from the daily reading route, disqualifies common non-isolating shortcuts and
requires canary checks across the reading client's full enabled toolset.

December 3: playbook version 2026-12-03.2 makes the AI responsible for preparing,
filing and confirming issue reports. Manual filing is a last resort when the AI
has no available authorized submission method.

December 3: playbook version 2026-12-03.1 replaces numbered goal labels with
plain task headings and descriptive verification labels. Handover describes what
works and what remains. Requirements and behavior are unchanged.

December 2: playbook version 2026-12-02.3 on `docs/playbook-setup-lessons`, based
on `docs/playbook-concise`, applies lessons from the synthetic setup trial:
establish test/real use early, explain Gmail enrollment and verify scope, preserve
connection errors, explain the installed components and report capability
milestones. All four goals and real-data activation requirements remain in place.
Documentation only; no application or machine configuration changed.

December 2: playbook version 2026-12-02.2 on `docs/playbook-concise`, branched from
`docs/playbook-four-goals`, consolidates repeated verification summaries into
section 7 and tightens setup, access and handover wording. Four-goal structure,
privacy requirements and selected-extension checks are retained. Documentation
only; no installation or activation.

December 2: playbook version 2026-12-02.1 reorganizes setup around README's four
outcomes: automatic local copies, an isolated AI-readable destination, private
review and persistent status/pause/resume controls. App-managed cloud processing,
mirrors and sending are selected extensions. Each outcome has observable checks;
handover distinguishes synthetic verification from authorized live operation.
This is a documentation revision, not an application install or activation.
The repository is currently public; keep runtime data and private diagnostics out
of source and reports. Earlier private-repository descriptions are historical.

November 18: PR #15 merged the documentation-only project direction. README.md
is the human entry point; PLAYBOOK.md is the complete installation contract.
Earlier application code remains in Git history and existing branches/worktrees;
installed software and private runtime data are untouched.

November 18 safety review: playbook version 2026-11-18.2 adds host/installer and
model-artifact trust, least-privilege enrollment and TLS, protected local rendering,
explicit outbound envelope checks, resource limits and stale-backup reconciliation.
Acceptance rows require evidence for these safeguards; README explains remaining
risk and safe setup access. Documentation checks do not certify an implementation.
Keep the version current whenever changing instructions and record it in setup
receipts/manifests and handover. Source changes use a task branch and PR; no
application installation or activation is part of this documentation task.

This repository is the sole home for the setup playbook. PR #14 and the older
distribution PR #12 are superseded by this direction.

November 18 cleanup: removed the obsolete repository reference and preservation
instruction. The current documentation uses this repository as its source.

November 19: README uses "project folder" and gives returning users two steps
with a pasteable resume prompt that explains the setup receipt and preserves
existing work and the processing pause. Playbook instructions are unchanged.

November 19: shortened the README introduction to summarize local email scrubbing,
cloud AI, organized results and user-controlled actions. Setup safeguards remain
in PLAYBOOK.md; its instructions are unchanged.

November 19: playbook version 2026-11-19.3 requires an opening explanation that
prerequisites need not be installed beforehand, private email and credentials stay
out of chat, administrator approval is limited to specific explained steps, host
protections stay enabled and setup can be paused at any time. Pausing preserves
work and records the resume point. Removed that paragraph from README.md.

November 19: playbook version 2026-11-19.4 explicitly requires a plain-language
setup plan, a demonstration and simple operating instructions, and help getting
a local coding agent when access is missing. Existing instructions cover a bare
OS, software/model selection and installation, minimal questions, guided manual
steps and secure local credential entry. README's setup prompt now delegates
these requirements to the playbook.

November 19: shortened README's returning-user section to opening the same project
folder and a brief continuation prompt that preserves work and the processing pause.

November 19: renamed the playbook file to PLAYBOOK.md and updated all README and
handbook references, including the setup URL and continuation prompt. Playbook
instructions and version are unchanged.

November 19: playbook version 2026-11-19.5 separates cloud setup questions into
preferred behavior, service, a recommended connection and relevant spending limits.
Defines cloud AI and API connections in plain language, replaces the bundled
technical question and requires cost context before asking for a budget.
