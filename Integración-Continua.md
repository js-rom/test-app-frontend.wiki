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






