<!-- .slide: -->

# Release of an action

Once your action is created, we recommand you to **start a release cycle** to better manage new features or bugfixes.
Without it, your action can still be used through branches or commit SHAs, but has no release history.

## Release cycle practices

- Use Semantic Versionning : [MAJOR.MINOR.PATCH](https://semver.org/spec/v2.0.0.html#summary)
  - Use the [v* prefix](https://semver.org/spec/v2.0.0.html#is-v123-a-semantic-version) for your git tag (`v1.0.1` instead of `1.0.1`)
- Keep a git tag [based on MAJOR version](https://docs.github.com/en/actions/creating-actions/releasing-and-maintaining-actions#example-developer-process) up-to-date
  - You can also do the same for **MINOR** version
- Keep maximum 2 major versions in parallel to ease the maintenance
<!-- .element: class="list-fragment" -->

Notes:

##==##

<!-- .slide: class="with-code" -->

## Semantic Release

You can manage semantic versionning by a lot of tools or manually,
we recommand you [Semantic Release](https://github.com/semantic-release/semantic-release) toolchain which come with an Action.

**.releaserc**

```json
{
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/changelog",
    "@semantic-release/git",
    "@semantic-release/github"
  ]
}
```

Notes:


##==##

<!-- .slide: class="with-code" -->

## Semantic Release

**release-workflow.yaml**

```yaml [5-13]
- name: Checkout sources
  uses: actions/checkout@v7.0.1
  with:
    fetch-depth: 0
- name: Semantic Release
  uses: cycjimmy/semantic-release-action@v8.1.4
  with:
    semantic_version: 25.0.9
    extra_plugins: |
      @semantic-release/changelog@6.0.3
      @semantic-release/git@10.0.1
  env:
    GITHUB_TOKEN: ${{ github.token }}
```

A wrapper around that : [rlespinasse/release-that](https://github.com/rlespinasse/release-that)
<!-- .element: class="credits" -->

Notes:

The release job needs `contents: write` for tags/releases/commits and `issues: write`, `pull-requests: write` for semantic-release's issue/PR notifications. Do not grant `write-all`. The caller must allow these permissions too. Branch protections still apply; do not broaden credentials just to bypass them.

Pin semantic-release independently of the wrapper action: 25.0.9 supports Node 24.22.3, whereas semantic-release 26 requires Node >=26.13. The chosen plugin versions keep this example compatible. See the [25.0.9](https://github.com/semantic-release/semantic-release/releases/tag/v25.0.9) and [26.0.2](https://github.com/semantic-release/semantic-release/releases/tag/v26.0.2) releases (2026-08-05 and 2026-12-07).

##==##

<!-- .slide: class="with-code" -->

## JavaScript action

When action **generate dist files**, we need to take the produced files in account during the release.

**.releaserc**

```json [6]
{
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/changelog",
    ["@semantic-release/exec", {"prepareCmd": "git add dist"}],
    "@semantic-release/git",
    "@semantic-release/github"
  ]
}
```

Notes:


##==##

<!-- .slide: class="with-code" -->

## JavaScript action

**release-workflow.yaml**

```yaml [4-5|11]
- uses: actions/checkout@v7.0.1
  with:
    fetch-depth: 0
- run: npm install
- run: npm run prepare
- uses: cycjimmy/semantic-release-action@v8.1.4
  with:
    semantic_version: 25.0.9
    extra_plugins: |
      @semantic-release/changelog@6.0.3
      @semantic-release/exec@7.1.0
      @semantic-release/git@10.0.1
  env:
    GITHUB_TOKEN: ${{ github.token }}
```

Notes:

The build commands need their own Node setup; the executable solution uses `setup-node` with 24.22.3. The action runtime from `runs.using` is separate. Publish the generated JavaScript with all runtime dependencies bundled (also for TypeScript sources), and point `runs.main` at that file. Consumers do not run `npm install` in a downloaded action automatically. `npm install` is retained in the missing-lockfile labs; use `npm ci` where a matching lockfile is already provided.
