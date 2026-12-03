# Optional: the MCP server as a non-root container. The primary deploy is deploy/alpine/ (OpenRC).
#   docker build -f deploy/docker/Dockerfile -t mcp-server-batocera .
#   docker run --rm mcp-server-batocera --version
#   docker run -d --name batocera -p 127.0.0.1:8717:8717 -v batocera-data:/data -e BATOCERA_URL=http://<cabinet ip>:1234 \
#     -e MCP_HTTP_BIND=0.0.0.0 -e CF_ACCESS_TEAM_DOMAIN=... -e CF_ACCESS_AUD=... mcp-server-batocera
# Binding 0.0.0.0 inside the container requires the Cloudflare Access settings (remote.py refuses otherwise).
# The container needs TCP 1234 (EmulationStation) and UDP 55355 (RetroArch) to the cabinet, which must allow
# other machines (Enable public web access). Nothing is discovered, so the default bridge network is enough.
FROM python:3.12-alpine AS builder
RUN apk add --no-cache build-base linux-headers
WORKDIR /build
COPY . .
RUN pip wheel --no-cache-dir --wheel-dir=/wheels .

FROM python:3.12-alpine
RUN addgroup -S mcp && adduser -S -G mcp -u 10001 mcp \
    && mkdir /data && chown mcp:mcp /data
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/*.whl && rm -rf /wheels
USER 10001
WORKDIR /home/mcp
# Optional config.json (the same settings as the environment, which wins). The server only reads it.
ENV BATOCERA_CONFIG_DIR=/data
VOLUME /data
EXPOSE 8717
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1:8717/healthz || exit 1
ENTRYPOINT ["mcp-server-batocera"]
CMD ["serve", "--http"]
