<!-- .slide: -->

# Contexts

Your action will be run inside a workflow and having access to its contexts.

- `inputs.*`
- `env.*`
- `github.*`
- `job.*`
- `runner.*`
- `strategy.*` and `matrix.*` (Only if a matrix strategy is used in the caller job)
- `steps.*` (Only for `composite` actions)
- `secrets.*` (in the calling workflow; pass secrets explicitly to the action)
<!-- .element: class="list-fragment" -->

[Contexts Reference](https://docs.github.com/en/actions/learn-github-actions/contexts)
/
[Code in action](https://github.com/sfeir-open-source/sfeir-school-github-action-dev/blob/main/.github/workflows/interactions.yaml)
<!-- .element: class="credits" -->

Notes:

Some contexts are inaccessibles inside an action

- jobs
- needs
- secrets (not directly available in action metadata; pass them explicitly)

Contexts in YAML are evaluated by the workflow engine. JavaScript actions instead read inputs/environment variables or use toolkit APIs; they do not evaluate `${{ }}` in their source files. A composite input containing a secret is not automatically masked just because it is an input: pass a stored secret, and mask newly generated sensitive values before logging them.

##==##

<!-- .slide: class="with-code" -->

# Contexts

## Access it using input

⚠️ Avoid using contexts directly, sometimes it's better to ask the data as input with a default value from the context itself.

```yaml [5]
inputs:
  sha:
    description: Reference to the commit
    required: true
    default: "${{ github.sha }}"
```

Notes:


##==##

<!-- .slide: class="with-code" -->

# Contexts

## Security

Inputs make context values configurable, but do **not** sanitize them. For [security](https://docs.github.com/en/actions/reference/security/secure-use#good-practices-for-mitigating-script-injection-attacks), pass untrusted values as data through `env` or toolkit APIs, not directly into script source.

⚠️ Risky practice

```yaml
- uses: you/action-at-risk@main # interpolates the PR title into shell source
```

👍 Preferred practice

```yaml
inputs:
  title:
    description: Title
    required: true
    default: "${{ github.event.pull_request.title }}"
```

```yaml
- uses: you/action-at-peace@main
  with:
    title: 'some title'
# Or
- uses: you/action-at-peace@main # Input with default value to ${{ github.event.pull_request.title }}
```

Notes:

The preferred action must still use its input safely, for example `env: { TITLE: '${{ inputs.title }}' }` with `run: printf '%s\n' "$TITLE"`. In `github-script`, use `process.env.TITLE`, not a workflow expression embedded in JavaScript. Choosing an input instead of a context alone does not remove injection risk.

Grant `GITHUB_TOKEN` only the job permissions required. Fork pull requests normally have a read-only token and no repository secrets; do not switch to `pull_request_target` to execute their code with write credentials. Pin and review dependencies as well as action references.
