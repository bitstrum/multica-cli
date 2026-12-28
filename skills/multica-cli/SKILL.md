---
name: multica-cli
description: "Use when a local coding agent (Codex, Claude Code, Cursor, or similar) needs to operate Multica through the authenticated `multica` CLI: reading or updating issues, comments, metadata, labels, custom properties, subscribers, projects, workflows, saved views, agents, squads, runtimes, repos, skills, autopilots, attachments, or workspace state; searching issues; deleting issues; inspecting or cancelling agent runs; replying to a Multica issue from an external agent; creating or triaging issues; checking linked pull requests; or safely handling Multica mention/status side effects without relying on the Multica hosted agent runtime."
---

# Multica CLI

Use the local `multica` CLI as the source of truth. This skill teaches an
external agent how to drive Multica safely; it does not grant permissions.
Permissions come only from the user's installed CLI, selected profile,
workspace, and explicit approval to run commands.

## Start Safely

1. Verify the CLI and account state before doing work:

```bash
multica version
multica auth status
multica config show
```

**Versions.** This skill covers `multica` **v0.6.0 or newer** and was last
checked against v0.17.0. Anything added after v0.6.0 is marked with the release
that introduced it. `(v0.10.0+)` in a heading covers that section, and in a
sentence it covers that paragraph or list item. In a code block, `# v0.10.0+`
covers its own line, or, on a comment line of its own, every line below it up to
the next blank line. A marked command needs that release on **both** the CLI and
the server. **Never run a marked command before you have checked both
versions** in this session; one check covers the rest of it. Pass the same
`--profile` you use for everything else:

```bash
multica version        # the CLI
multica config show    # server_url: the server this profile talks to
curl -fsS <server_url>/api/config     # JSON; read its server_version field
```

- Your working version is the lower of the two. A self-hosted server answers
  with its release. Multica Cloud (server_url unset or on multica.ai) omits
  `server_version` and always runs the latest release, so there the CLI decides.
  `/api/config` is public and needs no token; it is the only HTTP call this
  skill makes.
- A self-hosted server that answers without `server_version` (a build without a
  release stamp), or does not answer at all, has an unknown version. Do not
  assume the latest: say so, and use only unmarked commands unless the user
  tells you the server's release.
- Skip everything marked above your working version: do not try it, and do not
  route around it. Tell the user which release it needs and who upgrades it: the
  CLI with `multica update` (or `brew upgrade multica-ai/tap/multica`), a
  self-hosted server through its operator. A newer CLI may also refuse a call
  with "this server version does not support …"; that means the same thing.
- Below v0.6.0 on either side, stop and ask the user to upgrade.
- Newer than v0.17.0: assume commands or flags exist that this file does not
  describe. Treat `multica <command> --help` as the source of truth, and check
  `multica --help` and `multica issue --help` before telling the user the CLI
  cannot do something.

If this skill sits inside a checkout or plugin install of its repository,
`scripts/lint-skill-commands.py` (two directories above this file) lists the
drift in under a second; it only runs `--help`.

If `multica auth status` reports no active session, the CLI is not logged in.
Stop and have the user authenticate; do not try to fake credentials:

```bash
multica login        # interactive auth + workspace setup
multica setup        # alternative: configure CLI, authenticate, start daemon
```

On a machine with no browser (SSH, containers, cloud VMs), `multica login --remote`
and `multica setup --remote` (v0.16.0+) print a URL to open on another device,
then take the code it shows back into the terminal. `setup cloud` and
`setup self-host` take the same flag. This is still the user's step to run.

2. Use the correct workspace and profile. Discover what is available, then
prefer explicit flags when the user names them:

```bash
multica workspace list --output json                 # which workspaces exist
multica workspace switch <workspace-id>              # set the default for this profile
multica --profile <profile> --workspace-id <workspace-id> issue list --output json
```

3. Prefer `--output json` whenever a command supports it. Parse JSON rather than
scraping tables.

4. Never expose or store tokens, cookies, API keys, or CLI config secrets. Do
not bypass workspace permissions by calling private HTTP APIs directly.

## Command Reference

The flags below are the common ones for the issue workflow you will use most.
You do not need `--help` for these. Run `--help` only to confirm a rejected flag
or to explore the long-tail namespaces, whose shapes vary and are not duplicated
here. `[ ]` marks optional flags; `|` marks mutually exclusive ones.

```bash
# Read
multica issue get <id> --output json
multica issue get <id> --compact --fields id,title,status,description --output json   # v0.17.0+: --compact drops null and empty keys; --fields limits the response
multica issue list [--status <s>] [--assignee <name> | --assignee-id <uuid>] [--project <id>] [--priority <p>] [--metadata key=value] [--sort <col>] [--direction asc] [--limit N] [--offset N] --output json
multica issue search <query> [--include-closed] [--limit N] --output json
multica issue children <id> --output json
multica issue pull-requests <id> --output json
multica issue metadata list <id> --output json
multica issue timeline <id> [--activity-only] [--action <a,...>] [--since <RFC3339>] [--tail N] --output json

# Comments (read) — see Reading Comments below before picking a mode
multica issue comment list <id> --roots-only --summary --compact --output json   # scan threads cheaply
multica issue comment list <id> --thread <comment-id> --tail 30 --compact --output json  # open one thread
multica issue comment list <id> --recent N --compact --output json               # N most active threads
#   also: --since <RFC3339>, --full (unfold resolved threads),
#         --before/--before-id <cursor> for pagination

# Create / update
multica issue create --title "..." [--description-file <path>] [--priority <p>] [--status <s>] [--assignee <name> | --assignee-id <uuid>] [--parent <id>] [--stage N] [--project <id>] [--due-date YYYY-MM-DD] [--start-date YYYY-MM-DD] [--attachment <path>] [--attachment-id <uuid>] [--allow-duplicate] --output json
multica issue update <id> [--title "..."] [--description-file <path>] [--status <s>] [--priority <p>] [--assignee <name> | --assignee-id <uuid>] [--parent <id> | --parent ""] [--stage N] [--due-date YYYY-MM-DD] [--start-date YYYY-MM-DD] [--no-start]
multica issue edit-description <id> --old "<exact text>" --new "<text>" [--replace-all]   # v0.12.0+: or --old-file / --new-file
# v0.10.0+: the same change on many issues; one row per issue, non-zero exit if any was skipped. Dry-run first.
multica issue batch update <id>... [--ids-stdin] [--status <s>] [--priority <p>] [--assignee <name> | --assignee-id <uuid> | --unassign] [--add-label <l>] [--remove-label <l>] [--property Name=Value] [--dry-run] [--no-start] --output json

# Status / assignment — <status> is a status KEY. Built-in: backlog | todo | in_progress | in_review | done | blocked | cancelled;
# a workspace can add custom keys (multica issue-status list). An unknown key errors with the full list.
multica issue status <id> <status> [--no-start] [--duplicate-of <original-id>]   # --duplicate-of (v0.6.1+) needs cancelled
multica issue assign <id> --to <name> | --to-id <uuid> | --unassign [--no-start]

# Saved views (v0.8.1+) — the issue lists people curate in the app; writes show in their sidebar, see Saved Views
multica view list --output json
multica view issues <view> [--limit N] [--cursor <next_cursor>] [--fields id,identifier,title,status] --output json
multica view create --name "..." [--status <s>]... [--assignee <name>]... [--label <l>]... [--visibility private|workspace] [--dry-run] --output json   # v0.10.0+
multica view update <view> [--status <s>]... [--clear-filters] [--dry-run] --output json   # v0.10.0+
multica view delete <view>   # v0.10.0+

# Delete (v0.10.0+) — permanent; see Write Workflow
multica issue delete <id>... [--dry-run] [--yes]

# Comment (write) — body always via file, see Write Workflow below
# --parent is required when a comment triggered your task; see Issue Comments
multica issue comment add <id> [--parent <comment-id>] --content-file <path> [--attachment <path>]
# Question card (v0.17.0+) — asks people to choose; see Asking a Question
multica issue question ask <id> --file <questions.json> [--content-file <path>] [--parent <comment-id>] --output json

# Metadata
multica issue metadata set <id> --key <k> --value <v> [--type string|number|bool]
multica issue metadata delete <id> --key <k>

# Labels — issue label add/remove take a label UUID, so list the workspace labels first
multica label list --output json
multica issue label list <issue-id> --output json
multica issue label add <issue-id> <label-id>
multica issue label remove <issue-id> <label-id>

# Custom properties (workspace-defined fields)
multica property list --output json
multica issue property list <issue-id> --output json
multica issue property set <issue-id> --name <name> --value <v>
multica issue property unset <issue-id> --name <name>

# Subscribers (who gets notified; defaults to the caller)
multica issue subscriber list <issue-id> --output json
multica issue subscriber add <issue-id> [--user <name> | --user-id <uuid>]
multica issue subscriber remove <issue-id> [--user <name> | --user-id <uuid>]

# Runs — see Inspecting Runs below
multica issue runs <issue-id> --output json
multica issue run-messages <task-id> [--issue <issue-id>] [--since N] --output json
multica issue usage <issue-id> --output json
multica issue rerun <id> --output json
multica issue rerun-task <run-id> [--issue <issue-id>] [--fresh] --output json   # v0.7.2+
multica issue cancel-task <task-id> [--issue <issue-id>]

# Wakeups — rules that start agent runs later; see Wakeups below
multica issue wakeup list <issue-id> --output json
multica issue wakeup get <issue-id> <wakeup-id> --output json
multica issue wakeup runs <issue-id> <wakeup-id> --output json
multica issue wakeup events
multica issue wakeup create <issue-id> (--event <type> | --until-status <s> | --kind at --after 10m | --kind every --every 1h | --kind cron --cron "<expr>") [--agent-id <uuid>] [--instruction-file <path>] [--expires-in 72h] [--max-fires N] [--parent <comment-id>]
multica issue wakeup disable <issue-id> <wakeup-id>
multica issue wakeup delete <issue-id> <wakeup-id>

# Inbox (v0.11.1+) — the signed-in person's notifications; reads are safe, writes change their state (see Inbox)
multica inbox list [--unread] [--issue <key>] [--since 1d] [--archived | --snoozed] --output json
multica inbox count --output json
multica inbox read <notification-id>... | --issue <key>
multica inbox archive <notification-id>...
multica inbox snooze <notification-id>... | --issue <key> --until <time>   # v0.15.1+: --issue also works on an issue outside your inbox
multica inbox unsnooze <notification-id>... | --issue <key> [--discard]    # v0.15.1+: --discard removes only that standalone reminder
```

Note `issue assign` uses `--to` / `--to-id`, while `issue create` / `issue
update` use `--assignee` / `--assignee-id`.

Other namespaces follow the same shape; inspect them when the task needs them:

```bash
multica project --help
multica agent --help
multica squad --help
multica runtime --help
multica repo --help
multica skill --help
multica autopilot --help
multica attachment --help
multica label --help
multica property --help
multica chat --help
multica user --help
multica workflow --help       # v0.8.0+: statuses + handoffs; see Status and Assignment Side Effects
multica quick-action --help   # v0.12.1+: saved prompt presets; see Quick Actions
multica issue-status --help   # v0.8.2+: the workspace status catalog (create/update/archive are admin changes)
multica doc --help            # v0.14.1+: knowledge base docs, folders and comments; see Docs
multica environment --help    # v0.14.1+: start and stop a repo's declared environments; see Environments
multica mcp --help            # v0.15.0+: local stdio MCP server for coding agents; see MCP Bridge
multica app --help            # v0.17.1+: Connected Apps for this run (Feishu / Lark); see Connected Apps
```

## Reading Comments

Comment history is the most token-expensive thing you will read, and the read
modes are not interchangeable.

- `--recent N` caps **threads, not comments**, and each thread carries every
  descendant. On an issue with fewer than N root threads this returns the whole
  history. It is not a cheap read.
- Prefer two bounded reads: scan with `--roots-only --summary` (each root also
  reports `reply_count` and `last_activity_at`), then open only the threads that
  matter with `--thread <id> --tail N`.
- Add `--compact` to any JSON read. It drops echoed, null, and bookkeeping
  fields while leaving content untouched — always correct for an agent read.
- **Resolved threads are folded by default.** The complete-thread modes collapse
  a resolved thread to its root plus conclusion and report the dropped count on
  the root. That is not data loss; pass `--full` when you actually need the
  settled discussion.

```bash
multica issue comment list <issue-id> --roots-only --summary --compact --output json
multica issue comment list <issue-id> --thread <comment-id> --tail 30 --compact --output json
```

## Finding Things

`multica issue search` matches titles, descriptions, **and comment bodies**, so
a decision that only ever lived in a thread is still findable. Reach for it
before concluding something does not exist.

```bash
multica issue search "retry backoff" --include-closed --output json
multica issue list --metadata pr_number=123 --output json
```

A bare number or an identifier-shaped query (`412`, `AGE-412`) matches the issue
with that number, and the prefix is not validated — pasting an identifier from
another tracker can put an unrelated local issue at the top. The `match_source`
field is a display hint, not a filter.

## Write Workflow

Treat writes as side-effecting. If the user did not clearly ask for the write,
ask before running it. This includes creating comments, issues, status changes,
assignments, reruns, cancellations, deletions, label and property changes,
agent mentions, squad mentions, workflow and status-catalog changes,
saved-view, inbox and linked-PR changes, project archive/restore,
webhook/autopilot changes, and repo checkout operations.

`multica issue delete` (v0.10.0+) cannot be undone: it removes the issue's comments and
attachments, cancels its in-flight runs, and detaches (does not delete) its
children. Delete only issues the user named. `--dry-run` checks the selection
and your permission and lists what would go, so show the user that list and pass
`--yes` only after they confirmed it; without `--yes` a non-interactive run fails
without deleting, which is the safe outcome.

### File Paths Must Be Inside the Working Directory

`--content-file`, `--description-file`, and `--attachment` reject paths outside
the current working directory. This is deliberate: it stops a stale file from
another run or environment being picked up silently. Write the file into the
directory you are working in — **not `/tmp`, not a shared path** — or the
command fails.

```bash
# correct: relative to the working directory
multica issue comment add <issue-id> --parent <comment-id> --content-file ./reply.md
```

`--allow-external-file` overrides the check. Use it only when the user pointed
at that specific outside path, never to work around a failure you did not
diagnose.

### Issue Comments

For agent-authored comments, always write the body to a UTF-8 file and pass it
with `--content-file`. Do not use inline `--content` for structured comments:
shells can rewrite backticks, `$()` expressions, variables, quotes, and
newlines before the CLI receives them.

```bash
# Create reply.md with real newlines first, then:
multica issue comment add <issue-id> --parent <comment-id> --content-file ./reply.md
rm ./reply.md
```

`--parent` is conditional, not universal. When a comment triggered your task it
is **required** — the server rejects a top-level comment from such a task — and
its value must be the comment you are answering. When you are starting a new
top-level discussion on an issue, omit it. Never attach a reply to an unrelated
thread just to satisfy the flag.

Do not write literal `\n` escapes to fake line breaks.

### Issues and Metadata

Use files for long issue descriptions:

```bash
multica issue create --title "..." --description-file ./description.md
multica issue update <issue-id> --description-file ./description.md
```

To change part of a description, prefer `issue edit-description` (v0.12.0+) over
replacing the whole text. Quote the exact text as it appears now, with enough surrounding
text to be unique; `--replace-all` changes every occurrence. The edit lands even
while people are editing the description live, and fails only if someone changed
that exact text.

```bash
# v0.12.0+
multica issue edit-description <issue-id> --old "Status: draft" --new "Status: ready"
multica issue edit-description <issue-id> --old-file ./old.md --new-file ./new.md
```

`issue create` rejects a new issue when an active duplicate exists. Do not
reflexively retry with `--allow-duplicate` — read the existing issue first and
confirm the user really wants a second one.

Metadata is durable issue state, not a log. Read it on entry, but only write
high-signal facts future runs will re-read, such as `pr_url`, `pr_number`,
`pipeline_status`, `deploy_url`, `external_issue_url`, `waiting_on`,
`blocked_reason`, or `decision`.

```bash
multica issue metadata set <issue-id> --key pr_url --value <url>
multica issue metadata delete <issue-id> --key stale_key
```

Metadata is free-form per-issue KV. Custom **properties** are different: they
are workspace-defined typed fields, shared across issues, and creating or
archiving a definition is an admin-level change — set values, but leave the
definitions alone unless asked.

## Suppressing Agent Runs with `--no-start`

By default, `issue status`, `issue assign`, and `issue update` can enqueue a
fresh agent run — that is how work gets handed off. When you are only recording
ownership or progress for work that is **already underway**, that extra run is
wasted money and a duplicate worker.

```bash
multica issue status <id> in_progress --no-start
multica issue assign <id> --to <name> --no-start
multica issue update <id> --status in_review --no-start
```

Rule of thumb: handing fresh work to someone → omit it; writing down what is
already happening → pass `--no-start`.

`issue create --no-start` (v0.17.0+) does the same for a new issue: it suppresses
the agent or squad run that the create would start. It does not park the issue or
stop later stage or blocker unblocks.

## Asking a Question (v0.17.0+)

`multica issue question ask` posts a question card on an issue. People answer by
choosing options or writing their own answer, and submit the whole card at once.
Their answer is posted as a reply under the question and starts your next run,
which names each question and the chosen option ids.

```bash
# v0.17.0+
multica issue question ask <issue-id> --file ./questions.json --content-file ./context.md --parent <comment-id> --output json
```

- The card file is UTF-8 JSON inside the working directory: 1 to 4 questions,
  each with a unique `id`, a `title`, a `type` of `single` (the default) or
  `multiple`, and 2 to 6 `options` with unique `id` and `label` values. A single
  choice question may mark one option `recommended`. `allow_other` defaults to
  true, which offers a written answer.
- `--content-file` holds the text shown above the card. A run triggered by a
  comment must ask under that comment, so pass its id as `--parent`.
- A posted question is your reply for that thread. After it succeeds, end your
  turn: do not post another comment there, change the status, or continue on a
  guessed answer.
- The card is a write like any comment, so follow the Write Workflow rules.
  Inside an agent run the CLI derives an idempotency key, so resending the same
  card is safe.

## Agent Skills and Skill Visibility (v0.16.1+)

```bash
multica agent skills remove <agent-id> --skill-ids <id,...> --output json   # v0.16.1+: the agent's other assignments stay
# v0.17.0+
multica skill create --name "..." --description "..." --visibility workspace|members [--visible-to <user-id,...>]
multica skill update <id> --base-revision <rev> [--visibility workspace|members] [--visible-to <user-id,...>]
```

- `--visible-to` applies only with `--visibility members`: it names the members
  who may view the skill, besides you and workspace admins. On update,
  `--visibility workspace` clears it.
- `skill update` replaces the content and description whole, so pass the
  `--base-revision` from `multica skill get`. A conflict means someone saved the
  skill since, and nothing was written.
- Removing skills from an agent, or changing who can see a skill, is a write.
  Ask first unless the user asked for that exact change.

## Mention Side Effects

Mention links are actions, not decoration:

```text
[@Name](mention://agent/<agent-id>)     # enqueues that agent
[@Name](mention://squad/<squad-id>)     # enqueues the squad leader
[@Name](mention://member/<user-id>)     # NOTIFIES that person
[@all](mention://all/all)               # broadcasts to the workspace
[MUL-123](mention://issue/<issue-id>)   # renders an issue link
[Name](mention://project/<project-id>)  # renders a project link
```

Three of these reach someone. `agent` and `squad` enqueue agent work that costs
money; `member` notifies a human, and `@all` notifies the whole workspace. Only
`issue` and `project` are inert links you can use freely.

Look up real UUIDs with JSON output before constructing mentions:

```bash
multica agent list --output json
multica squad list --output json
multica workspace member list --output json
```

Do not mention an agent just to thank, acknowledge, or sign off. Re-mentioning
an agent in a reply can trigger another run and create loops. The same restraint
applies to people: mention a member when they need to act, not to be polite.

## Status and Assignment Side Effects

Status changes are not cosmetic. They can enqueue or stop work.

- `backlog` parks an agent-assigned issue.
- Moving `backlog` to `todo` or another active status can enqueue the assignee.
- `done` and `cancelled` are terminal states.
- `in_review` is useful while a PR or human review is pending, but it is still a
  write.
- Any of these can be recorded without starting a run — see `--no-start` above.
- (v0.8.0+) Statuses follow the issue's **workflow** (the project's, or Default). A
  workflow step can carry a handoff: entering that status hands the issue to
  the step's handler with its instructions. A handoff to an agent starts that
  agent's run, so a status change can wake someone other than the assignee; a
  handoff to a member assigns without starting anything. An issue created in a
  project **without an assignee** goes straight to its status's handler, so an
  agent handler starts at once; create it in `backlog` to start nothing. The
  docs do not say whether `--no-start` suppresses a handoff, so do not rely on
  it. Before moving or creating an issue in a project, read its workflow:

```bash
# v0.8.0+
multica project workflow get <project-id>
multica workflow get <workflow> --output json    # "default" for the Default workflow
```

`multica issue batch update` (v0.10.0+) can start agent runs just like `issue update`,
except that it can do so on every issue it changes; `--no-start` applies the
change without starting any. Run it with `--dry-run` first and read the rows
before writing.

Archiving a project (`multica project archive <id>`, v0.10.0+) stops it accepting new
issues and **pauses every autopilot that files into it**; `project restore`
does not resume them. Tell the user which autopilots that affects before
archiving. `project list` hides archived projects unless you pass `--archived`.

Changing a workflow or its handoffs (v0.8.0+: `workflow create|update|delete`,
`workflow handoff set`, `project workflow set`) rewires who gets woken for every
issue that uses it; treat it as an admin change and do it only when asked.

- (v0.15.1+) `multica workflow handoff set --route-by-instructions` lets an agent
  or squad handler pick the next status from its instructions instead of `--next`
  or `--back`. Only agent and squad handlers support it, and turning it on clears
  `--next` and `--back`.
- (v0.15.1+) `multica project create --workflow <id|name|default>` sets the
  workflow a new project uses.

When creating sub-issues for ordered work, use stages and `backlog` for later
steps. The parent assignee is woken only when every sub-issue in a stage
finishes:

```bash
multica issue create --title "Research" --parent <id> --assignee <agent> --stage 1 --status todo
multica issue create --title "Build" --parent <id> --assignee <agent> --stage 2 --status backlog
multica issue children <id> --output json
```

## Inspecting Runs

When an issue looks stuck or a result is confusing, read the execution history
instead of guessing from comments.

```bash
multica issue runs <issue-id> --output json                       # what ran, and how it ended
multica issue run-messages <task-id> --issue <issue-id> --output json  # what that run actually did
multica issue usage <issue-id> --output json                      # aggregated token cost
multica issue timeline <issue-id> --activity-only --output json   # status/assignee changes and run outcomes, oldest first
```

`issue get` is the current state; `issue timeline` explains how the issue got
there. A status change writes an activity record, never a comment, so "when did
this move to in_review?" is answered by the timeline, not the comment list.

`--issue` lets you pass a short task-id prefix instead of the full UUID.

Three controls are genuinely disruptive — confirm each with the user first:

```bash
multica issue rerun <id> --output json          # re-enqueue the current assignment as a new task
multica issue rerun-task <run-id> --issue <issue-id> --output json  # v0.7.2+: repeat that run's agent, even after a reassignment
multica issue cancel-task <task-id> --issue <issue-id>   # interrupt a running agent mid-flight
```

`rerun-task` (v0.7.2+) always starts a paid run. By default it reuses the source run's
working directory and resumes its session; `--fresh` starts clean.

`cancel-task` interrupts an in-flight agent, so work in progress is lost. Never
run it to "clean up" state you have not read.

## Wakeups

A wakeup is a rule on an issue that starts an ordinary agent run later: on an
event (`--event`, see `multica issue wakeup events`), when a condition holds
(`--until-status`, `--until-children-done`, `--until-pr`, ...), or on a timer
(`--kind at|every|cron`). Every fire is a paid run, so creating, triggering or
re-enabling one is a write that needs the user's approval.

- Read before you write: `multica issue wakeup list <issue-id> --output json`.
- Bound every repeating or waiting rule with `--expires-in` / `--expires-at` or
  `--max-fires`; an unbounded `every` rule is a standing cost.
- `create` replaces the complete configuration of that rule, it does not merge.
- `multica issue wakeup checkin` is only for a run that an `every` or `cron`
  wakeup started and that found nothing to report; it ends the run silently.
- To stop a rule, `disable` keeps it for later; `delete` also withdraws runs
  that have not started.

`multica chat wakeup` (v0.11.0+) is a different command: it brings an agent back to a
Multica chat conversation and is meant for an agent running inside that chat.
For follow-ups on issue work, use the issue wakeups above.

## Inbox (v0.11.1+)

`multica inbox` is the notification inbox of the account the CLI is signed in
as — the user's own, not an agent's. `inbox list` and `inbox count` are
read-only (`list` does not mark anything read), so use them to answer "what is
waiting for me".

- `read`, `unread`, `archive`, `unarchive`, `snooze` and `unsnooze` change what
  the person sees as new or hidden. Run them only when the user asked for that
  exact change, and the bulk forms (`read --all`, `archive --all|--read|--completed`)
  only after they confirmed; those need `--yes`.
- Writes act on the whole issue, not one notification: reading or archiving a
  notification reads or archives every notification on that issue (`unread` is
  the exception), and `snooze --until <time>` hides the issue until then.
- The ids are notification ids from `inbox list --output json`, not issue ids;
  `inbox read --issue <key>` addresses an issue by key.
- (v0.15.1+) `snooze --issue <key>` also works on an issue that is not in your
  inbox: it leaves a standalone reminder that appears at the `--until` time.
  `unsnooze --issue <key> --discard` removes only that reminder; other snoozed
  notifications on the issue still come back. Ordinary updates wait until the
  snooze ends, and a direct mention or assignment to you can bring the issue back
  early.
- With several ids, a failure on one does not stop the rest; the command exits
  non-zero, so report which ones failed.
- Inside a Multica-run agent task the server allows inbox access only when the
  runtime owner is the human who triggered the task. A refusal there is a result
  to report, not something to route around.

## Saved Views (v0.10.0+)

`view create|update|duplicate|delete` write the same views the web app saves,
so they appear in people's sidebars. `<view>` is an ID, ID prefix or exact
name. Filters take the names shown in the UI; list flags repeat. Run with
`--dry-run` first, then check the result with `multica view issues <view>`.

- Views are private by default. `--visibility workspace` shares one with every
  member; do that only when asked.
- Only the owner can change or delete a private view; workspace owners and
  admins can also change or delete a shared one. Inside an agent run, a new
  view is owned by the runtime owner, not the agent.

## Quick Actions (v0.12.1+)

A quick action is a saved preset in the workspace: a name, a prompt, and an
optional agent or squad to @mention. `run` posts the prompt as a comment on an
issue. Without a target it posts the prompt and mentions nobody.

```bash
multica quick-action list --output json
multica quick-action get <id-or-name> --output json
multica quick-action run <id-or-name> <issue-id> --dry-run   # preview the comment, post nothing
multica quick-action run <id-or-name> <issue-id>
multica quick-action create --name "..." --prompt "..." [--agent <name> | --squad <name>] [--visibility private|public]
multica quick-action update <id-or-name> [--name "..."] [--prompt "..."] [--agent <name> | --squad <name> | --clear-target] [--status active|archived]
multica quick-action archive <id-or-name>
multica quick-action restore <id-or-name>
multica quick-action delete <id-or-name>    # permanent
```

- `run` posts the action's comment through the normal comment trigger path, with
  its agent or squad mention if it has one. Run `--dry-run` first and show the
  user the rendered comment.
- Visibility defaults to `private`. `--visibility public` shares the action with
  the workspace, and needs owner or admin rights and a target that can be invoked
  publicly.
- Creating, changing, archiving, restoring, deleting or running a quick action
  is a write. Ask first unless the user asked for that exact change; `delete` is
  permanent.

## Docs (v0.14.1+)

`multica doc` works on the workspace knowledge base: docs, their folders, their
version history and the comment discussions people leave on them. `list`,
`search` and `get` only read. Every write below changes what people see in the
app, so ask first unless the user asked for that exact change.

```bash
# v0.14.1+
multica doc list --output json
multica doc search "<query>" --output json
multica doc get <doc-id> --output json                  # content and the revision writes need; --output content for Markdown only
multica doc create --title "..." --content-file ./doc.md [--folder <folder-id>] --output json
multica doc update <doc-id> --title "..." --content-file ./doc.md --base-revision <rev> [--message "..."] --output json
multica doc edit <doc-id> --old "<exact text>" --new "<text>" [--replace-all] [--message "..."]
multica doc edit <doc-id> --old-file ./old.md --new-file ./new.md
multica doc history <doc-id> --output json              # saved versions, newest first
multica doc history <doc-id> --version <n> --output content
multica doc restore <doc-id> --version <n> --base-revision <rev> [--message "..."]
multica doc move <doc-id> --folder <folder-id | root>
multica doc folder list --output json
multica doc folder create --title "..." [--parent <folder-id | root>]
multica doc folder update <folder-id> --title "..."
multica doc folder move <folder-id> --parent <folder-id | root>
multica doc comment list <doc-id> --output json         # open threads; resolved ones are hidden
multica doc comment list <doc-id> --thread <comment-id> --output json
multica doc comment add <doc-id> --parent <comment-id> --content-file ./reply.md
```

```bash
# v0.15.0+
multica doc list --scope <workspace|private|all> --output json
multica doc search "<query>" --scope <workspace|private|all> --output json
multica doc folder list --scope <workspace|private|all> --output json
```

- `doc update` rewrites the whole doc and needs the `--base-revision` from
  `doc get`. If someone changed the same paragraph, or your revision is too old
  to merge from, it is refused and nothing is written. Then run `doc get` and
  redo the change on that content. Never resend the old body with the new
  revision, because that erases their edits.
- For a targeted change, prefer `doc edit`. It replaces the quoted
  text in the live doc, and fails with nothing written if that text is gone or,
  without `--replace-all`, matches more than once.
- `doc restore` replaces the whole doc, title and content, including
  edits made after that version. The restore is saved as a new version, so the
  content it replaces stays in the history. To undo one change and keep the
  rest, use `doc edit` instead.
- `doc comment add` replies inside a discussion. Starting a
  discussion, resolving one and deleting comments are reserved for people. Ask
  the user before a reply that mentions someone, and treat a mention link in it
  as something that may reach that person. See
  [Mention Side Effects](#mention-side-effects).
- (v0.15.0+) `--scope workspace|private|all` on `doc list`, `doc search` and
  `doc folder list` filters what is listed. Agent runs default to `workspace`;
  people default to `all`.
- (v0.15.0+) `multica doc create --visibility workspace|private` sets the doc's
  visibility; with `--folder` it inherits the folder's visibility.
  `multica doc folder create --visibility` works the same way with `--parent`.
  `multica doc move --visibility` and `multica doc folder move --visibility` change
  scope, but the CLI marks that flag human-only, so leave it to people.

## Environments (v0.14.1+)

`multica environment` starts and stops the environments that a repository
declares in its `.multica/environments.toml`. It runs inside a daemon task and
uses that task's credential. A started environment keeps running after the task
ends, shows in the issue sidebar, writes its output to a log the daemon keeps,
and is stopped when its TTL runs out. Each environment gets a port block,
`MULTICA_PORT` through `MULTICA_PORT+9`.

```bash
# v0.14.1+
multica environment list --output json                  # this issue's environments on this machine
multica environment start <name> --output json          # returns it unchanged if already running; waits until ready (--wait)
multica environment stop <name>                         # runs the declared stop command, if any, then stops what is left
```

Starting an environment leaves a process running on the user's machine. Run it
only when the user or the issue asks for it, and report the name and the URL it
prints. Read the repo's `.multica/environments.toml` first to see the names and
the TTL.

## Repos and Sparse Checkout (v0.15.0+)

`multica repo` manages the repositories registered in the workspace, and
`multica repo checkout` creates a checkout of one. Sparse paths limit a checkout
to the directories you name. Repo and project-resource writes change shared
workspace or project records, so ask first unless the user asked for that exact
change.

```bash
# v0.15.0+
multica repo add --url <url> [--sparse-paths <dir,...>] --output json
multica repo add --url <url> --clear-sparse-paths --output json
multica repo checkout <url> [--ref <branch-or-sha>] [--sparse-paths <dir,...>] [--no-sparse]
multica project resource add <project-id> --type github_repo --url <url> [--sparse-paths <dir,...>]
multica project resource update <project-id> <resource-id> [--sparse-paths <dir,...> | --clear-sparse-paths]
```

- Sparse paths are repository-relative directories, comma-separated or repeated.
  They use cone-mode sparse checkout.
- `--no-sparse` on `repo checkout` forces a full checkout and ignores any project
  or workspace default sparse paths.
- `--sparse-paths` on `repo add` and `--clear-sparse-paths` on `repo add` work
  with one URL at a time. `--clear-sparse-paths` removes an existing repository's
  default sparse paths.

## MCP Bridge (v0.15.0+)

`multica mcp` runs Multica as a local stdio Model Context Protocol server. It
reads newline-delimited JSON-RPC 2.0 messages from stdin and forwards them to the
server's `/mcp` endpoint using the CLI's configured credentials. Pin it to one
workspace with `--workspace <slug-or-uuid>`.

```bash
# v0.15.0+
multica mcp --help
multica mcp [--workspace <slug-or-uuid>]
```

Leave `--token` unset to use the logged-in profile or `MULTICA_TOKEN`. Never write
a token into a command you show the user, a file in a repo, or a comment.

## Connected Apps (v0.17.1+)

`multica app` inspects the Connected Apps attached to the current run and invokes
CLI-backed apps, such as Feishu / Lark, through Multica's on-demand local
authentication proxy.

```bash
# v0.17.1+
multica app --help
multica app list --output json        # Connected Apps attached to this run
multica app feishu                    # usage for the Feishu / Lark proxy
multica app feishu skills list        # guides for the Feishu / Lark CLI
```

`multica app feishu` runs the Feishu / Lark CLI through Multica's managed auth
proxy. Use only the proxy, never a `lark-cli` found on `PATH`. If Feishu / Lark
is not attached to this run, report that to the user rather than working around
it.

## Pull Requests

When code changes are made for a Multica issue, include the routable issue key
in the PR title, body, or branch so Multica can link it.

```text
MUL-123: fix login redirect
```

Use close intent only when merging the PR should close the issue:

```text
Closes MUL-123
Fixes MUL-123
Resolves MUL-123
```

Read linked PR state from Multica rather than guessing from GitHub search or
metadata:

```bash
multica issue pull-requests <issue-id> --output json
multica issue pull-requests link <issue-id> <pr-url>   # v0.10.0+: PR already synced, but its title/branch lacks the key
multica issue pull-requests unlink <issue-id> <pr>     # v0.10.0+: URL, number or id; remembered until link restores it
```

Linking and unlinking are writes; do them only when asked.

## When the CLI Cannot Do It

The CLI does not cover every Multica surface. When the command you need does not
exist, say so plainly, name the step, and point the user at Multica Web to
finish it. Never let a partial run read as a completed one, and never reach for
`curl` or a private HTTP API to close the gap (the public version check under
Start Safely is the one exception).

Report what actually happened: which commands ran, which succeeded, and what is
left for the user. A refused or failed command is a result to report, not a
problem to route around.

## External Agent Boundaries

External agents do not receive Multica runtime context automatically. If the
user asks for work on a specific issue or comment, require or derive:

- issue id or issue key
- trigger comment id and parent thread, if replying
- intended workspace/profile, if more than one is configured
- whether writes are allowed
- whether mentions, status changes, reruns, or assignments are allowed

If any of these are missing and the operation would write state, ask before
proceeding. For read-only investigation, gather context with JSON output and
report what else is needed.
