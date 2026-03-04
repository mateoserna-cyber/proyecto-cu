# 🧠 Análisis de Lógica de Organización - Proyecto IA DATA INSIGHTS

> **Fecha de análisis:** 2026-03-03
> **Enfoque:** Arqueología informacional del pipeline de datos

---

## 2.1 Análisis de Nomenclatura

### Patrones de Nomenclatura Detectados

#### **Patrón Principal: ETL Pipeline Numérico**

```
[XX]. [CATEGORIA]
├── 00. Documentos HSS
├── 01. EXTRACT
├── 02. TRANSFORM
├── 03. UPDATE
├── 10. PBIX
└── 99. AUX
```

**Convención:** Numeración de dos dígitos con punto decimal
- **00:** Documentación base / Referencia
- **01:** Extracción de datos crudos
- **02:** Transformación con IA
- **03:** Actualización / Iteración
- **10:** Visualización (Power BI)
- **99:** Auxiliares / Soporte

**Inferencia:** El creador sigue una metodología de ingeniería de datos estructurada (ETL pipeline).

---

#### **Patrón de Archivos de Datos: Hazard-based**

```
d[n]_hazard_hazard_[tipo_riesgo]_IA.xlsx
│     │       │           │
│     │       │           └─ Sufijo IA (si fue procesado)
│     │       └───────────── Tipo específico de riesgo
│     └───────────────────── Entidad: hazard (peligro)
└───────────────────────────── Dataset ID (d1-d6)
```

**Estructura lógica:**
- **d1:** Hazards (peligros materiales) - 18 tipos
- **d2:** Hazards - Levanta la Mano (programa de seguridad)
- **d3:** Near Miss (casi accidentes) - con datos
- **d4:** Near Miss - VACIO (pendientes de clasificar)
- **d5:** Actual (datos actuales/activos)
- **d6:** Actual - VACIO (pendientes)

**Inferencia:** Sistema de clasificación por tipo de evento de seguridad, con datasets separados para datos completos vs. pendientes de clasificación.

---

#### **Patrón de Prompts: Instrucciones por Tipo**

```
d[n]_prompt_[tipo].docx
│          │
│          └─ Especificidad del riesgo/tipo
└──────────── Dataset al que aplica
```

**Convención:** Un prompt por cada tipo de riesgo/evento
- Total: 28 prompts especializados
- Todos en formato .docx
- Ubicados en: `01. EXTRACT/01. EMS/prompts/`

**Inferencia:** Cada tipo de riesgo tiene instrucciones específicas de procesamiento con IA, lo que sugiere que el modelo de IA se especializa por tipo de riesgo.

---

#### **Patrón de Naming en PDFs: RM (Risk Manual)**

```
RM - [Tipo de Riesgo].pdf
│
└─ Prefijo consistente para manuales de riesgo
```

**Convención:**
- 15 PDFs con prefijo "RM -"
- 1 Manual general (Manual Inventario de Riesgos Lifeon.pdf)
- 1 Estándar (Estandar Seguridad del Proceso.pdf)

**Inferencia:** Los PDFs son documentos de referencia/estándar para cada tipo de riesgo, usados como knowledge base para el procesamiento con IA.

---

### Análisis de Uso de Idioma

**Idioma dominante:** Español
- Nombres de archivos: 100% español (excepto códigos técnicos)
- Estructura de carpetas: Español
- Términos técnicos: Mezcla español/inglés
  - "hazard", "near miss", "data", "update", "extract"

**Convención de términos:**
- **Hazard:** Peligro material
- **Near Miss:** Casi accidente
- **Actual:** Datos actuales/vigentes
- **VACIO:** Sin clasificar o pendiente
- **IA:** Inteligencia Artificial (sufijo)

---

### Análisis de Fechas en Nombres

**Formato detectado:** `YYYYMMDD` o `YYYYMM`

| Archivo | Formato | Interpretación |
|---------|---------|----------------|
| 20260302_FY2026_AFO_EMS.xlsx | YYYYMMDD | 2 de marzo 2026 |
| 202603_ACN_ESC_ACTFLP.xlsx | YYYYMM | Marzo 2026 |
| 202603_CTP_ESC_ACTFLP.xlsx | YYYYMM | Marzo 2026 |
| 202603_OPS_ESC_ACTFLP.xlsx | YYYYMM | Marzo 2026 |
| 202603_OVCC_ESC_ACTFLP.xlsx | YYYYMM | Marzo 2026 |

**Inferencia:**
- El proyecto está activo en **FY2026** (año fiscal 2026)
- Los archivos del "Proyecto Business Insight IA" son más recientes
- Formato ISO 8601 simplificado (YYYYMM)

---

### Análisis de Versiones

**Patrón de versiones detectado:**

```
[d]_[tipo]_[nombre].xlsx          ← Versión original (EXTRACT)
[d]_[tipo]_[nombre]_IA.xlsx       ← Versión procesada con IA (TRANSFORM)
```

**Estructura de versiones:**

| Carpeta | Rol | Descripción |
|---------|-----|-------------|
| 01. EXTRACT | v0 | Datos crudos sin procesar |
| 02. TRANSFORM | v1 | Primera versión procesada con IA |
| 03. UPDATE | v2 | Segunda iteración con actualizaciones |

**Inferencia:** Pipeline iterativo donde:
1. Se extraen datos crudos
2. Se procesan con IA
3. Se actualizan/mejoran los resultados

---

### Duplicados y Variaciones

**Archivos con mismo contenido en diferentes ubicaciones:**

| Nombre | Ubicaciones | Inferencia |
|--------|-------------|------------|
| d1_hazard_hazard_*.xlsx | EXTRACT/d1 + UPDATE | Pipeline: crudo → procesado |
| d1_hazard_hazard_*_IA.xlsx | TRANSFORM/d1 + UPDATE | Pipeline: procesado → actualizado |

**No se detectaron duplicados reales** - Todos los archivos con nombres similares son versiones diferentes en el pipeline.

---

## 2.2 Análisis de Estructura de Carpetas

### Tipo de Organización

**Clasificación:** **Híbrida - Funcional + Temporal + Por Proyecto**

```
Nivel 1: Funcional (ETL stages)
├── 00. Documentos HSS (Documentación)
├── 01. EXTRACT (Extracción)
├── 02. TRANSFORM (Transformación)
├── 03. UPDATE (Actualización)
├── 10. PBIX (Visualización)
└── 99. AUX (Auxiliares)

Nivel 2: Por Fuente de Datos
├── 01. EMS (Sistema EMS)
└── 02. FLEX (Sistema FLEX)

Nivel 3: Por Dataset (d1-d6)
└── d1, d2, d3, d4, d5, d6

Nivel 4: Por Tipo de Riesgo
└── hazard_[tipo_riesgo]
```

---

### Profundidad de la Estructura

**Máxima profundidad:** 5 niveles

```
IA DATA INSIGHTS/                    (Nivel 1)
└── 01. EXTRACT/                     (Nivel 2)
    └── 01. EMS/                     (Nivel 3)
        └── prompts/                 (Nivel 4)
            └── d1/                  (Nivel 5)
                └── [archivos]       (Archivos)
```

**Profundidad promedio:** 3-4 niveles

---

### Carpetas Vacías

**No se detectaron carpetas completamente vacías.**

Todas las carpetas contienen al menos un archivo, lo que indica un proyecto activo y en uso.

---

### Lógica de Progresión

**Flujo de trabajo detectado:**

```
[00. Docs] ──┐
             │
             ├──> [01. EXTRACT] ──> [02. TRANSFORM] ──> [03. UPDATE]
             │         │                    │                    │
             │         └── Datos crudos     └── + IA            └── Refinamiento
             │
             └──> [10. PBIX] <─────────────────────────────────────┘
                          │
                          └── Dashboards
```

**Inferencia:** Pipeline de datos clásico de ingeniería de datos:
1. **Documentación** como base de conocimiento
2. **Extract:** Obtener datos crudos de sistemas fuente (EMS, FLEX)
3. **Transform:** Procesar con IA usando prompts especializados
4. **Update:** Refinar y actualizar resultados
5. **PBIX:** Visualizar en dashboards

---

### Estilo de Organización

**Evaluación:** **Metódico y Sistemático**

**Indicadores de organización metódica:**
1. ✅ Numeración consistente (00, 01, 02, 03, 10, 99)
2. ✅ Nomenclatura estandarizada (d[n]_hazard_hazard_*)
3. ✅ Separación clara de fases ETL
4. ✅ Uso de sufijos consistentes (_IA para procesados)
5. ✅ Documentación de referencia organizada
6. ✅ Prompts especializados por tipo de riesgo
7. ✅ Estructura reproducible y escalable

**Indicadores de improvisación:**
1. ⚠️ Un archivo con nombre aleatorio (34d08def-06d2-4ff2-9d90-6dd472532192.pdf)
2. ⚠️ Algunas inconsistencias menores (espacio vs guión bajo en nombres)

**Conclusión:** El creador es una persona **metódica con formación en ingeniería de datos o ciencia de datos**, que siguió buenas prácticas de organización de proyectos de ML/data science.

---

## 2.3 Análisis de Metadatos Temporales

### Línea Temporal Estimada

**Nota:** Los metadatos exactos de creación/modificación no están disponibles en el inventario inicial. Esta línea temporal se basa en nombres de archivos y estructura.

| Fecha Estimada | ID Archivo | Nombre | Tipo | Evento/Acción Inferida |
|---------------|------------|--------|------|----------------------|
| Pre-2026 | PDF-001 | Manual Inventario de Riesgos Lifeon.pdf | PDF | Creación de documentación base de riesgos |
| Pre-2026 | PDF-003 a PDF-016 | RM - *.pdf | PDF | Creación de manuales por tipo de riesgo |
| Pre-2026 | PPT-001, PPT-002 | Riesgos *.pptx | PPT | Consolidación de riesgos en presentaciones |
| 2026-Q1 | XLS-001 a XLS-027 | d*_*.xlsx | Excel | Extracción inicial de datos EMS/FLEX |
| 2026-Q1 | DOC-003 a DOC-028 | *_prompt_*.docx | Word | Diseño de prompts especializados por riesgo |
| 2026-Q1 | XLS-029 a XLS-052 | *_IA.xlsx | Excel | Primera iteración de procesamiento con IA |
| 2026-03-02 | XLS-096 | 20260302_FY2026_AFO_EMS.xlsx | Excel | Evento específico AFO EMS en FY2026 |
| 2026-03 | XLS-097 a XLS-100 | 202603_*.xlsx | Excel | Datos FLP (FLP = ¿Flight Plan? ¿Floor Plan?) de marzo 2026 |
| 2026-Q1 | PBI-001 a PBI-004 | *.pbix | Power BI | Creación de dashboards de visualización |
| 2026-Q1 | XLS-053 a XLS-086 | UPDATE/*.xlsx | Excel | Segunda iteración con actualizaciones |

---

### Período del Proyecto

**Inicio estimado:** Finales 2025 o principios 2026
**Estado actual:** Activo (FY2026, datos de marzo 2026)
**Duración hasta ahora:** ~3-6 meses

---

## 2.4 Hipótesis de Intención

### Propósito de la Carpeta Drive

**Propósito principal:** **Pipeline de automatización de análisis de incidentes de seguridad minera usando IA**

**Objetivos específicos:**
1. Centralizar documentación de riesgos materiales (18 tipos)
2. Extraer datos de incidentes de sistemas EMS y FLEX
3. Procesar incidentes con IA para análisis automatizado
4. Generar insights de seguridad para prevención
5. Visualizar tendencias y patrones en Power BI

---

### Número de Personas Involucradas

**Estimación:** **2-3 personas**

**Evidencia:**
1. **Estructura consistente** → Una persona principal con visión clara
2. **Nomenclatura uniforme** → Un "arquitecto" del proyecto
3. **Prompts especializados** → Posiblemente un especialista en IA/ML
4. **Documentación de riesgos** → Probablemente de HSS (Health & Safety System)
5. **Datos de eventos** → Operaciones mineras activas

**Roles inferidos:**
- **Data Scientist/ML Engineer:** Diseño del pipeline y prompts
- **HSS Specialist:** Documentación de riesgos y validación
- **Operations:** Provisión de datos de EMS/FLEX

---

### Construcción del Proyecto

**Evaluación:** **Crecimiento orgánico pero planificado**

**Fases detectadas:**

1. **Fase 1: Fundamentación (Pre-2026)**
   - Creación de documentación de riesgos
   - Definición de tipos de riesgos (18 categorías)
   - Establecimiento de estándares

2. **Fase 2: Infraestructura (2026-Q1 inicio)**
   - Diseño del pipeline ETL
   - Creación de estructura de carpetas
   - Extracción inicial de datos

3. **Fase 3: Implementación IA (2026-Q1 medio)**
   - Diseño de prompts especializados
   - Primera iteración de procesamiento (TRANSFORM)
   - Validación de resultados

4. **Fase 4: Refinamiento (2026-Q1 actual)**
   - Actualización de datasets (UPDATE)
   - Creación de dashboards
   - Integración con Proyecto Business Insight

---

### Arco Narrativo del Proyecto

**Problema identificado:**
- Análisis manual de incidentes de seguridad minera es lento e inconsistente
- 18 tipos de riesgos materiales con características únicas
- Necesidad de escalar análisis de seguridad

**Solución propuesta:**
- Pipeline automatizado con IA para análisis de incidentes
- Prompts especializados por tipo de riesgo
- Dashboards para monitoreo de tendencias

**Evolución:**
1. Documentación exhaustiva de riesgos → Base de conocimiento
2. Extracción de datos históricos → Materia prima
3. Procesamiento con IA → Automatización
4. Visualización → Accionabilidad

**Estado actual:**
- Pipeline operativo con 2 iteraciones completas
- Integración con Business Insights
- Generación de dashboards activos

**Próximos pasos inferidos:**
- Refinamiento continuo de prompts
- Ampliación a más tipos de riesgos
- Posible integración con sistemas en tiempo real

---

## 2.5 Análisis de Herramientas y Tecnologías

### Herramientas Detectadas

| Herramienta | Uso | Archivos |
|-------------|-----|----------|
| Microsoft Excel | Almacenamiento de datos | 109 archivos .xlsx |
| Microsoft Word | Prompts/documentación | 23 archivos .docx |
| Microsoft PowerPoint | Presentaciones | 2 archivos .pptx |
| Power BI | Visualización | 4 archivos .pbix |
| PDF | Documentación de referencia | 18 archivos .pdf |
| JSON | Configuración | 1 archivo .json |

### Inferencia sobre Stack Tecnológico

**Data Storage:** Excel (formato estándar de minería)
**ETL Pipeline:** Organización manual (no se detectó código Python/dbt)
**AI/ML:** Prompts para modelo de IA (probablemente GPT-4 o similar)
**Visualization:** Power BI (estándar corporativo)
**Integration:** JSON para configuración de BHP

**Posible arquitectura:**
```
[EMS/FLEX Systems] → [Excel exports] → [IA Processing] → [Power BI]
                          ↑                    ↑
                    [Prompts .docx]    [Knowledge Base PDFs]
```

---

## 2.6 Conexiones con Proyecto Business Insight IA

### Relación entre Proyectos

**Proyecto Business Insight IA** parece ser una extensión o caso específico del proyecto principal.

**Evidencia:**
1. Mismo nombre de dashboard (HSS AI-Driven Safety Insights)
2. Datos de FY2026 (mismo período)
3. Estructura FLP (FLP = ¿Field Level Planning?)
4. Menor cantidad de archivos (7 vs 144)

**Hipótesis:**
- **IA DATA INSIGHTS:** Proyecto principal de I+D
- **Proyecto Business Insight IA:** Implementación específica o presentación a stakeholders

---

## 2.7 Patrones de Naming - Tipos de Riesgos

### Mapeo de Nomenclatura de Riesgos

| Código en Excel | Nombre en PDF | Categoría |
|-----------------|---------------|-----------|
| accidenteespconfinado | Accidente en Espacio Confinado | Espacial |
| accidentefallaterrenomina | Accidente por Falla Terreno | Geotécnico |
| accidenteinmersion | Accidente por Inmersión | Ambiental |
| accidentemanizaje | Accidente en Maniobras de Izaje | Operacional |
| accidenteruta | Accidente en Ruta | Transporte |
| atrapaaplasta | Atrapamiento Aplastamiento | Mecánico |
| caidaobjetos | Caída de Objetos | Gravedad |
| caidapersonaaltura | Caída Persona de Altura | Gravedad |
| choquecolvolcareaindustrial | Choque Colisión Volcamiento Áreas Industriales | Vehicular |
| choquecolvolcmina | Choque Colisión Volcamiento Mina Pila Botadero y Stock | Vehicular |
| contactoenergiaelectrica | Contacto con Energía Eléctrica | Eléctrico |
| contactosustpeligrosas | Contacto con Sustancias Peligrosas | Químico |
| impactopersonacamautonomo | Impacto Persona Equipo Móvil Vehículo | Autónomo |
| impactopersonaequipomovil | Impacto Persona Equipo Móvil Vehículo | Vehicular |
| incendiocampbodegas | Incendio Equipos Mina | Fuego |
| incendioequiposmina | Incendio Equipos Mina | Fuego |
| liberaciondescenergia | Liberación Descontrolada de Energia | Energía |
| OTROS | - | Sin clasificar |
| VACIO | - | Sin datos |

**Observación:** Nomenclatura abreviada pero consistente entre Excel y PDFs.

---

## 2.8 Conclusiones del Análisis de Organización

### Perfil del Creador

**Profesión:** Data Scientist / ML Engineer con experiencia en minería
**Nivel de expertise:** Senior (estructuras profesionales y metodología clara)
**Estilo de trabajo:** Metódico, sistemático, orientado a procesos
**Conocimiento del dominio:** Alto (terminología HSS, riesgos mineros, estándares)

### Calidad de la Organización

**Calificación:** ⭐⭐⭐⭐⭐ (5/5)

**Fortalezas:**
- ✅ Estructura ETL clara y profesional
- ✅ Nomenclatura consistente y descriptiva
- ✅ Separación de versiones y iteraciones
- ✅ Documentación de referencia completa
- ✅ Prompts especializados por tipo de riesgo
- ✅ Pipeline reproducible y escalable

**Áreas de mejora menores:**
- ⚠️ Un archivo con nombre aleatorio (posible descarga temporal)
- ⚠️ Podría beneficiarse de README en cada carpeta
- ⚠️ Falta documentación del proceso ETL

### Valor del Proyecto

**Evaluación:** **Alto valor estratégico**

**Justificación:**
1. Automatización de análisis de seguridad crítica
2. Escalabilidad a múltiples tipos de riesgos
3. Integración de IA con conocimiento experto
4. Visualización para toma de decisiones
5. Base sólida para futuras mejoras

---

**FIN DEL ANÁLISIS DE ORGANIZACIÓN**
