<!-- .slide: -->

# Runners

To run GitHub Actions workflows, GitHub have a [serie of shared runners](https://github.com/actions/runner-images) availables

- Linux
  - ubuntu-latest
  - ubuntu-xx.yy
- Windows
  - windows-latest
  - windows-yyyy
- MacOs
  - macos-latest
  - macos-xx

Notes:


##==##

# Runners

## Pre-install softwares

See runner pre-install softwares to have an idea of what you can use in your actions.

- [ubuntu-latest](https://github.com/actions/runner-images/blob/main/images/ubuntu/Ubuntu2404-Readme.md)
- [windows-latest](https://github.com/actions/runner-images/blob/main/images/windows/Windows2025-VS2026-Readme.md)
- [macos-latest](https://github.com/actions/runner-images/blob/main/images/macos/macos-26-arm64-Readme.md)

Your action must take in account the environment upon which it can run.

⚠️ The used runner can also be a **custom one**.

Notes:


##==##

# Runners

## Limitations

| Actions          | Limitations                                                             |
| ---------------- |-------------------------------------------------------------------------|
| JavaScript       | Run on the action's Node **24** runtime, independently of setup-node. |
| Docker container | Run only on **Linux**.                                                  |
| Composite        | Choose a supported shell; scripts and dependencies must still support each OS. |

[Available Shells](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsshell)
<!-- .element: class="credits" -->

Notes:

Node 20 was [removed from hosted action runtimes on 2026-09-23](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/). Updating `runs.using` does not select the Node version used by shell commands such as `npm`: use `setup-node` separately for builds and tests. Self-hosted runners must be current and use a supported OS/architecture; Node 24 excludes macOS 13.4 and earlier and has no official ARM32 support.

The linked `*-latest` mappings were checked on 2026-12-09; they and the installed tools can change. Select explicit OS versions and install required tools when compatibility matters. Docker container actions require a Linux runner with Docker, not merely a portable shell.
