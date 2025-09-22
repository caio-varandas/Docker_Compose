FROM nginx:alpine

#Remove a configuração padrao do nginx
RUN rm /etc/nginx/conf.d/default.conf

#Copia o arquivo e configura a personalização do container

COPY nginx.conf /etc/nginx/conf.d
