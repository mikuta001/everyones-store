FROM node:24-bookworm-slim

WORKDIR /app
RUN chown node:node /app
USER node

COPY package.json package-lock.json ./
COPY --chown=node:node frontend/package.json ./frontend/
COPY --chown=node:node backend/package.json ./backend/
RUN --mount=type=cache,target=/home/node/.npm,uid=1000,gid=1000 \
    npm ci --workspace=backend --no-audit --no-fund

COPY --chown=node:node backend/ ./backend/
WORKDIR /app/backend

EXPOSE 3001
CMD ["npm", "run", "start:dev", "--", "--no-shell"]
