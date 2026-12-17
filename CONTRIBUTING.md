# 🤝 Guía de Contribución

Gracias por tu interés en mejorar el **Documento Maestro de Cumplimiento Obligatorio para Agentes de IA (v6.0)**. 

Este no es un documento de opiniones; es un contrato técnico y normativo de nivel empresarial. Por lo tanto, las contribuciones deben mantener el más alto nivel de rigor, precisión y alineación con estándares internacionales.

---

## 🛡️ Filosofía de Contribución
1. **La seguridad no es negociable:** No se aceptarán PRs que diluyan, debiliten o hagan opcionales los controles de seguridad críticos (ej. permitir `any` en TypeScript, omitir validación de backend, o sugerir SQLite para producción sin justificación).
2. **Evidencia sobre opinión:** Cualquier nueva regla o normativa propuesta debe estar respaldada por un estándar reconocido (NIST, OWASP, ISO, CIS, FIPS) o una amenaza demostrable.
3. **Claridad y Ejecutabilidad:** Las reglas deben ser redactadas de forma que un Agente de IA o un desarrollador pueda verificar su cumplimiento de manera binaria (Cumple / No Cumple).

---

## 🚀 Cómo Contribuir

### 1. Reportar un Error o Ambigüedad (Issues)
Si encuentras una contradicción, una normativa desactualizada o una brecha lógica en el documento:
- Abre un [Issue](https://github.com/emmanuelmx966/Desarrollo-con-Ai/issues).
- Usa la plantilla de "Reporte de Normativa".
- Especifica el módulo afectado (ej. `03_16_Autorizacion_Estricta.md`).
- Proporciona la referencia al estándar (ej. "OWASP API Security Top 10 2023, API1: BOLA").

### 2. Proponer una Mejora o Nuevo Módulo (Pull Requests)
Si deseas agregar una nueva sección (ej. un estándar emergente) o mejorar una existente:
1. Haz un **Fork** del repositorio.
2. Crea una rama con un nombre descriptivo: `feat/nueva-normativa-xyz` o `fix/correccion-modulo-abc`.
3. Realiza los cambios asegurándote de mantener el formato Markdown, los metadatos YAML (Frontmatter) y el tono profesional del documento.
4. Asegúrate de que tu cambio no entre en conflicto con las "Prohibiciones Expresas" o los "Criterios de Rechazo".
5. Envía un **Pull Request (PR)** al repositorio principal.

---

## 📋 Requisitos del Pull Request
Para que tu PR sea revisado y aprobado por el arquitecto principal, debe cumplir con lo siguiente:
- [ ] El cambio está alineado con los principios de *Security by Design* y *Zero Trust*.
- [ ] Se ha actualizado el `INDEX.md` si se agregó o renombró un módulo.
- [ ] Se incluyen referencias a normativas (NIST, OWASP, ISO, etc.) en los comentarios o en el texto.
- [ ] **No se han eliminado ni modificado los créditos de autoría originales** (ver `LICENSE` y `README.md`).
- [ ] El lenguaje es preciso, imperativo ("DEBE", "PROHIBIDO") y libre de ambigüedades.

---

## ⚖️ Proceso de Revisión
1. Tu PR será revisado personalmente por el mantenedor y arquitecto principal: **Emmanuel Caballero de la Rosa** ([@emmanuelmx966](https://github.com/emmanuelmx966)).
2. Se evaluará el impacto técnico, la viabilidad de implementación y la alineación con la versión v6.0.
3. Pueden solicitarse cambios para ajustar el tono, la precisión técnica o la estructura.
4. Una vez aprobado, tu contribución se fusionará y se te acreditará en la sección de Colaboradores de este documento, **sin que esto implique la cesión de tus derechos morales sobre tu aporte ni la alteración de la autoría principal**.

---

## 📜 Código de Conducta
Al participar en este proyecto, te comprometes a mantener un ambiente profesional, respetuoso y centrado en la excelencia técnica. Los ataques personales, la promoción de malas prácticas de seguridad o la intención de sabotear la rigurosidad del documento resultarán en el rechazo inmediato del PR y el bloqueo del colaborador.

Para consultas formales fuera de GitHub, puedes contactar a: emmanuel@emmanuel-mx.com

---

*Gracias por ayudar a elevar el estándar de la industria y a construir sistemas que los Agentes de IA puedan desarrollar con seguridad, responsabilidad y trazabilidad.*