# Compila o React:
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .

# O Vite congela estas variaveis no build. Sem elas o codigo cai no modo
# "mock" e a aplicacao nunca chama o backend.
ENV VITE_DATA_SOURCE=api
ENV VITE_API_BASE_URL=
RUN npm run build

FROM caddy:2-alpine
COPY --from=build /app/dist /srv
COPY Caddyfile /etc/caddy/Caddyfile
