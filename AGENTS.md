# Repository instructions

## What this repository is

A scratchpad of hacks, not a product. Shortcuts the RefineID product
repositories forbid are allowed here: do not file them as findings (a leak of a
PIN or PUK is the exception, below), and do not rewrite code to product standard
unless asked. One rule about secrets holds: nothing here may actively leak a PIN
or PUK, by any route. That includes printing or logging one, sending it to
another machine or service, writing it to a file or shell history, and
committing it. A PIN or PUK may be handed only to the local program that talks
to the card. How commits are made is not relaxed: the hooks in `githooks/`
apply. See "Rules of this repository" in the README.

## Worktree policy

- Reading does not require a worktree; writing does. The main checkout is
  never edited directly. Before writing code or modifying files for any task,
  create a dedicated git worktree strictly under `../wt/`
  (e.g., `../wt/refineid-hack-<topic>`) on a `<topic>` branch. Never
  work directly on `main` or modify files in the main checkout.
- All worktrees MUST live strictly under `../wt/`, never loose beside
  repositories or in parent directories.
- Never put a git worktree under `/tmp`. It is cleared on reboot and takes the
  branch's only checkout with it.
- One task, one worktree, one branch (`<topic>`), one pull request per branch.
- Merge the pull request once local verification passes, and the review
  too when one ran; then remove the worktree and branch and fast-forward
  `main`.

## Source comments

- Comments explain what the code does now and the constraints it honors.
  Past bugs, previous implementations, and explanations of what a fix changed
  belong in commit messages, not source comments.

## Commits and integration

- Commits are cheap backups. Make small, focused commits often, without
  asking for permission, once the required commit checks pass.
- Complete the integration without waiting for another instruction: push
  the task branch, open a pull request, and merge it into `main` once the
  required checks pass. Sync local `main` with the merged remote.
  Use squash merges to keep the `main` history linear; do not use merge commits.

## File bugs when problems are seen

- Standing instruction: as soon as you observe a confirmed bug, broken
  tool, documentation defect, or secret-handling flaw (outside the
  product-standard shortcuts and throwaway experiments allowed by "What
  this repository is" above), file a GitHub issue (`gh issue create`,
  with `-R <owner>/<repo>` when filing from another checkout) immediately
  in the owning repository with sanitized evidence, without waiting for
  user permission or the end of the task, whether the fix will happen next
  or in a later branch (following the secrecy, personal-data, and
  security-reporting rules below). Do not file issues for defects in the current branch's own
  unmerged changes; fix those in the branch.
- Search existing open issues first. Reuse the matching issue and add only
  new, useful evidence instead of creating a duplicate. Group findings only
  when they share a cause and can be resolved by one focused change.
- State the observed behavior, expected behavior, affected repository-relative
  paths, reproduction or inspection evidence, impact, and acceptance checks.
  Distinguish observations from hypotheses and specification requirements.
  Never claim an unexecuted test or hardware operation was verified.
- Keep speculative improvements in working notes until they have a concrete
  problem and useful acceptance criteria. Avoid issue spam and severity claims
  unsupported by evidence.
- Never put credentials, PIN data or candidate lengths, card secrets,
  personal data, private workspace paths, or persistent device identifiers
  in issue text, logs, screenshots, attachments, or reproduction fixtures.
  Report security-sensitive findings through the repository's private
  reporting process; if no safe channel is available, notify the user
  without publishing sensitive details.
- An issue does not excuse a broken gate or incomplete work needed to make
  the current task correct. Fix findings required for the task before handing
  it over; file independently deferred work with a clear scope.
- Link newly filed or reused issues in the task handoff. If issue creation is
  unavailable, preserve a sanitized finding locally and report that it was
  not filed; never silently discard it.

## No backwards compatibility

- When code, a script, a command, an API, a file format or a setting is
  replaced, remove the old one in the same change. Do not leave
  compatibility wrappers, deprecated aliases, forwarding shims, fallback
  readers or migration paths behind.
- Update every caller, hook, CI job and document to the replacement in that
  same change instead of keeping the old entry point alive for them.

## Independent review

Default to self-review for disposable experiments and freeform hacking. Escalate
when an experiment affects a deep-review area below. Consider focused review
for parsers of card, radio or network input and for code moving into production.

The front agent chooses the review level from the effect of the complete change,
the consequences of an error, and what the available checks establish.
Only the front agent can close a change by self-review, including work delegated
to a worker. Assess related edits together. If the effect remains uncertain,
obtain independent review.

- **Self-review** when the effect is bounded, readily understood and directly
  verifiable. Inspect the final diff and run the relevant checks. Examples include
  a link repair, a display-only typo in source, and a routine version refresh
  from an unchanged trusted source with unchanged features and passing dependency gates.
- **Focused review** when a bounded question would benefit from independent judgment.
  Use one economical reviewer at ordinary effort. Give it the question, relevant
  context and diff, e.g. whether a retry can deliver a callback twice.
- **Deep review** for semantic changes to credential custody, trust decisions,
  cryptography, signing, card retry behavior, protocol or shared cross-platform
  contracts, security boundaries, release integrity (including CI security and build isolation), or
  agent authority and review gates. Choose it also for consequential concurrency,
  state-machine changes or uncertain interactions. Use one strong reviewer.
  Reserve maximum reasoning effort for a specific difficulty the agent can name.

Choose an authorized reviewer from a training organization distinct from every AI
author of the diff. Skip candidates of unknown provenance and clarify unknown AI
authorship before review. Respect quota and repository spending limits. If required
review is unavailable, stop and report the blocker. Merge only after it passes. Run the normal validation
gates at every tier and record the choice and its reason in one sentence in the
existing PR or handoff.

Run one reviewer at a time. The front agent closes a clean review or one where
every finding has been refuted with evidence. Check each finding,
explain rejected findings in the PR or handoff, implement accepted fixes and verify them.
A directly verified correction can close the review. Apply the deep-review
requirements to any newly introduced behavior. Only if the fixes materially
change the design or leave a consequential question open may the front agent
choose a different model for a further pass. Give it the revised diff, addressed
findings and remaining question. Never commission parallel opinions or a second
opinion on an unchanged diff.

Use the [review recipe](.agents/skills/deep-code-review/SKILL.md) for isolated,
read-only reviewer invocation.
