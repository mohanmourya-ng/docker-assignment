# Builder image for application
FROM node:16-alpine AS builder

WORKDIR /app 

COPY . .

RUN yarn install

RUN yarn build && yarn export

# Production stage (Nginx)
FROM nginx:1.21.0-alpine

RUN rm -rf /usr/share/nginx/html/*
COPY --from=builder /app/out /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]