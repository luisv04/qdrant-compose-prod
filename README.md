# Qdrant - Servicio de Producción

Servicio de Qdrant desplegado con Docker Compose V2, configurado para uso interno en infraestructura local.

## Requisitos

- Docker Engine 20.10+
- Docker Compose V2 (`docker compose`, no `docker-compose`)

## Configuración

1. Copia el archivo de ejemplo de variables de entorno:
   ```bash
   cp .env.example .env
   ```

2. (Opcional) Edita `.env` si necesitas cambiar puertos o nivel de logging.

## Uso

### Iniciar el servicio

```bash
docker compose up -d
```

### Verificar estado

```bash
docker compose ps
```

### Verificar salud del servicio

```bash
curl http://127.0.0.1:6333/health
```

O verificar los logs:

```bash
docker compose logs -f qdrant
```

### Detener el servicio

```bash
docker compose down
```

## Acceso

- **HTTP API**: `http://127.0.0.1:6333`
- **gRPC**: `127.0.0.1:6334`
- **Dashboard**: `http://127.0.0.1:6333/dashboard`

El servicio está expuesto **solo en localhost** (127.0.0.1) para uso interno.

## Persistencia

Los datos se almacenan en `./data/qdrant` y se montan en `/qdrant/storage` dentro del contenedor.

## Healthcheck

El servicio incluye un healthcheck que verifica el endpoint `/health` cada 30 segundos. El contenedor se considera saludable después de 40 segundos desde el inicio.
