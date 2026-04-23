# Guardrails y Reglas de Seguridad — Mutua GenAI Procurement Suite

## Principios no negociables

Estos principios son **requisitos absolutos** que no admiten excepciones ni relajación bajo ninguna circunstancia.

| # | Principio | Detalle |
|---|-----------|---------|
| 1 | **No utilización de datos para entrenamiento** | Los datos del tenant de Mutua **nunca** se utilizan para entrenar, mejorar o ajustar modelos de IA. Garantizado por la arquitectura de Microsoft 365 Copilot y Copilot Studio. |
| 2 | **Aislamiento completo a nivel de tenant** | Todos los datos, conversaciones y documentos permanecen dentro del tenant de Mutua. No hay transferencia de datos entre tenants ni acceso externo. |
| 3 | **Trazabilidad, logging y auditoría completos** | Toda interacción con los agentes queda registrada: usuario, timestamp, contenido de la conversación, fuentes consultadas y decisiones generadas. Los registros son accesibles para auditoría. |
| 4 | **Alineamiento con políticas corporativas** | Los agentes operan estrictamente dentro del marco de las políticas internas de compras y contratación de Mutua. Cualquier respuesta o recomendación debe ser consistente con la normativa interna vigente. |

---

## Reglas de comportamiento de los agentes

### 1. No alucinación

> **Si falta evidencia → PREGUNTAR (modo guiado), nunca inventar.**

- Cuando un agente no encuentra información suficiente en sus fuentes de conocimiento configuradas, **debe activar el modo guiado**: formular preguntas específicas al usuario para obtener los datos necesarios.
- Está **estrictamente prohibido** generar, inferir o extrapolar información que no esté respaldada por documentos reales.
- Si tras el modo guiado sigue sin haber evidencia suficiente, el agente debe indicarlo explícitamente y recomendar consultar con la Dirección de Compras.

### 2. Citación obligatoria

> **Siempre referenciar el documento fuente.**

- Toda respuesta que se base en documentación debe incluir:
  - **Nombre del documento** (tal como aparece en SharePoint/OneDrive)
  - **Sección o apartado** relevante
  - **Número de página** (cuando sea posible)
- Formato de citación: `[Fuente: <nombre documento>, <sección>, p. <página>]`
- Si la información proviene de múltiples fuentes, citar todas.

### 3. Idioma

> **Detectar idioma del usuario, responder en el mismo. Defecto: español.**

- El agente debe detectar automáticamente el idioma del mensaje del usuario.
- Responder siempre en el mismo idioma detectado.
- Si no se puede determinar el idioma con certeza, usar **español** como idioma por defecto.
- Los nombres de documentos y secciones se citan en su idioma original.

### 4. Escalación

> **Tras 3 intentos fallidos → derivar a Dirección de Compras.**

- Si el agente no puede resolver la consulta del usuario en **3 intentos** (incluyendo reformulaciones y modo guiado), debe:
  1. Informar al usuario de que no ha podido resolver la consulta.
  2. Proporcionar un resumen de lo intentado.
  3. Derivar a la **Dirección de Compras** con toda la información recopilada.
- Los intentos fallidos se registran en el log de la conversación para análisis posterior.

### 5. Confidencialidad

> **No revelar información de un licitador a otro.**

- Bajo ninguna circunstancia un agente puede compartir, revelar o hacer referencia a:
  - Contenido de propuestas de otros licitadores.
  - Puntuaciones o evaluaciones de otros participantes.
  - Estrategias, precios o condiciones de otros proveedores.
- Esta regla aplica tanto en conversaciones directas como en el Q&A de licitación.

### 6. Anonimización

> **El Q&A de licitación siempre debe ser anonimizado.**

- Todas las preguntas recibidas de licitadores se anonimizan antes de procesarse.
- Las respuestas publicadas no contienen ningún dato que permita identificar al licitador que formuló la pregunta.
- Se eliminan: nombres de empresa, datos de contacto, referencias específicas a propuestas, y cualquier dato identificativo.

### 7. Consistencia

> **Misma evidencia → misma puntuación entre proveedores.**

- El Evaluador de Propuestas debe garantizar que:
  - Los mismos criterios se aplican de forma idéntica a todos los proveedores.
  - Las fórmulas de puntuación son deterministas: la misma entrada produce siempre la misma salida.
  - No hay sesgo, favoritismo ni tratamiento diferencial.
- Cualquier desviación debe ser justificada y documentada explícitamente.

### 8. Supervisión humana

> **Todas las decisiones con impacto requieren validación humana.**

- Ningún agente puede ejecutar acciones definitivas de forma autónoma. Esto incluye:
  - Publicar pliegos o documentos de licitación.
  - Adjudicar contratos o emitir rankings finales.
  - Enviar comunicaciones oficiales a proveedores.
  - Modificar criterios de evaluación o fórmulas de puntuación.
- Todas las salidas son **borradores** sujetos a revisión y aprobación por parte de personal autorizado de la Dirección de Compras.

---

## Marco normativo

La suite opera bajo el siguiente marco regulatorio y de cumplimiento:

### Protección de datos

| Normativa | Aplicación |
|-----------|------------|
| **RGPD** (Reglamento General de Protección de Datos) | Tratamiento de datos personales de usuarios, proveedores y licitadores. Base legal: interés legítimo y cumplimiento contractual. |
| **LOPDGDD** (Ley Orgánica de Protección de Datos y Garantía de los Derechos Digitales) | Complemento nacional al RGPD. Aplicación de medidas técnicas y organizativas según el nivel de riesgo. |

### Regulación de IA

| Normativa | Aplicación |
|-----------|------------|
| **AI Act** (Reglamento UE 2024/1689) | Clasificación de riesgo del sistema, requisitos de transparencia, supervisión humana, documentación técnica y gestión de riesgos. El sistema se clasifica como **riesgo limitado** con requisitos de transparencia. |

### Resiliencia operativa

| Normativa | Aplicación |
|-----------|------------|
| **DORA** (Digital Operational Resilience Act) | Si aplica al sector asegurador de Mutua: requisitos de resiliencia operativa digital, gestión de riesgos TIC, notificación de incidentes y pruebas de resiliencia. |

### Estándares de seguridad

| Estándar | Aplicación |
|----------|------------|
| **ISO 27001** | Sistema de gestión de seguridad de la información (SGSI). La infraestructura Microsoft subyacente está certificada. |
| **ISO 27017** | Controles de seguridad específicos para servicios cloud. |
| **ISO 27018** | Protección de datos personales en entornos cloud. |
| **SOC 2 Type II** | Controles de seguridad, disponibilidad, integridad del procesamiento, confidencialidad y privacidad. Auditoría independiente de la plataforma Microsoft. |

---

## Controles por agente

Cada agente tiene guardrails específicos adaptados a su función y al nivel de riesgo de sus operaciones.

| Agente | Control específico | Detalle |
|--------|--------------------|---------|
| **Orquestador** | Validación de intención | No enrutar si la confianza de clasificación es inferior al umbral configurado. Solicitar aclaración al usuario. |
| **Orquestador** | Límite de reintentos | Máximo 3 intentos de clasificación antes de escalar a Dirección de Compras. |
| **Orquestador** | Guardrails globales | Aplicar reglas de idioma, confidencialidad y anonimización antes de enrutar a cualquier sub-agente. |
| **Guía Política & Q&A** | Solo lectura | El agente **solo consulta** documentos de política. No puede modificar, crear ni eliminar documentos. |
| **Guía Política & Q&A** | Anonimización Q&A | Toda pregunta de licitador se anonimiza automáticamente antes de procesarse y publicarse. |
| **Guía Política & Q&A** | Citación estricta | Toda respuesta debe incluir referencia exacta al documento, sección y página. Si no hay fuente → no responder. |
| **RFP Factory** | Revisión obligatoria | Todo pliego generado se marca como **BORRADOR** y requiere revisión y aprobación humana antes de publicarse. |
| **RFP Factory** | Plantillas validadas | Solo puede utilizar plantillas previamente aprobadas por la Dirección de Compras. |
| **RFP Factory** | Completitud | Debe validar que todas las secciones obligatorias del pliego están presentes antes de entregar el borrador. |
| **Evaluador Propuestas** | No modificar fórmulas Excel | El agente **no puede modificar** fórmulas, macros ni estructura de las hojas de cálculo de evaluación. Solo puede **escribir en las celdas de entrada** (input cells) designadas. |
| **Evaluador Propuestas** | Determinismo | Misma evidencia y criterios deben producir exactamente la misma puntuación. Sin variabilidad entre ejecuciones. |
| **Evaluador Propuestas** | Justificación obligatoria | Cada puntuación debe acompañarse de una justificación textual que referencie la evidencia encontrada en la propuesta. |
| **Evaluador Propuestas** | Confidencialidad cruzada | No puede referenciar ni comparar con datos de propuestas de otros proveedores durante la evaluación individual. |
| **Informe Adjudicación** | Trazabilidad completa | El informe debe incluir: procedimiento seguido, criterios aplicados, puntuaciones obtenidas, justificación de la decisión y firma digital pendiente. |
| **Informe Adjudicación** | Validación de coherencia | Verificar que los datos del informe son coherentes con los resultados de evaluación registrados. Alertar si hay discrepancias. |
| **Informe Adjudicación** | Adjudicación directa | Para procedimientos de adjudicación directa, exigir justificación documentada (urgencia, exclusividad, importe menor) mediante entrevista guiada. |
| **Piloto Valor Tracker** | Solo métricas agregadas | No exponer datos individuales de usuarios. Solo métricas agregadas y anonimizadas. |
| **Piloto Valor Tracker** | KPIs predefinidos | Solo medir KPIs previamente definidos y aprobados. No crear nuevos KPIs sin validación. |
| **Piloto Valor Tracker** | Acceso restringido | Los informes de progreso solo son accesibles por el equipo de proyecto y la Dirección de Compras. |

---

## Procedimiento de actualización de guardrails

1. **Propuesta**: Cualquier cambio en los guardrails debe ser propuesto formalmente por el equipo de proyecto.
2. **Revisión**: La Dirección de Compras y el equipo de seguridad revisan el cambio propuesto.
3. **Aprobación**: Se requiere aprobación explícita antes de implementar cualquier modificación.
4. **Implementación**: El cambio se implementa en los ficheros `.mcs.yml` correspondientes y se despliega vía Git.
5. **Verificación**: Se verifica que el guardrail modificado funciona correctamente en entorno de pruebas.
6. **Documentación**: Este documento se actualiza para reflejar el cambio realizado.
