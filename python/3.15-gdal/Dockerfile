FROM ghcr.io/corenting/base-container-images/python:3.15@sha256:3a3c061e38eeacc3e45bba50a0bf23502325a923e4533e146ad73b08167c689b
USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
