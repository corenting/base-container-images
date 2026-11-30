FROM ghcr.io/corenting/base-container-images/python:3.14@sha256:ee40dd2048fe7ba43e0de5dbabea6dcb1631387a285bae2d58d096751e36298f

USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
