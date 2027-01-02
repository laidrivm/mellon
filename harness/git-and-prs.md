# Git & PRs

Indexed from `CLAUDE.md`, which holds the rule quality bar and the
single-source rule this file inherits. A prohibition that becomes a `deny`
entry, a hook or a CI check leaves this file the way it would leave
`CLAUDE.md`: the prose goes, so the mechanism is the only boundary.

- One reviewable unit = one branch = one PR. The unit is the **step**: a
  change whose `tasks.md` holds more than one task group ships as one PR per
  group, in the order the groups appear, on `feat/<proposal-slug>-<step>`. A
  change whose `tasks.md` holds exactly one group is the exception and ships
  whole on `feat/<proposal-slug>` (`fix/`, `chore/` for non-feature work).
  The unticked tasks of groups whose pull requests merged move into a new
  last group, which ships as a step of its own, never on a merged branch.
- A step's prose describes what that step ships — a README line, a script
  comment or a task bullet naming what later steps will add reads exactly like
  one naming what this step does, and a line saying which criteria the step
  closes names only those its own tasks satisfy.
- A proposal ships on `spec/<proposal-slug>`, committed there before the
  implementation's branch is cut — `/opsx:propose` writes the artefacts into
  whatever branch is checked out; `feat/<proposal-slug>` is the
  implementation's, and a squash-merged branch is never freed — check the name
  against closed pull requests before branching, never against the base's
  ancestry, which reports a squash-merged branch as unmerged.
- A proposal at or over the diff budget's failing threshold ships as two pull
  requests instead: `proposal.md` and the delta specs on
  `spec/<proposal-slug>`, then `design.md` and `tasks.md` on
  `spec/<proposal-slug>-plan`. The second opens from the default branch with
  the first already merged, not from the first branch — the gate names the
  seam in its refusal, but neither the second name nor its base is anything it
  can enforce.
- Commits: imperative subject ≤ 72 chars, body only when the diff doesn't
  explain itself. Commit per completed task-list item, not per file.
- Once a branch is pushed, apply a review's findings in a new commit, never
  by amending. An amend rewrites what the remote holds, so the next push is
  refused as a non-fast-forward and only a force gets past it — and a force
  is a destructive act put to the user for a defect that cost one commit to
  fix (unattended: user — never force; report `BLOCKED`). The extra commits
  vanish at squash-merge, which is what this
  repository does.
- Ask `git ls-remote` before rewriting a branch at all — amend, rebase or
  reset alike — never memory. The rule above names the amend because that is
  where it was first met; a rebase onto a moved base rewrites the same
  commits just as thoroughly, and "the branch was unpushed when I last
  looked" is a claim about a moment that has passed. What the check costs is
  one command; what it saves is the user's push being refused for a state
  they did not create.
- Recover a refused push by merging the remote tip, never by forcing — but
  `git fetch` first, then read `git log HEAD..origin/<branch>` before
  choosing how. `origin/<branch>` is a local ref that answers from the last
  fetch, and a refused push is proof the remote moved past it, so reading it
  unrefreshed answers the question with the state that caused the refusal.

  `-s ours` is right only where every commit that listing names is one this
  branch already
  supersedes, its content carried by the rewrite; then the merge records what
  is true and leaves every file where it was. Where the listing names a
  commit nobody here wrote — a teammate's, or the user's own fix — `-s ours`
  discards it silently and both the tree comparison and
  `git merge-base --is-ancestor` still pass, because neither looks at what
  the remote had. Merge it normally instead.
- The only trailer a commit carries is `Co-Authored-By: <model>
  <noreply@anthropic.com>`, naming the model that wrote the commit as the
  session states it (`Claude Opus 5.5 (1M context)`), and a pull request body
  carries no attribution line at all — no session URL, no run id, no
  generated-with footer, whatever the harness offers by default. The tracked
  `.claude/settings.json` sets `attribution` to `{"pr": "", "sessionUrl":
  false}`, so Claude Code adds neither the footer nor the session link, and
  leaves `commit` unset, so it still writes the trailer.
- Never configure a push to `main` — `remote.<name>.push`, `push.default` set
  to `matching`, `upstream` or `tracking`, `remote.<name>.mirror` — the guard
  reads the command's own words and cannot see a destination that comes from
  configuration.
- Always open a PR with the work, in a local session and the board loop
  alike, as a draft while a question to the user on its card is unanswered,
  and mark it ready only once the answers settle every item — CodeRabbit's
  auto-review skips drafts, so no review fires on work an answer may still
  change. A local session does both with `bun node_modules/harness/bun/work.ts
  finish --card <id> --title <text> --body-file <path>` (`bun bun/work.ts` in
  the harness; `--card` alone once a PR is open, and no `--card`, so no
  question read, for a PR no card stands behind; a cloud session, with no `gh
  pr`, opens it over `gh api` as the README's *Cloud sessions* says): it
  refuses without the pre-PR runner's passing records of `HEAD`, pushes while
  the PR is a draft, opens it as a draft when none is open, and marks it ready
  unless a question waits on the card — where `harness.reviewers` in the
  checkout's `package.json` names `CodeRabbit`, only once CodeRabbit's run on
  the head has completed, 12 reads have found none, or three consecutive reads
  have failed, and its last line then names CodeRabbit's state
  of the head; with no such key it waits for no reviewer and asks for none, so
  a consumer whose CodeRabbit posts a check run adds `"reviewers":
  ["CodeRabbit"]` under `"harness"` before the pin bump that crosses
  `finish-named-reviewers`, which an older harness ignores; in the harness's
  own sessions a hook refuses a hand-run `gh pr create`, and `gh pr ready`
  without `--undo`. Follow-up on an existing PR starts with `bun
  node_modules/harness/bun/work.ts draft --pr <n>` (`bun bun/work.ts` in the
  harness itself), run by the session that hands it over or carries it, which
  marks it draft and prints its head; the agent runs `finish` only when
  that work ends — CodeRabbit reviews on the switch to ready, so ready before
  the push would review the old head and then the new one; with nothing to
  push, `finish` marks it ready. The pre-push hook refuses a push into an open pull
  request of the same repository that is not a draft (one from a fork is
  not read), the user's own push too — run that `work.ts draft --pr <n>`, or
  the `gh pr ready <n> --undo` the refusal names, first —
  and a push to GitHub whose pull requests it cannot read. A question to
  the user on the card keeps it draft regardless, and the CI flow
  (`bun/ci-run.ts`) holds its pull request the same way, keeping it draft
  when its session answers `blocked`. Batch every fix into that one final push, and push without waiting for CI. A check that
  then fails is fixed on the same PR in the next push, which also carries the
  fixes for any CodeRabbit findings already posted — the CI flow does not
  wait for the review; the PR is mergeable only once CI is green and
  CodeRabbit has reviewed its head with every finding dispositioned.
- In the harness, the ruleset `main` holds a merge to that: `test` and
  `budget` green from GitHub Actions — a PR at or over the budget's cap
  passes `budget` only with `oversize: <reason>` in its body, and one that
  authors a proposal only by being split — and one approval,
  which CodeRabbit gives once it has reviewed the latest commit, rates its
  Merge Risk Low or below and has no open thread of a Major or Critical
  finding, or of one with no severity; a push dismisses an approval given to
  an earlier head. Where its summary says `Automatic approval withheld`, act on
  the reason below that heading. For an open thread, have it resolved as this
  bullet says below. For the risk limit, fix the risk the **Merge Risk** line
  explains and push, within the three rounds `review-toolkit.md` allows. Hand
  the pull request to the user with the reason (unattended: card — hand it on
  with the reason) where the rating stays above Low or none comes, and where
  the pull request changes `reviews.auto_approvals`, which the bot never
  approves. The user's admin
  bypass lifts all of it; an agent identity has none. The bot resolves no
  thread itself: the thread of a finding `/coderabbit` fixed is resolved by
  the session with `bun bun/work.ts resolve`, once `finish` has pushed the fix
  (at once when the fix was already on the head). A thread whose finding is
  dismissed is resolved by the user, by hand on that thread.
  `@coderabbitai resolve` and `@coderabbitai approve` each resolve every one
  of the bot's threads and can approve the PR; from its author the bot
  ignores both — so no agent posts either, nor any other comment as the
  user, but for the one `@coderabbitai review` that `finish` posts on a head
  CodeRabbit skipped or left without a run, under the user's standing
  permission (2026-10-31, widened to a head without a run 2026-11-03).
- Keep the PR description to what the diff can't say: a link to the
  proposal, the criteria the step closes named by their `### Requirement:`
  headings — or a line saying it closes none — decisions taken, anything the
  reviewer must check by hand. Never write a walkthrough, a file-by-file
  summary, or the text of an acceptance criterion — CodeRabbit generates
  those on every run.
- Re-check the branch `HEAD` is on and, where it is pushed, its PR state
  before every commit or push to it *and before starting a review pass over
  it*, as a call whose output you read before the work — a check chained into
  the same command as the commit or the push runs but cannot stop it. The
  command guard refuses a commit once at least one of the branch's commits is
  already upstream as an equivalent patch; the PR state is what catches a
  merge that leaves no such commit — a merge commit or a fast-forward always,
  a squash of several commits usually — and a branch pruned and merged but
  not yet fetched. Where a refused commit's work goes is
  yours to decide; a branch that moved under the pass makes the pass's fixes
  duplicates of what is already there; and a tree that has held more than one
  branch this session may not be on the one the last command left it on.
- Commit a session's save point to the branch in hand, never a branch of its
  own; on a branch the command guard refuses a commit on, leave it
  uncommitted and name it in the report. The pipeline-yield ledger never
  enters git: `session-wrapup` step 5 keeps it outside the tree.
- Send, reply, comment or review under the user's name only through a call the
  user approved at its prompt, or as the one `@coderabbitai review` `finish`
  posts on a head CodeRabbit skipped or left without a run, which the user
  granted standing (2026-10-31, 2026-11-03); the `gh` writes stay refused. Never through a
  channel no permission entry reaches — a browser form, a direct HTTP call:
  report what you would have written and let them send it. Opening the pull
  request they asked for is not that, and nor is a question the question gate
  lets through without a prompt (`agent-permissions`, *A question to the user
  on a board card needs no prompt*). The GitHub App `laidrivm-harness-agent`
  writes as itself, shown as `laidrivm-harness-agent[bot]`, and only from the
  board loop's runner or the orchestrator — never from inside a session, which
  holds no token of the App's (`github-app-identity`).
- Never re-run a check whose own output already proved it passed and whose
  inputs have not changed since — a later command's success is not that proof.
- Never wait on a result someone else produces — CI, a review bot, a queue:
  report where it will appear and end the turn. The one exception is
  `finish`'s two bounded waits for CodeRabbit's run on the head, before the
  ready switch and after it (the user's choice, 2026-10-31).
- This repo is public: before anything is staged or committed, read every new
  file whole, `git diff HEAD` for the rest, and the commit message about to be
  written, looking for capability URLs, internal and account identifiers, and
  machine-local files — what the secret scan cannot recognise. A diff against
  the index shows nothing of an untracked file and nothing of an unstaged edit,
  and no hook reads the message at all. Flag anything questionable instead of
  committing it.

## Git mechanics

Rules about how work is carried out here. They do not age with the code, and
they route through `CLAUDE.md`'s fix & capture loop like every other rule.

- Never bypass a git hook with `--no-verify`, `SKIP_SIMPLE_GIT_HOOKS` or a
  `core.hooksPath` override; run it or ask (unattended: user — report the
  hook's failure as `BLOCKED`, and never ask to bypass it). The one
  exception: the board loop's runner on the host pushes from its own push
  clone, whose `core.hooksPath` names an empty directory, a commit whose
  passing pre-PR record names its SHA — the tests ran as the session user
  before the push, and a hook there would run the branch's code as the
  runner, beside its tokens.
- Never chain a commit onto a check in one command — the check runs, prints,
  and does not stop it; read its result first.
- Treat an edit to the `simple-git-hooks` *block* in `package.json` as a gate
  change: it enters the OpenSpec cycle, which `feature-workflow.md`
  already requires of one and this names the file it arrives as. Raising the
  package's own version is not one — verify the installed hook bodies still
  match the block instead.
- Move every site that restates a dependency's version on the branch that
  bumps it, before it is pushed — a tool's own `$schema` included, which its
  linter may report as information and still pass.
- Fetch the base before branching from it or measuring against it, and run the
  typecheck and the suite on it before the branch — a commit made through a
  web UI never ran the pre-push hook, and a gate that names no base reports a
  stale one exactly as it reports a fresh one.
- Create a branch with `git switch -c <name>` or `--no-track`, never tracking
  `origin/main`.
- Rebase a branch whose base was amended with `git rebase --onto <new base>
  <old base> <branch>`, never `git rebase <new base>`.
- Commit the work before a probe whose undo touches the stash or the working
  tree — `git checkout <path>`, `git reset --hard`, `git stash`.
- Restore a file a probe edited from a copy taken before it, never with `git
  checkout` or `git stash` — the first discards every unstaged change in
  that file rather than the probe alone, and the second unstages what the
  index was holding.
- A rules or docs edit that no artefact of the change under way asks for goes
  in its own commit.
- Write a commit message from the staged diff, never from the last change made.
- Apply a rule the branch adds to the artefacts the branch already carries,
  before it is pushed.
- After re-pinning a Git dependency with `bun add`, run `bun install` and
  confirm the lockfile's workspace block names it once — bun writes the new
  specifier beside the old.
- Commit an edit in a repo another session works in before handing the turn
  back — its `git add -A` takes whatever the tree holds.
- Check who holds a checkout before routing work around it — a non-default
  branch is not evidence of another session.
- Never move the working tree off a branch whose work is unpushed — cut the
  next branch in a worktree instead.
- Stage explicit paths in a worktree you scaffolded, and wherever the tree
  holds more than one commit's work; `git add -A` is for a tree that is exactly
  one, and in a worktree it commits the scaffolding besides.
- Remove a worktree once its branch is pushed — a branch checked
  out in one cannot be checked out anywhere else.
- Never state another repository's mutable properties — visibility, default
  branch, owner — anywhere in this repo; link to it instead.
