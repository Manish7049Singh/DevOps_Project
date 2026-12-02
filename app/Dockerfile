FROM node:26.13.1-slim

WORKDIR /app

# Copy dependency manifests first so dependency installation is cached.
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# Copy application code last because it changes most often.
COPY --chown=node:node src ./src

ENV NODE_ENV=production
ENV PORT=3000

EXPOSE 3000

USER node

CMD ["node", "src/server.js"]
