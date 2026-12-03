FROM node:22-alpine 
#correção: versão atualizada do node, antes estava na versão 14 (trivy)

#correção: Atualiza pacotes do Alpine e substitui todas as cópias internas do cross-spawn (7.0.6 -> 7.1.0+)
#Agora vai apagar as versões antigas sem deicar resquícios para o Trivy n pegar de novo
RUN apk update && apk upgrade --no-cache \
    && npm install --prefix /tmp/fix cross-spawn@^7.1.0 --no-save \
    && for dir in $(find /usr/local/lib/node_modules -type d -name "cross-spawn"); do \
    rm -rf "$dir" && cp -r /tmp/fix/node_modules/cross-spawn "$dir"; \
    done \
    && rm -rf /tmp/fix

WORKDIR /app
#vai colocar as coisas daqui para baixo na pasta /app para n rodar junto com pastas linux
#vai colocar as coisas daqui para baixo na pasta /app para n rodar junto com pastas linux

COPY package.json package-lock.json* ./
RUN npm install --omit=dev

COPY . .

#coreção: utilizador não root para previnir possiveis invasores super usuarios (semgrep)
RUN chown -R node:node /app
USER node

EXPOSE 3000
#comunicação com a porta da API

CMD ["node", "src/server.js"]