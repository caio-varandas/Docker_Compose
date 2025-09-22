#Imagem do base do node
FROM node:lts-alpine

#para qual diretorio
WORKDIR /usr/src/app

#copia os arquivos junto da definição das dependencias
COPY package*.json ./

#instalação das dependencias
RUN npm install

#copiar o restante do codigo
COPY . .

#expor a porta que o Vite usa
EXPOSE 5173

#comando para iniciar o server do desenvolvimento do Vite
#0 host 0.0.0.0 expoe a aplicação fora do container
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
