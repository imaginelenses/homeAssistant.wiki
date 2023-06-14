# Updating Docker Containers created using Docker Compose
```bash
cd /opt
docker-compose up --force-recreate --build -d
docker image prune -f
```