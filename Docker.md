## Core concepts

|Term|Description|
|---|---|
|Image|Read-only template — like a class in OOP|
|Container|Running instance of an image — like an object|
|Dockerfile|Instructions to build an image|
|Docker Hub|Public registry for images|
|Layer|Each Dockerfile instruction adds a cached layer|
|Volume|Persistent storage outside the container|
|Network|How containers communicate|

```
Dockerfile → (docker build) → Image → (docker run) → Container
```

---

## Installation on Ubuntu

```bash
sudo apt remove docker docker-engine docker.io containerd runc
sudo apt update && sudo apt install ca-certificates curl gnupg -y

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo $VERSION_CODENAME) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update && sudo apt install docker-ce docker-ce-cli containerd.io -y
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER && newgrp docker
docker run hello-world
```

---

## Container commands

```bash
# Run
docker run nginx                          # pull and run
docker run -d nginx                       # detached (background)
docker run -d -p 8080:80 nginx            # port mapping host:container
docker run -d --name mynginx nginx        # named container
docker run -it ubuntu bash                # interactive terminal
docker run --rm ubuntu echo "hi"          # auto-remove on exit
docker run -d --restart unless-stopped nginx   # auto-restart

# List
docker ps                                 # running containers
docker ps -a                              # all including stopped

# Control
docker stop mynginx
docker start mynginx
docker restart mynginx
docker kill mynginx                       # force stop

# Remove
docker rm mynginx                         # remove stopped
docker rm -f mynginx                      # force remove running
docker container prune                    # remove all stopped

# Inspect & debug
docker logs mynginx
docker logs -f mynginx                    # follow logs
docker exec -it mynginx bash              # shell inside container
docker inspect mynginx                    # full details
docker stats                              # live resource usage
docker port mynginx                       # show port mappings
```

---

## Image commands

```bash
docker pull nginx                         # pull latest
docker pull nginx:1.25                    # specific version
docker images                             # list local images
docker rmi nginx                          # remove image
docker image prune                        # remove dangling
docker image prune -a                     # remove all unused
docker build -t myapp:latest .            # build from Dockerfile
docker build -t myapp:1.0 .
docker build --no-cache -t myapp .        # force rebuild all layers
docker push myusername/myapp:latest       # push to Docker Hub
```

---

## Dockerfile — complete reference

```dockerfile
FROM python:3.11-slim            # base image — must be first
LABEL maintainer="you@email.com" # metadata
ENV APP_HOME=/app \              # environment variables
    PYTHONUNBUFFERED=1
WORKDIR /app                     # set working directory
COPY requirements.txt .          # copy from host to image
RUN pip install -r requirements.txt   # run during build
COPY . .                         # copy app code last (cache trick)
RUN useradd -m appuser           # create user
USER appuser                     # switch to non-root user
EXPOSE 5000                      # document port (informational only)
CMD ["python", "app.py"]         # default run command
```

### Dockerfile instructions

|Instruction|Purpose|
|---|---|
|`FROM`|Base image|
|`ENV`|Environment variable|
|`WORKDIR`|Working directory|
|`COPY`|Copy files from host|
|`ADD`|Like COPY + handles URLs/tar|
|`RUN`|Execute during build|
|`EXPOSE`|Document port (does not publish)|
|`USER`|Switch user|
|`CMD`|Default command — overridable|
|`ENTRYPOINT`|Fixed command — args appended|
|`ARG`|Build-time variable only|
|`VOLUME`|Declare mount point|

### CMD vs ENTRYPOINT

```dockerfile
CMD ["python", "app.py"]          # fully replaceable
ENTRYPOINT ["python"]             # fixed — args appended to this
CMD ["app.py"]                    # default arg to ENTRYPOINT
```

### Layer caching — correct order

```dockerfile
COPY requirements.txt .           # rarely changes → cache hit
RUN pip install ...               # skipped if requirements unchanged
COPY . .                          # changes often → always rebuilds from here
```

### .dockerignore

```
__pycache__/
*.pyc
.git/
.env
node_modules/
tests/
```

---

## Common stack Dockerfiles

### Python Flask

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

### Node.js

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

### Nginx static files

```dockerfile
FROM nginx:alpine
COPY ./html /usr/share/nginx/html
EXPOSE 80
```

---

## Volumes

```bash
# Named volumes (Docker manages location)
docker volume create mydata
docker run -d -v mydata:/var/lib/mysql mysql:8
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune

# Bind mount (you specify host path)
docker run -d -v $(pwd):/app myapp:latest
docker run -d -v /host/config:/app/config myapp:latest

# --mount syntax (explicit)
docker run -d --mount type=volume,source=mydata,target=/var/lib/mysql mysql:8
docker run -d --mount type=bind,source=$(pwd),target=/app myapp:latest
```

|Type|Flag|Use case|
|---|---|---|
|Named volume|`-v mydata:/path`|Databases, persistent data|
|Bind mount|`-v /host/path:/path`|Dev — live code editing|
|tmpfs|`--tmpfs /path`|Secrets, temp data (memory only)|

---

## Port mapping

```bash
docker run -d -p 8080:80 nginx           # host:container
docker run -d -p 80:80 -p 443:443 nginx  # multiple ports
docker run -d -p 127.0.0.1:80:80 nginx   # localhost only
```

---

## Environment variables

```bash
docker run -d -e APP_ENV=production myapp
docker run -d -e DB_HOST=localhost -e DB_PORT=3306 myapp
docker run -d --env-file .env myapp       # from file
```

---

## Restart policies

|Policy|Behaviour|
|---|---|
|`no`|Never restart (default)|
|`always`|Always restart|
|`unless-stopped`|Restart unless manually stopped|
|`on-failure`|Restart only on non-zero exit|

---

## Networking

```bash
docker network ls
docker network create mynet
docker network create --driver bridge mynet
docker network create --subnet 172.20.0.0/16 mynet
docker network inspect mynet
docker network connect mynet mycontainer
docker network disconnect mynet mycontainer
docker network rm mynet
docker network prune
```

### Network drivers

|Driver|Use case|
|---|---|
|`bridge`|Default — container to container on same host|
|`host`|No isolation — container uses host network|
|`none`|Fully isolated — no network access|
|`overlay`|Multi-host (Docker Swarm / Kubernetes)|

### Default bridge vs custom bridge

```bash
# Default bridge — containers use IP, no DNS
docker run -d --name web nginx
docker run -d --name db mysql
# web cannot reach db by name

# Custom bridge — automatic DNS by container name
docker network create appnet
docker run -d --name web --network appnet nginx
docker run -d --name db  --network appnet mysql
# web can reach db at hostname "db"
```

---

## Docker Compose

### docker-compose.yml structure

```yaml
version: '3.8'

services:
  web:
    build: .                            # from Dockerfile
    # image: nginx                      # or from Docker Hub
    container_name: myapp-web
    ports:
      - "80:5000"
    environment:
      - APP_ENV=production
      - DB_HOST=db                      # use service name as hostname
    env_file:
      - .env
    volumes:
      - ./app:/app                      # bind mount
      - mydata:/app/data                # named volume
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - appnet

  db:
    image: mysql:8
    environment:
      - MYSQL_ROOT_PASSWORD=secret
    volumes:
      - mysql-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      retries: 5
    networks:
      - appnet

volumes:
  mysql-data:

networks:
  appnet:
    driver: bridge
```

### Compose commands

```bash
docker compose up                       # start foreground
docker compose up -d                    # start background
docker compose up --build               # rebuild images first
docker compose up -d --scale web=3      # scale service to 3 instances
docker compose down                     # stop + remove containers + network
docker compose down -v                  # also remove volumes
docker compose stop                     # stop without removing
docker compose start                    # start stopped containers
docker compose ps                       # list service containers
docker compose logs                     # all logs
docker compose logs -f web              # follow specific service
docker compose exec web bash            # shell in running container
docker compose build                    # rebuild images
```

---

## Load balancing with Nginx

### nginx.conf

```nginx
upstream flask_app {
    server flask-app-1:5000;      # round robin (default)
    server flask-app-2:5000;
    server flask-app-3:5000;
}

server {
    listen 80;
    location / {
        proxy_pass http://flask_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Load balancing algorithms

```nginx
upstream backend {
    # Round robin — default, no keyword needed
    server app1:5000;
    server app2:5000;
}

upstream backend {
    least_conn;              # least connections
    server app1:5000;
    server app2:5000;
}

upstream backend {
    ip_hash;                 # session persistence
    server app1:5000;
    server app2:5000;
}

upstream backend {
    server app1:5000 weight=3;   # weighted
    server app2:5000 weight=1;
}
```

### Compose with Nginx load balancer

```yaml
version: '3.8'
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - flask-app
    networks:
      - appnet

  flask-app:
    build: .
    networks:
      - appnet
    # no port mapping — internal only

networks:
  appnet:
```

```bash
# Scale at runtime
docker compose up -d --scale flask-app=3
```

---

## Full run command reference

```bash
docker run -d \
  --name myapp \
  -p 80:5000 \
  -v myapp-data:/app/data \
  -v $(pwd)/config:/app/config \
  -e APP_ENV=production \
  --env-file .env \
  --network appnet \
  --restart unless-stopped \
  myapp:latest
```