# maugame-deploy

Repository for managing and deploying **maugame** Docker containers. This repository uses Docker Compose to pull images and launch containers for the project.

---

## Prerequisites

Before using this repository, make sure you have installed:

- [Docker](https://www.docker.com/get-started) (latest version recommended)  
- [Docker Compose](https://docs.docker.com/compose/install/)  

---

## Setup & Deployment

### 1. Download Docker Images

    docker-compose pull

This command downloads the latest versions of all images defined in your `docker-compose.yml`.

### 2. Launch Containers

    docker-compose up -d

- `-d` runs the containers in detached mode.  
- To view logs:  

    docker-compose logs -f

### 3. Stop Containers

    docker-compose down

This stops and removes the containers but keeps your volumes intact.

---

## Common Commands

| Command | Description |
|---------|-------------|
| `docker-compose pull` | Download or update all images |
| `docker-compose up -d` | Start containers in background |
| `docker-compose down` | Stop containers |
| `docker-compose logs -f` | Follow container logs in real-time |
| `docker-compose restart` | Restart containers |