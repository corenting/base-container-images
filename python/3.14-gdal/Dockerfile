FROM ghcr.io/corenting/base-container-images/python:3.14@sha256:e25fcfebbc8b691dd1a2f0f3f686b1495ccc8dd7c91739b3a31e1b516b22a74b

USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
