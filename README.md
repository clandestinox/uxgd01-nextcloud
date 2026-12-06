# UX GD01 — Nextcloud + OnlyOffice

> Respaldo técnico del proyecto, generado el 2026-12-06.

Stack de colaboración con Nextcloud y OnlyOffice Document Server desplegado mediante podman-compose en el host `uxgd01`. Incluye branding corporativo y configuración de base de datos. Los datos de usuarios y la base de datos fueron excluidos.

## Contenido

- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Requisitos](#requisitos)
- [Despliegue](#despliegue)
- [Variables de entorno](#variables-de-entorno)
- [Operación](#operación)
- [Seguridad y datos excluidos](#seguridad-y-datos-excluidos)

## Arquitectura

| Servicio | Imagen / Build | Puertos | Depende de |
|---|---|---|---|
| `db` | `docker.io/library/postgres:16-alpine` | — | — |
| `app` | `docker.io/library/nextcloud:30-apache` | 80:80 | db |
| `onlyoffice` | `docker.io/onlyoffice/documentserver:latest` | 8088:80 | — |

**Características principales**

- Nextcloud para colaboración y archivos
- OnlyOffice Document Server
- Branding corporativo
- Despliegue compatible con podman-compose

## Estructura del proyecto

```text
├── branding/  (3 archivos)
├── onlyoffice_data/  (1 archivos)
├── README.md
├── docker-compose.yml
```

## Requisitos

- Docker Engine 24 o superior
- Docker Compose v2 (`docker compose`)
- Alternativamente, podman y podman-compose
- Acceso a las imágenes y registros utilizados por los servicios

## Despliegue

```bash
# 1. Preparar variables de entorno
# revisar y crear .env si el compose lo requiere

# 2. Levantar el stack
docker compose up -d

# 3. Verificar estado y logs
docker compose ps
docker compose logs -f --tail=100
```

## Variables de entorno

El proyecto no incluye un archivo `.env.example`. Revisar el compose para detectar variables requeridas.

## Operación

```bash
docker compose restart <servicio>   # reiniciar un servicio
docker compose pull && docker compose up -d   # actualizar imágenes
docker compose down                # detener el stack (conserva volúmenes)
```

## Seguridad y datos excluidos

Este repositorio fue preparado como respaldo de código y configuración. Se excluyeron deliberadamente:

- Bases de datos, dumps SQL, archivos SQLite y volúmenes de datos (`volumes/`, `db_data/`, `pgdata/`, etc.).
- Archivos `.env` reales, certificados, claves privadas y material criptográfico.
- Credenciales y secretos embebidos en archivos de configuración; los valores fueron reemplazados por `CHANGE_ME`.
- Directorios de runtime (`data/`, `uploads/`, `logs/`, `storage/`, `node_modules/`, artefactos de build).

Antes de desplegar, completar las variables en `.env` con las credenciales del entorno y rotar cualquier secreto que haya estado expuesto.

## Origen

- **Host:** `10.250.10.26`
- **Ruta original:** `/opt/nextcloud`
- **Fecha de respaldo:** 2026-12-06

---
_Respaldo técnico de proyecto interno. Todos los derechos reservados._
