# Diagram Change Guide — Baseline Version Bob (ASD-STE100)

**Project:** Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (UAT — FEI, Universidad Veracruzana)  
**Baseline:** Version Bob (DRN, DRU, and DRS)  
**Audience:** Diagram and Wireframe Designer  
**Writing Standard:** ASD-STE100 (Simplified Technical English)

> **NOTE:** This document uses ASD-STE100 for all instructions and descriptions. Keep all text inside the diagrams and wireframes in Spanish. Do not change any letter or accent in the quoted Spanish labels.

---

## 1. Scope and General Rules

### 1.1 Technical Names

This project uses the Technical Names below:

- **Documents:** `DRN`, `DRU`, `DRS`, `Version Bob`, `Baseline Bob`, `DOC-46`, `DOC-47`, `DOC-48`, `DOC-50`, `S2`.
- **Actor and Use Case IDs:** `ROL-01` to `ROL-07`, `CU-01` to `CU-10`, `FA-01` to `FA-05`, `EX-01`.
- **Requirement and Validation IDs:** `RS-XX-XX`, `RN-XX`, `ME-01` to `ME-04`, `PC-01`, `PC-04`, `AA-01` to `AA-16`, `OUT-01` to `OUT-07`, `VAL-01` to `VAL-14`.
- **Standards and Tools:** `ASD-STE100`, `UML 2.5.1`, `ISO/IEC/IEEE 29148`, `IREB CPRE`, `W3C WCAG`, `Enterprise Architect`, `wireframe`, `PNG`, `PDF`, `SVG`.
- **Diagram Labels:** All Spanish strings inside backticks (for example, `“Disponible”` or `“CU-02: Solicitar apoyo docente”`).

### 1.2 Global Rules for All Files

1. Remove all `Enterprise Architect` trial frames and watermarks from every diagram.
2. Save each final diagram with a clean ASCII filename.
3. Do not put spaces, accents, or double extensions (such as `.jpg.jpeg`) in filenames.
4. Use high resolution (at least 300 DPI for `PNG`, or vector `PDF`/`SVG`) for all diagrams.
5. Use only Spanish text inside all boxes, arrows, buttons, and headers.
6. Do not put English words (such as `Search`, `Cancel`, `OK`, `Card content`, or `Cell Content`) in any screen.
7. Match every role code, state name, and use case name to `Baseline Bob`.

---

## 2. Reference Standards and Best Practices

Every change in this guide comes from an industry standard or a course textbook from `Baseline Bob`:

| Diagram Group | Standard or Reference Book | Applied Rule |
| :--- | :--- | :--- |
| Context and Ecosystem Diagrams (`DRN`) | Wiegers & Beatty (2013), Cap. 5; Beatty & Chen (2012), Caps. 7–8; `ISO/IEC/IEEE 29148` Sec. 5.2.6 | Draw solid directional arrows for data flows. Point each arrow from sender to receiver. Match all role codes to the text. |
| Use Case and Package Diagrams (`DRU`) | `OMG UML 2.5.1` Secs. 7.4, 18.1.3.2, 18.1.3.3; Cockburn (2001); Fowler (2004), Cap. 9 | Use `«include»` only for necessary behavior. Use `«extend»` for conditional flows, from extension to base. Point package dependencies from client to supplier. |
| Conceptual Domain Model (`DRU` and `DRS`) | Larman (2004), Cap. 9; Wiegers & Beatty (2013), Cap. 12; Wiegers & Hokanson (2023), Prácticas #8 y #11; `IREB CPRE` Secs. 4 y 6.3 | Show only conceptual domain classes, attributes, and multiplicities. Do not put code types (`int`, `string`, `DateTime`) in the model. Do not leave empty boxes in a baseline. |
| Low-Fidelity Wireframes (`DRS`) | Wiegers & Hokanson (2023), Práctica #12; Wiegers & Beatty (2013), Cap. 15; Nielsen (1994), Heurísticas #2, #4 y #5; `W3C WCAG 2.1/2.2` Secs. 1.3.1 y 3.3.2 | Match buttons, fields, permissions, and states to `RS-XX-XX` and `RN-XX`. Prevent incorrect actions before consent. Give clear, unique labels for screen readers. |
| Domain Rules and Evidence | `DOC-46`, `DOC-47` (Anexos 1 y 2), `DOC-48`, `DOC-50`, and `S2` (`VAL-01` to `VAL-14`) | Follow institutional privacy, direct student validation, periodic reports, and USBI independence rules. |

---

## 3. DRN Diagrams (2 Files)

### 3.1 Context Diagram (`DRN` Figure 1)

- **Current file:** `DRN/versionBob/Diagrama de contexto.jpg.jpeg`
- **Target filename:** `DRN/versionBob/diagrama_contexto_drn.png` (or `.pdf`)

#### Problems in the Current Diagram

- The arrows for `Docente (ROL-02)` point in the incorrect direction.
- The arrows for `Administración de la UAT (ROL-04)` point in the incorrect direction.
- The label `Concentrado Estadístico Mensual` does not match `VAL-10` and `S2-P04`.
- The labels for `ROL-01`, `ROL-04`, and `ROL-05` have joined or broken text.
- The diagram uses dashed hollow-triangle `UML` realization arrows and not solid data-flow arrows.
- The top border shows a partial `Enterprise Architect` frame.

#### Change Instructions

1. Remove the `Enterprise Architect` top frame from the canvas.
2. Replace all dashed hollow-triangle arrows with solid arrows that have a solid arrowhead.
3. Keep the system circle in the center with the name `Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (UAT)`.
4. Keep the five direct actor boxes (`ROL-01` to `ROL-05`) around the system circle.
5. Set the exact arrows and Spanish labels from the table below:

| External Actor | Direction | Exact Spanish Flow Label |
| :--- | :--- | :--- |
| `Estudiante en situación de discapacidad (ROL-01)` | Actor $\rightarrow$ System | `Autorización de Consentimiento, Solicitud de Apoyo, Material de Origen, Validación de Formato y Producto, Encuesta de Satisfacción` |
| `Estudiante en situación de discapacidad (ROL-01)` | System $\rightarrow$ Actor | `Folio y Estado de Solicitud, Material Adaptado, Expediente de Continuidad, Avisos de Contingencia` |
| `Docente (ROL-02)` | Actor $\rightarrow$ System | `Solicitud de Apoyo / Taller UAT, Material de Origen` |
| `Docente (ROL-02)` | System $\rightarrow$ Actor | `Notificación Preventiva a Docente, Aviso de Material Adaptado / Taller` |
| `Coordinación de la UAT (ROL-03)` | Actor $\rightarrow$ System | `Dictamen de Viabilidad, Acuerdo de Ajuste Validado, Enlace Externo, Gestión de Continuidad y Mantenimiento` |
| `Coordinación de la UAT (ROL-03)` | System $\rightarrow$ Actor | `Alertas de Solicitudes y Consentimiento, Expedientes Activos, Concentrado Estadístico Semestral (anonimizado)` |
| `Administración de la UAT (ROL-04)` | Actor $\rightarrow$ System | `Prioridad y Delegación, Registro de Bitácora en Sitio (8:00–16:00 h), Reporte de Contingencia de Equipo` |
| `Administración de la UAT (ROL-04)` | System $\rightarrow$ Actor | `Solicitudes Validadas, Alertas de Consentimiento, Concentrado Estadístico Periódico (anonimizado)` |
| `Prestador de servicio social (ROL-05)` | Actor $\rightarrow$ System | `Material Adaptado, Registro de Sesión Activa en Sitio, Reporte de Falla / Reparación Interna` |
| `Prestador de servicio social (ROL-05)` | System $\rightarrow$ Actor | `Vista Técnica Restringida (Folio, Material de Origen y Acuerdo sin PII)` |

6. Check that `ROL-04` says `Concentrado Estadístico Periódico` and not `Mensual`.
7. Save the diagram as `DRN/versionBob/diagrama_contexto_drn.png`.

---

### 3.2 Ecosystem Diagram (`DRN` Figure 2)

- **Current file:** `DRN/versionBob/Diagrama de ecosistema.jpg.jpeg`
- **Target filename:** `DRN/versionBob/diagrama_ecosistema_drn.png` (or `.pdf`)

#### Problems in the Current Diagram

- The box `Infraestructura DGTI / Cuentas UV` shows `ROL-07` and not `ROL-06`.
- The diagram does not show external consultative allies (`Sala Braille de la Escuela Normal`, `S2-P14`).
- The diagram does not show conditioned external requesters (`ROL-07`, `AA-10`, `OUT-06`).
- The `USBI / DGB` box does not state its independent operation (`RN-08b`, `VAL-09`).
- The diagram uses `UML` realization arrows and has a partial `Enterprise Architect` border.

#### Change Instructions

1. Remove the `Enterprise Architect` top border from the canvas.
2. Replace all dashed hollow-triangle arrows with simple solid or dashed connector lines with open arrowheads.
3. Change the role label on `Infraestructura DGTI / Cuentas UV` from `ROL-07` to `ROL-06`.
4. Put all institutional UV dependencies inside the `ROL-06` group:
   - `CENDHIU / PUEI (ROL-06)`
   - `DGAE (ROL-06 — diferido a Entrega Subsecuente, AA-01 / AA-05)`
   - `DGTI / Cuentas UV y Lineamientos WCAG (ROL-06 — DE-04)`
   - `Dirección FEI (ROL-06)`
   - `ProFA (ROL-06 — fuera de alcance, OUT-07)`
   - `USBI / DGB (ROL-06 — instancia independiente; solo recomendación, RN-08b)`
5. Add a box outside the system boundary with the label `Aliados consultivos externos (p. ej., Sala Braille de la Escuela Normal — S2-P14)`.
6. Connect that box with a dashed line to `Coordinación de la UAT (ROL-03)` with the label `Consulta externa registrada en CU-03 (FA-02)`.
7. Add a dashed box outside the system boundary with the label `Solicitante externo (ROL-07 — condicionado a AA-10 / OUT-06)`.
8. Save the diagram as `DRN/versionBob/diagrama_ecosistema_drn.png`.

---

## 4. DRU Use Case and Package Diagrams (4 Files)

> **NOTE:** In `UML 2.5.1`, an `«extend»` arrow starts at the extension use case and points to the base use case. Draw it as a dashed line with an open arrowhead (`- - - >`).

### 4.1 Package 1 Diagram (`DRU` Figure 1)

- **Current file:** `DRU/versionBob/Paquete 1.png`
- **Target filename:** `DRU/versionBob/paquete1_recepcion_continuidad.png`

#### Problems in the Current Diagram

- The arrow between `CU-07` and `CU-01` uses `«include»` and points from `CU-07` to `CU-01`.
- The oval for `CU-02` says `CU-02: Dar apoyo docente` and not `CU-02: Solicitar apoyo docente`.

#### Change Instructions

1. Change the label of `CU-02` to `CU-02: Solicitar apoyo docente`.
2. Remove the `«include»` arrow from `CU-07` to `CU-01`.
3. Draw a dashed arrow with an open arrowhead from `CU-01` to `CU-07`.
4. Put the label `«extend»` on that arrow.
5. Add an extension point note `Punto de extensión: FA-01 (nuevo apoyo)` inside or near `CU-07`.
6. Check that `CU-01`, `CU-02`, and `CU-07` have these exact names:
   - `CU-01: Solicitar ajuste razonable`
   - `CU-02: Solicitar apoyo docente`
   - `CU-07: Dar continuidad intersemestral`
7. Save the diagram as `DRU/versionBob/paquete1_recepcion_continuidad.png`.

---

### 4.2 Package 2 Diagram (`DRU` Figure 2)

- **Current file:** `DRU/versionBob/Paquete 2 Produccion y validacion.png`
- **Target filename:** `DRU/versionBob/paquete2_produccion_validacion.png`

#### Problems in the Current Diagram

- The arrow between `CU-05` and `CU-09` uses `«include»` and points from `CU-05` to `CU-09`.
- The oval for `CU-09` says `CU-09: Registrar contingencia técnica` and not `CU-09: Gestionar contingencia técnica`.
- `Docente (ROL-02)` has no association line to `CU-03` for the teacher workshop flow (`FA-04`).
- Some association lines cross over use case ovals.

#### Change Instructions

1. Change the label of `CU-09` to `CU-09: Gestionar contingencia técnica`.
2. Remove the `«include»` arrow from `CU-05` to `CU-09`.
3. Draw a dashed arrow with an open arrowhead from `CU-09` to `CU-05`.
4. Put the label `«extend»` on that arrow.
5. Add an extension point note `Punto de extensión: EX-01 (falla de equipo)` inside or near `CU-05`.
6. Add actor `Docente (ROL-02)` on the right side as a secondary actor.
7. Connect `Docente (ROL-02)` to `CU-03: Validar solicitud` with a solid line.
8. Put the label `(FA-04 talleres)` on that line.
9. Move the actor icons so no association line crosses over an oval.
10. Check all use case names in Package 2:
   - `CU-03: Validar solicitud`
   - `CU-04: Delegar solicitud`
   - `CU-05: Elaborar material adaptado`
   - `CU-06: Revisar material adaptado`
   - `CU-09: Gestionar contingencia técnica` (external reference from Package 3)
11. Save the diagram as `DRU/versionBob/paquete2_produccion_validacion.png`.

---

### 4.3 Package 3 Diagram (`DRU` Figure 3)

- **Current file:** `DRU/versionBob/Paquete 3 Operación en Sitio y Reportes.png`
- **Target filename:** `DRU/versionBob/paquete3_sitio_reportes.png`

#### Problems in the Current Diagram

- The arrow between `CU-08` and `CU-09` uses `«include»` and points from `CU-08` to `CU-09`.
- The oval for `CU-09` says `CU-09: Registrar contingencia técnica` and not `CU-09: Gestionar contingencia técnica`.
- Association lines cross each other near the actors.

#### Change Instructions

1. Change the label of `CU-09` to `CU-09: Gestionar contingencia técnica`.
2. Remove the `«include»` arrow from `CU-08` to `CU-09`.
3. Draw a dashed arrow with an open arrowhead from `CU-09` to `CU-08`.
4. Put the label `«extend»` on that arrow.
5. Add an extension point note `Punto de extensión: FA-02 (anomalía en devolución)` inside or near `CU-08`.
6. Check all use case names in Package 3:
   - `CU-08: Registrar uso presencial`
   - `CU-09: Gestionar contingencia técnica`
   - `CU-10: Generar concentrado estadístico`
7. Move the actor lines so lines do not overlap text labels.
8. Save the diagram as `DRU/versionBob/paquete3_sitio_reportes.png`.

---

### 4.4 Use Case Packages Overview Diagram (`DRU` Figure 4)

- **Current file:** `DRU/versionBob/Paquete Casosde uso.png`
- **Target filename:** `DRU/versionBob/diagrama_paquetes_cu.png`

#### Problems in the Current Diagram

- `Paquete 2` has extra items: `+ Paquete 3: Operación en Sitio y Reportes`, an empty `+` oval, and `+ Use Case1`.
- `Paquete 3` has two empty `+` boundary icons.
- `CU-02` and `CU-09` have old names.
- The dependency arrow points from `Paquete 2` to `Paquete 3` with the incorrect text `CU-05 incluye CU-09`.

#### Change Instructions

1. Remove `+ Paquete 3: Operación en Sitio y Reportes`, the empty `+` oval, and `+ Use Case1` from `Paquete 2`.
2. Remove the two empty `+` icons from `Paquete 3`.
3. Change `CU-02: Dar apoyo docente` to `CU-02: Solicitar apoyo docente` inside `Paquete 1`.
4. Change `CU-09: Registrar contingencia técnica` to `CU-09: Gestionar contingencia técnica` inside `Paquete 3`.
5. Remove the `«use»` arrow from `Paquete 2` to `Paquete 3`.
6. Draw a dashed dependency arrow with an open arrowhead from `Paquete 3` to `Paquete 2`.
7. Put the label `«extend» (CU-09 extiende a CU-05 en EX-01)` on that arrow.
8. Keep exactly these items inside each package:
   - `Paquete 1: Recepción y Continuidad`: `CU-01`, `CU-02`, `CU-07`.
   - `Paquete 2: Producción y Validación`: `CU-03`, `CU-04`, `CU-05`, `CU-06`.
   - `Paquete 3: Operación en Sitio y Reportes`: `CU-08`, `CU-09`, `CU-10`.
9. Save the diagram as `DRU/versionBob/diagrama_paquetes_cu.png`.

---

## 5. Conceptual Domain Model (`DRU` Figure 5 and `DRS` Figure 1)

- **Current DRU file:** `DRU/versionBob/ModeloConceptual.jpg`
- **Current DRS state:** Empty `\framebox` box (`Espacio Reservado`) in `DRS/versionBob/DRSversionBob.tex`
- **Target files:** Use one identical high-resolution diagram in both locations:
  - `DRU/versionBob/modelo_conceptual_dominio.png` (or `.pdf`)
  - `DRS/versionBob/modelo_conceptual_dominio.png` (or `.pdf`)

> **NOTE:** Do not put code data types (`int`, `string`, `bool`, `DateTime`, `TimeSpan`, `List<...>`) or `«property»` operations in a conceptual model. Show only class names, conceptual attribute names, association names, and multiplicities.

#### Problems in the Current Diagram

- The diagram has only 11 entities and does not include the 12th entity `EquipoEspecializado`.
- Every class has C# data types and `«property»` methods.
- `ReporteDeContingenciaDeEquipo` does not have `FechaHoraDeteccion` and `FechaHoraDiagnosticoResolucion` (`ME-04`).
- `RegistroDeBitacoraEnSitio` does not have `VerificacionDevolucion` (`RN-10d`, `RS-08-02`).
- `ConcentradoEstadisticoDeServicios` still has the old attribute `TipoCorteMensualOSemestral` (`VAL-10`).
- Four multiplicities do not match `DRU` Section 4.1 (`AutorizacionDeConsentimiento`, `MaterialDeOrigen`, `AcuerdoDeAjusteValidado`, `EncuestaDeSatisfaccion`).
- `DRS` Figure 1 has no diagram image at all.

#### Change Instructions

1. Remove all C# types (`int`, `string`, `bool`, `DateTime`, `TimeSpan`, `List<...>`) from every class.
2. Remove the full operations section (`«property» ...()`) from every class.
3. Add the 12th entity box with the exact name `EquipoEspecializado` and these 5 attributes:
   - `IdEquipoEspecializado`
   - `NombreOTipoEquipo`
   - `CategoriaRecurso`
   - `RegionAdscripcion`
   - `EstadoEquipo` *(3 values: `“Disponible”`, `“En uso en sitio”`, `“En revisión / mantenimiento”`)*
4. Update the attributes of `ReporteDeContingenciaDeEquipo`:
   - Remove `FechaReporte`.
   - Add `FechaHoraDeteccion`.
   - Add `FechaHoraDiagnosticoResolucion`.
   - Keep `IdReporteContingencia`, `ObservacionesFalla`, `ViaAtencionTecnica`, and `AccionContingencia`.
5. Add `VerificacionDevolucion` to `RegistroDeBitacoraEnSitio`.
6. Change `TipoCorteMensualOSemestral` to `TipoCortePeriodico` in `ConcentradoEstadisticoDeServicios`.
7. Make sure all 12 classes are in the diagram with these exact names:
   1. `SolicitudDeApoyo`
   2. `AutorizacionDeConsentimiento`
   3. `MaterialDeOrigen`
   4. `AcuerdoDeAjusteValidado`
   5. `MaterialAdaptado`
   6. `EncuestaDeSatisfaccion`
   7. `ExpedienteDeContinuidad`
   8. `NotificacionPreventivaADocente`
   9. `EquipoEspecializado`
   10. `ReporteDeContingenciaDeEquipo`
   11. `RegistroDeBitacoraEnSitio`
   12. `ConcentradoEstadisticoDeServicios`
8. Draw all 15 associations with the exact labels and multiplicities from the table below:

| Class A | Mult. A | Association Label | Mult. B | Class B | Line Style |
| :--- | :---: | :--- | :---: | :--- | :--- |
| `AutorizacionDeConsentimiento` | `0..1` | `respalda` | `1..*` | `SolicitudDeApoyo` | Solid |
| `SolicitudDeApoyo` | `1` | `incluye` | `0..1` | `MaterialDeOrigen` | Solid |
| `SolicitudDeApoyo` | `1` | `formaliza en CU-03/04` | `0..1` | `AcuerdoDeAjusteValidado` | Solid |
| `AcuerdoDeAjusteValidado` | `1` | `guía en CU-05` | `0..*` | `MaterialAdaptado` | Solid |
| `SolicitudDeApoyo` | `1` | `evalúa en CU-06` | `0..1` | `EncuestaDeSatisfaccion` | Solid |
| `ReporteDeContingenciaDeEquipo` | `0..*` | `afecta en CU-09` | `0..*` | `SolicitudDeApoyo` | Solid |
| `ExpedienteDeContinuidad` | `1` | `conserva historial` | `0..*` | `AcuerdoDeAjusteValidado` | Solid |
| `ExpedienteDeContinuidad` | `1` | `genera en CU-07` | `0..*` | `NotificacionPreventivaADocente` | Solid |
| `MaterialAdaptado` | `0..*` | `emplea en CU-05` | `0..1` | `EquipoEspecializado` | Solid |
| `ReporteDeContingenciaDeEquipo` | `0..*` | `reporta en CU-09` | `1` | `EquipoEspecializado` | Solid |
| `RegistroDeBitacoraEnSitio` | `0..*` | `registra uso en CU-08` | `1` | `EquipoEspecializado` | Solid |
| `ConcentradoEstadisticoDeServicios` | `1` | `consolida CU-10` | `0..*` | `SolicitudDeApoyo` | Dashed (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `resume anónim.` | `0..*` | `EncuestaDeSatisfaccion` | Dashed (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `agrega CU-08` | `0..*` | `RegistroDeBitacoraEnSitio` | Dashed (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `contabiliza` | `0..*` | `ReporteDeContingenciaDeEquipo` | Dashed (`«use»`) |

9. Save the identical diagram for both `DRU` Figure 5 and `DRS` Figure 1.

---

## 6. DRS Low-Fidelity Wireframes (5 Files)

> **NOTE:** Use only the official Spanish state names from `DRU` Table 17 on all screens:
> 1. `“Pendiente de consentimiento del estudiante”`
> 2. `“En espera de evaluación y validación”`
> 3. `“No viable técnicamente / Orientada”`
> 4. `“Validada por el estudiante”`
> 5. `“En elaboración”`
> 6. `“En contingencia por falla de equipo”`
> 7. `“Lista para revisión del estudiante”`
> 8. `“En reajuste por retroalimentación”`
> 9. `“Entregada y validada”`

### 6.1 Screen 1 — Consent and Request Capture (`CU-01`, `DRS` Figure 2)

- **File:** `DRS/versionBob/PantallaCU-01.png`

#### Problems in the Current Wireframe

- The header says `Solicitar apoyo para ajustes razonables` and not `Solicitar ajuste razonable`.
- The screen does not have a `Material de Origen` file upload control or a no-file option (`FA-04`, `RS-01-04`).
- The screen does not have a `Preferencias iniciales de formato` field (`RS-01-04`).
- The screen does not have a summary step, a confirm button, or a cancel button (`RS-01-07`, `RS-01-09`).
- The `Autorizar notificación a docente` switch is active before the student gives consent (`RN-02b`).
- Two buttons show the English word `Search`.

#### Change Instructions

1. Change the screen title to `CU-01: Solicitar ajuste razonable`.
2. Replace every `Search` button with a Spanish label (`Buscar` or a standard selector).
3. Show the `Autorizar notificación a docente` switch as not active until the student accepts the privacy notice (`RS-01-01`, `RS-01-06`).
4. Add a `Material de Origen (opcional)` file upload box with a checkbox `Solicitar orientación sin adjuntar archivo (FA-04)`.
5. Add a text field with the label `Preferencias iniciales de formato`.
6. Keep zero fields for medical diagnoses, certificates, photos, or videos (`RS-01-03`).
7. Add a short confirmation panel `Resumen de solicitud y consentimiento` with two buttons: `Confirmar registro` and `Cancelar (descartar datos)`.
8. Save the wireframe as `DRS/versionBob/PantallaCU-01.png`.

---

### 6.2 Screen 2 — Viability Assessment and Validation (`CU-03`, `DRS` Figure 3)

- **File:** `DRS/versionBob/PantallaCU-03.png`

#### Problems in the Current Wireframe

- The button `Marcar validada por el estudiante` is on the `ROL-03` screen, which does not match `RN-01a` and `RS-03-02`.
- The screen does not have fields for `Sugerencia técnica de formato`, `Motivo de inviabilidad y orientación` (`FA-01`), or `Enlace con dependencias o aliados consultivos` (`FA-02`).
- The screen does not show the teacher workshop closure option (`FA-04`, `RS-03-05`).
- The screen has English template text (`Card content`, `More`).

#### Change Instructions

1. Remove the English template text `Card content` and `More`.
2. Remove the button `Marcar validada por el estudiante` from this `ROL-03` screen.
3. Replace that button with `Enviar propuesta de formato a ROL-01 para validación directa`.
4. Add a field with the label `Sugerencia técnica de formato`.
5. Add a section `Dictamen no viable (FA-01)` with a necessary field `Motivo técnico y alternativas de orientación` (`RS-03-01`).
6. Add a section `Enlace externo / aliado consultivo (FA-02)` with fields `Instancia (p. ej., CENDHIU, Sala Braille)`, `Medio`, and `Acuerdo` (`RS-03-04`).
7. Add an option for teacher workshop requests: `Acordar y cerrar taller/asesoría docente con ROL-02 (FA-04)` (`RS-03-05`).
8. Save the wireframe as `DRS/versionBob/PantallaCU-03.png`.

---

### 6.3 Screen 3 — Prioritization and Delegation (`CU-04`, `DRS` Figure 4)

- **File:** `DRS/versionBob/PantallaCU-04.png`

#### Problems in the Current Wireframe

- The queue table has template text (`Cell Content 1`, `Cell Content 2`, `Cell Content 3`) and the informal name `Lucy`.
- The form shows `Fecha límite` and not `Tiempo estimado de entrega (días hábiles)` (`RS-04-03`).
- The screen does not show the current workload of each `ROL-05` member (`CU-04` step 1).

#### Change Instructions

1. Replace `Cell Content 1/2/3` with real Spanish example rows (for example, `UAT-2026-0014 | Examen de Álgebra | Validada por el estudiante | Alta`).
2. Replace the name `Lucy` with a general role label (for example, `Prestador de servicio social #1`).
3. Add a workload indicator next to each `ROL-05` option (for example, `Carga activa: 2 solicitudes`).
4. Change the field label `Fecha límite` to `Tiempo estimado de entrega (días hábiles)`.
5. Keep a clear note `Vista técnica restringida: sin datos personales sensibles para ROL-05 (RN-03c)`.
6. Save the wireframe as `DRS/versionBob/PantallaCU-04.png`.

---

### 6.4 Screen 4 — Restricted Technical View and Delivery (`CU-05`, `DRS` Figure 5)

- **File:** `DRS/versionBob/PantallaCU-05.png`

#### Problems in the Current Wireframe

- The screen does not have the `Reportar falla de equipo` button (`EX-01`, `RS-05-02`), but the `DRS` evaluation script tests it here.
- The screen does not have a download link for `Material de Origen` (`RS-04-02`).
- The screen does not have a feedback box for `En reajuste por retroalimentación` (`FA-01`, `RS-05-03`).
- The screen shows non-modeled fields (`Unidades`, `Fecha limite` with no accent).

#### Change Instructions

1. Add a clear button with the label `Reportar falla de equipo (activar CU-09)` (`RS-05-02`).
2. Add a download button or link with the label `Descargar Material de Origen` (`RS-04-02`).
3. Add a read-only panel with the label `Observaciones de reajuste del estudiante (FA-01 — sin PII)` (`RS-05-03`).
4. Remove the `Unidades` field.
5. Change `Fecha limite` to `Tiempo estimado de entrega (días hábiles)`.
6. Keep zero student PII fields (`Nombre`, `Matrícula`, `Contacto`, `Condición`) on this screen (`PC-01`, `RN-03c`).
7. Keep the fields `Material Adaptado (archivo o referencia física)`, `Equipo Especializado utilizado`, and `Notas técnicas`.
8. Save the wireframe as `DRS/versionBob/PantallaCU-05.png`.

---

### 6.5 Screen 5 — Student Tracking, Format Confirmation, and Privacy Preference (`ROL-01`, `DRS` Figure 6)

- **File:** `DRS/versionBob/PantallaCU-07CU-03.png`

#### Problems in the Current Wireframe

- The header says `CU-02 consultar seguimiento`, which is incorrect (`CU-02` is `Solicitar apoyo docente`).
- The table shows the column header `Estado` two times (`Estado | Solicitud | Estado`). Column 1 has folios `UAT-01` and `UAT-02`.
- The progress bar uses non-official states (`Recibida`, `En evaluación`, `Validada`, `Lista para entrega`).
- The screen does not have a button for `ROL-01` to confirm the format (`CU-03` step 4, `RS-03-02`).
- The bottom dialog box has only a `?` icon and English buttons (`Cancel`, `OK`) with no message text.

#### Change Instructions

1. Change the header from `CU-02 consultar seguimiento` to `Seguimiento de solicitudes, validación de formato (CU-03) y continuidad (CU-07)`.
2. Change the first table column header from `Estado` to `Folio` so headers read `Folio | Solicitud | Estado`.
3. Replace the progress bar states with the exact official states from `DRU` Table 17:
   - `En espera de evaluación y validación`
   - `Validada por el estudiante`
   - `En elaboración`
   - `Lista para revisión del estudiante`
   - `Entregada y validada`
4. Add a clear action button `Confirmar formato acordado (CU-03)` for requests in state `“En espera de evaluación y validación”` (`RS-03-02`).
5. Keep the privacy switch `Autorizar / Reservar notificación preventiva a docentes (CU-07, RN-02b)`.
6. Replace the bottom dialog text with a clear Spanish question: `¿Confirmas el cambio de preferencia de notificación a docentes?`.
7. Change the dialog button labels to `Cancelar` and `Confirmar`.
8. Save the wireframe as `DRS/versionBob/PantallaCU-07CU-03.png`.

---

## 7. Final Check Before Delivery

Run this check on all 12 files before you send them to the LaTeX team:

- [ ] No `Enterprise Architect` borders or watermarks are in any image.
- [ ] No English words or template text are in any diagram or wireframe.
- [ ] All `DRN` context arrows point in the correct sender $\rightarrow$ receiver direction with solid arrowheads.
- [ ] `DGTI` shows `ROL-06` (not `ROL-07`) in the `DRN` Ecosystem Diagram.
- [ ] All three `DRU` conditional arrows use `«extend»` and point from extension to base (`CU-01` $\rightarrow$ `CU-07`, `CU-09` $\rightarrow$ `CU-05`, `CU-09` $\rightarrow$ `CU-08`).
- [ ] `CU-02` says `Solicitar apoyo docente` and `CU-09` says `Gestionar contingencia técnica` in every diagram.
- [ ] The Conceptual Domain Model has all 12 entities, with `EquipoEspecializado`, no C# types, and exact multiplicities.
- [ ] One identical Conceptual Domain Model image is ready for both `DRU` Figure 5 and `DRS` Figure 1.
- [ ] All five `DRS` wireframes use official `DRU` Table 17 states and follow `RN-01a`, `RN-02b`, `RN-03c`, and `RS-05-02`.
- [ ] All filenames use clean ASCII characters with no spaces or double extensions.
