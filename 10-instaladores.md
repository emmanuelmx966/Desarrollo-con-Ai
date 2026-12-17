# Instaladores

## 7. INSTALADORES OBLIGATORIOS (PRODUCCIÓN Y DESARROLLO)
Todo proyecto DEBE entregar **cuatro instaladores**:

| Entorno | Sistema operativo | Instalador obligatorio |
|---|---|---|
| Producción | Linux Ubuntu Server (LTS soportado) | Instalador de producción para Linux |
| Producción | Windows Server (versión soportada) | Instalador de producción para Windows |
| Desarrollo | Linux Ubuntu (Desktop o Server) | Instalador de desarrollo para Linux |
| Desarrollo | Windows (10/11 o versión soportada) | Instalador de desarrollo para Windows |

Cada instalador DEBE cumplir el siguiente flujo obligatorio en orden:

### 7.1 Fase 1 — Detección y validación de compatibilidad
1. Detectar SO y versión exacta.
2. Verificar requisitos: arquitectura, RAM, disco, CPU, red, permisos, dependencias.
3. Si NO compatible: **DETENER** con mensaje claro, código de salida ≠ 0, sin cambios en el sistema.
4. Si compatible: continuar.

### 7.2 Fase 2 — Preparación de dependencias
1. **Comprobar** todo lo necesario.
2. Si falta: **instalar primero** con gestor de paquetes nativo, verificando éxito.
3. NO continuar hasta que **todas** las dependencias estén presentes.
4. Registrar cada paso.

### 7.3 Fase 3 — Instalación del sistema
1. **Verificar firma criptográfica** del paquete. Si inválida, abortar.
2. Desplegar archivos de la aplicación.
3. Configurar BD y ejecutar migraciones.
4. Configurar servicios del sistema.
5. Configurar variables de entorno y conexión al KMS.
6. Verificar integridad.

### 7.4 Fase 4 — Configuración del administrador
1. Solicitar **correo electrónico** del administrador.
2. Solicitar **contraseña** con política fuerte.
3. **Ofrecer registro de FIDO2/Passkey** como método preferente.
4. Crear usuario administrador con privilegios mínimos.
5. Confirmar y permitir primer login.
6. Recomendar y facilitar MFA.

### 7.5 Fase 5 — Modo de red y exposición
Preguntar explícitamente:

**Opción A — Local (LAN)**
- Accesible **solo desde LAN**.
- NO expuesto a Internet.
- Firewall bloquea tráfico externo.
- Bind a interfaz LAN.

**Opción B — Dominio**
- Accesible **solo por dominio configurado**.
- **HTTPS obligatorio con TLS 1.3**.
- Certificado válido (Let's Encrypt o provisto).
- Redirección o bloqueo de HTTP.
- HSTS, CSP, cabeceras de seguridad, hardening.

### 7.6 Fase 6 — Endurecimiento de seguridad
1. Rate limiting estricto en login y endpoints sensibles.
2. Fail2ban o equivalente.
3. Firewall con denegación por defecto.
4. Deshabilitar servicios innecesarios.
5. Cabeceras de seguridad.
6. Bloqueo de cuenta y backoff.
7. Logging de auditoría.
8. Auditd (Linux) o Advanced Audit Policy (Windows) → SIEM remoto e inmutable.
9. Documentar decisiones de seguridad.
10. Aplicar mínimo privilegio (7.7).
11. **WAF y DDoS protection** si es modo dominio.
12. **SPF, DKIM, DMARC** si envía correos.
13. **Configurar backups inmutables** y probar restauración.

### 7.7 Fase 7 — Creación del usuario de sistema sin privilegios (OBLIGATORIO)
1. **Crear usuario de sistema dedicado** (ej. `appuser`, `svc_<proyecto>`).
2. **NO tener sudo** ni privilegios administrativos.
3. En Windows: **cuenta de servicio sin privilegios de administrador**.
4. **Propietario (owner)** de: directorio de aplicación, datos, logs, configuración.
5. **Servicio del sistema ejecutado como ese usuario**, NO como `root`/`Administrator`.
6. **Solo lectura** del código desplegado.
7. **Secretos** accesibles solo por ese usuario.
8. **Sin shells interactivas** innecesarias en producción.
9. **Operaciones administrativas** con usuario administrador distinto.
10. **Registrar** creación, permisos y propósito en log.

> **PARÁMETROS DEL PROYECTO:** nombre del usuario de sistema, rutas, permisos exactos.

### 7.8 Requisitos transversales
- Idempotentes o detectar instalaciones previas.
- Logs detallados y verificables.
- Fallar de forma segura y reversible cuando sea posible.
- Ejecutables de forma desatendida con parámetros.
- Verificación de integridad y firma.
- Documentados (uso, prerrequisitos, troubleshooting).
- Cumplen **Security by Design** y **Zero Trust**.

> **PARÁMETROS DEL PROYECTO:** versiones mínimas de SO, puertos, nombres de servicio, rutas, proveedor de certificados y nombre del usuario.
