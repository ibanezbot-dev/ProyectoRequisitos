# Guía Completa de Diseño y Elaboración de Diagramas en Enterprise Architect 15.0.1514 — Línea Base Versión Bob

**Proyecto:** Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (UAT — FEI, Universidad Veracruzana)  
**Documentos cubiertos:** `DRN Versión Bob`, `DRU Versión Bob` y `DRS Versión Bob`  
**Herramienta objetivo:** Sparx Systems **Enterprise Architect versión 15.0 (Build 1514)**  
**Propósito:** Especificar **cómo debe quedar** cada diagrama (contenido exacto, etiquetas en español, relaciones y trazabilidad a la Línea Base Bob) y **cómo construirlo paso a paso** en Enterprise Architect 15.0.1514.

---

## Tabla Maestra de Diagramas del Proyecto

| # | Documento y ubicación | Diagrama | Tipo en EA 15.0.1514 | Archivo destino | Condición |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `DRN` Sec. 1.2 (Causa Raíz) | **Diagrama de Ishikawa a 3 niveles (Causa-Efecto)** | `Extended > Custom` (`Custom Draw Style`) | `DRN/versionBob/diagrama_ishikawa_drn.png` | **Nuevo** |
| 2 | `DRN` Sec. 1.3–1.4 (Objetivos) | **Diagrama de Objetivos de Negocio** | `Business Motivation Model` (o `Extended > Requirements`) | `DRN/versionBob/diagrama_objetivos_drn.png` | **Nuevo** |
| 3 | `DRN` Sec. 2.2, Fig. 1 | **Diagrama de Contexto del Sistema** | `Data Flow Diagrams > Data Flow Diagram` | `DRN/versionBob/diagrama_contexto_drn.png` | **Corregir** |
| 4 | `DRN` Sec. 2.2, Fig. 2 | **Diagrama de Ecosistema Institucional** | `Extended > Custom` (o `Data Flow Diagram`) | `DRN/versionBob/diagrama_ecosistema_drn.png` | **Corregir** |
| 5 | `DRU` Sec. 2.4, Fig. 1 | **Paquete 1: Recepción y Continuidad** | `UML Behavioral > Use Case` | `DRU/versionBob/paquete1_recepcion_continuidad.png` | **Corregir** |
| 6 | `DRU` Sec. 2.4, Fig. 2 | **Paquete 2: Producción y Validación** | `UML Behavioral > Use Case` | `DRU/versionBob/paquete2_produccion_validacion.png` | **Corregir** |
| 7 | `DRU` Sec. 2.4, Fig. 3 | **Paquete 3: Operación en Sitio y Reportes** | `UML Behavioral > Use Case` | `DRU/versionBob/paquete3_sitio_reportes.png` | **Corregir** |
| 8 | `DRU` Sec. 2.4, Fig. 4 | **Arquitectura de Paquetes de Casos de Uso** | `UML Structural > Package` | `DRU/versionBob/diagrama_paquetes_cu.png` | **Corregir** |
| 9 | `DRU` Sec. 4.1, Fig. 5 y `DRS` Sec. 4.1, Fig. 1 | **Modelo Conceptual del Dominio (12 entidades)** | `UML Structural > Class` (modo conceptual) | `DRU/versionBob/modelo_conceptual_dominio.png` y `DRS/versionBob/modelo_conceptual_dominio.png` | **Corregir + Cubrir hueco DRS** |
| 10 | `DRU` Sec. 4.1 (Tabla 17) / `DRS` Sec. 4.1 | **Diagrama de Estados del Dominio** | `UML Behavioral > StateMachine` | `DRU/versionBob/diagrama_estados_dominio.png` | **Recomendado** |
| 11 | `DRS` Sec. 7.2.1, Fig. 2 | **Prototipo Pantalla 1 (`CU-01`)** | `Wireframing > Webpage` | `DRS/versionBob/PantallaCU-01.png` | **Corregir** |
| 12 | `DRS` Sec. 7.2.1, Fig. 3 | **Prototipo Pantalla 2 (`CU-03`)** | `Wireframing > Webpage` | `DRS/versionBob/PantallaCU-03.png` | **Corregir** |
| 13 | `DRS` Sec. 7.2.1, Fig. 4 | **Prototipo Pantalla 3 (`CU-04`)** | `Wireframing > Webpage` | `DRS/versionBob/PantallaCU-04.png` | **Corregir** |
| 14 | `DRS` Sec. 7.2.1, Fig. 5 | **Prototipo Pantalla 4 (`CU-05`)** | `Wireframing > Webpage` | `DRS/versionBob/PantallaCU-05.png` | **Corregir** |
| 15 | `DRS` Sec. 7.2.1, Fig. 6 | **Prototipo Pantalla 5 (`ROL-01`: `CU-03`/`CU-07`)** | `Wireframing > Webpage` + `Dialog` | `DRS/versionBob/PantallaCU-07CU-03.png` | **Corregir** |

---

## 0. Configuración Inicial Obligatoria en Enterprise Architect 15.0.1514

Realiza estos ajustes **una sola vez** al crear el repositorio `.eapx` del proyecto para que todos los diagramas salgan limpios, sin marcos de prueba y con estilo uniforme.

### 0.1 Activar perspectivas y tecnologías MDG

1. En la esquina superior derecha de Enterprise Architect 15.0.1514, haz clic en el botón **`<Perspective>`** (junto al cuadro de búsqueda) y selecciona **`All Perspectives`** (esto muestra todos los tipos de diagrama disponibles en `New Diagram`).
2. Verifica que las tecnologías integradas estén activas en la cinta: **`Specialize > Technologies > Manage-Tech`** y confirma que estén marcadas:
   - `Business Motivation Model` (o `BMM`)
   - `Data Flow Diagrams`
   - `Extended`
   - `Strategic Modeling`
   - `Wireframing`
3. Si activas alguna tecnología nueva, haz clic en **`OK`** y reinicia Enterprise Architect.

### 0.2 Eliminar el marco de diagrama (`Diagram Frame`) y configurar alta resolución

Por defecto, EA 15.0 dibuja un borde gris con cabecera (`analysis ...`) alrededor de las imágenes guardadas. Desactívalo antes de exportar:

1. Ve a la cinta **`Start > Appearance > Preferences > Preferences`** (atajo: **`Ctrl + F9`**).
2. En el menú izquierdo, selecciona **`Diagram`**.
3. En la sección **`Diagram Frames`**, **desmarca**:
   - `Saved Images`
   - `Clipboard Images`
   - `Printed Images`
4. En el mismo panel **`Diagram`**, ajusta **`Scale Saved Bitmaps to:`** a **`200%`** (o **`300%`**) para garantizar nitidez de impresión ($\ge 300$ DPI) dentro de los PDF de LaTeX.
5. Haz clic en **`Close`**.

### 0.3 Paleta de colores corporativa (homologada con DRN, DRU y DRS)

Usa exactamente los colores del documento LaTeX en **`Layout > Style`** (o clic derecho sobre un elemento $\rightarrow$ **`Appearance > Default Appearance`**, atajo **`F4`**):

| Uso visual | Nombre | RGB | HEX |
| :--- | :--- | :---: | :---: |
| Bordes principales, títulos, sistema central, encabezado | Azul primario | `31, 78, 121` | `#1F4E79` |
| Texto secundario, elementos fuera de alcance (`OUT`) | Gris oscuro | `89, 89, 89` | `#595959` |
| Relleno de tarjetas, clases, encabezados y objetivos | Azul claro | `235, 242, 250` | `#EBF2FA` |
| Fondo suave de grupos o contenedores | Gris muy claro | `245, 247, 250` | `#F5F7FA` |
| Cabeza de Ishikawa, alertas de error o restricciones críticas | Rojo énfasis | `192, 0, 0` | `#C00000` |

### 0.4 Estructura recomendada de paquetes en el `Browser`

Crea un proyecto nuevo (`File > New Project`, formato `.eapx`) y organiza el panel **Browser** (`Alt + 0`) así:

```text
Model
├── 01_DRN_Negocio
│   ├── Diagrama_Ishikawa_UAT
│   ├── Diagrama_Objetivos_Negocio
│   ├── Diagrama_Contexto_Sistema
│   └── Diagrama_Ecosistema_Institucional
├── 02_DRU_Usuario
│   ├── Actores_Compartidos (ROL-01 a ROL-05)
│   ├── Paquete_1_Recepcion_Continuidad
│   ├── Paquete_2_Produccion_Validacion
│   ├── Paquete_3_Operacion_Sitio_Reportes
│   ├── Arquitectura_Paquetes_CU
│   ├── Modelo_Conceptual_Dominio
│   └── Diagrama_Estados_Dominio
└── 03_DRS_Prototipos
    ├── Pantalla_01_CU01
    ├── Pantalla_02_CU03
    ├── Pantalla_03_CU04
    ├── Pantalla_04_CU05
    └── Pantalla_05_ROL01_Seguimiento
```

> **Regla de oro de EA 15.0:** Para borrar un elemento definitivamente del repositorio usa **`Ctrl + Delete`** (o elimínalo en el **Browser**). La tecla `Delete` sola únicamente oculta el elemento del diagrama y deja residuos huérfanos en el modelo.

### 0.5 Cómo exportar cualquier diagrama como imagen limpia

1. Abre el diagrama y ajústalo con **`Layout > Alignment`** para alinear elementos.
2. Ve a **`Publish > Diagram Image > Save > Save to File`** (atajo: **`Ctrl + T`**).
3. Selecciona formato **`PNG`** (o **`SVG`** si deseas convertir luego a PDF vectorial).
4. Usa nombres de archivo en ASCII **sin espacios, sin acentos y sin doble extensión** (como los indicados en la Tabla Maestra).

---

## 1. Diagrama de Ishikawa a 3 Niveles (Causa-Efecto / Espina de Pescado) — `DRN` Sec. 1.2

### 1.1 Cómo debe quedar (estructura completa a 3 niveles trazada a la Línea Base Bob)

El Diagrama de Ishikawa complementa visualmente los **5 Por qué** de la Sección 1.2 del `DRN Versión Bob` con una descomposición profunda en **3 niveles**:

- **Cabeza del pez (Efecto / Problema Central, extremo derecho):**  
  `Gestión manual, fragmentada y sin continuidad intersemestral de ajustes razonables en la UAT (~150 solicitudes/periodo con subregistro)`
- **Nivel 1 (6 espinas mayores diagonales):** 3 categorías arriba y 3 abajo.
- **Nivel 2 (18 causas secundarias — espinitas horizontales):** 3 por cada categoría, conectadas hacia su espina mayor.
- **Nivel 3 (36 subcausas raíz específicas — espinitas diagonales menores):** 2 por cada causa secundaria, conectadas hacia su espina horizontal de Nivel 2, cada una respaldada con códigos de evidencia de la Línea Base Bob.

#### Tabla completa de los 3 niveles (6 categorías $\times$ 3 causas $\times$ 2 subcausas = 36 subcausas raíz)

| Posición | Nivel 1 — Categoría (Espina mayor) | Nivel 2 — Causa secundaria (Espina horizontal) | Nivel 3 — Subcausas raíz específicas (Espinitas diagonales) | Evidencia Bob |
| :---: | :--- | :--- | :--- | :--- |
| Arriba 1 | **1. Procesos y Continuidad** | **1.1** Sin protocolo operativo de continuidad intersemestral | • **1.1.1** Sin flujo formal de traspaso al cambiar de semestre, EE o docente<br>• **1.1.2** El alumno reinicia trámites y explica sus necesidades desde cero cada semestre | `RC-R03-01`, `E-10`, `NC-01`, `S2-P12`, `S2-P16`, `AA-05` |
| Arriba 1 | **1. Procesos y Continuidad** | **1.2** Instrumentos normativos sin aplicación operativa en la FEI | • **1.2.1** Consultas colegiadas del Protocolo UV 2024 no se ejecutan en la facultad<br>• **1.2.2** Tesina 2023 (`DOC-51`, DIAC/PIAR y certificado médico) descartada operativamente | `DOC-46`, `DOC-51`, `S2-P15`, `S2-P18`, `OUT-01` |
| Arriba 1 | **1. Procesos y Continuidad** | **1.3** Ciclo de solicitud, dictamen y cierre sin flujo único trazable | • **1.3.1** Intermediación alumno–docente–UAT sin estados ni avisos formales<br>• **1.3.2** Reglas indefinidas de cierre, inactividad sin cancelación y atención a egresados | `RC-P03-01`, `RC-P08-02`, `T-01`, `S2-P06`, `S2-P09`, `S2-R2`, `AA-14`, `AA-15` |
| Arriba 2 | **2. Herramientas y Canales** | **2.1** Control interno manual en documentos aislados de Word | • **2.1.1** Concentrado de servicios y bitácora en sitio vaciados a mano en archivos Word<br>• **2.1.2** Encuestas de satisfacción y registros históricos dispersos sin consolidación | `RC-R01-02`, `DOC-47`, `S2-P05`, `S2-P10`, `AA-07` |
| Arriba 2 | **2. Herramientas y Canales** | **2.2** Sin plataforma web accesible con expediente longitudinal | • **2.2.1** Acuerdos de ajuste validados no quedan ligados a la matrícula entre semestres<br>• **2.2.2** Sin vista técnica restringida para ocultar PII a `ROL-05` durante la elaboración | `E-09`, `E-10`, `RC-R03-01`, `S2-P03`, `S2-P12`, `RN-03c`, `AA-04` |
| Arriba 2 | **2. Herramientas y Canales** | **2.3** Canales de contacto inicial dispersos e informales | • **2.3.1** Peticiones recibidas por correo, redes sociales y presencial sin folio único<br>• **2.3.2** Contacto informal por llamadas y WhatsApp al teléfono personal de Administración | `RC-P03-01`, `RC-P03-02`, `E-03`, `S2-R7` |
| Arriba 3 | **3. Equipamiento e Infraestructura** | **3.1** Desperfectos imprevistos en maquinaria especializada | • **3.1.1** Fallas o desgaste en impresoras Braille y 3D a mitad de una adaptación<br>• **3.1.2** Reparaciones básicas por `ROL-05` con manuales sin bitácora estructurada | `RC-P10-02`, `RC-R02-02`, `E-11`, `I-01` |
| Arriba 3 | **3. Equipamiento e Infraestructura** | **3.2** Dependencia presupuestal externa para mantenimiento mayor | • **3.2.1** UAT sin fondo monetario propio ante reparaciones mayores a \$20,000 MXN<br>• **3.2.2** Gestiones ante CENDHIU sin historial digital de paros ni evidencia de tiempos | `RC-P06-01`, `RC-P06-02`, `E-06`, `S2-P08`, `AA-11` |
| Arriba 3 | **3. Equipamiento e Infraestructura** | **3.3** Respaldo externo no articulado ante indisponibilidad | • **3.3.1** USBI (DGB) opera de forma independiente sin canalización ni seguimiento<br>• **3.3.2** Sin rastreo sistematizado de impresoras prestadas en otras facultades | `RC-P10-02`, `S2-P07`, `S2-P08`, `RN-08b`, `AA-03` |
| Abajo 1 | **4. Personas y Cultura** | **4.1** Desconocimiento y reacción tardía del cuerpo docente | • **4.1.1** Docentes se enteran el primer día de clases y muestran temor o resistencia<br>• **4.1.2** Confusión entre talleres UAT (4–5 h), cursos del ProFA y ajustes pedagógicos | `E-07`, `S2-P16`, `S2-P19`, `S2-R1`, `OUT-07`, `AA-16` |
| Abajo 1 | **4. Personas y Cultura** | **4.2** Barreras de visibilidad y confianza en el alumnado | • **4.2.1** Alumnos con discapacidades invisibles desconocen los servicios de la UAT<br>• **4.2.2** Temor a exponer PII sensible ante profesores o terceros sin derecho de reserva | `RC-P07-01`, `RC-P09-01`, `E-07`, `E-09`, `S2-P18`, `RI-01`, `AA-02` |
| Abajo 1 | **4. Personas y Cultura** | **4.3** Retrabajo por falta de validación directa con `ROL-01` | • **4.3.1** Se asumen formatos estándar (p. ej., PDF accesible) cuando requieren `.txt` plano<br>• **4.3.2** Solicitudes docentes iniciadas sin consultar antes la preferencia de `ROL-01` | `RC-P03-02`, `T-01`, `S2-P02`, `S2-P18`, `RN-01a`, `RI-04` |
| Abajo 2 | **5. Medición y Evidencia** | **5.1** Subregistro operativo en servicios y encuestas | • **5.1.1** Atenciones grupales quedan subregistradas por omisión de encuestas al cierre<br>• **5.1.2** Faltan cifras históricas desglosadas de solicitudes directas, usuarios y talleres | `S2-P05`, `S2-P10`, `AA-08` |
| Abajo 2 | **5. Medición y Evidencia** | **5.2** Falta de control de plazos y eficacia de entrega | • **5.2.1** No se registra si el material se entregó antes de la fecha de clase o examen<br>• **5.2.2** Sin visibilidad posterior sobre si el apoyo funcionó o requirió reajuste | `S2-P06`, `S2-P09`, `OUT-07`, `AA-06`, `AA-15` |
| Abajo 2 | **5. Medición y Evidencia** | **5.3** Ausencia de indicadores de fallas y cortes estandarizados | • **5.3.1** Sin marcas temporales de detección ni diagnóstico/resolución de fallas (`ME-04`)<br>• **5.3.2** Consolidación manual de dos cortes internos semestrales e informe anual a FEI | `S2-P04`, `ME-04`, `AA-08`, `AA-11` |
| Abajo 3 | **6. Entorno Institucional y Normativa** | **6.1** Desconexión con sistemas escolares de ingreso y carga | • **6.1.1** Tras préstamo de equipo en admisión, DGAE no notifica admitidos a la UAT<br>• **6.1.2** Sin importación automática de Experiencias Educativas ni docentes por semestre | `S2-P16`, `DE-02`, `SU-03`, `EV-09`, `AA-01`, `AA-05` |
| Abajo 3 | **6. Entorno Institucional y Normativa** | **6.2** Estacionalidad y picos críticos de demanda escolar | • **6.2.1** ~150 solicitudes/periodo concentradas al inicio de semestre y exámenes finales<br>• **6.2.2** Operación presencial acotada a 8:00–16:00 h y capacidad limitada de `ROL-05` | `DOC-47`, `S2-P05`, `S2-P06`, `RI-03`, `RN-10a`, `AA-09` |
| Abajo 3 | **6. Entorno Institucional y Normativa** | **6.3** Marco legal estricto de privacidad y accesibilidad digital | • **6.3.1** Obligación de consentimiento escrito, minimización de PII y cero certificados médicos<br>• **6.3.2** Conformidad W3C/WCAG y lectores (`JAWS`/`NVDA`) dependiente de DGTI | `DOC-46`, `DOC-48`, `S2-P03`, `DE-04`, `RN-02a`, `RN-03a`, `AA-12` |

#### Referencia visual de geometría a 3 niveles (ejemplo detallado en Espina 1 + simetría para las 6 espinas)

```text
   [NIVEL 1: 1. Procesos y Continuidad]             [NIVEL 1: 2. Herramientas...]    [NIVEL 1: 3. Equipamiento...]
                   \                                                \                                \
   1.1.1 Sin traspaso\    1.1.2 Reinicio cada semestre               \                                \
        \             \  /                                            \                                \
         +─────────────+───> [1.1 Sin protocolo intersemestral]        +──> [2.1 Word aislado]         +──> [3.1 Fallas equipo]
                                      \                                 \  (2.1.1 / 2.1.2)               \  (3.1.1 / 3.1.2)
   1.2.1 Prot. 2024   \  1.2.2 DOC-51 descartada                         \                                \
        \              \/                                                 \                                \
         +─────────────+───> [1.2 Normativa sin uso FEI]                   +──> [2.2 Sin plataforma]        +──> [3.2 Sin fondo >$20k]
                                         \                                  \  (2.2.1 / 2.2.2)               \  (3.2.1 / 3.2.2)
   1.3.1 Sin estados   \ 1.3.2 Cierre/egresados                              \                                \
        \               \/                                                    \                                \
         +──────────────+──> [1.3 Ciclo sin flujo único]                       +──> [2.3 Canales disp.]         +──> [3.3 Respaldo externo]
                                            \                                   \  (2.3.1 / 2.3.2)               \  (3.3.1 / 3.3.2)
=========================================================================================================================================> [PROBLEMA CENTRAL:
                                            /                                   /                                /                         Gestión manual,
         +──────────────+──> [4.1 Docentes tardío]                             +──> [5.1 Subregistro]           +──> [6.1 Desconexión DGAE]  fragmentada y sin
        /              /\    (4.1.1 / 4.1.2)                                  /  (5.1.1 / 5.1.2)               /  (6.1.1 / 6.1.2)          continuidad en UAT]
       /              /  \                                                   /                                /
         +─────────────+───> [4.2 Visibilidad/PII]                          +──> [5.2 Sin control plazos]    +──> [6.2 Picos de demanda]
        /             /\     (4.2.1 / 4.2.2)                               /  (5.2.1 / 5.2.2)               /  (6.2.1 / 6.2.2)
       /             /  \                                                 /                                /
         +───────────+─────> [4.3 Retrabajo ROL-01]                      +──> [5.3 Sin métricas ME-04]      +──> [6.3 Privacidad y WCAG]
        /                    (4.3.1 / 4.3.2)                            /  (5.3.1 / 5.3.2)                 /  (6.3.1 / 6.3.2)
   [NIVEL 1: 4. Personas y Cultura]                 [NIVEL 1: 5. Medición y Evidencia]     [NIVEL 1: 6. Entorno Institucional]
```

> **Convención visual de ángulos para 3 niveles:**
> - **Columna vertebral:** horizontal (`0°`), grosor `3 px`, `#1F4E79`.
> - **Nivel 1 (6 categorías):** diagonal inclinada (`~60°`), grosor `2 px`, `#1F4E79`.
> - **Nivel 2 (18 causas secundarias):** horizontal (`0°`) entrando desde la izquierda hacia su espina diagonal de Nivel 1, grosor `1.2 px`, `#1F4E79`.
> - **Nivel 3 (36 subcausas raíz):** diagonal corta (`~45°`) entrando desde arriba o abajo hacia su espina horizontal de Nivel 2, grosor `0.8 px`, `#595959`.

### 1.2 Cómo hacerlo paso a paso en Enterprise Architect 15.0.1514 (para 3 niveles sin saturación)

> **Nota sobre EA 15.0.1514:** Enterprise Architect 15.0 **no incluye** un perfil nativo "Ishikawa/Fishbone". Para lograr un diagrama a **3 niveles** completamente legible en EA 15.0.1514, usa **`Extended > Custom`** con **`Custom Draw Style`**, lienzo horizontal amplio (`A3 Landscape`) y jerarquía tipográfica estricta.

1. **Crea el diagrama y configura lienzo horizontal amplio:**
   - Clic derecho sobre `01_DRN_Negocio` $\rightarrow$ **`Add Diagram...`** $\rightarrow$ **`Extended > Custom`** $\rightarrow$ nombre `Diagrama_Ishikawa_UAT_3Niveles`.
   - Haz clic derecho en el fondo blanco $\rightarrow$ **`Enable Custom Draw Style`**.
   - Presiona **`F5` (`Diagram Properties`)** $\rightarrow$ pestaña **`Diagram`** $\rightarrow$ botón **`Page Setup`** $\rightarrow$ selecciona **`A3`** y orientación **`Landscape`** (necesario para que los 3 niveles no se amontonen; luego al exportar EA recortará automáticamente al rectángulo exacto).
2. **Dibuja la cabeza del pez y la columna vertebral (Nivel 0):**
   - Abre el **Toolbox** (`Ctrl + Shift + 3`), página **`Common`**.
   - A la derecha, coloca un elemento **`Boundary`** o **`Issue`** (`Maintenance`) con relleno `#EBF2FA`, borde `#C00000` (`2.5 px`), fuente **`11 pt Bold`**, con el texto del **Problema Central**.
   - A la izquierda (misma coordenada Y), coloca un nodo pequeño `Junction` (desde `UML Behavioral > StateMachine`, tamaño 4×4 px, color `#1F4E79`).
   - Conecta el `Junction` izquierdo con la cabeza del pez mediante **`Association`** $\rightarrow$ clic derecho $\rightarrow$ **`Line Style > Direct`**, grosor **`3 px`**, color `#1F4E79`, con punta sólida apuntando a la cabeza del pez (`Target End` en propiedades del conector).
3. **Dibuja las 6 categorías (Nivel 1 — 3 arriba y 3 abajo):**
   - Coloca 6 cajas **`Boundary`** (relleno `#EBF2FA`, borde `#1F4E79` `1.5 px`, fuente **`10 pt Bold`**), separadas horizontalmente unos `600 px` entre sí para dejar espacio a los Niveles 2 y 3.
   - Coloca 3 nodos `Junction` pequeños (`4×4 px`, `#1F4E79`) sobre la columna vertebral como puntos de llegada.
   - Conecta cada caja de Nivel 1 hacia su `Junction` sobre la columna vertebral con **`Association`** $\rightarrow$ **`Line Style > Direct`**, grosor **`2 px`**, color `#1F4E79` (formando diagonales de ~60°).
4. **Dibuja las 18 causas secundarias (Nivel 2 — 3 horizontales por cada espina de Nivel 1):**
   - Sobre cada línea diagonal de Nivel 1, coloca 3 `Junction` espaciados verticalmente (uno por cada causa de Nivel 2).
   - A la izquierda de cada `Junction`, coloca una caja sin relleno (o relleno `#F5F7FA`, borde suave `#B4C8DC` `0.8 px`, fuente **`8.5 pt Bold`**, color `#1F4E79`) con la etiqueta del Nivel 2 (p. ej., `1.1 Sin protocolo intersemestral`).
   - Conecta cada caja de Nivel 2 horizontalmente hacia su `Junction` en la espina diagonal con **`Association`** $\rightarrow$ **`Line Style > Direct`**, grosor **`1.2 px`**, color `#1F4E79`.
5. **Dibuja las 36 subcausas raíz (Nivel 3 — 2 diagonales cortas por cada causa de Nivel 2):**
   - Encima o debajo de cada línea horizontal de Nivel 2, coloca 2 elementos **`Text`** (desde **`Common > Text`** — texto limpio sin marco, fuente **`7.5 pt Regular`**, color `#333333`) con cada subcausa raíz y su evidencia (`1.1.1 ... [E-10, AA-05]`).
   - Conecta cada `Text` de Nivel 3 hacia la caja o un `Junction` sobre la línea horizontal de su causa de Nivel 2 usando **`Association`** $\rightarrow$ **`Line Style > Direct`**, grosor **`0.8 px`**, color `#595959` (en ángulo corto de ~45°).
   - *Alternativa de alta legibilidad en EA 15.0:* si las 36 subcausas resultan densas al incrustar en hoja vertical A4 de LaTeX, agrupa cada par de subcausas de Nivel 3 en una etiqueta compacta alineada a la izquierda de su espina de Nivel 2 (máximo 2 líneas por subcausa) y gira la figura a página completa en horizontal (`\usepackage{pdflscape}`) o usa `width=\textwidth` a 300 DPI (`Scale Saved Bitmaps to: 300%`).
6. **Alineación y exportación limpia:**
   - Usa **`Layout > Alignment > Align Tops`** en las 3 categorías superiores y **`Align Bottoms`** en las 3 inferiores.
   - Verifica que ninguna línea cruce texto ni otra espina.
   - Exporta con **`Ctrl + T`** como `DRN/versionBob/diagrama_ishikawa_drn.png` (a `300%` en `Preferences > Diagram` por tener 3 niveles con texto compacto).

---

## 2. Diagrama de Objetivos de Negocio (*Business Objectives Model*) — `DRN` Sec. 1.3–1.4

### 2.1 Cómo debe quedar (estructura de 4 capas trazada 100 % al DRN Bob)

Siguiendo a **Wiegers & Beatty (Cap. 5)** y **Beatty & Chen (Cap. 4, *Objectives Model*)**, el diagrama conecta de izquierda a derecha (o de arriba hacia abajo) cuatro capas sin dejar ningún objetivo ni característica huérfana:

1. **Capa 1 — Problema de Negocio (Raíz):**  
   - `Problema Central: Gestión manual, fragmentada y sin continuidad intersemestral de apoyos en la UAT` (`NC-01` a `NC-04`).
2. **Capa 2 — Objetivos de Negocio (`OB-01` a `OB-04`):**
   - `OB-01: Eficiencia y validación centrada en la persona en adaptación de materiales`
   - `OB-02: Continuidad intersemestral de los apoyos académicos`
   - `OB-03: Acceso directo, autoidentificación voluntaria, difusión y fortalecimiento docente`
   - `OB-04: Control operativo del equipamiento en sitio y sustento estadístico institucional`
3. **Capa 3 — Métricas de Éxito (`ME-01` a `ME-04`, relación 1:1 con cada `OB`):**
   - `ME-01`: `<= 5 días hábiles (digital) / <= 10 (Braille/3D); >= 90% conformidad [TBD: AA-06, AA-15]` $\rightarrow$ mide `OB-01`
   - `ME-02`: `>= 90% expedientes renovados en las 2 primeras semanas [TBD: AA-02, AA-05, AA-14]` $\rightarrow$ mide `OB-02`
   - `ME-03`: `+40% solicitudes directas/semestre; >= 4 talleres docentes/periodo [TBD: AA-08]` $\rightarrow$ mide `OB-03`
   - `ME-04`: `100% bitácora y fallas digitales; diagnóstico/gestión <= 48 h hábiles [TBD: AA-11, AA-13]` $\rightarrow$ mide `OB-04`
4. **Capa 4 — Características Dentro del Alcance (`IN-01` a `IN-06`, trazabilidad exacta con DRN Tablas 4 y 8):**
   - `IN-01: Registro de solicitudes y consentimiento informado` $\rightarrow$ apoya a `OB-01`, `OB-03`
   - `IN-02: Viabilidad, validación directa, delegación y entrega` $\rightarrow$ apoya a `OB-01`
   - `IN-03: Expediente de Continuidad y autoidentificación (Censo)` $\rightarrow$ apoya a `OB-02`, `OB-03`
   - `IN-04: Notificación preventiva, talleres docentes UAT y referencia` $\rightarrow$ apoya a `OB-02`, `OB-03`
   - `IN-05: Encuesta de satisfacción y Concentrado Estadístico` $\rightarrow$ apoya a `OB-01`, `OB-04`
   - `IN-06: Bitácora en sitio (8:00–16:00 h) y gestión de contingencias` $\rightarrow$ apoya a `OB-01`, `OB-04`

#### Referencia visual de trazabilidad (Mermaid)

```mermaid
flowchart LR
    PROB["<b>Problema de Negocio</b><br/>Gestión manual, fragmentada y sin<br/>continuidad intersemestral en UAT<br/>(NC-01 a NC-04)"]

    OB1["<b>OB-01</b><br/>Eficiencia y validación<br/>centrada en la persona"]
    OB2["<b>OB-02</b><br/>Continuidad intersemestral<br/>de apoyos académicos"]
    OB3["<b>OB-03</b><br/>Acceso directo, difusión y<br/>fortalecimiento docente"]
    OB4["<b>OB-04</b><br/>Control de equipamiento y<br/>sustento estadístico"]

    ME1(["<b>ME-01</b><br/>&le;5 d digital / &le;10 d Braille-3D<br/>&ge;90% conformidad [TBD]"])
    ME2(["<b>ME-02</b><br/>&ge;90% expedientes renovados<br/>en 2 semanas [TBD]"])
    ME3(["<b>ME-03</b><br/>+40% solicitudes directas<br/>&ge;4 talleres docentes [TBD]"])
    ME4(["<b>ME-04</b><br/>100% digital en sitio/fallas<br/>atención &le;48 h hábiles [TBD]"])

    IN1["<b>IN-01</b><br/>Registro y consentimiento"]
    IN2["<b>IN-02</b><br/>Validación, producción y entrega"]
    IN3["<b>IN-03</b><br/>Expediente de Continuidad"]
    IN4["<b>IN-04</b><br/>Notificación preventiva y talleres"]
    IN5["<b>IN-05</b><br/>Satisfacción y Concentrado"]
    IN6["<b>IN-06</b><br/>Bitácora en sitio y contingencias"]

    PROB --> OB1 & OB2 & OB3 & OB4

    ME1 -.->|mide| OB1
    ME2 -.->|mide| OB2
    ME3 -.->|mide| OB3
    ME4 -.->|mide| OB4

    IN1 -->|apoya| OB1 & OB3
    IN2 -->|apoya| OB1
    IN3 -->|apoya| OB2 & OB3
    IN4 -->|apoya| OB2 & OB3
    IN5 -->|apoya| OB1 & OB4
    IN6 -->|apoya| OB1 & OB4
```

### 2.2 Cómo hacerlo paso a paso en Enterprise Architect 15.0.1514

Tienes **dos opciones nativas** en EA 15.0.1514 (usa la Opción A si el profesor pide estándar OMG BMM, o la Opción B si prefiere el formato visual clásico de Wiegers & Beatty):

#### Opción A (Estándar OMG nativo en EA 15.0): `Business Motivation Model (BMM)`

1. Clic derecho en `01_DRN_Negocio` $\rightarrow$ **`Add Diagram...`**.
2. En **Select From:** elige **`Strategy`** (o **`Business Modeling`**) $\rightarrow$ **`Business Motivation Model`** $\rightarrow$ **`Business Motivation`** $\rightarrow$ nombre `Diagrama_Objetivos_Negocio`.
3. En el **Toolbox** (`Ctrl + Shift + 3`), página **`BMM`**:
   - Arrastra 1 **`Assessment`** (o **`Influencer`**) a la izquierda para el **Problema de Negocio** (relleno `#FCE4D6`, borde `#C00000`).
   - Arrastra 4 **`Goal`** en la columna 2 para **`OB-01`** a **`OB-04`** (relleno `#EBF2FA`, borde `#1F4E79`).
   - Arrastra 4 **`Objective`** en la columna 3 para las métricas **`ME-01`** a **`ME-04`** (en OMG BMM, un `Objective` es una meta medible y acotada en tiempo que cuantifica a un `Goal`).
   - Arrastra 6 **`Strategy`** (o cambia al Toolbox `Extended > Requirements` y arrastra 6 **`Feature`**) en la columna 4 para **`IN-01`** a **`IN-06`**.
4. Conecta usando el **Quick Linker**:
   - Problema $\rightarrow$ cada `Goal (OB)` con conector **`Influences`** o **`Impacts`**.
   - Cada `Objective (ME)` $\rightarrow$ su `Goal (OB)` con conector **`Quantifies`** (etiqueta `mide`).
   - Cada `Feature/Strategy (IN)` $\rightarrow$ sus `Goal (OB)` correspondientes con conector **`Realizes`** o **`Dependency`** (etiqueta `apoya`), siguiendo la matriz exacta de arriba.
5. Selecciona todos los conectores $\rightarrow$ clic derecho $\rightarrow$ **`Line Style > Orthogonal - Square`** para que las líneas queden limpias y ordenadas.
6. Exporta con **`Ctrl + T`** como `DRN/versionBob/diagrama_objetivos_drn.png`.

#### Opción B (Estilo Wiegers & Beatty directo): `Extended > Requirements` + `Custom Draw Style`

1. `Add Diagram...` $\rightarrow$ **`Extended`** $\rightarrow$ **`Requirements`** $\rightarrow$ nombre `Diagrama_Objetivos_Negocio`.
2. Activa **`Enable Custom Draw Style`** (clic derecho en el fondo).
3. Del Toolbox **`Requirements`**:
   - Usa **`Issue`** para el Problema de Negocio.
   - Usa 4 **`Requirement`** (con estereotipo `Objetivo` y relleno `#EBF2FA`) para `OB-01` a `OB-04`.
   - Usa 4 **`Requirement`** (con estereotipo `Métrica` y forma ovalada/redondeada en `Custom Draw Style`) para `ME-01` a `ME-04`.
   - Usa 6 **`Feature`** (relleno blanco, borde `#1F4E79`) para `IN-01` a `IN-06`.
4. Conecta con **`Dependency`** (`mide` desde `ME` a `OB`) y **`Realization`** / **`Aggregation`** (`apoya` desde `IN` a `OB`) en estilo **`Orthogonal - Square`**.
5. Exporta con **`Ctrl + T`** como `DRN/versionBob/diagrama_objetivos_drn.png`.

---

## 3. Diagrama de Contexto del Sistema — `DRN` Sec. 2.2 (Figura 1)

### 3.1 Cómo debe quedar (corrección total frente a la imagen actual)

- **Centro:** círculo/óvalo sólido con el texto `Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (UAT)` (relleno `#EBF2FA`, borde `#1F4E79` `2px`).
- **Alrededor:** 5 cajas rectangulares sólidas para los 5 actores directos (`ROL-01` a `ROL-05`).
- **Flechas:** **flechas sólidas con punta sólida** (flujo de datos, NO líneas punteadas con triángulo hueco). Verificar cuidadosamente el sentido en **`ROL-02`** y **`ROL-04`** (estaban invertidas) y eliminar la palabra **`Mensual`** (`VAL-10`, `S2-P04`):

| Actor externo | Dirección exacta | Etiqueta literal en español |
| :--- | :---: | :--- |
| `Estudiante en situación de discapacidad (ROL-01)` | Actor $\rightarrow$ Sistema | `Autorización de Consentimiento, Solicitud de Apoyo, Material de Origen, Validación de Formato y Producto, Encuesta de Satisfacción` |
| `Estudiante en situación de discapacidad (ROL-01)` | Sistema $\rightarrow$ Actor | `Folio y Estado de Solicitud, Material Adaptado, Expediente de Continuidad, Avisos de Contingencia` |
| `Docente (ROL-02)` | Actor $\rightarrow$ Sistema | `Solicitud de Apoyo / Taller UAT, Material de Origen` |
| `Docente (ROL-02)` | Sistema $\rightarrow$ Actor | `Notificación Preventiva a Docente, Aviso de Material Adaptado / Taller` |
| `Coordinación de la UAT (ROL-03)` | Actor $\rightarrow$ Sistema | `Dictamen de Viabilidad, Acuerdo de Ajuste Validado, Enlace Externo, Gestión de Continuidad y Mantenimiento` |
| `Coordinación de la UAT (ROL-03)` | Sistema $\rightarrow$ Actor | `Alertas de Solicitudes y Consentimiento, Expedientes Activos, Concentrado Estadístico Semestral (anonimizado)` |
| `Administración de la UAT (ROL-04)` | Actor $\rightarrow$ Sistema | `Prioridad y Delegación, Registro de Bitácora en Sitio (8:00–16:00 h), Reporte de Contingencia de Equipo` |
| `Administración de la UAT (ROL-04)` | Sistema $\rightarrow$ Actor | `Solicitudes Validadas, Alertas de Consentimiento, Concentrado Estadístico Periódico (anonimizado)` |
| `Prestador de servicio social (ROL-05)` | Actor $\rightarrow$ Sistema | `Material Adaptado, Registro de Sesión Activa en Sitio, Reporte de Falla / Reparación Interna` |
| `Prestador de servicio social (ROL-05)` | Sistema $\rightarrow$ Actor | `Vista Técnica Restringida (Folio, Material de Origen y Acuerdo sin PII)` |

### 3.2 Cómo hacerlo paso a paso en Enterprise Architect 15.0.1514

1. Clic derecho en `01_DRN_Negocio` $\rightarrow$ **`Add Diagram...`**.
2. En **Select From:** selecciona **`Data Flow Diagrams`** (bajo `Extended` o `Analysis`) $\rightarrow$ **`Data Flow Diagram`** $\rightarrow$ nombre `Diagrama_Contexto_Sistema`.
3. Abre el **Toolbox** (`Ctrl + Shift + 3`), página **`Data Flow Diagrams`**:
   - Arrastra 1 elemento **`Process`** al centro del lienzo, agrándalo en forma circular/ovalada y nómbralo `Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (UAT)`.
   - Arrastra 5 elementos **`External`** alrededor del círculo central (2 a la izquierda: `ROL-01`, `ROL-02`; 3 a la derecha: `ROL-03`, `ROL-04`, `ROL-05`).
4. Conecta cada par Actor $\leftrightarrow$ Sistema con dos conectores **`Data Flow`** separados (uno de ida y otro de vuelta):
   - Arrastra la flecha del Quick Linker desde el **emisor** hacia el **receptor** y elige **`Data Flow`**.
   - Haz doble clic en cada conector **`Data Flow`** $\rightarrow$ campo **`Name`** $\rightarrow$ pega la etiqueta exacta en español de la tabla anterior.
   - Separa las dos flechas paralelas haciendo clic derecho en una flecha $\rightarrow$ **`Line Style > Bezier`** o **`Custom Line`** (`Ctrl + Q` para agregar un punto de quiebre suave y que las etiquetas nunca se encimen).
5. Comprueba en pantalla que **`ROL-02`** y **`ROL-04`** apunten en la dirección exacta de la tabla y que NO diga `Mensual`.
6. Exporta con **`Ctrl + T`** como `DRN/versionBob/diagrama_contexto_drn.png`.

---

## 4. Diagrama de Ecosistema Institucional — `DRN` Sec. 2.2 (Figura 2)

### 4.1 Cómo debe quedar (corrección crítica de `ROL-06` y nodos faltantes)

- **Centro (Frontera del Sistema — Entrega Inicial):** caja principal destacada (`#EBF2FA`, borde `#1F4E79` `2.5px`):  
  `Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (Plataforma Web UAT - FEI)`
- **Nodos externos de `ROL-06` (Dependencias universitarias — corregir DGTI de `ROL-07` a `ROL-06`):**
  1. `CENDHIU / PUEI / Dirección FEI (ROL-06 — Políticas, mantenimiento mayor e informes; DE-01)`  
     $\leftarrow$ línea punteada desde el Sistema: `Concentrado Estadístico (CU-10, AA-08) y gestión de mantenimiento mayor (CU-09, AA-11) [mediado por ROL-03]`
  2. `DGAE / Sistema de Ingreso Escolar y Censo UV (ROL-06 — Diferido a Entrega Subsecuente; DE-02, AA-01, AA-05)`  
     $\rightarrow$ línea punteada hacia el Sistema: `Aviso preventivo de admitidos EV-09 (bloqueado por AA-01)`
  3. `Infraestructura DGTI / Cuentas UV y WCAG (ROL-06 — SU-01, DE-04, PC-04, AA-12)` *(CORREGIR: era `ROL-07`)*  
     $\rightarrow$ línea punteada hacia el Sistema: `Autenticación institucional (ROL-01 a ROL-05) y lineamientos W3C/WCAG`
  4. `USBI (DGB) y Otras Facultades (ROL-06 — Instancia independiente; DE-03, AA-03, RN-08b)`  
     $\leftarrow$ línea punteada desde el Sistema: `Solo recomendación independiente (sin seguimiento articulado, VAL-09) y recuperación de impresoras prestadas`
  5. `ProFA — Programa de Formación de Académicos (ROL-06 — Fuera de alcance; OUT-07, AA-16)`  
     $\leftarrow$ línea punteada gris desde el Sistema: `Orientación informativa sin integración (S2-R1)`
- **Nodos externos adicionales obligatorios (mencionados en pie de Figura 2 del DRN):**
  6. `Hardware y Software Asistivo en Sitio (Impresoras Braille/3D, JAWS, NVDA, ZoomText — OUT-03, OUT-05)`  
     $\rightarrow$ línea punteada gris hacia el Sistema: `Registro humano de bitácora (CU-08) y fallas (CU-09) sin telemetría`
  7. `Aliados consultivos externos (p. ej., Sala Braille de la Escuela Normal — S2-P14)`  
     $\leftrightarrow$ línea punteada hacia el Sistema (vía `ROL-03`): `Consulta externa documentada en CU-03 (FA-02)`
  8. `Solicitante externo (ROL-07 — Condicionado a AA-10 / OUT-06)` *(caja con borde punteado gris fuera de frontera)*  
     $\rightarrow$ línea punteada gris con cruz o etiqueta: `Fuera de Entrega Inicial (EV-07 bloqueado por AA-10)`

### 4.2 Cómo hacerlo paso a paso en Enterprise Architect 15.0.1514

1. Clic derecho en `01_DRN_Negocio` $\rightarrow$ **`Add Diagram...`** $\rightarrow$ **`Extended > Custom`** $\rightarrow$ nombre `Diagrama_Ecosistema_Institucional`.
2. Activa **`Enable Custom Draw Style`** (clic derecho en el lienzo).
3. Dibuja la caja central con un elemento **`Component`** o **`Boundary`** (relleno `#EBF2FA`, borde sólido `#1F4E79` `2.5px`).
4. Arrastra 8 cajas alrededor (`Boundary` o `Component` en estilo plano de `Custom Draw Style`):
   - **Dependencias UV (`ROL-06`):** fondo blanco, borde sólido `#1F4E79` `1.5px`.
   - **Fuera de frontera / condicionados (`ProFA`, `Hardware/Software`, `ROL-07`):** fondo `#F5F7FA`, borde punteado `#595959`.
   - **Aliados consultivos externos (`Sala Braille`):** fondo `#F5F7FA`, borde sólido `#595959`.
5. Conecta cada caja con el conector **`Dependency`** (línea punteada con **punta abierta**, NUNCA `Realization` de triángulo hueco!) y asigna el estilo **`Line Style > Orthogonal - Square`** o **`Direct`**.
6. Agrega una **Leyenda** (`Common > Diagram Legend` en el Toolbox) que distinga: *Sistema (Entrega Inicial)*, *Dependencias UV (`ROL-06`)* y *Fuera de frontera / Diferido (`OUT`, `ROL-07`)*.
7. Exporta con **`Ctrl + T`** como `DRN/versionBob/diagrama_ecosistema_drn.png`.

---

## 5. Diagramas de Casos de Uso y Paquetes — `DRU` Sec. 2.4 (Figuras 1 a 4)

### 5.1 Reglas UML 2.5.1 obligatorias para los 4 diagramas

- **Regla de `«extend»` (OMG UML 2.5.1, Sec. 18.1.3.3):** la flecha punteada con punta abierta SIEMPRE sale del **caso extensor** y apunta hacia el **caso base**, con un **Punto de Extensión** explícito en el caso base.
- **Nombres oficiales exactos (Línea Base Bob):**
  - `CU-01: Solicitar ajuste razonable`
  - `CU-02: Solicitar apoyo docente` *(corregir: decía "Dar apoyo docente")*
  - `CU-03: Validar solicitud`
  - `CU-04: Delegar solicitud`
  - `CU-05: Elaborar material adaptado`
  - `CU-06: Revisar material adaptado`
  - `CU-07: Dar continuidad intersemestral`
  - `CU-08: Registrar uso presencial`
  - `CU-09: Gestionar contingencia técnica` *(corregir: decía "Registrar contingencia técnica")*
  - `CU-10: Generar concentrado estadístico`

### 5.2 Contenido exacto de cada diagrama

#### Figura 1 (`paquete1_recepcion_continuidad.png`) — Paquete 1: Recepción y Continuidad
- **Actores:** `Estudiante en situación de discapacidad (ROL-01)` (izquierda), `Docente (ROL-02)` (izquierda), `Coordinación de la UAT (ROL-03)` (derecha).
- **Casos de uso dentro del límite del sistema (`System Boundary`):** `CU-01`, `CU-02`, `CU-07`.
- **Asociaciones sólidas:**
  - `ROL-01` — `CU-01`, `CU-07`
  - `ROL-02` — `CU-02`, `CU-07` *(recibe notificación preventiva)*
  - `ROL-03` — `CU-07`
- **Relación `«extend»`:** **`CU-01` $\xrightarrow{\text{«extend»}}$ `CU-07`** | Punto de extensión en `CU-07`: `FA-01 (nuevo apoyo)`.

#### Figura 2 (`paquete2_produccion_validacion.png`) — Paquete 2: Producción y Validación
- **Actores:** `Coordinación de la UAT (ROL-03)` (izquierda), `Administración de la UAT (ROL-04)` (izquierda), `Prestador de servicio social (ROL-05)` (izquierda), `Estudiante en situación de discapacidad (ROL-01)` (derecha), **`Docente (ROL-02)` (derecha — AGREGAR para `FA-04` talleres docentes)**.
- **Casos de uso dentro del límite del sistema:** `CU-03`, `CU-04`, `CU-05`, `CU-06` y referencia externa (link desde Paquete 3) a `CU-09: Gestionar contingencia técnica`.
- **Asociaciones sólidas:**
  - `ROL-03` — `CU-03`
  - `ROL-01` — `CU-03` (validación de formato), `CU-06` (revisión de producto)
  - `ROL-02` — `CU-03` *(etiqueta `(FA-04 talleres)`)*
  - `ROL-04` — `CU-04`
  - `ROL-05` — `CU-05`
- **Relación `«extend»`:** **`CU-09` $\xrightarrow{\text{«extend»}}$ `CU-05`** | Punto de extensión en `CU-05`: `EX-01 (falla de equipo)`.

#### Figura 3 (`paquete3_sitio_reportes.png`) — Paquete 3: Operación en Sitio y Reportes
- **Actores:** `Administración de la UAT (ROL-04)` (izquierda), `Prestador de servicio social (ROL-05)` (izquierda), `Estudiante en situación de discapacidad (ROL-01)` (derecha), `Coordinación de la UAT (ROL-03)` (derecha).
- **Casos de uso dentro del límite del sistema:** `CU-08`, `CU-09`, `CU-10`.
- **Asociaciones sólidas:**
  - `ROL-04` — `CU-08`, `CU-09`, `CU-10`
  - `ROL-05` — `CU-08`, `CU-09`
  - `ROL-01` — `CU-08`
  - `ROL-03` — `CU-09`, `CU-10`
- **Relación `«extend»`:** **`CU-09` $\xrightarrow{\text{«extend»}}$ `CU-08`** | Punto de extensión en `CU-08`: `FA-02 (anomalía en devolución)`.

#### Figura 4 (`diagrama_paquetes_cu.png`) — Arquitectura de Paquetes de Casos de Uso
- **Exactamente 3 paquetes UML (sin elementos residuales `+ Use Case1` ni íconos vacíos `+`):**
  - `Paquete 1: Recepción y Continuidad` $\rightarrow$ contiene `CU-01`, `CU-02`, `CU-07`.
  - `Paquete 2: Producción y Validación` $\rightarrow$ contiene `CU-03`, `CU-04`, `CU-05`, `CU-06`.
  - `Paquete 3: Operación en Sitio y Reportes` $\rightarrow$ contiene `CU-08`, `CU-09`, `CU-10`.
- **Dependencia exacta entre paquetes:** flecha punteada con punta abierta desde **`Paquete 3` $\rightarrow$ `Paquete 2`** con etiqueta **`«extend» (CU-09 extiende a CU-05 en EX-01)`**.

### 5.3 Cómo hacerlos paso a paso en Enterprise Architect 15.0.1514

1. **Crea primero los 5 actores una sola vez** en `02_DRU_Usuario > Actores_Compartidos` (usando `UML Behavioral > Use Case` o `Add Element > Actor`). En todos los diagramas, arrástralos desde el **Browser** seleccionando **`Link`** (nunca dupliques actores).
2. **Para cada Paquete (Figs. 1, 2 y 3):**
   - Clic derecho en el paquete correspondiente $\rightarrow$ **`Add Diagram...`** $\rightarrow$ **`UML Behavioral > Use Case`**.
   - Del Toolbox **`Use Case`**, arrastra **`System Boundary`** para encerrar los óvalos del paquete y ponle el nombre del paquete.
   - Arrastra los elementos **`Use Case`** con los nombres oficiales exactos.
   - En Paquete 2, para incluir `CU-09`, arrástralo desde `Paquete_3_Operacion_Sitio_Reportes` en el **Browser** como **`Link`** (EA mostrará automáticamente `(from Paquete 3...)` indicando que es referencia externa!).
3. **Para crear cada relación `«extend»` con Punto de Extensión (CRÍTICO en EA 15.0):**
   - Haz clic en el caso **extensor** (`CU-01` en Paq. 1; `CU-09` en Paq. 2 y Paq. 3).
   - Arrastra el **Quick Linker** (flechita superior derecha del óvalo) hasta el caso **base** (`CU-07`, `CU-05`, `CU-08`) y selecciona **`Extend`**.
   - Haz clic derecho en el caso **base** $\rightarrow$ **`Advanced > Edit Extension Points`** $\rightarrow$ botón **`New`** $\rightarrow$ escribe el punto exacto (`FA-01 (nuevo apoyo)`, `EX-01 (falla de equipo)`, `FA-02 (anomalía en devolución)`) $\rightarrow$ **`OK`**.
   - Haz clic derecho sobre la flecha **`«extend»`** $\rightarrow$ **`Advanced > Set Extension Point`** $\rightarrow$ marca el punto recién creado $\rightarrow$ **`OK`**.
   - Verifica en el caso base (`Ctrl + Shift + Y` $\rightarrow$ `Show Extension Points`) que el punto de extensión sea visible.
4. **Para la Figura 4 (`diagrama_paquetes_cu.png`):**
   - Clic derecho en `02_DRU_Usuario` $\rightarrow$ **`Add Diagram...`** $\rightarrow$ **`UML Structural > Package`**.
   - **Antes de dibujar**, abre el **Browser** y elimina con **`Ctrl + Delete`** cualquier elemento basura (`Use Case1`, boundaries vacíos o paquetes duplicados) dentro de los 3 paquetes.
   - Arrastra los 3 paquetes desde el **Browser** al diagrama como **`Link`**.
   - Presiona **`F5` (`Diagram Properties`)** $\rightarrow$ pestaña **`Elements`** $\rightarrow$ marca **`Package Contents`** (así EA lista automáticamente los `CU` reales dentro de cada paquete sin nada corrupto!).
   - Arrastra el **Quick Linker** desde **`Paquete 3`** hacia **`Paquete 2`** $\rightarrow$ **`Dependency`** $\rightarrow$ doble clic en la flecha $\rightarrow$ `Stereotype = extend`, `Name = CU-09 extiende a CU-05 en EX-01`.
5. Acomoda actores a izquierda y derecha para evitar cruces de líneas sobre los óvalos y exporta los 4 diagramas con **`Ctrl + T`**.

---

## 6. Modelo Conceptual del Dominio (12 Entidades) — `DRU` Fig. 5 y `DRS` Fig. 1

### 6.1 Cómo debe quedar (sin tipos de C#, con `EquipoEspecializado` y 15 asociaciones exactas)

> **Regla metodológica (Larman Cap. 9; DRU Sec. 4.1):** Un modelo conceptual **no lleva tipos de implementación** (`int`, `string`, `bool`, `DateTime`, `TimeSpan`, `List<...>`) **ni compartimento de operaciones/propiedades (`«property»`)**. Debe ser idéntico para **DRU Figura 5** y **DRS Figura 1** (reemplazando el cuadro vacío `\framebox` del DRS).

#### Las 12 clases conceptuales y sus atributos exactos

| # | Nombre exacto de la clase | Atributos conceptuales (sin tipos de código) |
| :-: | :--- | :--- |
| 1 | `SolicitudDeApoyo` | `FolioSolicitud`, `FechaSolicitud`, `RolSolicitante`, `MedioContacto`, `EntidadAcademica`, `ProgramaEducativo`, `ExperienciaEducativa`, `CategoriaServicio`, `DescripcionNecesidad`, `PreferenciasFormato`, `EstadoSolicitud` *(9 estados)* |
| 2 | `AutorizacionDeConsentimiento` | `IdConsentimiento`, `IdentificacionEstudiante`, `FechaHoraAutorizacion`, `AceptacionAvisoPrivacidad`, `AutorizacionTransferenciaDocentes` |
| 3 | `MaterialDeOrigen` | `IdMaterialOrigen`, `TipoInsumoOriginal`, `ArchivoOEnlaceOrigen`, `EspecificacionesTecnicas` |
| 4 | `AcuerdoDeAjusteValidado` | `IdAcuerdo`, `DictamenViabilidad`, `MotivoInviabilidadYOrientacion`, `SugerenciaTecnicaUAT`, `FormatoValidadoEstudiante`, `ConfirmacionEstudiante`, `EnlaceExternoOAliado`, `NivelPrioridad`, `TiempoEstimadoEntrega`, `PrestadorAsignado` |
| 5 | `MaterialAdaptado` | `IdMaterialAdaptado`, `ArchivoOReferenciaEntrega`, `FechaConclusion`, `NotasTecnicas`, `ConformidadEstudiante`, `ObservacionesRetroalimentacion` *(equipo por asociación a `EquipoEspecializado`)* |
| 6 | `EncuestaDeSatisfaccion` | `IdEncuesta`, `ServicioUtilizado`, `ValoracionSatisfaccion`, `ComentariosMejora`, `AceptacionUsoEstadistico` |
| 7 | `ExpedienteDeContinuidad` | `IdExpediente`, `MatriculaEstudiante`, `ProgramaEducativo`, `CondicionFuncionalDeclarada`, `PeriodoEscolarVigente`, `CargaAcademicaSemestral`, `EstadoExpediente` *(2 estados)* |
| 8 | `NotificacionPreventivaADocente` | `IdNotificacion`, `ExperienciaEducativa`, `PeriodoEscolar`, `EspecificacionesAjusteValidado`, `InvitacionTalleresUAT` |
| 9 | **`EquipoEspecializado`** *(12.ª entidad — AGREGAR)* | `IdEquipoEspecializado`, `NombreOTipoEquipo`, `CategoriaRecurso`, `RegionAdscripcion`, `EstadoEquipo` *(3 estados: `Disponible`, `En uso en sitio`, `En revisión / mantenimiento`)* |
| 10 | `ReporteDeContingenciaDeEquipo` | `IdReporteContingencia`, `RegionReporte`, `ResponsableReporte`, **`FechaHoraDeteccion`**, **`FechaHoraDiagnosticoResolucion`** *(ME-04)*, `ObservacionesFalla`, `ViaAtencionTecnica`, `AccionContingencia` *(equipo y solicitudes por asociación a `EquipoEspecializado` y `SolicitudDeApoyo`)* |
| 11 | `RegistroDeBitacoraEnSitio` | `NumeroConsecutivo`, `FechaUso`, `NombreUsuario`, `IdentificacionUsuario`, `EntidadODependencia`, **`HoraEntrada`**, **`HoraSalida`** *(RN-10a: 8:00–16:00)*, `ModalidadAcompanamiento`, **`VerificacionDevolucion`** *(RN-10d; equipo por asociación a `EquipoEspecializado`)* |
| 12 | `ConcentradoEstadisticoDeServicios` | `IdConcentrado`, **`TipoCortePeriodico`** *(VAL-10)*, `PeriodoReportado`, `TotalUsuariosPorEntidad`, `FrecuenciaServiciosYTiempos`, `TotalSesionesSitioEIncidencias`, `ResumenEncuestasSatisfaccion` *(0 campos PII)* |

#### Las 15 asociaciones y multiplicidades exactas

| Clase origen (A) | Mult. A | Etiqueta de asociación | Mult. B | Clase destino (B) | Tipo de conector |
| :--- | :---: | :--- | :---: | :--- | :--- |
| `AutorizacionDeConsentimiento` | `0..1` | `respalda` | `1..*` | `SolicitudDeApoyo` | `Association` (sólida) |
| `SolicitudDeApoyo` | `1` | `incluye` | `0..1` | `MaterialDeOrigen` | `Association` (sólida) |
| `SolicitudDeApoyo` | `1` | `formaliza en CU-03/04` | `0..1` | `AcuerdoDeAjusteValidado` | `Association` (sólida) |
| `AcuerdoDeAjusteValidado` | `1` | `guía en CU-05` | `0..*` | `MaterialAdaptado` | `Association` (sólida) |
| `SolicitudDeApoyo` | `1` | `evalúa en CU-06` | `0..1` | `EncuestaDeSatisfaccion` | `Association` (sólida) |
| `ReporteDeContingenciaDeEquipo` | `0..*` | `afecta en CU-09` | `0..*` | `SolicitudDeApoyo` | `Association` (sólida) |
| `ExpedienteDeContinuidad` | `1` | `conserva historial` | `0..*` | `AcuerdoDeAjusteValidado` | `Association` (sólida) |
| `ExpedienteDeContinuidad` | `1` | `genera en CU-07` | `0..*` | `NotificacionPreventivaADocente` | `Association` (sólida) |
| `MaterialAdaptado` | `0..*` | `emplea en CU-05` | `0..1` | `EquipoEspecializado` | `Association` (sólida) |
| `ReporteDeContingenciaDeEquipo` | `0..*` | `reporta en CU-09` | `1` | `EquipoEspecializado` | `Association` (sólida) |
| `RegistroDeBitacoraEnSitio` | `0..*` | `registra uso en CU-08` | `1` | `EquipoEspecializado` | `Association` (sólida) |
| `ConcentradoEstadisticoDeServicios` | `1` | `consolida CU-10` | `0..*` | `SolicitudDeApoyo` | `Dependency` (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `resume anónim.` | `0..*` | `EncuestaDeSatisfaccion` | `Dependency` (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `agrega CU-08` | `0..*` | `RegistroDeBitacoraEnSitio` | `Dependency` (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `contabiliza` | `0..*` | `ReporteDeContingenciaDeEquipo` | `Dependency` (`«use»`) |

### 6.2 Cómo hacerlo paso a paso en Enterprise Architect 15.0.1514

1. Clic derecho en `02_DRU_Usuario` $\rightarrow$ **`Add Diagram...`** $\rightarrow$ **`UML Structural > Class`** $\rightarrow$ nombre `Modelo_Conceptual_Dominio`.
2. **Configura primero el diagrama en modo conceptual (oculta tipos de código y operaciones):**
   - Presiona **`F5`** (`Diagram Properties`).
   - En la pestaña **`Elements`**:
     - Cambia **`Show Attribute Detail`** a **`Name Only`** (esto oculta `int`, `string`, `DateTime`, etc. automáticamente).
     - Desmarca **`Show Element Stereotypes`** (si no necesitas estereotipos en las cajas).
   - En la pestaña **`Features`**:
     - Desmarca **`Show Operations`** (o elimina por completo las operaciones `«property»` de cada clase!).
     - Desmarca **`Show Visibility Indicators`** (para quitar los símbolos `+`/`-` de programación si deseas un modelo conceptual aún más limpio).
   - Haz clic en **`OK`**.
3. **Crea o limpia las 12 clases:**
   - Si partes del diagrama anterior: selecciona cada clase $\rightarrow$ presiona **`F10`** (`Operations`) y borra **todas** las operaciones `«property»`; luego presiona **`F9`** (`Attributes`), elimina los tipos C# y agrega/renombra los atributos faltantes (`FechaHoraDeteccion`, `FechaHoraDiagnosticoResolucion`, `VerificacionDevolucion`, `TipoCortePeriodico`).
   - Agrega la 12.ª clase desde el Toolbox **`Class`**: **`EquipoEspecializado`** con sus 5 atributos exactos.
   - Si alguna clase sigue mostrando un compartimento inferior vacío, selecciónala $\rightarrow$ **`Ctrl + Shift + Y`** (`Feature and Compartment Visibility`) $\rightarrow$ desmarca las casillas de **`Operation Visibility`**.
4. **Configura las 15 asociaciones con multiplicidades exactas:**
   - Para las 11 asociaciones sólidas, usa **`Association`** (sin flecha de navegabilidad obligatoria).
   - Haz doble clic en cada conector:
     - Pestaña **`General`**: escribe el verbo exacto en **`Name`** (p. ej., `respalda`).
     - Pestaña **`Source Role`**: elige **`Multiplicity`** exacta de Clase A (p. ej., `0..1`).
     - Pestaña **`Target Role`**: elige **`Multiplicity`** exacta de Clase B (p. ej., `1..*`).
   - Para las 4 relaciones de `ConcentradoEstadisticoDeServicios`, usa **`Dependency`**, con `Stereotype = use`, y pon las multiplicidades (`1` y `0..*`) o etiqueta clara del verbo.
5. Usa **`Line Style > Orthogonal - Square`** en todas las líneas para lograr una cuadrícula de 3 columnas (Izquierda: `Autorizacion`, `Expediente`, `Notificacion`; Centro: `MaterialDeOrigen`, `SolicitudDeApoyo`, `Acuerdo`, `MaterialAdaptado`; Derecha: `RegistroBitacora`, `Concentrado`, `Encuesta`, `ReporteContingencia`, `EquipoEspecializado`).
6. Exporta con **`Ctrl + T`** y guarda una copia idéntica en `DRU/versionBob/modelo_conceptual_dominio.png` y en `DRS/versionBob/modelo_conceptual_dominio.png`.

---

## 7. Diagrama de Estados del Dominio (Recomendado para `DRU` Sec. 4.1 y `DRS` Sec. 4.1)

### 7.1 Cómo debe quedar (trazado 100 % a `DRU` Tabla 17 y `DRS` Tabla 14)

Este diagrama hace visualmente verificables los **3 ciclos de vida** de la Línea Base Bob (puedes presentarlo en 1 diagrama con 3 regiones o en 3 subdiagramas limpios):

#### A. Ciclo de vida de `Solicitud de Apoyo` (9 estados)

```mermaid
stateDiagram-v2
    [*] --> PendienteConsentimiento : CU-02 (Docente para alumno)
    [*] --> EnEsperaEvaluacion : CU-01 (Estudiante) / CU-02 FA-01 (Taller)

    PendienteConsentimiento : Pendiente de consentimiento del estudiante
    EnEsperaEvaluacion : En espera de evaluación y validación
    NoViable : No viable técnicamente / Orientada
    ValidadaEstudiante : Validada por el estudiante
    EnElaboracion : En elaboración
    EnContingencia : En contingencia por falla de equipo
    ListaRevision : Lista para revisión del estudiante
    EnReajuste : En reajuste por retroalimentación
    EntregadaValidada : Entregada y validada

    PendienteConsentimiento --> EnEsperaEvaluacion : CU-03 FA-03 [RN-02a consentimiento escrito]
    EnEsperaEvaluacion --> NoViable : CU-03 FA-01 [RN-06 excede capacidad / ProFA]
    EnEsperaEvaluacion --> ValidadaEstudiante : CU-03 p.4 [RN-01a confirma ROL-01]
    EnEsperaEvaluacion --> EntregadaValidada : CU-03 FA-04 [Taller docente UAT concluido]
    ValidadaEstudiante --> EnElaboracion : CU-04 [RN-05 prioridad, RN-03c delegación]
    EnElaboracion --> EnContingencia : CU-05 EX-01 / CU-09 [RN-08a falla no resuelta]
    EnContingencia --> EnElaboracion : CU-09 FA-02 [Equipo reparado o sustituido]
    EnContingencia --> NoViable : CU-09 FA-02 [Irreparable en periodo]
    EnElaboracion --> ListaRevision : CU-05 [EV-03 Material Adaptado registrado]
    ListaRevision --> EnReajuste : CU-06 FA-01 [RN-01b solicita correcciones]
    EnReajuste --> ListaRevision : CU-05 FA-01 [Nueva versión registrada]
    ListaRevision --> EntregadaValidada : CU-06 [RN-01b conformidad + RN-07 encuesta]
    NoViable --> [*]
    EntregadaValidada --> [*]
```

#### B. Ciclo de vida de `Equipo Especializado` (3 estados)
- `[*] --> Disponible`
- `Disponible --> En uso en sitio` : `CU-08 p.4 [RN-10a 08:00–16:00 h]`
- `En uso en sitio --> Disponible` : `CU-08 p.7 [RN-10d devolución íntegra]`
- `En uso en sitio --> En revisión / mantenimiento` : `CU-08 FA-02 / CU-09 [Anomalía detectada]`
- `Disponible --> En revisión / mantenimiento` : `CU-05 EX-01 / CU-09 [Falla en elaboración]`
- `En revisión / mantenimiento --> Disponible` : `CU-09 FA-01 (interna) / CU-09 FA-02 (CENDHIU)`

#### C. Ciclo de vida de `Expediente de Continuidad` (2 estados)
- `[*] --> Continuidad activa en semestre` : `CU-01 FA-03 [Autoriza aviso docente]`
- `[*] --> Continuidad activa (reserva ante docentes)` : `CU-01 FA-03 [Reserva aviso docente, RN-02b]`
- `Continuidad activa en semestre <--> Continuidad activa (reserva ante docentes)` : `CU-07 p.5–6 / FA-02 [Cambio de preferencia]`

### 7.2 Cómo hacerlo paso a paso en Enterprise Architect 15.0.1514

1. Clic derecho en `02_DRU_Usuario` $\rightarrow$ **`Add Diagram...`** $\rightarrow$ **`UML Behavioral > StateMachine`** $\rightarrow$ nombre `Diagrama_Estados_Dominio`.
2. Del Toolbox **`State`**, arrastra:
   - **`Initial`** (círculo negro) y **`Final`** (círculo con anillo).
   - **`State`** para cada estado exacto con sus nombres nominales literales de `DRU Tabla 17`.
   - Opcional: encierra cada una de las 3 máquinas de estado dentro de un **`Boundary`** etiquetado (`A. Solicitud de Apoyo`, `B. Equipo Especializado`, `C. Expediente de Continuidad`).
3. Conecta los estados usando **`Transition`** (flecha sólida con punta abierta):
   - Haz doble clic en cada transición $\rightarrow$ pestaña **`Constraints`** (para escribir la guarda `[RN-02a]`) y pestaña **`Triggers`** o campo **`Name`** (para el evento `CU-03 FA-03`).
4. Usa `Line Style > Orthogonal - Rounded` para que las transiciones queden limpias y sin cruces.
5. Exporta con **`Ctrl + T`** como `DRU/versionBob/diagrama_estados_dominio.png`.

---

## 8. Prototipos de Baja Fidelidad (`Wireframes`) — `DRS` Sec. 7.2.1 (Figuras 2 a 6)

### 8.1 Reglas generales en Enterprise Architect 15.0.1514 para las 5 pantallas

1. En `03_DRS_Prototipos`, crea cada pantalla con **`Add Diagram...`** $\rightarrow$ **`Wireframing > Webpage`** (en la perspectiva `UX` o `All Perspectives`).
2. Controles exactos del Toolbox **`Webpage Wireframe`** en EA 15.0.1514:
   - **`Client Area`** (marco de página web con barra de título en español).
   - **`Header`**, **`Label`**, **`Text Field`**, **`Combobox`**, **`Check Box`**, **`Radio Button`**, **`Button`**, **`Panel`**, **`Table`**, **`Breadcrumbs`** (ideal para la barra de estados de Pantalla 5) y **`Dialog`** (desde el Toolbox **`Dialog Wireframe`**).
3. **Cómo eliminar `Cell Content 1/2/3` en las tablas de Wireframing en EA 15.0:**
   - Haz clic en el elemento **`Table`** $\rightarrow$ presiona **`Alt + Enter`** (`Properties`) o abre la ventana **`Properties`** (`Ctrl + 2`) $\rightarrow$ pestaña **`Tags`** (`Tagged Values`).
   - Edita el valor de **`Columns`** y **`Data`** (haciendo clic en el botón **`...`**) para escribir encabezados y filas reales en español.
4. **Cero inglés y cero texto de plantilla** en ninguna pantalla (`Search`, `Cancel`, `OK`, `Card content`, `More`, `Cell Content`, `Lucy`).
5. **Solo estados oficiales de `DRU Tabla 17`** en todas las pantallas.

### 8.2 Especificación exacta por pantalla

#### Pantalla 1 — `PantallaCU-01.png` (`CU-01: Solicitar ajuste razonable`)
- **Título en `Client Area`:** `CU-01: Solicitar ajuste razonable`
- **Sección 1 — Aviso de privacidad y consentimiento (`RS-01-01`, `RS-01-06`):**
  - `Panel`: texto breve del aviso de privacidad institucional (`DOC-48`).
  - `Check Box`: `Otorgo mi Autorización de Consentimiento por escrito (obligatorio)`.
  - `Check Box` (mostrado **inactivo/gris** antes de marcar el consentimiento): `Autorizar notificación preventiva de ajustes a mis docentes (RN-02b)`.
- **Sección 2 — Datos de la solicitud (`RS-01-04`, `RS-01-03`):**
  - `Text Field`: `Identificación / Nombre`, `Medio de contacto`.
  - `Combobox` (sin botones `Search`): `Entidad académica`, `Programa educativo`, `Categoría de servicio requerido`.
  - `Text Field` multilínea: `Descripción funcional de la necesidad (sin diagnósticos médicos, fotos ni videos — RN-03a/03b)`.
  - `Text Field`: `Preferencias iniciales de formato`.
  - Control de carga: `Material de Origen (opcional)` + botón `Adjuntar archivo` + `Check Box`: `Solicitar orientación sin adjuntar archivo (FA-04)`.
- **Sección 3 — Confirmación (`RS-01-07`, `RS-01-09`):**
  - `Panel`: `Resumen de solicitud y consentimiento`.
  - Dos `Button`: **`Confirmar registro`** y **`Cancelar (descartar datos)`**.

#### Pantalla 2 — `PantallaCU-03.png` (`CU-03: Validar solicitud — Vista ROL-03`)
- **Título en `Client Area`:** `CU-03: Evaluar viabilidad y validar solicitud (Coordinación UAT — ROL-03)`
- **Eliminar por completo:** `Card content`, `More` y el botón prohibido `Marcar validada por el estudiante` (viola `RN-01a` / `RS-03-02`).
- **Controles obligatorios:**
  - `Panel` de lectura: Folio, solicitante, servicio y estado actual (`En espera de evaluación y validación`).
  - `Radio Button`: `Viable técnicamente en la UAT` / `No viable por capacidad física (FA-01)`.
  - `Text Field`: `Sugerencia técnica de formato para consulta con ROL-01`.
  - `Panel` (`Dictamen no viable — FA-01`, `RS-03-01`): `Motivo técnico y alternativas de orientación (obligatorio si no viable)`.
  - `Panel` (`Enlace con dependencia o aliado consultivo — FA-02`, `RS-03-04`): `Instancia (CENDHIU, PUEI, FEI, Sala Braille)`, `Medio`, `Acuerdo`.
  - `Panel` (`Modalidad taller/asesoría docente — FA-04`, `RS-03-05`): botón `Acordar fecha/modalidad y cerrar taller docente con ROL-02`.
  - Botón principal: **`Enviar propuesta de formato a ROL-01 para validación directa`**.

#### Pantalla 3 — `PantallaCU-04.png` (`CU-04: Delegar solicitud — Vista ROL-04`)
- **Título en `Client Area`:** `CU-04: Priorizar y delegar solicitud (Administración UAT — ROL-04)`
- **Tabla de cola (`Table`, sin `Cell Content`):** columnas `Folio | Servicio | Estado | Prioridad`, con filas reales en español (p. ej., `UAT-2026-0014 | Examen accesible (texto plano) | Validada por el estudiante | Alta`).
- **Panel de asignación (`RS-04-01` a `RS-04-03`):**
  - `Combobox` de prioridad: `Alta (clases/exámenes próximos)`, `Media (ordinaria)`, `Baja (libros/web)`.
  - `Text Field`: **`Tiempo estimado de entrega (días hábiles)`** *(reemplaza `Fecha límite`)*.
  - `Combobox` de prestador (sin nombre informal `Lucy`): `Prestador de servicio social #1 (Carga activa: 2 solicitudes)`, `Prestador de servicio social #2 (Carga activa: 1 solicitud)`.
  - Nota informativa visible: `Al delegar, ROL-05 solo verá folio, Material de Origen y formato acordado sin PII (RN-03c, PC-01)`.
  - `Button`: **`Guardar acuerdo y delegar a ROL-05`**.

#### Pantalla 4 — `PantallaCU-05.png` (`CU-05: Elaborar material adaptado — Vista Técnica Restringida ROL-05`)
- **Título en `Client Area`:** `CU-05: Elaborar material adaptado — Vista Técnica Restringida (ROL-05)`
- **Regla de privacidad (`PC-01`, `RS-04-02`):** **0 campos de PII** (sin nombre, matrícula, correo, teléfono ni condición del estudiante).
- **Controles obligatorios:**
  - `Panel` superior: `Folio: UAT-2026-0014`, `Formato validado: Texto plano .txt sin formato`, `Prioridad: Alta`, `Tiempo estimado de entrega: 3 días hábiles` *(eliminar `Unidades` y `Fecha limite`)*.
  - `Button` / enlace: **`Descargar Material de Origen`** (`RS-04-02`).
  - `Panel` de solo lectura: **`Observaciones de reajuste del estudiante (FA-01 — sin PII)`** (`RS-05-03`).
  - Carga de entrega: `Material Adaptado (archivo o referencia física)` + `Combobox` `Equipo Especializado utilizado` + `Text Field` `Notas técnicas`.
  - Dos botones de acción:
    - **`Registrar entrega (pasar a “Lista para revisión del estudiante”)`** (`RS-05-01`).
    - **`Reportar falla de equipo (activar CU-09)`** (`EX-01`, `RS-05-02` — obligatorio para el guion de evaluación del DRS).

#### Pantalla 5 — `PantallaCU-07CU-03.png` (`ROL-01: Seguimiento, Confirmación de Formato y Continuidad`)
- **Título en `Client Area`:** `Seguimiento de solicitudes, validación de formato (CU-03) y continuidad (CU-07)` *(CORREGIR: decía `CU-02 consultar seguimiento`)*.
- **Tabla de solicitudes (`Table`):** encabezados exactos **`Folio | Solicitud | Estado`** *(CORREGIR: decía `Estado | Solicitud | Estado`)*, con filas como `UAT-2026-0014 | Examen de Álgebra | En espera de evaluación y validación`.
- **Barra de progreso (`Breadcrumbs` o 5 pasos exactos de `DRU Tabla 17`):**
  1. `En espera de evaluación y validación`
  2. `Validada por el estudiante`
  3. `En elaboración`
  4. `Lista para revisión del estudiante`
  5. `Entregada y validada`
- **Acción de validación directa (`CU-03` paso 4, `RS-03-02`):**
  - `Panel`: `Propuesta técnica recibida: Archivo .txt sin formato` + `Button`: **`Confirmar formato acordado (CU-03)`**.
- **Preferencia de continuidad y privacidad (`CU-07`, `RN-02b`, `RS-07-01`):**
  - `Check Box` / interruptor: `Autorizar notificación preventiva a mis docentes del semestre` (o `Reservar notificación ante docentes`).
- **Cuadro de diálogo inferior (`Dialog` en español):**
  - Texto claro: `¿Confirmas el cambio de preferencia de notificación preventiva a docentes?`
  - Botones en español: **`Cancelar`** y **`Confirmar`** *(eliminar `Cancel`, `OK` y el `?` sin mensaje)*.

---
## 9. Lista de Verificación Final Antes de Entregar los 15 Archivos

- [ ] `Diagram Frames > Saved Images` desactivado en `Start > Appearance > Preferences > Diagram` (cero cabeceras `analysis ...` de EA).
- [x] Exportación a `200%`–`300%` en `PNG` (o vectorial) mediante `Publish > Diagram Image > Save > Save to File` (`Ctrl + T`).
- [ ] Diagrama de Ishikawa a 3 niveles (`DRN` Sec. 1.2) con cabeza del pez, 6 categorías (Nivel 1), 18 causas secundarias (Nivel 2) y 36 subcausas raíz específicas (Nivel 3) trazadas a evidencia Bob.
- [ ] Diagrama de Objetivos (`DRN` Sec. 1.3–1.4) con las 4 capas completas (`Problema` $\rightarrow$ `OB-01..04` $\leftarrow$ `ME-01..04` $\leftarrow$ `IN-01..06`).
- [x] Diagrama de Contexto (`DRN` Fig. 1) con flechas sólidas en dirección correcta (`ROL-02` y `ROL-04` corregidos) y `Concentrado Estadístico Periódico`.
- [x] Diagrama de Ecosistema (`DRN` Fig. 2) con `DGTI` corregido a `ROL-06`, `USBI` independiente, `Sala Braille` y `ROL-07` condicionado.
- [x] Paquetes 1, 2 y 3 (`DRU` Figs. 1–3) con las 3 relaciones `«extend»` apuntando de extensor a base y puntos de extensión visibles, `CU-02`/`CU-09` corregidos y `ROL-02` en `CU-03 (FA-04)`.
- [x] Diagrama de Paquetes (`DRU` Fig. 4) limpio sin `+ Use Case1` y dependencia de `Paquete 3` $\rightarrow$ `Paquete 2`.
- [x] Modelo Conceptual (12 entidades, con `EquipoEspecializado`, sin tipos C# ni `«property»`, 15 asociaciones exactas) listo para `DRU` Fig. 5 y `DRS` Fig. 1.
- [x] Diagrama de Estados (`DRU` Tabla 17) con los 9 estados de `Solicitud de Apoyo`, 3 de `Equipo Especializado` y 2 de `Expediente de Continuidad`.
- [ ] Las 5 pantallas del `DRS` en español íntegro, con estados oficiales de `DRU Tabla 17`, `Reportar falla de equipo` en Pantalla 4 y confirmación de formato solo en Pantalla 5 (`ROL-01`).
