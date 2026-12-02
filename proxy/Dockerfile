FROM nginx:alpine

# Rimuove la configurazione predefinita e inserisce quella del progetto
RUN rm /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]