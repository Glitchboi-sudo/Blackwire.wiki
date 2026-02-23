
Full API documentation available at http://localhost:5000/docs when running.

## Proyectos

### GET /api/projects
Listar todos projects.

**Response:**
```json
{
  "projects": [
    {
      "name": "my-project",
      "description": "Test project",
      "created_at": "2024-01-01T00:00:00"
    }
  ]
}
```

### POST /api/projects
Crear nuevo project.

**Request:**
```json
{
  "name": "my-project",
  "description": "Test project"
}
```

**Response:**
```json
{
  "status": "created",
  "name": "my-project"
}
```

### DELETE /api/projects/{name}
Eliminar project.

---

## Proxy

### GET /api/proxy/status
Obtener proxy status.

**Response:**
```json
{
  "running": true,
  "port": 8080,
  "mode": "regular"
}
```

### POST /api/proxy/start
Start proxy.

**Request:**
```json
{
  "port": 8080,
  "mode": "regular",
  "args": ""
}
```

### POST /api/proxy/stop
Stop proxy.

---

## Historial

### GET /api/history
Obtener HTTP history.

**Parámetros de consulta:**
- `limit` - Máximo de resultados (default: 100)
- `offset` - Offset de paginación
- `query` - Filtro HTTPQL

**Response:**
```json
{
  "requests": [
    {
      "id": 1,
      "method": "GET",
      "url": "https://example.com",
      "response_status": 200,
      "timestamp": "2024-01-01T00:00:00"
    }
  ]
}
```

### GET /api/history/{id}
Obtener single request details.

### DELETE /api/history/{id}
Eliminar request.

---

## Repeater

### GET /api/repeater
Obtener all saved repeater requests.

### POST /api/repeater
Guardar request del repeater.

**Request:**
```json
{
  "method": "GET",
  "url": "https://example.com",
  "headers": {"User-Agent": "Custom"},
  "body": ""
}
```

### POST /api/repeater/send
Enviar request y obtener response.

---

## Colecciones

### GET /api/collections
Listar colecciones.

### POST /api/collections
Create collection.

### GET /api/collections/{id}/items
Obtener collection items.

### POST /api/collections/{id}/items
Agregar elemento to collection.

---

## Extensiones

### GET /api/extensions
Obtener all extensions metadata.

### PUT /api/extensions/{name}
Actualizar extension config.

### GET /api/extensions/{name}/ui.js
Obtener compiled dynamic UI (if exists).

---

<a name="wiki-troubleshooting"></a>
