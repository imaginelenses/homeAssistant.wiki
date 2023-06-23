# Docker Containers Setup

## Docker Containers
[Docker](https://docs.docker.com/get-started/overview/#the-docker-platform) is a Containerization technology. [Containers](https://www.docker.com/resources/what-container/) are applications packaged with the required drivers and dependencies.

![Containers vs Virtual Machines](https://www.docker.com/wp-content/uploads/2021/11/docker-containerized-and-vm-transparent-bg.png.webp)

Containers virtualize the Operating System whereas Virtual Machines virtualize the Hardware. Therefore Containers are more portable and efficient.

[Install Docker Engine](https://docs.docker.com/engine/).

## Docker Compose
[Docker Compose](https://docs.docker.com/compose/) is a tool for creating and running a Docker Application with multiple Containers.

[Install Docker Compose](https://docs.docker.com/compose/install/linux/#install-using-the-repository).

## Docker Compose File
### Creating Docker Compose file
```bash
cd /opt/
sudo nano ./docker-compose.yaml
```
And paste the following configuration for [Portainer](https://www.portainer.io/).
```yaml
# docker-compose.yaml
version: "3.5"

services:
  portainer:
    image: portainer/portainer-ce:latest
    ports:
      - 9000:9000
    volumes:
      - /opt/portainer:/data
      - /var/run/docker.sock:/var/run/docker.sock
    stdin_open: true
    tty: true
    restart: unless-stopped

```

### Running Docker Compose
```bash
cd /opt/
docker compose up -d
```

TODO

## Updating Docker Containers created using Docker Compose
You need a [Docker Hub](https://hub.docker.com/) account for this.

### Login to Docker Hub
```bash
docker login
```

### Update and Restart Containers
```bash
cd /opt/
docker-compose pull
docker-compose up -d
```
