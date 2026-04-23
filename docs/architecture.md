# Arquitectura — Mutua GenAI Procurement Suite

## Visión General

La **Mutua GenAI Procurement Suite** es un sistema multi-agente desplegado en **Microsoft Copilot Studio** e integrado a través de **M365 Copilot**. Está compuesto por **6 agentes** (1 orquestador + 5 sub-agentes especializados) que cubren el ciclo completo de compras y contratación.

### Patrón de orquestación

El sistema sigue un **patrón Orchestrator** (enrutador):

1. El usuario envía un mensaje en lenguaje natural.
2. El **Orquestador** clasifica la intención del usuario.
3. La conversación se enruta al **sub-agente especializado** correspondiente.
4. El sub-agente ejecuta la lógica, consulta fuentes de conocimiento y devuelve la respuesta.

### Formato y sincronización

- Cada agente se define en formato **MCS** (`.mcs.yml`), el formato nativo de Copilot Studio.
- Los agentes se sincronizan con **Git** para control de versiones, revisión por pares y despliegue controlado.
- Estructura de carpetas por agente: `agents/<nombre-agente>/`, con topics, knowledge sources y configuración.

---

## Componentes

### (A) Orquestador (Router)

El orquestador es el punto de entrada único para todas las interacciones del usuario.

| Aspecto | Detalle |
|---------|---------|
| **Función** | Clasificar la intención del usuario entre 5 dominios especializados |
| **Contexto** | Mantiene el contexto conversacional entre turnos y entre sub-agentes |
| **Guardrails globales** | Aplica reglas de seguridad, idioma, confidencialidad y escalación antes de enrutar |
| **Fallback** | Si no puede clasificar la intención, solicita aclaración al usuario (máx. 3 intentos → escalación) |

**Dominios de clasificación:**

1. Política y normativa de compras (Q&A)
2. Creación de pliegos y bases de licitación
3. Evaluación y scoring de propuestas
4. Informes de adjudicación
5. KPIs, adopción y métricas del piloto

---

### (B) Sub-agentes especializados

#### 1. Guía Política & Q&A

| Aspecto | Detalle |
|---------|---------|
| **Propósito** | Responder consultas sobre normativa interna de compras y gestionar el Q&A de licitaciones |
| **Entradas** | Pregunta del usuario en lenguaje natural, contexto de la licitación (opcional) |
| **Salidas** | Respuesta fundamentada con citación de fuente, o respuesta anonimizada para Q&A |
| **Topics clave** | `ConsultaPolitica`, `GestionQA` |
| **Knowledge sources** | Políticas internas de compras, manual de contratación, normativa sectorial, histórico de Q&A |

**Flujos principales:**
- **ConsultaPolitica**: Recibe pregunta → busca en documentos de política → responde con citación exacta (documento, sección, página).
- **GestionQA**: Recibe pregunta de licitador → anonimiza → busca en pliegos/aclaraciones publicadas → genera respuesta anonimizada para publicar.

---

#### 2. RFP Factory

| Aspecto | Detalle |
|---------|---------|
| **Propósito** | Asistir en la creación de pliegos, bases de licitación y documentos de contratación |
| **Entradas** | Tipo de procedimiento, objeto del contrato, requisitos técnicos, criterios de evaluación |
| **Salidas** | Borrador de pliego estructurado por secciones, listo para revisión humana |
| **Topics clave** | `CrearLicitacion`, `GenerarSecciones` |
| **Knowledge sources** | Plantillas de pliegos, histórico de licitaciones, cláusulas tipo, normativa aplicable |

**Flujos principales:**
- **CrearLicitacion**: Entrevista guiada para recopilar parámetros → genera borrador completo del pliego.
- **GenerarSecciones**: Genera o regenera secciones individuales (requisitos técnicos, criterios de evaluación, cláusulas administrativas, etc.).

---

#### 3. Evaluador de Propuestas

| Aspecto | Detalle |
|---------|---------|
| **Propósito** | Evaluar propuestas de proveedores con scoring objetivo (1-100) y generar ranking |
| **Entradas** | Propuestas de proveedores (documentos), criterios y pesos de evaluación, fórmulas de puntuación |
| **Salidas** | Scorecard por proveedor, ranking comparativo, justificación de puntuaciones |
| **Topics clave** | `EvaluarPropuesta`, `GenerarScorecard` |
| **Knowledge sources** | Pliegos de la licitación, propuestas recibidas, fórmulas de evaluación, baremos |

**Flujos principales:**
- **EvaluarPropuesta**: Carga propuesta → extrae datos clave → aplica criterios y fórmulas → genera puntuación justificada.
- **GenerarScorecard**: Consolida evaluaciones de todos los proveedores → genera tabla comparativa y ranking final.

---

#### 4. Informe de Adjudicación

| Aspecto | Detalle |
|---------|---------|
| **Propósito** | Generar informes de adjudicación (ordinaria o directa) con toda la trazabilidad requerida |
| **Entradas** | Resultados de evaluación, datos del procedimiento, justificación de la decisión |
| **Salidas** | Informe de adjudicación estructurado, listo para firma y archivo |
| **Topics clave** | `GenerarInforme`, `EntrevistaGuiada` |
| **Knowledge sources** | Plantillas de informes, normativa de adjudicación, histórico de informes, resultados de evaluación |

**Flujos principales:**
- **GenerarInforme**: Recopila datos del procedimiento → genera informe con estructura normativa → incluye justificación y trazabilidad.
- **EntrevistaGuiada**: Para adjudicación directa, guía al usuario paso a paso para documentar la justificación (urgencia, exclusividad, importe menor, etc.).

---

#### 5. Piloto Valor Tracker

| Aspecto | Detalle |
|---------|---------|
| **Propósito** | Definir, medir y reportar KPIs de adopción y valor del piloto de IA generativa |
| **Entradas** | Métricas de uso, objetivos del piloto, datos de adopción |
| **Salidas** | Dashboards de KPIs, informes de progreso, recomendaciones de mejora |
| **Topics clave** | `DefinirKPIs`, `InformeProgreso` |
| **Knowledge sources** | Definición de KPIs del piloto, datos de telemetría, objetivos de negocio, benchmarks |

**Flujos principales:**
- **DefinirKPIs**: Asiste en la definición de KPIs relevantes para medir el valor del piloto (tiempo ahorrado, calidad de documentos, adopción, satisfacción).
- **InformeProgreso**: Genera informes periódicos de progreso del piloto con métricas, tendencias y recomendaciones.

---

### (C) Capa de datos

Las fuentes de conocimiento se configuran **por agente** para respetar el principio de mínimo privilegio.

```
📂 SharePoint / OneDrive
├── 📁 Políticas y Normativa
│   ├── Manual de contratación
│   ├── Políticas internas de compras
│   └── Normativa sectorial
├── 📁 Plantillas
│   ├── Plantillas de pliegos
│   ├── Plantillas de informes
│   └── Plantillas de evaluación
├── 📁 Licitaciones (por procedimiento)
│   ├── Pliegos publicados
│   ├── Propuestas recibidas
│   ├── Actas de evaluación
│   └── Informes de adjudicación
└── 📁 Piloto
    ├── Definición de KPIs
    ├── Datos de adopción
    └── Informes de progreso
```

Cada agente tiene acceso **únicamente** a las carpetas relevantes para su función:

| Agente | Carpetas de conocimiento |
|--------|--------------------------|
| Guía Política & Q&A | Políticas y Normativa |
| RFP Factory | Plantillas, Políticas y Normativa |
| Evaluador Propuestas | Licitaciones (propuestas, pliegos, baremos) |
| Informe Adjudicación | Licitaciones (evaluaciones, informes), Plantillas |
| Piloto Valor Tracker | Piloto, Datos de telemetría |

---

### (D) Observabilidad

| Capa | Herramienta | Detalle |
|------|-------------|---------|
| **Analytics de Copilot Studio** | Dashboard nativo | Sesiones, resolución, abandono, satisfacción |
| **Telemetría por topic** | Eventos por topic | Cada topic registra inicio, fin, errores y duración |
| **Logging de errores** | `OnError` topic | Captura errores no controlados, los registra y notifica |
| **Historial de conversaciones** | Copilot Studio logs | Registro completo de todas las conversaciones para auditoría |
| **Métricas de negocio** | Piloto Valor Tracker | KPIs específicos de adopción y valor generado |

---

## Flujo de datos

```
┌──────────┐     ┌──────────────┐     ┌──────────────────┐
│          │     │              │     │                  │
│ Usuario  ├────►│ M365 Copilot ├────►│  Orquestador     │
│          │     │              │     │  (Router)        │
└──────────┘     └──────────────┘     └────────┬─────────┘
                                               │
                              Clasifica intención y enruta
                                               │
                 ┌─────────────────────────────┼─────────────────────────────┐
                 │              │               │              │              │
          ┌──────▼─────┐ ┌─────▼──────┐ ┌──────▼─────┐ ┌─────▼──────┐ ┌────▼───────┐
          │ Guía       │ │ RFP        │ │ Evaluador  │ │ Informe    │ │ Piloto     │
          │ Política   │ │ Factory    │ │ Propuestas │ │ Adjudica.  │ │ Valor      │
          │ & Q&A      │ │            │ │            │ │            │ │ Tracker    │
          └──────┬─────┘ └─────┬──────┘ └──────┬─────┘ └─────┬──────┘ └────┬───────┘
                 │              │               │              │              │
                 └─────────────┬┼───────────────┼──────────────┘              │
                               ││               │                             │
                        ┌──────▼▼───────────────▼─────────────────────────────▼──┐
                        │                                                        │
                        │          SharePoint / OneDrive (Knowledge)             │
                        │     Políticas · Plantillas · Licitaciones · Piloto     │
                        │                                                        │
                        └────────────────────────┬───────────────────────────────┘
                                                 │
                                          Respuesta con
                                          citación de fuente
                                                 │
                                          ┌──────▼──────┐
                                          │             │
                                          │   Usuario   │
                                          │             │
                                          └─────────────┘
```

---

## Modelo de seguridad

### Autenticación y autorización

| Control | Implementación |
|---------|---------------|
| **Autenticación** | Microsoft Entra ID (integrada con M365) |
| **Autorización** | Control de acceso basado en grupos de seguridad de Entra ID |
| **Aislamiento** | Completo a nivel de tenant; los datos no salen del tenant |
| **Entrenamiento** | Los datos del cliente **no se utilizan** para entrenar modelos de IA |

### Trazabilidad

- Todas las conversaciones se registran con timestamp, usuario e identificador de sesión.
- Cada decisión generada por un agente incluye la justificación y las fuentes consultadas.
- Los logs son accesibles para auditoría por parte de la Dirección de Compras.

### Cumplimiento normativo

- **RGPD / LOPDGDD**: Tratamiento de datos personales conforme a la normativa europea y española.
- **AI Act (UE 2024/1689)**: Clasificación de riesgo, transparencia y supervisión humana.
- **DORA**: Resiliencia operativa digital (si aplica al sector).
- **ISO 27001 / 27017 / 27018 / SOC 2 Type II**: Estándares de seguridad cloud de la infraestructura Microsoft.

---

## Principios de diseño

### 1. Enfoque prudente y progresivo

El sistema adopta un enfoque conservador: comienza con funcionalidades básicas bien validadas y evoluciona incrementalmente basándose en feedback real de los usuarios.

### 2. Si falta evidencia → preguntar, nunca inventar

Cuando un agente no encuentra información suficiente en sus fuentes de conocimiento, **debe preguntar al usuario** mediante un modo guiado (entrevista paso a paso). Está **estrictamente prohibido** generar información no fundamentada.

### 3. Citación de fuentes siempre

Toda respuesta debe incluir la referencia exacta al documento fuente: nombre del documento, sección y, cuando sea posible, número de página. Sin excepción.

### 4. Supervisión humana

Ninguna decisión con impacto en el proceso de contratación se ejecuta de forma autónoma. Todas las salidas son **borradores para revisión humana**. El agente asiste, no decide.

### 5. Trazabilidad y explicabilidad

Cada acción, recomendación o puntuación generada por el sistema debe poder explicarse y rastrearse hasta su origen (documento fuente, fórmula aplicada, criterio utilizado).
