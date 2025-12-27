# MongoDB Docker Setup

This project provides a simple MongoDB setup using Docker Compose.

## Prerequisites

- Docker
- Docker Compose

## Configuration

The service is defined in `docker-compose-mongodb.yml`.

- **Service Name:** `mongodb`
- **Image:** `mongo:latest`
- **Port:** `27017`
- **Container Name:** `mongodb`

### Credentials

- **Username:** `admin`
- **Password:** `password123`

## Usage

### Start the Service

Run the following command to start the MongoDB container in detached mode:

```bash
docker compose -f docker-compose-mongodb.yml up -d
```

### Stop the Service

To stop the container:

```bash
docker compose -f docker-compose-mongodb.yml down
```

### Data Persistence

Data is persisted in the local `./mongo_data` directory mapped to `/data/db` inside the container.
