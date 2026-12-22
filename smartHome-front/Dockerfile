# Angular 14 et le package-lock v1 du dépôt utilisent Node 14 / npm 6.
# Version historique conservée pour ce TP.
FROM node:14.21.3-bullseye-slim AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY . .
RUN npm run build -- --configuration production

FROM nginx:alpine
COPY --from=builder /app/dist/smart-home /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
