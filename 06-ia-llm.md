# Seguridad de IA y LLMs

## 3.10 Seguridad Específica para Agentes de IA y LLMs (OBLIGATORIO)
Si el sistema consume, integra o es gobernado por LLMs/Agentes de IA:
1. **Defensa contra Prompt Injection** (directa e indirecta): validación de entradas, delimitadores estrictos, sanitización de contexto y separación entre instrucciones del sistema y datos del usuario.
2. **Aislamiento de Contexto (Context Bleeding)**: prohibido compartir historial, memoria o embeddings entre usuarios/sesiones.
3. **Filtro de PII y Secretos** (PII Redaction) antes de salir hacia APIs de LLM externas.
4. **Mitigación de Alucinaciones**: código de seguridad crítico (criptografía, auth, control de acceso) NO generado por LLM sin pasar por SAST y revisión.
5. **Determinismo en Flujos Críticos**: los flujos de negocio y seguridad NO dependen de inferencia probabilística.
6. **Validación de salidas** con esquemas estrictos (JSON Schema, tipos, rangos).
7. **Trazabilidad de inferencias**: modelo, versión, prompt sanitizado, respuesta, latencia y costo, sin PII.
8. **Control de herramientas (Tool Use)**: permisos explícitos, sandboxing, auditoría de cada invocación.
9. **Protección contra Data Poisoning** en entrenamiento, fine-tuning y RAG.
10. **Defensa contra Model DoS** (token flooding, context flooding).
11. **Defensa contra Model Theft** (extracción de comportamiento).
12. **Protección contra Supply Chain de modelos** (verificación de provenance y firma de modelos).
13. **Guardrails de salida** para contenido dañino, sesgado o alucinado en interfaces de usuario.
14. **Rate limiting y cuotas** por usuario/tenant en consumo de LLMs.
