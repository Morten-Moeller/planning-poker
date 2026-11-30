FROM node:26 AS build
RUN npm install -g corepack@0.36.0 && corepack enable
WORKDIR /src/frontend-react
COPY frontend-react/package.json frontend-react/pnpm-lock.yaml frontend-react/pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile
COPY contracts /src/contracts
COPY frontend-react ./
RUN pnpm build

FROM nginx:1.31-alpine
COPY docker/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /src/frontend-react/dist/ /usr/share/nginx/html/
EXPOSE 80
