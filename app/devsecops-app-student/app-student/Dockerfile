FROM node:22-alpine

#Atualiza pacotes do Alpine e substitui todas as cópias internas do cross-spawn (7.0.6 -> 7.1.0+)
#Agora vai apagar as versões antigas sem deicar resquícios para o Trivy n pegar de novo
RUN apk update && apk upgrade --no-cache \
    && npm install --prefix /tmp/fix cross-spawn@^7.1.0 --no-save \
    && for dir in $(find /usr/local/lib/node_modules -type d -name "cross-spawn"); do \
    rm -rf "$dir" && cp -r /tmp/fix/node_modules/cross-spawn "$dir"; \
    done \
    && rm -rf /tmp/fix

WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm install --omit=dev

COPY . .

#utilizador não root 
RUN chown -R node:node /app
USER node

EXPOSE 3000

CMD ["node", "src/server.js"]