# debos-build-action

A composite GitHub Action that builds a custom Debian image from a
[debos](https://github.com/go-debos/debos) recipe, running the container
image published directly by upstream go-debos/debos
(`ghcr.io/go-debos/debos`) — no third-party mirror, no reimplementation.

This is the single build-logic source of truth: any org's thin recipe repo
calls `uses: awesome-debian/debos-build-action@main` instead of copy-pasting a
`docker run` block. Fix or improve the build here, every consumer picks it
up.

## Usage

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - uses: awesome-debian/debos-build-action@main
        with:
          recipe: recipe.yaml
          architecture: amd64
          suite: trixie
          hostname: my-image
          username: admin
          ssh-public-key: ${{ secrets.IMAGE_SSH_PUBLIC_KEY }}

      - uses: actions/upload-artifact@v7
        with:
          name: custom-image
          path: |
            *.tar.gz
            *.img
```

See [`awesome-debian/debos-custom-os`](https://github.com/awesome-debian/debos-custom-os)
for a full working repo built on top of this action.

## Inputs

| Input | Default | Description |
|---|---|---|
| `recipe` | `recipe.yaml` | Path to the debos recipe |
| `architecture` | `amd64` | Passed as the `architecture` template var |
| `suite` | `trixie` | Passed as the `suite` template var |
| `hostname` | `debian-custom` | Passed as the `hostname` template var |
| `username` | `admin` | Passed as the `username` template var |
| `ssh-public-key` | _(empty)_ | Written to `overlays/ssh-key/authorized_keys` next to the recipe; skipped if empty |
| `extra-template-vars` | _(empty)_ | Extra `-t KEY:VALUE` vars, one per line |
| `debos-image` | `ghcr.io/go-debos/debos:main` | Pin to a release tag for reproducible builds |
| `smoke-test` | `true` | Extract the built tarball and verify hostname/user/SSH key actually landed, instead of trusting a green build |
| `smoke-test-glob` | `*.tar.gz` | Glob (relative to the recipe's directory) matching the built tarball |

Requires a KVM-capable runner (standard `ubuntu-latest` GitHub-hosted
runners have `/dev/kvm`) and `--privileged` docker, both handled internally.

## Why not just call `docker run` inline?

Every consumer of this repo used to inline the same `docker run` block.
This action pulls that out once, following the pattern
[latest-debs](https://latest-debs.github.io) uses for its ~40 per-package
repos: one shared composite action holds the build logic, thin repos just
declare *what* to build.
