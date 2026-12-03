# RPA's `.github` Repository

Welcome! This is Rockefeller Philanthropy Advisors' special `.github`
repository. GitHub gives every organization one repo with this exact name and
reads two things only from it:

- `profile/README.md` — the page shown on the organization's public profile
  (`github.com/rockpa`).
- `workflow-templates/` — the entries in the "New workflow" list that every RPA
  repo sees.

**This repository is public**, because GitHub will only render the organization
profile page from a public `.github` repo. Nothing sensitive belongs here, and
nothing privileged is kept here.

`.github/workflows/actionlint.yml` is this repo's own copy of the fleet's
workflow linter. It is also the canonical copy, published as the workflow
template beside it. Every repo in the fleet carries its OWN copy rather than
calling a shared one, so the gate has no cross-repo single point of failure.
Keep the job id `actionlint` identical in every copy, because that string is the
required-check name fleet-wide.

## Everything else lives in `rpa-ci-reference`

The CI/CD standards, the GitHub rule-set files, the findings-sweep script and the
pre-push test hook all live in
**[`rockpa/rpa-ci-reference`](https://github.com/rockpa/rpa-ci-reference)**, a
private repository. Go there for:

- the CI/CD fleet standard and architecture,
- the rule-set definitions and what each repository tier means,
- `scripts/findings-sweep.sh`,
- `.githooks/pre-push`.

They are not here because those documents describe the fleet's runners,
identities and known weaknesses in detail that should not be public.

The fleet has no reusable workflows. Every repository carries its own copy of
every workflow it runs, so nothing one repository does is controlled by a file in
another. The last reusable was the weekly documentation agent, removed
2026-11-30.

---

Questions, thoughts, ideas? Please reach out to the RPA Technology Team!
