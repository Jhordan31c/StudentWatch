# 🐳 STUDENTWATCH FRONTEND DOCKERFILE (Development)

FROM node:18-alpine AS base

# Install pnpm
RUN npm install -g pnpm@8.10.0

# Set working directory
WORKDIR /app

# Copy pnpm files
COPY pnpm-lock.yaml* ./
COPY package.json ./

# Install dependencies
RUN pnpm install --frozen-lockfile

# Copy source code
COPY . .

# Expose port
EXPOSE 3000

# Development command
CMD ["pnpm", "dev", "--host", "0.0.0.0"]

# Production build stage
FROM base AS builder
RUN pnpm build

# Production serve stage
FROM nginx:alpine AS production
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]