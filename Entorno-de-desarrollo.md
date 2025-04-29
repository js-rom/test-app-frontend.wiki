Añadimos en la raiz del proyecto Angular un dockerfile con el siguiete contenido:

```dockerfile

FROM node:22.13.1-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
EXPOSE 4200

CMD ["npm", "run", "start"]

# Contruir la imagen
#> docker build -f Dockerfile-dev -t test-app-frontend .

# Crear y arrancar el contenedor
#> docker run -d -p 4200:4200 --name test-app-frontend-app test-app-frontend

# Arrancar el contenedor
#> docker start test-app-frontend-app

```

Este Dockerfile está diseñado para ejecutar un proyecto Angular en modo desarrollo, específicamente usando el perfil por defecto (environment.ts). Vamos línea por línea enfocándonos en su relación con el entorno de desarrollo:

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

EXPOSE 4200

```

**Explicación:**
Expone el puerto 4200, que es el puerto por defecto del servidor de desarrollo de Angular (ng serve). Esto permite acceder a la aplicación desde fuera del contenedor (por ejemplo: http://localhost:4200/).

```dockerfile

CMD ["npm", "run", "start"]

```
**Explicación:**
Ejecuta el comando de inicio, que por convención en Angular equivale a:
```json

"scripts": {
  "start": "ng serve"
}

```

Esto lanza ng serve, que:
- Usa el archivo environment.ts (entorno por defecto, desarrollo).
- No hace optimizaciones.
- Sirve la aplicación con recarga en caliente (hot reload).
- No realiza reemplazo de archivos como environment.prod.ts.

Por ultimo, modificamos el archivo packege.json para mapear el puerto del host por defecto a 4200:
```json
  "scripts": {

    "start": "ng serve --host 0.0.0.0 --port 4200",

  },
```
--host 0.0.0.0
Hace que la aplicación sea accesible desde fuera del contenedor o la máquina local, es decir, acepta conexiones de cualquier IP.
Útil, por ejemplo, cuando corres Angular dentro de un contenedor Docker y quieres acceder desde el navegador de tu máquina.

--port 4200
Especifica el puerto donde correrá el servidor (por defecto ya es 4200, pero aquí se declara explícitamente).