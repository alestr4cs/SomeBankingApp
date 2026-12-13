FROM node:22-alpine AS build
WORKDIR /tmp/repo
RUN apk add --no-cache git
RUN git clone --depth 1 -b develop https://github.com/mmenapace/SomeBankingApp.git .
WORKDIR /tmp/repo/frontend
RUN npm ci
RUN npm run build

FROM nginx:alpine
COPY --from=build /tmp/repo/frontend/dist/SomeBankingFrontend/browser/ /usr/share/nginx/html/
EXPOSE 80
