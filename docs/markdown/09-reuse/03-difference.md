<!-- .slide: -->

# Action or Reusable Workflow

## Syntax

- Secrets are treated as inputs on composite action
- Inputs only have a `type` field on reusable workflow
- Job is only composed of one reusable workflow or a set of steps
<!-- .element: class="list-fragment" -->

Notes:


##==##

# Action or Reusable Workflow

## Structure

- **A composite action**
  - Need a folder with the `action.yaml` file
  - Can have multiple steps
<!-- .element: class="list-fragment" -->

- **A reusable workflow**
  - Stored directly inside `.github/workflows` in one file
  - Can have multiple jobs
<!-- .element: class="list-fragment" -->

Notes:


##==##

# Action or Reusable Workflow

- **An action**
  - **CAN** be called from a reusable workflow
  - **CAN** be called from a composite action
<!-- .element: class="list-fragment" -->
  
- **A reusable workflow**
  - **CAN** be called from a reusable workflow
  - **CAN'T** be called from a composite action
<!-- .element: class="list-fragment" -->

Notes:

The current [reusable-workflow limits](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations), checked on 2026-12-09, are ten levels including the caller and 50 unique reusable workflows in the call tree. Permissions can only stay the same or decrease along the chain. Pass secrets explicitly at each hop (or use `secrets: inherit` where permitted); workflow-level `env` is not automatically propagated.

`actions/checkout` inside a reusable workflow checks out the caller's repository. A `./.github/actions/...` reference therefore uses the caller's files. The maintainability lab deliberately keeps this same-repository setup. When distributing the workflow across repositories, resolve the called repository's own actions explicitly; the newer `$/` syntax on github.com is an option, but migrating the lab is not necessary to teach extraction.
