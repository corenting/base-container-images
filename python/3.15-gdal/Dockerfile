FROM ghcr.io/corenting/base-container-images/python:3.15@sha256:fbffd82c7bc367f273f76c90ac13b0df7d33b3441cf254838b20fe5e3e56e3a6
USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
