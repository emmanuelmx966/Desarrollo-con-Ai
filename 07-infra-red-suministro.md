# Infraestructura, red y cadena de suministro

## 3.19 Container & Kubernetes Security (OBLIGATORIO si aplica)
Si el sistema usa contenedores o Kubernetes:
1. **Imágenes mínimas** (distroless o alpine), sin shell cuando no se requiera.
2. **Usuario no root** en Dockerfile; `USER` explícito.
3. **Filesystem de solo lectura** cuando sea posible.
4. **Capabilities reducidas**; prohibido `privileged: true`.
5. **Escaneo de imágenes** en CI/CD y en runtime (Trivy, Grype, Clair).
6. **Firma de imágenes** (Cosign/Sigstore) y **admission controllers** que rechacen imágenes no firmadas.
7. **Pod Security Standards** (restricted) o **OPA Gatekeeper/Kyverno** en Kubernetes.
8. **Network Policies** explícitas; denegación por defecto.
9. **Service Mesh con mTLS** (Istio, Linkerd) cuando aplique.
10. **Secretos de Kubernetes** cifrados en etcd; preferir External Secrets Operator con KMS.
11. **RBAC de Kubernetes** de mínimo privilegio; sin ClusterRole wildcard.
12. **Runtime security** (Falco, eBPF) para detección de anomalías.
13. **Resource limits/requests** definidos.
14. **Liveness/readiness/startup probes** configurados.
15. **Pod Disruption Budgets** en servicios críticos.

## 3.20 Infrastructure as Code y Policy as Code (OBLIGATORIO)
1. **Toda infraestructura** gestionada como código (Terraform, Pulumi, Ansible, Bicep, etc.).
2. **Escaneo de IaC** en CI/CD (Checkov, tfsec, kics, terrascan).
3. **State de Terraform** cifrado y con acceso restringido (backend remoto con locking).
4. **Policy as Code** (OPA/Rego, Kyverno, Sentinel) para controles obligatorios.
5. **Cambios de infraestructura** mediante Pull Requests con revisión y aprobación.
6. **Drift detection** periódica.
7. **Módulos reutilizables** versionados y firmados.
8. **Sin credenciales** en archivos de IaC; uso de KMS/Vault/Secrets Manager.
9. **Plan/apply** con revisión obligatoria de cambios.
10. **Ambientes** (dev/staging/prod) segregados con cuentas/redes separadas.

## 3.21 Network & Email Security (OBLIGATORIO)
**Red:**
1. **Segmentación** con zonas (DMZ, app, data, management).
2. **Firewall de denegación por defecto**; allowlist explícita.
3. **DNSSEC** cuando aplique.
4. **CAA records** para restringir emisores de certificados.
5. **DDoS protection** (Cloudflare, AWS Shield, etc.).
6. **WAF** en producción expuesta a Internet (ver 3.25).
7. **Egress filtering** para tráfico saliente.
8. **VPN o Zero Trust Network Access** para acceso administrativo remoto.
9. **Network IDS/IPS** cuando aplique.
10. **TLS pinning** cuando aplique (apps móviles).

**Email:**
1. **SPF** configurado y validado.
2. **DKIM** con claves rotadas.
3. **DMARC** en política `reject` o `quarantine`.
4. **MTA-STS** y **TLS-RPT** cuando aplique.
5. **SMTP autenticado** con TLS obligatorio (STARTTLS o SMTPS).
6. **Validación de enlaces** en correos transaccionales; no exponer tokens en query strings sin protección.
7. **Caducidad corta** de tokens de verificación y recuperación.
8. **Rate limiting** de envío de correos por usuario/IP.

## 3.26 Supply Chain Security (OBLIGATORIO, ampliado)
1. **SBOM** (CycloneDX o SPDX) firmado y distribuido.
2. **VEX** (Vulnerability Exploitability eXchange) para documentar explotabilidad de CVEs en componentes.
3. **Firma de artefactos** con Cosign/Sigstore; verificación obligatoria en despliegue.
4. **SLSA nivel ≥ 2** obligatorio; objetivo ≥ 3 para sistemas críticos.
5. **Provenance attestations** (in-toto, SLSA provenance) generadas y verificables.
6. **Defensa contra dependency confusion**: registros privados, namespacing, verificación de fuentes.
7. **Defensa contra typosquatting**: allowlists, verificación de nombres.
8. **Verificación de integridad de dependencias** (hashes, lockfiles).
9. **Builds reproducibles** y firmados.
10. **Protección de la cadena de build**: runners efímeros, sin secretos persistentes, mínimo privilegio.
11. **Monitoreo de dependencias** (Renovate, Dependabot) con revisión humana.
12. **Política de licencias** compatible; escaneo de licencias.
13. **Proveedores externos** evaluados por seguridad (cuestionarios, SOC 2, ISO 27001).

## 3.27 Edge Security (WAF, DDoS, Bot Management) (OBLIGATORIO en producción expuesta)
1. **WAF** en producción expuesta a Internet (Cloudflare, AWS WAF, ModSecurity/CRS).
2. **Reglas OWASP CRS** o equivalentes actualizadas.
3. **DDoS protection** a nivel de red y aplicación.
4. **Bot management** con desafíos adaptativos.
5. **Rate limiting perimetral** por IP, ASN, geo, fingerprint.
6. **Geo-blocking** cuando aplique al negocio.
7. **TLS termination** en el edge con cipher suites modernas.
8. **Observabilidad** de tráfico anómalo con alertas.
9. **Lista de bloqueo dinámica** con threat intelligence.

## 6.6 CI/CD y DevSecOps (ampliado)
El pipeline DEBE incluir:
- Lint y formateo.
- Pruebas automatizadas.
- Matriz de SO (Linux Ubuntu + Windows).
- SAST.
- SCA / análisis de dependencias.
- Escaneo de secretos (incluido historial git).
- Escaneo de IaC.
- Escaneo de imágenes de contenedores.
- DAST.
- **Generación de SBOM firmado** (CycloneDX/SPDX).
- **Generación de VEX**.
- **Provenance attestations** (SLSA).
- **Firma de artefactos** (Cosign/Sigstore).
- **SLSA ≥ 2** (objetivo ≥ 3 en críticos).
- Bloqueo ante vulnerabilidades críticas/altas no remediadas.
- **Verificación de firma en despliegue** (rechazo de artefactos no firmados).
- **Policy checks** (OPA/conftest) sobre manifiestos y configuración.
- **Contract tests** en pipeline.
- **Mutation testing** en pipeline para lógica crítica.

## 6.7 Edge & Network (en producción expuesta)
- WAF (OWASP CRS).
- DDoS protection.
- Bot management.
- Rate limiting perimetral.
- TLS 1.3 en edge.
- Geo-blocking si aplica.
- DNSSEC, CAA, SPF, DKIM, DMARC.
