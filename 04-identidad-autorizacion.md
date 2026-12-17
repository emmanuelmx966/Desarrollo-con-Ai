# Identidad y autorización

## 3.2.1 Endurecimiento obligatorio del login (endpoint crítico)
El login es el punto más atacado de todo sistema. El mecanismo de autenticación DEBE cumplir como mínimo:
- **Rate limiting estricto y por capas**: por IP, por cuenta, por dispositivo y global; aplicado también a nivel de API Gateway. Ventanas cortas y bloqueos progresivos.
- **Bloqueo temporal de cuenta** tras intentos fallidos consecutivos, con backoff exponencial y notificación al usuario.
- **Protección contra enumeración de usuarios**: respuestas uniformes y tiempos constantes.
- **Hash de contraseñas con Argon2id** (preferido) o bcrypt con costo adecuado; prohibido MD5, SHA1 o SHA256 sin sal.
- **Política de contraseñas fuertes** con verificación en registro y cambio.
- **Verificación de contraseñas filtradas** contra HIBP o equivalente (k-anonymity).
- **Soporte para FIDO2 / Passkeys** como mecanismo primario o secundario.
- **CAPTCHA o prueba de esfuerzo** tras umbral de intentos fallidos (preferentemente proof-of-work no invasivo).
- **Detección de credential stuffing** y patrones anómalos (velocity, device fingerprint, IP reputation).
- **Registro de auditoría** de cada intento (éxito y fallo), sin almacenar contraseñas.
- **Cookies de sesión** con `HttpOnly`, `Secure`, `SameSite=Strict` o `Lax` según el caso, y prefijo `__Host-` o `__Secure-`.
- **Rotación de tokens** y revocación en logout, cambio de contraseña y eventos sensibles.
- **Aislamiento de sesiones:** invalidación selectiva por dispositivo.
- **MFA/2FA** obligatorio en roles administrativos, preferentemente FIDO2.
- **HTTPS obligatorio** en todo entorno expuesto; prohibido login por HTTP.
- **Cabeceras anti-caché** en respuestas de autenticación.
- **Protección CSRF** en formularios de login.
- **Fail2ban o equivalente** a nivel de servidor.
- **Verificación continua** de la sesión: reautenticación en operaciones sensibles (Zero Trust).
- **Autenticación adaptativa / step-up** basada en riesgo (dispositivo nuevo, geolocalización anómala, hora inusual).
- **Notificación al usuario** de nuevos inicios de sesión y cambios de credenciales.
- **Protección contra timing attacks** en comparación de credenciales.
- **Bloqueo de fuerza bruta distribuida** (botnet) con detección de patrones multi-IP.

## 3.16 Autorización Estricta en Backend (OBLIGATORIO — CRÍTICO)
**Principio Fundamental:** La seguridad NO depende de la interfaz de usuario. La UI solo es una conveniencia visual; el backend es la barrera real e infranqueable. **Ocultar un elemento en la UI sin validar autorización en backend es una brecha de seguridad inaceptable** (OWASP A01:2021 Broken Access Control, API1: BOLA, API5: BFLA).

Reglas obligatorias:
1. **Autorización en CADA endpoint:** Todo endpoint DEBE validar permisos ANTES de ejecutar cualquier acción. No existe "endpoint público" sin autenticación/autorización explícita y documentada.
2. **Verificación de permisos por acción:** Cada operación (crear, leer, actualizar, eliminar, ejecutar función, consultar) DEBE validar que el usuario tiene el permiso específico para esa acción sobre ese recurso.
3. **Denegación por defecto:** Si no hay una regla explícita que permita el acceso, el acceso DEBE ser denegado. No se asume permiso por omisión.
4. **Prohibición absoluta de seguridad por ocultamiento:**
   - NO se debe confiar en que la UI oculte elementos para proteger el sistema.
   - NO se debe asumir que el usuario "no va a descubrir" endpoints ocultos.
   - NO se debe ocultar un botón, menú o ruta en el frontend como única medida de seguridad.
   - La seguridad DEBE estar en el backend, no en la interfaz.
   - La UI PUEDE ocultar elementos para mejorar UX, pero el backend DEBE validar siempre.
5. **Matriz de permisos documentada:** Todo sistema DEBE tener una matriz explícita que defina:
   - Qué roles existen.
   - Qué permisos tiene cada rol (granulares, formato `recurso:acción`, ej: `users:read`, `users:delete`, `reports:export`).
   - Qué recursos puede acceder cada permiso.
   - Qué acciones (CRUD + custom) puede ejecutar sobre cada recurso.
6. **Verificación de propiedad del recurso:** Además de verificar permisos, el sistema DEBE verificar que el usuario es propietario del recurso o tiene permiso explícito sobre ese recurso específico (prevención de IDOR/BOLA).
7. **Respuestas uniformes ante denegación:** Cuando se deniega acceso, el sistema DEBE responder con:
   - HTTP 403 Forbidden (o 404 si la política es no revelar existencia del recurso).
   - Mensaje genérico: "Acceso denegado" o "No tiene permisos para realizar esta acción".
   - NO revelar detalles internos (ej. "El usuario X no existe" vs "Credenciales inválidas").
8. **Auditoría de denegaciones:** Todo intento de acceso denegado DEBE registrarse en logs de auditoría con:
   - Identidad del usuario (o IP si no autenticado).
   - Recurso intentado.
   - Acción intentada.
   - Timestamp.
   - Resultado (denegado) y motivo.
9. **Pruebas de autorización obligatorias:** El sistema DEBE incluir pruebas que validen:
   - Usuarios sin permisos NO pueden acceder a endpoints protegidos (incluso si llaman directamente a la API).
   - Usuarios con permisos parciales solo pueden ejecutar acciones autorizadas.
   - Usuarios NO pueden acceder a recursos de otros usuarios (IDOR/BOLA).
   - La manipulación de tokens/sesiones NO otorga permisos adicionales.
   - Las pruebas se ejecutan llamando directamente a la API, no a través de la UI.
10. **Separación de validación UI y backend:**
    - La UI PUEDE ocultar elementos basándose en permisos (para mejor UX).
    - El backend DEBE validar permisos independientemente de lo que haga la UI.
    - La UI y el backend NO deben compartir lógica de autorización (el backend es la fuente de verdad).
    - El frontend NO debe tomar decisiones de seguridad; solo refleja el estado ya autorizado.
11. **Middleware de autorización centralizado:** Todo sistema DEBE implementar un middleware, interceptor o decorador centralizado que:
    - Se aplique a TODOS los endpoints protegidos.
    - No pueda ser omitido accidentalmente.
    - Sea verificable mediante pruebas automatizadas.
    - Registre cada decisión de autorización (permitir/denegar).
12. **Protección contra manipulación de tokens:** Los claims del JWT o token de sesión NO deben ser la única fuente de permisos si pueden ser manipulados. El backend DEBE consultar la fuente de verdad (BD o servicio de autorización) cuando los permisos sean críticos o cambien con frecuencia.
13. **Validación en operaciones por lotes:** Cuando un endpoint procese múltiples recursos, DEBE validar permisos sobre CADA recurso individualmente, no solo sobre la operación global.
14. **Protección contra escalación horizontal y vertical:**
    - **Horizontal (IDOR/BOLA):** un usuario NO puede acceder a recursos de otro usuario con el mismo rol.
    - **Vertical:** un usuario NO puede ejecutar acciones de un rol superior.
15. **Endpoint de introspección de permisos:** El sistema DEBE proveer un endpoint autenticado que devuelva los permisos reales del usuario actual, para que la UI los refleje correctamente. Este endpoint NO debe ser cacheable y DEBE consultar la fuente de verdad en cada llamada.
16. **Matriz de permisos granular (formato `recurso:acción`):**
    ```
    users:read         → GET /api/users, GET /api/users/:id
    users:create       → POST /api/users
    users:update       → PUT /api/users/:id, PATCH /api/users/:id
    users:delete       → DELETE /api/users/:id
    users:delete-own   → DELETE /api/users/:id (solo si es propietario)
    reports:read       → GET /api/reports
    reports:export     → POST /api/reports/export
    admin:configure    → PUT /api/admin/config
    ```

**Ejemplo de implementación CORRECTA:**

```typescript
// BACKEND (SEGURO) - Cada endpoint valida autorización
app.delete('/api/users/:id',
  authenticate,                              // 1. Autenticar
  requirePermission('users:delete'),         // 2. Validar permiso
  validateOwnershipOrPermission('user'),     // 3. Validar propiedad o permiso global
  async (req, res) => {
    await deleteUser(req.params.id);
    auditLog({ action: 'user_deleted', userId: req.params.id, by: req.user.id });
    res.status(200).json({ success: true });
  }
);

// Middleware de autorización - consulta fuente de verdad
function requirePermission(permission: string) {
  return async (req, res, next) => {
    const userPermissions = await loadPermissionsFromDB(req.user.id); // Fuente de verdad
    if (!userPermissions.includes(permission)) {
      auditLog({
        action: 'access_denied',
        user: req.user.id,
        permission,
        resource: req.path,
        method: req.method
      });
      return res.status(403).json({ error: 'Acceso denegado' });
    }
    next();
  };
}

// Middleware de validación de propiedad
function validateOwnershipOrPermission(resourceType: string) {
  return async (req, res, next) => {
    const resource = await getResource(resourceType, req.params.id);
    if (!resource) return res.status(404).json({ error: 'Recurso no encontrado' });
    
    const isOwner = resource.ownerId === req.user.id;
    const hasGlobalPermission = req.user.permissions.includes(`${resourceType}:manage-any`);
    
    if (!isOwner && !hasGlobalPermission) {
      auditLog({
        action: 'ownership_denied',
        user: req.user.id,
        resource: req.params.id,
        resourceType
      });
      return res.status(403).json({ error: 'Acceso denegado' });
    }
    next();
  };
}

// FRONTEND (solo refleja permisos, NO es barrera de seguridad)
function DeleteUserButton({ userId }: { userId: string }) {
  const { permissions } = useAuth(); // Obtiene permisos del endpoint de introspección
  if (!permissions.includes('users:delete')) {
    return null; // Solo UX, el backend valida igualmente
  }
  return <button onClick={() => api.deleteUser(userId)}>Eliminar</button>;
}
```

**Ejemplo de implementación INCORRECTA (BRECHA DE SEGURIDAD):**

```typescript
// BACKEND (INSEGURO) - No valida permisos
app.delete('/api/users/:id', async (req, res) => {
  // ¡NO valida si el usuario tiene permiso!
  await deleteUser(req.params.id);
  res.send('Deleted');
});

// FRONTEND (falsa sensación de seguridad)
if (user.role === 'admin') {
  showDeleteButton(); // Solo oculta el botón, NO protege nada
}
```

## 3.17 Matriz de Permisos y Control de Acceso (OBLIGATORIO)
Todo proyecto DEBE implementar y documentar:
1. **Documento de matriz de permisos** (formato Markdown, JSON o YAML versionado) que defina:
   - Lista completa de roles del sistema.
   - Lista completa de permisos granulares (`recurso:acción`).
   - Mapeo roles → permisos.
   - Mapeo permisos → endpoints/acciones.
   - Matriz de propiedad de recursos.
2. **Middleware de autorización centralizado:**
   - Implementación reutilizable en todos los endpoints.
   - No permitir endpoints sin middleware (salvo explícitamente documentados como públicos).
   - Verificable mediante pruebas automatizadas.
3. **Decoradores/anotaciones de permisos** en el código:
   ```typescript
   @RequirePermission('users:delete')
   @RequireOwnershipOrPermission('user:delete-own', 'user:delete-any')
   async deleteUser(userId: string) { ... }
   ```
4. **Pruebas de autorización obligatorias:**
   - Pruebas unitarias para cada endpoint con diferentes roles.
   - Pruebas de integración que validen la matriz completa.
   - Pruebas de IDOR/BOLA para recursos con propiedad.
   - Pruebas que llamen directamente a la API (sin pasar por la UI).
5. **Documentación de API con permisos:**
   - OpenAPI/Swagger DEBE incluir anotaciones de permisos requeridos.
   - Documentación pública DEBE listar permisos necesarios para cada endpoint.
6. **Endpoint de introspección de permisos:**
   - Endpoint autenticado que devuelve los permisos reales del usuario actual.
   - NO cacheable.
   - Consulta la fuente de verdad en cada llamada.
7. **Gestión dinámica de permisos:**
   - Los permisos DEBEN poder modificarse sin redeploy (cuando aplique).
   - Los cambios DEBEN invalidar sesiones o tokens cacheados.
   - Los cambios DEBEN auditarse.

> **PARÁMETROS DEL PROYECTO:** roles definidos, permisos granulares, matriz de acceso, estrategia de almacenamiento de permisos, política de cacheo.

## 3.18 API Security (OWASP API Security Top 10) (OBLIGATORIO)
Además del OWASP Top 10 Web, toda API DEBE cumplir con **OWASP API Security Top 10 vigente**:
1. **API1: Broken Object Level Authorization (BOLA)** — verificación de propiedad en cada objeto.
2. **API2: Broken Authentication** — autenticación robusta y sin bypass.
3. **API3: Broken Object Property Level Authorization** — control de campos expuestos y mas-assignment.
4. **API4: Unrestricted Resource Consumption** — cuotas, límites, timeouts, límites de tamaño.
5. **API5: Broken Function Level Authorization (BFLA)** — autorización por función, no solo por objeto.
6. **API6: Unrestricted Access to Sensitive Business Flows** — protección de flujos de negocio abusables.
7. **API7: Server Side Request Forgery (SSRF)** — validación de URLs y allowlists.
8. **API8: Security Misconfiguration** — hardening, cabeceras, errores sin información sensible.
9. **API9: Improper Inventory Management** — inventario de versiones, deprecación, shadow APIs.
10. **API10: Unsafe Consumption of APIs** — validación de respuestas de terceros.

Adicionalmente:
- **Versionado de API** explícito (v1, v2, ...) con política de deprecación.
- **Contract testing** (Pact o equivalente) entre consumidores y proveedores.
- **Rate limiting y cuotas por consumidor** (API key, OAuth client, tenant).
- **Esquemas OpenAPI validados** en CI/CD.
- **Protección contra mass assignment** con DTOs explícitos.
- **Paginación obligatoria** en listados; límites máximos.
- **GraphQL**: query depth limits, query complexity limits, introspection deshabilitada en producción, persisted queries.
- **Webhooks**: firmados (HMAC), idempotentes, con reintentos y backoff.

## 6.2 Autenticación y cuentas
- Registro, login, logout.
- **FIDO2 / Passkeys** como método primario o secundario.
- Verificación de correo electrónico.
- Recuperación y cambio de contraseña por SMTP.
- Actualización de correo electrónico.
- Cierre o suspensión de cuenta.
- Tokens de recuperación de un solo uso con expiración y almacenamiento seguro.
- Argon2id o bcrypt.
- JWT corta duración + refresh rotativo.
- Bloqueo temporal por intentos fallidos.
- RBAC + verificación de propiedad.
- Cookies `HttpOnly`, `Secure`, `SameSite`.
- **Cumplimiento íntegro de 3.2.1.**
- **Verificación continua de sesión y step-up authentication.**

## 6.3 Panel de administración
- Gestión de usuarios (listar, crear, editar, suspender, eliminar).
- Gestión de configuración del sistema.
- Control de acceso estricto + auditoría de cada acción.
- Auditoría visible de acciones administrativas.
- **MFA obligatorio (preferentemente FIDO2) en roles administrativos.**
- **Acceso administrativo mediante VPN o ZTNA** (no expuesto a Internet abierta).
- **Break-glass procedures** auditadas para accesos de emergencia.
- **Gestión de roles y permisos con matriz documentada.**

> **PARÁMETROS DEL PROYECTO:** funcionalidades administrativas específicas, roles y permisos.

## 6.8 Matriz de Permisos y Sistema de Autorización (OBLIGATORIO)
Todo proyecto DEBE incluir:
1. **Documento de matriz de permisos** (formato Markdown, JSON o YAML versionado) que defina:
   - Lista completa de roles del sistema.
   - Lista completa de permisos granulares (`recurso:acción`).
   - Mapeo roles → permisos.
   - Mapeo permisos → endpoints/acciones.
   - Matriz de propiedad de recursos.
2. **Middleware de autorización centralizado:**
   - Implementación reutilizable en todos los endpoints.
   - No permitir endpoints sin middleware (salvo explícitamente documentados como públicos).
   - Verificable mediante pruebas automatizadas.
3. **Decoradores/anotaciones de permisos** en el código:
   ```typescript
   @RequirePermission('users:delete')
   @RequireOwnershipOrPermission('user:delete-own', 'user:delete-any')
   async deleteUser(userId: string) { ... }
   ```
4. **Pruebas de autorización obligatorias:**
   - Pruebas unitarias para cada endpoint con diferentes roles.
   - Pruebas de integración que validen la matriz completa.
   - Pruebas de IDOR/BOLA para recursos con propiedad.
   - Pruebas que llamen directamente a la API (sin pasar por la UI).
5. **Documentación de API con permisos:**
   - OpenAPI/Swagger DEBE incluir anotaciones de permisos requeridos.
   - Documentación pública DEBE listar permisos necesarios para cada endpoint.
6. **Endpoint de introspección de permisos:**
   - Endpoint autenticado que devuelve los permisos reales del usuario actual.
   - NO cacheable.
   - Consulta la fuente de verdad en cada llamada.
7. **Gestión dinámica de permisos:**
   - Los permisos DEBEN poder modificarse sin redeploy (cuando aplique).
   - Los cambios DEBEN invalidar sesiones o tokens cacheados.
   - Los cambios DEBEN auditarse.

> **PARÁMETROS DEL PROYECTO:** roles definidos, permisos granulares, matriz de acceso, estrategia de almacenamiento de permisos, política de cacheo.
