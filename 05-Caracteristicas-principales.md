## Proxy Interceptor

El interceptor te permite capturar, inspeccionar y modificar tráfico HTTP/HTTPS en tiempo real.

### Modos de Operación

BlackWire soporta múltiples modos de proxy:

| Modo | Descripción | Uso |
|------|-------------|-----|
| **Regular** | Proxy HTTP(S) estándar | Testing web apps, APIs |
| **Upstream** | Forward requests a otro proxy | Cadena de proxies |
| **SOCKS5** | Proxy SOCKS5 | Tunneling, Tor |
| **Reverse** | Reverse proxy mode | Interceptar tráfico a servidor específico |
| **Transparent** | Transparent proxy | Red-level interception |

### Habilitar Intercept

1. Ve a la pantalla **Proxy** → sub-pestaña **Intercept**
2. Activa **"Intercept Requests"** o **"Intercept Responses"**
3. Navega en tu navegador
4. Cada request/response se pausa para edición

**Opciones:**
- **Forward**: Envía el request sin modificar
- **Drop**: Descarta el request (no se envía)
- **Edit**: Modifica headers, body, método, URL

### Scope Rules

Define qué tráfico interceptar:

```
# Include only
*.example.com/*

# Exclude específico
*.google.com/*

# Regex patterns
/api/v[0-9]+/.*
```

**Tipos de reglas:**
- **Include**: Solo intercepta URLs matching
- **Exclude**: Ignora URLs matching

---

## Repeater

Reenvía requests capturados para pruebas iterativas.

### Features

- **Modificación completa**: Edita método, URL, headers, body
- **Historial de navegación**: Botones atrás/adelante
- **Auto-guardado**: Requests guardados automáticamente
- **Redirect handling**:
  - No Redirect: Manual control
  - Auto Follow: Sigue redirects automáticamente
- **Pretty Print**: Formateo de JSON, XML, HTML

### Workflow Típico

1. Captura request en History
2. Click derecho → "Send to Repeater"
3. Modifica parámetros/headers
4. Click **"Send"**
5. Inspecciona response
6. Ajusta y reenvía iterativamente

### Keyboard Shortcuts

- `Ctrl + Enter` - Send request
- `Ctrl + ←` - Navigate back
- `Ctrl + →` - Navigate forward

---

## HTTPQL - Query Language

HTTPQL es un lenguaje de consulta inspirado en Caido para filtrar requests.

### Syntax Básica

```
campo operador valor
```

### Campos Disponibles

**Request:**
- `req.method` - Método HTTP (GET, POST, etc.)
- `req.host` - Hostname
- `req.path` - Path + query string
- `req.port` - Puerto
- `req.ext` - Extensión del archivo (`.js`, `.css`)
- `req.query` - Query string completo
- `req.raw` - Request completo (headers + body)
- `req.len` - Tamaño del request
- `req.tls` - Boolean - si usa HTTPS

**Response:**
- `resp.code` - Status code
- `resp.raw` - Response completo
- `resp.len` - Tamaño de la response

### Operadores

**String:**
- `eq` - Igual a
- `ne` - No igual a
- `cont` - Contiene
- `ncont` - No contiene
- `like` - Similar (case-insensitive)
- `nlike` - No similar
- `regex` - Regex match
- `nregex` - Regex no match

**Numéricos:**
- `eq` - Igual
- `ne` - No igual
- `gt` - Mayor que
- `gte` - Mayor o igual
- `lt` - Menor que
- `lte` - Menor o igual

**Lógicos:**
- `AND` - Y lógico
- `OR` - O lógico
- `NOT` - Negación

### Ejemplos

```httpql
# Filtrar por método
req.method eq GET

# Filtrar por host
req.host cont example.com

# Status codes de error
resp.code gte 400

# Combinar condiciones
req.method eq POST AND resp.code eq 200

# Usar regex
req.path regex /api/v[0-9]+/users

# Negar condiciones
NOT req.host cont google.com

# Agrupar con paréntesis
(req.method eq POST OR req.method eq PUT) AND resp.code lt 300

# Filtrar por extensión
req.ext eq js

# Filtrar por tamaño
resp.len gt 10000

# Solo HTTPS
req.tls eq true
```

### Filter Presets

Guarda queries frecuentes:

1. Escribe una query HTTPQL
2. Click **"Save Preset"**
3. Dale un nombre (ej. "POST Errors")
4. Accede desde el dropdown "Filter Presets"

---

## History & Site Map

### History View

Tabla cronológica de todos los requests capturados.

**Columnas:**
- Método HTTP
- Host
- Path
- Status code
- Size
- Timestamp

**Context Menu (click derecho):**
- Send to Repeater
- Send to Intruder
- Add to Collection
- Compare (A) / Compare (B)
- Add Host to Scope
- Delete

### Site Map View

Vista jerárquica en árbol de endpoints.

**Estructura:**
```
example.com
├── /api
│   ├── /v1
│   │   ├── /users
│   │   └── /posts
│   └── /v2
├── /static
│   ├── /css
│   └── /js
└── /admin
```

**Features:**
- Conteo de requests por nodo
- Badges con métodos HTTP vistos
- Click en nodo → ver sus requests
- Click en request → ver detalle completo

---

## Compare

Compara dos requests/responses lado a lado con diff visual.

### Workflow

1. Click derecho en un request → **"Compare (A)"**
2. Click derecho en otro → **"Compare (B)"**
3. Ve a la tab **Compare**
4. Alterna entre vista Request/Response
5. Las diferencias se resaltan:
   - Verde = Añadido
   - Rojo = Eliminado

**Algoritmo**: Usa Longest Common Subsequence (LCS) para diff preciso.

**Casos de uso:**
- Comparar responses antes/después de modificar request
- Detectar diferencias sutiles en headers
- Analizar cambios en payloads JSON

---

## Projects Management

### Qué es un Proyecto

Un proyecto es un workspace aislado que contiene:
- HTTP history
- Repeater requests
- Collections
- Session rules
- Filter presets
- Scope configuration

**Storage**: Cada proyecto tiene su propia base de datos SQLite en `projects/{project_name}/blackwire.db`, junto a un `config.json`.

### Crear Proyecto

1. Tab **Projects** → **"Create New Project"**
2. Nombre y descripción
3. Click **"Create"**

### Cambiar Proyecto Activo

1. Tab **Projects** → Click en el proyecto deseado (el badge de proyecto activo en la barra de estado se actualiza)

### Exportar/Importar

**Exportar:**
1. Click **"↑ ▼"** junto al proyecto
2. Selecciona formato:
   - **Blackwire Format**: JSON completo
   - **Burp Suite XML**: Compatible con Burp Pro

**Importar:**
1. Click **"↓ ▼"** junto al proyecto destino
2. Modos:
   - **Merge**: Combina con datos existentes
   - **Replace**: Sobrescribe todo
   - **Burp XML**: Importa desde Burp Suite

### Eliminar Proyecto

1. Tab **Projects** → Click derecho en proyecto
2. **"Delete Project"** → Confirmar

**Advertencia:** Esto elimina permanentemente todos los datos del proyecto.