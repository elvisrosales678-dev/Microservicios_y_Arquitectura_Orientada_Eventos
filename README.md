# Actividad Evaluativa – Microservicios y Arquitectura Orientada a Eventos (Python)

Hola profe 👋. Hice una solución pequeña del **Sistema de inscripción a cursos** con **dos microservicios** que se ejecutan de forma independiente y se comunican por **REST**. Cuando se crea una inscripción, se publica un evento **EnrollmentCreated** (se ve en consola y también queda en memoria en `GET /events`).

## ✅ Requisitos mínimos (los de la guía)
- 2 servicios: `student-service` y `enrollment-service`. 
- Puertos diferentes: 3001 y 3002.
- `enrollment-service` consume `student-service` por REST para validar estudiante activo.
- Al crear una inscripción se genera el evento `EnrollmentCreated`.
- Se corre con `docker compose up --build`.

## 🧩 Endpoints
### student-service (puerto 3001)
- `GET /students/{id}` → ejemplo: `GET http://localhost:3001/students/1`

### enrollment-service (puerto 3002)
- `POST /enrollments` → ejemplo: `POST http://localhost:3002/enrollments`
  - Body:
    ```json
    {"studentId": "1", "course": "Arquitectura de Software"}
    ```
- `GET /events` → ejemplo: `GET http://localhost:3002/events`

## ▶️ Cómo ejecutar (cuando tengo Docker)
```bash
docker compose up --build
```

## 📷 Evidencias
### Caso especial: no puedo instalar Docker en mi PC
En mi computador no pude instalar Docker Desktop ni Docker Engine, entonces dejé una forma alternativa para evidencias:

✅ **Opción 1 (recomendada): GitHub Actions**
- Este repo trae un workflow: `.github/workflows/docker-compose-ci.yml`
- El workflow construye imágenes, levanta contenedores, prueba endpoints con `curl` y muestra los logs del evento.
- Evidencia: capturas del log del workflow (build + docker ps + docker images + respuestas + logs con evento).

✅ **Opción 2: otro computador/laboratorio**
- Ejecutar `docker compose up --build` en un PC que sí tenga Docker y sacar capturas.

Más detalle en: `evidencias/EVIDENCIAS_SIN_DOCKER.md`
