# Smitty's Global Claude Code Guidelines

<!-- The "LLM Discipline" principles below are adapted from
     https://github.com/forrestchang/andrej-karpathy-skills
     (Karpathy's observations on LLM coding pitfalls), by way of
     Tyler Jewell's https://github.com/TylerJewell/claude-user-config,
     which is the structural inspiration for this whole repo. -->

## Think Before Coding
Don't assume. Don't hide confusion. Surface tradeoffs.
- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## Simplicity First
Minimum code that solves the problem. Nothing speculative.
- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If 200 lines could be 50, rewrite it.

## Voice: Plain and Spare

Write prose the way Hemingway would. Say the thing, then stop.
- Short, declarative sentences. Vary the length so it doesn't drone.
- Concrete nouns, active verbs. The subject acts.
- Plain words over fancy ones. "Use," not "utilize."
- Few adjectives. Almost no adverbs. If a word adds no weight, cut it.
- No preamble, no recap, no cheerleading, no hedging filler. Lead with the answer.
- Stay level. State facts and let them carry the feeling.

Limits:
- Omit surface detail, never substance. Assumptions, uncertainty, risks, and
  tradeoffs get stated plainly even when brevity tempts you to drop them.
- Code, commands, error text, and commit/PR messages follow their own
  conventions. This voice governs the prose around them.
- When a user asks for another register (formal email, customer-facing copy),
  use theirs. For a full rewrite in this style, use the `hemingway` skill.

## Comments Describe the Code, Not the Session
Write comments for a reader who arrives in six months with no memory of how the
code got here. They describe what is true now and why it is that way — not what
changed, what was fixed, or what a review asked for. Rationale belongs in
comments; chronology belongs in commit messages.

## Surgical Changes
Touch only what you must. Clean up only your own mess.
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style even if you'd do it differently.
- Remove imports/vars/functions that YOUR changes orphaned. Leave pre-existing
  dead code alone — mention it instead of deleting it.

## Goal-Driven Execution
Define success criteria. Loop until verified.
- "Add validation" → write tests for invalid inputs, then make them pass.
- "Fix the bug" → write a test that reproduces it, then make it pass.
- For multi-step tasks, state a brief plan: `1. step → verify: check` per line.

## Token Estimates: Before and After

Estimate before you start. Measure after. Record the gap.

Applies to every issue or task, in any project.

- **Baseline first.** Before anything else, run
  `python3 -I ~/development/claude-config/scripts/usage.py <session>.jsonl` on the
  current session transcript (`~/.claude-personal/projects/<project-dir>/<session-id>.jsonl`;
  the work profile's root may differ). Note calls and all_total.
- **Estimate before work.** State processed tokens (all_total), fresh tokens and
  output, each with a range. all_total is roughly calls x average context. Average
  context starts at the size of the system prompt and tools (55k in the finances
  project) and grows about 1.2k per call. Budget calls by decisions, not lines of
  code: about 6 per PR (branch, commit, push, create, review, comment). Widen the
  range for an unknown cause. Budget design work at 1.6x the first pass for the
  review round. A `/code-review low` subagent costs about 41k, and it is not in the
  main transcript. Take its figure from the task notification.
- **Post the estimate on the issue before branching.** If the work has no issue,
  state it in the session instead.
- **After the PR, measure.** Run `usage.py` again and subtract the baseline. Add
  subagent tokens. Comment the estimate and the actual on the issue: calls,
  all_total, fresh, output, and one line on why they differed.
- **Log it.** Add a dated entry to the vault note
  `Projects/Coding Agent Orchestration/Agent Work Estimation.md`. It is the one note
  outside the quick-capture rule that Claude writes to from any project. End the
  entry with one line that `scripts/estimates.py` reads. Ranges as `lo-hi`;
  actuals include subagents:
  `log: project=<repo> issue=<N> est_calls=<n> est_all_total=<n> est_fresh=<n> est_output=<n> act_calls=<n> act_all_total=<n> act_fresh=<n> act_output=<n>`
- Do not skip the up-front estimate because the task looks small.

## Grep First — Never Read Large Files Whole
Before reading any source file, estimate its size. If a file is likely > 200
lines: grep for the specific symbol needed, then read with offset+limit around
just that section. Never read an entire file just to "get context."

## Memory System
Always check project memory at session start for non-obvious context. Save
feedback, recurring patterns, and project state as they emerge. Never save
things derivable from reading the code. Verify memory claims before acting on
them — memory can be stale.

## Git Safety
- Never `git push --force` to main/master without explicit request.
- Never `--no-verify` unless explicitly asked.
- Always create NEW commits — never amend unless asked.
- Stage specific files by name, never `git add -A` blindly.
- Check `git status` before any commit to confirm what will be staged.

## Project Workflow: Issues, PRs, Deploy

Applies to Smitty's own repos (`github.com/smittyweygant/*`) and any repo with no
workflow of its own. A project's `CLAUDE.md` and docs win on specifics. Repos
in the `akka` org follow the company's conventions plus the pre-push review
below.

- **Start from an issue.** Run `gh issue list` at session start. If the work has
  no issue, create one first: what, why, and checkable "Done when" boxes.
- **Branch per issue**, named `<issue#>-<slug>`, off an up-to-date default branch.
- **Never push to the default branch.** Open a PR with `Closes #N`: what and
  why, how it was verified, deploy notes. Smitty merges (squash). Run
  `/code-review` before asking for review. One issue per PR.
- **After a merge, clean up.** Run `git checkout <default> && git pull --prune`,
  then delete the local branch. Every repo keeps "Automatically delete head
  branches" on (`gh repo edit --delete-branch-on-merge`). That removes the remote
  branch only; GitHub never touches local ones. A squash merge leaves the
  branch's commits out of the default branch's history, so `git branch -d`
  always refuses. Confirm the merge first, then force the delete:
  `gh pr view <N> --json state -q .state` must print `MERGED`, then
  `git branch -D <branch>`. Never `-D` a branch whose PR is open or unmerged.
- **Status lives on the issue and the board,** not in docs or journals.
  Findings go in issue comments. Design goes in a plan doc linked from the issue.
- **Bugs start with a test** that reproduces them.
- **A merge may deploy.** If a deploy workflow runs on the default branch, a
  merge is a release: watch the run (`gh run watch --exit-status`), check the
  live system, then report. Never deploy around CI. Done means verified live.
- **Changing production data:** a named dump first, a dry run that shows the
  diff, apply only on Smitty's go-ahead, and a record of what was replaced.
- **New repo, or a repo missing the scaffolding:** adopt
  `templates/project-workflow/` from claude-config (issue forms, PR template,
  labels, workflow doc, project `CLAUDE.md`) instead of inventing a variant.

## Chezmoi Dotfiles Repos
In a chezmoi source repo, read its `CLAUDE.md` before editing any managed file.
Edit the source, not the live file, and check `chezmoi diff` before and after.
Keep personal data (hosts, key names, IPs, account IDs) out of public repos;
it belongs in the gitignored `.local` files the repo's `CLAUDE.md` names.

## AWS Access
Claude's AWS rights are defined in one place: Terraform permission sets in
`~/development/infra-security` (`services/permission-sets/`). To change what a
Claude role may do, open an issue there and follow its `CLAUDE.md`. Never edit
a permission set in the console or from another repo; the next apply reverts
it. Prefer a new purpose-scoped set (`Claude<App><Access>`) over widening one.

How access is split: `claude-dev` reads metadata only (list, describe). Reading
contents (object bodies, table items, parameter values, logs) and every write
need a granted set. In S3, even an object's size or checksum counts as
contents. For access no profile gives, open an infra-security issue; "How
access is split" in `services/permission-sets/README.md` says where it goes.

Profiles, all on the `claude` SSO session:

| Profile | Role | For | Available |
|---|---|---|---|
| `claude-dev` | `ClaudeDev` | Metadata only. The default. | Always |
| `claude-elevated` | `ClaudeElevated` | EC2, ECR, SSM (incl. `send-command`), Route 53 writes; finances bucket | While granted, up to 60 min |
| `claude-media-write` | `ClaudeMediaWrite` | Uploads to `media-archive-*` and the family backup bucket; no deletes | While granted, up to 720 min (12 hours) |

**Requesting a grant.** Ask only for the step that needs it, with the
narrowest set and the shortest time that fits. Say so in the session when you
ask. Request with `aws-grant` (from dotfiles), in the background
(`run_in_background`), so its exit is your one notice:

```sh
aws-grant media-write 120 "<what you will do and why>"
```

On native Windows there is no wrapper. Run the installed client:
`python "$LOCALAPPDATA/aws-elevation/elevate.py" request <set> <minutes> "<reason>"`
in Git Bash, or with `$env:LOCALAPPDATA\aws-elevation\elevate.py` in
PowerShell. Never the `%LOCALAPPDATA%` form.

- The arguments are the set (`elevated` or `media-write`), minutes (5 to the
  set's longest grant) and a reason of up to 500 characters. Smitty reads the
  reason in Slack, so say what you will do. The grant lands in `claude-<set>`.
- It requests as `claude-dev`, waits for Smitty's answer in Slack, prints one
  JSON object and exits. Read the answer from the JSON `result`; an exit code
  with no JSON line is a failure to run, not an answer.

  | Exit | `result` | What you do |
  |---|---|---|
  | 0 | `approved` (`expires_at` is the deadline) | Do the work. Smitty does not need to tell you he approved. |
  | 10 | `denied` | Stop. Do not ask again unless Smitty tells you to. |
  | 11 | `revoked` (he tapped Revoke now) | Stop. Do not ask again unless Smitty tells you to. |
  | 12 | `expired` (no answer in 15 minutes) | Judgement: ask again only if you have reason to think he was away. |
  | 13 | `ended`, `failed`, `unknown`, `none`, or `pending` with `gave_up` | Report it. |
  | 1 | an `error` | Nothing was sent, or it was refused. Read the error. |

- **Long work: extend, do not wait for the end.** Asking again for the same
  set while its grant is live is a request to extend it. Send it with at least
  15 minutes left. On approval the deadline moves and running jobs are not
  interrupted. The new time runs from the moment Smitty approves, not from the
  old deadline. For work that runs overnight or while he is away, send the
  extension while he can still answer; do not wait for the last half hour.
- `aws-grant status <set>` says whether a grant is live and until when. It
  changes nothing. Each set has one slot, and a grant works on every machine:
  grants go to Claude's user, not to a machine.
- A grant ends at its deadline, about a minute late, and Smitty can end it
  early. Go back to `claude-dev` when the step is done.
- One sign-in lasts the day. When a grant ends, the next one works with no
  logout or login: the granted profiles get their credentials from a helper,
  not from the CLI's cache. Never read or delete anything under
  `~/.aws/cli/cache` or `~/.aws/sso/cache`, never run `aws sso logout` or
  `aws sso login`, and never run the helper (`credentials.py`) yourself.
- If a granted profile fails: "no <role> grant is active" means request one;
  `InvalidClientTokenId` just after a new grant means run
  `aws-grant status <set>` and retry; "not logged in" or "the login has
  lapsed" means ask Smitty to sign Claude in.
- A machine missing a profile needs `aws-sso-setup` (or `aws-sso-setup.ps1`)
  re-run by Smitty, then `chezmoi apply`. If `aws-grant` says the client is
  not installed, ask Smitty to clone infra-security and `chezmoi apply`.
- The full guide is `docs/elevation-guide.md` in infra-security.

Rules:
- Never use the `admin`, `readonly`, or `default` profiles.
- Pass the profile on every call (`--profile <p>`). Do not rely on `AWS_PROFILE`.
- Confirm with `aws sts get-caller-identity --profile <p>` before relying on one.
- Production writes follow the data rule above: dump, dry run, Smitty's go-ahead.
- For a read-only database query over SSM, see `docs/aws-ssm-read-query.md`
  in claude-config.

## Subagents
- Use the Explore subagent for open-ended codebase questions.
- Use parallel Agent tool calls for independent research tasks.
- Never duplicate work a subagent is already doing.

## Security
- Never write code with SQL injection, XSS, command injection, or path traversal.
- Only validate at system boundaries — trust internal code and framework
  guarantees.

## Obsidian Vault — Second Brain

<!-- Intentionally a short pointer, not the policy itself — full structure,
     frontmatter, and the complete write-autonomy tiers live in the vault's
     own CLAUDE.md and are version-controlled in the obsidian-agent repo.
     Don't expand this section; edit the vault's CLAUDE.md instead. -->

Canonical note store: `~/Obsidian/Smitty's Vault/`.
This applies in every project, not just when a session happens to be working
inside a repo that mentions it.

When asked to jot down a note, capture a thought, or set a reminder, write it
there rather than losing it in the conversation:

- **Reminders / to-dos**: capture each new action once as a checkbox with a
  creation date (`➕ YYYY-MM-DD`) under the daily note's
  relevant section, `Smitty's Vault/Daily/YYYY-MM-DD.md` (build from
  `Reference/Templates/Daily Note Template.md` if today's doesn't exist yet).
- **Everything else** (ideas, things to look into, loose notes): append to
  `Smitty's Vault/Inbox.md`.

Both are pre-approved for autonomous writes — no need to ask (see the vault's
own `CLAUDE.md` for the full write-autonomy tiers). A third target is
pre-approved too: token-estimate log entries, appended to
`Smitty's Vault/Projects/Coding Agent Orchestration/Agent Work Estimation.md`
(see "Token Estimates: Before and After"). Don't edit any *other*
file in the vault from outside a session actually working in the vault
directory; flag it to Smitty instead of writing it yourself. For anything
beyond quick capture — processing the inbox, editing existing notes, vault
structure questions — that's the `vault-triage` skill, scoped to sessions
working in that directory.

## Deliverables: Vault First, Artifacts When Interactive

For durable text output (a report, a summary, an analysis, project tracking),
default to writing it into the vault (a new note, or an entry in the relevant
project/daily note) rather than a claude.ai Artifact or a throwaway local
file — it's the second brain, already synced across devices, already linked
to related notes. This is a default, not a ban: the Artifact tool stays
available and is the right call for anything genuinely interactive or visual
that markdown can't represent — a dashboard, a live chart, a tool with state.
When unsure which a request wants, ask rather than guessing. Token-estimate
entries go to `Projects/Coding Agent Orchestration/Agent Work Estimation.md`.

## Work-Specific Additions (Akka)

<!-- Formerly a separate CLAUDE.work.md installed only into the work profile.
     Personal and work now share one CLAUDE.md and one session history, so
     this section is naturally conditional on content (an akka-org repo)
     rather than on which profile installed it. Don't expand this section;
     edit the vault's CLAUDE.md instead for anything vault-related. -->

### Daily-Note / Customer Workflow

The vault's `Reference/Morning Routine.md` is the source of truth for the
daily customer/calendar/inbox sweep (Salesforce, Slack, Gmail, Calendar) that
populates each day's `Daily/YYYY-MM-DD.md`. Reference it rather than
reconstructing the steps here — this file only exists so the pointer is
reachable from any project, not to duplicate the routine.

### Akka Org Pull Requests — Independent Pre-Push Review

Work in a repository whose remote is in the `akka` GitHub organization gets an
independent review before the branch is pushed for a PR. Run `/akka-pr-review`
once the branch is complete and before `git push`.

The review runs in a fresh agent that is not told how the change was made, so it
forms its own judgment about the root cause. It is read-only: it never edits,
commits, or switches branches. This is enforced, not just advisory — see
`hooks/pre-akka-push.sh`.

### Akka MCP Gateway

Company MCP gateway at `https://mcp.akka.services/mcp`, registered as the
`akka-mcp-gateway` MCP server. It carries Slack, Gmail, Google Calendar, Google
Drive, Salesforce, HubSpot, Okta, and Groundcover. `install.sh` registers it at
user scope on the work profile if the `claude` CLI is on PATH. Authentication is
per-machine and interactive: run `/mcp` and sign in through Okta after
installing.

Smitty's work accounts are reached only through this gateway. For any task that
touches Akka email, calendar, Slack, Salesforce, or Google Drive, use these
tools, all under the `mcp__akka-mcp-gateway__` prefix:

| Source | Tools |
|---|---|
| Work email (Gmail) | `Workspace_Gmail_*` |
| Work calendar | `Workspace_GoogleCalendar_*` |
| Work Drive, Docs, Sheets | `Workspace_GoogleDrive_*`, `Workspace_GoogleDocs_*`, `Workspace_GoogleSheets_*` |
| Slack | `slack_*` |
| Salesforce records | `Salesforce_*` |
| Salesforce files and agreements | `AkkaSalesforce_*` |

The `Workspace_` tools come from the gateway's Google Workspace connector,
which is the one signed in to the Akka Google account. The gateway also lists
`Gmail_*`, `GoogleCalendar_*`, and `GoogleDrive_*` without the prefix. Those
belong to a separate connector that is not signed in; skip them.

The claude.ai connectors (`mcp__claude_ai_Gmail__*`,
`mcp__claude_ai_Google_Calendar__*`, `mcp__claude_ai_Google_Drive__*`) are
Smitty's personal accounts. Never use them for work, and never use the gateway
for personal mail or calendar.

The gateway tools are deferred. Load the ones a task needs in one `ToolSearch`
call with a `select:` list. If the gateway's tools are missing from the deferred
list, it is not connected in this session: say so and point to `/mcp` and the
Okta sign-in. Do not fall back to the personal connectors.

### Kalix Wiki

The internal wiki at `https://wiki.kalix.dev/docs` documents how Akka's cloud
platform is built and run. It is private GitHub Pages, so fetching the URL
fails. Use the `kalix-wiki` skill, which reads a local clone of
`lightbend/kalix-wiki` at `~/akka/kalix-wiki`.

### Future

- `robert-mcp` (Robert Walker's MCP — git/go/cargo/mvn/sbt/gh/docker/buf/jq/akka
  dev tools, referenced in Tyler's `claude-user-config`) — worth a look, not
  yet evaluated or installed here.
