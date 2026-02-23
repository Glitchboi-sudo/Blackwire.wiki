BlackWire usa **mitmproxy** para interceptar tráfico HTTPS. Para ver tráfico cifrado necesitas instalar el certificado CA.

### Ubicación del Certificado

```bash
~/.mitmproxy/mitmproxy-ca-cert.pem
```

### Instalar en Navegador

#### Firefox
1. Preferences → Privacy & Security → Certificates → View Certificates
2. Authorities → Import
3. Selecciona: `~/.mitmproxy/mitmproxy-ca-cert.pem`
4. Marca: "Trust this CA to identify websites"

#### Chrome/Chromium
1. Settings → Privacy and Security → Security → Manage Certificates
2. Authorities → Import
3. Selecciona: `~/.mitmproxy/mitmproxy-ca-cert.pem`
4. Marca: "Trust this certificate for identifying websites"

### Instalar a Nivel Sistema (Linux)

**Ubuntu/Debian:**
```bash
sudo cp ~/.mitmproxy/mitmproxy-ca-cert.pem /usr/local/share/ca-certificates/mitmproxy.crt
sudo update-ca-certificates
```

**Fedora/RHEL:**
```bash
sudo cp ~/.mitmproxy/mitmproxy-ca-cert.pem /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust
```

**Arch Linux:**
```bash
sudo trust anchor ~/.mitmproxy/mitmproxy-ca-cert.pem
```