# .github

Org-wide defaults for `biwbass`.

## Workflow templates

`workflow-templates/` holds workflows that every repo in the org is offered
under Actions → New workflow → *By biwbass*.

- **LLM review** (`llm-review.yml`): the local LLM reviewer
  ([biwbass/llm-reviewer](https://github.com/biwbass/llm-reviewer)) on every
  PR. Comment-only until `verdicts: true` is set in the added file. Keep it
  in step with
  [dev-template](https://github.com/biwbass/dev-template)'s copy, the template
  for new development repos.

This repo must stay public: on the Free plan, GitHub only offers templates
from a public `.github` repo.
