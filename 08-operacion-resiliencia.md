# Operación y resiliencia

## 3.13 Observabilidad y Trazabilidad (OBLIGATORIO)
1. **Logs estructurados** JSON con campos estandarizados (timestamp, level, service, traceId, spanId, userId, action, outcome).
2. **Trazabilidad distribuida** con **OpenTelemetry** y Correlation/Trace IDs end-to-end.
3. **Inmutabilidad de logs** (WORM o SIEM remoto).
4. **Métricas** en formato Prometheus/OpenMetrics, sin datos sensibles.
5. **Alertas** con umbrales para eventos de seguridad, errores críticos y anomalías.
6. **Sin PII** en trazas, logs o métricas.
7. **Retención de logs** mínima de 90 días para seguridad (o mayor según regulación).
8. **Correlación** entre logs de aplicación, infraestructura y seguridad.

## 3.14 Resiliencia y Continuidad (ISO 22301)
1. **RTO y RPO** documentados por componente crítico.
2. **Respaldos inmutables**, cifrados, aislados y protegidos contra ransomware.
3. **Pruebas de restauración** periódicas obligatorias.
4. **Alta disponibilidad** para componentes críticos.
5. **DRP** documentado y probado.
6. **Chaos engineering** en entornos no productivos (ver 3.29).
7. **Failover y failback** documentados cuando aplique.

## 3.23 Incident Response & Forensics (OBLIGATORIO)
1. **Plan de Respuesta a Incidentes (IRP)** documentado con roles, escalado y comunicación.
2. **Playbooks** para incidentes comunes: brecha de credenciales, ransomware, DDoS, fuga de datos, compromiso de cuenta privilegiada, vulnerabilidad crítica.
3. **Canal de comunicación seguro** fuera de banda (no dependiente del sistema comprometido).
4. **Contactos regulatorios** y plazos de notificación (GDPR: 72h; otros según jurisdicción).
5. **Evidencia forense**: cadena de custodia, hashes, timestamps, logs preservados.
6. **Aislamiento y contención** documentados.
7. **Erradicación y recuperación** con verificación.
8. **Lecciones aprendidas** (postmortem sin culpa) tras cada incidente.
9. **Tabletop exercises** anuales obligatorias.
10. **Registro de incidentes** con clasificación y métricas (MTTD, MTTR).

## 3.24 Penetration Testing & Offensive Security (OBLIGATORIO)
1. **Pentest obligatorio** antes de cada release mayor a producción.
2. **Alcance documentado**: aplicaciones, APIs, infraestructura, móviles, red.
3. **Metodologías**: OWASP WSTG, OWASP MASTG, PTES, MITRE ATT&CK.
4. **Remediación** de hallazgos críticos/altos antes de release; medios/bajos con plan.
5. **Retesting** de hallazgos corregidos.
6. **Red Team exercises** anuales para sistemas críticos.
7. **Bug bounty / Vulnerability Disclosure Program (VDP)** públicos cuando aplique (ver 3.32).
8. **Pentest de IA/LLM** (prompt injection, jailbreaks, data leakage) cuando aplique.

## 3.25 Vulnerability Management & Patch SLAs (OBLIGATORIO)
1. **Inventario actualizado** de activos y dependencias.
2. **Escaneo continuo** de vulnerabilidades en código, dependencias, imágenes, runtime e infraestructura.
3. **Clasificación** con CVSS v4 o equivalente + contexto de explotabilidad (EPSS, KEV).
4. **SLAs de remediación obligatorios**:
   - **Críticas (CVSS ≥ 9.0 o en KEV)**: ≤ 7 días (24h si explotación activa).
   - **Altas (CVSS 7.0-8.9)**: ≤ 30 días.
   - **Medias (CVSS 4.0-6.9)**: ≤ 90 días.
   - **Bajas**: próximo ciclo de release.
5. **Excepciones** documentadas, con justificación, compensación y fecha de revisión.
6. **Monitoreo de CVE/NVD** y alertas de seguridad.
7. **Responsable asignado** por vulnerabilidad.

## 3.31 SRE Practices (OBLIGATORIO)
1. **SLO/SLI/SLA** definidos por servicio crítico.
2. **Error budgets** con políticas de congelación de releases si se exceden.
3. **Runbooks** para operaciones críticas y troubleshooting.
4. **On-call rotation** documentada.
5. **Blameless postmortems** tras incidentes.
6. **Game days** y **chaos engineering** en entornos no productivos.
7. **Alert fatigue** controlado; alertas accionables.
8. **Capacity planning** documentado.
9. **Change management** con revisión y aprobación.
10. **Métricas de salud** (latencia, error rate, saturación, disponibilidad).

## 3.32 Delivery Practices (GitOps, Progressive Delivery) (OBLIGATORIO)
1. **GitOps** para infraestructura y despliegues cuando aplique.
2. **Progressive delivery**: canary, blue/green, shadow traffic según criticidad.
3. **Feature flags** con gestión centralizada, allowlists y kill switch.
4. **Rollback automatizado** ante degradación de métricas.
5. **Aprobación obligatoria** en producción para cambios sensibles.
6. **Despliegues trazeables** con changelog y autoría.
7. **Congelación de despliegues** en periodos críticos cuando aplique.
