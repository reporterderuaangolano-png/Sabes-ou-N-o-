FROM node:22-alpine AS build
WORKDIR /app
COPY package.json ./
COPY src ./src
COPY scripts ./scripts
RUN node scripts/build.mjs

FROM nginx:1.27-alpine
COPY deploy/security.conf /etc/nginx/snippets/security.conf
COPY deploy/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/www /usr/share/nginx/html
EXPOSE 80
