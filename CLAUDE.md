# .github

Shared GitHub configuration of the `brno01` account: reusable workflows, the caller templates and the default community files. `README.md` lists the inputs of each workflow.

## Impact
Every repository of the account calls these workflows by the `v1` tag. A mistake here breaks all of them at once.
- Keep `v1` compatible: never remove or rename an input, change a default to something stricter, or ask for more permissions. A breaking change becomes `v2`.
- Moving the `v1` tag is a release and belongs to the owner. Do not move it.
- When an input changes, update `README.md` and `templates/` in the same pull request. The copies in `dotfiles/templates/github/` must follow.

## Conventions
- `permissions: {}` at the top of a workflow; each job asks for the minimum.
- Third-party actions are pinned to a commit SHA, with the version in a comment. Tools are downloaded at a fixed version and checked by SHA-256.
- Never put `${{ }}` with outside data inside `run:`; pass it through `env:`.
- `persist-credentials: false` on every checkout.
- English everywhere. Default branch: `main`.

## Checking a change
There are no unit tests: `ci.yml` runs this repository's own `security.yml` on itself. Locally, when the tools are installed:

```bash
actionlint
zizmor --offline --min-severity medium .
```
