FROM ghcr.io/corenting/base-container-images/python:3.14@sha256:ac9bab1b9132375b6788f99cb99f9606a0fa4839713fa9e7fe72af8ac88081da

USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
