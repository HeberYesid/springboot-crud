# Mi Spring App

![CI/CD Status](https://github.com/HeberYesid/daza-post2-u12/actions/workflows/ci.yml/badge.svg)

## Descripción

CRUD de productos con Spring Boot MVC + Thymeleaf y almacenamiento en memoria.

## Funcionalidades

- Listado en /productos
- Crear en /productos/nuevo
- Editar en /productos/editar/{id}
- Guardar con POST /productos/guardar
- Eliminar con POST /productos/eliminar/{id}
- Flujo Post/Redirect/Get

## Prerrequisitos

- JDK 17+
- Maven 3.8+

## Ejecución

1. mvn spring-boot:run
2. Abrir <http://localhost:8080/productos>

## Capturas

![changes](capturas/changes.png)
![delete](capturas/delete.png)
![edit](capturas/edit.png)
![home](capturas/home.png)
![new](capturas/new.png)

## Ejecución con Docker (Local)

1. Construir e iniciar contenedores:
   ```bash
   docker compose up -d --build
   ```
2. Verificar salud y acceso:
   - Estado: `http://localhost:8080/actuator/health`
   - Aplicación: `http://localhost:8080/productos`

## Despliegue en Railway

1. En Railway.app, crea un nuevo proyecto seleccionando "Deploy from GitHub repo".
2. Railway detectará el `Dockerfile` y construirá la imagen.
3. Agrega una base de datos: `New` -> `Database` -> `Add PostgreSQL`.
4. En tu servicio de la aplicación, ve a **Variables** y agrega:
   - `SPRING_PROFILES_ACTIVE=prod`
   - `DATABASE_URL=${{Postgres.DATABASE_URL}}`
   - `DB_USER=${{Postgres.PGUSER}}`
   - `DB_PASS=${{Postgres.PGPASSWORD}}`
5. Ve a **Settings** -> **Networking** -> **Generate Domain** para obtener la URL pública.
6. Verifica el despliegue visitando `https://[TU-DOMINIO].up.railway.app/actuator/health`.

## Pipeline CI/CD

El pipeline se activa automáticamente en cada push a `main` y realiza:

1. Compilación con Maven y ejecución de pruebas unitarias
2. Generación de reporte de cobertura JaCoCo
3. Construcción de imagen Docker con multi-stage build
4. Publicación de la imagen en Docker Hub con tags `latest` y `sha-<commit>`

### GitHub Secrets Requeridos

- `DOCKER_USERNAME`: Usuario de Docker Hub
- `DOCKER_PASSWORD`: Contraseña o Token de acceso a Docker Hub

## Imagen Docker

```bash
docker pull <usuario>/mi-spring-app:latest
docker run -p 8080:8080 -e SPRING_PROFILES_ACTIVE=dev <usuario>/mi-spring-app:latest
```

h
