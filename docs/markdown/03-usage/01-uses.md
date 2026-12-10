<!-- .slide: -->

# Uses

## Your action can be used

* As a public action
* As a public action in a subdirectory
* As an action in the same repository as the workflow
* As an action inside a different private repository than the workflow

[reference](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsuses)
<!-- .element: class="credits" -->

Notes:

##==##

<!-- .slide: class="with-code" -->

# Uses

## Workflow Example

```yaml [7-8|10-12|14-16|18-25]
name: Run Actions
on: push
jobs:
  runs-actions:
    runs-on: ubuntu-latest
    steps:
      # Public action
      - uses: rlespinasse/github-slug-action@v5.7.1

      # Remote action in a subdirectory
      - uses: sfeir-open-source/sfeir-school-github-action-dev/.github/actions/runs-using-node@main
      - uses: sfeir-open-source/sfeir-school-github-action-dev/.github/actions/runs-using-docker@main

      # Local action
      - uses: actions/checkout@v7.0.1 # Need to be checkout first
      - uses: ./.github/actions/runs-using-composite

      # Private action (as exemple)
      - uses: actions/checkout@v7.0.1
        with:
          repository: you/my-private-repo
          ref: v1.0.0
          token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
          path: ./.github/actions/my-private-repo
      - uses: ./.github/actions/my-private-repo/my-action
```

[Code in action](https://github.com/sfeir-open-source/sfeir-school-github-action-dev/blob/main/.github/workflows/syntax.yaml)
<!-- .element: class="credits" -->

On github.com, `$/path/to/action` resolves an action in its own repository at the running commit, without checkout.

Notes:

Self-repository syntax was released on [2026-07-30](https://github.blog/changelog/2026-07-30-reference-same-repository-actions-with-self-repository-syntax/), requires runner 2.336.0 or newer, and is not available on GitHub Enterprise Server. Keep `./` for the workspace-relative examples and exercises: those deliberately run the files being developed after checkout.

##==##

<!-- .slide: class="with-code" -->

# Uses

## Action references: immutable commit or mutable ref

```yaml [7-8|9-10|11-12|13-14]
name: Run Actions
on: push
jobs:
  runs-actions:
    runs-on: ubuntu-latest
    steps:
      # Reference a specific commit
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      # Reference the major version of a release
      - uses: actions/checkout@v7
      # Reference a specific version
      - uses: actions/checkout@v7.0.1
      # Reference a branch
      - uses: actions/checkout@main
```

Notes:

Without a workflow dependency lockfile, prefer full commit SHAs for reproducibility. Both release tags and branches can move. Review pinned code and keep it updated; a SHA is not proof of safety.

[Workflow dependency lockfiles](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles) became generally available on [2026-10-28](https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/). They lock direct and transitive action dependencies while keeping readable refs. Reusable workflow calls still need their own SHA pin; their action dependencies use the called repository's lockfile. Adoption is separate from the exercises, which retain explicit action references.
