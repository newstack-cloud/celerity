# MinIO no longer publishes images or binaries, and its repositories are archived. This
# builds the server and its client, unmodified, from their last source releases, for the
# local development and test stacks until they move to SeaweedFS.

# The image is tagged with MINIO_RELEASE. The commits are those the tags pointed to when
# this image was first built, so a tag moved upstream fails the build instead of changing
# what's published.
ARG MINIO_RELEASE=RELEASE.2025-10-15T17-29-55Z
ARG MINIO_COMMIT=9e49d5e7a648f00e26f2246f4dc28e6b07f8c84a
ARG MC_RELEASE=RELEASE.2025-08-13T08-35-41Z
ARG MC_COMMIT=7394ce0dd2a80935aded936b09fa12cbb3cb8096

# The -dev variant has git, which the clone and gen-ldflags need. Go cross-compiles for the
# target platform, so the final stage only copies files and needs no emulation.
FROM --platform=$BUILDPLATFORM dhi.io/golang:1.26-dev AS build

ARG MINIO_RELEASE
ARG MINIO_COMMIT
ARG MC_RELEASE
ARG MC_COMMIT
ARG TARGETOS
ARG TARGETARCH

WORKDIR /src
RUN git clone --quiet --depth 1 --branch "$MINIO_RELEASE" https://github.com/minio/minio.git minio && \
    test "$(git -C minio rev-parse HEAD)" = "$MINIO_COMMIT" && \
    git clone --quiet --depth 1 --branch "$MC_RELEASE" https://github.com/minio/mc.git mc && \
    test "$(git -C mc rev-parse HEAD)" = "$MC_COMMIT"

ENV CGO_ENABLED=0 GOTOOLCHAIN=local

# gen-ldflags stamps each release into its binary, as upstream's release builds did. The
# version must be RFC 3339, which both binaries parse, so the dashes in the tag's time
# become colons.
WORKDIR /src/minio
RUN version=$(echo "${MINIO_RELEASE#RELEASE.}" | sed -E 's/T([0-9]{2})-([0-9]{2})-([0-9]{2})Z$/T\1:\2:\3Z/') && \
    ldflags=$(MINIO_RELEASE=RELEASE go run buildscripts/gen-ldflags.go "$version") && \
    GOOS=$TARGETOS GOARCH=$TARGETARCH go build -tags kqueue -trimpath -ldflags "$ldflags" -o /out/minio

WORKDIR /src/mc
RUN version=$(echo "${MC_RELEASE#RELEASE.}" | sed -E 's/T([0-9]{2})-([0-9]{2})-([0-9]{2})Z$/T\1:\2:\3Z/') && \
    ldflags=$(MC_RELEASE=RELEASE go run buildscripts/gen-ldflags.go "$version") && \
    GOOS=$TARGETOS GOARCH=$TARGETARCH go build -tags kqueue -trimpath -ldflags "$ldflags" -o /out/mc

FROM dhi.io/debian-base:trixie

ARG MINIO_RELEASE
ARG MC_RELEASE

LABEL org.opencontainers.image.title="MinIO" \
      org.opencontainers.image.description="MinIO ${MINIO_RELEASE} and mc ${MC_RELEASE}, built unmodified from github.com/minio/minio and github.com/minio/mc for Celerity's local development and test stacks" \
      org.opencontainers.image.version="${MINIO_RELEASE}" \
      org.opencontainers.image.licenses="AGPL-3.0-or-later"

ENV MC_CONFIG_DIR=/tmp/.mc

COPY --from=build /out/minio /out/mc /usr/bin/
COPY --from=build /src/minio/LICENSE /src/minio/CREDITS /src/minio/NOTICE /licenses/minio/
COPY --from=build /src/mc/LICENSE /src/mc/CREDITS /src/mc/NOTICE /licenses/mc/

# Runs as root, as upstream's image did. Data that image wrote to a volume or mounted
# directory is owned by root, and a stack that wasn't taken down keeps its volume when
# the container is recreated on the new image, so a non-root server couldn't start on it.
# The base image has no passwd entry for root, so the user is given by ID.
# trivy:ignore:AVD-DS-0002
USER 0:0

EXPOSE 9000
VOLUME ["/data"]

# Upstream's entrypoint script put minio in front of the arguments unless they already
# started with it, so `server /data` works the same here but `minio server /data` doesn't.
ENTRYPOINT ["/usr/bin/minio"]
CMD ["server", "/data"]
