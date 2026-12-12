FROM node:22-alpine AS builder

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --legacy-peer-deps

COPY . .
RUN npm run generate

FROM nginx:1.30-alpine

# Pull Alpine security fixes the upstream image has not been rebuilt with yet.
RUN apk upgrade --no-cache

COPY --from=builder /app/.output/public /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
