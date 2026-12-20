# ---- Build stage ----
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci --omit=dev && npm cache clean --force

# ---- Production stage ----
FROM node:20-alpine AS production

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

RUN apk --no-cache upgrade && apk --no-cache add dumb-init=1.2.5-r3 \
  && rm -rf /usr/local/lib/node_modules/npm \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /opt/yarn* \
           /usr/local/bin/yarn* \
           /usr/local/bin/yarnpkg \
           /root/.npm

WORKDIR /app

COPY --from=build --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --chown=appuser:appgroup src/ ./src/

USER appuser

EXPOSE 5000

ENTRYPOINT ["dumb-init", "--"]
CMD ["node", "src/index.js"]


# # ---- Build stage ----
# FROM node:20-alpine AS build
# WORKDIR /app
# COPY package.json package-lock.json* ./
# RUN npm ci --only=production && npm cache clean --force

# # ---- Production stage ----
# FROM node:20-alpine AS production

# # Security: run as non-root user
# RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# # Security: remove unnecessary packages
# RUN apk --no-cache add dumb-init=1.2.5-r3

# WORKDIR /app

# # Copy only production dependencies from build stage
# COPY --from=build /app/node_modules ./node_modules
# COPY src/ ./src/

# # Security: own files by non-root user
# RUN chown -R appuser:appgroup /app

# USER appuser

# EXPOSE 5000

# # Security: use dumb-init for proper signal handling (PID 1 problem)
# ENTRYPOINT ["dumb-init", "--"]
# CMD ["node", "src/index.js"]
