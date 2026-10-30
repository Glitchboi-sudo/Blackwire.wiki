# Arquitectura

Blackwire es un interceptor de proxy HTTP/HTTPS autoalojado y portátil. El código fue **refactorizado de un monolito a una arquitectura modular**: el backend dejó de ser un único `main.py` gigante y la UI se reescribió como una **app de escritorio nativa en PySide6/Qt**. Hoy el backend es una *app factory* delgada que registra un router por dominio, y el frontend es una app de escritorio nativa — un *shell* (`main.py`) con un widget por herramienta bajo `widgets/`.

Esta página describe cómo encajan las piezas. Si vas a contribuir código, complementa esta lectura con [09 — Desarrollo](09-Desarrollo).

## Descripción general del sistema

```
┌──────────────────────────────────────────────────────────────┐
│          App de escritorio nativa (PySide6/Qt —               │
│                    corre en el host)                          │
└───────────────────────────┬──────────────────────────────────┘
                            │ HTTP + WebSocket (/ws)
                            ↓
┌──────────────────────────────────────────────────────────────┐
│              FastAPI — backend/main.py (:5000)                │
│  app factory: registra 1 router por dominio (backend/routes/) │
└───────────────────────────┬──────────────────────────────────┘
            ┌────────────────┼─────────────────────┐
            ↓                ↓                     ↓
   ┌──────────────┐  ┌─────────────────┐  ┌────────────────┐
   │  SQLite      │  │  Sistema de     │  │  mitmproxy     │
   │ por proyecto │  │  extensiones    │  │  (proceso      │
   │ blackwire.db │  │backend/extensions│ │  separado :8080)│
   └──────────────┘  └─────────────────┘  └───────┬────────┘
                                                  │ intercepta
                                                  ↓
                                       ┌────────────────────┐
                                       │  Web App objetivo  │
                                       └────────────────────┘
```

El **proxy de mitmproxy corre en un proceso aparte** con su propio ciclo de vida. No comparte memoria con FastAPI: se comunica con el backend a través de archivos (`.proxy_config.json` y archivos `.action_*.json`). Esto significa que el proxy puede seguir interceptando aunque la API se recargue, y viceversa.

> **Versión de escritorio**: el empaquetado con **PyInstaller + Docker** vive en el directorio [`packaging/`](https://github.com/Glitchboi-sudo/Blackwire/tree/main/packaging) del mismo repositorio. El backend corre aislado en un contenedor Docker gestionado por la propia GUI (`desktop/blackwire_desktop/docker_runtime.py`), y los bundles se construyen con el workflow `.github/workflows/desktop.yml`. (El antiguo repositorio separado *Blackwire-compile* quedó obsoleto.)

---

## Backend

### `backend/main.py` — app factory (~245 líneas)

Su único trabajo es ensamblar la aplicación:

- Configura logging y el `lifespan` (inicializa la DB del proyecto activo al arrancar y detiene el proxy al salir).
- Importa los routers de `backend/routes/` y los registra con `app.include_router(...)`.
- Expone el endpoint WebSocket `/ws` para empujar actualizaciones en tiempo real a la app de escritorio.

Ya **no transpila ni sirve ningún frontend**: la app de escritorio corre en el host y consume la API por REST + WebSocket.

No contiene lógica de negocio: toda vive en los módulos de abajo.

### Módulos núcleo

| Archivo | Responsabilidad |
|---------|-----------------|
| `backend/config.py` | Paths, constantes y validadores. |
| `backend/schemas.py` | Modelos Pydantic + catálogo de operaciones Chepy (Cipher). |
| `backend/db.py` | Acceso SQLite por proyecto: `init_db`, `get_db`, `get_db_with_regex`, carga de `config.json` al estado. |
| `backend/mitm_addon.py` | Addon de mitmproxy. **Este es el archivo del proxy** (antes llamado `proxy_addon.py`). Ciclo de vida propio. |
| `backend/chepy_compat.py` | Motor del Cipher (encode/hash/crypto encadenables). |

### `backend/routes/` — un router FastAPI por dominio

Cada dominio funcional es un `APIRouter` en su propio archivo. Para añadir endpoints se crea/edita el archivo del dominio y se registra el router en `main.py` — **nunca** se añade un `@app.get` directamente en `main.py`.

```
backend/routes/
├── requests.py        # historial HTTP (CRUD, tags, notas)
├── search.py          # búsqueda + filtrado HTTPQL
├── repeater.py        # sesiones de Repeater
├── intercept.py       # intercepción manual (hold/forward/drop)
├── scope.py           # reglas de alcance (scope)
├── proxy.py           # control del proxy (start/stop, config)
├── collections.py     # colecciones + variables
├── intruder.py        # ataques de fuzzing
├── session.py         # macros y reglas de sesión
├── chepy.py           # operaciones Cipher
├── websocket.py       # mensajes WebSocket capturados
├── git.py             # integración Git
├── projects.py        # CRUD de proyectos
├── export_import.py   # import/export (compatible con Burp)
├── webhook.py         # integración Webhook.site
├── extensions.py      # metadatos y config de extensiones
├── rendering.py       # render de respuestas
├── bypass.py          # reglas de bypass del proxy
└── internal.py        # endpoints internos
```

Algunos routers reciben sus dependencias por inyección (`init_*_routes(get_db=...)`) antes de registrarse; otros importan lo que necesitan directamente. Mira `main.py` para el patrón exacto.

### `backend/services/` — estado y ciclo de vida

| Archivo | Responsabilidad |
|---------|-----------------|
| `services/state.py` | Estado mutable compartido (proyecto activo, conexiones WebSocket, config de scope/intercept/extensiones). Se accede como `state.X`. |
| `services/proxy_control.py` | Arranque/parada del proceso mitmproxy y `update_proxy_config()` (sincroniza la config al archivo que lee el addon). |

### `backend/utils/` — helpers puros

| Archivo | Responsabilidad |
|---------|-----------------|
| `utils/httpql.py` | Compilador HTTPQL → SQL. |
| `utils/scope.py` | `match_scope()` — decide si un flujo está en alcance. |
| `utils/git_manager.py` | Operaciones Git. |
| `utils/extensions_loader.py` | Descubre extensiones y lee `EXTENSION_META`. |
| `utils/bypass_manager.py` | Gestión de reglas de bypass. |
| `utils/response_optimizer.py` | Optimización/normalización de respuestas. |

### Integración con mitmproxy

1. `services/proxy_control.py` lanza mitmproxy como proceso aparte, cargándole `backend/mitm_addon.py` como addon.
2. El addon (`class BlackwireAddon`) intercepta los flujos vía sus hooks.
3. Los flujos se guardan en la DB SQLite del proyecto y se empujan a la app de escritorio por WebSocket.
4. El addon aplica las extensiones habilitadas en cada flujo.

Hooks del addon (nombres reales en `mitm_addon.py`):

```python
class BlackwireAddon:
    def request(self, flow: http.HTTPFlow):
        # cada request: scope, intercept, extensiones (on_request), guardar, push WS
    def response(self, flow: http.HTTPFlow):
        # cada response: extensiones (on_response), actualizar DB, push WS
    def websocket_message(self, flow: http.HTTPFlow):
        # mensajes WebSocket: extensiones (on_websocket_message)
```

---

## App de escritorio

La UI es una **app de escritorio nativa en PySide6/Qt** que corre en el host y consume el backend por REST (`http://127.0.0.1:5000`) y WebSocket (`ws://127.0.0.1:5000/ws`). No hay navegador, ni bundler, ni transpilación.

### Estructura

```
desktop/blackwire_desktop/
├── main.py              # shell: ThemeManager, docks, menús (QMainWindow/QDockWidget)
├── api.py               # cliente REST — el ÚNICO límite HTTP de la app
├── ws_client.py         # cliente WebSocket (/ws) para actualizaciones en vivo
├── docker_runtime.py    # gestiona el contenedor del backend en builds empaquetados
├── backend_server.py    # arranca uvicorn en desarrollo
├── widgets/             # un widget por herramienta
└── …                    # módulos de lógica cliente (abajo)
```

Módulos de lógica del lado cliente: `httpql.py`, `sitemap.py`, `diff.py`, `intruder.py`, `sensitive.py`, `jwt_tool.py`, `rawhttp.py`, `themes.py` (17 temas + QSS + densidad) y `commands.py` (paleta de comandos Ctrl+K). El lanzador es `desktop/run.py`.

### Flujo de estado

```
Acción del usuario → api.py (REST) → backend → DB
                  → respuesta → actualiza el widget correspondiente
```

### Flujo WebSocket (tiempo real)

```
Nuevo flujo → mitmproxy → mitm_addon → backend → /ws → ws_client.py
            → la app antepone (prepend) la fila en la tabla virtualizada del historial
```

### Renderizado seguro

El contenido interceptado (requests/responses) se muestra siempre como **texto plano** (`setPlainText`), nunca como HTML. Esto elimina de raíz la clase de ataques XSS/render que existía en la UI web.

---

## Esquema SQLite

Cada proyecto tiene su propia base de datos en `projects/{nombre}/blackwire.db` (más un `config.json` con scope, intercept y config de extensiones). El esquema lo crea `init_db()` en `backend/db.py` — esa es la fuente de verdad; abajo está el resumen.

### Tablas

| Tabla | Para qué |
|-------|----------|
| `requests` | Historial HTTP/WebSocket completo. |
| `repeater` | Sesiones guardadas del Repeater. |
| `webhook_requests` | Requests capturadas por la integración Webhook.site. |
| `collections` / `collection_items` | Colecciones y sus items. |
| `filter_presets` | Filtros HTTPQL guardados. |
| `bypass_rules` | Reglas de bypass del proxy. |
| `intruder_attacks` | Ataques de fuzzing y sus resultados. |
| `session_macros` / `session_rules` | Macros y reglas de sesión. |

### Tablas principales

```sql
-- Historial HTTP/WebSocket
CREATE TABLE requests (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    method TEXT NOT NULL, url TEXT NOT NULL,
    headers TEXT NOT NULL, body TEXT,
    response_status INTEGER, response_headers TEXT, response_body TEXT,
    timestamp TEXT NOT NULL,
    request_type TEXT DEFAULT 'http',   -- 'http' o 'websocket'
    tags TEXT DEFAULT '[]',             -- array JSON
    notes TEXT,
    saved INTEGER DEFAULT 0,
    in_scope INTEGER DEFAULT 1,
    hash TEXT UNIQUE
);

-- Repeater (la columna `history` guarda el timeline de respuestas)
CREATE TABLE repeater (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL, method TEXT NOT NULL, url TEXT NOT NULL,
    headers TEXT NOT NULL, body TEXT,
    created_at TEXT NOT NULL,
    last_response TEXT,
    history TEXT
);

-- Colecciones (los items usan `position`, no order_index)
CREATE TABLE collections (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL, description TEXT DEFAULT '', created_at TEXT NOT NULL
);
CREATE TABLE collection_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    collection_id INTEGER NOT NULL,
    position INTEGER NOT NULL,
    method TEXT NOT NULL, url TEXT NOT NULL,
    headers TEXT NOT NULL DEFAULT '{}', body TEXT,
    var_extracts TEXT DEFAULT '[]',
    created_at TEXT NOT NULL,
    FOREIGN KEY (collection_id) REFERENCES collections(id) ON DELETE CASCADE
);

-- Reglas de sesión
CREATE TABLE session_rules (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    enabled INTEGER DEFAULT 1, name TEXT NOT NULL,
    when_stage TEXT NOT NULL,     -- 'request' o 'response'
    target TEXT NOT NULL,         -- 'body' o 'headers'
    header_name TEXT,
    regex_pattern TEXT NOT NULL,
    extract_group INTEGER DEFAULT 1,
    variable_name TEXT NOT NULL,
    created_at TEXT NOT NULL
);

-- Presets de filtros HTTPQL
CREATE TABLE filter_presets (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE, query TEXT NOT NULL,
    ast_json TEXT NOT NULL, created_at TEXT NOT NULL
);
```

La tabla `requests` lleva índices sobre `saved`, `in_scope`, `request_type`, `timestamp`, `response_status` e `id DESC` para mantener el historial ágil.

---

## Flujo de intercepción de una request

```
Request del navegador
    │
    ↓
mitmproxy (:8080)
    │
    ├→ BlackwireAddon.request()
    │   ├→ comprueba scope
    │   ├→ intercepción manual (si está activa: hold/forward/drop)
    │   ├→ aplica extensiones (on_request)
    │   ├→ guarda en SQLite
    │   └→ push por WebSocket a la app de escritorio
    │
    ↓
Servidor objetivo
    │
    ↓
mitmproxy recibe la response
    │
    ├→ BlackwireAddon.response()
    │   ├→ aplica extensiones (on_response)
    │   ├→ actualiza SQLite
    │   └→ push por WebSocket a la app de escritorio
    │
    ↓
Response al navegador
```

## Flujo de carga de la UI de una extensión

```
La app de escritorio pide GET /api/extensions
    │
    ↓
extensions_loader lee EXTENSION_META de cada extensión
    │
    └→ ui_schema → la app de escritorio renderiza el formulario auto-generado
```

Detalles del sistema de extensiones en [07 — Sistema de Extensiones](07-Sistema-de-Extensiones).
