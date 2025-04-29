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
## Etapa de construcción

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

package.json
```json

  "scripts": {
    "build-prod": "ng build --configuration production",
    ...
  },

```

## Etapa de runtime con un servidor ligero (Ngin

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

## Archivo de configuración para el servidor de producción

En un proyecto Angular, el archivo nginx.conf se usa cuando sirves la aplicación con Nginx, normalmente en producción, dentro de un contenedor o servidor. Su propósito es configurar el comportamiento del servidor web al servir los archivos estáticos generados por Angular (ng build), y manejar adecuadamente el enrutamiento del frontend.

añadimos el siguiente archivo a l;a raiz del proyecto:

```sh
server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri /index.html;
    }

    error_page 404 /index.html;

    # Compresión Gzip
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
    gzip_vary on;

}

```

✅ ¿Por qué es necesario?
Angular es una Single Page Application (SPA). Esto significa que:
- Todas las rutas son manejadas por Angular desde el navegador.
- Al refrescar o acceder directamente a /alguna/ruta, el servidor (Nginx) debe redirigir todo a index.html, que es el punto de entrada de Angular.

🧠 ¿Qué hace cada parte?

Línea | Función
-- | --
listen 80; | El servidor escucha en el puerto HTTP 80.
root /usr/share/nginx/html; | Directorio donde están los archivos estáticos de Angular (resultado de ng build).
index index.html; | Página principal por defecto.
location / { try_files $uri $uri/ /index.html; } | Intenta servir el archivo solicitado, y si no existe, redirige a index.html. Esto es clave para el routing en Angular.
error_page 404 /index.html; | En caso de 404, muestra index.html, asegurando que Angular maneje rutas no encontradas (SPA behavior).




