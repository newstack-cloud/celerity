# MinIO image

MinIO no longer publishes images or binaries, and its repositories are archived. This image
builds the MinIO server and its `mc` client, unmodified, from their last source releases, for
local buckets in `celerity dev` and for the CLI and local-events test stacks. It is published as
`ghcr.io/newstack-cloud/celerity-minio`, tagged with the MinIO release.

It is meant to be temporary: local development is due to move to SeaweedFS.

## Differences from upstream's image

- It runs `minio` directly rather than through upstream's entrypoint script, so the command is
  `server /data`, not `minio server /data`.
- It leaves out upstream's `curl` and the `*_FILE` variables for Docker secrets.
- It is built with the Go toolchain in `dhi.io/golang`, not the one the upstream releases name.

## Building locally

```bash
docker buildx build --load -t ghcr.io/newstack-cloud/celerity-minio:<release> images/minio
```

The base images are on `dhi.io`, which needs `docker login dhi.io`.

## Publishing

Dispatch the "Celerity MinIO Image Release" workflow from `main`. It builds for amd64 and arm64,
signs and attests it, then scans each architecture (reporting only, as MinIO's vulnerabilities
have no fix). It refuses to replace a release that is already published unless dispatched with
`replace`, which is how a base image update reaches the published image. It also stops when it
can't tell whether the release is published, which includes the first publish, before the
package exists: dispatch that one with `replace`.

The package must be public for `celerity dev` users to pull it. After the first publish, check
its visibility in the organisation's package settings.

## Changing the release

MinIO and mc no longer release, so the releases and commits in the Dockerfile shouldn't need to
change. If they do, set both the release and the commit it points to: the build fails when a
tag no longer points to its commit.
