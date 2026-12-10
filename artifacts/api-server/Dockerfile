# ---------- BUILDER ----------
FROM node:22-bullseye AS builder
RUN useradd --system --create-home appuser
USER appuser
WORKDIR /app

RUN corepack enable && corepack prepare pnpm@10.12.4 --activate

COPY pnpm-workspace.yaml ./
COPY package.json ./
COPY pnpm-lock.yaml ./
COPY tsconfig.base.json ./
COPY artifacts ./artifacts
COPY lib ./lib

RUN pnpm install --frozen-lockfile
RUN pnpm --filter api-server build


# ---------- RUNTIME ----------
FROM node:22-bullseye
WORKDIR /app

COPY --from=builder /app/artifacts/api-server/dist ./artifacts/api-server/dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/artifacts/api-server/package.json ./package.json

EXPOSE 3000

CMD ["node", "--enable-source-maps", "artifacts/api-server/dist/index.mjs"]
