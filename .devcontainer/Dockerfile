FROM ubuntu:22.04

# Avoid interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# Update and install Yocto Project host packages + Xilinx extras
RUN apt-get update && apt-get install -y \
    gawk wget git diffstat unzip texinfo gcc build-essential \
    chrpath socat cpio python3 python3-pip python3-pexpect \
    xz-utils debianutils iputils-ping python3-git python3-jinja2 \
    libegl1-mesa libsdl1.2-dev pygame-doc xterm python3-subunit \
    mesa-common-dev zstd lz4 libssl-dev file locales locales-all \
    sudo rsync bc libncurses5-dev tmux screen vim coreutils \
    cpio xz-utils debianutils iputils-ping \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# Yocto strictly requires an English UTF-8 locale
RUN locale-gen en_US.UTF-8
ENV LANG=en_US.UTF-8
ENV LANGUAGE=en_US:en
ENV LC_ALL=en_US.UTF-8

# Change default shell from dash to bash (Ubuntu default is dash, Yocto hates it)
RUN ln -sf bash /bin/sh

# Set up a non-root user for BitBake (it will fail if run as root)
ARG USERNAME=developer
ARG USER_UID=1000
ARG USER_GID=$USER_UID

RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME \
    && echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

# Switch to the non-root user
USER $USERNAME
WORKDIR /home/$USERNAME

CMD ["/bin/bash"]