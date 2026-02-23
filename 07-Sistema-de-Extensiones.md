## Overview

El sistema de extensiones permite crear plugins en Python que manipulan tráfico HTTP, agregan tabs personalizadas en la UI, y se configuran con formularios generados automáticamente.

### Tipos de Extensiones

| Tipo | UI | Complejidad | Caso de Uso |
|------|----|----|-------------|
| **Schema-Driven** | Auto-generada | Baja | Formularios simples (inputs, checkboxes, selects) |
| **Dynamic JSX** | Archivo `.ui.jsx` | Media | UIs complejas sin recompilar frontend |
| **Custom React** | `App.jsx` hardcoded | Alta | Legacy, solo casos muy específicos |

---

## Desarollo de una extension

### Discovery

1. Backend escanea `backend/extensions/*.py`
2. Lee `EXTENSION_META` de cada archivo
3. Si existe `.ui.jsx`, lo compila con Sucrase
4. Metadata se expone vía `/api/extensions`

### Cargar

1. Usuario habilita extensión en tab Extensions
2. Config se guarda en `projects/{project}/config.json`
3. Al iniciar proxy, backend carga extensiones habilitadas
4. Frontend renderiza UI (schema-driven o dynamic)

### Execucion

Cada request/response pasa por:
```
on_load() → on_request() → [proxy] → on_response()
```

---

## Crea una extension basado en Schema-Driven

### Paso 1: Crea un archivo python

**Archivo**: `backend/extensions/custom_header.py`

```python
"""
Custom Header Injector
Inyecta headers personalizados en requests
"""

EXTENSION_META = {
    "name": "custom_header",
    "title": "Custom Header",
    "description": "Inyecta headers personalizados",
    "tabs": [],  # Sin tab propia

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

### Paso 2: Reinicia el servidor

```bash
./stop.sh
./start.sh
```

### Paso 3: Habilita la extension

1. Tab **Extensions** → Encontrar "Custom Header"
2. Clickear **Enabled**
3. Configurar entradas
4. Todas las request ahora tendran ese header

---

## Crear una extension Dynamic JSX

### Paso 1: Crea un archivo python

**File**: `backend/extensions/headers_injector.py`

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

### Paso 2: Archivo UI JSX 

**File**: `backend/extensions/headers_injector.ui.jsx`

```jsx
(function() {
  if (!window.BlackwireExtensions) {
    window.BlackwireExtensions = {};
  }

  // Register component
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

### Paso 3: Reiniciar y usar

```bash
./stop.sh
./start.sh
```

1. Tab **Extensions** → Habilita "Headers Injector"
2. Click tab **📋 Headers** (aparece en navbar)
3. Añade/remueve headers dinámicamente
4. UI completamente funcional sin recompilar App.jsx

### Diferencias entre UI en Extensions tab vs Tab Personalizada

Cuando defines `tabs` en tu extensión, obtienes **DOS lugares** donde tu UI puede aparecer:

#### 1. En el Tab "Extensions" (Configuración)
- Muestra controles básicos: toggle Enable/Disable
- Si defines `ui_schema`, muestra el formulario auto-generado aquí
- Si defines `.ui.jsx`, la UI dinámica aparece **también aquí** debajo del toggle
- Útil para configuración rápida sin cambiar de tab

#### 2. En el Tab Personalizado (Navbar)
- Solo aparece si defines `tabs: [...]` en EXTENSION_META
- Se crea un nuevo tab en la barra de navegación principal
- **Comportamiento depende del tipo de extensión:**
  - **Dynamic JSX** (`.ui.jsx`): Muestra el mismo componente UI en pantalla completa
  - **Schema-Driven** (`ui_schema`): Muestra el mismo formulario en pantalla completa
  - **Custom Hardcoded** (legacy): Puede tener UI completamente diferente

**Ejemplo - Headers Injector** (Dynamic JSX):
- Tab "Extensions" → Toggle + UI de gestión de headers
- Tab "📋 Headers" → **La misma UI** en pantalla completa

**Ejemplo - Webhook.site** (Dynamic JSX con auto-refresh):
- Tab "Extensions" → Toggle para habilitar/deshabilitar
- Tab "🔗 Webhook.site" → **UI completa**: configuración, lista de requests, visor de detalles con auto-refresh

### ⚠️ Extensiones Legacy con Tabs Hardcoded

Algunas extensiones todavía tienen tabs con implementación custom hardcoded en `App.jsx`:
- `chepy` - Herramientas de cifrado/encoding
- `sensitive` - Análisis de datos sensibles
- `intruder` - Fuzzing automatizado

Estas extensiones **NO** usan el sistema genérico de tabs. Si creas una extensión nueva, **usa Dynamic JSX** (`.ui.jsx`) en lugar de hardcodear en App.jsx.

### Auto-Refresh en Extensiones

Puedes implementar auto-refresh usando `React.useEffect` con `setInterval`. Ejemplo de `webhook_site`:

```jsx
const [autoRefresh, setAutoRefresh] = React.useState(config.auto_refresh || false);
const [refreshInterval, setRefreshInterval] = React.useState(null);

// Auto-refresh effect
React.useEffect(() => {
  if (autoRefresh && config.token_id) {
    const interval = setInterval(() => {
      syncWebhook(); // Tu función de sincronización
    }, 10000); // 10 segundos
    setRefreshInterval(interval);

    return () => clearInterval(interval); // Cleanup
  } else if (refreshInterval) {
    clearInterval(refreshInterval);
    setRefreshInterval(null);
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

### Troubleshooting UIs Dinámicas

#### Error: "Failed to load UI: 404 Not Found"

**Causa 1**: El archivo `.ui.jsx` no existe junto al `.py`
```bash
# Verifica que ambos existan
ls backend/extensions/my_extension.*
# Debería mostrar: my_extension.py  my_extension.ui.jsx
```

**Causa 2**: El archivo no se compiló correctamente
```bash
# Checa el directorio de compilados
ls backend/extensions/.compiled_ui/
# Debería contener: my_extension.ui.js
```

**Solución**: Reinicia el backend para recompilar
```bash
./stop.sh
./start.sh
```

#### Error: "Extension UI did not register properly"

**Causa**: El componente no se registró en `window.BlackwireExtensions`

**Solución**: Asegúrate de que tu `.ui.jsx` tenga esta estructura:
```jsx
(function() {
  if (!window.BlackwireExtensions) {
    window.BlackwireExtensions = {};
  }

  // ⚠️ IMPORTANTE: El nombre DEBE coincidir con EXTENSION_META["name"]
  window.BlackwireExtensions['nombre_exacto_de_extension'] = function(props) {
    // ... tu componente
  };
})();
```

#### La UI aparece vacía pero sin errores

**Causa**: La función del componente no está retornando JSX

**Solución**: Verifica que tu componente retorna elementos React:
```jsx
window.BlackwireExtensions['my_ext'] = function(props) {
  // ✅ BIEN - retorna JSX
  return <div>My UI</div>;

  // ❌ MAL - no retorna nada
  const myUI = <div>My UI</div>;
};
```

### Mejores Prácticas

#### 1. Nombrado Consistente
```python
# ✅ BIEN - Todo usa el mismo nombre
EXTENSION_META = {
    "name": "headers_injector",  # ← Este nombre
    ...
}

class HeadersInjectorExtension:
    name = "headers_injector"  # ← Debe coincidir
```

```jsx
// En el .ui.jsx
window.BlackwireExtensions['headers_injector'] = ...  // ← También debe coincidir
```

#### 2. Usar Props Correctamente
```jsx
window.BlackwireExtensions['my_ext'] = function(props) {
  // Destructura las props que necesitas
  const { ext, updateExtCfg, toast } = props;

  // ext.config contiene tu configuración actual
  const config = ext.config || {};

  // updateExtCfg para guardar cambios
  const saveChanges = () => {
    updateExtCfg(ext.name, { ...config, newField: 'value' });
  };

  // toast para notificaciones
  const showNotification = () => {
    toast('Changes saved!', 'success');
  };
};
```

#### 3. Testing Durante Desarrollo

**Desarrollo iterativo**:
1. Edita el archivo `.ui.jsx`
2. Reinicia backend: `./stop.sh && ./start.sh`
3. **Recarga la página** del frontend (Ctrl+R)
4. El archivo se recompila automáticamente al iniciar

**Debug en consola del navegador**:
```javascript
// Verifica que el componente se registró
console.log(window.BlackwireExtensions);

// Debería mostrar: { headers_injector: ƒ, ... }
```

#### 4. Estilos CSS

Usa las clases CSS existentes de BlackWire:
```jsx
<button className="btn btn-p">Primary Button</button>
<button className="btn btn-s">Secondary Button</button>
<button className="btn btn-d">Danger Button</button>
<input className="inp" placeholder="Input field" />
<select className="sel">...</select>
```

Variables CSS disponibles:
```css
var(--bg1)      /* Background principal */
var(--bg2)      /* Background secundario */
var(--txt1)     /* Texto principal */
var(--txt2)     /* Texto secundario */
var(--txt3)     /* Texto terciario */
var(--primary)  /* Color primario */
var(--red)      /* Color de error/peligro */
var(--green)    /* Color de éxito */
```

---

## UI Schema Reference

### Field Types

#### Text Input
```python
{
    "name": "api_key",
    "label": "API Key",
    "type": "text",  # or "password"
    "placeholder": "Enter key...",
    "default": "",
    "help": "Your API key"
}
```

#### Number Input
```python
{
    "name": "timeout",
    "label": "Timeout (ms)",
    "type": "number",
    "default": 5000,
    "min": 1000,
    "max": 60000
}
```

#### Checkbox
```python
{
    "name": "enabled_logging",
    "label": "Enable Logging",
    "type": "checkbox",
    "default": True
}
```

#### Select/Dropdown
```python
{
    "name": "mode",
    "label": "Mode",
    "type": "select",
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
    "name": "payload",
    "label": "Payload Template",
    "type": "textarea",
    "rows": 8,
    "default": "{}"
}
```

---

## Referencias de Hooks

### on_load

```python
def on_load(self, cfg: dict, full_config: dict):
    """
    Called when extension is loaded (proxy start).

    Args:
        cfg: This extension's config
        full_config: Full project config
    """
    pass
```

### on_request

```python
def on_request(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
    """
    Called BEFORE sending each request.

    Modify:
        flow.request.url
        flow.request.method
        flow.request.headers
        flow.request.content
    """
    pass
```

### on_response

```python
def on_response(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
    """
    Called AFTER receiving each response.

    Modify:
        flow.response.status_code
        flow.response.headers
        flow.response.content
    """
    pass
```

### on_websocket_message

```python
def on_websocket_message(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
    """
    Called when WebSocket message is received.
    """
    pass
```

---

## Flow Object Reference

### Propiedades de la Request

```python
flow.request.method          # "GET", "POST", etc.
flow.request.url             # URL Completa
flow.request.pretty_host     # Host sin puerto
flow.request.port            # Numero de puerto
flow.request.path            # Path + query string
flow.request.headers         # Objeto de headers similar a un Diccionario
flow.request.content         # Body como bytes
flow.request.text            # Body como string
```

### Response Properties

```python
flow.response.status_code    # Codigo de estatus HTTP
flow.response.headers        # Objeto de headers similar a un Diccionario
flow.response.content        # Body como bytes
flow.response.text           # Body como string
```

### Modificar Requests

```python
# Cambia URL
flow.request.url = "https://newdomain.com/path"

# Añade header
flow.request.headers["X-Custom"] = "value"

# Cambia body
flow.request.content = b'{"modified": true}'

# Cambia methodo
flow.request.method = "POST"
```
