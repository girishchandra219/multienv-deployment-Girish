# ---- Stage 1: build React app ----
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
ARG REACT_APP_DEV_API_URL
ARG REACT_APP_PROD_API_URL
ENV REACT_APP_DEV_API_URL=$REACT_APP_DEV_API_URL \
    REACT_APP_PROD_API_URL=$REACT_APP_PROD_API_URL
ENV DISABLE_ESLINT_PLUGIN=true
RUN npm run build

# ---- Stage 2: serve static build with Nginx ----
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 3000
CMD ["nginx", "-g", "daemon off;"]
