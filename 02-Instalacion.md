## Requisitos Previos

### Sistema Operativo
- Linux (cualquier distribución moderna)
- Python 3.8 o superior
- Node.js y npm (opcional pero recomendado para mejor performance)

### Dependencias del Sistema

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv nodejs npm
```

**Fedora/RHEL/CentOS:**
```bash
sudo dnf install python3 python3-pip nodejs npm
```

**Arch Linux:**
```bash
sudo pacman -S python python-pip nodejs npm
```

> **Nota sobre Node.js**: Se usa para pre-transpilación de JSX con Sucrase. Si no está disponible, la app funciona igual pero carga más lento (usa Babel en el browser como fallback).

---

## Método 1: Instalador Automático (Recomendado)

Este es el método más rápido y confiable:

```bash
# 1. Clonar el repositorio
git clone https://github.com/Glitchboi-sudo/Blackwire.git
cd Blackwire

# 2. Ejecutar el instalador
chmod +x install.sh
./install.sh

# 3. Lanzar la aplicación
./launch-with-browser.sh
```

### Qué hace el instalador

El script `install.sh` realiza automáticamente:

1. ✅ Verifica versión de Python (3.8+)
2. ✅ Verifica/instala pip
3. ✅ Crea entorno virtual en `venv/`
4. ✅ Instala dependencias desde `requirements.txt`
5. ✅ Crea directorios necesarios (`projects/`)
6. ✅ Genera certificados SSL de mitmproxy
7. ✅ Hace ejecutables todos los scripts `.sh`
8. ✅ Opcionalmente instala launcher en el menú de aplicaciones

---

## Método 2: Instalación Manual

Si prefieres control total:

```bash
# 1. Crear entorno virtual
python3 -m venv venv

# 2. Activar entorno
source venv/bin/activate

# 3. Actualizar pip
pip install --upgrade pip

# 4. Instalar dependencias Python
pip install -r requirements.txt

# 5. Instalar sucrase (opcional pero recomendado)
npm install --save-dev sucrase

# 6. Crear directorios necesarios
mkdir -p projects

# 7. Hacer scripts ejecutables
chmod +x *.sh

# 8. Generar certificados SSL
python3 -c "from mitmproxy import options; from mitmproxy.tools import main; main.mitmproxy([])" &
sleep 2
pkill -f mitmproxy

# 9. Iniciar
./launch-with-browser.sh
```

---

## Desktop Launcher

### Instalar en el Menú de Aplicaciones

Esto permite iniciar BlackWire desde el menú de aplicaciones sin terminal:

```bash
./install-desktop.sh
```

Después de la instalación:
- Busca "Blackwire" en el launcher de tu DE
- Fijalo al dock/panel para acceso rápido
- Asigna un atajo de teclado personalizado

El launcher:
- Inicia el server en background
- Abre el navegador automáticamente
- No deja terminales abiertas

### Desinstalar Launcher

```bash
./uninstall-desktop.sh
```
