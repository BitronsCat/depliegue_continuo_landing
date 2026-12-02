# Despliegue de Aplicaciones Web - DAW2

## Descripción del proyecto

Este repositorio forma parte de la asignatura **Despliegue de Aplicaciones Web (DAW2)** y tiene como objetivo centralizar los archivos de configuración, proyectos y recursos necesarios para realizar diferentes prácticas de despliegue de aplicaciones y servicios.

Se utilizará **GitHub como repositorio central**, permitiendo almacenar y versionar los archivos necesarios para posteriormente gestionar y desplegar los servicios mediante **Portainer**.

## Objetivos

- Familiarizarse con el uso de Git y GitHub para el control de versiones.
- Aprender a desplegar aplicaciones y servicios utilizando Docker.
- Utilizar Portainer para administrar contenedores y servicios.
- Gestionar configuraciones mediante archivos `docker-compose.yml`.
- Automatizar y simplificar los procesos de despliegue.
- Mantener organizados y versionados los diferentes proyectos y prácticas.

## Tecnologías y herramientas

| Herramienta | Uso |
|---|---|
| Git | Control de versiones |
| GitHub | Almacenamiento y gestión del código |
| Docker | Contenedorización de aplicaciones |
| Docker Compose | Definición y gestión de servicios |
| Portainer | Administración visual de contenedores y despliegues |

## Funcionamiento

El flujo de trabajo previsto para este proyecto será el siguiente:

1. Crear y configurar los archivos necesarios para cada aplicación o servicio.
2. Subir los archivos al repositorio de GitHub.
3. Configurar Portainer para conectarse al repositorio.
4. Seleccionar el proyecto o stack que se desea desplegar.
5. Gestionar el despliegue y los servicios desde Portainer.
6. Actualizar los proyectos cuando se realicen cambios en GitHub.

## Estructura del repositorio

La estructura se irá ampliando conforme avance la asignatura.

```text
despliegue-daw2/
│
├── README.md
│
├── proyectos/
│   ├── proyecto-1/
│   │   └── docker-compose.yml
│   │
│   └── proyecto-2/
│       └── docker-compose.yml
│
└── practicas/
    └── ...
```

## Gestión de versiones

Todos los cambios realizados en los proyectos se registrarán mediante Git, permitiendo mantener un historial de modificaciones y recuperar versiones anteriores cuando sea necesario.

## [Ejemplo de ejercicio - Despliegue Continuo](https://github.com/pabloglezs/EjemploDespliegueContinuo#ejemplodesplieguecontinuo)

Práctica de despliegue continuo con **Portainer** y polling de GitHub.

### Estructura
```text
.
├── docker-compose.yml   # nginx:alpine sirviendo ./src (sin Dockerfile)
└── src/
    ├── index.html
    └── app.js
```
### Configuración en Portainer

1. **Stacks** → **Add stack** → **Repository**.
2. Repository URL: `https://github.com/<usuario>/EjemploDespliegueContinuo` (si es privado, activa *Authentication con un PAT*).
3. Repository reference: `refs/heads/main`.
4. Compose path: `docker-compose.yml`.
5. Activa **GitOps updates** → *Mechanism: Polling* → intervalo (p. ej. `1m`). Opcional: *Re-pull image* y *Force redeployment*.
6. Deploy the stack y abre `http://<host>:8080`.

> Cómo se sirve **`src`**: un bind mount `./src` no funciona en Portainer (la ruta se resuelve en el host de Docker y nginx devuelve 403 al encontrar la carpeta vacía). Por eso el servicio `git-sync` (`alpine/git`) clona el repo, copia `src/` a un volumen con nombre y termina; `web` (nginx) sirve ese volumen. Se ejecuta en cada redespliegue, así que activa **Force redeployment** en el polling para que se vuelva a clonar tras cada commit.
>
> Si usas otro repositorio, cambia la URL del `git clone` en `docker-compose.yml`.

### Probar el polling

Edita `VERSION` en `src/app.js`, haz commit y push. Tras el intervalo configurado, Portainer redesplegará y verás la nueva versión.

## Asignatura

- **Ciclo formativo:** Desarrollo de Aplicaciones Web (DAW).
- **Curso:** Segundo curso (DAW2).
- **Módulo:** Despliegue de Aplicaciones Web.

---

Repositorio destinado a fines educativos y prácticas de despliegue y administración de servicios
