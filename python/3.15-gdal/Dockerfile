FROM ghcr.io/corenting/base-container-images/python:3.15@sha256:3df1c4186b04efc80d1913a9f048aa065cf18a7192feac7708f77700d042e8a7
USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
