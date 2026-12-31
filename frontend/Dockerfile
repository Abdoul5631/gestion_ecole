FROM node:20-alpine AS builder

WORKDIR /app

COPY frontend/materially-free-react-admin-template/package.json frontend/materially-free-react-admin-template/package-lock.json ./
RUN npm ci

COPY frontend/materially-free-react-admin-template/ ./

ENV VITE_API_URL=/api
ENV VITE_APP_BASE_URL=/

RUN npm run build

FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY deploy/nginx-monecole-docker.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
