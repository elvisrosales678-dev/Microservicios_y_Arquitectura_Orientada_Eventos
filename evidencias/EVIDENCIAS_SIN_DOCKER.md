# Evidencias si NO puedo instalar Docker en mi PC

Profe, en este equipo no me dejó instalar Docker Desktop ni Docker Engine. Aun así, el proyecto está dockerizado (Dockerfile + docker-compose) y dejo evidencias por una de estas dos vías:

## ✅ Vía 1 (recomendada): GitHub Actions (sin instalar nada)
1) Subo el proyecto a GitHub.
2) Voy a la pestaña **Actions**.
3) Abro el workflow **docker-compose-ci**.
4) Tomo capturas de estas partes del log:
   - `docker compose build` (se ve que se construyen imágenes)
   - `docker compose up -d` (se ven contenedores levantados)
   - `curl` a endpoints (se ven respuestas JSON)
   - `docker logs enrollment-service` (se ve el texto: `EVENTO PUBLICADO: EnrollmentCreated ...`)
   - `docker ps` y `docker images` (para mostrar contenedores e imágenes)

## ✅ Vía 2: usar otro PC/laboratorio
En un PC que sí tenga Docker, ejecuto:
```bash
docker compose up --build
```
Y saco evidencias por consola o Docker Desktop.

> Importante: no invento screenshots. Las evidencias se sacan del log real (Actions) o de un equipo donde sí corra Docker.
