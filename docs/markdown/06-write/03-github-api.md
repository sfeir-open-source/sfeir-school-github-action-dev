<!-- .slide: -->

# GitHub API

From your action, you can interact with the GitHub API using

- The [@actions/github](https://github.com/actions/toolkit) package from `@actions/toolkit`
  - Expose the official [GitHub Octokit library](https://octokit.github.io/rest.js/) in JavaScript
- Any other [GitHub Octokit libraries](https://docs.github.com/en/rest/overview/libraries)

Notes:

##==##

<!-- .slide: class="with-code" -->

# GitHub API

## Octokit

With this library, you can manipulate the GitHub API like

- Add comment to an issue

```yaml [9-10|12|15-20]
on:
  issues:
    types: [opened]

jobs:
  comment:
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - uses: actions/github-script@v8
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: 'Thanks for reporting!'
            })
```

Notes:

##==##

<!-- .slide: class="with-code" -->

# GitHub API

## Octokit

With this library, you can manipulate the GitHub API like

- Apply a label to an issue

```yaml [9-10|12|15-20]
on:
  issues:
    types: [opened]

jobs:
  apply-label:
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - uses: actions/github-script@v8
        with:
          script: |
            github.rest.issues.addLabels({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              labels: ['Triage']
            })
```

Notes:
