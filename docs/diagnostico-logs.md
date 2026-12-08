# Laboratorio de prácticas operativas DevOps

> Al terminar, este archivo va al repositorio como `docs/diagnostico-logs.md` (guía de laboratorio del Tema 7, Parte 4).

> **Cómo completar esta plantilla**
>
> Cada texto que está entre los signos **menor que** y **mayor que** se reemplaza por lo que se pide,
> incluidos los dos signos. El resto queda como está.
>
> | Signo | Nombre |
> |:---:|---|
> | `<` | menor que |
> | `>` | mayor que |
>
> Ejemplo, con `mi-usuario` en lugar del usuario de GitHub:
>
> | En la plantilla | Ya completado |
> |---|---|
> | `https://github.com/<usuario>/api-tareas/tree/lab-ops` | `https://github.com/mi-usuario/api-tareas/tree/lab-ops` |
>
> En la vista previa, algunos de esos textos no se muestran, porque se leen como código HTML. En el editor
> siempre se ven.

## 1. Enlaces

| Qué | Enlace |
|---|---|
| Repositorio en el tag `lab-ops` | https://github.com/davidMv09/CI_CD_Practices/releases/tag/lab-ops |
| Ejecución completa en verde, con el resumen y el artefacto de logs | https://github.com/davidMv09/CI_CD_Practices/actions/runs/48186826129/job/147903967350?pr=22 |
| Ejecución detenida por un quality gate | https://github.com/davidMv09/CI_CD_Practices/actions/runs/48186826129/job/147903967350?pr=22 |

## 2. Diagnóstico con logs (casos 1 a 3)

### Caso 1

**Evidencia**

`logs_contenedor.txt`
```text
[ERROR] Exception in worker process
Traceback (most recent call last):
  File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 753, in spawn_worker
    worker.init_process()
  File "/usr/local/lib/python3.12/site-packages/gunicorn/workers/base.py", line 137, in init_process
    self.load_wsgi()
  File "/usr/local/lib/python3.12/site-packages/gunicorn/workers/base.py", line 149, in load_wsgi
    self.wsgi = self.app.wsgi()
                ^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/site-packages/gunicorn/app/base.py", line 66, in wsgi
    self.callable = self.load()
                    ^^^^^^^^^^^
  File "/usr/local/lib/python3.12/site-packages/gunicorn/app/wsgiapp.py", line 57, in load
    return self.load_wsgiapp()
           ^^^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/site-packages/gunicorn/app/wsgiapp.py", line 47, in load_wsgiapp
    return util.import_app(self.app_uri)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/site-packages/gunicorn/util.py", line 420, in import_app
    mod = importlib.import_module(module)
          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/local/lib/python3.12/importlib/__init__.py", line 90, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "<frozen importlib._bootstrap>", line 1387, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1360, in _find_and_load
  File "<frozen importlib._bootstrap>", line 1324, in _find_and_load_unlocked
ModuleNotFoundError: No module named 'app'
No module named 'app'
```

**Causa probable:** La aplicacion cambio de nombre, de folder o no fue ejecutada.

**Corrección:** Establecer el nombre de la aplicacion como una variable del ambiente. Y agregar el paso de `Desplegar contenedor` al pipeline.

**Control:** El step de `Desplegar contenedor` en los despliegues del ambiente

### Caso 2

**Evidencia**

`salida_smoke.txt`
```text
SMOKE FALLO: se esperaba la version 3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e
```

**Causa probable:** El SHA no fue seteado correctamente al construir la imagen por lo que se uso el valor por defecto `dev`.

**Corrección:** Validaria que la imagen deba tener un SHA valido en los ambientes de staging y produccion.

**Control:** El pipeline en el paso de `Construir imagen` haria la validacion de la variable `APP_VERSION`.

### Caso 3

**Evidencia** (las líneas exactas del log que señalan el problema, copiadas como texto):

```text
2026-11-01 20:04:35,502 INFO api_tareas Iniciando API de tareas version=3f9c2e1a7b4d5c6e8f9a0b1c2d3e4f5a6b7c8d9e ambiente=produccion token_configurado=no

2026-11-01 20:04:41,010 INFO api_tareas POST /tareas -> 201
```

**Causa probable:** No se configuro correctamente el token en el RuleSet para el ambiente de Produccion.

**Corrección:** Validar que el Token este configurado correctamente en el RuleSet de Produccion.

**Control:** En los Steps del pipeline en `Desplegar contenedor` validando el Token

## 3. Uso de IA

No se usó IA
