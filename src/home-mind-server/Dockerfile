# Home Mind API - HA Bridge
FROM node:24-slim

WORKDIR /app

# Install curl for healthcheck, build tools for better-sqlite3,
# and uv for Python MCP servers (uvx auto-downloads packages like npx -y)
RUN apt-get update && apt-get install -y curl python3 make g++ && rm -rf /var/lib/apt/lists/* \
    && curl -LsSf https://astral.sh/uv/install.sh | env UV_INSTALL_DIR=/usr/local/bin sh

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source
COPY tsconfig.json ./
COPY src/ ./src/

# Build TypeScript
RUN npm install typescript && npm run build && rm -rf node_modules/.cache

# Clean up dev dependencies and source
RUN npm prune --production && rm -rf src/ tsconfig.json

# Expose port
EXPOSE 3100

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3100/api/health || exit 1

# nodeuser gets a real home dir so uvx (MCP servers) can create its cache
RUN addgroup --system --gid 1001 nodejs \
    && adduser --system --uid 1001 --ingroup nodejs --home /home/nodeuser nodeuser \
    && mkdir -p /home/nodeuser/.cache && chown -R nodeuser:nodejs /home/nodeuser
# Where the server records that the generated API token is in use. A volume
# mounted here takes this ownership, so the server can write it (an existing
# /data volume is root's).
RUN mkdir -p /state && chown nodeuser:nodejs /state
USER nodeuser

# Start server
CMD ["node", "dist/index.js"]
