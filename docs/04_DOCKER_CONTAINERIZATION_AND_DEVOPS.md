# Bhoovarah Impex Pvt Ltd — Docker Containerization & DevOps Architecture

**Document Reference:** `BHOOVARAH-DEVOPS-004`  
**Container Engine:** Docker Engine 24.0+ & Docker Compose v2  
**Target Architecture:** Multi-platform (`linux/amd64`, `linux/arm64`)  
**Base Image:** `node:20-alpine`  
**Version:** 1.0.0  

---

## 1. Containerization Strategy & Architecture

To achieve zero-dependency deployment, rapid rollback, and strict environment parity between local development and cloud servers, the entire platform is packaged as an optimized, multi-stage Docker container.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Multi-Stage Docker Pipeline                     │
├─────────────────────┬─────────────────────┬────────────────────────────┤
│   Stage 1: deps     │  Stage 2: builder   │      Stage 3: runner       │
│  node:20-alpine     │   node:20-alpine    │       node:20-alpine       │
│                     │                     │                            │
│ • package.json      │ • Source code       │ • Non-root 'nextjs' user   │
│ • package-lock.json │ • TypeScript build  │ • Standalone output only   │
│ • npm ci (cache)    │ • Next.js standalone│ • Static public assets     │
│                     │   optimization      │ • Sub-150MB total size     │
└─────────────────────┴─────────────────────┴────────────────────────────┘
```

---

## 2. Multi-Stage Dockerfile Specification

```dockerfile
# ==========================================
# Stage 1: Dependency Installation
# ==========================================
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

# Copy dependency manifests
COPY package.json package-lock.json* ./
RUN npm ci

# ==========================================
# Stage 2: Application Build
# ==========================================
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Environment variables for build phase
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production

# Compile Prisma client (if applicable) and Next.js standalone app
RUN npx prisma generate || true
RUN npm run build

# ==========================================
# Stage 3: Production Runner Image
# ==========================================
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

# Install curl for healthcheck
RUN apk add --no-cache curl

# Create unprivileged system user
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy standalone build and public assets
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

# Native Docker Healthcheck
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:3000/api/health || exit 1

CMD ["node", "server.js"]
```

---

## 3. Docker Compose Orchestration

### 3.1 Production Deployment (`docker-compose.yml`)

```yaml
version: '3.8'

services:
  bhoovarah-portal:
    build:
      context: .
      dockerfile: docker/Dockerfile
      target: runner
    container_name: bhoovarah_portal_app
    restart: always
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - PORT=3000
      - HOSTNAME=0.0.0.0
      - NEXT_PUBLIC_SITE_URL=https://bhoovarahimpex.com
      - NEXT_PUBLIC_WHATSAPP_NUMBER=919876543210
      - SMTP_HOST=${SMTP_HOST}
      - SMTP_PORT=${SMTP_PORT}
      - SMTP_USER=${SMTP_USER}
      - SMTP_PASS=${SMTP_PASS}
      - SMTP_FROM=sales@bhoovarahimpex.com
      - MANAGEMENT_EMAIL=directors@bhoovarahimpex.com
    volumes:
      - bhoovarah_data:/app/data
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/api/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 15s
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "5"
    networks:
      - bhoovarah-network

volumes:
  bhoovarah_data:
    driver: local

networks:
  bhoovarah-network:
    driver: bridge
```

### 3.2 Development Mode (`docker-compose.dev.yml`)

```yaml
version: '3.8'

services:
  bhoovarah-dev:
    build:
      context: .
      dockerfile: docker/Dockerfile.dev
    container_name: bhoovarah_portal_dev
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
      - /app/.next
    environment:
      - NODE_ENV=development
      - PORT=3000
      - CHOKIDAR_USEPOLLING=true
    command: npm run dev
```

---

## 4. Reverse Proxy & SSL Configuration (Nginx Reference)

For production deployment on Virtual Private Servers (VPS) or cloud instances (AWS EC2, DigitalOcean, Hetzner):

```nginx
server {
    listen 80;
    server_name bhoovarahimpex.com www.bhoovarahimpex.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name bhoovarahimpex.com www.bhoovarahimpex.com;

    ssl_certificate /etc/letsencrypt/live/bhoovarahimpex.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/bhoovarahimpex.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # Gzip Compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

---

## 5. Operations & Runbook Commands

| Operational Task | Command |
|---|---|
| **Build Production Image** | `docker compose build` |
| **Start Services Detached** | `docker compose up -d` |
| **View Live Container Logs** | `docker compose logs -f --tail=100 bhoovarah-portal` |
| **Inspect Health Status** | `docker inspect --format='{{json .State.Health}}' bhoovarah_portal_app` |
| **Restart Application** | `docker compose restart bhoovarah-portal` |
| **Stop All Services** | `docker compose down` |
| **Run Security Scan** | `docker scan bhoovarah-portal:latest` |
