# Reporte técnico - Pipeline CI/CD de la API de tareas

> Autor o autora: David Madriz Villagra · Repositorio: https://github.com/davidMv09/CI_CD_Practices · Tag entregado: https://github.com/davidMv09/CI_CD_Practices/releases/tag/proyecto-final

## 1. Resumen

Este pipeline es el encargado de realizar las validaciones necesarias para llevar un cambio en un proyecto desde un ambiente local hasta un ambiente de produccion, en el cual no solo se valida la correctitud del codigo sino tambien su integridad en construccion y ejecucion.

## 2. Flujo del pipeline
[Mapa-CI/CD](mapa-cicd.md)

## 3. Etapas y decisiones

| Etapa o job | Qué hace | Qué lo dispara | Decisión técnica y alternativa descartada |
|---|---|---|---|
| | | | |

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
| Ejecución completa en verde (con aprobación de producción) | |
| Imagen en GHCR con el tag del SHA | |
| Ejecución con un fallo detenido por el pipeline | https://github.com/davidMv09/CI_CD_Practices/actions/runs/48186826129/job/147903967350 |
| Ejecución del rollback | https://github.com/davidMv09/CI_CD_Practices/actions/runs/45906218114  |
| Pull request de un cambio que recorrió todo el flujo | |

## 6. Fallos diagnosticados

Al menos uno: síntoma (líneas del log como texto), causa, corrección y control que lo evita ahora.

## 7. Mejoras pendientes

Lo próximo que se agregaría al pipeline y qué riesgo atiende.

## 8. Uso de herramientas de IA

Qué herramienta se usó y para qué. Una línea por uso.
