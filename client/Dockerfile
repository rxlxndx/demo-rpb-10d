# Etapa 1: Construcción de los recursos
FROM node:20 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .    

# /dist 
RUN npm run build
# Etapa 2: Construcción de la imagen
FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

#nginx -g 'daemon off;'
CMD ["nginx", "-g", "daemon off;"]