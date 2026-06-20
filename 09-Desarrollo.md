# Desarrollo

Guía para contribuir código a Blackwire. Para entender cómo encajan las piezas antes de tocar nada, lee primero [08 — Arquitectura](08-Arquitectura). El proyecto fue refactorizado de monolito a modular: el backend es una *app factory* con un router por dominio y el frontend es un *shell* con un componente por pestaña. Respeta esa estructura.

## Configurar el entorno

### Prerrequisitos

- **Python 3.9+**
- **Node** — se usa únicamente para transpilar JSX con Sucrase (no hay bundler).
- **Git**
- Un editor de código (VS Code recomendado).

### Clonar e instalar

```bash
git clone https://github.com/Glitchboi-sudo/Blackwire.git
cd Blackwire
make install     # crea el venv, instala dependencias y genera el certificado de mitmproxy
```

### Modo desarrollo

```bash
make serve       # arranca el backend en primer plano (Ctrl-C para detener)
```

`make serve` corre uvicorn desde `backend/` y **transpila el frontend automáticamente** en cada arranque y bajo demanda (los `.jsx` se compilan al vuelo cuando el navegador los pide). No hace falta un watcher manual ni recompilar a mano mientras editas componentes: basta con recargar la página.

> **No uses `python backend/main.py`.** Los imports asumen que el directorio de trabajo es `backend/`; arrancar así rompe la resolución de módulos. Usa siempre `make serve` (o `make start`).

### Comandos del Makefile

| Comando | Qué hace |
|---------|----------|
| `make install` | venv + dependencias + certificado de mitmproxy. |
| `make serve` | Backend en primer plano. |
| `make start` | Backend en segundo plano. |
| `make stop` | Detiene el backend. |
| `make restart` | Reinicia el backend (**necesario tras cambios de backend o de extensiones**). |
| `make compile` | Transpila `App.jsx → App.compiled.js`. |
| `make run` | Instala, compila, arranca y abre el navegador. |
| `make verify` | Verifica dependencias y que el frontend compila. |
| `make clean` | Borra el venv, cachés y artefactos de runtime. |
| `make help` | Lista todos los objetivos. |

**Importante**: no hay hot-reload del backend. FastAPI descubre las extensiones en el arranque, no en runtime. Tras cualquier cambio en `backend/` o en una extensión: `make restart`.

---

## Estructura del proyecto

```
Blackwire/
├── backend/
│   ├── main.py              # app factory FastAPI (registra routers, sirve frontend)
│   ├── config.py            # paths, constantes, validadores
│   ├── schemas.py           # modelos Pydantic + catálogo de ops Chepy
│   ├── db.py                # acceso SQLite por proyecto
│   ├── mitm_addon.py        # addon de mitmproxy (el proxy)
│   ├── chepy_compat.py      # motor Cipher
│   ├── routes/              # 1 router FastAPI por dominio
│   ├── services/            # state.py + proxy_control.py
│   ├── utils/               # httpql, scope, git_manager, extensions_loader, jsx, ...
│   └── extensions/          # extensiones (.py + .ui.jsx opcional)
├── frontend/
│   ├── App.jsx              # shell React (editar aquí)
│   ├── App.compiled.js      # salida de Sucrase (GENERADA, no editar)
│   ├── themes.js            # 15 temas
│   └── src/
│       ├── components/{tabs,extensions}/
│       ├── context/
│       ├── hooks/           # lógica de dominio por feature
│       ├── services/        # llamadas a la API
│       └── utils/           # helpers
├── assets/                  # banner, icono, blackwire.desktop
├── packaging/              # build de escritorio (Tauri + Docker)
├── projects/              # 1 DB SQLite por proyecto (blackwire.db + config.json; gitignored)
├── .github/workflows/desktop.yml
├── Makefile
├── pyproject.toml
├── requirements.txt
├── package.json
├── README.md
└── CLAUDE.md
```

---

## Estrategia de expansión

Antes de tocar `App.jsx` o `main.py`, evalúa en este orden — casi todo cabe en un módulo nuevo sin engordar los archivos núcleo:

1. **Lógica de proxy/HTTP** → una extensión en `backend/extensions/`.
2. **Nuevos endpoints de API** → `backend/routes/{feature}.py`, registrado en `main.py`.
3. **Nuevo componente de UI** → `frontend/src/components/tabs/{Feature}.jsx`.
4. **Helper compartido** → `backend/utils/{util}.py` o `frontend/src/utils/{util}.js`.
5. **Sin alternativa** → edita `App.jsx` o `main.py` con el diff mínimo posible.

---

## Desarrollo backend

### Añadir un endpoint de API

No añadas `@app.get(...)` en `main.py`. El patrón correcto es crear (o ampliar) un router de dominio y registrarlo.

**Paso 1 — crea/edita `backend/routes/mi_feature.py`:**

```python
from fastapi import APIRouter
from pydantic import BaseModel

router = APIRouter()


class CustomRequest(BaseModel):
    field1: str
    field2: int


@router.get("/api/custom")
async def custom_endpoint():
    """Documentación del endpoint."""
    return {"status": "ok", "data": []}


@router.post("/api/custom")
async def create_custom(data: CustomRequest):
    # accede vía data.field1, data.field2
    return {"status": "ok"}
```

**Paso 2 — regístralo en `backend/main.py`:**

```python
from routes.mi_feature import router as mi_feature_router
# ...
for _router in (..., mi_feature_router):
    app.include_router(_router)
```

> Crear un router en `backend/routes/` sin registrarlo en `main.py` es un error silencioso: FastAPI no lo descubre solo.

Si tu router necesita acceso a la DB u otras dependencias, sigue el patrón de inyección que usan los routers existentes (`init_*_routes(get_db=...)`), llamado en `main.py` antes del registro.

### Acceder a la base de datos

El acceso a SQLite por proyecto está centralizado en `backend/db.py`:

```python
from db import get_db

async def query_db():
    db = await get_db()              # conexión a la DB del proyecto activo
    async with db:
        async with db.execute("SELECT * FROM requests") as cursor:
            return await cursor.fetchall()
```

Usa `get_db_with_regex()` si necesitas el operador regex de HTTPQL.

### Añadir un hook de extensión / lógica de proxy

La lógica que toca el tráfico va en `backend/mitm_addon.py` (el addon de mitmproxy), nunca en `main.py`:

```python
class BlackwireAddon:
    def request(self, flow: http.HTTPFlow):
        # ... lógica propia
        self._apply_extensions("on_request", flow)   # delega a las extensiones
```

---

## Desarrollo frontend

### Añadir un componente / pestaña

Crea el componente en `frontend/src/components/tabs/{Feature}.jsx` e impórtalo desde `App.jsx`. No metas pestañas nuevas dentro de `App.jsx`.

```jsx
export function MyFeaturePanel(props) {
  const [state, setState] = React.useState(null);

  React.useEffect(() => { fetchData(); }, []);

  const fetchData = async () => {
    const res = await fetch('/api/custom');
    setState(await res.json());
  };

  return (
    <div>{/* tu JSX */}</div>
  );
}
```

El backend transpila tu `.jsx` al vuelo y lo sirve desde `/src/components/...`; solo recarga la página. Cada panel está envuelto en un **ErrorBoundary**, así que un error en tu componente no tumba el resto de la GUI.

### Estado compartido

`App.jsx` mantiene el estado compartido y lo pasa a cada panel mediante un objeto de props:

```jsx
// estado en App.jsx
const [projects, setProjects] = React.useState([]);
const [currentProject, setCurrentProject] = React.useState(null);

// se pasa al panel
<MyFeaturePanel
  projects={projects}
  currentProject={currentProject}
  setCurrentProject={setCurrentProject}
/>
```

La lógica de dominio reutilizable va en `frontend/src/hooks/`, las llamadas a la API en `frontend/src/services/`, y los helpers en `frontend/src/utils/`.

### Estilos

Blackwire usa estilos inline con variables CSS para el theming (sin Tailwind ni CSS modules):

```jsx
<div style={{
  backgroundColor: 'var(--bg1)',
  color: 'var(--txt1)',
  padding: '20px',
  border: '1px solid var(--brd)'
}}>
  Contenido
</div>
```

Variables disponibles (definidas en `themes.js`): `--bg1/--bg2/--bg3`, `--txt1/--txt2/--txt3`, `--brd`, colores de acento (`--primary`, `--green`, `--red`, `--yellow`, `--cyan`) y `--font-mono`. También hay clases utilitarias: `btn btn-p`, `btn btn-s`, `btn btn-d`, `inp`, `sel`.

> **Nunca edites `frontend/App.compiled.js`.** Es la salida de Sucrase y se regenera en cada compilación. Edita `App.jsx` y, si hace falta, ejecuta `make compile`.

---

## Crear una extensión

Resumen — la guía completa con los tres tipos, el esquema de UI y la referencia de hooks está en [07 — Sistema de Extensiones](07-Sistema-de-Extensiones).

**Paso 1 — `backend/extensions/my_extension.py`:**

```python
EXTENSION_META = {
    "name": "my_extension",
    "title": "My Extension",
    "description": "Lo que hace",
    "ui_schema": {
        "type": "schema-driven",
        "fields": [
            {"name": "setting1", "label": "Setting 1", "type": "text", "default": ""}
        ]
    },
    "default_config": {"enabled": False, "setting1": ""}
}

from mitmproxy import http


class MyExtension:
    name = "my_extension"

    def on_request(self, flow: http.HTTPFlow, cfg: dict, full_config: dict):
        if not cfg.get("enabled"):
            return
        if cfg.get("setting1"):
            flow.request.headers["X-Custom"] = cfg["setting1"]


def register():
    return MyExtension()
```

**Paso 2 — reinicia para que se descubra:**

```bash
make restart
```

**Paso 3 — pruébala:** pestaña Extensions → habilita "My Extension" → configura → envía un request de prueba → verifica la modificación.

---

## Pruebas

### Pruebas manuales

El estándar actual es la verificación manual contra una sesión de proxy en marcha:

1. Inicia Blackwire (`make serve`).
2. Crea un proyecto de prueba.
3. Configura el proxy en tu navegador/cliente.
4. Envía requests y verifica el comportamiento.

Para arreglos de bugs, reproduce primero el fallo y deja constancia del paso de reproducción antes de corregir.

### Pruebas automatizadas (pendiente)

Aún no hay suite automatizada. Contribuciones bienvenidas:

- Tests unitarios de la API del backend.
- Tests de integración del proxy.
- Tests E2E del frontend.

---

## Guías para contribuir

### Estilo de código

**Python:**
- PEP 8: `snake_case` para funciones/variables, `PascalCase` para clases, `UPPER_SNAKE_CASE` para constantes.
- Type hints y docstrings en el código del backend (las extensiones pueden omitir type hints estrictos por compatibilidad con mitmproxy).
- Límite de línea: 88 caracteres (convención Black/Ruff).

**JavaScript/React:**
- Componentes funcionales y hooks.
- `camelCase` para variables, `PascalCase` para componentes.
- Estilos inline con variables CSS; nada de CSS modules ni Tailwind.

### Mensajes de commit (Conventional Commits)

```
feat: añade analizador JWT
fix: corrige refresh del token de webhook
ext: rate limiter
refactor: divide el router de colecciones
docs: actualiza la wiki de arquitectura
```

No hagas commit directo a `main`. Crea siempre una rama: `feat/nombre` o `fix/nombre`.

### Proceso de Pull Request

1. Haz fork del repositorio.
2. Crea una rama: `git checkout -b feat/mi-feature`.
3. Implementa y commitea.
4. Haz push a tu fork.
5. Abre el PR con: descripción clara, capturas (si hay cambios de UI) y pasos de prueba.

---

## Build de escritorio

El empaquetado de escritorio (Tauri + Docker) vive en el directorio [`packaging/`](https://github.com/Glitchboi-sudo/Blackwire/tree/main/packaging) del repositorio y lo construye el workflow `.github/workflows/desktop.yml` (disparado por un tag `v*`). El backend corre en un contenedor Docker aislado y Tauri gestiona su ciclo de vida. (El antiguo repositorio separado *Blackwire-compile* quedó obsoleto.)

<a name="wiki-api-reference"></a>
