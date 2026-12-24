ARG NODE_VERSION
ARG NODE_DIGEST
FROM node:${NODE_VERSION}@${NODE_DIGEST}

RUN apk add --no-cache git

WORKDIR /app
RUN chown node:node /app
USER node
RUN mkdir -p /home/node/.cache

COPY --chown=node:node package.json package-lock.json ./
RUN npm ci

COPY --chown=node:node . .

CMD ["npx", "hardhat", "test"]
