# syntax=docker/dockerfile:1
# Production image for this fork. Build context is the repository root:
#   docker build -f fork/Dockerfile .
# Target `runtime` (what CI publishes) holds the server and web app only. It has no Claude Code or Codex
# (Claude Code is proprietary, so it is never shared). Target `agents` adds them for an image you build
# yourself and run yourself, e.g. `docker build --target agents -f fork/Dockerfile .`.
ARG NODE_VERSION=26.15.1

# The full (non-slim) Node image has git, ssh, curl, python and a C compiler. T3 needs git at
# runtime for worktrees, and node-pty may need the compiler at install time.
FROM node:${NODE_VERSION}-bookworm AS build
ARG PNPM_VERSION=12.26.0
RUN npm install -g pnpm@${PNPM_VERSION}
WORKDIR /src
COPY . .
RUN pnpm install --frozen-lockfile \
 && pnpm exec vp run --filter t3 build \
 && pnpm --filter t3 deploy --prod /out

FROM node:${NODE_VERSION}-bookworm AS runtime
ARG VERSION=dev
ARG REVISION=unknown
ARG SOURCE_URL=
LABEL org.opencontainers.image.title="agent-console (unofficial fork of T3 Code)" \
      org.opencontainers.image.description="Unofficial fork of T3 Code, MIT-licensed source. Not affiliated with T3 Tools, Inc." \
      org.opencontainers.image.licenses="MIT" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${REVISION}" \
      org.opencontainers.image.source="${SOURCE_URL}"
COPY --from=build --chown=node:node /out /opt/t3
COPY --chmod=0755 <<'ENTRYPOINT_SH' /usr/local/bin/t3-entrypoint
#!/bin/sh
# Create a small demo repo on first start (set T3_DEMO_REPO=0 to skip), then run the T3 server.
set -eu
DEMO=/workspace/demo
if [ "${T3_DEMO_REPO:-1}" = 1 ] && [ ! -d "$DEMO/.git" ]; then
  mkdir -p "$DEMO"
  git -C "$DEMO" init -q -b main
  printf '# Demo project\n\nA throwaway repo for trying this app.\n' > "$DEMO/README.md"
  git -C "$DEMO" -c user.name="demo" -c user.email="demo@localhost" add README.md
  git -C "$DEMO" -c user.name="demo" -c user.email="demo@localhost" commit -q -m "Initial commit"
fi
exec node /opt/t3/dist/bin.mjs "$@"
ENTRYPOINT_SH
# The built-in "node" user (uid 1000) is not root, which T3's browser sandbox needs.
RUN mkdir -p /workspace && chown node:node /workspace
USER node
ENV HOME=/home/node \
    T3CODE_TELEMETRY_ENABLED=false \
    DO_NOT_TRACK=1
WORKDIR /workspace
EXPOSE 3773
HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD curl -fsS http://127.0.0.1:3773/api/auth/session >/dev/null || exit 1
# Run with `init: true` (see compose.yaml) so zombie agent processes get reaped.
ENTRYPOINT ["/usr/local/bin/t3-entrypoint"]
CMD ["serve", "--host", "0.0.0.0", "--port", "3773", "--base-dir", "/home/node/.t3", "/workspace/demo"]

FROM runtime AS agents
ARG CLAUDE_CODE_VERSION=2.1.357
ARG CODEX_VERSION=0.180.0
USER root
RUN npm install -g @anthropic-ai/claude-code@${CLAUDE_CODE_VERSION} @openai/codex@${CODEX_VERSION} \
 && npm cache clean --force
USER node
