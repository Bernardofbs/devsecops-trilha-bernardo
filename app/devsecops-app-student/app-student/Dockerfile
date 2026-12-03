FROM node:22-alpine

#atualiza pacotes do Alpine e corrige o cross-spawn (CVE achada pelo Trivy na commit do bloco4)
RUN apk update && apk upgrade --no-cache \
    && npm install --prefix /usr/local/lib/node_modules/npm cross-spawn@^7.1.0 --no-save

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm install --omit=dev \
    && if [ -d "node_modules/cross-spawn" ]; then npm install cross-spawn@^7.1.0 --no-save --omit=dev; fi

COPY . .

#utilizador não root 
RUN chown -R node:node /app
USER node

EXPOSE 3000

CMD ["node", "src/server.js"]