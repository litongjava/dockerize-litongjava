FROM debian:stable-slim

RUN set -ex \
  && apt-get update \
  && apt-get install -y --no-install-recommends curl iproute2 procps unzip ca-certificates libfreetype6 fontconfig \
  && curl -O -L https://github.com/litongjava/oracle-jdk/releases/download/25.0.2/jdk-25_linux-x64_bin.tar.gz \
  && mkdir /usr/java \
  && tar -xf jdk-25_linux-x64_bin.tar.gz -C /usr/java \
  && rm -rf jdk-25_linux-x64_bin.tar.gz \
  && apt-get autoremove -y \
  && apt-get clean \
  && rm -rf /var/lib/apt/lists/*
  

ENV JAVA_HOME=/usr/java/jdk-25.0.2 \
    PATH=$PATH:/usr/java/jdk-25.0.2/bin