# Keycloak with PostgreSQL - Docker Setup

This repository contains a Docker Compose configuration for running Keycloak with PostgreSQL database backend and SSL/TLS support.

## Prerequisites

- Docker and Docker Compose installed
- SSL certificates for `auth.computerservice-wolf.com`:
  - `auth.computerservice-wolf.com.pem` (certificate file)
  - `auth.computerservice-wolf.com-key.pem` (private key file)
- Environment variables configured (see Configuration section)

## Configuration

Create a `.env` file in the same directory as `docker-compose.yml` with the following variables:

```env
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=your_postgres_password
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=your_admin_password
```

**Important:** Replace the password values with secure passwords.

## Starting the Services

To start Keycloak and PostgreSQL in detached mode (running in the background):

```bash
docker compose up -d
```

To start with logs visible in the terminal:

```bash
docker compose up
```

### Verify Services are Running

Check the status of the containers:

```bash
docker compose ps
```

View logs:

```bash
# View logs from all services
docker compose logs

# View logs from a specific service
docker compose logs keycloak
docker compose logs postgres

# Follow logs in real-time
docker compose logs -f
```

## Accessing Keycloak

Once the services are running, you can access Keycloak at:

- **HTTPS (recommended):** https://auth.computerservice-wolf.com:8445
- **HTTP:** http://auth.computerservice-wolf.com:8085

Login with the admin credentials you set in the `.env` file.

## Stopping the Services

To stop the services while keeping the containers:

```bash
docker compose stop
```

To stop and remove the containers (volumes are preserved):

```bash
docker compose down
```

To stop and remove everything including volumes (⚠️ **this will delete your database**):

```bash
docker compose down -v
```

## Restarting Services

To restart all services:

```bash
docker compose restart
```

To restart a specific service:

```bash
docker compose restart keycloak
docker compose restart postgres
```

## Updating Services

To pull the latest images and restart:

```bash
docker compose pull
docker compose up -d
```

## Troubleshooting

### Check container health

```bash
docker compose ps
```

### View detailed logs

```bash
docker compose logs --tail=100 keycloak
```

### Access container shell

```bash
docker compose exec keycloak bash
docker compose exec postgres bash
```

### Reset everything

If you need to start fresh (⚠️ **this will delete all data**):

```bash
docker compose down -v
docker compose up -d
```

## Network Configuration

- **Keycloak HTTP Port:** 8085 (mapped to container port 8080)
- **Keycloak HTTPS Port:** 8445 (mapped to container port 8443)
- **Network:** `keycloak_network` (bridge)

## Volumes

- `postgres_data`: PostgreSQL data persistence

## References

- [Keycloak Docker Documentation](https://www.keycloak.org/server/containers)
- [PostgreSQL Docker Image](https://hub.docker.com/_/postgres)
