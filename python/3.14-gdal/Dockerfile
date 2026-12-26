FROM ghcr.io/corenting/base-container-images/python:3.14@sha256:b750d48da053b764d3fc0952514f071610a54e763381bec775a292654f49af67

USER root

# Install GDAL
RUN apt-get update && apt-get install -y --no-install-recommends gdal-bin libgdal-dev && rm -rf /var/lib/apt/lists/*

USER nonroot
