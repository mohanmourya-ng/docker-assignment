# Builder image for application
FROM node:16-alpine AS builder

WORKDIR /app 

# COPY package*.json ./

# ARG NEXT_PUBLIC_BASE_URL
# ENV NEXT_PUBLIC_BASE_URL=http://backend:5001

COPY . .

RUN npm install 

RUN npm run build

# production image to serve application
FROM node:16-alpine 

ENV NODE_ENV=production 

COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000

CMD ["node", "server.js"]