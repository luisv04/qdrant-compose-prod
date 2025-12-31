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

## Operaciones Básicas

### Crear una Collection

```bash
curl -X PUT http://127.0.0.1:6333/collections/my_collection \
  -H "Content-Type: application/json" \
  -d '{
    "vectors": {
      "size": 384,
      "distance": "Cosine"
    }
  }'
```

### Listar Collections

```bash
curl http://127.0.0.1:6333/collections
```

### Obtener información de una Collection

```bash
curl http://127.0.0.1:6333/collections/my_collection
```

### Insertar puntos (vectores)

```bash
curl -X PUT http://127.0.0.1:6333/collections/my_collection/points \
  -H "Content-Type: application/json" \
  -d '{
    "points": [
      {
        "id": 1,
        "vector": [0.1, 0.2, 0.3, ...],
        "payload": {"city": "Berlin"}
      },
      {
        "id": 2,
        "vector": [0.2, 0.3, 0.4, ...],
        "payload": {"city": "London"}
      }
    ]
  }'
```

### Buscar vectores similares

```bash
curl -X POST http://127.0.0.1:6333/collections/my_collection/points/search \
  -H "Content-Type: application/json" \
  -d '{
    "vector": [0.1, 0.2, 0.3, ...],
    "limit": 5
  }'
```

### Obtener puntos por ID

```bash
curl http://127.0.0.1:6333/collections/my_collection/points?ids=1,2
```

### Eliminar puntos

```bash
curl -X POST http://127.0.0.1:6333/collections/my_collection/points/delete \
  -H "Content-Type: application/json" \
  -d '{
    "points": [1, 2]
  }'
```

### Eliminar una Collection

```bash
curl -X DELETE http://127.0.0.1:6333/collections/my_collection
```

### Consultar con filtros

```bash
curl -X POST http://127.0.0.1:6333/collections/my_collection/points/scroll \
  -H "Content-Type: application/json" \
  -d '{
    "filter": {
      "must": [
        {
          "key": "city",
          "match": {
            "value": "Berlin"
          }
        }
      ]
    },
    "limit": 10
  }'
```

**Nota**: Reemplaza `my_collection` con el nombre de tu collection y ajusta los vectores según la dimensión configurada en tu collection.
