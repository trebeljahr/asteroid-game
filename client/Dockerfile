FROM mirror.gcr.io/library/node:24.24.0-bookworm-slim AS build
WORKDIR /app

RUN npm install -g pnpm@10.33.2

COPY client/package.json client/
COPY shared/package.json shared/
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./

RUN pnpm install --frozen-lockfile --filter @simple-asteroid-game/client...

COPY shared ./shared
COPY client ./client

RUN pnpm run build:client

FROM mirror.gcr.io/library/node:24.24.0-bookworm-slim AS runtime
WORKDIR /app

# `apt-get upgrade` takes today's Debian security fixes on every build,
# before the node base image is republished with them. This image never
# runs npm or npx, and the npm bundled in the base image carries its own
# dependencies, which a scanner reports and no app update fixes: removed.
RUN apt-get update \
  && apt-get upgrade -y \
  && apt-get install -y --no-install-recommends curl \
  && rm -rf /var/lib/apt/lists/* \
  && rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx

COPY --from=build /app/client/dist ./dist
COPY --from=build /app/client/server.mjs ./server.mjs
COPY --from=build /app/client/package*.json ./

ENV NODE_ENV=production
ENV PORT=80

USER node

EXPOSE 80

HEALTHCHECK --interval=2s --timeout=5s --start-period=15s --retries=5 \
  CMD node -e "fetch('http://127.0.0.1:' + (process.env.PORT || '80') + '/healthz').then(r => { if (!r.ok) process.exit(1); }).catch(() => process.exit(1))"

CMD ["node", "server.mjs"]
