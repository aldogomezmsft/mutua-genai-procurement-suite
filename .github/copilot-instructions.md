# Copilot Instructions — Mutua GenAI Procurement Suite

## Contexto

Este repositorio contiene la **Mutua GenAI Procurement Suite**: una suite de 6 agentes de IA (1 orquestador + 5 sub-agentes) construidos en **Microsoft Copilot Studio** para asistir en el ciclo de compras de Mutua Madrileña.

## Idioma

- Responde en **español** por defecto.
- Usa inglés solo para código, nombres técnicos o cuando se solicite explícitamente.

## Formato de agentes

- Los agentes usan el formato **MCS** de Copilot Studio.
- Cada carpeta de agente contiene: `topics/`, `knowledge/`, `workflows/` y `.mcs/`.
- Los archivos dentro de `.mcs/` (`botdefinition.json`, `changetoken.txt`, `conn.json`, `filechangetrack.json`) son **auto-generados** por Copilot Studio y no deben editarse manualmente.

## Agentes

| Agente | Función |
|--------|---------|
| Orquestador Compras | Enruta al sub-agente correcto |
| Guia Politica y QA Compras | Q&A sobre política de compras |
| RFP Factory | Genera borradores de RFP |
| Evaluador Propuestas | Evalúa y puntúa propuestas |
| Informe Adjudicacion | Genera informes de adjudicación |
| Piloto Valor Tracker | Seguimiento de KPIs post-piloto |

## Convenciones

- Los topics se definen en YAML siguiendo la estructura MCS.
- Los knowledge sources referencian documentos de SharePoint de Mutua.
- El despliegue se realiza automáticamente vía Git sync con Copilot Studio.
