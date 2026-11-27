# CI/CD fleet standard

How every RPA repo runs the same checks on every pull request, which ones must pass
before code merges, and how to enable and enforce all of it without locking anyone out
or freezing the fleet. This is the reference; read it before changing any workflow or
the org rule set.

Written for: whoever maintains the fleet's CI/CD (today one person, growing to a small
team). Plain English on purpose.

---

## What we are trying to deliver

Four capabilities, the same in every repo, enforced where it matters:

1. **Three automated reviewers on every PR** — Aikido, CodeQL, and Sonar.
2. **A guardrail that the workflow files themselves are valid** — actionlint.
3. **Weekly self-updating docs** — a Claude agent that opens a docs PR.
4. **Commit messages pulled into the PR description** — pr-autofill.

## The principles that keep it stable

- **Each repo keeps its own workflow files, standardized by convention.** `actionlint.yml`
  and `pr-autofill.yml` are byte-identical fleet-wide (published as org templates in
  `rockpa/.github/workflow-templates/`); `ci.yml` and `deploy.yml` are per-repo (Python vs
  Node, self-hosted vs hosted) and share only conventions — the `CI` job name, SHA pins,
  the best-effort Sonar step. Those invariants are held by review, not a shared file, so
  watch for drift. We do NOT put CI or deploy logic in a central workflow that every repo calls. A central required
  workflow is a single point of failure — one bad push would red-gate every repo at once,
  and a reusable workflow also renames the required-check contexts. The only shared
  reusable is the weekly-docs agent (a scheduled job, never a required check).
- **Pin every action to a full commit SHA with a `# vX.Y.Z` comment; Dependabot bumps
  them.** Never pin a moving tag (`@v1`) — a floating tag is mutable and is a
  supply-chain downgrade from a SHA. GitHub is explicit that a SHA is the only immutable
  pin. This applies to the shared `weekly-docs` reusable too: its callers pin an
  **immutable SHA**, never `@main`. (A `@main` pin was tried and rejected — that job has
  `id-token: write` (OIDC), `contents`/`pull-requests: write`, and the org token, so a
  mutable ref turns any push to `rockpa/.github` into RCE in a privileged context; both
  Aikido and the harness flagged it.) To avoid hand-bumping the pin on every reusable
  change, **cut release tags on `rockpa/.github`** — Dependabot then bumps the caller pins
  automatically (it can't today only because that repo has no releases yet).
- **Never rename or delete a published shared workflow file.** The path is part of the
  reference (`owner/repo/path@ref`), so a rename breaks every caller and no pin protects
  against it. If a rename is ever unavoidable, add the new file, leave the old one in
  place delegating to it, and treat it as a coordinated migration — not a Dependabot bump.
- **Enforce required checks with ONE org-level rule set, not per-repo settings.** One
  place to manage; it scales with the team. Requires the GitHub Team plan (org rule sets
  are not available on Free for private repos).
- **Nothing external that we don't operate becomes a merge blocker without a break-glass
  path.** A required reviewer (Sonar/Aikido/CodeQL) having an outage or an expired token
  must be an annoyance, not a fleet-wide freeze.

---

## Capability 1 — Aikido, CodeQL, Sonar on every PR

These are three different mechanisms, so they are wired and required differently:

- **Sonar** is split into two required checks so each means exactly one thing:
  - **`CI`** — every repo's CI job is named `CI` and reports the `CI` check. It runs the
    tests. Its Sonar scan step is `continue-on-error: true` (best-effort submit), so a red
    `CI` means **tests failed** — never a Sonar gate failure.
  - **`SonarCloud Code Analysis`** — the check SonarCloud's GitHub App posts on the PR
    (verified: this is the exact context name on datagate's live PRs today). It reflects the
    **quality gate** and is byte-identical across repos. Require this for Sonar's verdict.
  So require both `CI` (tests) and `SonarCloud Code Analysis` (Sonar gate). The
  `SonarCloud Code Analysis` check only appears on a repo once it is imported/bound as a
  SonarCloud project (see the enablement list) — require it per repo as each is bound.
- **CodeQL** runs through GitHub "default setup" (no workflow file). Its check context is
  **per language**: `Analyze (python)` on the Python repos, `Analyze (javascript-typescript)` on the
  two SWA repos. There is no single fleet-wide CodeQL context — require the right one per
  language (per-language rule-set targeting).
- **Aikido** runs through its GitHub App and posts two checks (verified from live PRs):
  **`Aikido Security: check code`** and **`Aikido Security: Deep Review`**. Require
  `Aikido Security: check code` (add Deep Review too if you want it blocking). Confirm the
  app is installed on every in-scope repo.

**Enablement:** all three reviewers (Sonar, CodeQL, Aikido) are enabled fleet-wide. There is
**one org-level `SONAR_TOKEN`** (org secret, scope ALL) — no per-repo token; each repo is
imported as its own SonarCloud project.

Do NOT infer enablement from whether a check appears on a given PR: CodeQL default setup and
Aikido don't post a check on every PR (a docs-only or no-code change won't trigger a scan),
and a repo with little/no analyzable code (e.g. `administrative`) can be fully enabled yet
produce no `Analyze (...)` check because there's nothing to analyze. The tools' own dashboards
are the source of truth for enablement.

Practical rule for the rule set: **require, per repo, only the checks that repo actually
produces on a PR.** A repo with no analyzable code won't emit `Analyze (...)` / Sonar, so
don't require those there — require `actionlint` (and `CI` where a CI job exists). Match the
required set to what each repo reports; don't require a check a repo never emits.

Sonar staging detail: the org `SONAR_TOKEN` is present on every repo, so the scan step runs
everywhere; its `continue-on-error: true` means a not-yet-imported repo's "project doesn't
exist" error can't red the `CI` (tests) check. Leave `continue-on-error` in place — the gate
is the separate `SonarCloud Code Analysis` required check, which simply doesn't appear until
the repo is imported. Add that check to a repo's required set once it reports.

Consequence to know: on a repo that isn't yet bound-and-required, `continue-on-error` means a
genuinely broken scan (bad project key, auth, quota) is swallowed and CI stays green with no
red anywhere. So Sonar is effectively advisory on a repo until it is both bound AND its
`SonarCloud Code Analysis` check is in the required set — close that gap per repo promptly.

---

## Capability 2 — the actionlint gate

`actionlint.yml` is a byte-identical per-repo workflow. It runs on **every** PR with **no
`paths:` filter** (a path-filtered required check would stay "pending" forever on PRs that
don't touch workflows and block them), and its job id is **`actionlint`** in every repo so
the required-check context is identical fleet-wide.

It installs actionlint as a **pinned, checksum-verified prebuilt binary** — it downloads
the exact release tarball and refuses to run unless its sha256 matches the pinned hash. No
`go install` (which depends on the Go proxy at merge time and isn't Dependabot-tracked) and
no `curl | bash` of a moving script. To bump: change `ACTIONLINT_VERSION` and
`ACTIONLINT_SHA256` together (the hash is in the release's `checksums.txt`).

The three Function repos — `internal-apps-azure-functions-api`,
`sponsored-projects-portal-azure-functions-api` and `rpa-plaid-webhook-gateway` —
deploy with `runs-on: [self-hosted, rpa-ci, azure-functions]`, so each carries a
`.github/actionlint.yaml` declaring those labels. That file is **byte-identical in all
three**; keep it that way. datagate uses the built-in `self-hosted` label only, which
actionlint accepts with no config.

Keep the label list to exactly what the deploy uses. An `rpa-edw` entry for the datagate
VM's runner lingered in two of those files until 2026-10-22, months after no workflow
referenced it — a dead allowlist entry is the kind of thing nobody notices until someone
assumes it means something.

**Before making it required:** it has been run against every repo and is clean, but run it
once on each repo's default branch first (the rule set can only require a context it has
seen), then add `actionlint` to the required set.

---

## Capability 3 — weekly self-updating docs

A reusable workflow in `rockpa/.github/.github/workflows/weekly-docs.yml` runs a Claude
agent weekly that reads each repo's recent changes, edits the Markdown docs, and opens a
PR. Each repo has a thin caller pinned to it by SHA. (The reusable's activity gate and
changed-files window were widened from 24–48h to a full week to match the weekly schedule —
the nightly→weekly rename had left them at nightly windows, which would have made the agent
self-skip almost every week and, when it did run, see only ~2 of 7 days.)

**One thing to fix before required checks go on:** that PR is opened with the default
`GITHUB_TOKEN`, and GitHub deliberately does NOT run `pull_request` workflows for PRs
created that way — so the docs PR would never run actionlint/CI/CodeQL and could never
satisfy required checks. Two ways to handle, pick one:
- Open the PR with a GitHub App or machine-account token so the checks run, **or**
- Exempt the `auto-docs/*` branch from the rule set (docs PRs only touch Markdown).

The same "bot PRs don't trigger workflows / get a restricted token" issue applies to
Dependabot PRs — exempt `dependabot/*` from the required-review rule or add Dependabot to
the bypass list, or they get stuck too.

---

## Capability 4 — commit messages into the PR body

`pr-autofill.yml` fills the "What Changed" section from the branch's commits. It uses
`contents: read` + `pull-requests: write` (both needed — reading commits requires
`contents: read`), anchors its edit on hidden HTML-comment markers in the PR template (so a
template edit can't silently break it), and now **skips fork and Dependabot PRs** (their
token is read-only, so it could only 403 there). It's not a required check, so it never
blocks a merge.

---

## Deploy invariants

Six repos deploy. They fall into **three patterns**, and three is the right number —
each is forced by how its target is reachable, not by history. Before changing any
`deploy.yml`, work out which pattern it is, then change **every repo in that pattern
together**. The drift this section exists to stop came entirely from fixing one repo
because that was where a finding happened to be reported.

| Pattern | Repos | Runner | Auth |
|---|---|---|---|
| **Azure Functions** | `internal-apps-azure-functions-api`, `sponsored-projects-portal-azure-functions-api`, `rpa-plaid-webhook-gateway` | `[self-hosted, rpa-ci, azure-functions]` | per-repo OIDC federated credential |
| **Static Web App** | `internal-apps-azure-swa`, `sponsored-projects-portal-azure-swa` | `ubuntu-latest` | deployment token |
| **VM self-update** | `datagate` | `self-hosted` | none — git on its own VM |

**Why the SWAs do NOT move to the Functions pattern.** Their deployment endpoint is
public, so there is no network reason to be inside the VNet. More importantly it would
not consolidate anything: Static Web Apps has no RBAC deploy path, only
`deploymentAuthPolicy: DeploymentToken` (which Microsoft recommends) or `GitHub`, which
authenticates with the *workflow's GitHub OIDC token* — which is NOT the same thing as
the Functions pattern's OIDC, because there is no Entra identity and no RBAC behind it;
it is still SWA's own deployment authorization, just keyed differently. So moving them
would mean three auth mechanisms instead of two, the `azure-deploy` runner group widened
to two more repos for no benefit, Docker required on the CI runner (the SWA action is a
container action), and five deploys queueing on one runner. Switching `deploymentAuthPolicy` is also close to a one-way door — there are
documented cases of being unable to switch back without a `repositoryToken`. Keep the
deployment token and rotate it.

**Why datagate's deploy does NOT move.** It is not an Azure deploy. It `cd`s into
`/home/datagate_service_user/datagate` on the VM, does `git reset --hard origin/main`,
and pushes rollback tags. It runs as that service user on that VM and could not work
anywhere else. Its runner is repo-scoped (`runner_repo: rockpa/datagate` in
`ansible/vars/runners.yml`), so the bare `self-hosted` label cannot accidentally match
another machine. It declares `permissions: contents: write` at **job** level, which is
correct and satisfies CodeQL — do not "fix" it to workflow level.

### The Functions pattern, exactly

The three files are **identical except for the three `env:` values**. If you find
yourself writing something into one of them that the other two don't have, that is the
drift signal — either all three get it or none do.

1. `on: push: branches: [main]` plus `workflow_dispatch`.
2. A job-level `if: github.ref == 'refs/heads/main'`. This is **defence in depth, not the
   control** — `workflow_dispatch` runs the definition from the ref it was dispatched
   against, so a branch could delete the line. The actual control is the org runner group
   `azure-deploy`, restricted to these three repos, to the path
   `.github/workflows/deploy.yml`, and to `refs/heads/main`, all enforced by GitHub. Keep
   the file at that exact path: a rename is refused the runner.
3. `permissions:` is `contents: read` plus `id-token: write` at workflow level, and
   nothing more. The id-token permission is what lets the job request a GitHub OIDC
   token; it grants nothing in the repository.
4. `concurrency: {group: deploy, cancel-in-progress: false}` and `timeout-minutes: 20`.
5. `env:` holds `APP_NAME`, `RESOURCE_GROUP`, `SUBSCRIPTION`, `CLIENT_ID` and
   `TENANT_ID`. Never inline those in a step — that is how `internal-apps` ended up
   differing from the other two for weeks. None of them is a secret; they are
   identifiers, and putting them in repo secrets buys nothing while hiding them from
   review.
6. Auth is ONE step: `azure/login` with the client, tenant and subscription ids. It also
   selects the subscription, so there is no separate `az account set`.
7. **Each repo authenticates as its OWN user-assigned identity**, via a federated
   credential whose subject is `repo:rockpa/<repo>:ref:refs/heads/main`. Each holds
   **Website Contributor and nothing else** on its own Function App — sufficient because
   `config-zip` publishes through the Kudu/SCM endpoint and never writes to the deploy
   storage container. Do not add a storage role.

   **None of these identities may be attached to the runner VM**, and this is the whole
   point rather than a detail. These deploys briefly shared one VM-attached identity
   (`rpa-ci-deploy`) holding Website Contributor on all three apps. Azure's security
   boundary for a managed identity is the HOST: per Microsoft, "all code/scripts running
   on a virtual machine can request and retrieve tokens for any managed identities
   available on it." Because `rpa-ci-runner-01` is shared by all three repos, any job on
   it could mint that identity and deploy to the other two apps (Aikido 2026-10-22).
   Note what does NOT fix this: giving each app its own identity but still attaching them
   to the runner, since all of them would then be "available on" that VM. A federated
   credential is issued to the *workflow*, matched on its repo and ref, so a sibling
   repo cannot obtain it.

   Residual risk, recorded honestly: the runner is still shared, so a persistent
   compromise of that host could capture a later job's OIDC token from its environment.
   Closing that needs ephemeral runners. OIDC removes the primitive that needs no
   persistence at all — a single request to the instance metadata endpoint.
8. Same action SHAs as the rest of the fleet (see the pinning rule above), and a
   `.github/actionlint.yaml` byte-identical across the three.

### Pin hygiene

Pin to a SHA **and keep the `# vX.Y.Z` comment truthful**. The comment drifted
independently of the pins: on 2026-10-22 the same `actions/checkout` SHA was commented
`# v4` in one repo, `# v7` in another and `# v7.0.1` in a third, so the comment could not
be used to tell what was pinned. Resolve the tag against the upstream repo's tag list
rather than copying a neighbour's comment, and when bumping a pin, bump it in every repo
in the same pass — two repos sat a full major behind on checkout, setup-python *and* the
Sonar action until that date.

---

## Enforcement — the org rule set (and how not to lock yourself out)

Org-level rule sets on `main`, **targeted by the `tier` repository property** rather than by a
list of repositories, so a newly classified repo picks up the right gates without anyone
editing a rule set. Two tiers carry gates: `code` and `infrastructure` (see below). Repos with
no workflows at all — `rpa-database-reference`, `teams-app-manifests` — are classified
`reference` and carry none. `sipa` has `actionlint` + `pr-autofill` but **no CI job**, so
require `actionlint` on sipa, not `CI` or the reviewers. Match the required checks to what each
repo actually produces.

Rules:
- **Require status checks:** `CI` (tests), `SonarCloud Code Analysis` (Sonar gate — per repo,
  once bound), `actionlint`, per language `Analyze (python)` or `Analyze (javascript-typescript)`, plus
  `Aikido Security: check code`. Require branches up to date.
- **Require a pull request before merging.** This is what blocks direct pushes to `main`.
- **Required approvals: 1** is appropriate now — there are two developers, so they review
  each other's PRs (the projects repo already requires an approving review). Keep 1 across
  the fleet. The only caveat: GitHub forbids approving your own PR, so on a repo where just
  ONE person ever contributes, a 1-approval rule would block that person — use 0 (or a
  bypass entry) only for such a genuinely single-contributor repo, not fleet-wide.

**Break-glass (configure this BEFORE enforcing — it is what makes an outage survivable):**
- Org rule sets give admins **no** implicit bypass. Configure an explicit **bypass list**
  (org admin and/or a small `release-admins` team), set to **"for pull requests only"** so
  break-glass still goes through a PR but can merge past a wedged check.
- **Test the bypass path once now, while nothing is broken.** Discovering the bypass list is
  empty during an incident is the failure this prevents.
- Keep a one-page runbook: how to merge when a required check is stuck (use the bypass actor,
  or flip the specific check to not-required, or the rule set to a non-enforcing state), and
  how to restore.
- If Sonar/Aikido/CodeQL stay in the required set, keep their wiring identical across repos
  and keep a `SONAR_TOKEN` rotation reminder — an expired token silently reds the check.

**Rollout:** create the rule set scoped to ONE repo first (Team plans may not have the
non-enforcing "Evaluate" mode), confirm the check contexts resolve, then widen the targeting.

### The infrastructure tier

`rulesets/infra-required.json` holds the infra repos to the same standard as the code repos: a
pull request, one approving review, and the checks those repos actually produce. It covers the
four repos that `rulesets/classify-infra.json` marks `tier=infrastructure` — the three
`azure-pulumi-orchestration-*` repos and `.github` itself.

Why this matters more than it looks: the datagate and AI VMs pull those repos daily and run
their Ansible. A direct push to `main` reaches production without anyone reading it, and until
this ruleset existed, anyone with write access could make one.

Required checks, and only these three:

- `actionlint`
- `Analyze (actions)` — CodeQL default setup
- `Aikido Security: check code` — the Aikido PR app is installed org-wide

`CI` is deliberately not required: the infra repos have no test suite, and their real pre-merge
check is a Pulumi preview, which needs private network access GitHub does not have.

`Analyze (python)` is left out for a narrower reason than it first appears. The three
`azure-pulumi-orchestration-*` repos *do* produce it — their CodeQL default setup covers
`actions` and `python`. `.github` produces only `actions`. One ruleset covers all four, so
requiring the python check would wedge `.github` permanently.

**Prerequisite, and it is absolute:** `.github/workflows/actionlint.yml` must be on each infra
repo's `main` before the ruleset is applied. Without it the check never reports and no infra PR
can ever merge. Confirmed present on all three `azure-pulumi-orchestration-*` repos on
2026-11-26.

Applying it, once that is true:

```bash
gh api -X POST orgs/rockpa/rulesets --input rulesets/infra-required.json
```

Then confirm the rules resolve —
`gh api repos/rockpa/azure-pulumi-orchestration-data-systems/rules/branches/main` — and open a
trivial PR on one infra repo to watch the three checks report and the approval be demanded.

### The live rule sets and the files that describe them

| Live rule set | Targeted by | File |
|---|---|---|
| PR required (23781696) | `tier=code` | `rulesets/pr-required.json` |
| Checks required (23781697) | `tier=code` | `rulesets/checks-required.json` |
| Approval Required (25512400) | seven repositories, by numeric ID | `rulesets/approval-required.json` |
| Infrastructure required | `tier=infrastructure` | `rulesets/infra-required.json` |
| RPA Default Repository Policy (20890577) | repository-level target, not branches | none |

`Approval Required` had no file in this repo until 2026-11-26, so the checked-in rule sets did
not describe what was live. It was exported with `gh api orgs/rockpa/rulesets/25512400`. Two
things about it are worth knowing before anyone reasons from the other files:

- It targets seven repositories by numeric ID — datagate, internal-apps-azure-functions-api,
  internal-apps-azure-swa, rpa-plaid-webhook-gateway,
  sponsored-projects-portal-azure-functions-api, sponsored-projects-portal-azure-swa and
  citizen-developer-console — not the `tier` property the others use. A newly classified code
  repo therefore does **not** pick it up.
- It requires one approval, code-owner review and thread resolution, and adds a `code_quality`
  rule. `PR required` asks for no approvals. Both apply to those seven repos, and the binding
  answer is the stricter one, which is why a datagate PR needs a review even though
  `pr-required.json` says zero.

The exported file is the live content with one change: a GET returns the `OrganizationAdmin`
bypass actor as `actor_id: null`, which a POST will not accept, so the file carries
`actor_id: 1` like the other three.

---

## Growth and scale (do when the team actually arrives)

- Add `CODEOWNERS` so reviews route to the right person as the team grows (required
  approvals is already 1 — see enforcement above).
- Move off the personal `dev/general/ernest` working branch to short-lived feature branches
  → PR → review → `main`.
- Adopt a **merge queue** instead of relying on "require branches up to date," which
  otherwise serializes merges into a rebase-and-re-run treadmill at ~10 developers (CI
  workflows then need an `on: merge_group` trigger).
- Consider Dependabot auto-merge for low-risk bumps — but only after the gates are required,
  keep it patch-only / human-reviewed for the actions themselves (an action runs in CI with
  your token, so a passing-CI-but-malicious bump is a real risk), and note it needs an
  explicit `permissions:` block (Dependabot's token is read-only) and a gate written for the
  **grouped** PR update-type, not a plain `semver-patch` match.

---

## The infra-repo docs pin — resolved

This was a landmine and is not one any more. The three `azure-pulumi-orchestration-*` repos
once pinned a retired shared docs workflow, `nightly-docs.yml@<old SHA>`, so a forward
Dependabot bump would have 404'd. They now call the current reusable directly, all three
identically:

```yaml
uses: rockpa/.github/.github/workflows/weekly-docs.yml@055ed27db693b19a9d6f5d3091da1f93706ca29f
```

That is the same SHA datagate pins (`datagate/.github/workflows/weekly-docs.yml:27`), so the
whole fleet is on one. Verified against all three infra repos on 2026-11-26.

The compatibility shim at `rockpa/.github/.github/workflows/nightly-docs.yml` is what made the
transition safe. No workflow in the organisation calls it now — an org-wide code search for
`nightly-docs.yml` returns only prose mentions in five README and docs files, plus the shim
itself — so removing it is safe whenever anyone wants the tidier tree.

---

## Overall rollout order

1. Configure and TEST the bypass list / break-glass.
2. Make the reviewers uniform (done in files: CI job named `CI` fleet-wide, Sonar step
   best-effort so `CI` = tests, deprecated Sonar action migrated) and enable each reviewer
   per repo (import each repo into SonarCloud — org token already covers it, CodeQL default
   setup, Aikido app).
3. actionlint install is checksum-pinned and the repos are clean — run it once per repo.
4. Fix the docs-PR token (or exempt `auto-docs/*`); handle `dependabot/*`.
5. Turn the rule sets on, targeted by the `tier` property, required approvals = 1 (two devs
   review each other). The rule sets' main job is the uniform required CHECKS; where more than
   one applies to a repo they aggregate, and the stricter answer binds.
6. Apply `rulesets/infra-required.json` for the infrastructure tier, but only once
   `.github/workflows/actionlint.yml` is on each infra repo's `main` — see
   [The infrastructure tier](#the-infrastructure-tier).
7. Add `CODEOWNERS` and move to the feature-branch flow as the team grows.
8. Merge queue and any auto-merge last.
