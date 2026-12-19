FROM node:22-alpine

WORKDIR /app

RUN apk add --no-cache git

RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git

WORKDIR /app/SomeBankingApp/frontend

RUN npm ci

EXPOSE 4200

CMD ["npx", "ng", "serve", "--host", "0.0.0.0", "--port", "4200"]