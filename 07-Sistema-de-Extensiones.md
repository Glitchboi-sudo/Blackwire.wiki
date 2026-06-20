# Sistema de Extensiones

El sistema de extensiones permite crear plugins en Python que manipulan el tráfico HTTP, agregan pestañas personalizadas a la UI y se configuran con formularios generados automáticamente. Cada extensión tiene **acceso completo a `mitmproxy.http.HTTPFlow`**: puede leer y reescribir cualquier parte de una request o response sin restricción.

El cargador vive en `backend/utils/extensions_loader.py` y las extensiones en `backend/extensions/`. Para el panorama general de la arquitectura, ver [08 — Arquitectura](08-Arquitectura).

## Tipos de extensiones

En orden de preferencia para trabajo nuevo:

| Tipo | UI | Complejidad | Caso de uso |
|------|----|-----|-------------|
| **Schema-Driven** | Auto-generada desde `ui_schema` | Baja | Formularios simples (inputs, checkboxes, selects). **Preferido.** |
| **Dynamic JSX** | Archivo `.ui.jsx` junto al `.py` | Media | UIs complejas sin recompilar el frontend. |
| **Custom React** | Componente hardcoded en el frontend | Alta | Legacy. Evítalo para extensiones nuevas. |

---

## Ciclo de vida de una extensión

### Descubrimiento

`load_extension_metadata()` (en `backend/utils/extensions_loader.py`):

1. Escanea `backend/extensions/*.py` (ignora `__init__.py` y los que empiezan por `_`).
2. Lee `EXTENSION_META` de cada archivo.
3. Si existe un `.ui.jsx` con el mismo nombre, lo **compila con Sucrase vía `node`** a `.ui.js` (ya **no** usa `npx`).
4. Expone los metadatos en `GET /api/extensions`.

### Carga

1. El usuario habilita la extensión en la pestaña **Extensions**.
2. Su config se guarda en `projects/{proyecto}/config.json` y se sincroniza al proxy (`update_proxy_config()`).
3. Al iniciar el proxy, el addon carga las extensiones habilitadas.
4. El frontend renderiza su UI (schema-driven o dynamic).

### Ejecución

Cada flujo pasa por estos hooks:

```
on_load()  →  on_request()  →  [proxy reenvía]  →  on_response()
```

> **Tras crear o modificar cualquier extensión: `make restart`.** El descubrimiento ocurre en el arranque, no en runtime; no hay hot-reload.

---

## Crear una extensión Schema-Driven

La UI se genera sola a partir de `ui_schema`. Es el tipo preferido para configuración basada en formularios.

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

### Paso 3 — habilita la extensión

1. Pestaña **Extensions** → busca "Custom Header".
2. Marca **Enabled**.
3. Configura los campos del formulario.
4. A partir de ahí, todas las requests llevan ese header.

---

## Crear una extensión Dynamic JSX

Cuando necesitas una UI más rica que un formulario, escribes un `.ui.jsx` junto al `.py`. El backend lo compila al reiniciar; no hace falta tocar `App.jsx` ni recompilar el frontend.

### Paso 1 — crea el archivo Python

**Archivo**: `backend/extensions/headers_injector.py`

```python
EXTENSION_META = {
    "name": "headers_injector",
    "title": "Headers Injector",
    "description": "Inyecta múltiples headers",
    "tabs": [{"id": "main", "label": "📋 Headers"}],
    "default_config": {
        "enabled": False,
        "headers": []
    }
}

from mitmproxy import http


class HeadersInjectorExtension:
    name = "headers_injector"

    def on_request(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
        if not cfg.get("enabled"):
            return
        for header in cfg.get("headers", []):
            if header.get("enabled") and header.get("name"):
                flow.request.headers[header["name"]] = header["value"]


def register():
    return HeadersInjectorExtension()
```

### Paso 2 — crea el archivo UI JSX

**Archivo**: `backend/extensions/headers_injector.ui.jsx`

```jsx
(function() {
  if (!window.BlackwireExtensions) {
    window.BlackwireExtensions = {};
  }

  // Registra el componente
  window.BlackwireExtensions['headers_injector'] = function(props) {
    const { ext, updateExtCfg, toast } = props;
    const config = ext.config || {};
    const headers = config.headers || [];

    const addHeader = () => {
      const newHeaders = [...headers, { name: '', value: '', enabled: true }];
      updateExtCfg(ext.name, { ...config, headers: newHeaders });
    };

    const removeHeader = (index) => {
      const newHeaders = headers.filter((_, i) => i !== index);
      updateExtCfg(ext.name, { ...config, headers: newHeaders });
    };

    const updateHeader = (index, field, value) => {
      const newHeaders = [...headers];
      newHeaders[index][field] = value;
      updateExtCfg(ext.name, { ...config, headers: newHeaders });
    };

    return (
      <div style={{ padding: '20px' }}>
        <button className="btn btn-p" onClick={addHeader}>
          + Add Header
        </button>

        {headers.map((header, index) => (
          <div key={index} style={{ display: 'flex', gap: '8px', marginTop: '12px' }}>
            <input
              className="inp"
              placeholder="Header Name"
              value={header.name || ''}
              onChange={(e) => updateHeader(index, 'name', e.target.value)}
            />
            <input
              className="inp"
              placeholder="Value"
              value={header.value || ''}
              onChange={(e) => updateHeader(index, 'value', e.target.value)}
            />
            <button className="btn btn-d" onClick={() => removeHeader(index)}>
              Delete
            </button>
          </div>
        ))}
      </div>
    );
  };
})();
```

### Paso 3 — reinicia y usa

```bash
make restart
```

1. Pestaña **Extensions** → habilita "Headers Injector".
2. Click en la pestaña **📋 Headers** (aparece en la navbar).
3. Añade/elimina headers dinámicamente.
4. UI completamente funcional sin recompilar `App.jsx`.

### UI en la pestaña Extensions vs. pestaña personalizada

Cuando defines `tabs` en tu extensión, tu UI puede aparecer en **dos lugares**:

#### 1. En la pestaña "Extensions" (configuración)
- Muestra el toggle Enable/Disable.
- Si defines `ui_schema`, muestra el formulario auto-generado aquí.
- Si defines `.ui.jsx`, la UI dinámica aparece **también aquí** debajo del toggle.
- Útil para configuración rápida sin cambiar de pestaña.

#### 2. En la pestaña personalizada (navbar)
- Solo aparece si defines `tabs: [...]` en `EXTENSION_META`.
- Crea una pestaña nueva en la barra de navegación principal.
- **El comportamiento depende del tipo:**
  - **Dynamic JSX** (`.ui.jsx`): muestra el mismo componente a pantalla completa.
  - **Schema-Driven** (`ui_schema`): muestra el mismo formulario a pantalla completa.
  - **Custom hardcoded** (legacy): puede tener una UI completamente distinta.

**Ejemplo — Headers Injector** (Dynamic JSX):
- Pestaña "Extensions" → toggle + UI de gestión de headers.
- Pestaña "📋 Headers" → **la misma UI** a pantalla completa.

**Ejemplo — Webhook.site** (Dynamic JSX con auto-refresh):
- Pestaña "Extensions" → toggle para habilitar/deshabilitar.
- Pestaña "🔗 Webhook.site" → **UI completa**: configuración, lista de requests y visor de detalles con auto-refresh.

### ⚠️ Funciones legacy con UI hardcoded

Algunas funciones todavía tienen su UI implementada como componente dedicado en el frontend (`frontend/src/components/tabs/`) en lugar del sistema genérico de extensiones:

- `ChepyPanel` — herramientas de cifrado/encoding (Cipher).
- `SensitivePanel` — análisis de datos sensibles.
- `IntruderPanel` — fuzzing automatizado.

Estos paneles **no** usan el sistema genérico de pestañas de extensión. Si creas una extensión nueva, **usa Dynamic JSX** (`.ui.jsx`) en lugar de hardcodear un componente.

### Auto-refresh en extensiones

Puedes implementar auto-refresh con `React.useEffect` + `setInterval`. Ejemplo basado en `webhook_site`:

```jsx
const [autoRefresh, setAutoRefresh] = React.useState(config.auto_refresh || false);

React.useEffect(() => {
  if (autoRefresh && config.token_id) {
    const interval = setInterval(() => {
      syncWebhook(); // tu función de sincronización
    }, 10000); // 10 segundos
    return () => clearInterval(interval); // cleanup
  }
}, [autoRefresh, config.token_id]);

// Toggle para el usuario
<label>
  <input
    type="checkbox"
    checked={autoRefresh}
    onChange={() => {
      const newValue = !autoRefresh;
      setAutoRefresh(newValue);
      updateExtCfg(ext.name, { ...config, auto_refresh: newValue });
    }}
  />
  Auto-refresh (10s)
</label>
```

### Troubleshooting de UIs dinámicas

#### Error: "Failed to load UI: 404 Not Found"

**Causa 1**: el `.ui.jsx` no existe junto al `.py`.
```bash
ls backend/extensions/my_extension.*
# Debería mostrar: my_extension.py  my_extension.ui.jsx
```

**Causa 2**: el archivo no se compiló. El compilado vive en el directorio de UIs compiladas de extensiones:
```bash
ls backend/extensions/.compiled_ui/
# Debería contener: my_extension.ui.js
```

**Solución**: reinicia el backend para recompilar.
```bash
make restart
```

#### Error: "Extension UI did not register properly"

**Causa**: el componente no se registró en `window.BlackwireExtensions`.

**Solución**: asegúrate de que tu `.ui.jsx` tenga esta estructura, con el nombre **exactamente igual** a `EXTENSION_META["name"]`:
```jsx
(function() {
  if (!window.BlackwireExtensions) {
    window.BlackwireExtensions = {};
  }
  window.BlackwireExtensions['nombre_exacto_de_extension'] = function(props) {
    // ... tu componente
  };
})();
```

#### La UI aparece vacía sin errores

**Causa**: el componente no retorna JSX.

```jsx
window.BlackwireExtensions['my_ext'] = function(props) {
  // ✅ BIEN — retorna JSX
  return <div>My UI</div>;

  // ❌ MAL — no retorna nada
  // const myUI = <div>My UI</div>;
};
```

### Mejores prácticas

#### 1. Nombrado consistente

El mismo nombre debe aparecer en `EXTENSION_META["name"]`, en el atributo `name` de la clase y en la clave de `window.BlackwireExtensions`:

```python
EXTENSION_META = { "name": "headers_injector", ... }

class HeadersInjectorExtension:
    name = "headers_injector"   # debe coincidir
```
```jsx
window.BlackwireExtensions['headers_injector'] = ...  // debe coincidir
```

#### 2. Usa las props correctamente

```jsx
window.BlackwireExtensions['my_ext'] = function(props) {
  const { ext, updateExtCfg, toast } = props;
  const config = ext.config || {};          // tu config actual

  const saveChanges = () =>                  // guardar cambios
    updateExtCfg(ext.name, { ...config, newField: 'value' });

  const notify = () => toast('Changes saved!', 'success'); // notificaciones
};
```

#### 3. Desarrollo iterativo

1. Edita el `.ui.jsx`.
2. Reinicia el backend: `make restart`.
3. Recarga la página del frontend (Ctrl+R).
4. El archivo se recompila automáticamente al iniciar.

Debug en la consola del navegador:
```javascript
console.log(window.BlackwireExtensions);
// { headers_injector: ƒ, ... }
```

#### 4. Estilos

Usa las clases CSS existentes de Blackwire:
```jsx
<button className="btn btn-p">Primary</button>
<button className="btn btn-s">Secondary</button>
<button className="btn btn-d">Danger</button>
<input className="inp" placeholder="Input" />
<select className="sel">...</select>
```

Variables CSS disponibles:
```css
var(--bg1)      /* fondo principal */
var(--bg2)      /* fondo secundario */
var(--txt1)     /* texto principal */
var(--txt2)     /* texto secundario */
var(--txt3)     /* texto terciario */
var(--primary)  /* color primario */
var(--red)      /* error/peligro */
var(--green)    /* éxito */
```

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
