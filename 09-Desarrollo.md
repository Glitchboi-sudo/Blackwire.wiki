
## Configurar Entorno de Desarrollo

### Prerequisitos

- Python 3.8+
- Node.js 14+ and npm
- Git
- Code editor (VS Code recommended)

### Clonar e Instalar

```bash
git clone https://github.com/Glitchboi-sudo/Blackwire.git
cd Blackwire
./install.sh
```

### Modo Desarrollo

**Terminal 1 - Backend:**
```bash
source venv/bin/activate
python backend/main.py
```

**Terminal 2 - Frontend (watch mode):**
```bash
cd frontend
npx sucrase --watch App.jsx -d . --transforms jsx
```

---

## Estructura del Proyecto

```
Blackwire/
├── backend/
│   ├── main.py                  # FastAPI server
│   ├── proxy_addon.py           # mitmproxy addon
│   ├── chepy_compat.py          # Cipher operations
│   ├── extensions/
│   │   ├── __init__.py
│   │   ├── match_replace.py
│   │   ├── webhook_site.py
│   │   ├── sensitive_discoverer.py
│   │   ├── rate_limiter.py
│   │   ├── headers_injector.py
│   │   ├── headers_injector.ui.jsx
│   │   └── .compiled_ui/
│   └── frontend.html
├── frontend/
│   ├── App.jsx                  # Main React app
│   ├── App.compiled.js          # Transpiled (generated)
│   ├── themes.js
│   └── index.html               # Standalone HTML
├── projects/                    # User data (gitignored)
│   └── {project_name}/
│       ├── config.json
│       └── data.db
├── venv/                        # Python env (gitignored)
├── install.sh
├── start.sh
├── stop.sh
├── launch-with-browser.sh
├── install-desktop.sh
├── uninstall-desktop.sh
├── verify-install.sh
├── requirements.txt
└── README.md
```

---

## Desarrollo Backend

### Adding a New API Endpoint

**File**: `backend/main.py`

```python
@app.get("/api/custom")
async def custom_endpoint():
    """
    Custom endpoint documentation
    """
    # Your logic here
    return {"status": "ok", "data": []}
```

**With parameters:**

```python
from pydantic import BaseModel

class CustomRequest(BaseModel):
    field1: str
    field2: int

@app.post("/api/custom")
async def custom_endpoint(data: CustomRequest):
    # Access via data.field1, data.field2
    return {"status": "ok"}
```

### Accessing Database

```python
import aiosqlite

async def query_db():
    project = get_current_project()
    db_path = get_project_db(project)

    async with aiosqlite.connect(db_path) as db:
        async with db.execute("SELECT * FROM requests") as cursor:
            rows = await cursor.fetchall()
            return rows
```

### Adding Extension Hook

**File**: `backend/proxy_addon.py`

```python
class BlackwireAddon:
    def custom_hook(self, flow: http.HTTPFlow):
        # Your custom logic

        # Call extensions
        for ext in self.extensions:
            if hasattr(ext, 'on_custom_hook'):
                ext.on_custom_hook(flow, ...)
```

---

## Desarrollo Frontend

### Adding a New Component

**File**: `frontend/App.jsx`

```jsx
function MyNewComponent() {
  const [state, setState] = useState(initialValue);

  useEffect(() => {
    // Load data on mount
    fetchData();
  }, []);

  const fetchData = async () => {
    const res = await fetch('/api/data');
    const data = await res.json();
    setState(data);
  };

  return (
    <div>
      {/* Your JSX */}
    </div>
  );
}
```

### State Management Pattern

```jsx
// Global state in App component
const [projects, setProjects] = useState([]);
const [currentProject, setCurrentProject] = useState(null);

// Pass down as props
<MyComponent
  projects={projects}
  currentProject={currentProject}
  setCurrentProject={setCurrentProject}
/>

// Or use useContext for deeply nested components
const ProjectContext = React.createContext();
```

### API Calls Pattern

```jsx
const api = {
  get: async (url) => {
    const res = await fetch(url);
    if (!res.ok) throw new Error(await res.text());
    return res.json();
  },

  post: async (url, data) => {
    const res = await fetch(url, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data)
    });
    if (!res.ok) throw new Error(await res.text());
    return res.json();
  }
};

// Usage
const data = await api.get('/api/projects');
await api.post('/api/projects', { name: 'test' });
```

### Styling Pattern

BlackWire uses CSS-in-JS (inline styles) with CSS variables for theming:

```jsx
<div style={{
  backgroundColor: 'var(--bg1)',
  color: 'var(--txt1)',
  padding: '20px',
  border: '1px solid var(--brd)'
}}>
  Content
</div>
```

**CSS Variables** (defined in themes.js):
- `--bg1, --bg2, --bg3` - Backgrounds
- `--txt1, --txt2, --txt3` - Text colors
- `--brd` - Border color
- `--cyan, --green, --red, --yellow` - Accent colors
- `--font-mono` - Monospace font

---

## Crear una Nueva Extensión

### 1. Create Metadata File

**File**: `backend/extensions/my_extension.py`

```python
EXTENSION_META = {
    "name": "my_extension",
    "title": "My Extension",
    "description": "What it does",
    "tabs": [{"id": "main", "label": "🎯 My Extension"}],
    "ui_schema": {
        "type": "schema-driven",
        "fields": [
            {
                "name": "setting1",
                "label": "Setting 1",
                "type": "text",
                "default": ""
            }
        ]
    },
    "default_config": {
        "enabled": False,
        "setting1": ""
    }
}
```

### 2. Implement Extension Class

```python
from mitmproxy import http

class MyExtension:
    name = "my_extension"

    def on_load(self, cfg: dict, full_config: dict):
        print(f"[my_extension] Loaded with config: {cfg}")

    def on_request(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
        if not cfg.get("enabled"):
            return

        # Modify request
        setting1 = cfg.get("setting1")
        if setting1:
            flow.request.headers["X-Custom"] = setting1

    def on_response(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
        if not cfg.get("enabled"):
            return

        # Modify response
        pass

def register():
    return MyExtension()
```

### 3. Test Extension

```bash
./stop.sh
./start.sh
```

1. Tab Extensions → Enable "My Extension"
2. Configure settings
3. Send test request
4. Verify modification

---

## Pruebas

### Flujo de Pruebas Manuales

1. Iniciar BlackWire
2. Create test project
3. Send test requests
4. Verify behavior

### Pruebas Automatizadas (TODO)

Currently no automated tests. Contributions welcome!

**Necesario:**
- Unit tests for backend API
- Integration tests for proxy
- E2E tests for frontend

---

## Guías para Contribuir

### Estilo de Código

**Python:**
- PEP 8 style guide
- Type hints where possible
- Docstrings for functions

**JavaScript:**
- 2 spaces indentation
- camelCase for variables
- PascalCase for components

### Mensajes de Commit

```
feat: Add new feature
fix: Fix bug in repeater
docs: Actualizar README
refactor: Refactor proxy addon
style: Format code
test: Add tests
chore: Actualizar dependencies
```

### Proceso de Pull Request

1. Fork the repository
2. Create feature branch: `git checkout -b feature/my-feature`
3. Make changes and commit
4. Push to your fork
5. Open Pull Request with:
   - Clear description
   - Capturas de Pantalla (if UI changes)
   - Test steps

---

<a name="wiki-api-reference"></a>
