# RPA's `.github` Repository

Welcome! This is Rockefeller Philanthropy Advisors' special `.github`
repository. GitHub gives every organization one repo with this exact name and
treats it differently from a normal code repo:

- Anything under `.github/workflows/` here is a **reusable GitHub Actions
  workflow** — shared automation that any other RPA repo can call instead of
  building its own copy.
- `profile/README.md` is the page GitHub shows on the organization's public
  profile (`github.com/rockpa`).
- `workflow-templates/` seeds the "New workflow" list that every RPA repo sees.

**This repository is public**, because GitHub will only render the organization
profile page from a public `.github` repo. Nothing sensitive belongs here.

## The fleet standards live elsewhere

The CI/CD standards, the GitHub rule-set files, the findings-sweep script and
the pre-push test hook used to live here. They moved to
**[`rockpa/rpa-ci-reference`](https://github.com/rockpa/rpa-ci-reference)**, an
internal repository, because they describe the fleet's runners, identities and
known weaknesses in detail that should not be public. Go there for:

- the CI/CD fleet standard and architecture,
- the rule-set definitions and what each repository tier means,
- `scripts/findings-sweep.sh`,
- `.githooks/pre-push`,
- **the full documentation for the reusable workflows below** — what each one
  does, every input it takes, the one-time org setup it needs, and a caller file
  to copy. See `docs/reusable-workflows.md` there.

## The shared workflows

| Workflow | What it does | Runs |
|---|---|---|
| **Weekly Docs** (`weekly-docs.yml`) | Has Claude read a repo's code and Markdown docs and open a pull request with the smallest edits needed to keep the docs accurate. | Once a week, if the repo had commits in the last 8 days, or on manual trigger. |

`nightly-docs.yml` is a thin compatibility shim for the workflow's former name;
it forwards to `weekly-docs.yml`. A published reusable workflow is never renamed
or deleted, only shimmed, so a caller pinned to an older commit keeps resolving.

A repo doesn't copy this logic in, it *calls* it. Each repo keeps a tiny
"caller" workflow file that says "run the shared version of this, on this
schedule." All the real logic lives here, in one place. Change it here once, and
every repo that calls it picks up the change on its next run — once that repo
bumps the commit SHA it pins.

`actionlint.yml` here is the fleet's canonical copy of the workflow linter, also
published as a workflow template. Every repo carries its OWN copy so the gate
has no cross-repo single point of failure. Keep the job id `actionlint` in every
copy so the required-check name is identical fleet-wide.

---

Questions, thoughts, ideas? Please reach out to the RPA Technology Team!
