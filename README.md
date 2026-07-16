# action-publish-image

A GitHub Actions composite action to build, tag, and publish a Docker image to
a container registry (GHCR by default).

> **v2 is a breaking change.** The v2 API is entirely different from v1. Repos
> still using `images` / `attest_image` should stay on
> `spice-labs-inc/action-publish-image@v1` until they migrate.

---

## Repository

**Visibility:** Internal
**Access:** Usable by repositories in the `spice-labs-inc` organization

---

## Usage

```yaml
jobs:
  publish:
    steps:
      - uses: spice-labs-inc/action-publish-image@v2
        with:
          image: ghcr.io/${{ github.repository }}
          target: fennel
          tags: |
            ghcr.io/${{ github.repository }}:pr-${{ github.event.number }}
          build-contexts: |
            deps-release=docker-image://ghcr.io/${{ github.repository }}/cache:deps-release-${{ github.sha }}
          git-sha: ${{ github.sha }}
          registry-password: ${{ github.token }}
```

## Inputs

| Name                 | Type   | Required | Default       | Description                                                        |
| -------------------- | ------ | -------- | ------------- | ------------------------------------------------------------------ |
| `image`              | string | Yes      |               | Full image name including registry (e.g. `ghcr.io/org/repo`).      |
| `tags`               | string | Yes      |               | Newline-separated list of tags to apply and push.                  |
| `registry-password`  | string | Yes      |               | Registry password or token.                                        |
| `dockerfile`         | string | No       | `Dockerfile`  | Path to the Dockerfile.                                            |
| `push`               | string | No       | `true`        | Whether to push the built image.                                   |
| `git-sha`            | string | No       | `github.sha`  | Git SHA passed as the `GIT_SHA` build arg.                         |
| `target`             | string | No       | `""`          | Docker build target stage name.                                    |
| `build-contexts`     | string | No       | `""`          | Additional build contexts (newline-separated `name=value`).        |
| `build-args`         | string | No       | `""`          | Additional build arguments (newline-separated `name=value`).       |
| `registry`           | string | No       | `ghcr.io`     | Registry hostname.                                                 |
| `registry-username`  | string | No       | `github.actor`| Registry username (defaults to `github.actor` when empty).         |
| `attest`             | string | No       | `true`        | Generate provenance attestation for the pushed image.              |

## Outputs

| Name     | Description                                    |
| -------- | ---------------------------------------------- |
| `digest` | Digest of the pushed image (e.g. `sha256:...`) |

## Features

- Builds and pushes via `docker/build-push-action@v7`
- Registry login with configurable username/password
- OCI metadata labels via `docker/metadata-action@v6`
- Per-image, date-partitioned registry cache (`cache-YYYY`, `cache-YYYYMM`, `cache-YYYYMMDD`) — distinct images get distinct cache refs automatically
- Optional build target stage and extra build contexts (e.g. prebuilt deps images)
- Provenance attestation via `actions/attest-build-provenance@v4` (opt-out via `attest: false`)
- Exposes the pushed image `digest` as an output
- Stamps `org.opencontainers.image.revision` with the durable PR head SHA (`github.event.pull_request.head.sha`, falling back to `github.sha`) so release tooling can match an image to a release commit

## Migrating from v1

v1 took `images` (multi-line) and `attest_image`, generated SBOM, and produced
`image_tag`/`digest` outputs. v2 takes a single `image` plus explicit `tags`,
attests the single `image` by default (no separate `attest_image` needed), and
exposes only `digest` (no `image_tag`). Callers migrating to v2 must drop
`attest_image`, supply `tags` and `registry-password` explicitly, and read the
SHA tag from their own `tags` input rather than `image_tag`. v2 does not
generate an SBOM. v2 also drops the v1 `cache-ref` input: caches are keyed on
`image`, so distinct images are already isolated.
