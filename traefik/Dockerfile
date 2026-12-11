FROM traefik:v3.8.0@sha256:00c9734983e74ae35a1fc18eaee9e9da13f3dde95c4e45b3b8c3b60e0dbd2d17
LABEL org.opencontainers.image.title="ephemeral-idp edge (traefik)" \
      org.opencontainers.image.source="https://github.com/Nova20004/self-service" \
      org.opencontainers.image.licenses="MIT"
COPY traefik.yml /etc/traefik/traefik.yml
USER 65534:65534
EXPOSE 8081
# Not `traefik healthcheck`: re-executing the 160 MB binary every 5 s inside a
# 64 MB cgroup thrashes the page cache and starves the proxy itself.
HEALTHCHECK --interval=5s --timeout=3s --start-period=5s --retries=5 \
  CMD ["wget", "-q", "--spider", "http://127.0.0.1:8082/ping"]
