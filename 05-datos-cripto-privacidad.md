# Datos, criptografía y privacidad

## 3.11 Gestión Criptográfica y de Secretos (OBLIGATORIO)
1. **CSPRNG** exclusivo. Prohibido `Math.random()`, `rand()`, `random.random()` para seguridad.
2. **KMS / HSM** para claves maestras. Variables de entorno solo con tokens de acceso al KMS.
3. **Cifrado Envelope** para datos en reposo.
4. **Rotación Automática** de claves y certificados sin downtime.
5. **Algoritmos aprobados**: AES-256-GCM, ChaCha20-Poly1305, SHA-256/SHA-3, Ed25519, P-256/P-384. Prohibidos MD5, SHA1, DES, 3DES, RC4, ECB.
6. **Gestión de certificados**: renovación automática (ACME), revocación (OCSP/CRL), pinning cuando aplique.
7. **Destrucción segura de secretos** en memoria (zeroización).
8. **Secret scanning** en commits y en historial de git.
9. **Rotación de secretos** con SLA documentado (máx. 90 días para secretos de aplicación; 24h ante sospecha de compromiso).

## 3.12 Privacidad de Datos y Ciclo de Vida (ISO 27701 / GDPR)
1. **Minimización y Retención** con TTL definido por tipo de dato.
2. **Derecho al Olvido**: capacidad técnica de borrado o anonimización irreversible.
3. **Enmascaramiento en Logs**: prohibido registrar PII, tokens, sesiones, contraseñas o datos financieros.
4. **Clasificación de datos**: público, interno, confidencial, restringido.
5. **Consentimiento y auditoría** con revocación.
6. **Transferencias internacionales** conformes (SCCs, adecuación).
7. **Data Residency** cuando el cliente o la regulación lo exija (ver 3.27).
8. **DPIA** (Data Protection Impact Assessment) para tratamientos de alto riesgo.
9. **Registro de actividades de tratamiento** (ROPA).
10. **Cookie consent** conforme a GDPR/ePrivacy cuando aplique.

## 3.22 Post-Quantum Cryptography readiness (OBLIGATORIO a partir de 2026)
Dado el calendario de migración NIST (deprecación de RSA/ECC hacia 2030-2035):
1. **Inventario de usos criptográficos** (criptografía, firmas, KEM) documentado.
2. **Cripto-agilidad**: la arquitectura DEBE permitir cambiar algoritmos sin reescribir el sistema.
3. **Soporte para algoritmos PQC** donde estén disponibles y maduros:
   - **ML-KEM (FIPS 203)** para intercambio de claves.
   - **ML-DSA (FIPS 204)** para firmas digitales.
   - **SLH-DSA (FIPS 205)** para firmas de respaldo.
4. **Modo híbrido** (clásico + PQC) en TLS cuando el stack lo soporte.
5. **Firma de artefactos** con algoritmos vigentes; plan de migración documentado a PQC.
6. **Protección "harvest now, decrypt later"**: para datos de larga vida (PII, financieros, salud), evaluar cifrado con algoritmos PQC o híbridos.
7. **Plan de migración PQC** documentado con hitos y responsables.

## 6.1 Variables de entorno
Toda configuración no sensible DEBE estar en variables de entorno. Los secretos DEBEN gestionarse con KMS/HSM.

`.env.example` con, como mínimo:
- Entorno de ejecución y URLs base.
- Base de datos (identificador del motor, NO contraseña maestra).
- Endpoint del KMS y identificadores de claves (NO las claves).
- Autenticación y sesiones.
- Correo saliente (SMTP con TLS).
- Integraciones externas.
- Límites de tasa y configuración de seguridad.
- Observabilidad, trazabilidad y logging.
- Modo de red (LAN o dominio).
- Rutas de datos y respaldos configurables.
- Identidad del usuario de sistema que ejecuta la aplicación.

> **PARÁMETROS DEL PROYECTO:** variables específicas, valores por defecto seguros y validación al arranque.

## 6.4 Base de datos
- Motor elegido según dominio (3.5).
- Capa de abstracción obligatoria.
- Migraciones versionadas y portables.
- Claves foráneas, restricciones, índices.
- Transacciones para operaciones críticas.
- Auditoría de cambios sensibles.
- **Cifrado en reposo** a nivel de volumen/BD.
- **Respaldos inmutables**, cifrados, con pruebas de restauración.
- Cuenta de aplicación con permisos mínimos.
- Prohibido SQLite sin autorización.
- Prohibido SQL sin parametrizar.
- **RLS** si aplica multi-tenancy.
- **DAM** en producción cuando aplique.
