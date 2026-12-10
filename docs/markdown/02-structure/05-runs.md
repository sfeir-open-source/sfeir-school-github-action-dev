<!-- .slide: class="with-code" -->

# Runs

## JavaScript-based action

**action.yaml** (or **action.yml**) - [reference](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions#runs-for-javascript-actions)

```yaml [3-5|7-8|9-10]
name: Action name
description: Short description of the action
runs:
  using: 'node24'                       # Node.js action runtime
  main: 'main.js'                       # your entrypoint file
  # Optional configurations
  pre: 'setup.js'                       # will not run if used as the action is locally run
  pre-if: runner.os == 'windows'
  post: 'cleanup.js'                    # runs during job cleanup, including local actions
  post-if: failure()
```

- The `setup.js` file will run before the `main.js` file only on Windows.
- The `cleanup.js` file will run during job cleanup if the job is in a failed state.

[Code in action](https://github.com/sfeir-open-source/sfeir-school-github-action-dev/blob/main/.github/workflows/syntax.yaml)
<!-- .element: class="credits" -->

Notes:

##==##

<!-- .slide: class="with-code" -->

# Runs

## Dockerfile-based action

**action.yaml** (or **action.yml**) - [reference](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions#runs-for-docker-container-actions)

```yaml [3-5|7-9|10-11|12-14]
name: Action name
description: Short description of the action
runs:
  using: 'docker'
  image: 'Dockerfile'                 # can also be an existing image => docker://debian:bookworm-slim
  # Optional configurations
  pre-entrypoint: 'setup.sh'          # will not run if used as the action is locally run
  entrypoint: 'main.sh'
  post-entrypoint: 'cleanup.sh'       # runs during job cleanup, including local actions
  env:
    KEY: 'Value'
  args:
    - 'firstArg'
    - 'secondArg'
```

`env` and `args` value are available on `pre-entrypoint`, `entrypoint`, and `post-entrypoint`.

[Code in action](https://github.com/sfeir-open-source/sfeir-school-github-action-dev/blob/main/.github/workflows/syntax.yaml)
<!-- .element: class="credits" -->

Notes:

##==##

<!-- .slide: class="with-code" -->

# Runs

## Composite action

**action.yaml** (or **action.yml**) - [reference](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions#runs-for-composite-actions)

```yaml [3-5|6-8|9-13|14-17|18-20|21-23]
name: Action name
description: Short description of the action
runs:
  using: 'composite'
  steps:
    - run: '"$GITHUB_ACTION_PATH/setup.sh"'
      shell: bash
      if: runner.os == 'windows'
    - id: slug-action
      name: Use another action
      uses: rlespinasse/github-slug-action@v5.7.1
      with:
        prefix: CI_
    - run: '"$GITHUB_ACTION_PATH/main.sh"'
      shell: bash
      env:
        SLUG_REF: ${{ env.CI_GITHUB_REF_SLUG }}
    - run: ls
      shell: bash
      working-directory: .
    - run: '"$GITHUB_ACTION_PATH/cleanup.sh"'
      shell: bash
      if: failure()
```

The steps are run under `$GITHUB_WORKSPACE` folder same as steps from a workflow.
To access any file in the action, you must use `$GITHUB_ACTION_PATH`.

[Code in action](https://github.com/sfeir-open-source/sfeir-school-github-action-dev/blob/main/.github/workflows/syntax.yaml)
<!-- .element: class="credits" -->

Notes:

##==##

# Runs

## Limitations

| Actions          | Limitations                                                                                                 |
|------------------|-------------------------------------------------------------------------------------------------------------|
| JavaScript       | pre **not** available on local actions; post is available during job cleanup.                              |
| Docker container | pre-entrypoint **not** available on local actions; post-entrypoint is available during job cleanup.       |
| Docker container | pre-if and post-if control hooks; each hook runs in a separate container.                                   |
| Composite        | No pre or post features, need to be implemented as step.                                                    |
| Composite        | the pre/post-like step will be executed during the action execution, not before or after any other actions. |

Notes:

Sources checked on 2026-12-10: the [metadata reference for `runs.pre`](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax#runspre) explicitly excludes local actions; [`runs.post`](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax#runspost) describes job-end cleanup without that exclusion. In the [runner implementation, commit 3a80a78 (2026-01-30), lines 104-136](https://github.com/actions/runner/blob/3a80a78cae14dd3e2603ab728ac85674ec80d086/src/Runner.Worker/ActionRunner.cs#L104-L136), only pre execution checks whether the action is local. Post cleanup is registered whenever `HasPost` is true, for both JavaScript and Docker handlers. This is documentation/source verification, not a hosted-runner test.
