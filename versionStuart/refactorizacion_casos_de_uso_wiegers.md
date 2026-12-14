# Refactorización Integral de Casos de Uso y Sincronización de Línea Base (Versión Stuart)

**Fecha:** 12 de diciembre de 2026  
**Alcance:** Línea Base **Versión Stuart** (`DRUversionStuart.tex`, `DRSversionStuart.tex` y `DRNversionStuart.tex`)  
**Marco de referencia aplicado:**
- Karl Wiegers & Joy Beatty, *Software Requirements* (3.ª ed., Capítulo 8: *Understanding User Requirements*).
- Karl Wiegers & Candase Hokanson, *Software Requirements Essentials* (Práctica 8: *Understand how users will use the product*).

---

## 1. Resumen Ejecutivo

Se ejecutó una refactorización completa de los diez casos de uso (`CU-01` a `CU-10`) en el **DRU Versión Stuart**, propagando de manera sincronizada todos los cambios de identificadores de flujos (`FA`/`EX`), precondiciones (`PRE`), postcondiciones (`POS`) y números de paso hacia las tablas derivadas del **DRU**, la totalidad de los 41 requisitos funcionales, diccionario de datos, recorrido de verificación y matriz de trazabilidad del **DRS**, y las columnas de trazabilidad explícita del **DRN**.

### Resultados de compilación y auditoría automatizada

| Documento | Archivo fuente | PDF generado | Páginas | Advertencias LaTeX / Hyperref | Overfull `\hbox` | Referencias obsoletas activas |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **DRN** | `versionStuart/drn/DRNversionStuart.tex` | `versionStuart/drn/DRNversionStuart.pdf` | 26 | 0 | 0 | 0 |
| **DRU** | `versionStuart/dru/DRUversionStuart.tex` | `versionStuart/dru/DRUversionStuart.pdf` | 55 | 0 | 0 | 0 |
| **DRS** | `versionStuart/drs/DRSversionStuart.tex` | `versionStuart/drs/DRSversionStuart.pdf` | 34 | 0 | 0 | 0 |

> **Integridad de línea base conservada:** Se mantuvieron intactos los 10 identificadores de casos de uso (`CU-01`–`CU-10`), los 41 identificadores de requisitos funcionales (`RS-01-01`–`RS-10-03`), las 19 reglas atómicas (`RN-01a`–`RN-10d`), los 16 asuntos abiertos (`AA-01`–`AA-16`), el glosario homologado de 42 términos, las entradas históricas del *Control de Revisiones*, el registro histórico de inspección (`DEF-01`–`DEF-23`) y la petición cerrada `SC-01_Peticion_de_Cambios_LineaBase_Stuart.tex`.

---

## 2. Buenas Prácticas de Wiegers, Beatty y Hokanson Aplicadas

1. **Separación estricta entre Flujos Alternos (`FA`) y Excepciones (`EX`):**
   - **`FA-XX` (Flujo Alterno):** Variaciones legítimas que **sí alcanzan el objetivo del caso de uso** (por ejemplo, autoidentificación en Censo Anual, solicitud sin archivo adjunto, solicitud/cierre de taller docente, uso autónomo con manuales, reparación interna resuelta).
   - **`EX-XX` (Excepción):** Condiciones de error, validación fallida, rechazo de consentimiento, inviabilidad técnica/alcance, cancelación antes de confirmar, disconformidad o falla de equipo que **impiden completar el objetivo normal** del caso de uso.
   - Se incorporaron excepciones faltantes de validación y cancelación en `CU-04` (`EX-01`, `EX-02`), `CU-05` (`EX-02`, `EX-03`), `CU-07` (`EX-01`), `CU-08` (`EX-02`), `CU-09` (`EX-01`) y `CU-10` (`EX-01`).
2. **Eliminación de dependencias procedimentales entre casos de uso:**
   - Ningún caso de uso invoca, encadena o remite por código a otro `CU-XX` dentro de su descripción, disparador, precondiciones, postcondiciones, garantías o pasos narrativos. Las relaciones de dependencia se expresan mediante **estados observables del dominio** (por ejemplo, `"Validada por el estudiante"` en lugar de *"al concluir CU-03"*).
   - Las únicas referencias cruzadas a otros casos de uso que se conservan corresponden a puntos formales de extensión UML (`«extend»`) en la fila *Incluye y extiende* y en el punto de extensión exacto (`CU-07` $\leftarrow$ `CU-01`; `CU-05` $\leftarrow$ `CU-09`; `CU-08` $\leftarrow$ `CU-09`).
3. **Supuesto global de autenticación en lugar de precondiciones repetitivas:**
   - Se introdujo una nota explícita de **Supuesto global de autenticación institucional (`SU-01`)** al inicio de la Sección 2.3 del DRU, eliminando el repetitivo `PRE-01: El actor ha iniciado sesión...` en los 10 casos de uso.
   - Las precondiciones específicas de negocio restantes fueron renumeradas a `PRE-01` (y en `CU-01`, `CU-02` y `CU-10` se declara `Ninguna (aplica el supuesto global de autenticación institucional)`).
4. **Diálogo actor–sistema en respuesta al Disparador y pasos atómicos dentro de la frontera del sistema:**
   - La condición iniciadora del **Actor Principal** se declara en el campo **`Disparador`** (`EV-XX`), y el **paso 1 del Flujo normal** corresponde siempre al **diálogo inicial del `SISTEMA`** que responde a dicha condición (evitando duplicar el disparador como paso 1 y manteniendo una alternancia limpia `SISTEMA` $\leftrightarrow$ `ACTOR`).
   - Se dividieron pasos compuestos sobrecargados (`CU-04` antiguo paso 7 $\rightarrow$ pasos 7 y 8; `CU-07` antiguo paso 7 $\rightarrow$ pasos 7 y 8).
   - Se retiraron pasos físicos fuera de la frontera del software (`CU-05 FA-01` antiguo paso 2; `CU-08` antiguos pasos 2 y 5 sobre entrega/verificación física fuera del sistema), conservando solo la interacción registrable en el sistema.
   - Se eliminaron condicionales `si / en caso contrario` incrustados dentro de un solo paso (`CU-03 FA-03` paso 1 remitido a `EX-01`; `CU-09 FA-02` paso 2 separado con su bifurcación clara).
5. **Postcondiciones puras del flujo normal:**
   - Se limpiaron de `POS-01` y `POS-02` los resultados alternos entre paréntesis (como `POS-02` de `CU-02` para talleres y `POS-02` parcial de `CU-03` para consentimiento diferido), trasladando cada postcondición alterna al cierre explícito de su respectivo `FA`.
6. **Limpieza editorial y trazabilidad de actores secundarios:**
   - Se retiraron etiquetas editoriales (`[Supuesto]`, `[TBD -> AA-XX]`, `(ME-03/04)`, `(EV-05, IN-04)`) de los pasos narrativos, reubicándolas en la fila *Evidencia*.
   - Se alineó la lista de actores secundarios con los diagramas (se incorporó `DOCENTE` como actor secundario en `CU-07`, se unificó `ADMINISTRACIÓN DE LA UAT o PRESTADOR DE SERVICIO SOCIAL` en `CU-08` y se corrigió el salto de actor en `CU-09`).
   - Se corrigió el formato de `Incluye y extiende` en `CU-01` (`Extiende a («extend»): CU-07`, punto de extensión `paso 4 / FA-01`).

---

## 3. Tablas Maestras de Remapeo (`CU-01` a `CU-10`)

### 3.1 Remapeo de Flujos Alternos (`FA`), Excepciones (`EX`) y Precondiciones (`PRE`)

| Caso de Uso | Identificador anterior | Identificador nuevo | Naturaleza del cambio |
| :--- | :--- | :--- | :--- |
| **CU-01** | `PRE-01` (sesión) | *(Supuesto global)* | Retirada de precondición repetitiva (`Ninguna`) |
| **CU-01** | `FA-01` (rechazo consentimiento) | **`EX-01`** | Reclasificado como excepción (no cumple objetivo) |
| **CU-01** | `FA-02` (falta dato obligatorio) | **`EX-02`** | Reclasificado como excepción de validación |
| **CU-01** | `FA-03` (Censo Anual `EV-11`) | **`FA-01`** | Renumerado como primer flujo alterno válido |
| **CU-01** | `FA-04` (sin Material de Origen) | **`FA-02`** | Renumerado como segundo flujo alterno válido |
| **CU-01** | `FA-05` (cancelación por estudiante) | **`EX-03`** | Reclasificado como excepción de cancelación |
| **CU-02** | `PRE-01` (sesión) | *(Supuesto global)* | Retirada de precondición repetitiva (`Ninguna`) |
| **CU-02** | `FA-01` (taller/asesoría docente) | **`FA-01`** | Sin cambio de ID (absorbe antigua `POS-02` en paso 6) |
| **CU-02** | `FA-02` (falta dato obligatorio) | **`EX-01`** | Reclasificado como excepción de validación |
| **CU-02** | `FA-03` (cancelación por docente) | **`EX-02`** | Reclasificado como excepción de cancelación |
| **CU-03** | `PRE-02` (solicitud en espera/pendiente) | **`PRE-01`** | Renumerada tras retirar `PRE-01` de sesión |
| **CU-03** | `FA-01` (inviabilidad técnica `RN-06`) | **`EX-01`** | Reclasificado como excepción; incluye también exclusión ProFA / no tecnológica (`RN-09a`) |
| **CU-03** | `FA-02` (contacto dependencia/aliado) | **`FA-01`** | Renumerado como primer flujo alterno válido |
| **CU-03** | `FA-03` (consentimiento pendiente docente) | **`FA-02`** | Renumerado (absorbe antigua `POS-02` parcial) |
| **CU-03** | `FA-04` (evaluación/cierre taller docente) | **`FA-03`** | Renumerado; condicional de exclusión remitido a `EX-01` |
| **CU-04** | `PRE-02` (solicitud validada) | **`PRE-01`** | Renumerada tras retirar `PRE-01` de sesión |
| **CU-04** | `FA-01` (reordenamiento prioridad) | **`FA-01`** | Sin cambio de ID |
| **CU-04** | *(no existía)* | **`EX-01`** | Nueva excepción: datos de priorización/asignación incompletos |
| **CU-04** | *(no existía)* | **`EX-02`** | Nueva excepción: delegación cancelada antes de confirmar |
| **CU-05** | `PRE-02` (solicitud en elaboración/reajuste) | **`PRE-01`** | Renumerada tras retirar `PRE-01` de sesión |
| **CU-05** | `FA-01` (reajuste por retroalimentación) | **`FA-01`** | Sin cambio de ID (retirado paso físico externo) |
| **CU-05** | `EX-01` (falla de equipo — `«extend»` CU-09) | **`EX-01`** | Sin cambio de ID (punto de extensión en paso 4) |
| **CU-05** | *(no existía)* | **`EX-02`** | Nueva excepción: falta adjuntar Material Adaptado o referencia física |
| **CU-05** | *(no existía)* | **`EX-03`** | Nueva excepción: registro cancelado antes de confirmar |
| **CU-06** | `PRE-02` (solicitud lista para revisión) | **`PRE-01`** | Renumerada tras retirar `PRE-01` de sesión |
| **CU-06** | `FA-01` (disconformidad y reajustes `RN-01b`) | **`EX-01`** | Reclasificado como excepción (no cierra entrega) |
| **CU-06** | `FA-02` (omite encuesta opcional) | **`FA-01`** | Renumerado como único flujo alterno válido |
| **CU-07** | `PRE-02` (expediente previo existente) | **`PRE-01`** | Renumerada tras retirar `PRE-01` de sesión |
| **CU-07** | `FA-01` (nuevo ajuste — `«extend»` CU-01) | **`FA-01`** | Sin cambio de ID (punto de extensión en paso 4) |
| **CU-07** | `FA-02` (reserva ante docentes `RN-02b`) | **`FA-02`** | Sin cambio de ID |
| **CU-07** | *(no existía)* | **`EX-01`** | Nueva excepción: falta de confirmación del estudiante o baja académica (`AA-14`) |
| **CU-08** | `PRE-02` (equipo disponible y horario 8:00–16:00) | **`PRE-01`** | Renumerada tras retirar `PRE-01` de sesión |
| **CU-08** | `FA-01` (uso autónomo con manuales) | **`FA-01`** | Sin cambio de ID |
| **CU-08** | `FA-02` (falla al devolver — `«extend»` CU-09) | **`EX-01`** | Reclasificado como excepción (punto de extensión paso 4) |
| **CU-08** | *(no existía)* | **`EX-02`** | Nueva excepción: datos incompletos, equipo no disponible o fuera de horario 8:00–16:00 h |
| **CU-09** | `PRE-02` (equipo registrado en inventario) | **`PRE-01`** | Renumerada tras retirar `PRE-01` de sesión |
| **CU-09** | `FA-01` (reparación interna servicio social) | **`FA-01`** | Sin cambio de ID |
| **CU-09** | `FA-02` (cierre contingencia y reactivación) | **`FA-02`** | Sin cambio de ID |
| **CU-09** | *(no existía)* | **`EX-01`** | Nueva excepción: datos incompletos o cancelación antes de confirmar |
| **CU-10** | `PRE-01` (sesión) | *(Supuesto global)* | Retirada de precondición repetitiva (`Ninguna`) |
| **CU-10** | `FA-01` (corte semestral `EV-12b`) | **`FA-01`** | Sin cambio de ID |
| **CU-10** | `FA-02` (periodo sin movimientos) | **`FA-02`** | Sin cambio de ID |
| **CU-10** | *(no existía)* | **`EX-01`** | Nueva excepción: periodo inválido o emisión cancelada antes de confirmar |

### 3.2 Remapeo de Numeración de Pasos del Flujo Normal

En los 10 casos de uso, el **paso 1** corresponde al diálogo inicial del `SISTEMA` en respuesta al `Disparador` provocado por el Actor Principal:

| Caso de Uso | Pasos anteriores | Pasos nuevos | Detalle del ajuste estructural |
| :--- | :---: | :---: | :--- |
| **CU-01** | 1–12 | **1–12** | Numeración conservada; paso 1 = respuesta del sistema al disparador (`EV-01a`/`EV-11`). |
| **CU-02** | 1–12 | **1–12** | Numeración conservada; paso 1 = respuesta del sistema al disparador (`EV-01b`/`EV-05`). |
| **CU-03** | 1–6 | **1–6** | Numeración conservada; paso 1 = sistema presenta detalles al seleccionar la solicitud (`EV-02a`). |
| **CU-04** | 1–8 | **1–9** | Pasos `1..6` conservados; antiguo paso `7` dividido en `7` (actualiza acuerdo/vista restringida) y `8` (notificaciones); cierre en paso `9`. |
| **CU-05** | 1–8 | **1–8** | Numeración conservada; paso 1 = sistema muestra solicitudes asignadas bajo vista restringida (`EV-03`). |
| **CU-06** | 1–7 | **1–7** | Numeración conservada; paso 1 = sistema presenta Material Adaptado y Acuerdo al estudiante (`EV-04`). |
| **CU-07** | 1–8 | **1–9** | Pasos `1..6` conservados; antiguo paso `7` dividido en `7` (actualiza expediente) y `8` (emite Notificación Preventiva a Docente); cierre en paso `9`. |
| **CU-08** | 1–8 | **1–6** | Retirados los 2 pasos físicos fuera de frontera; paso `1` solicita datos, paso `2` captura, paso `3` registra entrada (`En uso en sitio`), pasos `4–5` registran verificación de devolución y cierre (`Disponible`), paso `6` termina. |
| **CU-09** | 1–8 | **1–8** | Numeración conservada; paso 1 = sistema solicita datos del equipo afectado (`EV-08` / extensión / `FA-02`). |
| **CU-10** | 1–7 | **1–7** | Numeración conservada; paso 1 = sistema solicita tipo de corte y periodo (`EV-12a`/`EV-12b`). |

---

## 4. Inventario de Cambios Sincronizados por Documento

### 4.1 DRU (`versionStuart/dru/DRUversionStuart.tex`)
- **Convenciones (Sec. 1.3):** Precisión de la distinción Wiegers entre `FA-XX` (flujo alterno válido que cumple el objetivo) y `EX-XX` (excepción/error que impide completarlo).
- **Tabla 5 (*Casos de Uso consolidados*):** Actualizadas referencias `CU-01 (FA-01 / EX-01)`, `CU-03 (FA-02 / FA-03)` y `CU-08 (EX-01)`.
- **Sección 2.3 (*Descripción de cada caso*):**
  - Nota global de autenticación (`Supuesto global de autenticación institucional`).
  - Refactorización integral de las 10 tablas (`CU-01` a `CU-10`) con fecha actualizada al `12/12/2026`.
  - Conservadas las 10 subsecciones `\subsubsection{CU-XX: ...}` en el índice y su alineación exacta de página con las Tablas 6 a 15 (págs. 14–31).
- **Sección 3 (*Tabla Evento-Respuesta*, Tabla 16):** Actualizados `EV-08` (`CU-08 EX-01`) y `EV-11` (`CU-01 FA-01`).
- **Sección 4.1 (*Catálogo de Estados*, Tabla 17 y *Diccionario de Datos*, Tablas 18–19):** Sincronizados todos los `FA`/`EX`, eliminada la cita a `CU-02 POS-02`, actualizados `CU-08 paso 3 / paso 5 / EX-01`, `DD-010` (`CU-01 pasos 6–7`), `DD-014`, `DD-015`, `DD-019`, `DD-022`, `DD-023`, `DD-027`, `DD-036` y `DD-043`.
- **Sección 4.2 (*Reglas de Negocio* y *Tablas de Decisión 1–3*):** Sincronizadas `RN-02a`, `RN-02b` (`CU-07 paso 5`), `RN-06` (`CU-03 EX-01`), `RN-08a` (`CU-08 EX-01`), `RN-09a` (`CU-03 FA-03, EX-01`), `RN-10a` (`CU-01 EX-01`), `RN-10d` (`CU-08 pasos 4–5, EX-01`), Tabla de Decisión 1 (`A1`–`A5`) y Tabla de Decisión 3 (`A2`: `CU-07 pasos 7–8`).
- **Sección 5 (`PC-04`):** Actualizado el recorrido de prueba de accesibilidad sin ratón a `CU-01 pasos 1 a 11` y alertas `EX-02`.
- **Sección 6 (*Asuntos Abiertos* y *Matriz de Trazabilidad*):** Sincronizados `AA-01`, `AA-02`, `AA-04`, `AA-13` (`pasos 3–4 de CU-05`) y las filas de `CU-01`, `CU-03` y `CU-08` en la Tabla 25.
- **Apéndice A (*Glosario*):** Actualizado `Autoidentificación voluntaria / Censo Anual` a `CU-01 FA-01`.

### 4.2 DRS (`versionStuart/drs/DRSversionStuart.tex`)
- **Convenciones (Sec. 1.5):** Homologada la definición `FA-XX / EX-XX` con el DRU.
- **Sección 3 (`3.1` a `3.10`, 41 requisitos `RS-01-01`–`RS-10-03`):**
  - Actualizados todos los orígenes, enunciados y criterios *Dado-Cuando-Entonces* conforme a las tablas de remapeo de la Sección 3 de este informe.
  - Enlazadas las nuevas excepciones (`CU-04 EX-01/EX-02` en `RS-04-01`/`RS-04-03`; `CU-05 EX-02/EX-03` en `RS-05-01`; `CU-07 EX-01` en `RS-07-04`; `CU-08 EX-02` en `RS-08-01`; `CU-09 EX-01` en `RS-09-01`/`RS-09-03`; `CU-10 EX-01` en `RS-10-01`) para mantener cobertura del 100%.
- **Sección 4 (*Modelo y Diccionario de Datos Primitivos*):** Actualizada la tabla de entidades (`Expediente de Continuidad`: `CU-01 FA-01`) y las 31 filas con citas de paso/`FA`/`EX` en el Diccionario de Datos Primitivos.
- **Sección 5.1 (*Interfaces de Usuario*) y Sección 6 (`PC-04`):** Actualizados a `EX-02` y `CU-01 pasos 1 a 11`.
- **Sección 7 (*Verificación y Validación*):**
  - Nota aclaratoria en *Registro de Inspección Formal* indicando que las citas de `DEF-01`–`DEF-23` preservan la numeración histórica vigente durante la inspección en v0.2/Bob.
  - Actualizadas las descripciones alternas de `PantallaCU-01` (`FA-02`) y `PantallaCU-03` (`EX-01`, `FA-01`, `FA-03`).
  - Reconstruido el **Recorrido Paso a Paso de `CU-01`** con los 12 pasos del flujo normal (paso 1 = respuesta del sistema al disparador), `FA-01`–`FA-02` y `EX-01`–`EX-03` (0 vacíos).
  - Actualizado `VAL-14` (`CU-03 FA-01`).
- **Apéndices A, B y C:** Homologados el Glosario (`CU-01 FA-01`), el Catálogo de 19 Reglas (`RN-06`, `RN-08a`, `RN-08b`, `RN-09a`, `RN-10a`) y las 41 filas funcionales de la **Matriz de Trazabilidad Bidireccional Completa** (Apéndice C).

### 4.3 DRN (`versionStuart/drn/DRNversionStuart.tex`)
- Respetando estrictamente la convención previa de **no introducir menciones de `CU`/`FA`/`EX` en prosa ni en celdas descriptivas**, se actualizaron únicamente las columnas explícitas de referencia y trazabilidad:
  - **Tabla 4 (*Objetivos de Negocio*):** `OB-01` (`CU-08 EX-01`), `OB-02` (`CU-01 FA-01`) y `OB-03` (`CU-03 FA-03`).
  - **Tabla 8 (*Características Principales*, columna `Casos:`):** `IN-01` (`CU-03 FA-02`), `IN-03` (`CU-01 FA-01`) e `IN-04` (`CU-01 EX-01`, `CU-03 FA-03`).
  - **Tabla 14 (*Asuntos Abiertos*, columna `¿Qué decisión bloquea?`):** `AA-01` (`CU-03 FA-01`), `AA-02` (`CU-01 FA-01`), `AA-04` (`CU-03 FA-02`) y `AA-13` (`pasos 3--4 de CU-05`).

---

## 5. Auditoría Visual de Diagramas y Prototipos: Qué Debes Actualizar

Se inspeccionaron visualmente las **16 imágenes PNG** ubicadas en `versionStuart/imagenes/`. A continuación se clasifica exactamente qué requiere cambio obligatorio en **Enterprise Architect 15** o en tus *wireframes*, qué es opcional/recomendado y qué permanece 100% vigente.

### 5.1 Cambios OBLIGATORIOS (requieren reexportar PNG)

#### 1. `diagrama_estados_dominio.png` (DRU Figura 5 — Sección 4.1)
Este es el **único diagrama** con identificadores `FA-XX` desactualizados tras la refactorización. Debes editar **7 etiquetas de transición** en Enterprise Architect y reexportar el PNG:

| Subdiagrama | Transición (Estado origen $\rightarrow$ Estado destino) | Etiqueta actual en la imagen | Etiqueta nueva obligatoria |
| :--- | :--- | :--- | :--- |
| **A. Solicitud de Apoyo** | `Pendiente de consentimiento del estudiante` $\rightarrow$ `En espera de evaluación y validación` | `CU-03 FA-03 [RN-02a]` | **`CU-03 FA-02 [RN-02a]`** |
| **A. Solicitud de Apoyo** | `En espera de evaluación y validación` $\rightarrow$ `No viable técnicamente / Orientada` | `CU-03 FA-01 [RN-06]` | **`CU-03 EX-01 [RN-06, RN-09a]`** *(o `CU-03 EX-01 [RN-06]`)* |
| **A. Solicitud de Apoyo** | `En espera de evaluación y validación` $\rightarrow$ `Entregada y validada` | `CU-03 FA-04 [Taller]` | **`CU-03 FA-03 [Taller]`** |
| **A. Solicitud de Apoyo** | `Lista para revisión del estudiante` $\rightarrow$ `En reajuste por retroalimentación` | `CU-06 FA-01 [RN-01b]` | **`CU-06 EX-01 [RN-01b]`** |
| **B. Equipo Especializado** | `En uso en sitio` $\rightarrow$ `En revisión / mantenimiento` | `CU-08 FA-02 / CU-09` | **`CU-08 EX-01 / CU-09`** |
| **C. Expediente de Continuidad** | `Initial` $\rightarrow$ `Continuidad activa en semestre` | `CU-01 FA-03 [Autoriza aviso]` | **`CU-01 FA-01 [Autoriza aviso]`** |
| **C. Expediente de Continuidad** | `Initial` $\rightarrow$ `Continuidad activa (reserva ante docentes)` | `CU-01 FA-03 [RN-02b reserva]` | **`CU-01 FA-01 [RN-02b reserva]`** |

> Las demás etiquetas de `diagrama_estados_dominio.png` (`CU-01 / CU-02 FA-01`, `CU-02 [Docente]`, `CU-03 [RN-01a]`, `CU-04 [RN-05, RN-03c]`, `CU-05 [EV-03]`, `CU-05 EX-01 / CU-09 [RN-08a]`, `CU-05 FA-01 [Corregido]`, `CU-06 [RN-01b, RN-07]`, `CU-07 FA-02 [RN-02b]`, `CU-09 FA-01 / FA-02`, `CU-09 FA-02 [Equipo reparado]`, `CU-09 FA-02 [Irreparable / Orientada]`) **permanecen correctas y no deben tocarse**.

---

### 5.2 Ajustes RECOMENDADOS / OPCIONALES (consistencia fina y estilo)

Estos cambios **no rompen trazabilidad** ni muestran códigos erróneos, pero elevan aún más la coherencia visual frente al texto del DRN, DRU y DRS:

1. **`diagrama_ecosistema_drn.png` (DRN Figura 4):**
   - Para cumplir también visualmente tu criterio de no mencionar códigos `CU-XX` en el cuerpo del DRN ni usar rayas largas (`—`):
     - Cambiar `Consulta técnica externa documentada en CU-03` $\rightarrow$ **`Consulta técnica externa documentada`**.
     - Cambiar `Impresoras Braille/3D, JAWS, NVDA, ZoomText — registro humano en CU-08/CU-09 sin telemetría` $\rightarrow$ **`Impresoras Braille/3D, JAWS, NVDA, ZoomText (registro manual en sitio y contingencias, sin telemetría)`**.
     - Cambiar la caja `ProFA — Programa de Formación de Académicos` $\rightarrow$ **`ProFA (Programa de Formación de Académicos)`**.
2. **`paquete3_sitio_reportes.png` (DRU Figura 3):**
   - En `CU-09` refactorizado, `Coordinación de la UAT` no solo recibe notificación de fallas mayores, sino que también participa activamente registrando gestión ante el CENDHIU y cerrando/reactivando contingencias (`FA-02`). Puedes cambiar la flecha unidireccional `Gestionar contingencia técnica` $\rightarrow$ `Coordinación de la UAT` a una **asociación sin punta de flecha o bidireccional** (y opcionalmente agregar una flecha saliente hacia `Estudiante en situación de discapacidad` por el aviso de contingencia).
3. **`paquete2_produccion_validacion.png` (DRU Figura 2):**
   - Opcionalmente, si buscas simetría absoluta en la representación de actores secundarios notificados respecto a `Paquete 1`, podrías añadir flechas salientes de notificación desde `Delegar solicitud` hacia `Prestador de servicio social` y `Estudiante en situación de discapacidad`, y desde `Elaborar material adaptado` hacia `Estudiante en situación de discapacidad`. *(En UML/Wiegers omitir receptores pasivos de notificaciones es aceptable para mantener legibilidad; queda a tu criterio).*
4. **Prototipos de baja fidelidad del DRS (`PantallaCU-01.png` a `PantallaCU-07CU-03.png`):**
   - **Ninguno contiene códigos `FA`/`EX` obsoletos.** Si decides pulir los *wireframes*:
     - **`PantallaCU-03.png`:** Ampliar el radio button `No viable por capacidad física` a **`No viable por capacidad física o fuera de alcance tecnológico`** (para cubrir `RN-09a` / ProFA en `CU-03 EX-01`).
     - **`PantallaCU-04.png`:** Agregar un botón **`Cancelar`** junto a `Guardar acuerdo y Delegar` para ilustrar `CU-04 EX-02`.
     - **`PantallaCU-07CU-03.png`:** Reemplazar el texto de prueba `Técnica usada: XXXXXXXX` por un ejemplo del dominio como **`Formato sugerido: Texto plano (.txt) sin formato`**.

---

### 5.3 Diagramas verificados que NO requieren ningún cambio

| Archivo PNG | Ubicación | Motivo de vigencia |
| :--- | :--- | :--- |
| `paquete1_recepcion_continuidad.png` | DRU Fig. 1 | `Docente` ya está conectado como actor secundario de `Dar continuidad intersemestral` (`CU-07`) y la relación `«extend»` desde `CU-01` es correcta. |
| `diagrama_paquetes_cu.png` | DRU Fig. 4 | Su única etiqueta (`CU-09 extiende a CU-05 (EX-01) «extend»`) conservó exactamente el mismo código `EX-01`. |
| `modelo_conceptual_dominio.png` | DRU Fig. 6 / DRS Fig. 1 | Las 12 entidades, atributos y relaciones citan únicamente códigos `CU-03` a `CU-10` sin códigos `FA`/`EX`. |
| `diagrama_contexto_drn.png` | DRN Fig. 3 | Sin códigos `CU`/`FA`/`EX`; flujos de los 5 roles directos totalmente consistentes. |
| `diagrama_feature_tree_drn.png` | DRN Fig. 5 | Árbol de 6 características (`IN-01`–`IN-06`) consistente con la Tabla 8 del DRN. |
| `diagrama_ishikawa_drn.png` | DRN Fig. 1 | Análisis causa-raíz sin dependencia de numeración de flujos. |
| `diagrama_objetivos_drn.png` | DRN Fig. 2 | 4 objetivos (`OB-01`–`OB-04`) y 6 características (`IN-01`–`IN-06`) 100% alineados. |
| `PantallaCU-01.png` y `PantallaCU-05.png` | DRS Figs. 2 y 5 | Campos, botones (`Cancelar`, `Confirmar registro`, `Reportar falla de equipo`, `Registrar entrega`) y vista restringida coinciden con los flujos refactorizados. |

---

## 6. Recomendación Arquitectónica Opcional para Iteraciones Futuras (*Coffee-Break Test*)

De acuerdo con la *prueba de la pausa para el café* (*coffee-break test* de Wiegers & Beatty, Cap. 8), un caso de uso ideal ocurre en una sola sesión continua de interacción. En la Línea Base Stuart se conservaron intactos los **10 identificadores oficiales (`CU-01`–`CU-10`)** para no fracturar la trazabilidad de la línea base ni alterar los diagramas de paquetes; sin embargo, si en una futura solicitud de cambio (`SC-02`) se decide refinar aún más la granularidad operativa, los dos candidatos naturales a dividir en dos sesiones independientes son:

1. **`CU-08` (*Registrar uso presencial*):** La apertura de sesión (entrada, pasos 1–3) y el cierre con verificación de devolución (salida, pasos 4–5) ocurren en momentos distintos separados por el tiempo de uso del equipo. Podría dividirse en *Registrar inicio de uso presencial* y *Registrar devolución y cierre de uso presencial*.
2. **`CU-09` (*Gestionar contingencia técnica*):** El reporte inicial de falla (flujo normal) y la reactivación tras mantenimiento correctivo mayor ante el CENDHIU (`FA-02`) pueden estar separados por días o semanas. Podría dividirse en *Reportar contingencia de equipo* y *Cerrar contingencia y reactivar solicitudes*.

Mientras tanto, ambos flujos están claramente delimitados temporalmente en el DRU actual y cubiertos al 100% por `RS-08-01`–`RS-08-04` y `RS-09-01`–`RS-09-04`.
