# Análisis de Impacto y Riesgos: División de `CU-08` y `CU-09` (*Coffee-Break Test* — Sección 6)

**Fecha:** 13 de diciembre de 2026  
**Contexto:** Evaluación previa a decisión de cambio sobre la **Línea Base Versión Stuart** (`DRN`, `DRU`, `DRS` y diagramas de Enterprise Architect 15).  
**Referencia:** Sección 6 de [`refactorizacion_casos_de_uso_wiegers.md`](refactorizacion_casos_de_uso_wiegers.md) (*Recomendación Arquitectónica Opcional para Iteraciones Futuras*).

---

## 1. Resumen Ejecutivo y Recomendación

Dividir `CU-08` (*Registrar uso presencial*) y `CU-09` (*Gestionar contingencia técnica*) para cumplir de manera estricta con la **prueba de la pausa para el café** (*coffee-break test* de Wiegers & Beatty, Cap. 8) es **técnicamente correcto desde la teoría**, pero **NO es necesario ni recomendable hacerlo sobre la Línea Base Versión Stuart congelada** salvo que un evaluador o el Comité de Control de Cambios (CCB) lo solicite explícitamente mediante una nueva solicitud formal (`SC-02`).

| Criterio | Estado actual (10 CU en Stuart) | Aplicar Sección 6 completa (12 CU) |
| :--- | :--- | :--- |
| **Cobertura funcional y trazabilidad** | 100% completa (0 vacíos, 0 requisitos huérfanos) | 100% completa (misma funcionalidad; mayor granularidad) |
| **Claridad de sesión temporal** | Clara por redacción explícita (*"Al concluir..."* y `FA-02`), aunque agrupa dos sesiones en un mismo CU | Estricto cumplimiento del *coffee-break test* (1 sesión continua por CU) |
| **Volumen de cambios documentales** | 0 adicionales | **209 menciones directas** de `CU-08`/`CU-09` en DRN/DRU/DRS + **84 menciones** de `RS-08`/`RS-09` + 2 nuevas tablas completas de CU + 2 nuevos eventos |
| **Diagramas de Enterprise Architect afectados** | Solo **1 obligatorio** (`diagrama_estados_dominio.png`) | **5 a 6 diagramas obligatorios** (paquetes, casos de uso, estados, modelo conceptual y ecosistema) |
| **Riesgo de introducir inconsistencias** | Muy bajo (ya auditado y compilado con 0 advertencias) | **Alto** si se renumeran IDs; **Medio** si se agregan `CU-11`/`CU-12` |
| **Veredicto** | **Recomendado mantener para entrega Stuart** | **Solo bajo `SC-02` en iteración futura o exigencia explícita** |

---

## 2. Qué Implica Exactamente la Sección 6

La *prueba de la pausa para el café* establece que un caso de uso debe completarse en una sola sesión ininterrumpida de trabajo frente al sistema, sin pausas largas entre pasos:

1. **División propuesta para `CU-08` (*Registrar uso presencial*):**
   - **Sesión A (Apertura):** *Registrar entrada de uso presencial* (actuales pasos 1–3, `FA-01`, `EX-02`, `RN-10a/b/c`, cambia equipo a `"En uso en sitio"`).
   - **Sesión B (Cierre):** *Registrar devolución y cierre de uso presencial* (actuales pasos 4–6, `EX-01` con `«extend»` a contingencia, `RN-10d`, restablece equipo a `"Disponible"`).
   - *Pausa real entre sesiones:* de minutos a varias horas dentro de la misma jornada (8:00–16:00 h).
2. **División propuesta para `CU-09` (*Gestionar contingencia técnica*):**
   - **Sesión A (Reporte inicial):** *Reportar contingencia técnica de equipo* (actual flujo normal pasos 1–8 + `FA-01` reparación interna + `EX-01`, cambia equipo a `"En revisión / mantenimiento"` y solicitudes a `"En contingencia por falla de equipo"`).
   - **Sesión B (Cierre y reactivación):** *Cerrar contingencia y reactivar solicitudes* (actual `FA-02`, ejecutado únicamente por `ROL-03` o `ROL-04` tras mantenimiento mayor en CENDHIU o recuperación de equipo; restablece equipo a `"Disponible"` y reactiva solicitudes a `"En elaboración"` o las orienta).
   - *Pausa real entre sesiones:* de días a semanas (mantenimiento externo ante el CENDHIU).

> **Diferencia práctica clave entre ambos:** Si alguna vez se evaluara dividir solo uno, **`CU-09`** tiene el argumento más fuerte porque cambia el horizonte temporal (días/semanas), cambia el disparador (evento de falla vs. conclusión de mantenimiento) y restringe los roles (en el cierre ya no participa `ROL-05`). En cambio, **`CU-08`** ocurre en el mismo día, sobre la misma bitácora del Anexo 1 y con los mismos actores, por lo que mantenerlo unido genera muy poca fricción práctica.

---

## 3. Inventario Exhaustivo de Todo lo que Tendría que Cambiar

El conteo siguiente proviene del análisis directo de los archivos `.tex` y las 16 imágenes PNG actuales de la **Versión Stuart**.

### 3.1 Estrategia de Identificadores (decisión crítica previa)

Si se ejecutara el cambio, existen dos estrategias de numeración con impactos radicalmente distintos:

| Estrategia | IDs resultantes | Impacto sobre `CU-10` y `RS-10-*` | Recomendación |
| :--- | :--- | :--- | :--- |
| **Estrategia 1: Preservar IDs (añadir al final o sufijos)** | `CU-08` (entrada), `CU-11` (cierre) / `CU-09` (reporte), `CU-12` (reactivación) — *o bien `CU-08a/b` y `CU-09a/b`* | **Cero impacto en `CU-10`** (evita tocar 96 menciones de `CU-10` y sus 3 RS) | **Única estrategia segura** conforme a gestión de configuración (Wiegers) |
| **Estrategia 2: Renumerar secuencialmente (`CU-08` a `CU-12`)** | `CU-08`, `CU-09`, `CU-10` (viejo `CU-09` reporte), `CU-11` (viejo `CU-09` cierre), `CU-12` (viejo `CU-10` estadístico!) | **Impacto catastrófico:** invalida 96 referencias de `CU-10`, rompe la correspondencia con `SC-01`, `VAL-10`, `DEF-*` e historial de versiones | **NO hacer nunca** |

*(El inventario siguiente asume la **Estrategia 1**, evitando renumerar `CU-10`.)*

---

### 3.2 Cambios en el DRU (`versionStuart/dru/DRUversionStuart.tex`)

Se identificaron **41 menciones a `CU-08`**, **42 menciones a `CU-09`** y **4 menciones al conteo "diez/10 casos de uso"**. Tendrían que modificarse las siguientes secciones:

1. **Portada / Introducción / Sección 2.2 (*Diagrama de casos de uso*):**
   - Actualizar el conteo de *"diez casos de uso"* a *"doce casos de uso"* (4 ubicaciones).
   - Reescribir la descripción del **Paquete 3** (pasaría de 3 a 5 casos de uso) y la descripción del diagrama de paquetes.
2. **Tabla 5 (*Casos de Uso consolidados*):**
   - Renombrar `CU-08` y `CU-09` y agregar 2 filas nuevas (`CU-11` y `CU-12`, o `CU-08b`/`CU-09b`) con su trazabilidad `OB -> IN -> NU` y evidencia.
3. **Sección 2.3 (*Descripción de cada caso*):**
   - Reescribir por completo `CU-08` (pasos 1–3 + cierre), crear la tabla completa de `CU-11` (*Registrar devolución y cierre de uso presencial*, con precondición `PRE-01`: sesión abierta y equipo `"En uso en sitio"`, `EX-01` movida desde `CU-08` con `«extend»` hacia `CU-09`, nueva `EX-02` por intento de cierre sin verificación física).
   - Reescribir por completo `CU-09` (quitar `FA-02` del cuerpo y simplificar actores a reporte/contingencia inicial), crear la tabla completa de `CU-12` (*Cerrar contingencia y reactivar solicitudes*, con actor principal `COORDINACIÓN DE LA UAT o ADMINISTRACIÓN DE LA UAT`, excluyendo a `ROL-05`, precondición `PRE-01`: reporte abierto y equipo `"En revisión / mantenimiento"`).
   - Actualizar `Incluye y extiende` en `CU-05` (confirmar que extiende a `CU-09` con su nuevo nombre) y en `CU-09` (actualizar que extiende a `CU-05` y al nuevo `CU-11`, ya no a `CU-08`).
   - Agregar `\subsubsection{CU-11: ...}` y `\subsubsection{CU-12: ...}` en el índice del DRU.
4. **Sección 3 (*Tabla Evento-Respuesta*, Tabla 16):**
   - Dividir `EV-06` en `EV-06a` (solicitud de uso en sitio $\rightarrow$ `CU-08`) y `EV-06b` (devolución al concluir uso $\rightarrow$ `CU-11`).
   - Dividir `EV-08` en `EV-08a` (detección de falla $\rightarrow$ `CU-09`) y `EV-08b` (conclusión de mantenimiento CENDHIU o recuperación de equipo $\rightarrow$ `CU-12`).
5. **Sección 4.1 (*Catálogo de Estados*, Tabla 17 y *Diccionario de Datos*, Tablas 18–19):**
   - Tabla 17: actualizar las transiciones de `"En elaboración"`, `"En contingencia por falla de equipo"`, `"Disponible"`, `"En uso en sitio"` y `"En revisión / mantenimiento"` para apuntar a los nuevos IDs (`CU-11` y `CU-12`).
   - Tablas 18 y 19: actualizar las referencias en `Nota de seguridad`, `DD-065`, `DD-068`, `DD-071`–`DD-078` (hora entrada en `CU-08`, hora salida y verificación de devolución en `CU-11`, reactivación en `CU-12`).
6. **Sección 4.2 (*Reglas de Negocio* y *Tablas de Decisión*):**
   - Actualizar trazabilidad en `RN-03c`, `RN-08a`, `RN-08b`, `RN-10a`, `RN-10b`, `RN-10c` y `RN-10d` (esta última pasaría íntegramente a `CU-11`).
   - Actualizar **Tabla de Decisión 2** (título y acción `A3`, cambiando `reactivación en FA-02` por `reactivación en CU-12`).
7. **Sección 5 (`PC-01`) y Sección 6 (*Asuntos Abiertos* y *Matriz de Trazabilidad*):**
   - Actualizar `PC-01` (intento 2 de prueba de `ROL-05` en bitácora ahora abarca `CU-08` y `CU-11`).
   - Actualizar `AA-03`, `AA-09`, `AA-11` y agregar 2 filas nuevas en la **Matriz de Trazabilidad Bidireccional del DRU** (Tabla 25).
8. **Apéndice A (*Glosario*):**
   - Actualizar definiciones de *Registro de Bitácora en Sitio* y *Reporte de Contingencia de Equipo* para citar los nuevos IDs.

---

### 3.3 Cambios en el DRS (`versionStuart/drs/DRSversionStuart.tex`)

Se identificaron **49 menciones a `CU-08`**, **56 menciones a `CU-09`**, **42 menciones a `RS-08-*`**, **42 menciones a `RS-09-*`** y **6 menciones a "diez casos de uso / 41 requisitos"**:

1. **Secciones 1, 2 y 3 (encabezados y totales):**
   - Cambiar *"diez casos de uso (`CU-01` a `CU-10`)"* por *"doce casos de uso"*.
   - Crear dos nuevas subsecciones en Sección 3 (`3.11 CU-11` y `3.12 CU-12`, o reorganizar `3.8a/3.8b` y `3.9a/3.9b`).
2. **Reasignación de los 8 Requisitos Funcionales afectados (`RS-08-01`–`RS-08-04` y `RS-09-01`–`RS-09-04`):**
   - `RS-08-01` y `RS-08-03` permanecerían en `CU-08` (entrada en sitio); `RS-08-02` (verificación física y salida) y `RS-08-04` (anomalía al devolver $\rightarrow$ `«extend» CU-09`) se moverían a `CU-11`.
   - `RS-09-01`, `RS-09-02` y `RS-09-03` permanecerían en `CU-09` (reporte inicial y reparación interna); `RS-09-04` (cierre de mantenimiento y reactivación) se movería a `CU-12`.
   - **Decisión delicada:** o se **conservan** sus IDs `RS-08-02`, `RS-08-04`, `RS-09-04` (lo que genera una disonancia visual porque un requisito `RS-08-02` vive dentro de la tabla `CU-11`), o se **renombran** a `RS-11-01`, `RS-11-02`, `RS-12-01` (lo cual obliga a actualizar **decenas de referencias cruzadas** en Tablas de Decisión, Diccionario Primitivo, `PC-01`, Reportes, `VAL-09`, `AA-03`, `AA-11`, Apéndice B y Apéndice C, y deja huecos en `RS-08-*`/`RS-09-*`!).
   - Además habría que revisar si se añade algún nuevo RS de validación de cierre/cancelación para `CU-11` o `CU-12`, cambiando el conteo global de **41 requisitos** a 42–43 (afectando 6 textos resumen).
3. **Sección 4 (*Modelo, Entidades, Diccionario de Datos Primitivos y Reportes*):**
   - Actualizar Tabla de Entidades (`Equipo Especializado`, `Reporte de Contingencia de Equipo`, `Registro de Bitácora en Sitio`, `Solicitud de Apoyo`).
   - Actualizar ~12 entradas del Diccionario de Datos Primitivos (`Hora de Entrada / Salida`, `Verificación de Devolución Íntegra`, `Fecha y Hora de Diagnóstico o Resolución`, `Acción de Contingencia`, etc.).
   - Actualizar Sección 4.3 (*Reportes* puntos 2 y 3) y Sección 5.3 (*Interfaces de Hardware*).
4. **Sección 6 (`PC-01`, `RNF-DIS-01`, `RNF-MAN-01`) y Sección 7 (*Prototipos — Límites de conclusión*):**
   - Actualizar las menciones de `CU-08` y `CU-09` en `PC-01`, `RNF-DIS-01`, `RNF-MAN-01` y en la lista de flujos no prototipados de la Sección 7.2.1.
5. **Sección 8 (*Asuntos Abiertos*) y Apéndices A, B y C:**
   - Sincronizar Glosario, Catálogo de 19 Reglas, Tabla de Decisión 2 y la **Matriz de Trazabilidad Bidireccional Completa** (Apéndice C) incluyendo los nuevos casos de uso y los IDs resultantes de RS.

---

### 3.4 Cambios en el DRN (`versionStuart/drn/DRNversionStuart.tex`)

Se identificaron **11 menciones a `CU-08`** y **10 menciones a `CU-09`** (concentradas en las columnas de referencia/trazabilidad):

1. **Tabla 4 (*Objetivos de Negocio*):** `OB-01` (`CU-08 (EX-01)` pasaría a `CU-11 (EX-01)` y `CU-09` incluiría `CU-12`) y `OB-04` (incluiría `CU-11`, `CU-12`).
2. **Tabla 8 (*Características Principales*, columna `Casos:`):** `IN-06` sumaría `CU-11` y `CU-12`.
3. **Tabla 14 (*Asuntos Abiertos*):** actualizar `AA-03`, `AA-09` y `AA-11`.
4. **Control de Revisiones y Solicitud de Cambio:** crear un nuevo registro de versión en DRN, DRU y DRS y redactar formalmente **`SC-02`** (sin tocar `SC-01`, ya cerrada).

---

### 3.5 Cambios OBLIGATORIOS en Diagramas de Enterprise Architect 15

Este es uno de los costos más altos del cambio. Mientras que el estado actual solo te pide actualizar **1 diagrama** (`diagrama_estados_dominio.png`), aplicar la Sección 6 obliga a modificar y reexportar **5 a 6 diagramas**:

| # | Archivo PNG | Nivel de cambio | Detalle exacto de lo que debes rehacer en EA 15 |
| :-: | :--- | :---: | :--- |
| 1 | `paquete3_sitio_reportes.png` *(DRU Fig. 3)* | **Mayor (rediseño)** | Pasa de **3 a 5 elipses**. Conectar `Personal Operativo UAT` a `CU-08` (entrada), `CU-11` (cierre) y `CU-09` (reporte); conectar `Administración` y `Coordinación` (pero **NO** `Prestador de servicio social`) a `CU-12` (cierre/reactivación); mover la flecha `«extend»` para que salga de `CU-09` hacia `CU-11` (ya no hacia `CU-08`). |
| 2 | `diagrama_paquetes_cu.png` *(DRU Fig. 4)* | **Mayor** | `Paquete_3_Operacion_Sitio_Reportes` pasa de listar 3 a **5 casos de uso**; ajustar la etiqueta de la dependencia `«extend»` si cambia el nombre de `CU-09`. |
| 3 | `paquete2_produccion_validacion.png` *(DRU Fig. 2)* | **Medio** | Renombrar la elipse externa `Gestionar contingencia técnica` por el nuevo nombre (p. ej., `Reportar contingencia técnica de equipo`). |
| 4 | `diagrama_estados_dominio.png` *(DRU Fig. 5)* | **Mayor** | Modificar **9 transiciones** adicionales (además de las 7 pendientes): en *Solicitud de Apoyo*, cambiar las 2 salidas de `CU-09 FA-02` por `CU-12`; en *Equipo Especializado*, cambiar `CU-08 [RN-10d devolución]` y `CU-08 EX-01 / CU-09` por `CU-11` y `CU-11 EX-01 / CU-09`, y cambiar `CU-09 FA-01 / FA-02` por `CU-09 FA-01 / CU-12`. |
| 5 | `modelo_conceptual_dominio.png` *(DRU Fig. 6 / DRS Fig. 1)* | **Medio** | Actualizar 4 etiquetas de asociación: `registra uso en CU-08` $\rightarrow$ `CU-08/11`, `agrega CU-08` $\rightarrow$ `CU-08/11`, `afecta en CU-09` $\rightarrow$ `CU-09/12`, `reporta en CU-09` $\rightarrow$ `CU-09/12`. |
| 6 | `diagrama_ecosistema_drn.png` *(DRN Fig. 4)* | **Menor** | Actualizar la etiqueta `registro humano en CU-08/CU-09 sin telemetría` (o retirar códigos CU del diagrama del DRN). |

*(Los 5 prototipos de baja fidelidad `PantallaCU-01.png` a `PantallaCU-07CU-03.png` no se ven afectados porque no prototipan `CU-08` ni `CU-09`.)*

---

## 4. Matriz de Riesgos

| ID | Riesgo | Probabilidad | Impacto | Descripción y consecuencia | Mitigación si se ejecuta |
| :-: | :--- | :---: | :---: | :--- | :--- |
| **R-01** | **Ruptura de trazabilidad histórica (`SC-01`, `VAL`, `DEF`)** | Alta | Alto | Si se renumeran `CU-10` o `RS-08`/`RS-09`, las citas históricas de `SC-01`, `VAL-09`, `VAL-10` y el registro de inspección `DEF-*` quedan apuntando a elementos distintos. | Prohibir la renumeración de `CU-10`. Usar `CU-11`/`CU-12` (o `CU-08a/b`, `CU-09a/b`) y documentar el mapeo en `SC-02`. |
| **R-02** | **Desincronización entre texto LaTeX y diagramas EA 15** | Alta | Alto | Al tener que editar 5–6 diagramas en Enterprise Architect, cualquier elipse, actor o etiqueta de transición olvidada rompe la coherencia visual frente al DRU y DRS. | Ejecutar lista de verificación sobre los 6 PNG exportados antes de compilar los PDF definitivos. |
| **R-03** | **Desfase entre IDs de `RS` y IDs de `CU`** | Media | Medio | Mover `RS-08-02`, `RS-08-04` y `RS-09-04` a nuevos CU obliga a elegir entre tolerar IDs no coincidentes (`RS-08-02` dentro de `CU-11`) o renombrar 84 menciones de `RS` en todo el DRS. | Si se divide, conviene adoptar `CU-08a`/`CU-08b` y `CU-09a`/`CU-09b` para que `RS-08-01..04` y `RS-09-01..04` conserven su prefijo familiar sin renombrarse. |
| **R-04** | **Inflación de volumen y complejidad documental (bajo retorno)** | Alta | Medio | El DRU aumentaría en ~4–6 páginas (pasando de 55 a ~60 págs.) y el DRS sumaría 2 subsecciones más sin aportar ninguna funcionalidad nueva ni resolver ninguno de los 16 asuntos abiertos (`AA-01`–`AA-16`). | Evaluar si el tiempo invertido aporta más valor aquí o cerrando asuntos abiertos con la UAT (`AA-04`, `AA-07`, `AA-12`, `AA-15`). |
| **R-05** | **Violación de estabilidad de Línea Base congelada** | Media | Medio | Modificar la arquitectura de casos de uso después de emitir `SC-01` sin abrir una `SC-02` aprobada contradice la Sección 8.2 (*Gobierno de Línea Base*) del propio DRS. | Registrar formalmente `SC-02` antes de editar si se aprueba la división. |

---

## 5. Comparativa de Opciones para Tomar Decisión

| Opción | Qué se hace | Esfuerzo estimado | Riesgo neto | Cuándo conviene elegirla |
| :--- | :--- | :---: | :---: | :--- |
| **Opción A (Recomendada): Mantener 10 CU en Línea Base Stuart** | No dividir `CU-08` ni `CU-09` ahora; solo actualizar las 7 etiquetas en `diagrama_estados_dominio.png`. Dejar la Sección 6 documentada como mejora conocida para una futura versión post-Stuart (`SC-02`). | **Muy bajo** (1 diagrama) | **Mínimo** | **Entrega actual de Línea Base Stuart** (calidad ya muy alta, 0 vacíos, 0 advertencias). |
| **Opción B: Dividir solo `CU-09` usando `CU-09a`/`CU-09b`** | Separar reporte de falla (`CU-09a`) y cierre/reactivación CENDHIU (`CU-09b`), conservando `RS-09-01`–`RS-09-04` sin renombrar. | **Medio** (4 diagramas + 3 `.tex`) | **Medio** | Si un revisor señala explícitamente la pausa de semanas y el cambio de actores en `CU-09 FA-02`. |
| **Opción C: Dividir `CU-08` y `CU-09` usando `CU-08a/b` y `CU-09a/b`** | Cumplimiento estricto del *coffee-break test* en los 12 casos de uso sin tocar `CU-10` ni renombrar prefijos `RS-08`/`RS-09`. | **Alto** (5–6 diagramas + 3 `.tex` + `SC-02`) | **Medio-Alto** | Si el proyecto pasa a diseño/construcción real o si el profesor exige explícitamente *coffee-break test* estricto al 100%. |
| **Opción D: Dividir y renumerar `CU-08` a `CU-12` (moviendo `CU-10`)** | Renumeración secuencial completa de CU y RS. | **Muy alto** | **Crítico** | **No recomendada en ningún escenario.** |

---

## 6. Conclusión Práctica

**No es necesario realizar los cambios de la Sección 6 para esta entrega.**  
La Línea Base Versión Stuart ya cumple con los criterios esenciales de Wiegers, Beatty y Hokanson (separación rigurosa `FA`/`EX`, cero acoplamiento procedimental entre CU, supuesto global de autenticación, diálogo `Disparador` $\rightarrow$ `Paso 1 del SISTEMA`, postcondiciones limpias y cobertura del 100% entre DRN, DRU y DRS). El costo de rehacer 5–6 diagramas en Enterprise Architect y tocar más de 200 referencias cruzadas supera ampliamente el beneficio marginal de separar dos flujos que hoy ya son claros, comprobables y trazables.

Si en una revisión posterior te pidieran aplicar el *coffee-break test* estrictamente, la ruta de menor riesgo está ya preparada en la **Opción B o C** (usando `CU-08a`/`CU-08b` y `CU-09a`/`CU-09b` bajo una `SC-02` formal, sin renumerar `CU-10` ni `RS-08`/`RS-09`).
