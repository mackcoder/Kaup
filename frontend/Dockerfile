# Compila o React:
FROM node:22-alpine@sha256:83d923b3c7447fd998cbada9d918d67f64efc7375a104f4ce681f0e8cd496400 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .

# O Vite congela estas variaveis no build. Sem elas o codigo cai no modo
# "mock" e a aplicacao nunca chama o backend.
ENV VITE_DATA_SOURCE=api
ENV VITE_API_BASE_URL=
RUN npm run build

FROM caddy:2-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0
COPY --from=build /app/dist /srv
COPY Caddyfile /etc/caddy/Caddyfile
