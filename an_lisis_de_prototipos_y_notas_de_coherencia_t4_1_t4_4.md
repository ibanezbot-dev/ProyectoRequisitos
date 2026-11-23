# Análisis de Prototipos, Notas de Coherencia y Verificación (T4.1 – T4.4)

## 1. Análisis y consejos sobre los prototipos de baja fidelidad (`InterfacesUAT.pdf`)

Conforme a la Práctica \#12 de Wiegers y Hokanson (2023), los prototipos de baja fidelidad cumplen bien su función de hacer tangibles los requisitos sin distraer con estética final. A continuación se detalla el análisis de cada una de las 5 pantallas y las sugerencias puntuales para que decidas si ajustas algún detalle antes de tomar las capturas PNG o si lo usas como punto de discusión en la validación:

1. **Pantalla 1 (`CU-01 ESTUDIANTE — Solicitar apoyo para ajustes razonables`):**
   - **Aciertos:** Refleja fielmente el bloqueo del Paso 2 hasta marcar el consentimiento (`RS-01-01`, `RS-01-02`), no solicita diagnósticos médicos ni fotografías (`RS-01-03`) e incluye *Entidad académica* y *Programa educativo* (cubriendo parte del hueco encontrado en T4.2).
   - **Consejos de mejora:**
     - Falta un control para adjuntar el **Material de Origen** o marcar la opción *"Sin material de origen (orientación o ajuste sin archivo)"* (`RS-01-04`, `CU-01 FA-04`), así como un campo para **Preferencias iniciales de formato** (`CU-01` pasos 6–7).
     - Faltan los botones de acción al final del formulario (**«Revisar resumen» / «Enviar solicitud»** y **«Cancelar»**, vinculados a `RS-01-07` y `RS-01-09`).
     - Conviene anotar (o prever en el guion) qué mensaje aparece si el estudiante **no** marca el consentimiento obligatorio (`RS-01-02`: canales presenciales y horario de 8:00 a 16:00 h).

2. **Pantalla 2 (`CU-04 PRIORIZAR y Delegar` — ROL: ADMINISTRACIÓN UAT):**
   - **Aciertos:** Muestra claramente la cola de solicitudes validadas y el panel lateral con *Prioridad* (`RS-04-01`), *Días estimados* (`RS-04-03`) y selección de *Prestador de servicio social*.
   - **Consejos de mejora:**
     - Sustituir textos de plantilla (*Cell Content 1*, *Lucy*) por marcadores genéricos del dominio (p. ej., `UAT-2026-001`, `[Prestador 1]`) para evitar ruido al mostrarlo a interesados.
     - Validar con la UAT el campo *Fecha límite*, ya que en `S2-P25` aclararon que los docentes gestionan sus propios cronogramas y la UAT no siempre conoce la fecha exacta de examen o clase.

3. **Pantalla 3 (`EvaluarViabilidad CU-03` — Evaluar viabilidad y validar acuerdo):**
   - **Aciertos:** Separa bandeja de solicitudes recibidas, resumen y dictamen de viabilidad (`RS-03-01`).
   - **Consejos de mejora:**
     - Cambiar las casillas (*checkboxes*) de `Viable en UAT` / `No viable u orientada a otra instancia` por botones de opción excluyentes (*radio buttons*).
     - Cuando se marca *No viable*, falta un campo visible para el **motivo técnico** y las **alternativas de orientación** (`RS-03-01`, `CU-03 FA-01`).
     - **Punto crítico de validación (`RS-03-02`):** El botón *«Marcar validada por el estudiante»* dentro de la vista de la Coordinación puede interpretarse como que la Coordinación valida sin intervención del alumno. Conviene aclarar en la sesión si ese botón sirve para asentar una validación presencial/oral o si la confirmación definitiva la hace únicamente el estudiante desde su vista.

4. **Pantalla 4 (`Reporte Material Adaptado` — CU-05, ROL: SERVICIO SOCIAL):**
   - **Aciertos:** Es la pantalla mejor alineada con los requisitos de privacidad: implementa la **Vista Técnica Restringida** (`RS-04-02`, `PC-01`) ocultando nombre, matrícula, contacto y condición del estudiante, e incluye la casilla de entrega física en ventanilla (`RS-05-01`).
   - **Consejos de mejora:**
     - Falta un botón o enlace de **«Reportar falla de equipo»** (`CU-05 EX-01`, `RS-05-02` $\rightarrow$ `CU-09`) para que el prestador pueda activar una contingencia sin salir del flujo.
     - El campo *Unidades* no aparece en `CU-05` ni en el Diccionario de Datos; si no se requiere (o si se refiere a ejemplares impresos), conviene confirmarlo con la UAT o retirarlo para mantener trazabilidad 1 a 1.

5. **Pantalla 5 (`CU-02 consultar seguimiento` — ROL: ESTUDIANTE):**
   - **Corrección importante recomendada:** El título dice **`CU-02 consultar seguimiento`**, pero en el DRU y el DRS **CU-02** corresponde a *«Solicitar apoyo docente»* (`ROL-02`). Esta pantalla representa en realidad la consulta de seguimiento, revisión de sugerencia (`CU-03`) y preferencia de notificación docente (`CU-07`) desde la vista del **Estudiante (`ROL-01`)**. Conviene cambiar el título del boceto a *«Seguimiento y validación de solicitudes (ROL-01)»* para no generar inconsistencia de IDs.
   - **Consejos de mejora:**
     - Corregir el error tipográfico *«Examen Braile»* $\rightarrow$ *«Examen Braille»*.
     - Homologar las etiquetas del rastreador de estados con el catálogo unificado del DRU Cuadro 17 (*En espera de evaluación y validación*, *Validada por el estudiante*, *En elaboración*, *Lista para revisión del estudiante*, *Entregada y validada*).
     - En el recuadro *Preferencia de Notificación a Docente*, sustituir los botones genéricos *Cancel / OK* por opciones explícitas (*«Mantener en reserva ante docentes»* / *«Autorizar notificación a docentes»*, conforme a `RS-07-01`).

---

## 2. Notas importantes para que todo cuadre entre DRS, DRU y DRN

1. **Diferencia en la numeración de citas de la Sesión 2:**
   - En el archivo `registro_preguntas_respuestas_sesion_2_uat.md` que compartiste, las evidencias están numeradas de **`S2-P01` a `S2-P27`** y de **`S2-R01` a `S2-R15`**.
   - En los archivos `DRN v0.6` y `DRU v0.6` que ya tenías redactados, se habían utilizado citas de una versión previa de la transcripción (`S2-P01` a `S2-P19` y `S2-R1` a `S2-R7`).
   - En todos los fragmentos nuevos que generé (especialmente en `VAL-01` a `VAL-14` y en las correcciones de T4.4) utilicé **estrictamente los IDs de `registro_preguntas_respuestas_sesion_2_uat.md`**, tal como indicaste. Si deseas homogeneizar por completo los tres documentos antes de entregar, bastaría revisar las citas `S2-...` previas en DRN y DRU v0.6 para mapearlas a la numeración de este registro.

2. **Versión en las tablas de control de cambios:**
   - En el **DRS**, el documento está en versión **`0.3`**, por lo que todas las filas nuevas (T4.1, T4.3, T4.4) y el ajuste del revisor de T4.2 quedan exactamente en **`0.3`** (`< 1.0`).
   - En el **DRU** y el **DRN**, los documentos ya van en versión **`0.6`**. Para no retroceder la numeración (manteniéndola menor a `1.0`), en los fragmentos del DRU y DRN se colocó **`0.7`**. Si por regla estricta de la rúbrica necesitas que diga `0.3` también en DRU y DRN, solo cambia `0.7` por `0.3` en esa fila.

3. **Por qué DRU v0.6 y DRN v0.6 casi no requieren cambios en T4.4:**
   - Tanto el **DRN v0.6** (tareas `S2-Aud.1` a `S2-Aud.3`) como el **DRU v0.6** (tarea `VyV-S2`) **ya incorporaban** las correcciones principales reveladas por la segunda sesión (independencia de la USBI sin canalización formal, distinción entre talleres UAT y cursos ProFA, exclusión `OUT-07`, línea base de $\approx 150$ solicitudes y asuntos abiertos `AA-14` a `AA-16`).
   - Por lo tanto, el documento que realmente presentaba desfases frente a la validación de la segunda sesión y los vacíos del recorrido T4.2 era el **DRS**. En el DRU solo se agrega un ajuste puntual en `CU-03 FA-02` (`VAL-14`, `S2-R12`, enlace consultivo con aliados externos como la Sala Braille de la Normal) y su registro de control de cambios; en el DRN solo se registra la verificación de coherencia de T4.4 en el control de cambios.

---

## 3. Verificación "Antes de subir"

| Criterio | Estado | Sustento |
|---|---|---|
| Las cuatro tareas cumplen su criterio «Terminada cuando» | Cumplido | T4.1 (pregunta, tarea, 3 preguntas posteriores y límites de conclusión); T4.2 (ya en DRS v0.3 + vacíos cerrados en T4.4); T4.3 (`VAL-01` a `VAL-14`, estados actualizados y desacuerdos resueltos o en AA); T4.4 (correcciones con origen en control de cambios). |
| Ningún requisito dice «Validado» sin un `VAL-…` que lo sostenga | Cumplido | Solo 8 requisitos pasan a `Validado (VAL-XX)`: `RS-01-03`, `RS-02-01`, `RS-03-01`, `RS-03-02`, `RS-03-03`, `RS-03-04`, `RS-04-01`, `RS-06-01`, `RS-07-02` (9 en total, todos con `VAL-XX` y `S2-PXX`/`S2-RXX`). El resto queda en `Con desacuerdo (VAL-XX)` o `Sin validar`. |
| El prototipo declara su pregunta y hasta dónde llega su conclusión | Cumplido | Incluidos explícitamente en la subsección de T4.1 en la Sección 7.2 del DRS. |
| Cada requisito de prioridad alta tiene un criterio de aceptación | Cumplido | Todos los RS de prioridad Alta existentes (T4.2) y los 3 nuevos RS de prioridad Alta derivados del recorrido (`RS-01-06`, `RS-01-08`, `RS-01-09`) cuentan con criterio *Dado–Cuando–Entonces*. |
| El DRS, el DRU y el DRN usan los mismos ID, términos y reglas | Cumplido | DRS actualizado a `DRN v0.6`, `DRU v0.6`, `AA-01` a `AA-16`, `RN-08` sin canalización a USBI y término *ProFA*. |
| El responsable y el revisor de cada tarea son personas distintas | Cumplido | Responsable: *Germán Uriel Marcial Carrasco*; Revisores alternados: *Emilio Brito Zeferino* y *Ahmed Yamil García Ibáñez*. |
| Todo el contenido está dentro de cada documento | Cumplido | No se depende de enlaces externos; las figuras del prototipo tienen espacio reservado para insertar los PNG locales. |