# Guía de Despliegue — Mutua GenAI Procurement Suite

Guía paso a paso para desplegar los 6 agentes de la suite de compras en **Copilot Studio** y publicarlos en **M365 Copilot**.

---

## Tabla de Contenidos

1. [Prerrequisitos](#prerrequisitos)
2. [Paso 1: Preparar SharePoint](#paso-1-preparar-sharepoint)
3. [Paso 2: Crear agentes vacíos en Copilot Studio](#paso-2-crear-agentes-vacíos-en-copilot-studio)
4. [Paso 3: Conectar Git Sync](#paso-3-conectar-git-sync)
5. [Paso 4: Configurar Knowledge Sources](#paso-4-configurar-knowledge-sources)
6. [Paso 5: Publicar en M365 Copilot](#paso-5-publicar-en-m365-copilot)
7. [Paso 6: Configurar el Orquestador (handoff)](#paso-6-configurar-el-orquestador-handoff)
8. [Paso 7: Verificación](#paso-7-verificación)
9. [Troubleshooting](#troubleshooting)

---

## Prerrequisitos

Antes de comenzar, asegúrate de contar con lo siguiente:

| Requisito | Detalle |
|-----------|---------|
| **Licencia M365 Copilot** | Necesaria para publicar agentes en el canal de M365 Copilot |
| **Acceso a Copilot Studio** | [https://copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) |
| **Environment ID** | `66f64437-fe4d-e304-979e-66a423822311` (o el environment de tu tenant) |
| **Permisos** | Permisos de creación de agentes en Copilot Studio (rol Maker o superior) |
| **Repositorio GitHub** | [`aldogomezmsft/mutua-genai-procurement-suite`](https://github.com/aldogomezmsft/mutua-genai-procurement-suite) |
| **Documentos SharePoint** | Documentos de compras de Mutua subidos a SharePoint (políticas, plantillas RFP, criterios de evaluación, etc.) |

### Agentes de la suite

| # | Carpeta en el repo | Función |
|---|---------------------|---------|
| 1 | `Orquestador Compras/` | Orquestador principal — enruta consultas al agente especializado correcto |
| 2 | `Guia Politica y QA Compras/` | Consultas sobre política de compras y preguntas frecuentes |
| 3 | `RFP Factory/` | Generación de documentos de licitación (RFP/RFI/RFQ) |
| 4 | `Evaluador Propuestas/` | Evaluación y scoring de propuestas de proveedores |
| 5 | `Informe Adjudicacion/` | Generación de informes de adjudicación |
| 6 | `Piloto Valor Tracker/` | Seguimiento de pilotos y métricas de valor |

---

## Paso 1: Preparar SharePoint

Los agentes necesitan acceder a documentación de compras como fuente de conocimiento (knowledge source). Antes de configurar los agentes, prepara el contenido en SharePoint.

### 1.1 Crear sitio o biblioteca de documentos

1. Ve a SharePoint y crea un **sitio de equipo** o una **biblioteca de documentos** dedicada para el área de compras de Mutua (por ejemplo: `Mutua - Compras IA`).
2. Organiza los documentos en carpetas claras:

```
📁 Mutua - Compras IA/
├── 📁 Politicas/
│   ├── Politica_Compras_General.pdf
│   ├── Procedimiento_Licitaciones.pdf
│   └── Criterios_Evaluacion_Proveedores.pdf
├── 📁 Plantillas_RFP/
│   ├── Plantilla_RFP_Servicios.docx
│   ├── Plantilla_RFP_Tecnologia.docx
│   └── Plantilla_RFI.docx
├── 📁 Evaluacion/
│   ├── Matriz_Evaluacion.xlsx
│   └── Criterios_Scoring.pdf
└── 📁 Informes_Adjudicacion/
    └── Plantilla_Informe_Adjudicacion.docx
```

### 1.2 Subir documentos

- Sube todos los documentos relevantes de compras de Mutua a las carpetas correspondientes.
- Asegúrate de que los permisos del sitio permitan acceso a los usuarios que utilizarán los agentes.

### 1.3 Anotar la URL de SharePoint

Copia la URL del sitio o biblioteca. La necesitarás en el [Paso 4](#paso-4-configurar-knowledge-sources). Ejemplo:

```
https://tudominio.sharepoint.com/sites/MutuaComprasIA
```

---

## Paso 2: Crear agentes vacíos en Copilot Studio

Para cada uno de los 6 agentes, crea un agente vacío en Copilot Studio. **No añadas instrucciones ni topics manualmente** — todo vendrá del repositorio Git en el siguiente paso.

### 2.1 Procedimiento por agente

Repite estos pasos para cada uno de los 6 agentes:

1. Abre [Copilot Studio](https://copilotstudio.microsoft.com).
2. Verifica que estás en el environment correcto (`66f64437-fe4d-e304-979e-66a423822311`).
3. Haz clic en **"Crear"** → **"Nuevo agente"**.
4. Configura los datos básicos:

| Campo | Valor |
|-------|-------|
| **Nombre** | Exactamente igual al nombre de la carpeta en el repo (ver tabla abajo) |
| **Idioma principal** | Español (1034) |
| **Instrucciones** | Dejar vacío — se sincronizarán desde Git |

5. Haz clic en **"Crear"** sin añadir topics ni knowledge sources.

### 2.2 Nombres exactos de los agentes

> ⚠️ **Importante:** Los nombres deben coincidir exactamente con los nombres de las carpetas en el repositorio para que Git Sync funcione correctamente.

| # | Nombre del agente |
|---|-------------------|
| 1 | `Orquestador Compras` |
| 2 | `Guia Politica y QA Compras` |
| 3 | `RFP Factory` |
| 4 | `Evaluador Propuestas` |
| 5 | `Informe Adjudicacion` |
| 6 | `Piloto Valor Tracker` |

---

## Paso 3: Conectar Git Sync

Git Sync permite que la configuración del agente (instrucciones, topics, knowledge sources, settings) se mantenga sincronizada con el repositorio de GitHub. Los archivos `.mcs.yml` en cada carpeta definen la configuración completa del agente.

### 3.1 Procedimiento por agente

Para cada uno de los 6 agentes:

1. Abre el agente en Copilot Studio.
2. Ve a **Configuración** (⚙️) → **Source control** (o **Control de código fuente**).
3. Haz clic en **"Conectar"** o **"Connect to Git"**.
4. Configura la conexión:

| Campo | Valor |
|-------|-------|
| **Proveedor** | GitHub |
| **Repositorio** | `aldogomezmsft/mutua-genai-procurement-suite` |
| **Branch** | `main` |
| **Carpeta raíz del agente** | La carpeta correspondiente (ver tabla abajo) |

5. Autoriza el acceso si es la primera vez que conectas GitHub.
6. Haz clic en **"Sincronizar"** para importar la configuración.

### 3.2 Carpetas raíz por agente

| Agente | Carpeta raíz |
|--------|--------------|
| Orquestador Compras | `/Orquestador Compras` |
| Guia Politica y QA Compras | `/Guia Politica y QA Compras` |
| RFP Factory | `/RFP Factory` |
| Evaluador Propuestas | `/Evaluador Propuestas` |
| Informe Adjudicacion | `/Informe Adjudicacion` |
| Piloto Valor Tracker | `/Piloto Valor Tracker` |

### 3.3 Qué se sincroniza

Al completar la sincronización, se importarán automáticamente desde los archivos `.mcs.yml`:

- ✅ Instrucciones del agente (system prompt)
- ✅ Topics y triggers
- ✅ Configuración de knowledge sources (URLs a actualizar en el paso 4)
- ✅ Settings del agente (idioma, comportamiento, etc.)
- ✅ Acciones y conectores configurados

> 💡 **Tip:** Después de la primera sincronización, cualquier cambio que hagas en el repo y pushees a `main` se reflejará automáticamente en Copilot Studio.

---

## Paso 4: Configurar Knowledge Sources

Después de la sincronización, los agentes tendrán knowledge sources configuradas, pero las **URLs de SharePoint apuntarán a valores de plantilla**. Necesitas actualizarlas para que apunten a tu sitio real de SharePoint.

### 4.1 Actualizar URLs por agente

Para cada agente que use knowledge sources:

1. Abre el agente en Copilot Studio.
2. Ve a **Conocimiento** (o **Knowledge**).
3. Para cada knowledge source listada:
   - Haz clic en **Editar**.
   - Reemplaza la URL de SharePoint con la URL real de tu sitio (la que anotaste en el [Paso 1](#paso-1-preparar-sharepoint)).
   - Guarda los cambios.

### 4.2 Knowledge sources por agente

| Agente | Documentos que necesita |
|--------|------------------------|
| **Guia Politica y QA Compras** | Políticas de compras, procedimientos, normativa interna |
| **RFP Factory** | Plantillas de RFP/RFI/RFQ, ejemplos de licitaciones previas |
| **Evaluador Propuestas** | Matrices de evaluación, criterios de scoring, ejemplos |
| **Informe Adjudicacion** | Plantillas de informes de adjudicación, normativa |
| **Piloto Valor Tracker** | Métricas de referencia, KPIs del área de compras |
| **Orquestador Compras** | Puede no necesitar knowledge sources propias (delega a sub-agentes) |

### 4.3 Verificar acceso

Para cada knowledge source actualizada:

1. Haz clic en **"Probar"** o **"Test"** dentro de la configuración de knowledge.
2. Verifica que Copilot Studio pueda acceder y leer los documentos.
3. Si hay errores de acceso, revisa los permisos del sitio de SharePoint (ver [Troubleshooting](#troubleshooting)).

---

## Paso 5: Publicar en M365 Copilot

Una vez configurados y probados, publica cada agente para que esté disponible en M365 Copilot.

### 5.1 Procedimiento por agente

Para cada uno de los 6 agentes:

1. Abre el agente en Copilot Studio.
2. Haz clic en **"Publicar"** (en la barra superior).
3. Selecciona **"Microsoft 365 Copilot"** como canal de publicación.
4. Revisa el resumen de publicación y confirma.
5. Espera a que el estado cambie a **"Publicado"**.

### 5.2 Verificar disponibilidad

1. Abre **Microsoft 365 Copilot** (en Teams o en [m365.cloud.microsoft/copilot](https://m365.cloud.microsoft/copilot)).
2. En el chat de Copilot, busca el agente por nombre (ejemplo: `@Orquestador Compras`).
3. Verifica que aparece en la lista de agentes disponibles.

> ⚠️ **Nota:** La propagación puede tardar unos minutos después de publicar. Si no aparece inmediatamente, espera 5-10 minutos y vuelve a intentar.

### 5.3 Orden de publicación recomendado

Publica primero los **sub-agentes** y al final el **orquestador**, ya que el orquestador necesita que los sub-agentes estén disponibles para configurar el handoff:

1. Guia Politica y QA Compras
2. RFP Factory
3. Evaluador Propuestas
4. Informe Adjudicacion
5. Piloto Valor Tracker
6. **Orquestador Compras** (último)

---

## Paso 6: Configurar el Orquestador (handoff)

El agente **Orquestador Compras** actúa como punto de entrada único. Cuando detecta la intención del usuario, redirige (handoff) la conversación al sub-agente especializado.

### 6.1 Configurar acciones de handoff

1. Abre el agente **Orquestador Compras** en Copilot Studio.
2. Ve a **Topics** → revisa los topics de enrutamiento.
3. Para cada topic de redirección, configura la acción de **"Transferir a agente"** (o **"Transfer to agent"**):

| Intención del usuario | Sub-agente destino |
|----------------------|-------------------|
| Consultas sobre política de compras, normativa, preguntas frecuentes | **Guia Politica y QA Compras** |
| Crear RFP, RFI, RFQ, documento de licitación | **RFP Factory** |
| Evaluar propuestas de proveedores, comparar ofertas | **Evaluador Propuestas** |
| Generar informe de adjudicación | **Informe Adjudicacion** |
| Consultar métricas de piloto, seguimiento de valor | **Piloto Valor Tracker** |

4. En cada acción de transferencia, selecciona el sub-agente correspondiente de la lista de agentes publicados.
5. Guarda y publica de nuevo el orquestador.

### 6.2 Probar el enrutamiento

Prueba con preguntas representativas para cada sub-agente:

```
"¿Cuál es la política de compras para servicios tecnológicos?"
→ Debe redirigir a Guia Politica y QA Compras

"Necesito crear una RFP para un servicio de ciberseguridad"
→ Debe redirigir a RFP Factory

"Tengo 3 propuestas de proveedores, ¿puedes evaluarlas?"
→ Debe redirigir a Evaluador Propuestas

"Genera el informe de adjudicación para la licitación L-2024-089"
→ Debe redirigir a Informe Adjudicacion

"¿Cuál es el estado del piloto de automatización de compras?"
→ Debe redirigir a Piloto Valor Tracker
```

---

## Paso 7: Verificación

Antes de dar por completado el despliegue, realiza las siguientes verificaciones:

### 7.1 Test individual de cada agente

Para cada uno de los 6 agentes:

- [ ] El agente responde en español.
- [ ] Las instrucciones del sistema se cargaron correctamente desde Git.
- [ ] Los topics se activan con los triggers correctos.
- [ ] Las knowledge sources devuelven resultados relevantes.
- [ ] El agente no alucina información fuera de sus documentos fuente.

### 7.2 Test del orquestador

- [ ] El orquestador identifica correctamente la intención del usuario.
- [ ] La redirección (handoff) funciona para los 5 sub-agentes.
- [ ] No hay bucles de redirección.
- [ ] Si la consulta no encaja en ningún sub-agente, el orquestador responde con opciones disponibles.

### 7.3 Test end-to-end desde M365 Copilot

- [ ] Invocar `@Orquestador Compras` desde M365 Copilot.
- [ ] Hacer una consulta completa que involucre redirección a un sub-agente.
- [ ] Verificar que la respuesta final incluye información de los documentos de SharePoint.
- [ ] Probar con al menos un caso de uso por cada sub-agente.

### 7.4 Checklist final

- [ ] Los 6 agentes están publicados y visibles en M365 Copilot.
- [ ] Git Sync está activo para todos los agentes.
- [ ] Las knowledge sources apuntan a las URLs reales de SharePoint.
- [ ] Los permisos de SharePoint están correctamente configurados.
- [ ] El orquestador redirige correctamente a todos los sub-agentes.

---

## Troubleshooting

### Git Sync no funciona

| Problema | Solución |
|----------|----------|
| Error de autenticación con GitHub | Revoca y vuelve a autorizar la conexión GitHub en Copilot Studio. Verifica que tienes acceso al repo. |
| Los cambios en el repo no se reflejan | Verifica que estás pusheando a la branch `main`. Fuerza una sincronización manual desde Source Control. |
| Error "Invalid YAML" | Valida los archivos `.mcs.yml` con un linter YAML. Busca errores de indentación o caracteres especiales. |
| La carpeta raíz no se encuentra | Asegúrate de que el nombre de la carpeta coincide exactamente (incluyendo espacios y acentos). |

### Knowledge Sources no accesibles

| Problema | Solución |
|----------|----------|
| "Access denied" al probar knowledge source | Verifica que la cuenta de servicio de Copilot Studio tiene permisos de lectura en el sitio de SharePoint. |
| Knowledge source no devuelve resultados | Verifica que los documentos están en formato soportado (PDF, DOCX, XLSX, PPTX). Reindexea si es necesario. |
| Resultados irrelevantes o incompletos | Revisa que los documentos subidos son los correctos. Considera dividir documentos muy largos en secciones más pequeñas. |

### Topics y triggers

| Problema | Solución |
|----------|----------|
| Un topic no se activa | Revisa las frases de trigger en el archivo `.mcs.yml`. Añade más variaciones de frases si es necesario. |
| Conflicto entre topics (se activa el incorrecto) | Diferencia mejor las frases de trigger entre topics. Usa frases más específicas para cada uno. |
| El orquestador no redirige | Verifica que los sub-agentes están publicados y que las acciones de handoff apuntan al agente correcto. |

### Publicación en M365 Copilot

| Problema | Solución |
|----------|----------|
| El agente no aparece en M365 Copilot | Espera 10-15 minutos. Si persiste, verifica que el canal "Microsoft 365 Copilot" está habilitado en la publicación. |
| Error al publicar | Verifica que tienes la licencia M365 Copilot activa y permisos de administración en el environment. |
| El agente aparece pero no responde | Revisa que el agente no tiene errores en Copilot Studio (sección de errores/warnings). |

---

## Contacto y Soporte

- **Repositorio:** [aldogomezmsft/mutua-genai-procurement-suite](https://github.com/aldogomezmsft/mutua-genai-procurement-suite)
- **Environment ID:** `66f64437-fe4d-e304-979e-66a423822311`
- Para problemas con Copilot Studio, consulta la [documentación oficial](https://learn.microsoft.com/microsoft-copilot-studio/).
