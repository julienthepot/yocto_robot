FROM ubuntu:24.04

RUN apt-get update \
  && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    git openssh-client build-essential gawk wget diffstat unzip texinfo gcc chrpath socat cpio \
    python3 python3-pip python3-pexpect python3-git python3-jinja2 python3-subunit \
    xz-utils debianutils iputils-ping libsdl1.2-dev xterm libegl1 \
    mesa-common-dev zstd liblz4-tool file locales libssl-dev \
    libacl1 libcrypt-dev python3-websockets make tmux vim \
  && locale-gen en_US.UTF-8 \
  && rm -rf /var/lib/apt/lists/*

ARG UNAME=worker
ARG UID=1000
ARG GID=1000
RUN if id -u ubuntu >/dev/null 2>&1; then userdel ubuntu; fi \
  && groupadd -g "$GID" -o "$UNAME" \
  && useradd -m -u "$UID" -g "$GID" -o -s /bin/bash "$UNAME"
USER $UNAME

ENV BUILD_FOLDER=/workspace/yocto_robot

WORKDIR ${BUILD_FOLDER}
