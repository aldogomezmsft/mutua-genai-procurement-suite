# 🎬 Demo Script — Mutua GenAI Procurement Suite

> **Audiencia:** Departamento de Compras de Mutua Madrileña  
> **Duración total:** ~24 minutos  
> **Referencia RFP:** MUT-RFP-2026-GENAI-001  
> **Plataforma:** Microsoft 365 Copilot + Copilot Studio  
> **Presentador:** Equipo comercial Microsoft

---

## Introducción (2 min)

### Guion

> *"Buenos días. Hoy vamos a mostrarles cómo la **Mutua GenAI Procurement Suite** puede transformar la gestión de compras en Mutua Madrileña, manteniendo siempre el rigor, la trazabilidad y la gobernanza que exige vuestra organización."*

**Puntos clave a cubrir:**

1. **El reto:** La gestión de compras en una aseguradora de la envergadura de Mutua Madrileña implica múltiples normativas, plazos estrictos y coordinación entre departamentos. Se necesita una solución de IA que **no improvise**, sino que siga procesos corporativos.

2. **La arquitectura:** Mostrar el diagrama de los 6 agentes:
   - 🧠 **Orchestrator** — Punto único de entrada. Clasifica la intención del usuario y enruta al agente especializado.
   - 📋 **Policy Q&A** — Consultas sobre normativa y política de compras.
   - 📝 **RFP Factory** — Generación de pliegos de licitación.
   - 📊 **Evaluator** — Evaluación y scoring de propuestas de proveedores.
   - 📄 **Award Report** — Informes de adjudicación (competitiva y directa).
   - 📈 **Pilot Tracker** — Seguimiento de pilotos con KPIs y criterios de escalado.

3. **Integración M365 Copilot:**
   > *"Todo esto vive dentro de Microsoft 365 Copilot. No hay que salir del entorno de trabajo habitual. El usuario abre Copilot, hace su pregunta, y el Orchestrator se encarga de dirigirla al agente especializado correcto."*

4. **Enfoque prudente y progresivo:**
   > *"Nuestra filosofía es clara: piloto controlado → evaluación rigurosa → escalado con garantías. No se despliega nada sin validación previa."*

**🖥️ Acción en pantalla:** Abrir Microsoft 365 Copilot y mostrar brevemente la interfaz. Señalar dónde aparece la suite como agente disponible.

---

## Escenario 1: Consulta de Política de Compras (3 min)

### Objetivo
Demostrar que el agente **Policy Q&A** responde con precisión a consultas sobre normativa interna de compras, citando documentos y procedimientos reales.

### Guion

> *"Imaginemos que un comprador de Mutua necesita saber qué normativa aplica a una adquisición concreta. En lugar de buscar en documentos internos, simplemente pregunta a Copilot."*

### Paso a paso

1. **Abrir M365 Copilot** y seleccionar la Mutua GenAI Procurement Suite.

2. **Escribir el prompt:**
   ```
   ¿Qué normativa aplica a una compra de servicios TIC por más de 200.000€?
   ```

3. **Mostrar el enrutamiento:** El Orchestrator detecta que es una consulta de política y la dirige al agente **Policy Q&A**.

4. **Flujo guiado:** El agente realiza preguntas de clarificación:
   - *"¿Puedes confirmar el importe exacto?"*
   - *"¿Es un nuevo contrato o una renovación?"*
   - *"¿Existe contrato vigente con algún proveedor para este servicio?"*

5. **Respuesta del agente:** Muestra:
   - ✅ Procedimiento aplicable (licitación competitiva por superar umbral)
   - ✅ Pasos a seguir según el manual de compras corporativo
   - ✅ Documentos de referencia con enlaces
   - ✅ Plazos estimados del proceso

### Qué destacar

> *"Fijaos en que el agente no inventa: cita documentos reales de Mutua, aplica los umbrales correctos y guía al usuario paso a paso. Esto reduce errores y consultas internas al equipo de compras."*

---

## Escenario 2: Gestión de Q&A de Licitación (3 min)

### Objetivo
Mostrar cómo el agente gestiona las preguntas que envían los licitadores durante el periodo de consultas de una RFP, anonimizándolas y generando un documento consolidado.

### Guion

> *"Durante una licitación, los proveedores envían preguntas. Normalmente esto implica horas de trabajo manual para clasificar, anonimizar y responder de forma consistente. Veamos cómo lo automatiza la suite."*

### Paso a paso

1. **Escribir el prompt:**
   ```
   Han llegado preguntas de los licitadores sobre la RFP de IA Generativa
   ```

2. **Pegar preguntas de ejemplo** (simular copia desde email):
   ```
   Proveedor A:
   1. ¿Se permite la subcontratación parcial del servicio de fine-tuning?
   2. ¿Cuál es el presupuesto máximo asignado?

   Proveedor B:
   1. ¿Es obligatorio el alojamiento en la UE?
   2. ¿Se valorará experiencia previa en el sector seguros?

   Proveedor C:
   1. ¿Se aceptan propuestas en inglés?
   2. ¿Qué nivel de integración con M365 se espera?
   ```

3. **Mostrar el procesamiento:**
   - El agente **agrupa por temática** (contractual, técnica, administrativa)
   - **Anonimiza** las preguntas (elimina referencias al proveedor)
   - **Propone respuestas** basadas en el pliego y la normativa vigente
   - **Genera un documento Q&A consolidado** listo para publicar

4. **Resultado:** Documento formateado con:
   - Preguntas numeradas y agrupadas
   - Respuestas corporativas consistentes
   - Indicación de qué preguntas requieren validación del comité

### Qué destacar

> *"En 30 segundos hemos hecho lo que normalmente lleva medio día. Y lo más importante: las respuestas son consistentes porque parten del mismo pliego, no de la interpretación individual de cada persona."*

---

## Escenario 3: Crear un Pliego de Licitación (4 min)

### Objetivo
Demostrar la capacidad del **RFP Factory** para generar un pliego completo siguiendo la estructura corporativa de Mutua, con enfoque prudente y progresivo.

### Guion

> *"Ahora vamos al corazón de la suite: la generación de pliegos. Esto es lo que más tiempo consume y donde más valor aporta la IA."*

### Paso a paso

1. **Escribir el prompt:**
   ```
   Necesito crear un nuevo pliego de licitación para un servicio de IA Generativa para empleados
   ```

2. **Flujo guiado — El agente pregunta:**
   - *"¿Cuál es el objeto exacto del contrato?"*
   - *"¿Presupuesto estimado?"* → 2.400.000€
   - *"¿Duración del contrato?"* → 24 meses (12 piloto + 12 escalado)
   - *"¿Tipo de procedimiento?"* → Licitación competitiva
   - *"¿Número estimado de usuarios?"* → 5.000 empleados
   - *"¿Requisitos de residencia de datos?"* → UE obligatorio

3. **Generación del pliego — 10 secciones:**

   | # | Sección | Contenido clave |
   |---|---------|----------------|
   | 1 | Objeto del contrato | Definición precisa del servicio |
   | 2 | Alcance y fases | Piloto controlado → Evaluación → Escalado |
   | 3 | Requisitos técnicos | Modelos, infraestructura, integración M365 |
   | 4 | Requisitos de seguridad | ISO 27001, ENS, residencia datos UE |
   | 5 | Gobernanza de IA | Principios éticos, supervisión humana, transparencia |
   | 6 | Criterios de evaluación | Técnico 40%, Gobernanza 25%, Implantación 20%, Económico 15% |
   | 7 | Planificación | Cronograma detallado con hitos |
   | 8 | Equipo requerido | Perfiles, certificaciones, dedicación |
   | 9 | Condiciones contractuales | SLAs, penalizaciones, propiedad intelectual |
   | 10 | Anexos | Plantillas de respuesta, matriz de cumplimiento |

4. **Destacar elementos clave del pliego generado:**

   - **Enfoque prudente:**
     > *"Fijaos en la Sección 2: el pliego ya incorpora la filosofía de piloto controlado. No se pide un despliegue masivo desde el día uno."*
   
   - **Principios no negociables:**
     > *"La Sección 5 define principios de gobernanza de IA que son requisitos sine qua non. Si un proveedor no los cumple, queda excluido."*
   
   - **Criterios de evaluación ponderados:**
     > *"La Sección 6 refleja las prioridades de Mutua: lo técnico pesa más, pero la gobernanza tiene un 25% — esto no es habitual y demuestra madurez."*

### Qué destacar

> *"En 4 minutos hemos generado un pliego profesional de más de 30 páginas que normalmente requiere semanas de trabajo. Y cumple con la estructura corporativa de Mutua."*

---

## Escenario 4: Evaluar Propuestas (4 min)

### Objetivo
Demostrar cómo el **Evaluator** aplica un scoring objetivo, consistente y argumentado a las propuestas técnicas de los proveedores.

### Guion

> *"Uno de los mayores riesgos en la evaluación de propuestas es la subjetividad. Cada evaluador interpreta los criterios de forma distinta. El Evaluator garantiza consistencia."*

### Paso a paso

1. **Escribir el prompt:**
   ```
   Quiero evaluar la propuesta técnica de un proveedor
   ```

2. **El agente solicita:**
   - Subir/pegar la propuesta técnica del proveedor
   - Confirmar los criterios de evaluación del pliego

3. **Mostrar el proceso de scoring:**

   | Criterio | Peso | Puntuación | Argumentación |
   |----------|------|------------|---------------|
   | Capacidad técnica | 40% | 82/100 | Modelo propuesto adecuado, arquitectura sólida, falta detalle en fine-tuning |
   | Gobernanza de IA | 25% | 91/100 | Framework robusto, alineado con principios de Mutua, supervisión humana clara |
   | Plan de implantación | 20% | 75/100 | Cronograma realista pero gestión del cambio insuficiente |
   | Propuesta económica | 15% | 68/100 | Dentro de presupuesto pero estructura de costes poco granular |
   | **Total ponderado** | **100%** | **80,5/100** | **Supera nota de corte (50)** |

4. **Ranking comparativo** (si hay varias propuestas evaluadas):

   | Posición | Proveedor | Puntuación | Estado |
   |----------|-----------|------------|--------|
   | 1º | Proveedor B | 85,2 | ✅ Supera corte |
   | 2º | Proveedor A | 80,5 | ✅ Supera corte |
   | 3º | Proveedor C | 62,1 | ✅ Supera corte |
   | 4º | Proveedor D | 43,7 | ❌ No supera corte |

5. **Destacar garantías de consistencia:**
   - Nota de corte 50 puntos → por debajo, el proveedor queda excluido automáticamente
   - Cada puntuación lleva argumentación obligatoria
   - Los mismos criterios se aplican idénticamente a cada propuesta
   - Trazabilidad completa del proceso de evaluación

### Qué destacar

> *"El Evaluator no decide por vosotros, pero garantiza que la evaluación es objetiva, argumentada y repetible. Si la auditoría pregunta por qué se eligió al Proveedor B, tenéis la justificación documentada punto por punto."*

---

## Escenario 5: Informe de Adjudicación (3 min)

### Objetivo
Demostrar cómo el **Award Report** genera informes de adjudicación completos, tanto para licitación competitiva como para adjudicación directa.

### Guion

> *"Una vez evaluadas las propuestas, necesitáis el informe de adjudicación. Es un documento formal que debe cumplir requisitos internos muy estrictos. Veamos cómo lo genera la suite."*

### Paso a paso

1. **Escribir el prompt:**
   ```
   Genera el informe de adjudicación para la licitación de IA Generativa
   ```

2. **El agente pregunta el tipo de adjudicación:**
   - 🏆 Licitación competitiva (basada en evaluación previa)
   - 📋 Adjudicación directa (con justificación)

3. **Opción A — Licitación competitiva:**
   - El agente recupera los resultados de la evaluación
   - Genera informe con:
     - Resumen del proceso
     - Tabla comparativa de puntuaciones
     - Justificación de la adjudicación al mejor puntuado
     - Motivos de exclusión de proveedores que no superaron el corte
     - Recomendación formal al comité de compras

4. **Opción B — Adjudicación directa (mostrar en demo):**
   - **Entrevista guiada con preguntas condicionales:**
     - *"¿Cuál es el motivo de la adjudicación directa?"*
       - Urgencia → *"¿Qué plazo máximo tiene la necesidad?"*
       - Proveedor único → *"¿Qué justificación técnica hay de exclusividad?"*
       - Importe menor → *"¿El importe está por debajo del umbral de 50.000€?"*
     - *"¿Se ha realizado estudio de mercado?"*
     - *"¿Existe autorización del responsable de área?"*
   
   - **Informe generado con todas las secciones:**
     - Identificación del contrato
     - Justificación detallada
     - Análisis de mercado (o justificación de su ausencia)
     - Condiciones económicas
     - Aprobaciones requeridas

### Qué destacar

> *"Lo interesante de la adjudicación directa es el flujo condicional: las preguntas cambian según el motivo. Si es urgencia, pide plazos. Si es proveedor único, pide justificación técnica. Esto asegura que no se olvida ningún requisito."*

---

## Escenario 6: Seguimiento del Piloto (3 min)

### Objetivo
Demostrar cómo el **Pilot Tracker** permite hacer seguimiento del piloto con KPIs, semáforos y criterios de escalado claros.

### Guion

> *"Hemos hablado de enfoque prudente y progresivo. Esto se materializa aquí: en el seguimiento riguroso del piloto antes de decidir si se escala."*

### Paso a paso

1. **Escribir el prompt:**
   ```
   ¿Cómo va el piloto de IA Generativa?
   ```

2. **Dashboard con semáforo de KPIs:**

   | KPI | Objetivo | Actual | Estado |
   |-----|----------|--------|--------|
   | Satisfacción usuarios (CSAT) | ≥ 4.0/5.0 | 4.3 | 🟢 |
   | Tasa de adopción | ≥ 70% | 65% | 🟡 |
   | Precisión de respuestas | ≥ 90% | 93% | 🟢 |
   | Tiempo medio de respuesta | ≤ 5s | 3.2s | 🟢 |
   | Incidencias de seguridad | 0 | 0 | 🟢 |
   | ROI estimado | > 1.0 | 1.4 | 🟢 |

3. **Informe de progreso generado:**
   - Resumen ejecutivo
   - Análisis por KPI con tendencias
   - Riesgos identificados y mitigaciones
   - Recomendación: continuar / ajustar / escalar / cancelar

4. **Criterios de escalado (Go/No-Go):**

   | Criterio de escalado | Umbral | Cumple |
   |----------------------|--------|--------|
   | CSAT ≥ 4.0 | 4.0/5.0 | ✅ |
   | Adopción ≥ 70% | 70% | ⚠️ 65% — en progreso |
   | Cero incidencias de seguridad críticas | 0 | ✅ |
   | ROI positivo | > 1.0 | ✅ |
   | Aprobación del comité de gobernanza | Sí/No | ⏳ Pendiente |

   > *"Como veis, el piloto va bien pero aún no cumple todos los criterios de escalado. La adopción está al 65% frente al 70% objetivo. La recomendación automática sería: continuar el piloto 4 semanas más con acciones de impulso a la adopción."*

### Qué destacar

> *"Este es el corazón del enfoque prudente: no se escala hasta que los datos lo respaldan. Y todo queda documentado para el comité de gobernanza."*

---

## Cierre y Valor (2 min)

### Guion

> *"Hemos recorrido el ciclo completo de compras en 20 minutos:"*

| Fase | Agente | Valor |
|------|--------|-------|
| Consulta normativa | Policy Q&A | Respuestas inmediatas, siempre actualizadas |
| Gestión de consultas | RFP Factory (Q&A) | Anonimización y consistencia automáticas |
| Creación de pliego | RFP Factory | De semanas a minutos, cumpliendo estructura corporativa |
| Evaluación | Evaluator | Objetividad, consistencia, trazabilidad |
| Adjudicación | Award Report | Documentación completa, flujos condicionales |
| Seguimiento | Pilot Tracker | Decisiones basadas en datos, gobernanza continua |

### Propuesta de valor

> *"La Mutua GenAI Procurement Suite no reemplaza al equipo de compras. Lo potencia con:"*
>
> - **Consistencia** — Los mismos criterios se aplican siempre igual
> - **Velocidad** — Tareas de días se completan en minutos
> - **Gobernanza** — Todo proceso queda documentado y es auditable
> - **Trazabilidad** — Cada decisión tiene su justificación registrada
> - **Escalabilidad** — De un piloto controlado a toda la organización, con garantías

### Próximos pasos

> *"Lo que proponemos es:"*
>
> 1. **Piloto con el equipo de compras de Mutua** — 12 semanas, grupo reducido
> 2. **Evaluación conjunta** con los KPIs que acabamos de ver
> 3. **Decisión Go/No-Go** basada en datos, no en intuiciones
> 4. **Escalado progresivo** si se cumplen los criterios

---

## 📋 Notas para el Presentador

### Preparación previa

- [ ] Verificar acceso al entorno de demo de M365 Copilot
- [ ] Tener los datos de ejemplo precargados (propuestas de proveedores, preguntas Q&A)
- [ ] Preparar pantalla con resolución adecuada (1920x1080 mínimo)
- [ ] Tener abierto el diagrama de arquitectura como backup
- [ ] Ensayar la demo al menos 2 veces — los tiempos son ajustados

### Talking points clave por escenario

| Escenario | Mensaje principal | Frase clave |
|-----------|-------------------|-------------|
| Policy Q&A | Autoservicio normativo | *"Cero consultas internas al equipo de compras"* |
| Q&A Licitación | Eficiencia operativa | *"De medio día a 30 segundos"* |
| RFP Factory | Productividad y cumplimiento | *"30 páginas en 4 minutos, cumpliendo estructura"* |
| Evaluator | Objetividad y auditoría | *"Si auditoría pregunta, tenéis la respuesta"* |
| Award Report | Rigor documental | *"Flujos condicionales que no se olvidan de nada"* |
| Pilot Tracker | Prudencia con datos | *"No se escala hasta que los datos lo respaldan"* |

### Manejo de preguntas frecuentes

**P: ¿La IA puede cometer errores en los pliegos?**
> R: *"Por supuesto, por eso siempre hay revisión humana. La IA genera el borrador y el experto valida. Pero partimos de un 90% de calidad, no de una hoja en blanco."*

**P: ¿Cómo se asegura la confidencialidad de los datos de las licitaciones?**
> R: *"Todo se ejecuta dentro del tenant de Microsoft 365 de Mutua. Los datos no salen de vuestro entorno. Cumplimiento ENS y residencia de datos en la UE garantizados."*

**P: ¿Qué pasa si cambia la normativa interna de compras?**
> R: *"Los agentes se alimentan de vuestra documentación corporativa. Cuando actualizáis un documento, el agente lo refleja automáticamente. No hay que reprogramar nada."*

**P: ¿Cuánto tiempo lleva la implantación del piloto?**
> R: *"El piloto puede estar operativo en 8-12 semanas, incluyendo la personalización con vuestra normativa específica y la formación del equipo."*

**P: ¿Se puede integrar con nuestro ERP / sistema de compras actual?**
> R: *"Sí. La suite se integra vía APIs y conectores de Power Platform. Podemos conectar con SAP, Oracle o cualquier sistema que exponga APIs estándar."*

**P: ¿Y si decidimos no escalar tras el piloto?**
> R: *"Esa es precisamente la gracia del enfoque prudente. Si los KPIs no se cumplen, se documenta por qué y se decide con datos. No hay compromiso de escalado forzoso."*

### Objeciones comunes y respuestas

| Objeción | Respuesta |
|----------|-----------|
| *"Ya tenemos procesos que funcionan"* | *"No se trata de cambiar procesos, sino de acelerarlos. La suite sigue vuestras reglas, no inventa otras nuevas."* |
| *"La IA generativa aún no es fiable"* | *"Por eso el enfoque es piloto controlado con supervisión humana. Nada se publica sin revisión."* |
| *"Es una inversión grande"* | *"El piloto permite medir ROI real antes de comprometerse. Y el coste de NO automatizar también se puede calcular."* |
| *"Nuestro equipo no tiene capacidad técnica"* | *"Copilot es lenguaje natural. Si saben escribir un email, saben usar la suite. La formación es mínima."* |
| *"¿Y la dependencia de Microsoft?"* | *"Los documentos generados son vuestros, en formatos estándar. La gobernanza y los datos siempre están bajo vuestro control."* |

### Tips generales

- **Ritmo:** No correr. Es mejor hacer 4 escenarios bien que 6 atropellados.
- **Interacción:** Invitar a los asistentes a proponer preguntas al Orchestrator en tiempo real.
- **Errores:** Si algo falla en la demo, convertirlo en oportunidad: *"Esto es exactamente lo que validamos en el piloto"*.
- **Personalización:** Usar nombres de departamentos reales de Mutua cuando sea posible.
- **Cierre:** Terminar siempre con la pregunta: *"¿Con qué proceso de compras os gustaría probarlo primero?"*

---

> **Versión:** 1.0  
> **Última actualización:** Julio 2025  
> **Referencia:** MUT-RFP-2026-GENAI-001  
> **Clasificación:** Interno Microsoft — Uso comercial
