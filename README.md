# .github

Org-wide defaults for `biwbass`.

## Workflow templates

`workflow-templates/` holds workflows that every repo in the org is offered
under Actions → New workflow → *By biwbass*.

- **LLM review** (`llm-review.yml`): the local LLM reviewer
  ([biwbass/llm-reviewer](https://github.com/biwbass/llm-reviewer)) on every
  PR, with verdicts on: it may approve or request changes, and it posts an
  `LLM review` check that a repo's ruleset can require. Keep it
  in step with
  [dev-template](https://github.com/biwbass/dev-template)'s copy, the template
  for new development repos.

## Reusable workflows

`.github/workflows/` holds workflows other repos call with `uses:`. Pin the
commit SHA and note the version in a comment, as everywhere else in the org;
bump the pin in the callers when these change.

- **Renovate** (`renovate.yml`): self-hosted Renovate that keeps a repo's
  SHA-pinned GitHub Actions current. The caller keeps the
  schedule/dispatch/push triggers (a reusable workflow cannot schedule
  itself), passes `client-id`, and forwards the `RENOVATE_APP_PRIVATE_KEY`
  secret; the repo also needs a `renovate.json` and the renovate-biwbass App
  installed on it. A minimal caller:
  [biwbass/homesite](https://github.com/biwbass/homesite)'s
  `.github/workflows/renovate.yml`.
- **Release bump** (`release.yml`): opens an image-tag bump PR in a deploy
  repo (e.g. homelab-webapps) after an image build. Inputs name the image,
  tag, deploy repo and manifest path; the bump-app-biwbass App must be
  installed on the deploy repo. A caller: biwbass/homesite's `ci.yml`
  release job.

This repo must stay public: on the Free plan, GitHub only offers templates
from a public `.github` repo, and public repos (like homesite) can only call
reusable workflows from public repos.
