FROM node:24-bookworm-slim

WORKDIR /app
RUN chown node:node /app
USER node

COPY package.json package-lock.json ./
COPY --chown=node:node frontend/package.json ./frontend/
COPY --chown=node:node backend/package.json ./backend/
RUN --mount=type=cache,target=/home/node/.npm,uid=1000,gid=1000 \
    npm ci --workspace=frontend --no-audit --no-fund

COPY --chown=node:node frontend/ ./frontend/
WORKDIR /app/frontend

EXPOSE 3000
CMD ["npm", "run", "dev"]
