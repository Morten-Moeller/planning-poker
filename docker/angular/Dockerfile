FROM node:26 AS build
RUN npm install -g corepack@0.36.0 && corepack enable
WORKDIR /src/frontend
COPY frontend/package.json frontend/pnpm-lock.yaml frontend/pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile
COPY contracts /src/contracts
COPY frontend ./
RUN pnpm build

FROM nginx:1.31-alpine
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/frontend/dist/frontend/browser/ /usr/share/nginx/html/
EXPOSE 80
