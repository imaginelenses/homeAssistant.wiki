# Updating Docker Containers created using Docker Compose

You need a [Docker Hub](https://hub.docker.com/) account for this.

## Login to Docker Hub
```bash
docker login
```

## Update and Restart Containers
```bash
cd /opt
docker-compose pull
docker-compose up -d
```
