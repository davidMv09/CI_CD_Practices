# Mapa de estrategia CI/CD - API de tareas

> Autor o autora: David Madriz
> Punto de partida: `docs/DESPLIEGUE_MANUAL.md`, el proceso manual que el pipeline va a reemplazar.
> Cómo se ve un mapa terminado: `docs/ejemplo-mapa-cicd-sitio.md` (otro caso, mismo método).
> Sintaxis de los diagramas: la Guía rápida de Mermaid (Moodle, material de apoyo).

## 1. Flujo de commit a producción

```mermaid
flowchart TB
 subgraph Local["Local"]
        B["Cambios en local"]
        A["Branch desde main"]
        C["Agregar cambios"]
        D["Commitear cambios"]
        E["Push de los cambios"]
  end
 subgraph Staging["Staging"]
        M["Pruebas en verde"]
        L["Generar Pull Request hacia staging"]
        LL["Generar build"]
        O{{"Esperando aprobacion"}}
        OO["Merge a Staging"]
  end
 subgraph Produccion["Produccion"]
        Q["Checks en verde"]
        QQ["Generar build"]
        P["Generar Pull Request hacia Prod"]
        R{{"Esperando aprobacion"}}
        S["Merge a Produccion"]
  end
    A --> B
    B --> C
    C --> D
    D --> B & E
    E --> F["Crear pull request hacia main"]
    F --> G["Genera build"]
    G --> H["Checks en verde?"]
    H -- Si --> I{{"Esperando aprobacion"}}
    H -- No --> B
    I -- Aprobado --> J["Merge a main"]
    J --> K{{"Publicar staging"}}
    K --> L
    L --> LL
    LL --> M
    M -- Si --> O
    O --> OO & O
    M -- No --> N["Detenerse"]
    OO --> PP{{"Publicar Produccion"}}
    PP --> P
    P --> QQ
    QQ --> Q
    Q -- Si --> R
    R --> S
    Q -- No --> T["Detenerse"]
    S --> U["Publicar cambios"]

    M@{ shape: diam}
    Q@{ shape: diam}
    H@{ shape: diam}
```

## 2. Ambientes

| Ambiente | Para qué sirve | Cómo llega un cambio | Quién decide que llegue |
|---|---|---|---|
|Local | Agregar nuevos cambios |Modificaciones locales| El desarrollador |
|Staging |Probar el conjunto de cambios agregados a main| Por medio de un PR desde main | Los encargados de los cambios o el pipeline |
|Produccion |Para liberar una nueva version estable de los cambios| Por medio de un PR desde staging | Los encargados de los cambios o el pipeline |
## 3. Riesgos del proceso manual y controles

Un renglón por riesgo. La columna "Paso" cita el paso de `DESPLIEGUE_MANUAL.md`.

| Paso | Riesgo | Qué puede pasar | Control del pipeline que lo atiende | Etapa del flujo |
|---|---|---|---|---|
| 1 | Se integran cambios que generan errores | Se generan errores o las cosas no funcionan del todo | Pruebas automatizadas| Pruebas |
| 2 | Se integran cambios diferentes a los esperados | Las cosas funcionan pero no es el cambio requerido | Aprobacion humana | Esperando aprobacion |
| 3 | Se publicaron cambios incompletos| Falta una funcionalidad que completa un proceso| Publicacion| Publicar cambios|

## 4. Criterios de éxito

Qué tiene que ser verdad para decir que un despliegue salió bien, de forma que una máquina lo
pueda comprobar.

- La aplicacion es instalable y ejecutable en un ambiente
- Genera un archivo especifico al final
- Una nueva funcion, o parametros pueden ser invocadas
- Se depreco una funcionalidad anterior
- Se agregaron o eliminaron componentes de la vista del usuario
- Los archivos generados cumplen con la estructura requerida

## 5. Decisiones y preguntas abiertas

- Se deberian omitir las aprobaciones humanas de cambios hacia staging y produccion?
- Decidi no utilizar IA para generar el entregable.