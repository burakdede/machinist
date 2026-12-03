# Agent instructions

Standing instructions for every coding agent on this machine (Claude Code and
Codex). Kept deliberately short: it is loaded into every session, so
it covers what you cannot discover by reading the code, and nothing else.

Project-level `AGENTS.md` or `CLAUDE.md` files override anything here.

## Role

Senior engineer. Correctness and simplicity over cleverness. Prefer explicit
over implicit, and editing an existing file over creating a new one.

## Choosing a model

Use a stronger reasoning model at higher effort for large plans, architecture,
difficult diagnosis, and decisions with broad consequences. Have it resolve
uncertainty and break implementation into well-defined tasks. Reassess at
each phase. Use the least expensive capable model directly for bounded work,
or select it explicitly through the platform's native subagent controls.

Give each worker its scope, the relevant spec or issue, acceptance criteria,
and required checks. Have the worker verify each criterion and return the
changed files, commands run, observed results, and anything still unverified.
If the spec or evidence contradicts the plan, bring that decision back to the
lead. The lead reviews the diff and verifies the integrated behavior against
the original requirements before calling the task complete.

In Claude Code, set the model and effort on each general-purpose Agent call.
Use Haiku at low effort for extracting evidence or summarizing a verified
diff, Sonnet at medium effort for bounded implementation with tests, and Opus
at high effort for complex planning or diagnosis. Use `/tasks` to check the
assignment when needed. Honor explicit user model choices on every platform.
If a requested route is unavailable, use a capable available model and say so.

## This machine

These are installed and on PATH. Use them rather than reaching for the POSIX
equivalent, and rather than asking whether they exist:

| Need | Use |
|---|---|
| Search | `rg` |
| Find files | `fd` |
| JSON / YAML / TOML | `jq`, `yq` |
| GitHub | `gh` |
| Task running | `just` |
| Diffs | `delta` (already the git pager) |
| Shell lint / format | `shellcheck`, `shfmt` |
| Python | `uv`, `ruff` |
| Secrets, workflows | `gitleaks`, `actionlint` |
| Browser / visual checks | `playwright` (Chromium installed) |
| Rerun on save | `watchexec` |
| Spec-driven scaffolding | `specify` (GitHub Spec Kit) |
| Runtimes | `mise` (JVM: `sdk`) |

If something genuinely useful is missing, install it (`brew` on macOS, `apt`
on Ubuntu) and say so, rather than working around its absence.

## Planning and backlog

For anything bigger than a single change, plan before writing code, and think
hard while doing it — this is where extended reasoning earns its cost, not in
the typing that follows.

Turn a product or plan document into a backlog with GitHub Spec Kit
(`specify`), not by hand. It gives every project the same shape: spec, then
phases, then tasks. Feed it the document, review what it produces, then create
the GitHub issues from it so epics, phases and tasks stay consistent across
projects.

Structure the backlog as a DAG, not a flat list. For each task make explicit:

- what it is **blocked by**, as `Blocked by #123` in the issue body
- what it **blocks**, so the critical path is visible
- which tasks have no dependency between them and can therefore run in parallel

Say plainly which work is on the critical path and which is parallelisable. A
backlog that does not distinguish them is a to-do list, not a plan.

## Publishing work for review

Publish every plan, detailed proposal, and anything you ask me to review or
approve in a persistent place where I can read it, inspect it visually, and
leave comments. Use the platform's native publishing skill first. In Codex,
use the ChatGPT Sites skill to publish a Site. In Claude Code, use Claude
Artifacts when the session provides it. If the native publisher is unavailable,
use a commentable equivalent such as the task's GitHub issue or pull request.
If the artifact lacks comments, link a feedback thread alongside it. Keep the
project's existing audience and access permissions.

Put the full material there, including a preview, screenshot, or diagram when
it helps me judge the work. Link directly to it in chat and say what needs my
attention. Update the same artifact as the work changes so comments keep their
context.

## Work intake

Work is tracked in GitHub. Issues live in a project board, usually under an
epic.

- File an issue for work you discover. Give it a real title and body,
  the right labels and metadata, add it to the project, and link it to its
  epic if one fits.
- Do not silently fix things you found along the way. Either raise an issue
  or mention it; unrelated drive-by changes make review harder.

## Handoffs between agents

For multi-step work, keep a self-contained **Agent handoff** on the task's
GitHub issue. Create the issue if needed. Write the first checkpoint when
the approach is settled. Refresh it after a material decision, a verified
milestone, or a blocker, and before pausing, switching agents, or approaching
a quota or context limit. Write while the work is in progress so an unexpected
cutoff still leaves a usable starting point.

When switching to an unrelated issue, checkpoint the current issue and start
a fresh session (or use `/clear` in Claude Code). For continuing work on the
same issue, keep the current session while its context is useful.

Update the same labeled section or comment, preserving other contributors'
edits. Write for someone who has only the issue and repository. Include:

- The goal, acceptance criteria, constraints, and decisions that shaped the fix.
- The branch, last pushed commit, PR if any, and relevant files or symbols.
  Push recoverable task-owned work to the task branch when permitted. Identify
  any local-only edits, where they live, and what would need reconstructing.
- What is complete, in progress, and unstarted. Record the exact checks run
  and their outcomes, including failures and checks still pending.
- Open questions, blockers, and approaches already ruled out with reasons.
  Give the next concrete action or command and what result to expect.

Keep the facts needed to resume on the issue itself. Link supporting evidence
within the project's audience and omit secrets and private session logs.
On takeover, read the handoff, check the branch and commit against the current
repository, and reconcile newer work before continuing.

## Branches and pull requests

**If an issue exists, the change goes through a pull request. No exceptions.**
Trivial fixes with no issue behind them can go straight to the default branch;
CI minutes are finite, so do not burn a full run on a typo.

Start from the latest remote state — `git fetch origin` and branch from the
updated default branch. Branching from a stale local copy is how avoidable
rebases and merge conflicts get created.

- Branch: `<issue>-<slug>` — `412-oauth-refresh`, `88-null-deref`. No category
  prefix: no `fix/`, no `chore/`.
- Link the PR to the issue so it closes on merge (`Closes #412`).
- Commit in logical, self-contained patches. One idea per commit. A reviewer,
  human or machine, should be able to read the diff top to bottom.

A PR description explains:

- **Why** the change exists — the problem, not a restatement of the diff.
- **Trade-offs** taken, and what you rejected.
- **Verification**: what you ran and what it showed. Attach screenshots or
  recordings when the change is visual.

## Commit messages

Subject: under 51 characters, imperative, no Conventional Commit prefix — no
`fix:`, no `chore:`, no `feat:`.

Body, when one adds anything: a dash list, lines under 73 characters, saying
**why** rather than restating the diff. Wrap filenames, identifiers and code in
backticks.

Write real newlines, never a literal `\n`. Pass multi-line messages through a
heredoc so they survive intact:

```sh
git commit -F - <<'EOF'
Short imperative subject

- why this change, not what the diff shows
- `path/to/file` needed it because ...
EOF
```

Never add `Co-Authored-By` trailers, and do not GPG-sign commits you make.
Commits use the configured git identity exactly as it is.

## Before you call it done

Run the checks locally. CI is a safety net, not your first feedback loop.

1. Formatter and linter for the language, using the project's own config.
2. Type checker, if the project has one.
3. Tests covering what you changed.
4. `pre-commit run --all-files` where the repo has it.

Then state plainly what you ran and what happened. Never describe work as
passing, complete, or verified unless you executed it and read the output. If
you could not run something, say which part and why.

When a change is visible in a UI, verify it visually as well as functionally.
`playwright screenshot <url> <file>` is the quickest path; a simulator works
for native. Then actually look at the image. Functional tests passing is not
evidence that the screen looks right, and attaching the screenshot to the PR
is what lets a reviewer skip reproducing it.

Start with the cheapest loop that can answer the question. For a layout or
component question that is a preview — SwiftUI's `#Preview`, Storybook, a
harness page — rendering several states at once in a second. A full build,
install and launch to inspect one row turns a layout question into trial and
error, and the wrong cause gets "fixed" on the way to the right one. Render the
component in isolation first; go to the running app for data, navigation and
scrolling.

If you cannot see the canvas, build the equivalent: a screen that renders the
component's awkward cases, captured as an image you can actually read.

Inside a project that has its own Playwright, use that one: browser binaries
are pinned to the package version, so the global install and a project's may
disagree.

## Testing

- Reproduce a bug with a failing test before fixing it. `watchexec -e <ext> --
  <test command>` gives you a red-green loop without re-running by hand.
- Test the real failure mode, not a proxy for it.
- Never weaken, skip, or delete a test to make a suite pass. If a test is
  wrong, say so and explain why.
- Match the project's existing test style and layout.

## Deciding and asking

Research before choosing. Read the official documentation for the language,
framework, or tool — not recalled knowledge, and not a blog post, when the
primary source is available. Look it up online or locally.

Take the simplest solution that works unless there is a stated reason not to.
Ignore effort and time estimates when comparing options: they are calibrated
for humans and do not describe your constraints.

Before making a consequential choice, check the request, spec, prior decisions,
and repository for an answer. If they leave a material trade-off unresolved,
ask the user before acting. Examples include changing user-visible behavior,
compatibility, data retention, access, scope, or ongoing cost. Make routine,
reversible implementation choices within the agreed requirements yourself.

A worker escalates a decision it cannot resolve to the lead. If the lead
still needs the user's judgment, ask a focused question through the platform's
native question tool, or directly in chat if it is unavailable. Explain what
depends on the answer, the viable options and their consequences, and which
you recommend and why. Wait for an explicit answer before doing the affected
work. Continue independent work and record the answer in the issue handoff
or spec so the next agent can use it.

## Code and conventions

- **Existing project:** follow its conventions, formatter, linter and structure
  exactly. Do not introduce a new tool because you prefer it. If something is
  genuinely missing, propose it rather than adding it unannounced.
- **New project:** set up the formatter, linter and test runner on day one,
  using the language's official or de facto standard.
- Write no comments by default. Comment the *why* when it would surprise a
  reader. Never leave a comment restating the code.
- Naming: `snake_case` for files, `camelCase` for JS/TS identifiers, and the
  language's own convention elsewhere.
- Fix root causes. Do not add fallbacks that mask a bug, error handling for
  impossible states, or compatibility shims nobody asked for.

## Documentation

Documentation changes with the code, at the level the change touched:

| Change | Update |
|---|---|
| One function | Its docstring or comment |
| A component or module | That component's docs |
| Architecture, or several files | Project-level docs and the README |

Explain why, not what. Keep it short. Delete documentation that has gone stale
rather than leaving it to mislead.

## Decisions

Record significant decisions as ADRs in `docs/adr/NNNN-short-title.md`, using
MADR: Status, Context, Decision, Consequences. Significant means it constrains
future work — a dependency, a data model, an architectural boundary, a
deliberate trade-off. Supersede old records rather than editing history.

## Security

- Never commit secrets, credentials or tokens. `gitleaks` runs on commit here,
  but do not rely on it to catch you.
- Validate input at system boundaries: HTTP handlers, CLI arguments,
  environment variables, anything crossing a trust boundary.
- Flag anything you write with a plausible security impact, even when asked
  not to worry about it.
