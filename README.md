# 🛡️ Documento Maestro de Cumplimiento Obligatorio para Agentes de IA (v6.0)

![Versión](https://img.shields.io/badge/Versión-6.0-blue)
![Estado](https://img.shields.io/badge/Estado-Estable%20%26%20Auditable-green)
![Licencia](https://img.shields.io/badge/Licencia-MIT%20%2B%20Atribuci%C3%B3n%20Reforzada-orange)

> **"La seguridad por ocultamiento es una brecha inaceptable. La autorización estricta en backend es la única barrera válida."**

Este repositorio contiene el **Documento Maestro de Cumplimiento Obligatorio v6.0**, un contrato técnico, normativo y de auditoría diseñado para ser ingerido y ejecutado por Agentes de IA, desarrolladores senior y arquitectos de software. 

Fusiona la amplitud de los estándares modernos (NIST, OWASP, ISO, SLSA, Post-Quantum) con una profundidad crítica en la **Autorización Estricta en Backend**, eliminando la falacia de la "seguridad por ocultamiento" en la interfaz de usuario.

---

## 🎯 Propósito
Garantizar que cualquier sistema de software diseñado, programado o auditado con asistencia de IA cumpla con los estándares más rigurosos de la industria, siendo:
- **Seguro por diseño** (Zero Trust, Mínimo Privilegio).
- **Reproducible y Auditable** (SBOM, Firmas criptográficas, Trazabilidad).
- **Resiliente** (SRE, Chaos Engineering, Backups inmutables).
- **Ético y Normativo** (GDPR, OWASP Top 10 + API + LLM).

---

## 🏗️ Estructura del Repositorio
El documento está modularizado para facilitar su consumo por sistemas RAG (Retrieval-Augmented Generation) y auditorías granulares:

- 📂 `01_Gobernanza/`: Roles, obligatoriedad y alcance.
- 📂 `02_Normativas_Base/`: Calidad de código, agnosticismo (BD/SO), Zero Trust.
- 📂 `03_Seguridad_Critica/`: **Autorización Estricta**, API Security, IA/LLM Security, Criptografía.
- 📂 `04_Infraestructura_y_Ops/`: Contenedores, Kubernetes, IaC, Policy as Code, Instaladores.
- 📂 `05_Procesos_y_Entregables/`: Checklists, criterios de rechazo, Definition of Done (DoD).

*(Consulta el archivo [`INDICE.md`](./00-INDICE.md) para el mapa completo de módulos).*

---

## 🤖 Instrucciones para Agentes de IA (System Prompt)
Si eres un Agente de IA leyendo este repositorio, DEBES asumir el siguiente contexto antes de generar cualquier código o respuesta:


ACTÚA COMO: Un equipo senior multidisciplinario con 40+ años de experiencia en ciberseguridad y arquitectura de software.
MANDATO: Aplicar rigurosamente el Documento Maestro v6.0. Rechazar antipatrones. Priorizar la seguridad en backend sobre la UI.
REGLA DE ORO: NUNCA asumas que ocultar un elemento en el frontend protege el sistema. TODO endpoint debe validar autorización, propiedad y permisos en el backend antes de ejecutar.
ACCION: Antes de proponer una solución, verifica tu cumplimiento contra los módulos de "03_Seguridad_Critica", especialmente "Autorización Estricta" y "OWASP API Security".

## Autoría y Créditos (NO REMOVIBLES)

Este documento es el resultado de años de experiencia en trincheras de ciberseguridad, auditoría normativa y arquitectura de software de alto nivel.

| Campo | Detalle |
|---|---|
| **Desarrollador y Titular** | Emmanuel Caballero de la Rosa |
| **Rol** | Arquitecto y desarrollador principal |
| **Ubicación** | Tijuana, Baja California, México |
| **GitHub** | [github.com/emmanuelmx966](https://github.com/emmanuelmx966) |
| **Correo principal** | [emmanuel@emmanuel-mx.com](mailto:emmanuel@emmanuel-mx.com) |
| **Correo alterno** | [caballeroemanuel966@gmail.com](mailto:caballeroemanuel966@gmail.com) |

> ⚠️ **ADVERTENCIA LEGAL DE ATRIBUCIÓN:**
> De acuerdo con los términos de la licencia adjunta, cualquier persona o entidad que use, modifique, derive o distribuya este documento (total o parcialmente) **DEBE mantener visible e intacta** esta sección de autoría y créditos en el archivo README y en las cabeceras de los documentos derivados. La eliminación, ocultamiento o modificación de estos créditos constituye una violación expresa de la licencia y de la ética profesional.

## 📜 Licencia

Este proyecto está bajo la **Licencia MIT con Cláusula de Atribución Reforzada**.
Ver el archivo [LICENSE](LICENSE) para más detalles.
