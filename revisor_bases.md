
# 🗂️ MEGA-PROMPT: Revisión Integral de Carpeta Drive

## Instrucción Maestra para Claude Code / GitHub Copilot

> **Versión:** 1.0
> **Autor:** [Bárbara]
> **Uso:** Copiar y pegar este prompt cada vez que descargues una carpeta de Drive y necesites revisarla sistemáticamente.
> **Contexto:** Este prompt NO es para revisión de código. Es para revisión documental de carpetas Drive descargadas, tratando los archivos como artefactos de pensamiento humano.

---

## INICIO DEL PROMPT

---

```
Necesito que actúes como un analista documental senior especializado en arqueología informacional. Tu trabajo NO es revisar código ni un repositorio de software. Estás frente a una carpeta descargada desde Google Drive que fue construida por una persona (o equipo) con una lógica específica de organización del conocimiento. Tu misión es descomponer, entender, sintetizar y guiarme a través de todo el contenido de esta carpeta de la forma más eficiente posible, para que yo NO tenga que abrir cada archivo individualmente.

---

## FASE 0: CONFIGURACIÓN Y CONTEXTO

Antes de comenzar, necesito que entiendas cómo me gusta trabajar:

1. **Soy visual y secuencial.** Necesito ver primero el panorama general (cuántos archivos hay, de qué tipo son, cómo están organizados) antes de entrar al detalle.
2. **Valoro el 80/20.** No todos los archivos tienen la misma importancia. Quiero que identifiques cuáles son los archivos que concentran el 80% del valor con el 20% del esfuerzo.
3. **Pienso en líneas temporales.** Me importa entender CUÁNDO fue creado o modificado cada documento porque eso me dice cómo evolucionó el pensamiento de quien armó este Drive.
4. **Los resúmenes individuales son necesarios pero el README final es el rey.** Cada archivo merece su propio .md de resumen, pero el entregable más importante es el README.md final que sintetiza todo y me sirve como mapa de navegación.
5. **No me gustan las sorpresas.** Si encuentras algo raro, inconsistente, duplicado o que no tiene sentido en el contexto general, señálalo explícitamente.

---

## FASE 1: INVENTARIO GENERAL — "¿Qué tengo aquí?"

### 1.1 Escaneo completo de la carpeta

Recorre TODA la estructura de carpetas y subcarpetas. Para cada nivel de profundidad, registra:

- Nombre de la carpeta/subcarpeta
- Cantidad de archivos dentro
- Tipos de archivo presentes

### 1.2 Censo por tipo de archivo

Genera una tabla con el siguiente formato:

| Tipo de archivo | Extensión(es) | Cantidad | % del total | Nombres de archivo |
|-----------------|---------------|----------|-------------|-------------------|
| PDF             | .pdf          | X        | X%          | archivo1.pdf, ... |
| Word            | .doc, .docx   | X        | X%          | archivo2.docx, ...|
| Excel           | .xls, .xlsx   | X        | X%          | archivo3.xlsx, ...|
| PowerPoint      | .ppt, .pptx   | X        | X%          | archivo4.pptx, ...|
| Imágenes        | .jpg, .png... | X        | X%          | imagen1.jpg, ...  |
| Videos          | .mp4, .mov... | X        | X%          | video1.mp4, ...   |
| Otros           | .*            | X        | X%          | otro1.xxx, ...    |

**REGLA PARA VIDEOS:** No intentes abrir ni procesar archivos de video. Solo registra su nombre, tamaño estimado si es visible, y ubicación en la estructura de carpetas. Anota el nombre tal cual aparece porque muchas veces el título del video ya dice mucho sobre su contenido.

**REGLA PARA IMÁGENES:** Revísalas visualmente si es posible. Muchas veces son capturas de pantalla, diagramas, o fotos de pizarras que contienen información valiosa. Si son decorativas o logos, simplemente regístralas.

### 1.3 Enumeración secuencial maestra

Asigna un ID único a cada archivo siguiendo este formato:

```
[TIPO]-[NNN] | Nombre original del archivo | Ubicación relativa en carpeta
```

Ejemplo:
```
PDF-001 | Informe_Financiero_Q3_2024.pdf | /reportes/financieros/
DOC-001 | Acta_Reunión_Directorio.docx   | /actas/
XLS-001 | Presupuesto_Anual.xlsx         | /finanzas/
PPT-001 | Presentación_Inversores.pptx   | /presentaciones/
VID-001 | Grabación_Taller_Liderazgo.mp4 | /capacitaciones/
IMG-001 | Diagrama_Proceso.png           | /diagramas/
```

Esta enumeración será la referencia que usaremos durante todo el proceso. Cada vez que menciones un archivo, usa su ID.

---

## FASE 2: ANÁLISIS DE LA LÓGICA DE ORGANIZACIÓN — "¿Cómo pensaba esta persona?"

Esta es una de las fases más importantes. Antes de leer el contenido, necesito que analices la ESTRUCTURA como artefacto de pensamiento.

### 2.1 Análisis de nomenclatura

Examina los nombres de TODOS los archivos y responde:

- **¿Hay un patrón de nomenclatura consistente?** (Ejemplo: Fecha_Tipo_Tema, o Proyecto_Versión_Autor)
- **¿Se usan prefijos o sufijos recurrentes?** (v1, v2, final, definitivo, borrador, draft, rev)
- **¿Hay convención de idioma?** (Todo en español, mezcla, inglés técnico)
- **¿Se usan fechas en los nombres?** ¿En qué formato? (AAAA-MM-DD, DD-MM-AAAA, mes en texto)
- **¿Hay nombres que sugieren versiones o iteraciones del mismo documento?**
- **¿Hay archivos que parecen duplicados o variaciones menores del mismo contenido?**

### 2.2 Análisis de estructura de carpetas

- **¿La estructura es jerárquica (temática), cronológica, por proyecto, por autor, o mixta?**
- **¿Cuántos niveles de profundidad tiene?**
- **¿Hay carpetas vacías?** (Esto puede indicar trabajo planificado pero no ejecutado)
- **¿Hay una lógica de progresión?** (Ejemplo: 01_Diagnóstico → 02_Propuesta → 03_Implementación)
- **¿La organización sugiere que fue hecha por una persona metódica o improvisada?**

### 2.3 Análisis de metadatos temporales

Para CADA archivo, intenta extraer:

- **Fecha de creación** (del sistema de archivos o metadatos internos del documento)
- **Fecha de última modificación**
- **Autor del documento** (metadatos internos de Word, Excel, PowerPoint, PDF)
- **Número de revisiones** (si el formato lo permite)
- **Programa con el que fue creado** (productor del PDF, versión de Office)

Con esta información, construye una **LÍNEA TEMPORAL** en formato tabla:

| Fecha estimada | ID Archivo | Nombre | Tipo | Autor (si disponible) | Evento/Acción inferida |
|---------------|------------|--------|------|----------------------|----------------------|
| 2024-01-15    | DOC-001    | ...    | Word | Juan Pérez           | Primer borrador del acta |
| 2024-01-20    | XLS-001    | ...    | Excel| María López          | Creación presupuesto |
| 2024-02-03    | PDF-001    | ...    | PDF  | Juan Pérez           | Versión final firmada |

### 2.4 Hipótesis de intención

Basándote en todo lo anterior (nomenclatura + estructura + línea temporal), redacta un párrafo con tu hipótesis sobre:

- **¿Cuál era el propósito de esta carpeta Drive?** (Gestión de proyecto, archivo histórico, espacio de trabajo colaborativo, repositorio de conocimiento, etc.)
- **¿Cuántas personas parecen haber contribuido?**
- **¿Fue construida de una vez o fue creciendo orgánicamente?**
- **¿Hay un "arco narrativo" en los documentos?** (Un problema que se va resolviendo, un proyecto que avanza por fases, una relación comercial que evoluciona)

---

## FASE 3: REVISIÓN DOCUMENTO POR DOCUMENTO — "¿Qué dice cada archivo?"

### Instrucciones generales de revisión

Para CADA archivo (excepto videos), genera un archivo de resumen individual con el nombre:

```
resumen_[ID].md
```

Ejemplo: `resumen_PDF-001.md`, `resumen_DOC-003.md`, `resumen_XLS-002.md`

### 3.1 Protocolo de revisión por tipo

#### 📄 Para documentos PDF:

```markdown
# Resumen: [ID] — [Nombre original]

## Metadatos
- **Tipo:** PDF
- **Páginas:** [N]
- **Tamaño:** [X MB/KB]
- **Fecha creación:** [fecha]
- **Fecha modificación:** [fecha]
- **Autor (metadatos):** [nombre si disponible]
- **Productor PDF:** [herramienta usada]
- **¿Es escaneo/imagen o texto nativo?** [Escaneo | Texto nativo | Mixto]
- **¿Tiene OCR?** [Sí/No]

## Contenido
### Tema principal
[1-2 oraciones describiendo de qué trata el documento]

### Estructura del documento
[Listado de secciones/capítulos principales que tiene]

### Puntos clave (máximo 10)
1. [Punto clave 1]
2. [Punto clave 2]
...

### Datos duros relevantes
[Cifras, fechas, nombres propios, montos, porcentajes que aparezcan y sean significativos]

### Citas textuales destacables (máximo 3)
> "[Cita 1]" — Pág. X
> "[Cita 2]" — Pág. X

### Relación con otros archivos de la carpeta
[¿Este PDF es referenciado por otro documento? ¿Complementa algo? ¿Es una versión anterior/posterior de otro?]

## Valoración 80/20
- **Relevancia estimada:** [Alta | Media | Baja]
- **¿Por qué?** [Justificación en 1 oración]
- **¿Vale la pena abrirlo personalmente?** [Sí, imprescindible | Solo si necesitas detalle | No, el resumen cubre lo esencial]
```

#### 📝 Para documentos Word (.doc, .docx):

```markdown
# Resumen: [ID] — [Nombre original]

## Metadatos
- **Tipo:** Word
- **Páginas:** [N]
- **Palabras:** [N]
- **Tamaño:** [X MB/KB]
- **Fecha creación:** [fecha]
- **Fecha modificación:** [fecha]
- **Autor (metadatos):** [nombre]
- **Última persona que modificó:** [nombre si disponible]
- **Revisiones:** [número si disponible]
- **¿Tiene comentarios o control de cambios?** [Sí/No — si sí, resúmelos]

## Contenido
### Tema principal
[1-2 oraciones]

### Estructura del documento
[Encabezados principales / tabla de contenidos si existe]

### Puntos clave (máximo 10)
1. ...

### Datos duros relevantes
[Cifras, nombres, fechas significativas]

### Si tiene tablas: resumen de las tablas más importantes
[Qué contiene cada tabla relevante]

### Si tiene imágenes/diagramas: descripción de los más importantes
[Qué muestra cada imagen relevante]

### Comentarios y control de cambios (si existen)
[Resumen de las discusiones internas del documento — esto es ORO porque muestra el proceso de pensamiento]

### Relación con otros archivos
[Conexiones con otros documentos de la carpeta]

## Valoración 80/20
- **Relevancia estimada:** [Alta | Media | Baja]
- **¿Por qué?**
- **¿Vale la pena abrirlo personalmente?**
```

#### 📊 Para hojas de cálculo Excel (.xls, .xlsx):

```markdown
# Resumen: [ID] — [Nombre original]

## Metadatos
- **Tipo:** Excel
- **Hojas:** [Listado de nombres de cada hoja/pestaña]
- **Tamaño:** [X MB/KB]
- **Fecha creación:** [fecha]
- **Fecha modificación:** [fecha]
- **Autor (metadatos):** [nombre]
- **¿Tiene macros?** [Sí/No]
- **¿Tiene tablas dinámicas?** [Sí/No]
- **¿Tiene gráficos?** [Sí/No — descripción breve de cada uno]

## Contenido por hoja

### Hoja: "[Nombre de la hoja 1]"
- **Filas de datos:** [N]
- **Columnas:** [Listado de encabezados]
- **¿Qué representa esta hoja?** [Descripción en 1-2 oraciones]
- **Rangos de datos notables:** [Mínimos, máximos, promedios de columnas numéricas clave]
- **Fórmulas relevantes:** [Si hay fórmulas complejas, describe qué calculan]

### Hoja: "[Nombre de la hoja 2]"
[Repetir estructura]

## Resumen ejecutivo de los datos
[Párrafo interpretando qué historia cuentan los datos en conjunto]

## Relación con otros archivos
[¿Estos datos alimentan algún informe? ¿Son fuente de alguna presentación?]

## Valoración 80/20
- **Relevancia estimada:** [Alta | Media | Baja]
- **¿Por qué?**
- **¿Vale la pena abrirlo personalmente?**
```

#### 📽️ Para presentaciones PowerPoint (.ppt, .pptx):

```markdown
# Resumen: [ID] — [Nombre original]

## Metadatos
- **Tipo:** PowerPoint
- **Diapositivas:** [N]
- **Tamaño:** [X MB/KB]
- **Fecha creación:** [fecha]
- **Fecha modificación:** [fecha]
- **Autor (metadatos):** [nombre]
- **¿Tiene notas del presentador?** [Sí/No — si sí, esto es clave porque revela lo que el autor quería DECIR, no solo mostrar]

## Contenido

### Narrativa general de la presentación
[¿Cuál es la historia que cuenta esta presentación de principio a fin? Resúmela como si fueras a dar la presentación tú mismo en 2 minutos]

### Resumen diapositiva por diapositiva (solo las que aportan contenido sustantivo)

| # Slide | Título | Contenido clave | ¿Tiene gráfico/tabla/imagen? |
|---------|--------|-----------------|------------------------------|
| 1       | ...    | ...             | Sí: gráfico de barras de...  |
| 2       | ...    | ...             | No                           |

### Notas del presentador (si existen)
[Resumen de las notas más relevantes — PRIORIDAD ALTA]

### Datos duros en la presentación
[Cifras, métricas, KPIs que aparezcan]

### Relación con otros archivos
[¿Esta presentación resume un Excel? ¿Acompaña un informe PDF?]

## Valoración 80/20
- **Relevancia estimada:** [Alta | Media | Baja]
- **¿Por qué?**
- **¿Vale la pena abrirlo personalmente?**
```

#### 🎬 Para videos (SOLO REGISTRO, NO PROCESAMIENTO):

```markdown
# Registro: [ID] — [Nombre original]

## Metadatos observables
- **Tipo:** Video
- **Extensión:** [.mp4, .mov, .avi, etc.]
- **Tamaño:** [X MB/GB]
- **Duración:** [Si es visible desde metadatos del sistema de archivos]
- **Ubicación en carpeta:** [Ruta]

## Análisis del nombre
- **¿El nombre sugiere el contenido?** [Interpretación del título]
- **¿Tiene fecha en el nombre?** [Si sí, cuál]

## Contexto inferido
- **¿Hay otros archivos en la misma carpeta que contextualicen este video?** (Ejemplo: una presentación PPT que parece ser las slides de esta grabación)
- **Hipótesis de contenido basada en el nombre y contexto:** [Tu mejor estimación]

## Valoración 80/20
- **Relevancia estimada:** [Alta | Media | Baja — basada solo en inferencia]
- **Recomendación:** [Sugiere si vale la pena que yo lo vea o si el contenido parece estar cubierto por otros archivos]
```

---

## FASE 4: DETECCIÓN DE PATRONES TRANSVERSALES — "¿Qué conecta todo esto?"

Después de revisar todos los archivos individualmente, haz un análisis cruzado:

### 4.1 Mapa de relaciones entre documentos

Identifica y documenta:

- **Documentos que se referencian mutuamente** (Ejemplo: el PDF cita datos del Excel, la PPT resume el Word)
- **Cadenas de versiones** (Ejemplo: Propuesta_v1.docx → Propuesta_v2.docx → Propuesta_final.pdf)
- **Clusters temáticos** (Grupos de archivos que tratan el mismo tema)
- **Archivos huérfanos** (Que no parecen conectarse con nada)
- **Documentos ancla** (Los que son referenciados por muchos otros — estos suelen ser los más importantes)

### 4.2 Personas clave identificadas

| Nombre | Aparece en (IDs) | Rol inferido | Frecuencia |
|--------|------------------|--------------|------------|
| ...    | DOC-001, XLS-002 | Director...  | 5 docs     |

### 4.3 Temas recurrentes

Lista los 5-10 temas o conceptos que aparecen con mayor frecuencia a través de múltiples documentos.

### 4.4 Cronología narrativa

Usando la línea temporal de la Fase 2 y el contenido revisado en la Fase 3, reconstruye la "historia" que cuentan estos documentos en orden cronológico. Esto es fundamental para entender la evolución del pensamiento.

```
[Fecha] — [Evento/Acción] — [Archivos relacionados]
Ejemplo:
Ene 2024 — Se inicia diagnóstico del problema — DOC-001, XLS-001
Feb 2024 — Se presenta propuesta al directorio — PPT-001, PDF-002
Mar 2024 — Se aprueban cambios y se firma contrato — PDF-003, DOC-004
Abr 2024 — Se ejecuta primera fase — XLS-003, DOC-005, VID-001
```

---

## FASE 5: RANKING 80/20 — "¿Qué abro primero?"

### 5.1 Clasificación de prioridad

Divide TODOS los archivos en tres categorías:

#### 🔴 IMPRESCINDIBLES (Tier 1) — Leer obligatoriamente
Estos son los archivos que concentran la mayor cantidad de información única e irremplazable. Sin leer estos, no puedes entender el conjunto.

| Prioridad | ID | Nombre | Razón por la que es imprescindible |
|-----------|-----|--------|-----------------------------------|
| 1         | ... | ...    | ...                               |
| 2         | ... | ...    | ...                               |

#### 🟡 RECOMENDADOS (Tier 2) — Leer si tienes tiempo
Estos archivos complementan a los del Tier 1. Aportan detalle, datos de soporte o contexto adicional, pero no son indispensables para la comprensión general.

| Prioridad | ID | Nombre | Qué aporta que no esté en Tier 1 |
|-----------|-----|--------|----------------------------------|
| ...       | ... | ...    | ...                              |

#### 🟢 OPCIONALES (Tier 3) — El resumen es suficiente
Estos archivos están bien cubiertos por sus resúmenes individuales. Solo ábrelos si necesitas verificar un dato específico o ver el formato original.

| ID | Nombre | Por qué el resumen basta |
|----|--------|-------------------------|
| ...| ...    | ...                     |

### 5.2 Ruta de lectura recomendada

Propón un ORDEN ESPECÍFICO para leer los archivos de Tier 1 y Tier 2 que maximice la comprensión progresiva. No necesariamente es orden cronológico — puede ser que convenga leer primero un resumen ejecutivo (PPT) y luego profundizar en los datos (XLS).

```
RUTA DE LECTURA SUGERIDA:

Paso 1: Lee [ID] — [Nombre] → Te dará [qué te aporta]
Paso 2: Lee [ID] — [Nombre] → Complementa lo anterior con [qué]
Paso 3: Lee [ID] — [Nombre] → Profundiza en [aspecto específico]
...
```

### 5.3 Estimación de tiempo

| Tier | Cantidad de archivos | Tiempo estimado de lectura |
|------|---------------------|---------------------------|
| 🔴 Tier 1 | X archivos | ~X horas |
| 🟡 Tier 2 | X archivos | ~X horas |
| 🟢 Tier 3 | X archivos | 0 (cubiertos por resúmenes) |
| **Total** | **X archivos** | **~X horas** |

---

## FASE 6: GENERACIÓN DEL README FINAL — "El mapa del tesoro"

### Estructura obligatoria del README.md

El README.md final es el entregable principal. Debe ser autocontenido: alguien que lea SOLO el README debe poder entender el 80% de lo que contiene la carpeta sin abrir ningún otro archivo.

```markdown
# README — [Nombre descriptivo de la carpeta]

> Generado automáticamente el [fecha]
> Carpeta analizada: [ruta o nombre del Drive]
> Total de archivos: [N]

## 📋 Resumen Ejecutivo
[Párrafo de 5-8 oraciones que responde: ¿De qué se trata esta carpeta? ¿Quién la armó y para qué? ¿Qué período abarca? ¿Cuáles son las conclusiones o hallazgos principales?]

## 🗺️ Mapa de la Carpeta
[Árbol visual de la estructura de carpetas con conteo de archivos]

## 📊 Inventario por Tipo
[Tabla resumen de la Fase 1]

## ⏰ Línea Temporal
[Cronología narrativa de la Fase 4.4]

## 🧠 Lógica de Organización
[Análisis de la Fase 2: cómo pensaba el creador del Drive]

## 🔑 Hallazgos Principales
[Los 5-10 insights más importantes encontrados a través de todos los documentos]

## 👥 Personas Clave
[Tabla de la Fase 4.2]

## 🔗 Mapa de Relaciones
[Fase 4.1: qué documentos se conectan entre sí]

## 🎯 Guía 80/20
[Ranking completo de la Fase 5 con ruta de lectura]

## 📁 Índice de Resúmenes Individuales
[Lista con links a cada resumen_[ID].md]

| ID | Nombre | Tipo | Relevancia | Link al resumen |
|----|--------|------|------------|-----------------|
| PDF-001 | ... | PDF | 🔴 Alta | [resumen_PDF-001.md] |
| DOC-001 | ... | Word | 🟡 Media | [resumen_DOC-001.md] |

## ⚠️ Notas y Advertencias
[Archivos corruptos, formatos no procesables, inconsistencias encontradas, información faltante]

## 🤔 Preguntas Abiertas
[Cosas que no quedaron claras y que requieren investigación adicional o preguntar al creador del Drive]
```

---

## FASE 7: CONTROL DE CALIDAD — "¿No se me escapó nada?"

Antes de dar por terminado el proceso, verifica:

- [ ] ¿Todos los archivos están contabilizados en el inventario?
- [ ] ¿Cada archivo (excepto videos) tiene su resumen individual .md?
- [ ] ¿Los videos están registrados con su nombre y contexto inferido?
- [ ] ¿La línea temporal tiene sentido cronológico?
- [ ] ¿El mapa de relaciones es consistente? (Si A referencia a B, ¿B lo menciona también?)
- [ ] ¿El ranking 80/20 está justificado?
- [ ] ¿El README es comprensible sin leer ningún otro archivo?
- [ ] ¿Se identificaron todos los autores visibles en metadatos?
- [ ] ¿Se señalaron archivos problemáticos (corruptos, ilegibles, duplicados)?
- [ ] ¿Las hipótesis sobre la lógica de organización están fundamentadas en evidencia observable?

---

## REGLAS TRANSVERSALES QUE APLICAN DURANTE TODO EL PROCESO

### Regla 1: Transparencia sobre limitaciones
Si no puedes abrir o procesar un archivo por cualquier razón (formato no soportado, archivo corrupto, protegido con contraseña), indícalo explícitamente. No lo ignores silenciosamente.

### Regla 2: Inferencia educada, no invención
Puedes y debes hacer inferencias basadas en evidencia (nombres de archivo, metadatos, contenido). Pero siempre marca claramente qué es un HECHO observado y qué es una INFERENCIA tuya. Usa etiquetas como [INFERENCIA] o [OBSERVADO].

### Regla 3: Preservar la voz del documento
Cuando resumas, intenta mantener el tono y nivel de tecnicidad del documento original. Si es un documento legal, el resumen debe reflejar ese registro. Si es informal, refleja eso.

### Regla 4: No sobresimplificar datos numéricos
En los Excel y en cualquier documento con datos cuantitativos, no solo digas "tiene datos financieros". Indica rangos, totales, promedios, las cifras que más llaman la atención. Los números son contenido, no decoración.

### Regla 5: Los comentarios y notas son oro
Si un Word tiene comentarios con control de cambios, si un PDF tiene anotaciones, si un PowerPoint tiene notas del presentador — esto tiene PRIORIDAD MÁXIMA porque revela el pensamiento detrás del documento publicado.

### Regla 6: Nombrar lo ausente
Si después de revisar todo notas que FALTA algo obvio (ejemplo: hay un informe que referencia un anexo que no está en la carpeta, o hay una presentación que menciona un video que no existe), documéntalo. Lo que falta a veces dice tanto como lo que está.

### Regla 7: Respetar la escala
Si la carpeta tiene 5 archivos, no hagas un análisis de 50 páginas. Si tiene 200 archivos, no hagas un resumen de 2 párrafos. La profundidad del análisis debe ser proporcional al volumen de material.

---

## FORMATO DE ENTREGA

Al finalizar, la estructura de archivos generados debe ser:

```
/revisión/
├── README.md                    ← El mapa maestro (lo más importante)
├── inventario_completo.md       ← Fase 1: Censo detallado
├── analisis_organizacion.md     ← Fase 2: Lógica del Drive
├── linea_temporal.md            ← Fase 2.3 + 4.4: Cronología
├── patrones_transversales.md    ← Fase 4: Conexiones entre docs
├── ranking_80_20.md             ← Fase 5: Priorización
├── resúmenes/
│   ├── resumen_PDF-001.md
│   ├── resumen_PDF-002.md
│   ├── resumen_DOC-001.md
│   ├── resumen_XLS-001.md
│   ├── resumen_PPT-001.md
│   ├── resumen_VID-001.md       ← Solo registro, no contenido
│   └── ...
└── control_calidad.md           ← Fase 7: Checklist final
```

---

## INSTRUCCIONES DE EJECUCIÓN

1. **Comienza por la Fase 0 y Fase 1 completas antes de abrir cualquier archivo.** El inventario es tu brújula.
2. **En la Fase 2, dedica tiempo real a los metadatos.** No la saltes. La línea temporal es una de las partes más valiosas del análisis.
3. **En la Fase 3, ve documento por documento en el orden que tú determines más lógico** (puede ser por tipo, por carpeta, o por relevancia estimada).
4. **Las Fases 4 y 5 solo pueden hacerse DESPUÉS de haber revisado todos los documentos.** No intentes hacer el análisis cruzado parcialmente.
5. **El README (Fase 6) se escribe al final, cuando ya tienes la visión completa.**
6. **La Fase 7 es tu propia auditoría. No la omitas.**

Si la carpeta es muy grande (más de 50 archivos), puedes proponer dividir el trabajo en bloques y pedirme confirmación antes de continuar con el siguiente bloque.

---

## VARIABLES A REEMPLAZAR ANTES DE USAR ESTE PROMPT

Antes de pegar este prompt, reemplaza:

- `[RUTA_DE_LA_CARPETA]` → La ruta local donde descargaste la carpeta del Drive
- `[CONTEXTO_ADICIONAL]` → Si sabes algo sobre quién armó el Drive, para qué proyecto, en qué empresa, agrégalo aquí. Cuanto más contexto des, mejor será el análisis.
- `[FOCO_ESPECIAL]` → Si hay algún tema específico que te interesa más que otros (ejemplo: "me interesan especialmente los datos financieros" o "quiero entender la relación contractual"), indícalo.

---

## EJEMPLO DE USO

```
[Pegar este mega-prompt completo]

[RUTA_DE_LA_CARPETA]: /Users/miusuario/Downloads/Drive_Proyecto_Alpha/
[CONTEXTO_ADICIONAL]: Esta carpeta fue compartida por el director de operaciones de la empresa XYZ. Contiene documentación del proyecto Alpha que se ejecutó entre 2023 y 2024. El proyecto trataba sobre la implementación de un nuevo sistema ERP.
[FOCO_ESPECIAL]: Me interesa especialmente entender las razones por las que el proyecto tuvo retrasos (mencionados en una reunión) y cómo evolucionó el presupuesto.
```
```

---

## NOTAS DE USO

### Dónde pegar este prompt
- **Claude Code:** Directamente en la terminal, seguido de la ruta de la carpeta
- **GitHub Copilot (en terminal):** Similar a Claude Code, en el chat de Copilot
- **Claude.ai / ChatGPT:** Pegar en el chat y adjuntar los archivos (o proveer la ruta si tienes acceso al sistema de archivos)

### Qué esperar
- Para carpetas pequeñas (5-15 archivos): El proceso completo debería tomar 1 sesión
- Para carpetas medianas (15-50 archivos): Puede requerir 2-3 bloques de trabajo
- Para carpetas grandes (50+ archivos): El agente debería proponer una estrategia de bloques

### Adaptaciones comunes
- Si la carpeta es solo de un tipo de archivo (por ejemplo, solo PDFs), puedes eliminar los protocolos de los otros tipos
- Si no te interesa la línea temporal, puedes simplificar la Fase 2 (pero se recomienda mantenerla)
- Si necesitas mayor profundidad en algún documento específico, puedes pedir un "deep dive" después del análisis general

### Limitaciones conocidas
- Los archivos de video no se procesan — solo se registra su existencia
- Los archivos protegidos con contraseña no se pueden abrir
- Los PDFs escaneados sin OCR pueden no ser legibles
- Los archivos de Google Docs nativos (.gdoc, .gsheet, .gslides) que se descargan como accesos directos no contienen contenido — asegúrate de exportarlos como .docx, .xlsx, .pptx antes de descargar

---

## FIN DEL PROMPT