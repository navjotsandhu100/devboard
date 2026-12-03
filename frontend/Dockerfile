FROM node:22-alpine AS BUILDER
WORKDIR /app
COPY package.json package-lock.json .

RUN npm install --legacy-peer-deps
COPY . .
RUN npm run build
 
FROM nginx:alpine as RUNNER
COPY --from=BUILDER /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
