# Sistema de Extensiones

El sistema de extensiones permite crear plugins en Python puro que manipulan el tráfico HTTP y se configuran con formularios generados automáticamente. Cada extensión tiene **acceso completo a `mitmproxy.http.HTTPFlow`**: puede leer y reescribir cualquier parte de una request o response sin restricción.

El cargador vive en `backend/utils/extensions_loader.py` y las extensiones en `backend/extensions/`. La UI de cada extensión se **genera automáticamente** a partir de `EXTENSION_META["ui_schema"]` y la **renderiza la app de escritorio nativa** (PySide6/Qt). Para el panorama general de la arquitectura, ver [08 — Arquitectura](08-Arquitectura).

## Tipos de extensiones

Desde la v2.0.0, el **único tipo de extensión soportado es Schema-Driven**: Python puro, con la UI auto-generada desde `ui_schema` y renderizada por la app de escritorio.

Las antiguas extensiones basadas en archivos `.ui.jsx` (**"Dynamic JSX"** y **"Custom React"**) fueron **eliminadas en la v2.0.0** junto con el frontend web. Con ellas desaparecieron `window.BlackwireExtensions`, la compilación de `.ui.jsx` en el cargador, el endpoint `GET /api/extensions/{name}/ui.js` y el panel genérico "Extensions". **Toda extensión nueva debe usar Schema-Driven.**

Las dos extensiones realmente útiles de aquel esquema se re-integraron como **herramientas nativas** en la pestaña **Herramientas** de la app de escritorio:

- **Match & Replace** — edita las reglas de la extensión `match_replace`.
- **Webhook.site** — captura e inspecciona requests enviadas a un token de webhook.site.

---

## Ciclo de vida de una extensión

### Descubrimiento

`load_extension_metadata()` (en `backend/utils/extensions_loader.py`):

1. Escanea `backend/extensions/*.py` (ignora `__init__.py` y los que empiezan por `_`).
2. Lee `EXTENSION_META` de cada archivo.
3. Expone los metadatos en `GET /api/extensions`.

> El descubrimiento ya **no** compila ningún JSX: la UI se construye por completo a partir de `ui_schema`.

### Carga

1. El usuario habilita la extensión desde la app de escritorio.
2. Su config se guarda en `projects/{proyecto}/config.json` y se sincroniza al proxy (`update_proxy_config()`).
3. Al iniciar el proxy, el addon carga las extensiones habilitadas.
4. La app de escritorio renderiza el formulario auto-generado a partir de `ui_schema`.

### Ejecución

Cada flujo pasa por estos hooks:

```
on_load()  →  on_request()  →  [proxy reenvía]  →  on_response()
```

Los mensajes WebSocket, si tu extensión los maneja, pasan por `on_websocket_message()`.

> **Tras crear o modificar cualquier extensión: `make restart`.** El descubrimiento ocurre en el arranque, no en runtime; no hay hot-reload.

---

## Crear una extensión Schema-Driven

La UI se genera sola a partir de `ui_schema`. Es el único tipo soportado para configuración basada en formularios.

### Paso 1 — crea el archivo Python

**Archivo**: `backend/extensions/custom_header.py`

```python
"""
Custom Header Injector
Inyecta headers personalizados en requests.
"""

EXTENSION_META = {
    "name": "custom_header",
    "title": "Custom Header",
    "description": "Inyecta headers personalizados",
    "tabs": [],  # sin pestaña propia

    # UI auto-generada
    "ui_schema": {
        "type": "schema-driven",
        "fields": [
            {
                "name": "header_name",
                "label": "Header Name",
                "type": "text",
                "default": "X-Custom-Header",
                "help": "Nombre del header"
            },
            {
                "name": "header_value",
                "label": "Header Value",
                "type": "text",
                "default": ""
            }
        ]
    },

    "default_config": {
        "enabled": False,
        "header_name": "X-Custom-Header",
        "header_value": ""
    }
}

from mitmproxy import http


class CustomHeaderExtension:
    name = "custom_header"

    def on_request(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
        if not cfg.get("enabled"):
            return
        name = cfg.get("header_name")
        value = cfg.get("header_value")
        if value:
            flow.request.headers[name] = value


def register():
    return CustomHeaderExtension()
```

### Paso 2 — reinicia el servidor

```bash
make restart
```

El descubrimiento se ejecuta en el arranque, así que la extensión no aparecerá hasta reiniciar.

### Paso 3 — habilita la extensión

1. En la app de escritorio, abre la extensión "Custom Header".
2. Marca **Enabled**: la app muestra el formulario generado automáticamente a partir de tu `ui_schema`.
3. Rellena los campos del formulario.
4. A partir de ahí, todas las requests llevan ese header.

---

## Referencia de `ui_schema`

### Tipos de campo

#### Text / Password
```python
{
    "name": "api_key", "label": "API Key",
    "type": "text",  # o "password"
    "placeholder": "Enter key...", "default": "", "help": "Tu API key"
}
```

#### Number
```python
{
    "name": "timeout", "label": "Timeout (ms)",
    "type": "number", "default": 5000, "min": 1000, "max": 60000
}
```

#### Checkbox
```python
{
    "name": "enabled_logging", "label": "Enable Logging",
    "type": "checkbox", "default": True
}
```

#### Select
```python
{
    "name": "mode", "label": "Mode", "type": "select",
    "options": [
        {"value": "auto", "label": "Automatic"},
        {"value": "manual", "label": "Manual"}
    ],
    "default": "auto"
}
```

#### Textarea
```python
{
    "name": "payload", "label": "Payload Template",
    "type": "textarea", "rows": 8, "default": "{}"
}
```

---

## Referencia de hooks

Todos los hooks reciben `cfg` (la config de esta extensión) y `full_config` (la config completa del proyecto). Son opcionales: implementa solo los que necesites.

### `on_load`
```python
def on_load(self, cfg: dict, full_config: dict):
    """Llamado al cargar la extensión (arranque del proxy)."""
    pass
```

### `on_request`
```python
def on_request(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
    """Llamado ANTES de enviar cada request.
    Puedes modificar: flow.request.url / method / headers / content
    """
    pass
```

### `on_response`
```python
def on_response(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
    """Llamado DESPUÉS de recibir cada response.
    Puedes modificar: flow.response.status_code / headers / content
    """
    pass
```

### `on_websocket_message`
```python
def on_websocket_message(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
    """Llamado al recibir un mensaje WebSocket."""
    pass
```

---

## Referencia del objeto Flow

### Propiedades de la request
```python
flow.request.method          # "GET", "POST", etc.
flow.request.url             # URL completa
flow.request.pretty_host     # host sin puerto
flow.request.port            # número de puerto
flow.request.path            # path + query string
flow.request.headers         # objeto tipo diccionario
flow.request.content         # body como bytes
flow.request.text            # body como string
```

### Propiedades de la response
```python
flow.response.status_code    # código de estado HTTP
flow.response.headers        # objeto tipo diccionario
flow.response.content        # body como bytes
flow.response.text           # body como string
```

### Modificar requests
```python
flow.request.url = "https://newdomain.com/path"   # cambiar URL
flow.request.headers["X-Custom"] = "value"        # añadir header
flow.request.content = b'{"modified": true}'      # cambiar body
flow.request.method = "POST"                       # cambiar método
```

---

## Dependencias de extensiones

Si tu extensión importa una librería de terceros, **añádela a `requirements.txt`**. De lo contrario fallará silenciosamente en otros entornos donde esa dependencia no esté instalada.
