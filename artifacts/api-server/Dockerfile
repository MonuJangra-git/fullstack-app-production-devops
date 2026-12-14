# ---------- BUILDER ----------
FROM node:22-bookworm-slim AS builder
RUN corepack enable
RUN useradd --system --create-home appuser
USER appuser
WORKDIR /app

RUN corepack prepare pnpm@10.12.4 --activate

COPY --chown=appuser:appuser pnpm-workspace.yaml ./
COPY --chown=appuser:appuser package.json ./
COPY --chown=appuser:appuser pnpm-lock.yaml ./
COPY --chown=appuser:appuser tsconfig.base.json ./
COPY --chown=appuser:appuser artifacts ./artifacts
COPY --chown=appuser:appuser lib ./lib

RUN pnpm install --frozen-lockfile
RUN pnpm --filter api-server build


# ---------- RUNTIME ----------
FROM node:22-bookworm-slim
WORKDIR /app

RUN rm -f /usr/local/bin/npm /usr/local/bin/npx \
    && rm -rf /usr/local/lib/node_modules/npm

COPY --from=builder /app/artifacts/api-server/dist ./artifacts/api-server/dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/artifacts/api-server/package.json ./package.json

EXPOSE 3000

CMD ["node", "--enable-source-maps", "artifacts/api-server/dist/index.mjs"]
