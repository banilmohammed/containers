FROM ubuntu:24.04

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates \
    && curl -LO https://s3.amazonaws.com/mountpoint-s3-release/1.25.0/x86_64/mount-s3-1.25.0-x86_64.deb \
    && apt-get install -y --no-install-recommends ./mount-s3-1.25.0-x86_64.deb \
    && rm mount-s3-1.25.0-x86_64.deb \
    && rm -rf /var/lib/apt/lists/*

RUN apt-get update \
    && apt-get install -y --no-install-recommends unzip \
    && curl -LO https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip \
    && unzip -q awscli-exe-linux-x86_64.zip \
    && ./aws/install \
    && rm -rf awscli-exe-linux-x86_64.zip aws \
    && rm -rf /var/lib/apt/lists/*

CMD ["bash"]
