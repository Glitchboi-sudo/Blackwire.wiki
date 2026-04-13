**BlackWire** es un proxy interceptor HTTP/HTTPS de código abierto diseñado para pruebas de seguridad, análisis de tráfico web y debugging de aplicaciones. Ofrece una alternativa ligera, portable y extensible a herramientas como Burp Suite o OWASP ZAP.

## ¿Por qué BlackWire?

### Diseñado para Pentesters
- Interceptor de tráfico con control total sobre requests/responses
- HTTPQL para filtrado avanzado de tráfico
- Collections para automatizar workflows de testing
- Sensitive Discovery con 50+ patrones de secrets

### Portable y Ligero
- Sin instalación compleja - solo `./install.sh`
- 100% portable - funciona desde cualquier directorio
- Frontend web moderno - no requiere Java
- Bases de datos SQLite por proyecto
- **Versión Desktop**: Empaquetado con Tauri + Docker para distribución standalone

### Altamente Extensible
- Sistema de extensiones en Python
- UI generada automáticamente con schemas JSON
- UI dinámica con archivos `.ui.jsx` sin recompilar
- Acceso total al motor mitmproxy

### Features Modernas
- 15 temas de color incluidos
- Import/Export compatible con Burp Suite
- Git integration integrada
- WebSocket viewer
- JWT analyzer con documentación de ataques
- **Docker isolation**: Versión desktop con contenedor aislado para máxima seguridad