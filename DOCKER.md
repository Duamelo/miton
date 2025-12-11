# Docker Deployment Guide

This guide explains how to build and run the application using Docker.

## Prerequisites

- Docker installed on your system
- Docker Compose installed (usually comes with Docker Desktop)

## Quick Start

### Build and run with Docker Compose

```bash
# Build and start the container
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the container
docker-compose down
```

### Build and run with Docker directly

```bash
# Build the image
docker build -t mitonwe-app .

# Run the container
docker run -p 3000:3000 --name mitonwe-app mitonwe-app

# Run in detached mode
docker run -d -p 3000:3000 --name mitonwe-app mitonwe-app
```

## Access the Application

Once the container is running, access the application at:
- http://localhost:3000

## Environment Variables

If you need to set environment variables, you can:

1. **Using docker-compose.yml**: Add them to the `environment` section
2. **Using .env file**: Create a `.env` file and reference it in docker-compose.yml
3. **Using Docker run**: `docker run -p 3000:3000 -e NODE_ENV=production mitonwe-app`

## Useful Commands

```bash
# Rebuild the image
docker-compose build --no-cache

# Restart the container
docker-compose restart

# Stop and remove containers, networks
docker-compose down

# View container status
docker-compose ps

# Execute commands inside the container
docker-compose exec nextjs sh

# View container logs
docker-compose logs -f nextjs
```

## Production Considerations

1. **Environment Variables**: Make sure to set all required environment variables
2. **Reverse Proxy**: Consider using nginx or traefik as a reverse proxy
3. **SSL/TLS**: Set up SSL certificates for HTTPS
4. **Monitoring**: Add monitoring and logging solutions
5. **Backup**: Set up regular backups if using persistent storage

## Troubleshooting

### Container won't start
- Check logs: `docker-compose logs nextjs`
- Verify port 3000 is not already in use
- Ensure Docker has enough resources allocated

### Build fails
- Clear Docker cache: `docker system prune -a`
- Rebuild without cache: `docker-compose build --no-cache`

### Application not accessible
- Check if container is running: `docker-compose ps`
- Verify port mapping: `docker-compose port nextjs 3000`
- Check firewall settings

