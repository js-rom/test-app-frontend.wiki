## Entrega Continua (Continuous Delivery)

Entrega Continua es una práctica del desarrollo del software para liberar código en ciclos cortos. El objetivo es que las mejoras del desarrollo sean visibles para el cliente lo antes posible.

Entrega continua se puede hacer manualmente o automatizado el proceso de entrega al cliente, es este ultimo caso estamos hablando de **Despliegue Continuo (Continuous Deployment)** que resulta cuando las entregas se despliegan automáticamente

## Despliegue Continuo (Continuous Deployment)

### GitHub. Packages Repository

GitHub Packages es un servicio de alojamiento y gestión de paquetes de software que permite a los desarrolladores almacenar y compartir paquetes de manera privada o pública.
- Los paquetes se integran perfectamente con APIs de GitHub, GitHub Actions y webhooks (notificaciones automáticas entre sistemas por HTTP) para crear un flujo de trabajo DevOps completo.
- GitHub Packages soporta varios registries de paquetes comunes, como npm, RubyGems, Apache Maven, Gradle, Docker y NuGet (.NET).

El Container registry almacena imágenes de contenedor dentro de tu organización o cuenta personal y te permite asociar una imagen a un repositorio. Puedes elegir si quieres heredar permisos desde un repositorio o si quieres configurar permisos granulares independientemente de un repositorio. También puedes acceder a imágenes de contenedor públicas de forma anónima.

> Imagen. Es una plantilla inmutable que contiene lo necesario para ejecutar una aplicación (código, dependencia, configuración…). Se construyen a partir de un fichero Dockerfile de tipo texto. Imagen scratch es el origen.


### Automatización de Despliegue Continuo con Actions

Para configurar Github Actions necesitamos incorporar a la raiz del propyecto un directorio .github conteniendo a su vez un directorio workflows. En el directorio wokflows incoporaremos un archivo .yml cindicando a Actions los Jobs y steps a realizar.

a continuación algunas consideraciones de como se escribi el fichero yaml:

![image](https://github.com/user-attachments/assets/abc7f930-15c3-4337-ac13-7d796701e404)

Archivo yaml que utilizaremos para despliegue continuo disparado por la rama main

```yaml
name: CD
on:
  push:
    branches:
      - main
jobs:
  cd:
    name: Build & Push GitHub Package & Deploy on Render Docker Image
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22.13.1
      - name: Get version from package.json
        id: get-version
        # REPOSITORY: nombre del repositorio
        # PACKAGE_PATH: ruta de los paquetes de destino
        # VERSION: versión sacado del fichero POM
        run: |
          echo "REPOSITORY=${{ github.repository }}" >> $GITHUB_ENV
          echo "VERSION=$(node -pe "require('./package.json').version")" >> $GITHUB_ENV
          echo "PACKAGE_PATH=ghcr.io/${{ github.repository }}" >> $GITHUB_ENV
      - name: Show NAMES
        run: |
          echo $REPOSITORY
          echo $VERSION
          echo $PACKAGE_PATH
      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io #GitHub Container Registry
          username: ${{ github.actor }}  # Utiliza el contexto para obtener el nombre del autor
          # 1º Creación del Token de Acceso Personal
          #    Cuenta de GitHub >> Developer settings >> Personal access tokens >> Tokens >> Generate new token
          #    write:packages & read:packages delete:packages & repo
          # 2º Configuración de Secrets en GitHub
          #    repositorio en GitHub >> settings >> secrets and variables >> actions >> new repository secret
          password: ${{ secrets.DOCKER_REGISTRY_TOKEN }}
      - name: Build and Tag and Push Docker image
        # docker build se construye la imagen de docker a partir del fichero Dockerfile
        # docker tag: se etiqueta la imagen con la versión actual y se establece que es la última
        run: |
          docker build  -t $REPOSITORY:$VERSION .
          docker tag $REPOSITORY:$VERSION $PACKAGE_PATH:$VERSION
          docker tag $REPOSITORY:$VERSION $PACKAGE_PATH:latest
      - name: Push Docker image to GitHub Container Registry
        run: |
           docker push $PACKAGE_PATH:$VERSION
           docker push $PACKAGE_PATH:latest
      - name: Deploy on Render
        # En Render, en el servicio Web, Settings >> Deploy Hook >>  copiar el token de acceso
        # En GitHub, en el repositorio, Settings >> Secrets and variables >> Actions >> definir la variable de entorno
        # DEPLOY_HOOK_TOKEN con el token
        run: |
           curl --fail -X POST "https://api.render.com/deploy/${{ secrets.DEPLOY_HOOK_TOKEN }}" || { echo "Deployment failed"; exit 1; }
           echo "Deployment succeeded"

```

donde:

```yaml

name: CD
on:
  push:
    branches:
      - main

```
**Explicación:**
Indica el nombre del action "CD"y que se disparará al detectar push a la rama main.

```yaml

jobs:
  cd:
    name: Build & Push GitHub Package & Deploy on Render Docker Image
    runs-on: ubuntu-22.04
    steps:

```
**Explicación:**
Definimos un job con id "cd" y con el nombre que veremos en github "Build & Push GitHub Package & Deploy on Render Docker Image". Indicamos que correrá en un servidor Ubuntu-22.04 y a continuación indicamos cada step.

🔹 Paso 1: Clonar el código
```yaml

- uses: actions/checkout@v4
  with:
    fetch-depth: 0

```
**Explicación:** 
Clona el repositorio completo (historial completo con fetch-depth: 0) para que se puedan acceder a etiquetas y versiones si fuera necesario.

🔹 Paso 2: Instalar Node.js
```yaml

- uses: actions/setup-node@v4
  with:
    node-version: 22.13.1

```
**Explicación:** 
Prepara el entorno de Node.js con la versión especificada (22.13.1), necesaria para leer package.json o compilar Angular si se necesitara.

🔹 Paso 3: Obtener versión desde package.json
```yaml

- name: Get version from package.json
  id: get-version
  run: |
    echo "REPOSITORY=${{ github.repository }}" >> $GITHUB_ENV
    echo "VERSION=$(node -pe "require('./package.json').version")" >> $GITHUB_ENV
    echo "PACKAGE_PATH=ghcr.io/${{ github.repository }}" >> $GITHUB_ENV

```
**Explicación:** 
Este paso define variables de entorno:
- REPOSITORY: nombre completo del repo (usuario/repositorio).
- VERSION: versión definida en package.json.
- PACKAGE_PATH: ruta donde se subirá la imagen al GitHub Container Registry (ghcr.io).

🔹 Paso 4: Mostrar nombres
```yaml

- name: Show NAMES
  run: |
    echo $REPOSITORY
    echo $VERSION
    echo $PACKAGE_PATH

```
**Explicación:** 
Solo muestra las variables anteriores para depuración.

🔹 Paso 5: Login a GitHub Container Registry
```yaml

- uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.DOCKER_REGISTRY_TOKEN }}

```
**Explicación:** 
Inicia sesión en el registro de contenedores de GitHub (ghcr.io) con:
- Usuario actual del workflow.
- Token secreto (DOCKER_REGISTRY_TOKEN) que debes crear con permisos write:packages.

🔹 Paso 6: Construir y etiquetar la imagen Docker
```yaml

- name: Build and Tag and Push Docker image
  run: |
    docker build  -t $REPOSITORY:$VERSION .
    docker tag $REPOSITORY:$VERSION $PACKAGE_PATH:$VERSION
    docker tag $REPOSITORY:$VERSION $PACKAGE_PATH:latest

```
**Explicación:** 
Construye la imagen Docker desde el Dockerfile y crea etiquetas:
- Una con la versión (v1.0.0, por ejemplo).
- Otra con latest.

🔹 Paso 7: Subir imagen a GHCR
```yaml

- name: Push Docker image to GitHub Container Registry
  run: |
     docker push $PACKAGE_PATH:$VERSION
     docker push $PACKAGE_PATH:latest

```
**Explicación:** 
Sube ambas versiones (latest y con número) al GitHub Container Registry.

🔹 Paso 8: Desplegar en Render
```yaml

- name: Deploy on Render
  run: |
     curl --fail -X POST "https://api.render.com/deploy/${{ secrets.DEPLOY_HOOK_TOKEN }}" || { echo "Deployment failed"; exit 1; }
     echo "Deployment succeeded"

```
**Explicación:** 
Llama a un webhook de Render.com para desplegar la nueva versión de la imagen.
Este token DEPLOY_HOOK_TOKEN debe estar configurado como secret en GitHub.

✅ En resumen
Este workflow:
1. Se activa al hacer push en master.
2. Extrae versión desde package.json.
3. Construye una imagen Docker con esa versión.
4. La sube a ghcr.io.
5. Desencadena un despliegue en Render.com mediante un webhook. 

### Configuración de Github

### Configuración de Render (Cloud provider)