FROM node:24-slim

WORKDIR /usr/src/app

COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile
COPY public public
COPY index.js .

EXPOSE 3000

CMD yarn start