# Seguridad base

## 3.2 Seguridad (Web + API + LLM)
- **OWASP Top 10 vigente** (Web).
- **OWASP API Security Top 10 vigente** (ver 3.16).
- **OWASP LLM Top 10 vigente** (ver 3.10).
- **OWASP ASVS mínimo Nivel 3**.
- **NIST SP 800-53 Rev. 5**, controles aplicables de: AC, AU, IA, SC, SI, CM.
- **NIST SP 800-207 (Zero Trust Architecture)**.
- **NIST SP 800-57** para gestión del ciclo de vida de claves criptográficas.
- **NIST SSDF / SLSA** para seguridad de la cadena de suministro de software.
- **NIST FIPS 140-3** para módulos criptográficos cuando aplique.
- **NIST IR 8547 / FIPS 203-205** para preparación Post-Quantum (ver 3.20).
- **OWASP Cheat Sheets** para autenticación, sesiones, contraseñas, APIs, validación y LLMs.
- Seguridad por diseño y por defecto (ver 3.8).
- Principio de mínimo privilegio (ver 3.9).
- Defensa en profundidad.
- Validación de entradas y escape de salidas.
- Consultas parametrizadas; prohibido concatenar SQL o equivalentes.
- Protección contra XSS, CSRF, SSRF, IDOR/BOLA, fuerza bruta, enumeración de usuarios y escalamiento de privilegios.
- Cabeceras de seguridad: CSP, HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy, Cross-Origin-Opener-Policy, Cross-Origin-Resource-Policy, Cross-Origin-Embedder-Policy.
- CORS restrictivo por origen, método y cabecera.
- Rate limiting en login, registro, recuperación de contraseña y endpoints sensibles.
- **TLS 1.3 obligatorio** en tránsito. TLS 1.2 solo como fallback estrictamente justificado y documentado. Prohibido TLS 1.0/1.1.
- **Cipher suites restrictivos:** solo AES-GCM, ChaCha20-Poly1305, curves P-256/P-384/X25519. Prohibidos RC4, 3DES, CBC en modos vulnerables, RSA para intercambio de claves.
- Cifrado en reposo para datos sensibles con algoritmos aprobados (AES-256-GCM o equivalente).
- Gestión segura de secretos: prohibido hardcodear credenciales, tokens o claves.
- Variables de entorno obligatorias para configuración no sensible; **nunca para claves maestras** (ver 3.11).
- Dependencias revisadas, con licencias compatibles y sin vulnerabilidades críticas conocidas.
- **SBOM firmado** (CycloneDX o SPDX) + **VEX** (Vulnerability Exploitability eXchange).
- **Firma criptográfica de artefactos** mediante Cosign/Sigstore o equivalente.
- **Autenticación sin contraseña:** soporte obligatorio para **FIDO2 / WebAuthn (Passkeys)** como método preferente.
- **Subresource Integrity (SRI)** y **Trusted Types** en frontend cuando aplique.

## 3.7 Zero Trust (OBLIGATORIO)
Todo sistema DEBE diseñarse y operarse bajo **NIST SP 800-207**.
1. **Verificar explícitamente cada acceso**; no existe perímetro de confianza.
2. **Mínimo privilegio en todo nivel**.
3. **Asumir compromiso (assume breach)**.
4. **Verificación continua de sesión y contexto**; reautenticación en operaciones sensibles.
5. **Autenticación mutua entre servicios internos** (mTLS, tokens firmados, SPIFFE/SPIRE).
6. **Autorización por recurso y por acción** (RBAC/ABAC + verificación de propiedad).
7. **Segmentación de red**.
8. **Cifrado interno** entre servicios.
9. **Auditoría de todo acceso**.
10. **Sin credenciales estáticas de larga vida** cuando exista alternativa.
11. **Política de denegación por defecto**.

> **PARÁMETROS DEL PROYECTO:** modelo de identidades, federación, políticas de segmentación y matriz de accesos.

## 3.8 Security by Design (OBLIGATORIO)
1. **Cada decisión de diseño evalúa su impacto en seguridad** y se documenta.
2. **Amenazas modeladas desde el inicio** (ver 3.15).
3. **Seguro por defecto**.
4. **Fallar de forma segura (fail secure)**.
5. **Defensa en profundidad**.
6. **Reducción de superficie de ataque**.
7. **Secretos fuera del código y fuera de los logs**.
8. **Datos mínimos** (minimización).
9. **Privacidad por diseño**.
10. **Revisión de seguridad obligatoria** antes de cada entrega.

## 3.9 Mínimo privilegio (OBLIGATORIO)
1. **Cuentas de usuario**: permisos mínimos (RBAC/ABAC).
2. **Cuentas de servicio**: identidad propia por servicio.
3. **Procesos**: usuario y permisos mínimos.
4. **Base de datos**: cuenta de aplicación sin admin ni DDL en producción.
5. **Sistema operativo**: usuario de sistema sin privilegios (ver 7.7).
6. **Contenedores**: no root, filesystem de solo lectura, capabilities reducidas.
7. **Acceso temporal elevado**: temporal, auditado, justificado (JIT access).
8. **Revisión periódica de permisos**.
9. **Segregación de funciones (SoD)** en operaciones críticas.
10. **Principio de cuatro ojos** en cambios críticos.

## 3.15 Threat Modeling Formal (OBLIGATORIO)
El agente DEBE aplicar una metodología formal de modelado de amenazas antes de programar cada módulo.
1. **Metodología obligatoria**: STRIDE (para amenazas), PASTA (para riesgo) o LINDDUN (para privacidad).
2. **Artefactos obligatorios**:
   - Diagrama de flujo de datos (DFD) o de arquitectura con fronteras de confianza.
   - Inventario de activos (datos, servicios, credenciales, claves).
   - Inventario de actores (usuarios, servicios, atacantes, insiders).
   - Catálogo de amenazas con su mitigación asociada.
   - Registro de riesgos residuales aceptados explícitamente.
3. **Revisión obligatoria** por el Auditor Senior antes de iniciar la implementación.
4. **Actualización** ante cambios arquitectónicos significativos.
