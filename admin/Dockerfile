# syntax=docker/dockerfile:1

FROM node:26.15.1-alpine AS builder
WORKDIR /app

RUN apk add --no-cache libc6-compat
RUN rm -f /usr/local/bin/yarn /usr/local/bin/yarnpkg && \
    npm install -g corepack@latest && \
    corepack enable && \
    corepack prepare yarn@4.19.0 --activate

ENV YARN_NODE_LINKER=node-modules
ENV YARN_ENABLE_SCRIPTS=1
ENV YARN_ENABLE_IMMUTABLE_INSTALLS=false
ENV NEXT_TELEMETRY_DISABLED=1

COPY package.json yarn.lock .yarnrc.yml ./
COPY .yarn ./.yarn
COPY admin ./admin
COPY backend/package.json ./backend/
COPY frontend/package.json ./frontend/
RUN yarn workspaces focus admin

ARG NEXT_PUBLIC_API_URL
ARG NEXT_PUBLIC_WS_URL
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_WS_URL=$NEXT_PUBLIC_WS_URL

WORKDIR /app/admin
RUN ./node_modules/.bin/next build \
 || ../node_modules/.bin/next build \
 || npx --no-install next build

FROM node:26.15.1-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs && adduser --system --uid 1001 nextjs

COPY --from=builder /app/admin/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/admin/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/admin/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME=0.0.0.0
CMD ["node", "server.js"]
