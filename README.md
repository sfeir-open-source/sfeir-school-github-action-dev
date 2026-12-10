# SFEIR School GitHub Action Dev

<p align="center">
 <img style="display:block" width="20%" height="20%" src="./docs/assets/images/sfeir-school-logo.png" alt="SFEIR School logo">
</p>

<br/>

[Discover the SFEIR Schools](https://www.sfeir.com/fr/contenus-dexperts/sfeir-school)

## Slides

You can view the slides [here](https://sfeir-open-source.github.io/sfeir-school-github-action-dev/).

### Develop

To run docs locally, go in directory `docs` and run `npx --yes serve@14.2.5 --listen 5000`, or use Docker with `docker compose up`, and open slides on http://localhost:5000/. With Python installed, `python3 -m http.server 5000` also serves the checked-in assets without installing dependencies or rebuilding the theme.

Use Node 24.22.3 for local action builds. Run `git submodule update --init --recursive` before the Bats tests. Labs that publish comments need same-repository pull requests; fork pull requests are linted without posting comments.

### Labs

Labs are in directory `steps` :

* two directories per labs :
  * one with a README.md with workshop steps and source file to complete
  * a second directory suffixed with `-solution` which contains source file with solutions.

Solution directories are overlays: copy the lab's starting files first, then the matching solution files, including hidden files. Keep the missing lockfile fixtures, unfinished outputs/tests, absent release job, and missing `dist` in the relevant starting labs: they are intentional.

### Maintenance baseline (2026-12-09)

The last significant content update was [2025-11-20, `ec4a336` (#80)](https://github.com/sfeir-open-source/sfeir-school-github-action-dev/commit/ec4a336902c0f0cbae0ced69c0f372d84476ec37), updating action versions and Node examples across slides and labs. The May 2025 updates also changed presentation and corrected output/path errors. This refresh retains the programme, slide separators, tables, theme, and exercise objectives.

| Relevant evolution since that baseline | Official dated source | Treatment |
| --- | --- | --- |
| Node 20 action runtime removed; Node 24 required | [2026-09-23](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/) | Update action metadata; select build Node separately. |
| Toolkit packages move to ESM-only releases | [core 3.0.0, 2026-01-29](https://github.com/actions/toolkit/blob/main/packages/core/RELEASES.md) | Keep compatible CommonJS core 2.0.3/glob 0.5.1 and ncc 0.38.4; no module-system rewrite. |
| Safer checkout defaults for privileged PR triggers | [2026-06-18](https://github.blog/changelog/2026-06-18-safer-pull_request_target-defaults-for-github-actions-checkout/), [checkout 7.0.1, 2026-07-20](https://github.com/actions/checkout/releases/tag/v7.0.1) | Pin executable checkout references; retain unprivileged `pull_request` triggers. |
| Same-repository `$/` references | [2026-07-30](https://github.blog/changelog/2026-07-30-reference-same-repository-actions-with-self-repository-syntax/) | Explain alongside existing workspace-relative `./` examples, without changing the labs. |
| Workflow dependency lockfiles | [2026-10-28](https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/) | Explain scope in presenter notes; keep direct SHA pins rather than introduce new lab tooling. |
| Release tooling raises Node requirements | [semantic-release 26.0.2, 2026-12-07](https://github.com/semantic-release/semantic-release/releases/tag/v26.0.2) | Pin semantic-release 25.0.9 and compatible plugins for Node 24. |

Earlier errors are corrected separately: unsafe report interpolation, implicit/excessive permissions, invalid YAML and multiline delimiters, local hook descriptions, misleading synchronous mocks, and broken lab filenames/output references. Undated [metadata](https://docs.github.com/en/actions/reference/workflows-and-actions/metadata-syntax), [security](https://docs.github.com/en/actions/reference/security/secure-use), [reuse](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations), and [Marketplace](https://docs.github.com/en/actions/how-tos/create-and-publish-actions/publish-in-github-marketplace) references were checked on 2026-12-09.

External limitations remain: the introductory workflow excerpt references a third-party action declaring `node12` (`trilom/file-changes-action`), not repaired in this repository. The cowsay exercise retains the same Linux/amd64 image, now pinned by digest; its 2020 image is not thereby modernized or security-audited. The JS/TS template metadata already declares Node 24; template repositories and the bundled theme are not rewritten here. The reusable-workflow lab retains its same-repository checkout assumption; cross-repository distribution needs its own action-resolution decision.

Verification of the initial refresh (`989001c`): five Jest tests, nine Bats tests, JavaScript starter/solution builds, bundled execution without `node_modules`, output/summary and injection regressions, YAML parsing, and actionlint 1.7.12 across the root workflows and 18 assembled lab states. Intentional incomplete starter declarations are excluded explicitly from lint checks. The browser renders 127 slides with no console errors or missing images; presenter notes remain hidden. No workflows, Marketplace publications, PR comments, or hook lifecycles were executed on GitHub. Docker execution could not be tested because the local daemon is unavailable.

Review follow-up (2026-12-10): restore the original controlled-input teaching examples, shell arithmetic, exercise expectation and submodule-based test setup. These examples intentionally do not handle arbitrary untrusted/multiline inputs; the earlier injection-regression result does not apply to the restored examples. The PR linter keeps its original comment-action flow and same-repository assumption, with report text still passed as data rather than JavaScript source. Its restored external delete-comment action declares Node 16; compatibility on GitHub remains unverified. Missing generated `dist/index.js` files are excluded from this advisory lint check, rather than adding an unrelated build to the example. Marketplace prerequisites apply only when publication is actually performed.

The installed CommonJS action runtime dependencies have no reported npm audit findings in the local solution assembly (2026-12-09). The unchanged slides development lockfile reports 21 findings (1 critical, 11 high, 7 moderate, 2 low); updating that toolchain is separate work. The static preview above avoids installing it or running its theme-copying `prepare` hook.

### Contributing

#### Contributing Guidelines

Read through our [contributing guidelines][contributing] to learn about our submission process, coding rules and more.

#### Want to Help?

Want to file a bug, contribute some code, or improve documentation? Excellent! Read up on our guidelines for [contributing][contributing] and then check out one of our issues labeled as <kbd>help wanted</kbd> or <kbd>good first issue</kbd>.

#### Code of Conduct

Help us keep this school open and inclusive. Please read and follow our [Code of Conduct][codeofconduct].

[contributing]: CONTRIBUTING.md
[codeofconduct]: https://github.com/sfeir-open-source/code-of-conduct/blob/master/CODE_OF_CONDUCT.md
