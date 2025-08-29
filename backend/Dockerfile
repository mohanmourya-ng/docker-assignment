# starting from node base image
FROM node:14-alpine AS builder

# chaging the working directory
WORKDIR /app

# copying package & yarn files and installing dependecies
COPY package.json .
COPY yarn.lock .
RUN yarn install


FROM node:14-alpine 

# Set environment to production
ENV NODE_ENV=production

WORKDIR /app 

COPY --from=builder /app/node_modules ./node_modules

# copying rest of the files
COPY . .

USER node

# starting the server
CMD [ "node", "index.js" ]