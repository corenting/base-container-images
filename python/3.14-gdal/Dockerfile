FROM ghcr.io/corenting/base-container-images/python:3.14@sha256:2245bb558350de029c008c6065e1d08f61f22c7bba0c01d3ddd7d76e574b6151

USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
