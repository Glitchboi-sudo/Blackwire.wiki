# Instalación

## Requisitos Previos

### Sistema Operativo
- Linux (cualquier distribución moderna)
- Python 3.9 o superior
- Node.js y npm (requeridos para transpilar el frontend con Sucrase)

### Dependencias del Sistema

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv nodejs npm make
```

**Fedora/RHEL/CentOS:**
```bash
sudo dnf install python3 python3-pip nodejs npm make
```

**Arch Linux:**
```bash
sudo pacman -S python python-pip nodejs npm make
```

> **Nota sobre Node.js**: El frontend (JSX) se sirve **transpilado on-the-fly** por el backend usando Node + Sucrase. No existe fallback de Babel en el navegador: si Node no está disponible, la interfaz no carga. Node es obligatorio.

---

## Método 1: Instalación con make (Recomendado)

Este es el método más rápido y confiable. Todos los comandos de desarrollo viven en el `Makefile` (ejecuta `make help` para ver la lista completa).

```bash
# 1. Clonar el repositorio
git clone https://github.com/Glitchboi-sudo/Blackwire.git
cd Blackwire

# 2. Instalar (crea el venv, instala deps y genera el certificado mitmproxy)
make install

# 3. Lanzar la aplicación (compila el frontend, arranca el backend y abre el navegador)
make run
```

Eso es todo. La app queda disponible en http://localhost:5000

### Qué hace `make install`

El objetivo `install` ejecuta `venv`, `deps` y `cert`:

1. Crea el entorno virtual en `venv/`
2. Actualiza pip e instala dependencias desde `requirements.txt`
3. Genera el certificado CA de mitmproxy en `~/.mitmproxy/` (solo si no existe)

### Comandos disponibles

| Comando | Descripción |
|---|---|
| `make install` | Crea el venv, instala dependencias y genera el certificado mitmproxy |
| `make run` | Compila el frontend, arranca el backend y abre el navegador |
| `make serve` | Backend en primer plano (Ctrl-C para detener) |
| `make start` | Backend en segundo plano |
| `make stop` | Detiene el backend |
| `make restart` | Reinicia el backend (necesario tras cambios en backend o extensiones) |
| `make compile` | Transpila `frontend/App.jsx` → `frontend/App.compiled.js` |
| `make cert` | Genera el certificado CA de mitmproxy si no existe |
| `make verify` | Verifica dependencias y que el frontend compila |
| `make clean` | Elimina venv, cachés y artefactos de runtime |
| `make help` | Lista todos los objetivos |

> **Importante**: No edites `frontend/App.compiled.js` a mano — es la salida de Sucrase y se sobrescribe en cada `make compile`. Edita siempre `frontend/App.jsx`.

---

## Método 2: Instalación Manual

Si prefieres control total sobre cada paso:

```bash
# 1. Crear y activar el entorno virtual
python3 -m venv venv
source venv/bin/activate

# 2. Actualizar pip e instalar dependencias Python
pip install --upgrade pip
pip install -r requirements.txt

# 3. Generar el certificado CA de mitmproxy (o usa `make cert`)
python3 -c "from mitmproxy import certs; certs.CertStore.from_store('$HOME/.mitmproxy', 'mitmproxy', 2048)"

# 4. Compilar el frontend
make compile

# 5. Arrancar el backend
make serve     # primer plano (Ctrl-C para parar)
# o
make run       # compila, arranca en segundo plano y abre el navegador
```

> Las dependencias de Node (Sucrase) ya vienen resueltas en el repo (`package.json` / `node_modules`). Si falta, instálalas con `npm install`.

---

## Versión Desktop (Tauri + Docker)

La versión Desktop empaqueta BlackWire como **aplicación standalone** con instaladores nativos y aislamiento Docker completo. 
### Cómo se construye

Los instaladores se generan con **GitHub Actions** mediante el workflow [`.github/workflows/desktop.yml`](https://github.com/Glitchboi-sudo/Blackwire/blob/main/.github/workflows/desktop.yml), que se dispara:

- Automáticamente al publicar un **tag** `v*` (por ejemplo `v1.0.0`), o
- Manualmente desde la pestaña **Actions** del repo (`workflow_dispatch`).

El workflow construye una imagen Docker compartida y produce un **GitHub Release** con instaladores:

- **Linux**: `.deb`, `.AppImage`, `.rpm`
- **macOS**: `.dmg`
- **Windows**: `.msi`

Descárgalos desde la sección [Releases](https://github.com/Glitchboi-sudo/Blackwire/releases).

### Características

- Aplicación nativa con Tauri (Rust + WebView)
- Backend aislado en Docker (ataques contenidos)
- Instaladores para Linux, macOS y Windows
- System tray y auto-gestión del contenedor
