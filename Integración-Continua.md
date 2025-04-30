# ¿Qué es la Integración Continua (CI - Continuous Integration)?

La Integración Continua es una práctica del desarrollo de software que consiste en fusionar con frecuencia (idealmente varias veces al día) los cambios realizados por distintos desarrolladores en una rama compartida del repositorio.

Cada vez que se realiza un commit o push, un sistema automatizado (como GitHub Actions, Jenkins, GitLab CI, etc.) se encarga de:
- Descargar el código fuente.
- Compilarlo.
- Ejecutar pruebas automáticas.
- Verificar calidad de código.
- Generar artefactos (por ejemplo, archivos .jar, imágenes Docker, etc.).

# Ventajas de la Integración Continua
1. Detección temprana de errores: los errores se detectan justo después de que se introducen, lo que reduce el coste de arreglarlos.

2. Entrega más rápida y frecuente: al automatizar pruebas y builds, el equipo puede entregar funcionalidades más rápido.

3. Menos conflictos de integración: al integrar código constantemente, se evitan los "infiernos de integración" que surgen cuando los cambios se acumulan por días o semanas.

4. Mejora en la calidad del código: las pruebas automáticas y herramientas de análisis (como SonarQube) permiten mantener altos estándares de calidad.

5. Transparencia en el estado del proyecto: cualquier miembro del equipo puede saber si el proyecto está en buen estado solo con mirar el estado del último build.

6. Facilita DevOps y despliegue continuo: CI es un paso clave previo a CD (Entrega/Despliegue Continuo), donde los cambios pueden llegar automáticamente a producción si pasan todas las validaciones.

# Nuestras Herramientas

Para hacer nuestro flujo CI haremos uso de git, Github, npm, GithubActions y SonarCloud.

Cada vez que hagamos un push a la rama develop saltará el proceso de integración continua en el que Github Actions creará un ambiente Node, ejecutará con npm los test unitarios y de integración, se analizará la calidad del código y la cobertura con SonarCloud. finalmente dejaremos preparado en el readme.md un badge con el estado del proceso.

# Configuracion de Github Actions

```yaml
name: CI
on:
  push:
    branches:
      - develop
jobs:
  ci:
    runs-on: ubuntu-22.04
    steps:
      - uses: actions/checkout@v4
        with: {fetch-depth: 0}
      - uses: actions/setup-node@v4
        with:
          node-version: 22.13.1
      - name: Install dependencies
        run: npm ci
      - name: Build Angular App
        run: npm run-script build-prod  # package.json -> "scripts"
      - name: Tests
        run: npm run-script test-ci  # package.json -> "scripts"
      - name: SonarCloud Scan
        if: success()
        uses: SonarSource/sonarcloud-github-action@master # file: sonar-project.properties
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

# Configuracion en sonarcloud

## Creamos nuevo proyecto en sonarcloud.io

Asociamos el proyecto al repositorio de github

## Ramas por defecto

main|develop|release

## main branch

develop

## deshabilitar Automatic Analysis

En Sonar cloud hay que deshabilitar Automatic Analysis en project/administration/analysis method

## Generar API KEY de sonar

https://sonarcloud.io/account/security/

# Configuración en Github

## Añadir API KEY al repo

añadimos un secreto llamado SONAR_TOKEN con el token generado en sonarcloud

## cambiar rama por defecto a develop

como vamos a trabajar bajo git-workflow vamos a crear en nuestro proyecto la rama develop y la vamos a configurar en gitgub como rama por defecto






