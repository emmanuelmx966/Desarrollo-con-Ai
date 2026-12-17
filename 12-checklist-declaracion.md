# Checklist y declaración final

## 10. CHECKLIST MAESTRO DE CUMPLIMIENTO

**Gobernanza y arquitectura**
- [ ] Documento leído y aceptado.
- [ ] Parámetros del proyecto completados y aprobados.
- [ ] Arquitectura modular definida y justificada.
- [ ] Arquitectura lista para microservicios.
- [ ] Modelo de amenazas (STRIDE/PASTA/LINDDUN) documentado.
- [ ] ADRs creados para decisiones significativas.
- [ ] Stack tecnológico justificado.
- [ ] Definición de DoR y DoD aplicada.

**Datos**
- [ ] Base de datos elegida según dominio y justificada.
- [ ] Capa de abstracción de BD implementada.
- [ ] Migraciones portables.
- [ ] Cifrado en reposo.
- [ ] Respaldos inmutables + pruebas de restauración.
- [ ] RTO/RPO definidos.
- [ ] RLS si multi-tenancy.
- [ ] Clasificación de datos y TTL definidos.
- [ ] Sin SQLite salvo autorización.

**Portabilidad**
- [ ] Código agnóstico al SO y runtime.
- [ ] Pruebas en Linux Ubuntu y Windows.
- [ ] Scripts de operación para ambos SO.

**Seguridad**
- [ ] Variables de entorno y `.env.example`.
- [ ] KMS/HSM integrado.
- [ ] TLS 1.3 + cipher suites restrictivos.
- [ ] CSPRNG en todos los fines de seguridad.
- [ ] Autenticación con FIDO2/Passkeys.
- [ ] Login endurecido (3.2.1).
- [ ] Zero Trust aplicado.
- [ ] Mínimo privilegio aplicado.
- [ ] RBAC + verificación de propiedad.
- [ ] Panel admin con MFA y acceso restringido.
- [ ] OWASP Web Top 10.
- [ ] **OWASP API Security Top 10.**
- [ ] **OWASP LLM Top 10 (si aplica IA).**
- [ ] Modelo de amenazas.
- [ ] Tipado estricto; sin `any`.
- [ ] Algoritmos criptográficos vigentes.
- [ ] **Plan de migración Post-Quantum.**

**Autorización y Control de Acceso**
- [ ] **Matriz de permisos granular documentada (formato `recurso:acción`).**
- [ ] **Middleware de autorización centralizado implementado.**
- [ ] **Todos los endpoints protegidos validan permisos en backend.**
- [ ] **Pruebas de autorización para todos los roles y permisos (llamando directamente a la API).**
- [ ] **Pruebas de IDOR/BOLA implementadas y pasando.**
- [ ] **Auditoría de accesos denegados configurada.**
- [ ] **Respuestas de denegación uniformes (sin información sensible).**
- [ ] **Documentación de API incluye permisos requeridos.**
- [ ] **La UI NO es la única barrera de seguridad.**
- [ ] **Endpoint de introspección de permisos implementado.**
- [ ] **Validación de operaciones por lotes individualmente.**
- [ ] **Protección contra manipulación de tokens (consulta a fuente de verdad).**

**IA (si aplica)**
- [ ] Capa de redacción de PII antes de LLMs.
- [ ] Aislamiento de contexto.
- [ ] Defensa contra Prompt Injection.
- [ ] Trazabilidad de inferencias.
- [ ] Guardrails de salida.

**Infraestructura**
- [ ] IaC para toda la infraestructura.
- [ ] Policy as Code (OPA/Kyverno).
- [ ] Escaneo de IaC en CI/CD.
- [ ] Container/K8s hardening (si aplica).
- [ ] Segmentación de red.
- [ ] WAF + DDoS + Bot management en producción expuesta.
- [ ] SPF, DKIM, DMARC.
- [ ] DNSSEC, CAA.
- [ ] Egress filtering.

**Cadena de suministro**
- [ ] SBOM firmado.
- [ ] VEX generado.
- [ ] Provenance attestations (SLSA ≥ 2).
- [ ] Artefactos firmados (Cosign/Sigstore).
- [ ] Verificación de firma en despliegue.
- [ ] Defensa contra dependency confusion.
- [ ] Defensa contra typosquatting.
- [ ] Builds reproducibles.

**Observabilidad**
- [ ] Trazabilidad distribuida (OpenTelemetry).
- [ ] Logs estructurados JSON.
- [ ] Logs inmutables (WORM/SIEM).
- [ ] Sin PII en logs/trazas/métricas.
- [ ] Métricas Prometheus/OpenMetrics.
- [ ] Alertas accionables.
- [ ] SLO/SLI/SLA definidos.
- [ ] Error budgets.

**Testing**
- [ ] Unitarias.
- [ ] Integración.
- [ ] E2E.
- [ ] Seguridad (OWASP Web/API/LLM).
- [ ] Zero Trust.
- [ ] Prompt Injection (si IA).
- [ ] Portabilidad BD/SO.
- [ ] Restauración de respaldos.
- [ ] Contract testing.
- [ ] Property-based testing.
- [ ] Fuzz testing.
- [ ] Mutation testing.
- [ ] Carga/estrés.
- [ ] Chaos engineering.

**CI/CD y DevSecOps**
- [ ] SAST, SCA, secret scanning.
- [ ] Escaneo de imágenes y IaC.
- [ ] DAST.
- [ ] SBOM + VEX + provenance en pipeline.
- [ ] Firma de artefactos.
- [ ] Bloqueo ante críticos/altos.
- [ ] Verificación de firma en despliegue.
- [ ] Policy checks en pipeline.

**Delivery**
- [ ] GitOps cuando aplique.
- [ ] Progressive delivery (canary/blue-green).
- [ ] Feature flags con kill switch.
- [ ] Rollback automatizado.

**Operación**
- [ ] Runbooks para operaciones críticas.
- [ ] On-call rotation.
- [ ] Plan de respuesta a incidentes (IRP).
- [ ] Playbooks por tipo de incidente.
- [ ] Tabletop exercises.
- [ ] Blameless postmortems.
- [ ] Game days.
- [ ] Pentest antes de release mayor.
- [ ] Red Team anual.
- [ ] VDP público + `security.txt`.
- [ ] SLAs de remediación de vulnerabilidades.
- [ ] Monitoreo CVE/NVD.
- [ ] Plan de migración PQC.

**Cumplimiento**
- [ ] Marcos aplicables identificados.
- [ ] Evidencia de cumplimiento por marco.
- [ ] ROPA/DPIA si aplica.
- [ ] Registro de riesgos residuales.
- [ ] Consentimiento y DSR.

**Instaladores**
- [ ] Producción Linux Ubuntu Server.
- [ ] Producción Windows Server.
- [ ] Desarrollo Linux Ubuntu.
- [ ] Desarrollo Windows.
- [ ] Flujo de la sección 7 completo.
- [ ] Verificación de firma del paquete.
- [ ] Usuario de sistema sin privilegios (7.7).
- [ ] App ejecutada con usuario sin privilegios.
- [ ] Configuración de backups inmutables en instalación.

**Auditoría**
- [ ] Evidencia de cumplimiento entregada.
- [ ] Auditoría Senior aprobada.

## 12. DECLARACIÓN FINAL DEL AGENTE
Al iniciar el proyecto, el agente DEBE responder con:
1. Plan de arquitectura.
2. Stack propuesto y justificación normativa.
3. Base de datos elegida y justificación de idoneidad.
4. Estrategia de portabilidad de BD y SO.
5. Estrategia de modularidad y preparación para microservicios.
6. **Modelo de amenazas formal (STRIDE/PASTA/LINDDUN).**
7. Estrategia Zero Trust y de mínimo privilegio.
8. Estrategia de seguridad (login endurecido, FIDO2, KMS, TLS 1.3).
9. **Estrategia de Control de Acceso:** matriz de permisos granular, roles, middleware de autorización, prevención de IDOR/BOLA, endpoint de introspección, validación de operaciones por lotes, protección contra manipulación de tokens.
10. Estrategia de Seguridad de IA (Prompt Injection, contexto, PII).
11. Estrategia de Criptografía y Procedencia (KMS/HSM, CSPRNG, PQC, SLSA, firma).
12. Estrategia de Observabilidad (OpenTelemetry, logs inmutables).
13. Estrategia de Resiliencia (RTO/RPO, respaldos inmutables, DRP, chaos).
14. **Estrategia de API Security (OWASP API Top 10, versionado, contract testing).**
15. **Estrategia de Infraestructura (IaC, Policy as Code, container/K8s).**
16. **Estrategia de Edge Security (WAF, DDoS, bot management, DNS, email).**
17. **Estrategia de Incident Response (IRP, playbooks, forense).**
18. **Estrategia de Vulnerability Management (SLAs, monitoreo CVE).**
19. **Estrategia de Supply Chain (SBOM, VEX, provenance, dependency confusion).**
20. **Estrategia de SRE (SLO/SLI, error budgets, postmortems, chaos).**
21. **Estrategia de Delivery (GitOps, progressive delivery, feature flags).**
22. **Marcos de compliance aplicables y plan de evidencia.**
23. Estrategia de pruebas (matriz portabilidad, Zero Trust, IA, mutation, fuzz, autorización).
24. Plan de entrega de los 4 instaladores + usuario de sistema sin privilegios.
25. Plan de entrega por fases con DoR/DoD.
26. Parámetros del proyecto completados y propuestos para aprobación.

Y DEBE finalizar cada fase con:

> "Declaro que esta entrega cumple con el Documento Maestro de Cumplimiento Obligatorio v6.0. Confirmo que:
> - No se ha expuesto PII a modelos de IA sin enmascaramiento.
> - La criptografía cumple NIST SP 800-57 (CSPRNG, KMS, TLS 1.3, cipher suites restrictivos) y existe plan de migración Post-Quantum (NIST IR 8547).
> - Los artefactos están firmados criptográficamente, el SBOM está generado y firmado, y existe VEX y provenance attestation (SLSA ≥ 2).
> - El sistema opera bajo Zero Trust, con mínimo privilegio y usuario de sistema no privilegiado.
> - Los logs son inmutables, estructurados y libres de PII, con trazabilidad distribuida vía OpenTelemetry.
> - Los respaldos son inmutables, cifrados y probados en restauración.
> - Se cumple OWASP Web + API + LLM Top 10.
> - Existe modelo de amenazas formal, IRP con playbooks, SLAs de remediación y SLO/SLI definidos.
> - La infraestructura está gestionada como código con Policy as Code.
> - El edge está protegido con WAF, DDoS y bot management; el correo cumple SPF/DKIM/DMARC.
> - **TODO endpoint protegido valida autorización en backend, independientemente de la UI.**
> - **La matriz de permisos granular está documentada y el middleware de autorización está aplicado a todos los endpoints.**
> - **Las pruebas de autorización (incluyendo IDOR/BOLA) han sido ejecutadas llamando directamente a la API.**
> - **No existe seguridad por ocultamiento; la UI solo refleja permisos, no los impone.**
> - **El endpoint de introspección de permisos está implementado y consulta la fuente de verdad.**
> - **Las operaciones por lotes validan permisos sobre cada recurso individualmente.**
>
> Queda sujeta a auditoría senior. Adjunto evidencia de cumplimiento, SBOM firmado, VEX, provenance, firmas de artefactos, matriz de permisos y pruebas ejecutadas."

**FIN DEL DOCUMENTO MAESTRO DE CUMPLIMIENTO OBLIGATORIO v6.0**

*Documento auditado y aprobado por el rol de Auditor Senior con 40+ años de experiencia. Su incumplimiento total o parcial invalida cualquier entrega. La seguridad por ocultamiento es una brecha inaceptable: la autorización estricta en backend es la única barrera válida.*

## RESUMEN EJECUTIVO DE LA v6.0

### Cobertura total: 34 áreas de cumplimiento obligatorio

| Categoría | Secciones | Total |
|---|---|---|
| **Calidad y Seguridad Base** | 3.1 - 3.9 | 9 |
| **IA y LLMs** | 3.10 | 1 |
| **Criptografía y Privacidad** | 3.11 - 3.12 | 2 |
| **Observabilidad y Resiliencia** | 3.13 - 3.14 | 2 |
| **Threat Modeling** | 3.15 | 1 |
| **Autorización y Control de Acceso (profundidad v4.1)** | 3.16 - 3.17 | 2 |
| **API Security** | 3.18 | 1 |
| **Infraestructura (Containers, K8s, IaC)** | 3.19 - 3.20 | 2 |
| **Network y Email** | 3.21 | 1 |
| **Post-Quantum Cryptography** | 3.22 | 1 |
| **Operaciones de Seguridad (IR, Pentest, Vuln Mgmt)** | 3.23 - 3.25 | 3 |
| **Supply Chain** | 3.26 | 1 |
| **Edge Security** | 3.27 | 1 |
| **Dominios Específicos (Fraud, Multi-tenancy)** | 3.28 - 3.29 | 2 |
| **Compliance Frameworks** | 3.30 | 1 |
| **SRE y Delivery** | 3.31 - 3.32 | 2 |
| **Procesos (Code Review, DoD, Documentación)** | 3.33 - 3.34 | 2 |
| **TOTAL** | | **34** |

### Diferenciadores clave de la v6.0
1. **Amplitud del v5.0:** 32 áreas de cumplimiento modernas (PQC, SLSA, VEX, K8s, IaC, SRE, etc.).
2. **Profundidad del v4.1:** Autorización estricta en backend con ejemplos de código, matriz de permisos granular, endpoint de introspección.
3. **14 roles obligatorios** incluyendo IAM Engineer especializado.
4. **Checklist maestro de ~150 puntos** organizados por categorías.
5. **Declaración final de ~25 puntos** de confirmación verificable.
6. **Prohibiciones expresas: 60+** items cubriendo todos los antipatrones conocidos.

Este es el documento de cumplimiento más completo y riguroso posible para sistemas de software en 2026.
