## Descripción General del Sistema

### Arquitectura Estándar (Modo Desarrollo)

```
┌──────────────────────────────────────────────────────────────┐
│                        Navegador                             │
│                    (Interfaz de usuario)                     │
└───────────────────────────┬──────────────────────────────────┘
                            │ HTTP
                            ↓
┌──────────────────────────────────────────────────────────────┐
│                  FastAPI Server (:5000)                       │
├───────────────────────┬──────────────────────────────────────┤
│   Frontend            │   Backend API                         │
│   - App.jsx (React)   │   - /api/projects                    │
│   - themes.js         │   - /api/proxy                       │
│   - Compiled JS       │   - /api/history                     │
│                       │   - /api/extensions                   │
└───────────────────────┴────────────────┬─────────────────────┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
                    ↓                    ↓                    ↓
         ┌──────────────────┐  ┌─────────────────┐  ┌──────────────┐
         │   mitmproxy      │  │   SQLite DB     │  │  Sistema     │
         │   Proxy Engine   │  │   por Projecto  │  │     De       │
         │   (:8080)        │  │                 │  │  Extensiones │
         └──────────────────┘  └─────────────────┘  └──────────────┘
                    │
                    │ Intercepta
                    ↓
         ┌──────────────────────┐
         │   Web App Objetivo   │
         └──────────────────────┘
```

> **Nota**: Para la arquitectura de la versión desktop (Tauri + Docker), ver: **[Blackwire-compile](https://github.com/yourusername/Blackwire-compile)**

---

## Arquitectura de Componentes

### 1. FastAPI Backend (`backend/main.py`)

**Responsabilidades:**
- Serve frontend (HTML + compiled React)
- RESTful API endpoints
- Manage mitmproxy subprocess
- Handle WebSocket connections for real-time updates
- Manage projects and SQLite databases
- Load and execute extensions

**Características claves:**
- **CORS middleware**: Permite local development
- **GZip middleware**: Compress responses
- **Async/await**: Non-blocking I/O
- **Pydantic models**: Request/response validation

**Endpoints Principales:**
```python
/api/projects          # CRUD de proyectos
/api/proxy             # Control del proxy (start/stop)
/api/history           # HTTP history
/api/repeater          # Repeater requests
/api/collections       # Collections CRUD
/api/extensions        # Extensions management
/api/session-rules     # Session rules
/api/compare           # Compare requests
/api/webhooksite       # Webhook.site integration
```

### 2. mitmproxy Integration

**Cómo funciona:**

1. Backend spawns mitmproxy as subprocess
2. mitmproxy loads addon script (`backend/proxy_addon.py`)
3. Addon intercepts HTTP flows
4. Flows are saved to SQLite
5. Real-time updates via WebSocket

**Addon Hooks:**
```python
class BlackwireAddon:
    def request(self, flow: http.HTTPFlow):
        # Llamado for every request
        # Save to DB, apply extensions

    def response(self, flow: http.HTTPFlow):
        # Llamado for every response
        # Save to DB, apply extensions

    def websocket_message(self, flow: http.HTTPFlow):
        # Llamado for WebSocket messages
```

**Extension Integration:**

```python
# In addon
for ext in extensions:
    if ext.enabled:
        ext.on_request(flow, config, full_config)
```

### 3. Frontend (React SPA)

**Architecture:**
```
App.jsx (5400+ lines)
├── State Management (useState, useEffect)
├── API Layer (fetch wrappers)
├── Components
│   ├── Projects
│   ├── History
│   │   ├── HTTP History
│   │   ├── Site Map
│   │   └── WebSocket Viewer
│   ├── Repeater
│   ├── Intruder
│   ├── Collections
│   ├── Extensions
│   ├── Cipher
│   ├── Compare
│   └── Git
└── Dynamic Extension UIs
```

**State Flow:**
```
User Action → API Call → Backend → Database → Response → State Actualizar → Re-render
```

**WebSocket Flow:**
```
New Request → mitmproxy → Addon → WebSocket → Frontend → Actualizar History
```

### 4. SQLite Schema

**Location**: `projects/{project_name}/data.db`

**Tables:**

```sql
-- HTTP History
CREATE TABLE requests (
    id INTEGER PRIMARY KEY,
    method TEXT,
    url TEXT,
    headers TEXT,          -- JSON
    body TEXT,
    response_status INTEGER,
    response_headers TEXT, -- JSON
    response_body TEXT,
    timestamp TEXT,
    request_type TEXT,     -- 'http' or 'websocket'
    tags TEXT,             -- JSON array
    notes TEXT,
    saved INTEGER,
    in_scope INTEGER,
    hash TEXT UNIQUE
);

-- Repeater
CREATE TABLE repeater (
    id INTEGER PRIMARY KEY,
    method TEXT,
    url TEXT,
    headers TEXT,          -- JSON
    body TEXT,
    response_status INTEGER,
    response_headers TEXT,
    response_body TEXT,
    redirect_mode TEXT,
    redirect_chain TEXT,   -- JSON array
    timestamp TEXT
);

-- Collections
CREATE TABLE collections (
    id INTEGER PRIMARY KEY,
    name TEXT,
    description TEXT,
    created_at TEXT
);

CREATE TABLE collection_items (
    id INTEGER PRIMARY KEY,
    collection_id INTEGER,
    order_index INTEGER,
    method TEXT,
    url TEXT,
    headers TEXT,
    body TEXT,
    var_extracts TEXT,     -- JSON array
    FOREIGN KEY (collection_id) REFERENCES collections(id)
);

-- Session Rules
CREATE TABLE session_rules (
    id INTEGER PRIMARY KEY,
    enabled INTEGER,
    name TEXT,
    when_trigger TEXT,     -- 'request' or 'response'
    target TEXT,           -- 'body' or 'headers'
    regex TEXT,
    group_num INTEGER,
    variable TEXT
);

-- Presets de Filtros
CREATE TABLE filter_presets (
    id INTEGER PRIMARY KEY,
    name TEXT,
    query TEXT
);
```

### 5. Extensions System

**Discovery Flow:**

```python
# 1. Scan directory
for file in backend/extensions/*.py:
    # 2. Load metadata
    EXTENSION_META = {
        "name": "...",
        "ui_schema": {...},
        "default_config": {...}
    }

    # 3. If .ui.jsx exists
    if exists(file.stem + ".ui.jsx"):
        # 4. Compile with Sucrase
        sucrase compile → .compiled_ui/file.ui.js

    # 5. Register class
    Extension.on_request()
    Extension.on_response()
```

**Loading Flow:**

```python
# At proxy start
for ext_name, config in project.extensions.items():
    if config.enabled:
        # Load extension class
        ext = load_extension(ext_name)

        # Call on_load
        ext.on_load(config, full_config)

        # Register in addon
        addon.extensions.append(ext)
```

**Execution Flow:**

```python
# Para cada request
for ext in addon.extensions:
    ext.on_request(flow, ext.config, full_config)

# Proxy forwards request

# Para cada response
for ext in addon.extensions:
    ext.on_response(flow, ext.config, full_config)
```

---

## Diagramas de Flujo de Datos

### Flujo de Intercepción de Request

```
Browser Request
    │
    ↓
mitmproxy (:8080)
    │
    ├→ addon.request()
    │   ├→ Check scope
    │   ├→ Execute extensions (on_request)
    │   ├→ Save to SQLite
    │   └→ WebSocket push to frontend
    │
    ↓
Target Server
    │
    ↓
mitmproxy receives response
    │
    ├→ addon.response()
    │   ├→ Execute extensions (on_response)
    │   ├→ Actualizar SQLite
    │   └→ WebSocket push to frontend
    │
    ↓
Browser Response
```

### Flujo de Carga de UI de Extensión

```
Frontend loads
    │
    ↓
GET /api/extensions
    │
    ↓
Backend checks metadata
    │
    ├→ Has ui_schema? → Frontend renders SchemaBasedUI
    │
    ├→ Has custom_ui_file?
    │   │
    │   ↓
    │   GET /api/extensions/{name}/ui.js
    │   │
    │   ↓
    │   eval(code) → window.BlackwireExtensions[name]
    │   │
    │   ↓
    │   React.createElement(component, props)
    │
    └→ In EXTENSION_CUSTOM_COMPONENTS? → Render hardcoded component
```