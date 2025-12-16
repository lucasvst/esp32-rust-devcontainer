FROM espressif/idf-rust:esp32_latest

ARG DEBIAN_FRONTEND=noninteractive
USER root

# Install additional useful tools
RUN apt-get update && apt-get install -y \
    usbutils \
    udev \
    wget \
    procps \
    git \
    curl \
    nano \
    sudo \
    bash-completion \
    && rm -rf /var/lib/apt/lists/*

# Set standard environment variables
ENV LC_ALL=C.UTF-8
ENV LANG=C.UTF-8

# The 'esp' user is created by the base image, but we want to map it to the vscode user concept 
# or just ensure permissions are correct if we use the default 'esp' user.
# However, devcontainers usually prefer a 'vscode' user or root. 
# The base image sets up the environment for the 'esp' user. 
# Let's switch to root to perform permission setups and then rely on devcontainer.json's "remoteUser"
# or simply allow the default user to work. 
# Actually, the base image uses 'esp' as the default user. 
# We will create a 'vscode' user that matches the typical devcontainer experience, 
# BUT we need to make sure this user has access to the IDF and Rust tools.
# A simpler approach for this specialized image is to just use the 'esp' user provided by the image 
# and aliasing it or jsut using it directly. 
# Let's stick effectively to what the base image provides but add dialout.


# Ensure dialout group exists and add the default user (esp) to it
RUN groupadd -f dialout && usermod -a -G dialout esp

# If we want a specific 'vscode' user I'd have to copy all env vars. 
# It's safer to use the 'esp' user provided by the specialized image.
USER esp
