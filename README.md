# build-and-publish

[![GitHub tag (latest by date)](https://img.shields.io/github/v/tag/actions-mn/build-and-publish)](https://github.com/actions-mn/build-and-publish/releases)
[![GitHub actions](https://github.com/actions-mn/build-and-publish/actions/workflows/test.yml/badge.svg)](https://github.com/actions-mn/build-and-publish/actions/workflows/test.yml)

Meta action to compile and publish pages in one step

> **Note**: This action uses ES2024 TypeScript-based actions (`actions-mn/cache@v1`, `actions-mn/setup@v1` and `actions-mn/site-gen@v1`) under the hood for improved performance and maintainability. All `actions-mn` actions share the moving `@v1` major tag.

By default, the action will try to compile/generate docs and upload them as a pages artifact for later deployment. If GitHub Pages are not enabled for a repo where this action is used it will just upload an artifact with the name `metanorma-build-artifact`. Check [action.yml](./action.yml) for more details.

- [Description](#description)
- [Prerequisites](#prerequisites)
- [Inputs](#inputs)
- [Outputs](#outputs)
- [Scenarios](#scenarios)
  * [Caching and setup on cache hits](#caching-and-setup-on-cache-hits)
  * [Destinations](#destinations)
  * [Simple, if `metanorma.yml` is in the root of the repository](#simple--if--metanormayml--is-in-the-root-of-the-repository)
  * [For `metanorma` installed with bundler](#for--metanorma--installed-with-bundler)
  * [For documentation in a non-root directory](#for-documentation-in-a-non-root-directory)
  * [Non-standard output directory](#non-standard-output-directory)
  * [Incremental site rebuilds](#incremental-site-rebuilds)
- [Complete examples](#complete-examples)
  * [Docker](#docker)
  * [Ubuntu](#ubuntu)
  * [Private flavors](#private-flavors)
  * [Private repository](#private-repository)
  * [PR previews](#pr-previews)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Prerequisites

1. Make sure that [GitHub Pages enabled in settings](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site#creating-your-site)
1. For Ruby, runtime and font setup you normally do not need a separate step: the action checks the site cache first and installs the Metanorma toolchain (`actions-mn/setup@v1`) only when site generation actually runs. Pre-install the toolchain yourself when you need non-default installation options:

    1. With GitHub Action
       ```yml
       ...
       - uses: actions-mn/setup@v1
         with:
           version: '1.19.6'
       ...
       ```
       The action detects an existing `metanorma` on `PATH` (`setup-metanorma: auto`, the default) and skips its own setup step.
    1. With Ruby
       ```yml
       ...
       - uses: ruby/setup-ruby@v1
         with:
           ruby-version: '3.1'
       - run: gem install metanorma-cli
       ...
       ```
       or with `Gemfile` (that contains `gem "metanorma-cli"`)
       ```yml
       ...
       - uses: ruby/setup-ruby@v1
         with:
           ruby-version: '3.1'
       - run: bundle install
       ...
       ```
       > NOTE: if metanorma-cli is installed with bundle install make sure to path use-bundler: true to the action
    1. With docker container:
       ```yml
       ...
       jobs:
         ...
         metanorma:
           runs-on: ubuntu-latest
           container:
             image: metanorma/metanorma:latest
           steps:
             ...
       ```
       The container already ships `metanorma`, so the action's automatic setup is skipped.


## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `token` | GitHub token (required for `destination: default`) | conditional | `''` |
| `source-path` | Directory containing `metanorma.yml` | no | `.` |
| `output-dir` | Output directory for generated site | no | `_site` |
| `config-file` | Metanorma configuration file name | no | `metanorma.yml` |
| `agree-to-terms` | Agree to third-party licensing terms | no | `''` |
| `install-fonts` | Install missing fonts | no | `true` |
| `continue-without-fonts` | Continue when fonts are missing | no | `true` |
| `use-bundler` | Run via bundler | no | `''` |
| `strict` | Enable strict mode | no | `''` |
| `progress` | Show progress | no | `''` |
| `destination` | Target: `default`, `gh-pages`, or `artifact` | no | `default` |
| `artifact-name` | Name of artifact to upload | no | `github-pages` |
| `cache-site-for-manifest` | Path to manifest for the site cache key. Relative paths resolve from the workspace, then from `source-path` | no | `''` |
| `cache-extra-input` | Extra directories affecting build (relative to `cache-site-for-manifest`) | no | `''` |
| `cache-toolchain-version` | Optional toolchain version mixed into the site cache key (`Gemfile` / `Gemfile.lock` are hashed automatically) | no | `''` |
| `changed-since` | Git ref for incremental site rebuilds (only applied when a previous site cache is restored) | no | `''` |
| `setup-metanorma` | Install the Metanorma toolchain after the cache decision: `auto` (only when `metanorma` is not on `PATH`), `true` (always), `false` (never) | no | `auto` |
| `metanorma-version` | Version of metanorma-cli to install when setup runs | no | `''` |
| `installation-method` | Installation method forwarded to `actions-mn/setup`: `auto`, `native`, or `gem` | no | `auto` |
| `gemfile` | Path to custom Gemfile forwarded to `actions-mn/setup` | no | `''` |
| `extra-flavors` | Space-separated extra flavor gems forwarded to `actions-mn/setup` | no | `''` |
| `github-packages-token` | Token for private flavor gems forwarded to `actions-mn/setup` | no | `''` |

## Outputs

| Output | Description |
|--------|-------------|
| `gh-pages-enabled` | Whether GitHub Pages is enabled for the repository (`true`/`false`) |
| `site-path` | Absolute path to the generated (or cache-restored) site directory |
| `config-used` | Path to the configuration file used |
| `metanorma-version` | Version of metanorma used for the build |
| `cache-hit` | Whether the exact site cache was restored (`true`/`false`) |
| `cache-key` | Exact site cache key computed for the current inputs |
| `cache-matched-key` | Site cache key restored (exact or previous), empty if none |

### Using Outputs

```yml
- name: Build and publish
  id: build
  uses: actions-mn/build-and-publish@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    agree-to-terms: true

- name: Log build info
  run: |
    echo "Site path: ${{ steps.build.outputs.site-path }}"
    echo "Metanorma version: ${{ steps.build.outputs.metanorma-version }}"
    echo "Cache hit: ${{ steps.build.outputs.cache-hit }}"
```


## Scenarios

### Caching and setup on cache hits

Caching is built into this action; you do not need a separate `actions-mn/cache` step. Set `cache-site-for-manifest` to enable site output caching:

1. `actions-mn/cache@v1` restores the system caches (fonts, relaton, metanorma home) and the site output. Site cache keys are scoped by runner OS, architecture and toolchain (`metanorma-site-cache-v2-{os}-{arch}[-{toolchain}]-{hash}`), and the hash covers the manifest, `metanorma.source.files`, `cache-extra-input`, and the `Gemfile` / `Gemfile.lock` next to the manifest or at the workspace root.
2. On an exact site cache hit, the action **skips both the Metanorma toolchain setup and `site-gen`**, so no Ruby/gem/font installation cost is paid. The cached site is uploaded as usual.
3. On a cache miss, the action runs `actions-mn/setup@v1` (unless `metanorma` is already on `PATH`, or `setup-metanorma: false`), then `site-gen`, and the cache action's post step saves the generated site output under the exact key. The post step runs only when the job succeeds, so a failed build never caches a partial site.

### Destinations

The action supports several destinations:
- `default` - Deploy GitHub Pages if possible (as `gh-pages` do) otherwise upload artifact (as `artifact` do)
  ```yml
  ...
  + uses: actions-mn/build-and-publish@v1
    with:
      token: ${{ secrets.GITHUB_TOKEN }}
      agree-to-terms: true
  ```
- `gh-pages` - Prepare pages artifact for `actions/deploy-pages` action, and fail if not possible
  ```yml
  ...
  + uses: actions-mn/build-and-publish@v1
    with:
      destination: gh-pages
      agree-to-terms: true
  ```
- `artifact` - Upload site artifact as zip archive
  ```yml
  ...
  + uses: actions-mn/build-and-publish@v1
    with:
      destination: artifact
      agree-to-terms: true
  ```

> *Important note*. In the case of `default` you must pass `token`, it's required to determine if the repository has GitHub Pages enabled

### Simple, if `metanorma.yml` is in the root of the repository

```yml
...
- uses: actions-mn/build-and-publish@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    agree-to-terms: true
    cache-site-for-manifest: metanorma.yml
```

### For `metanorma` installed with bundler

```yml
...
- uses: actions-mn/build-and-publish@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    agree-to-terms: true
    use-bundler: true
```

### For documentation in a non-root directory

```yml
...
- uses: actions-mn/build-and-publish@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    source-path: non-root-doc
    agree-to-terms: true
    cache-site-for-manifest: non-root-doc/metanorma.yml
```

`cache-site-for-manifest` is resolved from the workspace first and then from `source-path`, so `metanorma.yml` also works here. `cache-site-path` and the site cache are resolved relative to `source-path` automatically.

### Non-standard output directory

```yml
...
- uses: actions-mn/build-and-publish@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    agree-to-terms: true
    output-dir: my-output
```

### Incremental site rebuilds

When `cache-site-for-manifest` is set, the action restores the exact site cache
when the source hash matches and skips setup and site generation. When the
hash misses and a `changed-since` git ref is supplied, the action asks
`actions-mn/cache@v1` to restore the most recent previous site cache from the
same OS/architecture/toolchain scope (`restore-keys:
metanorma-site-cache-v2-{os}-{arch}-`) and passes `changed-since` to
`actions-mn/site-gen`, so `metanorma site generate --changed-since <ref>`
rebuilds only the documents changed since that ref while keeping the
unchanged HTML already present in the output directory. The new site is then
saved under the new exact cache key by the cache action's post step.

`changed-since` requires metanorma-cli >= 1.19.6 (via `actions-mn/site-gen@v1`
with `changed-since` support). The action falls back to a full build when
`changed-since` is empty, all-zero (e.g. `github.event.before` on a new branch),
malformed, unavailable in the checkout (shallow clones need `fetch-depth: 0`),
or when no previous site cache was restored.

```yml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0 # so the changed-since base commit is available

- uses: actions-mn/build-and-publish@v1
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    agree-to-terms: true
    cache-site-for-manifest: metanorma.yml
    changed-since: ${{ github.event.before }}
```

## Complete examples

### Docker

```yml
name: generate

on:
  push:
    branches: [ main ]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: metanorma/metanorma:latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Metanorma generate site
        uses: actions-mn/build-and-publish@v1
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          agree-to-terms: true
          cache-site-for-manifest: metanorma.yml

  deploy:
    if: ${{ github.ref == 'refs/heads/main' }}
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

### Ubuntu

```yml
name: generate

on:
  push:
    branches: [ main ]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest # windows-latest or macos-latest also can be here
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Metanorma generate site
        uses: actions-mn/build-and-publish@v1
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          agree-to-terms: true
          cache-site-for-manifest: metanorma.yml

  deploy:
    if: ${{ github.ref == 'refs/heads/main' }}
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

### Private flavors

```yaml
name: generate

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: metanorma/metanorma:latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Metanorma generate site
        uses: actions-mn/build-and-publish@v1
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          agree-to-terms: true
          cache-site-for-manifest: metanorma.yml
          extra-flavors: bsi
          github-packages-token: ${{ secrets.GITHUB_PAT_TOKEN }}
```

### Private repository

In the case of a private repository the GitHub Pages are disabled so in this case, it makes sense to set `destination: artifact`. And no `deploy` job required

```yaml
name: generate

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: metanorma/metanorma:latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Metanorma generate site
        uses: actions-mn/build-and-publish@v1
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          destination: artifact
          agree-to-terms: true
          cache-site-for-manifest: metanorma.yml
```

### PR previews 

It's also possible to deploy pages from PR for preview purposes.

For the complete example look at [`actions-mn/deploy-pages` repository](https://github.com/actions-mn/deploy-pages/blob/main/README.md#complete-example)
