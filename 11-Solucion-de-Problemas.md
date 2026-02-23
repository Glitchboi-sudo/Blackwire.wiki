
## Problemas Comunes

### Port Already in Use

**Error**: `Address already in use: 5000` or `8080`

**Solution 1 - Kill process:**
```bash
# Find process
lsof -i :5000
lsof -i :8080

# Kill it
kill <PID>
```

**Solution 2 - Use stop script:**
```bash
./stop.sh
```

**Solution 3 - Change port:**
```python
# Edit backend/main.py
uvicorn.run(app, host="127.0.0.1", port=5001)
```

---

### Python Version Too Old

**Error**: `Python 3.8+ required`

**Solution - Instalar versión más reciente Python:**

**Ubuntu/Debian:**
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.10 python3.10-venv
```

**Alternativa - Use pyenv:**
```bash
curl https://pyenv.run | bash
pyenv install 3.10.0
pyenv local 3.10.0
```

---

### SSL Certificate Not Working

**Problem**: HTTPS traffic not decrypting

**Solution 1 - Reinstall certificate:**
```bash
rm -rf ~/.mitmproxy
./install.sh
```

**Solution 2 - Verify certificate is installed:**

Firefox:
- Preferences → Certificates → View Certificates → Authorities
- Search for "mitmproxy"

Chrome:
```bash
certutil -d sql:$HOME/.pki/nssdb -L | grep mitmproxy
```

**Solution 3 - Check browser proxy config:**
- Must be `localhost:8080`
- Must check "Use for HTTPS"

---

### Frontend Not Loading

**Problem**: Página en blanco or "No se puede conectar"

**Check 1 - Is backend running?**
```bash
curl http://localhost:5000/api/projects
```

**Check 2 - Check browser console:**
- Press F12 → Console tab
- Buscar errors

**Check 3 - Clear cache:**
```bash
# Recarga fuerte
Ctrl + Shift + R (Linux/Windows)
Cmd + Shift + R (Mac)
```

**Check 4 - Verificar que el archivo existe:**
```bash
ls frontend/App.compiled.js
```

Si falta:
```bash
cd frontend
npx sucrase App.jsx -d . --transforms jsx
```

---

### Proxy Not Capturing Traffic

**Check 1 - Proxy is running:**
- Buscar "▶ Start" button (green = running)

**Check 2 - Browser proxy config:**
```bash
# Should be:
HTTP Proxy: localhost:8080
HTTPS Proxy: localhost:8080
```

**Check 3 - Certificado instalado:**
- See "SSL Certificate Not Working" section

**Check 4 - Scope rules:**
- Tab "Scope" → Check include/exclude rules
- Temporarily remove all rules to test

---

### Extension Not Loading

**Problem**: Extension doesn't appear in tab Extensions

**Check 1 - Archivo existe:**
```bash
ls backend/extensions/my_extension.py
```

**Check 2 - EXTENSION_META correct:**
```python
# Debe tener at minimum:
EXTENSION_META = {
    "name": "my_extension",
    "title": "My Extension",
    "description": "...",
    "default_config": {"enabled": False}
}
```

**Check 3 - register() function:**
```python
def register():
    return MyExtensionClass()
```

**Check 4 - Check backend logs:**
```bash
# Buscar errors when starting
./start.sh
```

---

### Database Corruption

**Symptoms**:
- "Base de datos bloqueada" errors
- Requests faltantes
- Caídas del sistema

**Solution 1 - Cerrar todas las conexiones:**
```bash
./stop.sh
# Espera 5 seconds
./start.sh
```

**Solution 2 - Verificar integridad de la base de datos:**
```bash
sqlite3 projects/my-project/data.db "PRAGMA integrity_check;"
```

**Solution 3 - Respaldar y recuperar:**
```bash
# Backup
cp projects/my-project/data.db projects/my-project/data.db.backup

# Recover
sqlite3 projects/my-project/data.db.backup ".dump" | sqlite3 projects/my-project/data.db.new
mv projects/my-project/data.db.new projects/my-project/data.db
```

---

### Permission Denied

**Error**: `Permiso denegado: './start.sh'`

**Solución:**
```bash
chmod +x *.sh
```

---

### venv Not Found

**Error**: `venv/bin/activate: No such file or directory`

**Solución:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

---

### Lanzador de Escritorio Not Working

**Problem**: Launcher in menu doesn't start BlackWire

**Check 1 - Launcher installed:**
```bash
ls ~/.local/share/applications/blackwire.desktop
```

**Check 2 - Path correct:**
```bash
cat ~/.local/share/applications/blackwire.desktop | grep Exec
```

Should match your actual BlackWire path.

**Solution - Reinstall:**
```bash
./uninstall-desktop.sh
./install-desktop.sh
```

---

### High Memory Usage

**Cause**: Large number of requests in database

**Solution 1 - Clean old requests:**
```sql
DELETE FROM requests WHERE timestamp < date('now', '-30 days');
```

**Solution 2 - Crear nuevo project:**
- Export important data
- Create fresh project
- Import only needed data

**Solution 3 - Increase system limits:**
```bash
# Check current limit
ulimit -v

# Increase
ulimit -v unlimited
```

---

### Can't Stop Server

**Problem**: `./stop.sh` doesn't work

**Solution 1 - API shutdown:**
```bash
curl -X POST http://localhost:5000/api/shutdown
```

**Solution 2 - Find and kill:**
```bash
ps aux | grep main.py
kill <PID>
```

**Solution 3 - Force kill:**
```bash
pkill -9 -f "python.*main.py"
pkill -9 -f mitmproxy
```

---

## Obtener Ayuda

If puedes't solve your issue:

1. **Check logs**: Look at terminal output when starting
2. **Search issues**: https://github.com/Glitchboi-sudo/Blackwire/issues
3. **Create issue**: Proporciona:
   - OS and version
   - Python version
   - Mensaje de error completo
   - Pasos para reproducir
   - Logs

---

## Consejos de Rendimiento

### Carga Lenta del Frontend

**Solution 1 - Install Node.js:**
```bash
sudo apt install nodejs npm
npm install --save-dev sucrase
```

**Solution 2 - Pre-compilar:**
```bash
cd frontend
npx sucrase App.jsx -d . --transforms jsx
```

### Consultas Lentas de Base de Datos

**Solution 1 - Agregar índices:**
```sql
CREATE INDEX idx_requests_timestamp ON requests(timestamp);
CREATE INDEX idx_requests_host ON requests(host);
```

**Solution 2 - Enable Modo WAL:**
```sql
PRAGMA journal_mode=WAL;
```

### Carga Lenta de Extensiones

**Verificar:** Demasiadas habilitadas extensions

**Solución:** Deshabilitar las no usadas extensions

---

