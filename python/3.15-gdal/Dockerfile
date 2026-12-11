FROM ghcr.io/corenting/base-container-images/python:3.15@sha256:3c7e22741affd93785dbfb890b0c6819ba85859432177aed057504f597d799ea
USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
