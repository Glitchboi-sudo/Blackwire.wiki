# BlackWire

**BlackWire** es un proxy interceptor HTTP/HTTPS de código abierto diseñado para pruebas de seguridad, análisis de tráfico web y debugging de aplicaciones. Ofrece una alternativa ligera, portable y extensible a herramientas como Burp Suite o OWASP ZAP.

## ¿Por qué BlackWire?

### Diseñado para Pentesters
- Interceptor de tráfico con control total sobre requests/responses
- HTTPQL para filtrado avanzado de tráfico
- Collections para automatizar workflows de testing
- Sensitive Discovery con 50+ patrones de secrets

### Portable y Ligero
- Sin instalación compleja - solo `make install` y listo
- 100% portable - funciona desde cualquier directorio
- Bases de datos SQLite por proyecto
- **Versión Desktop**: Empaquetado con PyInstaller + Docker para distribución standalone

### Altamente Extensible
- Sistema de extensiones en Python
- UI generada automáticamente con schemas JSON
- Acceso total al motor mitmproxy

### Features Modernas
- 17 temas de color incluidos
- Import/Export compatible con Burp Suite
- WebSocket viewer
- JWT analyzer con documentación de ataques
- Servidor MCP integrado para agentes de IA
- **Docker isolation**: Versión desktop con contenedor aislado para máxima seguridad

## Stack Técnico

- **Backend**: FastAPI + Python (3.9+)
- **Motor de interceptación**: mitmproxy
- **Frontend**: aplicación de escritorio nativa en PySide6/Qt (la única UI)
- **Almacenamiento**: SQLite, una base de datos por proyecto

> **v2.0.0**: la antigua UI web (React) está EOL y fue eliminada; la única interfaz es la app de escritorio nativa.

La app de escritorio se ejecuta en el host y se comunica con el backend a través de REST + WebSocket.

## Empezar

- **[Instalación](02-Instalacion)** — requisitos y puesta en marcha con `make`
- **[Certificados SSL](03-Certificados-SSL)** — instalar el CA de mitmproxy para HTTPS
- **[Quick Start](04-Quick-Start)** — captura tu primera petición en menos de 5 minutos

## Repositorio

Código fuente: [github.com/Glitchboi-sudo/Blackwire](https://github.com/Glitchboi-sudo/Blackwire)
