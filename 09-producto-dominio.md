# Producto y dominio

## 3.3 Accesibilidad y UX
- **WCAG 2.2 Nivel AA** como mínimo.
- Navegación por teclado, foco visible, etiquetas ARIA cuando corresponda.
- Contraste adecuado, mensajes de error claros y consistentes.
- Diseño responsive para móvil, tablet y escritorio.
- Estados de carga, vacío, error y éxito bien definidos.
- Experiencia intuitiva, fácil de usar y sin fricción innecesaria.
- **Declaración de accesibilidad pública** (accessibility statement).
- **Pruebas con lectores de pantalla** (NVDA, JAWS, VoiceOver) en flujos críticos.

## 3.4 Internacionalización
- Interfaz preparada para múltiples idiomas.
- Prohibido hardcodear textos visibles en componentes.
- Uso de archivos de recursos por idioma.
- Fechas, monedas, números y zonas horarias localizadas.
- Detección por preferencia de usuario, subruta o cabecera `Accept-Language`.
- **Textos legales localizados** por jurisdicción cuando aplique.

> **PARÁMETROS DEL PROYECTO:** idiomas soportados, monedas, zonas horarias y formatos regionales.

## 3.28 Fraud Detection (OBLIGATORIO en sistemas financieros o transaccionales)
Cuando el dominio lo requiera:
1. **Reglas de fraude** documentadas (velocity, montos anómalos, geolocalización, device fingerprint).
2. **Detección de anomalías** en tiempo real con alertas.
3. **Step-up authentication** ante operaciones de riesgo.
4. **Listas de bloqueo** y reputation.
5. **Auditoría de decisiones** de fraude (explicabilidad).
6. **Falso positivo controlado** con feedback loop.
7. **Cumplimiento** con regulaciones financieras aplicables (KYC/AML cuando corresponda).

## 3.29 Multi-tenancy & Data Residency (OBLIGATORIO si aplica)
1. **Aislamiento de datos por tenant**: row-level security, schema-per-tenant o database-per-tenant según el caso.
2. **Aislamiento de identidad** y credenciales por tenant.
3. **Rate limiting y cuotas** por tenant.
4. **Noisy neighbor prevention** con límites de recursos.
5. **Data residency**: almacenamiento en regiones específicas cuando lo exija el cliente o la regulación.
6. **Cifrado con claves por tenant** (BYOK — Bring Your Own Key) cuando aplique.
7. **Auditoría** con identificación del tenant en cada acción.

## 3.30 Compliance Frameworks (ampliado, según dominio)
El agente DEBE identificar y cumplir los marcos aplicables al dominio:

| Marco | Aplicabilidad | Evidencia obligatoria |
|---|---|---|
| ISO 27001 | Todos los sistemas | SGSI, controles, auditoría |
| ISO 22301 | Continuidad de negocio | BCP, DRP, pruebas |
| ISO 27701 | Privacidad | ROPA, DPIA, consentimiento |
| SOC 2 Type II | Servicios SaaS B2B | Controles, auditoría externa |
| GDPR | Datos de residentes UE | ROPA, DPIA, DSR |
| PCI DSS v4 | Pagos con tarjeta | Aislamiento, tokens, auditoría |
| HIPAA | Datos de salud (EEUU) | Controles de PHI |
| NIST CSF 2.0 | Cualquier sistema | Perfil de madurez |
| CIS Controls v8 | Cualquier sistema | Implementación de controles |

> **PARÁMETROS DEL PROYECTO:** marcos regulatorios aplicables según dominio, jurisdicción y modelo de negocio.

## 5. ALCANCE FUNCIONAL
> **PARÁMETROS DEL PROYECTO:** dominio del negocio, funcionalidades obligatorias, actores, roles, flujos críticos, integraciones externas y criterios de aceptación funcional.

El agente DEBE investigar el dominio antes de proponer el alcance. La investigación DEBE incluir:
- Funcionalidades mínimas necesarias.
- Flujos críticos y casos borde.
- Requisitos regulatorios aplicables.
- Necesidades de administración, auditoría y soporte.
- Estrategia de crecimiento y evolución.
- Clasificación de datos y requisitos de privacidad.
- Vectores de amenaza específicos (incluyendo riesgos de IA si aplica).
- Modelo de amenazas formal (3.15).
- **Matriz de permisos completa por rol y funcionalidad.**

El alcance funcional final DEBE ser aprobado explícitamente antes de iniciar la implementación.
