# 🏛️ Mutua GenAI Procurement Suite

> **Demo project** para Mutua Madrileña: suite de agentes IA que asisten en todo el ciclo de vida de compras, desde la generación de RFPs hasta el seguimiento post-adjudicación.

## 📋 Descripción

La **Mutua GenAI Procurement Suite** es una solución basada en **Microsoft Copilot Studio** que demuestra cómo agentes de IA especializados pueden transformar el proceso de compras en una gran aseguradora.

El sistema implementa **6 agentes** (1 orquestador + 5 sub-agentes especializados) que cubren las fases clave del ciclo de procurement:

1. **Comprensión de políticas** — consultas sobre normativa interna de compras
2. **Generación de RFPs** — creación automatizada de pliegos de condiciones
3. **Evaluación de propuestas** — análisis y scoring de ofertas recibidas
4. **Informes de adjudicación** — generación de documentación de adjudicación
5. **Seguimiento post-piloto** — tracking de valor y resultados del piloto

### 🎯 Contexto del Demo

El escenario de demostración gira en torno a la **contratación de una solución de IA Generativa para empleados de Mutua Madrileña**, siguiendo un enfoque prudente y progresivo:

```
Piloto → Evaluación → Escalado
```

## 🤖 Agentes

| # | Agente | Carpeta | Función |
|---|--------|---------|---------|
| 🎛️ | **Orquestador Compras** | `Orquestador Compras/` | Punto de entrada. Enruta al usuario al sub-agente adecuado según su necesidad |
| 📜 | **Guía Política & Q&A** | `Guia Politica y QA Compras/` | Responde dudas sobre la política de compras de Mutua, umbrales, aprobaciones y procedimientos |
| 📝 | **RFP Factory** | `RFP Factory/` | Genera borradores de RFP completos a partir de requisitos del usuario |
| ⚖️ | **Evaluador Propuestas** | `Evaluador Propuestas/` | Analiza y puntúa propuestas de proveedores según criterios definidos |
| 📊 | **Informe Adjudicación** | `Informe Adjudicacion/` | Genera el informe formal de adjudicación con justificación y comparativa |
| 📈 | **Piloto & Valor Tracker** | `Piloto Valor Tracker/` | Hace seguimiento de KPIs y valor generado durante la fase piloto |

Cada agente está definido en formato **MCS** (`.mcs.yml`) de Copilot Studio y se despliega automáticamente vía **Git sync**.

## 🏗️ Arquitectura

```
                         ┌─────────────────────────┐
                         │      Usuario / M365      │
                         │   (Teams, Copilot Chat)  │
                         └────────────┬──────────────┘
                                      │
                                      ▼
                         ┌─────────────────────────┐
                         │   🎛️ Orquestador Compras │
                         │   (Agente principal)     │
                         └────────────┬──────────────┘
                                      │
              ┌───────────┬───────────┼───────────┬───────────┐
              ▼           ▼           ▼           ▼           ▼
     ┌──────────────┐ ┌────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
     │ 📜 Guía      │ │ 📝 RFP │ │ ⚖️ Eval. │ │ 📊 Inf.  │ │ 📈 Piloto│
     │ Política     │ │ Factory│ │ Propuest.│ │ Adjudic. │ │ & Valor  │
     │ & Q&A        │ │        │ │          │ │          │ │ Tracker  │
     └──────┬───────┘ └───┬────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘
            │              │           │             │            │
            ▼              ▼           ▼             ▼            ▼
     ┌─────────────────────────────────────────────────────────────────┐
     │                  📚 Knowledge Sources                          │
     │  Política de compras · Plantillas RFP · Criterios evaluación   │
     │  Documentos internos · Histórico de compras                    │
     └─────────────────────────────────────────────────────────────────┘
```

## 📁 Estructura del Repositorio

```
mutua-genai-procurement-suite/
├── Orquestador Compras/          # Agente orquestador principal
│   ├── .mcs/                     # Metadatos Copilot Studio (auto-generados)
│   ├── knowledge/                # Fuentes de conocimiento
│   ├── topics/                   # Topics del agente
│   └── workflows/                # Flujos de trabajo
├── Guia Politica y QA Compras/   # Sub-agente de políticas
├── RFP Factory/                  # Sub-agente generador de RFPs
├── Evaluador Propuestas/         # Sub-agente evaluador
├── Informe Adjudicacion/         # Sub-agente de informes
├── Piloto Valor Tracker/         # Sub-agente de seguimiento
├── assets/                       # Diagramas y logos
├── docs/                         # Documentación adicional
├── .github/
│   └── copilot-instructions.md   # Instrucciones para GitHub Copilot
├── .gitignore
└── README.md
```

## 🚀 Setup y Despliegue

### Prerrequisitos

- Acceso a **Microsoft Copilot Studio** con licencia activa
- Permisos de administrador en el entorno de Power Platform
- Cuenta de GitHub con acceso a este repositorio

### Pasos de configuración

1. **Crear agentes vacíos en Copilot Studio**

   Para cada uno de los 6 agentes, crear un agente nuevo en Copilot Studio con el nombre correspondiente:
   - Orquestador Compras
   - Guia Politica y QA Compras
   - RFP Factory
   - Evaluador Propuestas
   - Informe Adjudicacion
   - Piloto Valor Tracker

2. **Conectar Git sync**

   En cada agente de Copilot Studio:
   - Ir a **Settings** → **Git integration**
   - Conectar con este repositorio de GitHub
   - Seleccionar la carpeta correspondiente al agente
   - Activar la sincronización

3. **Sincronización automática**

   Una vez conectado, Copilot Studio sincronizará automáticamente:
   - Los **topics** (conversaciones y lógica del agente)
   - Los **knowledge sources** (documentos de grounding)
   - Los **workflows** (flujos de Power Automate asociados)
   - La configuración del agente en formato `.mcs.yml`

4. **Verificar despliegue**

   - Probar cada sub-agente individualmente
   - Verificar que el orquestador enruta correctamente
   - Validar el grounding con documentos de Mutua

### ⚠️ Archivos auto-generados

Los siguientes archivos dentro de `.mcs/` son generados automáticamente por Copilot Studio y **no deben editarse manualmente**:

- `botdefinition.json`
- `changetoken.txt`
- `conn.json`
- `filechangetrack.json`

Estos archivos están excluidos del control de versiones vía `.gitignore`.

## 🔧 Tecnologías

| Componente | Tecnología |
|------------|------------|
| Agentes IA | Microsoft Copilot Studio |
| Formato | MCS (`.mcs.yml`) |
| Despliegue | Git sync (Copilot Studio ↔ GitHub) |
| Orquestación | Copilot Studio Agent Orchestration |
| Grounding | Documentos internos de Mutua (SharePoint) |
| Canal | Microsoft Teams / M365 Copilot |

## 📄 Licencia

Proyecto de demostración interno. Todos los derechos reservados.

---

*Desarrollado para Mutua Madrileña como demostración de las capacidades de IA Generativa aplicada al ciclo de compras.*
