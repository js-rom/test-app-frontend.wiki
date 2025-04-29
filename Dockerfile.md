# Creación del Entorno de producción

## 📦 ¿Qué es un Dockerfile?

Es un archivo de texto que describe cómo construir una imagen. Docker lee este archivo y ejecuta cada instrucción para armar un entorno autocontenible.

## 🎯 ¿Para qué se utiliza?

- Construir una imagen Docker propia para tu aplicación.
- Empaquetar todo lo necesario para que tu app se ejecute igual en cualquier entorno.
- Automatizar la creación de entornos listos para producción o pruebas.

## Creacción del archivo dockerfile

Añadimos en la raiz del proyecto Angular un dockerfile con el siguiete contenido:

```dockerfile
# Etapa de construcción
FROM node:22.13.1-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build-prod

# Etapa de runtime con un servidor ligero (Nginx)
FROM nginx:stable-alpine
WORKDIR /usr/share/nginx/html
COPY --from=build /app/dist/betca-tpv-angular/browser/ ./
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```
### Etapa de construcción

Donde:

```dockerfile

FROM node:22.13.1-alpine AS build

```
**Explicación:**
Inicia una etapa de construcción (build) basada en una imagen ligera de Node.js (node:22.13.1-alpine). Esta imagen es ideal para construir aplicaciones Angular porque contiene Node.js y npm, y es liviana por estar basada en Alpine Linux.

```dockerfile

WORKDIR /app

```

**Explicación:**
Establece el directorio de trabajo dentro del contenedor en /app. Todos los comandos posteriores se ejecutarán desde esta ruta. Es donde se instalarán dependencias y se construirá la aplicación Angular.

```dockerfile

COPY package.json package-lock.json ./

```

**Explicación:**
Copia los archivos package.json y package-lock.json al contenedor. Esto permite instalar solo las dependencias sin copiar todo el código fuente todavía, aprovechando el caching de Docker para evitar reinstalar paquetes si no han cambiado.

```dockerfile

RUN npm ci

```
**Explicación:**
Ejecuta npm ci (clean install), que instala exactamente las dependencias listadas en package-lock.json. Es más rápido y confiable que npm install para entornos de construcción, y garantiza una instalación reproducible.

```dockerfile

COPY . .

```

**Explicación:**
Copia el resto de los archivos del proyecto Angular al contenedor. Esto incluye el código fuente (src/), configuración de Angular (angular.json, tsconfig.json, etc.) y otros recursos.

```dockerfile

RUN npm run build-prod

```
**Explicación:**
Ejecuta el script build-prod definido en el package.json, que normalmente lanza ng build --configuration production. Esto compila el proyecto Angular en modo producción, generando los archivos estáticos optimizados dentro del directorio dist/.

### Etapa de construcción

Esta segunda etapa del Dockerfile toma los archivos ya compilados de Angular y los sirve como contenido estático usando Nginx, ideal para producción.

donde:

```dockerfile

FROM nginx:stable-alpine

```

**Explicación:**
Usa la imagen oficial de Nginx basada en Alpine Linux (ligera y rápida). Es ideal para servir aplicaciones Angular, ya que solo se necesitan archivos estáticos (HTML, CSS, JS) y no se requiere un servidor Node.js en producción.

```dockerfile

WORKDIR /usr/share/nginx/html

```

**Explicación:**
Establece el directorio de trabajo en la carpeta por defecto donde Nginx busca los archivos que va a servir. Esta es la ubicación estándar para los archivos públicos en Nginx.

```dockerfile

COPY --from=build /app/dist/betca-tpv-angular/browser/ ./

```

**Explicación:**
Copia los archivos compilados de Angular desde la etapa de construcción (build) al directorio de Nginx.

- /app/dist/betca-tpv-angular/browser/ es donde Angular genera los archivos estáticos tras el ng build.

- ./ indica que esos archivos se copian al WORKDIR, es decir, /usr/share/nginx/html.

Esto permite que Nginx sirva la aplicación Angular como un sitio web estático.

```dockerfile

EXPOSE 80

```

**Explicación:**
Declara que el contenedor escuchará en el puerto 80, el puerto estándar HTTP, aunque esto no abre el puerto por sí solo (eso lo hace el motor Docker con la opción -p o --publish).

```dockerfile

CMD ["nginx", "-g", "daemon off;"]

```

**Explicación:**
Indica el comando que se ejecuta cuando el contenedor se inicia.
- "nginx" lanza el servidor.
- "-g", "daemon off;" es necesario para mantener Nginx en primer plano dentro del contenedor (sin esto, el contenedor se detendría inmediatamente).
