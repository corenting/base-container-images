FROM debian:13@sha256:db311a288aef4e4e0a3c2c1de9a948150774c7a16ac449fc117c899faff8902c AS base

# renovate: depName=dumb-init
ARG DUMB_INIT_VERSION=1.2.5-3

# renovate: depName=ca-certificates
ARG CA_CERTIFICATES_VERSION=20250419+deb13u1

# Install dependencies and dumb-init
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates=${CA_CERTIFICATES_VERSION} dumb-init=${DUMB_INIT_VERSION} && rm -rf /var/lib/apt/lists/*

# Create a nonroot user and an /app directory for installation
RUN useradd --system --no-create-home nonroot && mkdir /app && chown -R nonroot:nonroot /app

USER nonroot

WORKDIR /app

ENTRYPOINT ["dumb-init", "--"]
