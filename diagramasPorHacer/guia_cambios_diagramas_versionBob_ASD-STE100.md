# Guía de Cambios en Diagramas — Línea Base Versión Bob (Estilo Técnico ASD-STE100 en Español)

**Proyecto:** Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (UAT — FEI, Universidad Veracruzana)  
**Línea base:** Versión Bob (DRN, DRU y DRS)  
**Destinatario:** Diseñador de diagramas y prototipos  
**Estilo de redacción:** Español técnico controlado basado en las reglas estructurales de ASD-STE100 (oraciones cortas, voz activa, modo imperativo, una instrucción por paso y terminología única)

> **NOTA:** Esta guía aplica las reglas de claridad de ASD-STE100 en idioma español. Mantén todo el texto interno de los diagramas y prototipos en español. Copia cada etiqueta entre comillas invertidas sin cambiar letras ni acentos.

---

## 1. Alcance y Reglas Generales

### 1.1 Términos Técnicos del Proyecto

Este proyecto usa los términos técnicos fijos siguientes:

- **Documentos:** `DRN`, `DRU`, `DRS`, `Versión Bob`, `Línea Base Bob`, `DOC-46`, `DOC-47`, `DOC-48`, `DOC-50`, `S2`.
- **Identificadores de actores y casos de uso:** `ROL-01` a `ROL-07`, `CU-01` a `CU-10`, `FA-01` a `FA-05`, `EX-01`.
- **Identificadores de requisitos y validación:** `RS-XX-XX`, `RN-XX`, `ME-01` a `ME-04`, `PC-01`, `PC-04`, `AA-01` a `AA-16`, `OUT-01` a `OUT-07`, `VAL-01` a `VAL-14`.
- **Estándares y formatos:** `ASD-STE100`, `UML 2.5.1`, `ISO/IEC/IEEE 29148`, `IREB CPRE`, `W3C WCAG`, `Enterprise Architect`, `wireframe`, `PNG`, `PDF`, `SVG`.
- **Etiquetas literales:** Todas las cadenas en español entre comillas invertidas (por ejemplo, `“Disponible”` o `“CU-02: Solicitar apoyo docente”`).

### 1.2 Reglas Globales para Todos los Archivos

1. Elimina todos los marcos y marcas de agua de prueba de `Enterprise Architect` en cada diagrama.
2. Guarda cada archivo final con un nombre ASCII limpio.
3. No pongas espacios, acentos ni dobles extensiones (como `.jpg.jpeg`) en los nombres de archivo.
4. Usa alta resolución (al menos 300 DPI para `PNG`, o formato vectorial `PDF`/`SVG`) en todos los diagramas.
5. Usa solo texto en español dentro de todos los cuadros, flechas, botones y encabezados.
6. No pongas palabras en inglés (como `Search`, `Cancel`, `OK`, `Card content` o `Cell Content`) en ninguna pantalla.
7. Alinea cada código de rol, nombre de estado y nombre de caso de uso con la `Línea Base Bob`.

---

## 2. Estándares de Referencia y Mejores Prácticas

Cada cambio de esta guía proviene de un estándar internacional o de la bibliografía base de la `Línea Base Bob`:

| Grupo de diagramas | Estándar o libro de referencia | Regla aplicada |
| :--- | :--- | :--- |
| Diagramas de Contexto y Ecosistema (`DRN`) | Wiegers y Beatty (2013), Cap. 5; Beatty y Chen (2012), Caps. 7–8; `ISO/IEC/IEEE 29148` Sec. 5.2.6 | Dibuja flechas sólidas direccionales para flujos de datos. Apunta cada flecha del emisor al receptor. Alinea todos los códigos de rol con el texto. |
| Diagramas de Casos de Uso y Paquetes (`DRU`) | `OMG UML 2.5.1` Secs. 7.4, 18.1.3.2 y 18.1.3.3; Cockburn (2001); Fowler (2004), Cap. 9 | Usa `«include»` solo para comportamiento obligatorio. Usa `«extend»` para flujos condicionales, del caso extensor al caso base. Apunta dependencias de paquetes del cliente al proveedor. |
| Modelo Conceptual del Dominio (`DRU` y `DRS`) | Larman (2004), Cap. 9; Wiegers y Beatty (2013), Cap. 12; Wiegers y Hokanson (2023), Prácticas #8 y #11; `IREB CPRE` Secs. 4 y 6.3 | Muestra solo clases conceptuales, atributos de dominio y multiplicidades. No pongas tipos de código (`int`, `string`, `DateTime`) en el modelo. No dejes cuadros vacíos en una línea base. |
| Prototipos de Baja Fidelidad (`DRS`) | Wiegers y Hokanson (2023), Práctica #12; Wiegers y Beatty (2013), Cap. 15; Nielsen (1994), Heurísticas #2, #4 y #5; `W3C WCAG 2.1/2.2` Secs. 1.3.1 y 3.3.2 | Alinea botones, campos, permisos y estados con `RS-XX-XX` y `RN-XX`. Impide acciones inválidas antes del consentimiento. Usa etiquetas claras y únicas para lectores de pantalla. |
| Reglas y evidencia del dominio | `DOC-46`, `DOC-47` (Anexos 1 y 2), `DOC-48`, `DOC-50` y `S2` (`VAL-01` a `VAL-14`) | Cumple privacidad institucional, validación directa del estudiante, reportes periódicos e independencia de la USBI. |

---

## 3. Diagramas del DRN (2 Archivos)

### 3.1 Diagrama de Contexto (`DRN` Figura 1)

- **Archivo actual:** `DRN/versionBob/Diagrama de contexto.jpg.jpeg`
- **Nombre destino:** `DRN/versionBob/diagrama_contexto_drn.png` (o `.pdf`)

#### Problemas del diagrama actual

- Las flechas de `Docente (ROL-02)` apuntan en la dirección incorrecta.
- Las flechas de `Administración de la UAT (ROL-04)` apuntan en la dirección incorrecta.
- La etiqueta `Concentrado Estadístico Mensual` no coincide con `VAL-10` ni con `S2-P04`.
- Las etiquetas de `ROL-01`, `ROL-04` y `ROL-05` tienen texto pegado o roto.
- El diagrama usa flechas punteadas de realización `UML` (triángulo hueco) y no flechas sólidas de flujo de datos.
- El borde superior muestra un marco recortado de `Enterprise Architect`.

#### Instrucciones de cambio

1. Elimina el marco superior de `Enterprise Architect` del lienzo.
2. Reemplaza todas las flechas punteadas de triángulo hueco por flechas sólidas con punta sólida.
3. Mantén el círculo del sistema al centro con el nombre `Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (UAT)`.
4. Mantén los cinco cuadros de actores directos (`ROL-01` a `ROL-05`) alrededor del círculo central.
5. Coloca las flechas y etiquetas exactas en español de la tabla siguiente:

| Actor externo | Dirección | Etiqueta exacta del flujo en español |
| :--- | :--- | :--- |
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

6. Comprueba que `ROL-04` diga `Concentrado Estadístico Periódico` y no `Mensual`.
7. Guarda el diagrama como `DRN/versionBob/diagrama_contexto_drn.png`.

---

### 3.2 Diagrama de Ecosistema (`DRN` Figura 2)

- **Archivo actual:** `DRN/versionBob/Diagrama de ecosistema.jpg.jpeg`
- **Nombre destino:** `DRN/versionBob/diagrama_ecosistema_drn.png` (o `.pdf`)

#### Problemas del diagrama actual

- El cuadro `Infraestructura DGTI / Cuentas UV` muestra `ROL-07` y no `ROL-06`.
- El diagrama no muestra a los aliados consultivos externos (`Sala Braille de la Escuela Normal`, `S2-P14`).
- El diagrama no muestra a los solicitantes externos condicionados (`ROL-07`, `AA-10`, `OUT-06`).
- El cuadro `USBI / DGB` no indica su operación independiente (`RN-08b`, `VAL-09`).
- El diagrama usa flechas de realización `UML` y conserva un borde recortado de `Enterprise Architect`.

#### Instrucciones de cambio

1. Elimina el borde superior de `Enterprise Architect` del lienzo.
2. Reemplaza todas las flechas punteadas de triángulo hueco por líneas conectoras sólidas o punteadas con punta abierta.
3. Cambia el código de rol en `Infraestructura DGTI / Cuentas UV` de `ROL-07` a `ROL-06`.
4. Coloca todas las dependencias institucionales UV dentro del grupo `ROL-06`:
   - `CENDHIU / PUEI (ROL-06)`
   - `DGAE (ROL-06 — diferido a Entrega Subsecuente, AA-01 / AA-05)`
   - `DGTI / Cuentas UV y Lineamientos WCAG (ROL-06 — DE-04)`
   - `Dirección FEI (ROL-06)`
   - `ProFA (ROL-06 — fuera de alcance, OUT-07)`
   - `USBI / DGB (ROL-06 — instancia independiente; solo recomendación, RN-08b)`
5. Agrega un cuadro fuera de la frontera del sistema con la etiqueta `Aliados consultivos externos (p. ej., Sala Braille de la Escuela Normal — S2-P14)`.
6. Conecta ese cuadro con una línea punteada hacia `Coordinación de la UAT (ROL-03)`.
7. Coloca la etiqueta `Consulta externa registrada en CU-03 (FA-02)` sobre esa línea.
8. Agrega un cuadro con borde punteado fuera de la frontera del sistema con la etiqueta `Solicitante externo (ROL-07 — condicionado a AA-10 / OUT-06)`.
9. Guarda el diagrama como `DRN/versionBob/diagrama_ecosistema_drn.png`.

---

## 4. Diagramas de Casos de Uso y Paquetes del DRU (4 Archivos)

> **NOTA:** En `UML 2.5.1`, toda flecha `«extend»` parte del caso extensor y apunta al caso base. Dibújala como línea punteada con punta abierta (`- - - >`).

### 4.1 Diagrama del Paquete 1 (`DRU` Figura 1)

- **Archivo actual:** `DRU/versionBob/Paquete 1.png`
- **Nombre destino:** `DRU/versionBob/paquete1_recepcion_continuidad.png`

#### Problemas del diagrama actual

- La flecha entre `CU-07` y `CU-01` usa `«include»` y apunta de `CU-07` a `CU-01`.
- El óvalo de `CU-02` dice `CU-02: Dar apoyo docente` y no `CU-02: Solicitar apoyo docente`.

#### Instrucciones de cambio

1. Cambia la etiqueta de `CU-02` a `CU-02: Solicitar apoyo docente`.
2. Elimina la flecha `«include»` que va de `CU-07` a `CU-01`.
3. Dibuja una flecha punteada con punta abierta desde `CU-01` hasta `CU-07`.
4. Coloca la etiqueta `«extend»` sobre esa flecha.
5. Agrega la nota `Punto de extensión: FA-01 (nuevo apoyo)` dentro o junto a `CU-07`.
6. Comprueba que `CU-01`, `CU-02` y `CU-07` tengan estos nombres exactos:
   - `CU-01: Solicitar ajuste razonable`
   - `CU-02: Solicitar apoyo docente`
   - `CU-07: Dar continuidad intersemestral`
7. Guarda el diagrama como `DRU/versionBob/paquete1_recepcion_continuidad.png`.

---

### 4.2 Diagrama del Paquete 2 (`DRU` Figura 2)

- **Archivo actual:** `DRU/versionBob/Paquete 2 Produccion y validacion.png`
- **Nombre destino:** `DRU/versionBob/paquete2_produccion_validacion.png`

#### Problemas del diagrama actual

- La flecha entre `CU-05` y `CU-09` usa `«include»` y apunta de `CU-05` a `CU-09`.
- El óvalo de `CU-09` dice `CU-09: Registrar contingencia técnica` y no `CU-09: Gestionar contingencia técnica`.
- `Docente (ROL-02)` no tiene línea de asociación con `CU-03` para el flujo de talleres docentes (`FA-04`).
- Algunas líneas de asociación cruzan por encima de los óvalos.

#### Instrucciones de cambio

1. Cambia la etiqueta de `CU-09` a `CU-09: Gestionar contingencia técnica`.
2. Elimina la flecha `«include»` que va de `CU-05` a `CU-09`.
3. Dibuja una flecha punteada con punta abierta desde `CU-09` hasta `CU-05`.
4. Coloca la etiqueta `«extend»` sobre esa flecha.
5. Agrega la nota `Punto de extensión: EX-01 (falla de equipo)` dentro o junto a `CU-05`.
6. Agrega el actor `Docente (ROL-02)` en el lado derecho como actor secundario.
7. Conecta `Docente (ROL-02)` con `CU-03: Validar solicitud` con una línea sólida.
8. Coloca la etiqueta `(FA-04 talleres)` sobre esa línea.
9. Mueve los iconos de actores para que ninguna línea cruce por encima de un óvalo.
10. Comprueba todos los nombres de casos de uso del Paquete 2:
   - `CU-03: Validar solicitud`
   - `CU-04: Delegar solicitud`
   - `CU-05: Elaborar material adaptado`
   - `CU-06: Revisar material adaptado`
   - `CU-09: Gestionar contingencia técnica` (referencia externa del Paquete 3)
11. Guarda el diagrama como `DRU/versionBob/paquete2_produccion_validacion.png`.

---

### 4.3 Diagrama del Paquete 3 (`DRU` Figura 3)

- **Archivo actual:** `DRU/versionBob/Paquete 3 Operación en Sitio y Reportes.png`
- **Nombre destino:** `DRU/versionBob/paquete3_sitio_reportes.png`

#### Problemas del diagrama actual

- La flecha entre `CU-08` y `CU-09` usa `«include»` y apunta de `CU-08` a `CU-09`.
- El óvalo de `CU-09` dice `CU-09: Registrar contingencia técnica` y no `CU-09: Gestionar contingencia técnica`.
- Las líneas de asociación se cruzan cerca de los actores.

#### Instrucciones de cambio

1. Cambia la etiqueta de `CU-09` a `CU-09: Gestionar contingencia técnica`.
2. Elimina la flecha `«include»` que va de `CU-08` a `CU-09`.
3. Dibuja una flecha punteada con punta abierta desde `CU-09` hasta `CU-08`.
4. Coloca la etiqueta `«extend»` sobre esa flecha.
5. Agrega la nota `Punto de extensión: FA-02 (anomalía en devolución)` dentro o junto a `CU-08`.
6. Comprueba todos los nombres de casos de uso del Paquete 3:
   - `CU-08: Registrar uso presencial`
   - `CU-09: Gestionar contingencia técnica`
   - `CU-10: Generar concentrado estadístico`
7. Mueve las líneas de los actores para que no tapen ninguna etiqueta de texto.
8. Guarda el diagrama como `DRU/versionBob/paquete3_sitio_reportes.png`.

---

### 4.4 Diagrama General de Paquetes de Casos de Uso (`DRU` Figura 4)

- **Archivo actual:** `DRU/versionBob/Paquete Casosde uso.png`
- **Nombre destino:** `DRU/versionBob/diagrama_paquetes_cu.png`

#### Problemas del diagrama actual

- `Paquete 2` tiene elementos sobrantes: `+ Paquete 3: Operación en Sitio y Reportes`, un óvalo vacío `+` y `+ Use Case1`.
- `Paquete 3` tiene dos iconos vacíos de frontera `+`.
- `CU-02` y `CU-09` conservan nombres antiguos.
- La flecha de dependencia apunta de `Paquete 2` a `Paquete 3` con el texto incorrecto `CU-05 incluye CU-09`.

#### Instrucciones de cambio

1. Elimina `+ Paquete 3: Operación en Sitio y Reportes`, el óvalo vacío `+` y `+ Use Case1` de `Paquete 2`.
2. Elimina los dos iconos vacíos `+` de `Paquete 3`.
3. Cambia `CU-02: Dar apoyo docente` a `CU-02: Solicitar apoyo docente` dentro de `Paquete 1`.
4. Cambia `CU-09: Registrar contingencia técnica` a `CU-09: Gestionar contingencia técnica` dentro de `Paquete 3`.
5. Elimina la flecha `«use»` que va de `Paquete 2` a `Paquete 3`.
6. Dibuja una flecha punteada de dependencia con punta abierta desde `Paquete 3` hasta `Paquete 2`.
7. Coloca la etiqueta `«extend» (CU-09 extiende a CU-05 en EX-01)` sobre esa flecha.
8. Mantén exactamente estos elementos en cada paquete:
   - `Paquete 1: Recepción y Continuidad`: `CU-01`, `CU-02`, `CU-07`.
   - `Paquete 2: Producción y Validación`: `CU-03`, `CU-04`, `CU-05`, `CU-06`.
   - `Paquete 3: Operación en Sitio y Reportes`: `CU-08`, `CU-09`, `CU-10`.
9. Guarda el diagrama como `DRU/versionBob/diagrama_paquetes_cu.png`.

---

## 5. Modelo Conceptual del Dominio (`DRU` Figura 5 y `DRS` Figura 1)

- **Archivo actual en DRU:** `DRU/versionBob/ModeloConceptual.jpg`
- **Estado actual en DRS:** Cuadro vacío `\framebox` (`Espacio Reservado`) en `DRS/versionBob/DRSversionBob.tex`
- **Archivos destino:** Usa un mismo diagrama de alta resolución en ambos documentos:
  - `DRU/versionBob/modelo_conceptual_dominio.png` (o `.pdf`)
  - `DRS/versionBob/modelo_conceptual_dominio.png` (o `.pdf`)

> **NOTA:** No pongas tipos de datos de código (`int`, `string`, `bool`, `DateTime`, `TimeSpan`, `List<...>`) ni operaciones `«property»` en un modelo conceptual. Muestra solo nombres de clases, atributos conceptuales, asociaciones y multiplicidades.

#### Problemas del diagrama actual

- El diagrama tiene solo 11 entidades y no incluye la entidad 12 (`EquipoEspecializado`).
- Cada clase contiene tipos de datos de C# y métodos `«property»`.
- `ReporteDeContingenciaDeEquipo` no tiene `FechaHoraDeteccion` ni `FechaHoraDiagnosticoResolucion` (`ME-04`).
- `RegistroDeBitacoraEnSitio` no tiene `VerificacionDevolucion` (`RN-10d`, `RS-08-02`).
- `ConcentradoEstadisticoDeServicios` conserva el atributo antiguo `TipoCorteMensualOSemestral` (`VAL-10`).
- Cuatro multiplicidades no coinciden con `DRU` Sección 4.1 (`AutorizacionDeConsentimiento`, `MaterialDeOrigen`, `AcuerdoDeAjusteValidado` y `EncuestaDeSatisfaccion`).
- `DRS` Figura 1 no tiene imagen del diagrama.

#### Instrucciones de cambio

1. Elimina todos los tipos de C# (`int`, `string`, `bool`, `DateTime`, `TimeSpan`, `List<...>`) de cada clase.
2. Elimina la sección completa de operaciones (`«property» ...()`) de cada clase.
3. Agrega el cuadro de la entidad 12 con el nombre exacto `EquipoEspecializado` y estos 5 atributos:
   - `IdEquipoEspecializado`
   - `NombreOTipoEquipo`
   - `CategoriaRecurso`
   - `RegionAdscripcion`
   - `EstadoEquipo` *(3 valores: `“Disponible”`, `“En uso en sitio”`, `“En revisión / mantenimiento”`)*
4. Actualiza los atributos de `ReporteDeContingenciaDeEquipo`:
   - Elimina `FechaReporte`.
   - Agrega `FechaHoraDeteccion`.
   - Agrega `FechaHoraDiagnosticoResolucion`.
   - Mantén `IdReporteContingencia`, `ObservacionesFalla`, `ViaAtencionTecnica` y `AccionContingencia`.
5. Agrega `VerificacionDevolucion` a `RegistroDeBitacoraEnSitio`.
6. Cambia `TipoCorteMensualOSemestral` a `TipoCortePeriodico` en `ConcentradoEstadisticoDeServicios`.
7. Comprueba que las 12 clases aparezcan con estos nombres exactos:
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
8. Dibuja las 15 asociaciones con las etiquetas y multiplicidades exactas de la tabla siguiente:

| Clase A | Mult. A | Etiqueta de asociación | Mult. B | Clase B | Estilo de línea |
| :--- | :---: | :--- | :---: | :--- | :--- |
| `AutorizacionDeConsentimiento` | `0..1` | `respalda` | `1..*` | `SolicitudDeApoyo` | Sólida |
| `SolicitudDeApoyo` | `1` | `incluye` | `0..1` | `MaterialDeOrigen` | Sólida |
| `SolicitudDeApoyo` | `1` | `formaliza en CU-03/04` | `0..1` | `AcuerdoDeAjusteValidado` | Sólida |
| `AcuerdoDeAjusteValidado` | `1` | `guía en CU-05` | `0..*` | `MaterialAdaptado` | Sólida |
| `SolicitudDeApoyo` | `1` | `evalúa en CU-06` | `0..1` | `EncuestaDeSatisfaccion` | Sólida |
| `ReporteDeContingenciaDeEquipo` | `0..*` | `afecta en CU-09` | `0..*` | `SolicitudDeApoyo` | Sólida |
| `ExpedienteDeContinuidad` | `1` | `conserva historial` | `0..*` | `AcuerdoDeAjusteValidado` | Sólida |
| `ExpedienteDeContinuidad` | `1` | `genera en CU-07` | `0..*` | `NotificacionPreventivaADocente` | Sólida |
| `MaterialAdaptado` | `0..*` | `emplea en CU-05` | `0..1` | `EquipoEspecializado` | Sólida |
| `ReporteDeContingenciaDeEquipo` | `0..*` | `reporta en CU-09` | `1` | `EquipoEspecializado` | Sólida |
| `RegistroDeBitacoraEnSitio` | `0..*` | `registra uso en CU-08` | `1` | `EquipoEspecializado` | Sólida |
| `ConcentradoEstadisticoDeServicios` | `1` | `consolida CU-10` | `0..*` | `SolicitudDeApoyo` | Punteada (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `resume anónim.` | `0..*` | `EncuestaDeSatisfaccion` | Punteada (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `agrega CU-08` | `0..*` | `RegistroDeBitacoraEnSitio` | Punteada (`«use»`) |
| `ConcentradoEstadisticoDeServicios` | `1` | `contabiliza` | `0..*` | `ReporteDeContingenciaDeEquipo` | Punteada (`«use»`) |

9. Guarda el mismo diagrama final para `DRU` Figura 5 y para `DRS` Figura 1.

---

## 6. Prototipos de Baja Fidelidad del DRS (5 Archivos)

> **NOTA:** Usa solo los nombres oficiales de estado de `DRU` Tabla 17 en todas las pantallas:
> 1. `“Pendiente de consentimiento del estudiante”`
> 2. `“En espera de evaluación y validación”`
> 3. `“No viable técnicamente / Orientada”`
> 4. `“Validada por el estudiante”`
> 5. `“En elaboración”`
> 6. `“En contingencia por falla de equipo”`
> 7. `“Lista para revisión del estudiante”`
> 8. `“En reajuste por retroalimentación”`
> 9. `“Entregada y validada”`

### 6.1 Pantalla 1 — Consentimiento y Captura de Solicitud (`CU-01`, `DRS` Figura 2)

- **Archivo:** `DRS/versionBob/PantallaCU-01.png`

#### Problemas del prototipo actual

- El encabezado dice `Solicitar apoyo para ajustes razonables` y no `Solicitar ajuste razonable`.
- La pantalla no tiene control para adjuntar `Material de Origen` ni opción sin archivo (`FA-04`, `RS-01-04`).
- La pantalla no tiene campo `Preferencias iniciales de formato` (`RS-01-04`).
- La pantalla no tiene vista de resumen, botón de confirmación ni botón de cancelación (`RS-01-07`, `RS-01-09`).
- El interruptor `Autorizar notificación a docente` aparece activo antes de que el estudiante dé su consentimiento (`RN-02b`).
- Dos botones muestran la palabra en inglés `Search`.

#### Instrucciones de cambio

1. Cambia el título de la pantalla a `CU-01: Solicitar ajuste razonable`.
2. Reemplaza cada botón `Search` por una etiqueta en español (`Buscar` o un selector estándar).
3. Muestra el interruptor `Autorizar notificación a docente` inactivo hasta que el estudiante acepte el aviso de privacidad (`RS-01-01`, `RS-01-06`).
4. Agrega un control de carga `Material de Origen (opcional)` con una casilla `Solicitar orientación sin adjuntar archivo (FA-04)`.
5. Agrega un campo de texto con la etiqueta `Preferencias iniciales de formato`.
6. Mantén cero campos para diagnósticos médicos, certificados, fotografías o videos (`RS-01-03`).
7. Agrega un panel breve `Resumen de solicitud y consentimiento` con dos botones: `Confirmar registro` y `Cancelar (descartar datos)`.
8. Guarda el prototipo como `DRS/versionBob/PantallaCU-01.png`.

---

### 6.2 Pantalla 2 — Dictamen de Viabilidad y Validación (`CU-03`, `DRS` Figura 3)

- **Archivo:** `DRS/versionBob/PantallaCU-03.png`

#### Problemas del prototipo actual

- El botón `Marcar validada por el estudiante` está en la pantalla de `ROL-03`, y eso no coincide con `RN-01a` ni con `RS-03-02`.
- La pantalla no tiene campos para `Sugerencia técnica de formato`, `Motivo de inviabilidad y orientación` (`FA-01`) ni `Enlace con dependencias o aliados consultivos` (`FA-02`).
- La pantalla no muestra la opción de cierre de talleres docentes (`FA-04`, `RS-03-05`).
- La pantalla contiene texto de plantilla en inglés (`Card content`, `More`).

#### Instrucciones de cambio

1. Elimina el texto de plantilla en inglés `Card content` y `More`.
2. Elimina el botón `Marcar validada por el estudiante` de esta pantalla de `ROL-03`.
3. Reemplaza ese botón por `Enviar propuesta de formato a ROL-01 para validación directa`.
4. Agrega un campo con la etiqueta `Sugerencia técnica de formato`.
5. Agrega una sección `Dictamen no viable (FA-01)` con un campo obligatorio `Motivo técnico y alternativas de orientación` (`RS-03-01`).
6. Agrega una sección `Enlace externo / aliado consultivo (FA-02)` con los campos `Instancia (p. ej., CENDHIU, Sala Braille)`, `Medio` y `Acuerdo` (`RS-03-04`).
7. Agrega una opción para solicitudes de taller docente: `Acordar y cerrar taller/asesoría docente con ROL-02 (FA-04)` (`RS-03-05`).
8. Guarda el prototipo como `DRS/versionBob/PantallaCU-03.png`.

---

### 6.3 Pantalla 3 — Priorización y Delegación (`CU-04`, `DRS` Figura 4)

- **Archivo:** `DRS/versionBob/PantallaCU-04.png`

#### Problemas del prototipo actual

- La tabla de cola tiene texto de plantilla (`Cell Content 1`, `Cell Content 2`, `Cell Content 3`) y el nombre informal `Lucy`.
- El formulario muestra `Fecha límite` y no `Tiempo estimado de entrega (días hábiles)` (`RS-04-03`).
- La pantalla no muestra la carga actual de trabajo de cada miembro de `ROL-05` (`CU-04` paso 1).

#### Instrucciones de cambio

1. Reemplaza `Cell Content 1/2/3` por filas de ejemplo reales en español (por ejemplo, `UAT-2026-0014 | Examen de Álgebra | Validada por el estudiante | Alta`).
2. Reemplaza el nombre `Lucy` por una etiqueta general de rol (por ejemplo, `Prestador de servicio social #1`).
3. Agrega un indicador de carga junto a cada opción de `ROL-05` (por ejemplo, `Carga activa: 2 solicitudes`).
4. Cambia la etiqueta `Fecha límite` a `Tiempo estimado de entrega (días hábiles)`.
5. Mantén una nota visible `Vista técnica restringida: sin datos personales sensibles para ROL-05 (RN-03c)`.
6. Guarda el prototipo como `DRS/versionBob/PantallaCU-04.png`.

---

### 6.4 Pantalla 4 — Vista Técnica Restringida y Entrega (`CU-05`, `DRS` Figura 5)

- **Archivo:** `DRS/versionBob/PantallaCU-05.png`

#### Problemas del prototipo actual

- La pantalla no tiene el botón `Reportar falla de equipo` (`EX-01`, `RS-05-02`), pero el guion de evaluación del `DRS` lo prueba aquí.
- La pantalla no tiene enlace de descarga para `Material de Origen` (`RS-04-02`).
- La pantalla no tiene cuadro de observaciones para `En reajuste por retroalimentación` (`FA-01`, `RS-05-03`).
- La pantalla muestra campos no modelados (`Unidades`, `Fecha limite` sin acento).

#### Instrucciones de cambio

1. Agrega un botón claro con la etiqueta `Reportar falla de equipo (activar CU-09)` (`RS-05-02`).
2. Agrega un botón o enlace con la etiqueta `Descargar Material de Origen` (`RS-04-02`).
3. Agrega un panel de solo lectura con la etiqueta `Observaciones de reajuste del estudiante (FA-01 — sin PII)` (`RS-05-03`).
4. Elimina el campo `Unidades`.
5. Cambia `Fecha limite` a `Tiempo estimado de entrega (días hábiles)`.
6. Mantén cero campos de datos personales del estudiante (`Nombre`, `Matrícula`, `Contacto`, `Condición`) en esta pantalla (`PC-01`, `RN-03c`).
7. Mantén los campos `Material Adaptado (archivo o referencia física)`, `Equipo Especializado utilizado` y `Notas técnicas`.
8. Guarda el prototipo como `DRS/versionBob/PantallaCU-05.png`.

---

### 6.5 Pantalla 5 — Seguimiento, Confirmación de Formato y Reserva Docente (`ROL-01`, `DRS` Figura 6)

- **Archivo:** `DRS/versionBob/PantallaCU-07CU-03.png`

#### Problemas del prototipo actual

- El encabezado dice `CU-02 consultar seguimiento`, lo cual es incorrecto (`CU-02` es `Solicitar apoyo docente`).
- La tabla repite el encabezado `Estado` dos veces (`Estado | Solicitud | Estado`). La columna 1 contiene folios `UAT-01` y `UAT-02`.
- La barra de progreso usa estados fuera del catálogo oficial (`Recibida`, `En evaluación`, `Validada`, `Lista para entrega`).
- La pantalla no tiene un botón para que `ROL-01` confirme el formato (`CU-03` paso 4, `RS-03-02`).
- El cuadro de diálogo inferior tiene solo un icono `?` y botones en inglés (`Cancel`, `OK`) sin mensaje.

#### Instrucciones de cambio

1. Cambia el encabezado de `CU-02 consultar seguimiento` a `Seguimiento de solicitudes, validación de formato (CU-03) y continuidad (CU-07)`.
2. Cambia el encabezado de la primera columna de `Estado` a `Folio` para que diga `Folio | Solicitud | Estado`.
3. Reemplaza los estados de la barra de progreso por los estados oficiales exactos de `DRU` Tabla 17:
   - `En espera de evaluación y validación`
   - `Validada por el estudiante`
   - `En elaboración`
   - `Lista para revisión del estudiante`
   - `Entregada y validada`
4. Agrega un botón claro `Confirmar formato acordado (CU-03)` para solicitudes en estado `“En espera de evaluación y validación”` (`RS-03-02`).
5. Mantén el interruptor de privacidad `Autorizar / Reservar notificación preventiva a docentes (CU-07, RN-02b)`.
6. Reemplaza el texto del diálogo inferior por una pregunta clara en español: `¿Confirmas el cambio de preferencia de notificación a docentes?`.
7. Cambia las etiquetas de los botones del diálogo a `Cancelar` y `Confirmar`.
8. Guarda el prototipo como `DRS/versionBob/PantallaCU-07CU-03.png`.

---

## 7. Lista de Comprobación Final Antes de Entregar

Aplica esta lista a los 12 archivos antes de enviarlos al equipo de LaTeX:

- [ ] Ninguna imagen tiene bordes ni marcas de agua de `Enterprise Architect`.
- [ ] Ningún diagrama ni prototipo tiene palabras en inglés ni texto de plantilla.
- [ ] Todas las flechas del Diagrama de Contexto (`DRN`) apuntan en la dirección emisor $\rightarrow$ receptor con punta sólida.
- [ ] `DGTI` muestra `ROL-06` (no `ROL-07`) en el Diagrama de Ecosistema (`DRN`).
- [ ] Las tres flechas condicionales del `DRU` usan `«extend»` y apuntan del extensor al base (`CU-01` $\rightarrow$ `CU-07`, `CU-09` $\rightarrow$ `CU-05`, `CU-09` $\rightarrow$ `CU-08`).
- [ ] `CU-02` dice `Solicitar apoyo docente` y `CU-09` dice `Gestionar contingencia técnica` en todos los diagramas.
- [ ] El Modelo Conceptual del Dominio tiene las 12 entidades, con `EquipoEspecializado`, cero tipos de C# y multiplicidades exactas.
- [ ] Existe una misma imagen final del Modelo Conceptual para `DRU` Figura 5 y para `DRS` Figura 1.
- [ ] Las cinco pantallas del `DRS` usan los estados oficiales de `DRU` Tabla 17 y cumplen `RN-01a`, `RN-02b`, `RN-03c` y `RS-05-02`.
- [ ] Todos los nombres de archivo usan caracteres ASCII limpios sin espacios ni dobles extensiones.
