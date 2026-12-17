# Calidad y arquitectura
Todo código y documentación DEBE cumplir:

## 3.1 Calidad de código
- Principios **SOLID**: SRP, OCP, LSP, ISP, DIP.
- **DRY**, **KISS**, **YAGNI**.
- Código limpio, legible, autodocumentado y sin duplicación injustificada.
- Separación estricta de responsabilidades.
- Funciones y clases pequeñas, con nombres descriptivos.
- Manejo explícito de errores; prohibido silenciar excepciones.
- Comentarios solo cuando aporten contexto.
- Consistencia con el estilo y convenciones del lenguaje y del proyecto.
- **Tipado estricto obligatorio.** Prohibido `any`, `unknown` sin narrowing, `Object`, `dynamic` o equivalentes.
- **Builds reproducibles** bit-a-bit.
- **Complejidad ciclomática controlada** (máx. 10 por función, salvo justificación).
- **Sin código muerto** ni dependencias sin usar.

## 3.5 Agnosticismo de base de datos (OBLIGATORIO)
El proyecto NO DEBE estar atado a una base de datos única en el código de negocio.

Reglas obligatorias:
1. **Elección primaria**: la BD principal DEBE ser la **más adecuada al tipo de sistema**. El agente DEBE justificar la elección con base en dominio, volumen, patrones de consulta y consistencia.
2. **Aislamiento de la persistencia**: toda interacción pasa por capa de abstracción (repositorios, adaptadores, ORM, query builder). El código de negocio NO conoce el motor.
3. **Sin sintaxis propietaria dispersa**: consultas nativas aisladas en adaptadores.
4. **Migraciones portables** sin reescribir lógica de negocio al cambiar de motor.
5. **Consultas parametrizadas**: prohibido concatenar SQL.
6. **Prohibido SQLite** salvo autorización explícita y por escrito del Product Owner.
7. **Prohibido acoplar a características propietarias** que impidan migrar sin reescritura.
8. **Pruebas de portabilidad** que demuestren que el código de negocio no depende del motor.
9. **Selección documentada** en el documento de arquitectura.
10. **Cifrado en reposo** obligatorio a nivel de volumen o base de datos.
11. **Row-Level Security (RLS)** cuando aplique multi-tenancy.
12. **Database Activity Monitoring (DAM)** en producción cuando sea posible.

> **PARÁMETROS DEL PROYECTO:** motores soportados oficialmente, motor primario, motores secundarios y estrategia de migración.

## 3.6 Agnosticismo de sistema operativo y runtime (OBLIGATORIO)
Todo sistema DEBE ser **ejecutable y operable en Linux (Ubuntu Server) y Windows**.

Reglas obligatorias:
1. **Sin comandos ni rutas dependientes del SO** en código de aplicación.
2. **Sin dependencias exclusivas** de un SO en lógica de negocio.
3. **Scripts de operación** para ambas plataformas.
4. **Rutas configurables** vía variables de entorno o configuración.
5. **Finales de línea y encoding** consistentes (UTF-8, LF o CRLF según plataforma).
6. **Servicios del sistema** con mecanismos nativos o orquestador multiplataforma.
7. **Dependencias nativas** compiladas o instaladas en ambas plataformas.
8. **Pruebas** en ambos SO en el pipeline o matriz documentada.

## 4. ARQUITECTURA OBLIGATORIA
El sistema DEBE ser:
- **Modular en su totalidad**.
- Con separación clara entre capas.
- **Agnóstico al motor de BD** (3.5).
- **Agnóstico al SO** (3.6).
- **Zero Trust por diseño** (3.7).
- **Security by Design** (3.8).
- **Listo para escalar a microservicios** (4.2).
- Con contratos de API (OpenAPI/Swagger) + **contract testing**.
- **Versionado de API** con política de deprecación.
- Con configuración por entorno.
- Con migraciones versionadas y seeds controlados.
- Con manejo centralizado de errores y logging estructurado.
- Con **observabilidad completa** (logs inmutables, métricas, trazas).
- Con **respaldo inmutable** y recuperación documentada.
- Con **instaladores** para 4 escenarios (7).
- Con **cadena de suministro segura** (SBOM firmado + VEX + provenance + artefactos firmados).
- **IaC** para infraestructura (3.20).
- **Container/K8s hardening** si aplica (3.19).
- **Edge security** en producción expuesta (3.27).
- **Autorización estricta en backend** (3.16): todo endpoint valida permisos antes de ejecutar.
- **Matriz de permisos granular documentada** (3.17).

### 4.1 Stack tecnológico
El agente DEBE proponer y justificar el stack. Como mínimo:
- Frontend moderno y accesible.
- Backend con API REST o GraphQL (con las protecciones de 3.18).
- Base de datos elegida según dominio, con abstracción portable.
- ORM/capa de datos con migraciones portables.
- Pruebas automatizadas multiplataforma.
- CI/CD con SAST/SCA/secret scanning/firma de artefactos/matriz de SO.
- Gestión de secretos con KMS/HSM.
- Herramientas de instalación y hardening para Linux y Windows.
- Identidad de servicio (mTLS, SPIFFE/SPIRE cuando aplique).
- OpenTelemetry.
- IaC y Policy as Code.
- WAF/DDoS/Bot management en producción expuesta.
- **Sistema de autorización centralizado** (middleware, decoradores, casbin, OPA, o equivalente).

> **PARÁMETROS DEL PROYECTO:** stack permitido, versiones mínimas, restricciones de infraestructura, proveedor de KMS y licenciamiento.

### 4.2 Modularidad lista para microservicios (OBLIGATORIO)
1. **Módulos con fronteras explícitas** (API pública + implementación oculta).
2. **Comunicación por contratos** (interfaces, eventos, esquemas versionados).
3. **Sin estado compartido** (ni tablas, ni variables globales).
4. **Independencia de despliegue**.
5. **Identidad de servicio** por módulo.
6. **Contratos de eventos versionados**.
7. **Asincronía/desacoplamiento** cuando aplique.
8. **Aislamiento de fallos** (timeouts, circuit breakers, bulkheads).
9. **Observabilidad por módulo** con traceId compartido.
10. **Preparación para API Gateway y service discovery**.
11. **Autorización descentralizada pero coherente**: cada módulo valida sus propios permisos, pero contra una fuente de verdad común o federada.

> **PARÁMETROS DEL PROYECTO:** dominios/módulos, estrategia de extracción futura y mecanismos de comunicación.
