# Etapa 1: Recursos
FROM node:20 AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

ARG API_HOST
ARG API_PORT
ARG API_BASE
ARG API_PROTOCOL

ENV VITE_API_HOST=$API_HOST
ENV VITE_API_PORT=$API_PORT
ENV VITE_API_BASE=$API_BASE
ENV VITE_API_PROTOCOL=$API_PROTOCOL

RUN npm run build

# Etapa 2: Imagen Nginx
FROM nginx:alpine

# Copiar archivos estáticos
COPY --from=build /app/dist /usr/share/nginx/html

# Copiar configuración personalizada de Nginx
COPY ./nginx.conf /etc/nginx/nginx.conf

# Exponer puertos HTTP y HTTPS
EXPOSE 80
EXPOSE 443

# Arrancar Nginx
CMD ["nginx", "-g", "daemon off;"]
