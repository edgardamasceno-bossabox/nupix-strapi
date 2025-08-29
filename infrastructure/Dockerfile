# Multi-stage build for optimized production image
# Stage 1: Build stage
FROM node:20-alpine AS build

WORKDIR /opt/

# Copy package files first for better layer caching
COPY package*.json ./

# Install dependencies including devDependencies for build
RUN npm ci --only=production && npm cache clean --force

# Copy source code
COPY . .

# Set environment variables for build
ENV NODE_ENV=production

# Build the admin panel for production
RUN npm run build

# Stage 2: Production stage
FROM node:20-alpine AS production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 strapi

WORKDIR /opt/app

# Copy package files
COPY package*.json ./

# Install only production dependencies
RUN npm ci --only=production && npm cache clean --force

# Copy built application from build stage
COPY --from=build --chown=strapi:nodejs /opt/ ./

# Set correct ownership
RUN chown -R strapi:nodejs /opt/app

# Switch to non-root user
USER strapi

# Expose port
EXPOSE 1337

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:1337/_health || exit 1

# Start the application
CMD ["npm", "run", "start"]