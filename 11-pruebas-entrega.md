# Pruebas y entrega

## 3.33 Code Review & Definition of Done (OBLIGATORIO)
**Code Review:**
1. **Revisión obligatoria** de al menos un par senior antes de merge.
2. **Checklist de seguridad** obligatoria en PRs que tocan autenticación, autorización, criptografía, pagos o datos sensibles.
3. **Revisión de IA generada**: código generado por IA DEBE pasar por revisión humana y SAST.
4. **Pair programming** obligatorio para código crítico de seguridad.

**Definition of Done (DoD):**
1. Código revisado y aprobado.
2. Pruebas unitarias, integración, e2e y de seguridad en verde.
3. Cobertura ≥ 80% en lógica de negocio.
4. SAST/SCA/secret scanning sin hallazgos críticos/altos.
5. Documentación actualizada (API, arquitectura, runbook).
6. Evidencia de cumplimiento normativo.
7. SBOM y firmas actualizados.
8. ADR creado si hubo decisiones arquitectónicas.
9. Auditoría Senior aprobada.

**Definition of Ready (DoR):**
1. Historia de usuario con criterios de aceptación.
2. Modelo de amenazas actualizado.
3. Dependencias identificadas.
4. Impacto en seguridad y privacidad evaluado.
5. Impacto en compliance identificado.

## 3.34 Documentación Operativa y Divulgación (OBLIGATORIO)
1. **ADR (Architecture Decision Records)** para decisiones arquitectónicas significativas.
2. **Runbooks** para operaciones críticas.
3. **`security.txt`** (RFC 9116) publicado.
4. **Política de Divulgación de Vulnerabilidades (VDP)** pública.
5. **Changelog** mantenido y versionado.
6. **README** con arquitectura, setup y operación.
7. **Documentación de API** generada desde OpenAPI.
8. **Documentación de instalación, operación y troubleshooting** por plataforma.
9. **Diagramas** actualizados (C4 model, DFD, secuencia).
10. **Registro de riesgos** residuales aceptados.

## 6.5 Pruebas (ampliado)
Obligatorio incluir:
- **Unitarias**.
- **Integración**.
- **End-to-end** para flujos críticos.
- **Seguridad** (OWASP Web + API + LLM Top 10).
- **Zero Trust**: accesos no autorizados, elevación, comunicación sin credenciales.
- **Prompt Injection y aislamiento de contexto** (si aplica IA).
- **Portabilidad**: código de negocio no depende del motor ni del SO.
- **Restauración de respaldos**.
- **Contract testing** (Pact) entre servicios.
- **Property-based testing** para lógica crítica.
- **Fuzz testing** en parsers, APIs y entradas no confiables.
- **Mutation testing** en lógica crítica (objetivo: ≥ 70% mutation score).
- **Carga/estrés** para servicios críticos.
- **Chaos engineering** en entornos no productivos.
- **Autorización:** cada endpoint DEBE probarse con usuarios sin permisos, con permisos parciales, y con intentos de IDOR/BOLA. Estas pruebas DEBEN llamar directamente a la API, no a la UI.
- Cobertura ≥ 80% en lógica de negocio.
- Datos de prueba sin información real.

> **PARÁMETROS DEL PROYECTO:** umbrales de cobertura, herramientas y entornos de ejecución.

## 8. ENTREGABLES OBLIGATORIOS POR CADA MÓDULO
1. Código fuente organizado por módulos.
2. Documento de arquitectura con modelo de amenazas (incluyendo vectores de IA) y ADRs.
3. **Matriz de permisos actualizada** con roles, permisos y mapeo a endpoints.
4. Contratos de API actualizados (OpenAPI), con permisos requeridos documentados.
5. Migraciones y seeds.
6. `.env.example` actualizado.
7. Pruebas unitarias, integración, e2e, seguridad, portabilidad, resiliencia, contract, fuzz, mutation y **de autorización**.
8. README del módulo.
9. Evidencia de cumplimiento normativo.
10. Informe de auditoría con hallazgos y severidad.
11. Checklist de aceptación completado.
12. **SBOM firmado** + **VEX**.
13. **Provenance attestations** (SLSA).
14. **Artefactos firmados** criptográficamente.
15. **Documentación operativa**: runbook, troubleshooting, changelog.
16. **Instaladores actualizados** para los 4 escenarios cuando aplique.

## 9.1 Se acepta un módulo solo si:
- Cumple SOLID y calidad de código.
- Pasa pruebas y cobertura mínima.
- No tiene vulnerabilidades críticas/altas abiertas.
- Usa KMS para secretos; variables de entorno solo para configuración.
- Es modular, accesible e internacionalizable según parámetros.
- **Agnóstico a BD y SO**.
- No usa SQLite ni tipos dinámicos prohibidos.
- Cumple **Zero Trust**, **Security by Design**, **mínimo privilegio**.
- **Listo para escalar a microservicios**.
- Usa **TLS 1.3** con cipher suites restrictivos.
- **Trazabilidad distribuida** y logs inmutables.
- **Respaldos inmutables** y cifrados.
- **Artefactos firmados** y **SBOM + VEX** generados.
- **SLSA ≥ 2**.
- **FIDO2/Passkeys** soportado.
- **Modelo de amenazas** documentado (STRIDE/PASTA/LINDDUN).
- **OWASP API Security Top 10** cumplido.
- **Si aplica IA**, cumple 3.10.
- **Si usa contenedores**, cumple 3.19.
- **IaC y Policy as Code** cuando aplique.
- **Documentación operativa** (ADR, runbook, changelog).
- **Cumple marcos de compliance** aplicables al dominio.
- **TODO endpoint protegido valida autorización en backend, independientemente de la UI.**
- **Existe matriz de permisos granular documentada y centralizada.**
- **Middleware de autorización centralizado implementado y aplicado a todos los endpoints.**
- **Pruebas de autorización completas (incluyendo IDOR/BOLA).**
- **Auditoría de accesos denegados implementada.**
- **Incluye evidencia de cumplimiento**.
- **Aprobado por Auditor Senior.**
