Esta guía te ayudará a capturar tu primera petición HTTP en menos de 5 minutos.

## 1. Iniciar BlackWire

```bash
cd Blackwire
./launch-with-browser.sh
```

Esto abre automáticamente http://localhost:5000 en tu navegador.

**Alternativamente (sin abrir navegador):**
```bash
./start.sh
```

## 2. Crear un Proyecto

1. En la tab **Projects**, click "Create New Project"
2. Ingresa un nombre (ej. "my-first-project")
3. Click "Create"

Los proyectos organizan tu trabajo - cada uno tiene su propia base de datos SQLite.

## 3. Iniciar el Proxy

1. Click el botón **"▶ Start"** en la esquina superior derecha
2. Confirma que el puerto es 8080 (default)
3. El proxy está ahora escuchando en `localhost:8080`

## 4. Configurar tu Navegador

Necesitas apuntar tu navegador al proxy de BlackWire.

### Opción A: Usar un Perfil Temporal de Firefox

```bash
# Crear perfil temporal
firefox -P temp-profile --no-remote

# En Firefox Preferences:
# Network Settings → Manual Proxy Configuration
# HTTP Proxy: localhost
# Port: 8080
# Marca: "Also use this proxy for HTTPS"
```

### Opción B: FoxyProxy (Recomendado)

1. Instala la extensión FoxyProxy
2. Crea un proxy con:
   - Hostname: `localhost`
   - Port: `8080`
   - Type: HTTP
3. Activa el proxy

### Opción C: Configurar Proxy del Sistema

**GNOME:**
```bash
gsettings set org.gnome.system.proxy mode 'manual'
gsettings set org.gnome.system.proxy.http host 'localhost'
gsettings set org.gnome.system.proxy.http port 8080
```

## 5. Navegar y Capturar Tráfico

1. En tu navegador configurado, visita: http://example.com
2. Ve a la tab **History** en BlackWire
3. Verás todas las peticiones capturadas en tiempo real

**Cada request muestra:**
- Método HTTP (GET, POST, etc.)
- Host y path
- Status code
- Tamaño de response
- Timestamp

## 6. Inspeccionar un Request

1. Click en cualquier request de la lista
2. El panel derecho muestra:
   - **Request** tab: Headers y Body enviados
   - **Response** tab: Headers y Body recibidos
3. Click "Pretty Print" para formatear JSON/XML/HTML

## 7. Enviar al Repeater

1. Click derecho en un request → "Send to Repeater"
2. Ve a la tab **Repeater**
3. Modifica el request (headers, body, URL)
4. Click **"Send"** para reenviar
5. Inspecciona la response

## 8. Habilitar Intercept (Opcional)

Para pausar y modificar requests en tiempo real:

1. Click **"Intercept"** en la esquina superior
2. Activa **"Intercept Requests"**
3. Navega en tu navegador
4. Cada request se pausará en BlackWire
5. Modifica lo que necesites
6. Click **"Forward"** para enviar o **"Drop"** para descartar

## 9. Usar HTTPQL para Filtrar

En el campo de búsqueda de History, prueba:

```
# Solo requests GET
req.method eq GET

# Solo responses exitosas
resp.code eq 200

# Filtrar por host
req.host cont example.com

# Combinar filtros
req.method eq POST AND resp.code gte 400
```

## 10. Parar el Server

Cuando termines:

```bash
./stop.sh
```

O click el botón **⏻** en la esquina superior derecha de la UI.