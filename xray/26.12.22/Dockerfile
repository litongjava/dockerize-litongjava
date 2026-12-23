FROM alpine:latest AS download
ARG TARGETARCH
RUN set -eu; \
    case "$TARGETARCH" in \
        amd64) arch=64; sha256=70d9c5eaee8950b117c1a00ee118ae1e65d3bfd4217c7447a4b37b0cb9d7d34e ;; \
        arm64) arch=arm64-v8a; sha256=8285bb6947cd549abdee391ec022860bdf1230a410b4fc57bd2ecbedbe9c4bd6 ;; \
        *) echo "Unsupported architecture: $TARGETARCH" >&2; exit 1 ;; \
    esac; \
    wget -O /tmp/xray.zip "https://github.com/XTLS/Xray-core/releases/download/v26.12.22/Xray-linux-${arch}.zip"; \
    echo "$sha256  /tmp/xray.zip" | sha256sum -c -; \
    unzip -q /tmp/xray.zip -d /opt/xray; \
    chmod +x /opt/xray/xray

FROM alpine:latest
WORKDIR /opt/xray
COPY --from=download /opt/xray/ ./
COPY config.json ./
USER nobody
EXPOSE 10086/tcp
ENTRYPOINT ["/opt/xray/xray"]
CMD ["run", "-config", "/opt/xray/config.json"]
