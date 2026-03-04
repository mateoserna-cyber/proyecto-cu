# 🔗 Patrones Transversales - Proyecto IA DATA INSIGHTS

> **Generado:** 2026-03-03
> **Enfoque:** Conexiones y relaciones entre documentos

---

## 4.1 Mapa de Relaciones Entre Documentos

### **Flujo Principal de Datos**

```
┌─────────────────────────────────────────────────────────────────┐
│                     KNOWLEDGE BASE (00. Docs)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ PDF-001      │  │ PDF-003-016  │  │ PPT-001-002  │         │
│  │ Manual       │  │ Riesgos RM   │  │ Consolidados │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Referencia teórica
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                        EXTRACT (01. Datos)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ XLS-001-019  │  │ XLS-020-025  │  │ XLS-026-027  │         │
│  │ d1 Hazards   │  │ d2-d6 Datos  │  │ FLEX/OVCC    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Datos crudos
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                    PROMPTS (01. EMS/prompts)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ DOC-022      │  │ DOC-003-021  │  │ DOC-023-028  │         │
│  │ Prompt       │  │ d1 Prompts   │  │ d2-d6 Prompts│         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Instrucciones IA
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                      TRANSFORM (02. _IA)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ XLS-029-047  │  │ XLS-048-052  │  │              │         │
│  │ d1 Hazards   │  │ d2-d6 Datos  │  │  Versión 1   │         │
│  │ _IA          │  │ _IA          │  │  Procesada   │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Refinamiento
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                        UPDATE (03. v2)                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ XLS-053-069  │  │ XLS-070-086  │  │              │         │
│  │ Originales   │  │ _IA Refinados│  │  Versión 2   │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Datos procesados
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                      VISUALIZATION (10. PBIX)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ PBI-001      │  │ PBI-002      │  │ PBI-003      │         │
│  │ AI Insights  │  │ Data Insights│  │ OVCC         │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            │ Presentación
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│                 BUSINESS INSIGHT (Proyecto)                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ PBI-004      │  │ PDF-018      │  │ XLS-096-100  │         │
│  │ Dashboard    │  │ Presentación │  │ Datos FLP    │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

---

### **Cadenas de Versiones**

#### **Cadena Tipo 1: d1 Hazard - Atrapamiento/Aplastamiento**

```
EXTRACT/d1/d1_hazard_hazard_atrapaaplasta.xlsx (v0)
    ↓ [Prompt: d1_prompt_atrapamientoaplastamiento.docx]
    ↓ [Procesamiento IA]
TRANSFORM/d1/d1_hazard_hazard_atrapaaplasta_IA.xlsx (v1)
    ↓ [Refinamiento]
UPDATE/d1_hazard_hazard_atrapaaplasta.xlsx (v2a)
UPDATE/d1_hazard_hazard_atrapaaplasta_IA.xlsx (v2b)
```

**Relación con documentación:**
- Conoce: PDF-007 (RM - Atrapamiento Aplastamiento.pdf)

---

#### **Cadena Tipo 2: d1 Hazard - Caída de Persona de Altura**

```
EXTRACT/d1/d1_hazard_hazard_caidapersonaaltura.xlsx (v0)
    ↓ [Prompt: d1_prompt_caidapersonaaltura.docx]
    ↓ [Procesamiento IA]
TRANSFORM/d1/d1_hazard_hazard_caidapersonaaltura_IA.xlsx (v1)
    ↓ [Refinamiento]
UPDATE/d1_hazard_hazard_caidapersonaaltura.xlsx (v2a)
UPDATE/d1_hazard_hazard_caidapersonaaltura_IA.xlsx (v2b)
```

**Relación con documentación:**
- Conoce: PDF-008 (RM - Caida Persona de Altura.pdf)

---

#### **Cadena Tipo 3: d1 Hazard - Choque/Colisión/Volcamiento Mina**

```
EXTRACT/d1/d1_hazard_hazard_choquecolvolcmina.xlsx (v0)
    ↓ [Prompt: d1_prompt_choquecolvolmina.docx]
    ↓ [Procesamiento IA]
TRANSFORM/d1/d1_hazard_hazard_choquecolvolcmina_IA.xlsx (v1)
    ↓ [Refinamiento]
UPDATE/d1_hazard_hazard_choquecolvolcmina.xlsx (v2a)
UPDATE/d1_hazard_hazard_choquecolvolcmina_IA.xlsx (v2b)
```

**Relación con documentación:**
- Conoce: PDF-011 (RM - Choque Colision Volcamiento Mina Pila Botadero y Stock.pdf)

---

**Patrón repetido para los 18 tipos de riesgos de d1**

---

#### **Cadena Tipo 4: d2 Hazard - Levanta la Mano**

```
EXTRACT/d2/d2_hazard_levantamano.xlsx (v0)
    ↓ [Prompt: d2_prompt_LevantaLaMano.docx]
    ↓ [Procesamiento IA]
TRANSFORM/d2/d2_hazard_levantamano_IA.xlsx (v1)
```

**Nota:** No tiene versión en UPDATE (posiblemente pendiente)

---

#### **Cadena Tipo 5: d3 Near Miss**

```
EXTRACT/d3/d3_nearmiss_nearmiss.xlsx (v0)
    ↓ [Prompt: d3_prompt_NearMiss.docx]
    ↓ [Procesamiento IA]
TRANSFORM/d3_d4/d3_nearmiss_nearmiss_IA.xlsx (v1)
```

---

#### **Cadena Tipo 6: d4 Near Miss Vacío**

```
EXTRACT/d4/d4_nearmiss_VACIO.xlsx (v0)
    ↓ [Prompt: d4_prompt_NearMiss.docx]
    ↓ [Procesamiento IA]
TRANSFORM/d3_d4/d4_nearmiss_VACIO_IA.xlsx (v1)
```

---

#### **Cadena Tipo 7: d5 Actual**

```
EXTRACT/d5/d5_actual_actual.xlsx (v0)
    ↓ [Prompt: d5_prompt_Actual.docx]
    ↓ [Procesamiento IA]
TRANSFORM/d5/d5_actual_actual_IA.xlsx (v1)
```

---

#### **Cadena Tipo 8: d6 Actual Vacío**

```
EXTRACT/d6/d6_actual_VACIO.xlsx (v0)
    ↓ [Prompt: d6_prompt_ActualMC.docx]
    ↓ [Procesamiento IA]
TRANSFORM/d6/d6_actual_VACIO_IA.xlsx (v1)
```

---

#### **Cadena Tipo 9: FLEX/OVCC**

```
EXTRACT/02. FLEX/flex_ovcc.xlsx (v0)
    ↓ [Prompt: flex_prompt_ovcc.docx]
    ↓ [Procesamiento IA]
(Sin archivo _IA en TRANSFORM - posiblemente procesamiento directo)
```

**Relación con visualización:**
- Alimenta: PBI-003 (PBI OVCC.pbix)
- Alimenta: XLS-094 (data_ovcc.xlsx en raíz)

---

### **Clusters Temáticos**

#### **Cluster 1: Riesgos de Gravedad**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| PDF-008 (Caída altura) | XLS-010, XLS-038, XLS-060, XLS-077 | DOC-012 | PBI-001, PBI-002 |
| PDF-009 (Caída objetos) | XLS-009, XLS-037, XLS-059, XLS-076 | DOC-011 | PBI-001, PBI-002 |

**Conexión:** Ambos tratan riesgos por gravedad, análisis similar

---

#### **Cluster 2: Riesgos Vehiculares**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| PDF-011 (Choque mina) | XLS-012, XLS-040, XLS-062, XLS-079 | DOC-014 | PBI-001, PBI-002 |
| PDF-010 (Choque área industrial) | XLS-011, XLS-039, XLS-061, XLS-078 | DOC-013 | PBI-001, PBI-002 |
| PDF-013 (Impacto equipo móvil) | XLS-016, XLS-044, XLS-066, XLS-083 | DOC-018 | PBI-001, PBI-002 |

**Conexión:** Riesgos de vehículos y equipos móviles, posiblemente análisis de patrones de conducción

---

#### **Cluster 3: Riesgos Autónomos**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| (Sin PDF específico) | XLS-015, XLS-043, XLS-065, XLS-082 | DOC-017 | PBI-001, PBI-002 |

**Conexión:** Camiones autónomos - categoría especial de la minería moderna

---

#### **Cluster 4: Riesgos de Energía**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| PDF-012 (Energía eléctrica) | XLS-013, XLS-041, XLS-063, XLS-080 | DOC-015 | PBI-001, PBI-002 |
| PDF-016 (Liberación energía) | XLS-019, XLS-047, XLS-069, XLS-086 | DOC-021 | PBI-001, PBI-002 |

**Conexión:** Riesgos energéticos, posiblemente análisis de protocolos de bloqueo

---

#### **Cluster 5: Riesgos de Fuego**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| PDF-015 (Incendio equipos) | XLS-018, XLS-046, XLS-068, XLS-085 | DOC-020 | PBI-001, PBI-002 |
| (Sin PDF específico) | XLS-017, XLS-045, XLS-067, XLS-084 | DOC-019 | PBI-001, PBI-002 |

**Conexión:** Incendios en diferentes contextos (equipos vs campo/bodegas)

---

#### **Cluster 6: Riesgos Mecánicos**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| PDF-007 (Atrapamiento) | XLS-008, XLS-036, XLS-058, XLS-075 | DOC-010 | PBI-001, PBI-002 |

**Conexión:** Riesgos de maquinaria y equipos

---

#### **Cluster 7: Riesgos Operacionales**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| PDF-003 (Espacio confinado) | XLS-003, XLS-031 | DOC-005 | PBI-001, PBI-002 |
| PDF-004 (Maniobras izaje) | XLS-006, XLS-034, XLS-056, XLS-073 | DOC-008 | PBI-001, PBI-002 |
| PDF-005 (Accidente ruta) | XLS-007, XLS-035, XLS-057, XLS-074 | DOC-009 | PBI-001, PBI-002 |
| PDF-006 (Falla terreno) | XLS-004, XLS-032 | DOC-006 | PBI-001, PBI-002 |
| (Sin PDF específico) | XLS-005, XLS-033, XLS-055, XLS-072 | DOC-007 | PBI-001, PBI-002 |

**Conexión:** Diversos riesgos operacionales específicos

---

#### **Cluster 8: Riesgos Químicos**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| (Sin PDF específico) | XLS-014, XLS-042, XLS-064, XLS-081 | DOC-016 | PBI-001, PBI-002 |

**Conexión:** Sustancias peligrosas

---

#### **Cluster 9: Datos Sin Clasificar**

| Documentos | Datos | Prompts | Dashboards |
|------------|-------|---------|------------|
| - | XLS-001, XLS-029, XLS-053, XLS-070 | DOC-003 | PBI-001, PBI-002 |
| - | XLS-002, XLS-030, XLS-054, XLS-071 | DOC-004 | PBI-001, PBI-002 |

**Conexión:** OTROS y VACIO - datos pendientes de clasificación

---

### **Documentos Ancla (Más Referenciados)**

#### **Ancla 1: Manual Inventario de Riesgos Lifeon.pdf (PDF-001)**

**Referenciado por:**
- Todos los análisis de d1 (18 tipos de riesgos)
- Todos los prompts de d1 (19 prompts)
- Dashboards PBI-001 y PBI-002

**Función:** Base teórica y metodológica para todo el pipeline

---

#### **Ancla 2: d1_prompt.docx (DOC-022)**

**Referenciado por:**
- Todos los prompts especializados de d1
- Procesamiento de todos los hazards de d1

**Función:** Instrucción maestra para el modelo de IA

---

#### **Ancla 3: riesgos_español.xlsx (XLS-092)**

**Referenciado por:**
- Procesamiento con IA (knowledge base)
- Dashboards (datos de clasificación)
- Análisis de riesgos

**Función:** Catálogo maestro de riesgos para clasificación

---

#### **Ancla 4: question_español.xlsx (XLS-091)**

**Referenciado por:**
- Procesamiento con IA (preguntas de análisis)
- Prompts de IA

**Función:** Preguntas estándar para análisis automatizado

---

#### **Ancla 5: MD_Auxiliares.xlsx (XLS-087)**

**Referenciado por:**
- PBI-001 (HSS AI-Driven Safety Insights)
- PBI-002 (HSS Data AI Insights)
- PBI-003 (PBI OVCC)

**Función:** Datos auxiliares para todos los dashboards

---

### **Archivos Huérfanos (Sin Conexiones Claras)**

| Archivo | ID | Razón de Aislamiento |
|---------|-----|---------------------|
| 34d08def-06d2-4ff2-9d90-6dd472532192.pdf | PDF-017 | Nombre aleatorio, probablemente archivo temporal |
| d6/data.xlsx | XLS-025 | Nombre genérico, tamaño mínimo (352B) |
| Creacion Diccionario Prompt.xlsx | XLS-028 | Herramienta de desarrollo, no parte del pipeline |

---

## 4.2 Personas Clave Identificadas

### **Inferencia Basada en Estructura**

**Nota:** Sin acceso a metadatos internos de autor, las personas se infieren de la estructura y contenido.

| Rol | Responsabilidad | Evidencia | Frecuencia |
|-----|----------------|-----------|------------|
| **Data Scientist / ML Engineer** | Diseño del pipeline ETL y prompts de IA | Estructura profesional, prompts especializados, iteraciones de refinamiento | Alta - Todo el proyecto |
| **HSS Specialist** | Documentación de riesgos y validación de resultados | 18 manuales de riesgos, clasificación detallada, estándares | Alta - Fase documental y validación |
| **Operations / Mineros** | Provisión de datos de sistemas EMS y FLEX | Datos crudos de operaciones, eventos específicos (AFO, FLP) | Media - Fuentes de datos |
| **Business Analyst** | Dashboards y presentación a stakeholders | Proyecto Business Insight IA, dashboards Power BI, PDF de presentación | Media - Visualización |
| **IT / Systems** | Mantenimiento de sistemas EMS/FLEX | Configuración JSON (BHP), datos de sistemas | Baja - Soporte técnico |

---

### **Colaboración Inferida**

```
[HSS Specialist] → [Documentación de riesgos]
        ↓
[Data Scientist] → [Diseño de pipeline y prompts]
        ↓
[Operations] → [Provisión de datos EMS/FLEX]
        ↓
[Data Scientist] → [Procesamiento con IA]
        ↓
[HSS Specialist] → [Validación de resultados]
        ↓
[Business Analyst] → [Dashboards y presentación]
```

---

## 4.3 Temas Recurrentes

### **Top 10 Temas Transversales**

| # | Tema | Frecuencia | Documentos Relacionados |
|---|------|------------|------------------------|
| 1 | **Clasificación de riesgos** | Muy Alta | PDF-001, PPT-001, XLS-092, todos los prompts |
| 2 | **Procesamiento con IA** | Muy Alta | Todos los prompts, archivos _IA |
| 3 | **Incidentes de seguridad** | Muy Alta | Todos los archivos de datos d1 |
| 4 | **Análisis automatizado** | Alta | Prompts, question_español.xlsx |
| 5 | **Visualización de datos** | Alta | PBI-001, PBI-002, PBI-003, PBI-004 |
| 6 | **Prevención de riesgos** | Alta | PDFs de riesgos, dashboards |
| 7 | **Operaciones mineras** | Alta | Datos EMS, FLEX, OVCC |
| 8 | **Iteración y refinamiento** | Media | TRANSFORM → UPDATE |
| 9 | **Cumplimiento de estándares** | Media | PDF-002, PDF-001 |
| 10 | **Toma de decisiones** | Media | Dashboards, Business Insight |

---

### **Conceptos Clave por Categoría**

#### **Seguridad y Salud (HSS)**
- Hazard (peligro)
- Near Miss (casi accidente)
- Incidente
- Riesgo material
- Prevención
- Mitigación

#### **Tecnología de Datos**
- ETL Pipeline
- Extract / Transform / Update
- Procesamiento con IA
- Prompts especializados
- Automatización
- Iteración

#### **Minería**
- EMS (Environmental Management System)
- FLEX (sistema flexible)
- OVCC (indicador de operación)
- FLP (Flight Plan / Floor Plan)
- AFO (evento específico)
- Equipos móviles
- Camiones autónomos

#### **Análisis**
- Clasificación
- Categorización
- Tendencias
- Patrones
- Insights
- Dashboards

---

## 4.4 Cronología Narrativa

### **Historia del Proyecto**

```
📚 CAPÍTULO 1: LA BASE DE CONOCIMIENTO (Pre-2026)

[HSS Specialist] tenía un problema: 18 tipos de riesgos materiales en la 
operación minera, cada uno con características únicas, y la necesidad de 
analizar incidentes de manera consistente.

Solución: Crear una documentación exhaustiva.
- Manual Inventario de Riesgos Lifeon.pdf (base teórica)
- 15 manuales específicos por tipo de riesgo
- 2 presentaciones de consolidación
- 1 estándar de seguridad

Resultado: Knowledge base completa de 21 documentos.

---

🔧 CAPÍTULO 2: LA INFRAESTRUCTURA (Enero-Febrero 2026)

[Data Scientist] llegó con una visión: automatizar el análisis de incidentes 
usando IA.

Plan: Implementar un pipeline ETL profesional.
- Estructura de carpetas numerada (00, 01, 02, 03, 10, 99)
- Extracción de datos de sistemas EMS y FLEX
- Organización por datasets (d1-d6)

Resultado: 27 archivos de datos crudos listos para procesamiento.

---

🤖 CAPÍTULO 3: LA INTELIGENCIA ARTIFICIAL (Febrero 2026)

[Data Scientist] + [HSS Specialist] colaboraron para diseñar instrucciones 
especializadas para la IA.

Innovación: Prompts únicos por tipo de riesgo.
- 19 prompts para hazards de d1 (18 tipos + OTROS)
- Prompts para d2, d3, d4, d5, d6
- Prompt maestro en raíz
- Prompt para FLEX/OVCC

Resultado: 28 prompts especializados, cada uno optimizado para un tipo 
específico de análisis.

---

⚡ CAPÍTULO 4: LA PRIMERA TRANSFORMACIÓN (Febrero-Marzo 2026)

[Data Scientist] ejecutó el pipeline de IA por primera vez.

Proceso: Aplicar IA a datos crudos.
- Procesar 19 archivos de hazards con sus prompts
- Procesar d2, d3, d4, d5, d6
- Generar archivos _IA con análisis automatizado

Resultado: 24 archivos procesados en 02. TRANSFORM (versión 1).

---

🔄 CAPÍTULO 5: EL REFINAMIENTO (Marzo 2026)

[Data Scientist] + [HSS Specialist] revisaron los resultados y encontraron 
oportunidades de mejora.

Acción: Segunda iteración con refinamientos.
- Actualizar análisis de d1 (17 tipos principales)
- Generar versión mejorada en 03. UPDATE
- Corregir errores de primera iteración

Resultado: 34 archivos refinados (versión 2), mejor calidad de análisis.

---

📊 CAPÍTULO 6: LA VISUALIZACIÓN (Marzo 2026)

[Business Analyst] necesitaba presentar los insights a directivos.

Solución: Dashboards interactivos.
- HSS AI-Driven Safety Insights (insights de IA)
- HSS Data AI Insights (datos procesados)
- PBI OVCC (específico para OVCC)
- Datos auxiliares para visualización

Resultado: 3 dashboards Power BI operativos.

---

💼 CAPÍTULO 7: LA INTEGRACIÓN BUSINESS (Marzo 2026)

[Operations] necesitaba datos específicos para el FY2026.

Proyecto: Business Insight IA.
- Dashboard específico para stakeholders
- Presentación PDF ejecutiva
- Datos de FLP (Flight Plan) de marzo 2026
- Evento AFO EMS del 2 de marzo

Resultado: 7 archivos para presentación a directivos.

---

🔧 CAPÍTULO 8: EL SOPORTE CONTINUO (Marzo 2026 - Presente)

[Data Scientist] + [HSS Specialist] mantienen el sistema operativo.

Mantenimiento:
- Actualizar catálogo de riesgos (riesgos_español.xlsx)
- Actualizar preguntas de análisis (question_español.xlsx)
- Mantener base de datos EMS (riesgosems.xlsx)
- Gestionar códigos de colores
- Actualizar datos OVCC

Resultado: Sistema en producción continua, listo para siguientes iteraciones.

---

🔮 EPÍLOGO: EL FUTURO

El pipeline está listo para:
- Tercera iteración de refinamiento
- Expansión a más tipos de riesgos
- Integración con sistemas en tiempo real
- Machine Learning predictivo
- Alertas automáticas de seguridad

```

---

## 📊 Matriz de Conexiones

### **Conexiones Fuertes (Directas)**

| Origen | Destino | Tipo |
|--------|---------|------|
| PDF-001 | Todos los d1 hazards | Referencia teórica |
| DOC-022 | Todos los prompts d1 | Instrucción maestra |
| EXTRACT/*.xlsx | TRANSFORM/*_IA.xlsx | Procesamiento IA |
| TRANSFORM/*_IA.xlsx | UPDATE/*_IA.xlsx | Refinamiento |
| UPDATE/*_IA.xlsx | PBI-001, PBI-002 | Visualización |
| XLS-087 | Todos los PBIX | Datos auxiliares |

---

### **Conexiones Medias (Indirectas)**

| Origen | Destino | Tipo |
|--------|---------|------|
| PDF-003 a PDF-016 | d1 hazards específicos | Referencia especializada |
| XLS-092 | Procesamiento IA | Knowledge base |
| XLS-091 | Prompts de IA | Preguntas de análisis |
| PBI-001 | PBI-004 (Business) | Versión para stakeholders |

---

### **Conexiones Débiles (Contextuales)**

| Origen | Destino | Tipo |
|--------|---------|------|
| PDF-018 | Proyecto completo | Presentación |
| JSON-001 | Sistema BHP | Configuración |
| XLS-028 | Generación de prompts | Herramienta de desarrollo |

---

**FIN DE PATRONES TRANSVERSALES**
