# slivar-rs (https://github.com/dmorais/Slivar-rs, a Rust port of slivar) for the
# Nextflow pipelines.
#
# What is in it:
#   - bcftools 1.20: the biocontainers image our pipelines already use.
#     The slivar modules pipe slivar into bcftools view and run bcftools index.
#   - the static Linux binary of a slivar-rs release, checked against its sha256. Installed
#     as slivar-rs, and as slivar: the name the pipeline modules call.
#   - the two MIT license files: slivar-rs, and the original slivar it was ported from.
#
# Build:          docker build slivar-rs -t ferlabcrsj/slivar-rs:dev
# Another release: change the 4 ARG values below (the version and the 3 sha256).
FROM quay.io/biocontainers/bcftools:1.20--h8b25389_0

ARG VERSION=0.3.0
ARG BINARY_SHA256=f8c9fb0dc6342ed4f05f445ba09a88bab91e7a65595b9904a56c5542dbc1d8c7
ARG LICENSE_SHA256=a9b198501759e54f5a67c2d3aa4bfdc82635bee2f11edccc0bc4d560f28d4159
ARG UPSTREAM_LICENSE_SHA256=883c50619d7f63d2b1818807d0a60fd29ae90f55fb77de0125fff8b9792a60e1

LABEL org.opencontainers.image.title="slivar-rs" \
      org.opencontainers.image.description="slivar-rs (a Rust port of slivar) with bcftools 1.20" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.source="https://github.com/dmorais/Slivar-rs" \
      org.opencontainers.image.licenses="MIT"

ADD --checksum=sha256:${BINARY_SHA256} --chmod=755 \
    https://github.com/dmorais/Slivar-rs/releases/download/v${VERSION}/slivar-rs-${VERSION}-x86_64-linux \
    /usr/local/bin/slivar-rs
ADD --checksum=sha256:${LICENSE_SHA256} --chmod=644 \
    https://raw.githubusercontent.com/dmorais/Slivar-rs/v${VERSION}/LICENSE \
    /usr/local/share/licenses/slivar-rs/LICENSE
ADD --checksum=sha256:${UPSTREAM_LICENSE_SHA256} --chmod=644 \
    https://raw.githubusercontent.com/dmorais/Slivar-rs/v${VERSION}/LICENSE-upstream-slivar \
    /usr/local/share/licenses/slivar-rs/LICENSE-upstream-slivar

# ADD --chmod=644 also gives the folders it creates mode 644: make them readable by any user.
RUN ln -s slivar-rs /usr/local/bin/slivar \
    && chmod -R a+rX /usr/local/share/licenses \
    && slivar --version
