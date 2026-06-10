# action-publish-image

A GitHub Actions to build and publish a Docker image to a registry.

Includes SBOM generation, provenance attestation, and metadata tagging.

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
      uses: spice-labs-inc/action-publish-image@v1
      with:
        images: |
          ghcr.io/${{ github.repository }}
          docker.io/${{ github.repository }}
        attest_image: "ghcr.io/${{ github.repository }}"
        context: "target/build"
        dockerfile: "Dockerfile.staging"
```

## Inputs

| Name           | Type   | Required | Description                                                        |
| -------------- | ------ | -------- | ------------------------------------------------------------------ |
| `images`       | string | Yes      | Image name, including registry. Can be multiple on multiple lines. |
| `attest_image` | string | Yes      | The name of the image to attest, singular.                         |
| `context`      | string | No       | The path to the build context. Defaults to `.`.                    |
| `dockerfile`   | string | No       | The path to the Dockerfile. Defaults to `Dockerfile`.              |
| `build-args`   | string | No       | Build arguments to pass to Docker build, one per line.             |
| `cache-ref`    | string | No       | Registry ref for the buildx layer cache. Give each image a distinct ref when one repo builds several images, so their caches do not overwrite each other. Defaults to `ghcr.io/<repository>:buildcache`. |

## Outputs

| Name        | Description                                    |
| ----------- | ---------------------------------------------- |
| `image_tag` | SHA-based image tag (e.g. `sha-abc123`)        |
| `digest`    | Digest of the pushed image (e.g. `sha256:...`) |

## Features

- Multi-format Docker tags (semver, branch, SHA, PR)
- OCI metadata labels for traceability
- SBOM generation + provenance attestation
- Pulls and saves image to target/release/\*.oci.tar
