# Reporte técnico - Pipeline CI/CD de la API de tareas

> Autor o autora: David Madriz Villagra · Repositorio: https://github.com/davidMv09/CI_CD_Practices · Tag entregado: https://github.com/davidMv09/CI_CD_Practices/releases/tag/proyecto-final

## 1. Resumen

Este pipeline es el encargado de realizar las validaciones necesarias para llevar un cambio en un proyecto desde un ambiente local hasta un ambiente de produccion, en el cual no solo se valida la correctitud del codigo sino tambien su integridad en construccion y ejecucion.

## 2. Flujo del pipeline
[Mapa-CI/CD](mapa-cicd.md)

## 3. Etapas y decisiones

| Etapa o job | Qué hace | Qué lo dispara | Decisión técnica y alternativa descartada |
|---|---|---|---|
| CI | Instala las dependecias del codigo en un runner, compila y ejecuta el codigo, ejecuta las pruebas del codigo y publica los resultados | Un push o pull request a main| Los cambios a main deben compilar y pasar sus pruebas |
| Empaquetar | Genera la imagen de Docker con la aplicacion| CI success y que el evento no sea pull request | La aplicacion debe poder correr en un ambiente ajeno al local|
| Staging | Ejecuta la imagen de Docker y corre los smoke test contra esa imagen | Empaquetar success | La aplicacion debe correr, ser probada y validada previo a publicar en produccion |
| Production | Ejecuta la imagen de Docker, corre los smoke test contra esa version y publica la imagen | Staging success | La apicacion debe ser corrida, probada y validada en produccion |
| Rollback | Revierte cambios con errores en produccion | Produccion failing | En caso que algun cambio genere errores, se debe volver a la ultima version estable en produccion |

## 4. Configuración, variables y secretos

Solo nombres, nunca valores.

| Nombre | Tipo (variable o secreto) | Environment | Para qué sirve |
|---|---|---|---|
| API_TOKEN | Secreto | STAGING, Produccion | Identificador unico para la ejecucion de la imagen de docker |
| APP_ENV | Variable | STAGING, Produccion | Definir el ambiente en que se crea la imagen |
| APP_VERSION | Variable | STAGING, Produccion | SHA del commit utilizado para esa version |
| SHA | Variable | STAGING, Produccion | Identificador del commit utilizado en la imagen|

Permisos del `GITHUB_TOKEN` por job y por qué.

### Empaquetar
|Permiso | valor|Motivo|
|---|---|---|
|Contents|Read| Leer valores del pipeline|
|Packages|Write| Escribir la imagen del Docker |

### Staging
|Permiso | valor|Motivo|
|---|---|---|
|Contents|Read| Leer valores del pipeline|
|Packages|Write| Leer la imagen del Docker|

### Produccion
|Permiso | valor|Motivo|
|---|---|---|
|Contents|Read| Leer valores del pipeline|
|Packages|Write| Leer la imagen del Docker|

### Rollback
|Permiso | valor|Motivo|
|---|---|---|
|Contents|Read| Leer valores del pipeline|
|Packages|Write| Leer la imagen del Docker|
|Actions| Read | Leer los resultados de los actions |
## 5. Evidencia

| Evidencia | Enlace |
|---|---|
| Ejecución completa en verde (con aprobación de producción) | https://github.com/davidMv09/CI_CD_Practices/actions/runs/48193870973/job/147928416455|
| Imagen en GHCR con el tag del SHA | https://github.com/davidMv09/CI_CD_Practices/pkgs/container/ci_cd_practices/1727297072?tag=36cb74e276ed4c37a50ec94551313399304d9ccf |
| Ejecución con un fallo detenido por el pipeline | https://github.com/davidMv09/CI_CD_Practices/actions/runs/48186826129/job/147903967350 |
| Ejecución del rollback | https://github.com/davidMv09/CI_CD_Practices/actions/runs/45906218114  |
| Pull request de un cambio que recorrió todo el flujo | https://github.com/davidMv09/CI_CD_Practices/pull/21 |

## 6. Fallos diagnosticados

Al menos uno: síntoma (líneas del log como texto), causa, corrección y control que lo evita ahora.

### Sintoma
`ERROR tests/test_datos_ejemplo.py::test_carga_las_tareas_de_ejemplo - FileNotFoundError: [Errno 2] No such file or directory: '/home/runner/work/CI_CD_Practices/CI_CD_Practices/tests/datos/tareas_ejemplo.json'`.

### Causa
El archivo tareas_ejemplo.json no ha sido encontrado por el pipeline

### Correccion
Remover la linea `*.json` del `.gitignore`
### Control
Correr pruebas.

## 7. Mejoras pendientes
Validacion de existencia de variables y secretos: Atiende la configuracion necesaria para ejecutar los pipelines.

## 8. Uso de herramientas de IA

Qué herramienta se usó y para qué. Una línea por uso.
