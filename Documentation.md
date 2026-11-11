# Overview
* 5G KPIs and fault types
* Architecture
* API contract (the .proto file)
* Development workflow
* Running the stack
* CI/CD and GitHub automation
* ML models and evaluation

## Contributing & Git workflow

### 1. The Workflow at a glance

```
 Issue ──► Branch ──► Commits ──► Pull request ──► CI checks ──► Squash-merge ──► Sync
 (why)     (where)    (what)      (proposal)       (automatic)   (into main)      (git pull)
```

Every change, however small, follows the same path. This is called **trunk-based development**: `main` (the "trunk") is always working, and all work happens on **short-lived branches** that are merged back. 


### 2. Step by step to Contribute

### Step 1: Start with an issue

Each change starts with an issue on that explains **why** it's needed and what "done" means (acceptance criteria). Put it in the current **Sprint** on the Project board and move it to **In progress**. 

```bash
gh issue create --title "..." --body "..." --assignee @me
```

Note the issue number: you need it for the branch name and the PR.

### Step 2: Create a branch from an up-to-date `main`

```bash
git switch main
git pull                              # main must be current, or you'll get conflicts later
git switch -c fix/34-rescope-cleanup  # create the branch and move onto it
```

**Branch name format:** `<type>/<issue-number>-<short-name>`. The type uses the same list as commits, example: `feat/40-simulator-daily-pattern`, `docs/41-kpi-spike`.

### Step 3: Make changes and commit

```bash
git status           # what's changed? which branch am I on?
git diff             # read every change before committing
git add -A           # stage everything (or: git add <file> for specific files)
git commit -m "fix(main): restore ci labeler rule"
```

Commit messages follow **Conventional Commits**

**At every commit, the pre-commit hooks run automatically** (installed by `make dev`): they remove trailing spaces, fix line endings, check YAML/JSON, block large files and private keys, and run the ruff linter and formatter. If a hook **changes** a file, the commit stops. Run `git add -A` and commit again. The hook fixed things for you.

### Step 4: Push and open a pull request

```bash
git push -u origin fix/34-rescope-cleanup     # -u links the local branch to GitHub's
gh pr create --base main --title "fix(main): ..." --body "...

Closes #34"
```

A **pull request (PR)** is a proposal: "please merge my branch into `main`". It's where automated checks run, review happens, and the reason for the change is recorded. The PR template fills in the structure. `Closes #34` closes the issue automatically when the PR merges.

### Step 5: Wait for the checks

```bash
gh pr checks --watch
```

### Step 6: Squash-merge

```bash
gh pr merge --squash --delete-branch
```

(or the "Squash and merge" button on GitHub). 

### Step 7: Sync and clean up

```bash
git switch main
git pull                               # bring in the squash commit
git branch -d fix/34-rescope-cleanup   # delete the local branch (refuses if unmerged, so it's safe)
```

The issue closes and moves to **Done** on the board automatically.

### 3. Conventional Commits

PR titles (and therefore the commits on `main`) follow this format:

```
<type>(<scope>): <description>
```

Example: `feat(collector): stream KPI batches over gRPC`

**Types:** what *kind* of change it is.

| Type | Use for | Example |
|---|---|---|
| `feat` | a new feature | `feat(agent): add daily traffic pattern` |
| `fix` | a bug fix | `fix(detector): handle missing samples` |
| `docs` | documentation only | `docs: add KPI spike results` |
| `test` | adding or fixing tests | `test(agent): check KPI ranges` |
| `refactor` | restructuring code without changing behaviour | `refactor(collector): split ingest handler` |
| `perf` | a performance improvement | `perf(collector): batch metric updates` |
| `build` | dependencies, packaging, Docker | `build(deps): add numpy` |
| `ci` | GitHub Actions workflows | `ci: cache pip downloads` |
| `chore` | maintenance that fits nowhere else | `chore(main): rescope project for v1.0` |

**Scopes:** *which part* of the project. `agent`, `collector`, `detector`, `edge-agent`, `api` (the proto), `observability` (Prometheus/Grafana), `deps`, `docs`, `release`, `docker`, `main` (changes across the whole repo). The scope is optional.

**Description:** lowercase, imperative ("add", not "added" or "adds"), no full stop.

**Why it matters:**

1. **Readable history:** `git log --oneline` reads like a list of changes.
2. **Automatic versioning:** release-please reads the types to decide the next version number (semantic versioning, MAJOR.MINOR.PATCH): `fix` → patch (0.1.0 → 0.1.1), `feat` → minor (0.1.0 → 0.2.0), and a breaking change, marked with `!` like `feat(api)!: …`, → major. Before 1.0, the project's config makes breaking changes bump only the minor version.
3. **Automatic changelog:** the release notes are generated from these titles.

Because of squash-merging, **the PR title is what lands on `main`**, so the title is what gets checked. The commits *on your branch* can be informal.

### 4. What happens automatically on a PR

| What | Where it's configured | What it does |
|---|---|---|
| **Branch protection** | GitHub ruleset "Protect main" | `main` only changes through PRs, and only after the required checks pass |
| **Required checks** | `.github/workflows/ci.yml`, `pr-hygiene.yml` | `Lint & type-check`, `Tests (py3.12)`, `Conventional Commit title` must be green |
| **Other CI checks** | `ci.yml`, `codeql.yml`, `edge-agent.yml` | tests on Python 3.13, Docker build, security scan; C++ build only if `edge-agent/` changed |
| **Title check** | `pr-hygiene.yml` | the PR title must use an allowed type and scope |
| **Linked-issue check** | `pr-hygiene.yml` | the description must contain `Closes #N`, `Fixes #N` or `Resolves #N` (bots are exempt) |
| **Auto-labels** | `pr-hygiene.yml` + `.github/labeler.yml` | adds `component:*` labels based on which folders changed (e.g. `.github/**` → `component:ci`) |
| **Review requests** | `.github/CODEOWNERS` | automatically asks the owners of the changed paths to review |

What happens **after** a merge to `main` (details on the CI/CD page): release-please updates its release PR, and a new Docker image is published to GitHub's container registry.

**Bots follow the same rules.** Dependabot opens weekly PRs (Saturdays) to update dependencies, with titles like `build(deps): …` and `ci(deps): …`. They go through the same checks and are squash-merged like any other PR.

### 5. Issues, labels and the board

**Issue forms** (`.github/ISSUE_TEMPLATE/`): every issue uses one of four forms, so they all contain the information needed.

| Form | Use for | Fields |
|---|---|---|
| 📖 User story | a feature from a user's point of view | "As a … I want … so that …", acceptance criteria, story points, component |
| 🔧 Task | technical work (infra, CI, docs, refactoring) | what needs doing, acceptance criteria, story points |
| 🔬 Spike | timeboxed research before building | question, timebox, expected output |
| 🐛 Bug report | something broken | what happened, what was expected, steps to reproduce, logs, version |

Blank issues are switched off (`config.yml`). Questions and ideas go to **Discussions** instead.

**Labels** added by the forms: `type:story`, `type:task`, `type:spike`, `type:bug`, plus `status:needs-refinement` (stories) and `status:needs-triage` (bugs). `component:*` labels are added to PRs automatically.

**Story points** (1, 2, 3, 5, 8) estimate *effort and uncertainty*, not hours. An 8 means "too big, split it".

**The Project board** ("CellPulse Roadmap"): fields Status (Backlog → Todo → In progress → In review → Done), Sprint, Estimate, Priority (P0 highest to P3), Component. Views: Backlog, Sprint board, Roadmap. New issues are added automatically, and closing an issue moves it to Done.

### 6. Files that define this workflow

| File | Purpose |
|---|---|
| `CONTRIBUTING.md` | the short version of this page, for anyone browsing the repo |
| `.github/pull_request_template.md` | pre-fills every PR: what & why, `Closes #`, how to test, checklist |
| `.github/ISSUE_TEMPLATE/*.yml` | the four issue forms + `config.yml` (no blank issues, link to Discussions) |
| `.github/CODEOWNERS` | who is asked to review which paths (`*` → not-clover; `edge-agent/` and `proto/` → both) |
| `.github/labeler.yml` | which folders map to which `component:*` label |
| `.github/workflows/pr-hygiene.yml` | title check, linked-issue check, auto-labelling |
| `.github/DISCUSSION_TEMPLATE/standups.yml` | form for async stand-ups in Discussions |
| `.gitignore` | files Git never tracks: venv, caches, test output, generated proto code, editor and C++ build folders |
| `.pre-commit-config.yaml` | the checks that run at every `git commit` |

### 7. Cheat sheet

```bash
git status                            # where am I, what's changed?
git diff                              # unstaged changes  (git diff --staged: staged ones)
git log --oneline --graph --all -15   # history as a graph
git switch <branch>                   # move to a branch
git switch -c <new-branch>            # create a branch and move onto it
git restore <file>                    # throw away unstaged changes to a file
git restore --staged <file>           # unstage a file (keeps the change)
git branch -d <branch>                # delete a merged local branch
gh pr checks --watch                  # follow CI on the current PR
gh pr view --web                      # open the PR in the browser
```

### 8. Common problems

| Problem | Cause | Fix |
|---|---|---|
| "base branch policy prohibits the merge" | required checks haven't passed (or haven't started) | `gh pr checks <n> --watch`, merge when green |
| Commit "failed" but files changed | a pre-commit hook fixed something | `git add -A` and commit again |
| `git push` rejected | GitHub has commits you don't have | `git pull`, then push again |
| "Linked issue" check fails | no `Closes #N` in the PR description | edit the description; the check reruns |
| Committed on `main` by mistake | forgot to create a branch | `git switch -c <new-branch>` (your commit moves with you), then reset `main`. Ask before doing this the first time. |