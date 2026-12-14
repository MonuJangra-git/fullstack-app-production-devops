FROM node:22-bullseye AS builder
WORKDIR /app
RUN corepack enable
RUN useradd --system --create-home appuser
ENV BASE_PATH=/
ENV PORT=8082
COPY tsconfig.base.json ./
COPY pnpm-workspace.yaml ./
COPY package.json ./
COPY pnpm-lock.yaml ./
COPY artifacts/taskflow ./artifacts/taskflow
COPY lib ./lib
RUN chown -R appuser:appuser /app
USER appuser
RUN corepack prepare pnpm@10.12.4 --activate
RUN pnpm install --frozen-lockfile 
RUN pnpm --filter taskflow build
# these are added so that the vernurbilty of the build can be verified by checking the hash of the files in the dist folder
FROM nginx:alpine@sha256:7fc0fb4af7bf006aeb31aea88069976060f8f0a0a86b667126742cc17f4e31ae
RUN apk upgrade --no-cache
RUN rm -rf /usr/share/nginx/html/*
COPY --from=builder /app/artifacts/taskflow/dist /usr/share/nginx/html
COPY artifacts/taskflow/nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
# trivy verifed

