# Fragmentos en LaTeX para Integración Manual (T4.1, T4.3, T4.4 y Control de Cambios)

---

## PARTE 1: FRAGMENTOS PARA EL DRS (`DRS_v0.3_E7.tex`)

### 1.1 Portada y Tabla de Control de Revisiones y Cambios
Actualiza la versión de la portada a `Versión 0.3` (fecha `22 de Noviembre de 2026`) y sustituye la última fila (`T4.2` con `[pendiente]`) y agrega las filas de `T4.1`, `T4.3` y `T4.4` al final de la tabla de Control de Revisiones y Cambios:

```latex
\midrule
0.3 & 22/11/26 & Reescritura de la verificación de los requisitos funcionales como criterios de aceptación verificables usando el patrón Given-When-Then en los requisitos de prioridad alta en sección 3 y elaboración del recorrido paso a paso del caso de uso CU-01 listo para validación con interesados en sección 7.2. & T4.2 & German Uriel Marcial Carrasco & Emilio Brito Zeferino \\
\midrule
0.3 & 22/11/26 & Incorporación del prototipo de baja fidelidad (5 pantallas reservadas para PNG) y su guion de evaluación con pregunta rectora, tarea, preguntas posteriores y límites de conclusión en la sección 7.2. & T4.1 & German Uriel Marcial Carrasco & Ahmed Yamil García Ibañez \\
\midrule
0.3 & 22/11/26 & Registro formal de validación con interesados a partir de la segunda sesión con la UAT (VAL-01 a VAL-14) en la sección 7.2 y actualización de la columna de validación en los requisitos de la sección 3. & T4.3 & German Uriel Marcial Carrasco & Emilio Brito Zeferino \\
\midrule
0.3 & 22/11/26 & Corrección de requisitos y diccionario/reglas derivados de la validación (RS-01-04 por VAL-02 y recorrido T4.2; RS-02-03 por VAL-04; RS-09-03 y RN-08 por VAL-09; RS-10-01 y RS-10-02 por VAL-10), adición de RS-01-06 a RS-01-09 para cerrar los vacíos del recorrido de CU-01 (T4.2), actualización de referencias a DRN v0.6/DRU v0.6/S2 e incorporación de AA-14 a AA-16 en la sección 8.1. & T4.4 & German Uriel Marcial Carrasco & Ahmed Yamil García Ibañez \\
\bottomrule
```

---

### 1.2 Sección 1.2 (Convenciones) y Sección 1.4 (Referencias)
Agrega estas dos filas en la tabla de **Convenciones** (Sección 1.2), justo después de `DEF-XX` y `RC-PXX-XX`:

```latex
\textbf{VAL-XX} & Observación de validación emitida por un interesado con base en evidencia empírica & \textit{VAL-01} \\
\addlinespace
\textbf{S2-PXX} / \textbf{S2-RXX} & Evidencia del Registro de Preguntas y Respuestas de la segunda sesión con la UAT (18/11/2026) & \textit{S2-P03} / \textit{S2-R03} \\
\addlinespace
```

En la **Sección 1.3 (Alcance)** y **Sección 2**, actualiza las citas `DRN v0.5` $\rightarrow$ `DRN v0.6` y `DRU v0.9` $\rightarrow$ `DRU v0.6`. En la **Sección 1.4 (Referencias)**, actualiza los `\bibitem` de DRN y DRU y agrega `[S2]`:

```latex
\bibitem[DRN v0.6]{DRN}
Equipo 7 [Brito Zeferino, E., García Ibáñez, A. Y. y Marcial Carrasco, G. U.] (2026).
\textit{Documento de Requisitos de Negocio (DRN): Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares, Versión 0.6} (22/11/2026).
Experiencia Educativa Requisitos de Software (NRC 30998), Facultad de Estadística e Informática, Universidad Veracruzana.

\bibitem[DRU v0.6]{DRU}
Equipo 7 (2026).
\textit{Documento de Requisitos de Usuario (DRU): Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares, Versión 0.6} (22/11/2026).

\bibitem[S2]{S2}
Grupo NRC 30998 (2026).
\textit{Registro de Preguntas y Respuestas --- Segunda Sesión de Elicitación de Requisitos con la UAT} (Miércoles 18 de noviembre de 2026).
Fragmentos S2-P01 a S2-P27 y S2-R01 a S2-R15.
```

---

### 1.3 Sección 3 (Requisitos Funcionales por Caso de Uso — Actualizaciones de T4.3 y Correcciones de T4.4)
A continuación se presentan **únicamente las filas que cambian o se agregan** en las tablas de la Sección 3. Las filas no listadas conservan su redacción y permanecen con estado de validación `Sin validar`.

#### En 3.1 (`CU-01`): actualizar `RS-01-03` y `RS-01-04`, y agregar `RS-01-06` a `RS-01-09` (huecos detectados en el recorrido T4.2)

```latex
RS-01-03 & El SISTEMA no debe solicitar en ningún flujo la carga de diagnósticos, certificados médicos, fotografías o videos de la discapacidad. & CU-01, Paso 5; RN-03a, RN-03b; VAL-02 & Alta (Criterio: Política institucional DOC-46; Decide: ROL-03) & Propuesto & Dado cualquier flujo de registro o actualización de solicitudes y expedientes (CU-01, CU-02, CU-03 y CU-07), cuando se inspeccionan todos los campos y controles de captura disponibles, entonces no existe ningún campo obligatorio ni opcional para capturar diagnósticos, adjuntar certificados médicos ni cargar fotografías o videos de la discapacidad. & Validado (VAL-02) \\
\midrule
RS-01-04 & El SISTEMA debe solicitar y validar que la Solicitud de Apoyo incluya identificación o nombre [TBD: conciliación de minimización de datos personales frente a DOC-47 $\rightarrow$ AA-07], medio de contacto, entidad académica, programa educativo, servicio requerido y descripción de la necesidad, indicando qué dato falta. Debe permitir adjuntar Material de Origen u omitirlo en solicitudes de orientación o ajuste sin archivo, así como registrar preferencias iniciales de formato. & CU-01, pasos 3 a 7, FA-02 y FA-04; RN-03, RN-04; Recorrido T4.2; VAL-02 & Alta (Criterio: Regla de datos mínimos; Decide: ROL-03) & Modificado (T4.4) & \textbf{Caso 1:} Dado que el ESTUDIANTE otorgó su Autorización de Consentimiento en CU-01, cuando intenta continuar omitiendo medio de contacto, entidad académica, programa educativo, servicio requerido o descripción de la necesidad (FA-02), entonces el sistema impide avanzar e indica exactamente qué dato falta. \textbf{Caso 2:} Dado que ROL-01 captura los datos obligatorios y sus preferencias iniciales de formato para orientación o ajuste sin archivo, cuando indica que no adjunta Material de Origen (FA-04) y confirma, entonces la Solicitud de Apoyo se registra sin exigir archivo en estado \enquote{En espera de evaluación y validación}. & Con desacuerdo (VAL-02; abierto en AA-07) \\
\midrule
RS-01-06 & Tras presentar el aviso de privacidad institucional en CU-01, el SISTEMA debe registrar la aceptación de la Autorización de Consentimiento por escrito [TBD: mecanismo de firma $\rightarrow$ AA-04] y la preferencia explícita del ESTUDIANTE sobre autorizar o reservar la notificación de sus ajustes ante sus docentes. & CU-01, Pasos 1 y 2; RN-02a, RN-02b; Recorrido T4.2 & Alta (Criterio: Protección de datos DOC-48; Decide: ROL-04) & Propuesto (T4.4) & Dado que un ESTUDIANTE autenticado visualiza el aviso de privacidad en CU-01, cuando otorga su Autorización de Consentimiento y selecciona si autoriza o reserva la notificación a docentes, entonces el sistema almacena dicha autorización vinculada al estudiante y habilita la captura de datos de la Solicitud de Apoyo. & Sin validar \\
\midrule
RS-01-07 & Antes de confirmar el registro en CU-01, el SISTEMA debe presentar al ESTUDIANTE un resumen de la Solicitud de Apoyo y de la Autorización de Consentimiento, y requerir su confirmación explícita para proceder al guardado. & CU-01, Pasos 8 y 9; Recorrido T4.2 & Media (Criterio: Prevención de errores de captura; Decide: ROL-03) & Propuesto (T4.4) & Completar los pasos 1 a 7 de CU-01: verificar que se muestra el resumen completo de datos y consentimiento y que el registro no se guarda hasta pulsar la acción de confirmación. & Sin validar \\
\midrule
RS-01-08 & Al confirmar el ESTUDIANTE el registro en CU-01, el SISTEMA debe guardar la Solicitud de Apoyo en estado \enquote{En espera de evaluación y validación}, vincularle la Autorización de Consentimiento, asignarle un folio único, mostrar dicho folio al estudiante y generar aviso interno a la COORDINACIÓN DE LA UAT para iniciar CU-03. & CU-01, Pasos 10 y 11, POS-01, POS-02; Recorrido T4.2 & Alta (Criterio: Trazabilidad e inicio de CU-03; Decide: ROL-03) & Propuesto (T4.4) & Dado que el ESTUDIANTE revisa el resumen de su Solicitud de Apoyo en CU-01, cuando confirma el registro, entonces el sistema almacena la solicitud en estado \enquote{En espera de evaluación y validación} con la Autorización de Consentimiento vinculada, genera y muestra un folio único al estudiante y envía el aviso interno correspondiente a ROL-03. & Sin validar \\
\midrule
RS-01-09 & Si el ESTUDIANTE cancela el registro de la Solicitud de Apoyo antes de confirmarlo en CU-01 (FA-05), el SISTEMA debe descartar toda la información capturada sin almacenar datos personales ni generar folio. & CU-01, FA-05 (pasos 1 y 2); RN-02a; DOC-48; Recorrido T4.2 & Alta (Criterio: Privacidad DOC-48; Decide: ROL-04) & Propuesto (T4.4) & Dado que el ESTUDIANTE ha capturado datos en CU-01 y se encuentra en la pantalla de confirmación (Paso 9), cuando selecciona cancelar el registro (FA-05), entonces el sistema descarta los datos en sesión, no crea ninguna Solicitud de Apoyo ni registro de consentimiento en almacenamiento persistente y no genera folio. & Sin validar \\
```

#### En 3.2 (`CU-02`): actualizar `RS-02-01` y `RS-02-03`

```latex
RS-02-01 & Cuando un DOCENTE registra una solicitud para un estudiante, el SISTEMA debe asignarle el estado inicial \enquote{Pendiente de consentimiento del estudiante}. & CU-02, Paso 10; RN-02a; VAL-03 & Alta (Criterio: Protección de datos; Decide: ROL-03) & Propuesto & Dado que un DOCENTE (ROL-02) autenticado acepta el aviso de privacidad, captura los datos obligatorios (incluido el medio de contacto del estudiante) y adjunta el Material de Origen en CU-02, cuando confirma el registro, entonces el sistema crea la Solicitud de Apoyo con folio único en estado \enquote{Pendiente de consentimiento del estudiante}. & Validado (VAL-03) \\
\midrule
RS-02-03 & El SISTEMA debe permitir al DOCENTE registrar una solicitud de taller específico (4 a 5 horas) o asesoría impartida por la UAT ---distinta a los cursos institucionales con constancia del ProFA (OUT-07; AA-16)--- capturando contacto, entidad o programa, temática y propuesta de fecha o grupo, sin pedir Material de Origen ni datos de estudiantes, y validando los datos obligatorios. & CU-02, FA-01 y FA-02; RN-04, RN-09a; VAL-04 & Media (Criterio: OB-03; Decide: ROL-03) & Modificado (T4.4) & Registrar un taller específico de la UAT sin Material de Origen: se acepta y se distingue de los cursos del ProFA. Omitir la temática: el sistema indica el dato faltante. & Con desacuerdo (VAL-04; corregido en T4.4, pendiente AA-16) \\
```

#### En 3.3 (`CU-03`): actualizar la columna `Validación` de `RS-03-01`, `RS-03-02`, `RS-03-03` y `RS-03-04`

```latex
RS-03-01 & ... (texto sin cambios) ... & CU-03, FA-01 (pasos 1 y 2); RN-06; VAL-09 & Alta ... & Propuesto & ... (verificación sin cambios) ... & Validado (VAL-09) \\
\midrule
RS-03-02 & ... (texto sin cambios) ... & CU-03, pasos 3 a 5; RN-01a; VAL-01 & Alta ... & Propuesto & ... (verificación sin cambios) ... & Validado (VAL-01) \\
\midrule
RS-03-03 & ... (texto sin cambios) ... & CU-03, FA-03; RN-02a; VAL-03 & Alta ... & Propuesto & ... (verificación sin cambios) ... & Validado (VAL-03; firma en AA-04) \\
\midrule
RS-03-04 & El SISTEMA debe permitir a la COORDINACIÓN registrar el contacto con dependencias universitarias o aliados externos (p.\,ej., CENDHIU o Sala Braille de la Escuela Normal), capturando instancia, medio y acuerdo vinculado a la solicitud, y al confirmarse el acuerdo cambiar a \enquote{Validada por el estudiante} y avisar a la ADMINISTRACIÓN. & CU-03, FA-02 y paso 5; RN-01a; AA-01; VAL-14 & Media (Criterio: Trazabilidad; Decide: ROL-03) & Modificado (T4.4) & Registrar contacto con el CENDHIU o con la Sala Braille de la Escuela Normal: queda ligado a la solicitud. Al confirmar el acuerdo el estado cambia y la Administración recibe el aviso. & Validado (VAL-14) \\
```

#### En 3.4 (`CU-04`): actualizar la columna `Validación` de `RS-04-01`

```latex
RS-04-01 & ... (texto sin cambios) ... & CU-04, Paso 4; RN-05; VAL-11 & Media ... & Propuesto & ... (verificación sin cambios) ... & Validado (VAL-11) \\
```

#### En 3.6 (`CU-06`): actualizar la columna `Validación` de `RS-06-01` y `RS-06-02`

```latex
RS-06-01 & ... (texto sin cambios) ... & CU-06, FA-01; RN-01b; VAL-05 & Alta ... & Propuesto & ... (verificación sin cambios) ... & Validado (VAL-05) \\
\midrule
RS-06-02 & Al aceptar el material, el SISTEMA debe presentar la Encuesta de Satisfacción advirtiendo, bajo el aviso de privacidad, que las respuestas y comentarios se usan solo con fines estadísticos y de mejora continua; debe cambiar la solicitud a \enquote{Entregada y validada} y actualizar el Expediente de Continuidad aunque el estudiante omita la encuesta [Supuesto: encuesta opcional $\rightarrow$ AA-07; criterio de cierre por docente/estudiante y reajustes posteriores abiertos en AA-15]. & CU-06, pasos 4 a 6 y FA-02; RN-07; VAL-05, VAL-06 & Media (Criterio: Mejora continua vs Fricción; Decide: ROL-03) & Modificado (T4.4) & Aceptar el material y omitir la encuesta. El estado es \enquote{Entregada y validada}, el Expediente se actualiza y el aviso se mostró antes de la encuesta. & Con desacuerdo (VAL-05, VAL-06; abierto en AA-15) \\
```

#### En 3.7 (`CU-07`): actualizar la columna `Validación` de `RS-07-02`

```latex
RS-07-02 & ... (texto sin cambios) ... & CU-07, Paso 3; RN-09; VAL-08 & Alta ... & Propuesto & ... (verificación sin cambios) ... & Validado (VAL-08) \\
```

#### En 3.9 (`CU-09`): corregir `RS-09-03` por `VAL-09`

```latex
RS-09-03 & El SISTEMA debe registrar si el equipo entra a mantenimiento mayor ante el CENDHIU y la acción de contingencia aplicada (recuperación de una impresora prestada en otra facultad o constancia de recomendación al solicitante de verificar disponibilidad en la USBI, sin canalización ni seguimiento articulado por operar de forma independiente), y avisar a los estudiantes afectados. [TBD: protocolo de préstamo interfacultades y campos de mantenimiento $\rightarrow$ AA-03, AA-11] & CU-09, pasos 4 y 7; RN-08a, RN-08b; VAL-09 & Alta (Criterio: RI-02; Decide: ROL-03) & Modificado (T4.4) & Dado un Reporte de Contingencia de Equipo en CU-09 con Solicitudes de Apoyo activas asociadas, cuando la COORDINACIÓN o la ADMINISTRACIÓN registra la gestión de mantenimiento mayor ante el CENDHIU y la acción de contingencia (recuperación de impresora en otra facultad o constancia de recomendación hacia la USBI como instancia independiente) y confirma el reporte, entonces dichos datos quedan almacenados en el reporte, las solicitudes afectadas pasan a \enquote{En contingencia por falla de equipo} y todos los estudiantes afectados reciben la notificación del contratiempo y la medida adoptada. & Con desacuerdo (VAL-09; corregido en T4.4) \\
```

#### En 3.10 (`CU-10`): corregir `RS-10-01` (verificación) y `RS-10-02` por `VAL-10`

```latex
RS-10-01 & Al generar el Concentrado Estadístico, el SISTEMA debe omitir sistemáticamente todo campo de nombre, matrícula o contacto de las solicitudes y bitácoras exportadas. & CU-10, Paso 3; RN-02, RN-03c, RN-07, PC-01; VAL-10 & Alta (Criterio: Privacidad y anonimización de reportes; Decide: ROL-03) & Modificado (T4.4) & Dado que existen Solicitudes de Apoyo y Registros de Bitácora en Sitio en el periodo consultado, cuando la ADMINISTRACIÓN genera el Concentrado Estadístico de Servicios en corte operativo periódico (EV-12a) o la COORDINACIÓN genera el corte semestral (EV-12b; periodicidad definitiva sujeta a AA-08) en CU-10, entonces al inspeccionar el archivo exportado se comprueba que contiene cero nombres, matrículas o medios de contacto de los usuarios (conforme a PC-01). & Con desacuerdo (VAL-10; periodicidad ajustada en T4.4, AA-08) \\
\midrule
RS-10-02 & Si una categoría de servicio no presenta registros en el periodo evaluado [periodicidad definitiva sujeta a AA-08], el SISTEMA debe contabilizarla explícitamente en cero e incluir nota aclaratoria en la exportación. & CU-10, FA-02; VAL-10 & Baja (Criterio: Formato de reporte; Decide: ROL-04) & Modificado (T4.4) & Generar reporte en un periodo sin uso de Impresora 3D. El reporte muestra \enquote{Impresión 3D: 0 (Sin registros)}. & Con desacuerdo (VAL-10; corregido en T4.4, AA-08) \\
```

---

### 1.4 Sección 4.2 (Diccionario de Datos) y Sección 4.3 (Reportes) — Ajustes mínimos de T4.4
Actualiza únicamente estas dos entradas en el Diccionario de Datos (Sección 4.2) para eliminar la canalización a la USBI (`VAL-09`) y la periodicidad mensual rígida (`VAL-10`):

```latex
\textbf{Acción de Contingencia Operativa} & Medida adoptada por la Coordinación de la UAT para atender la interrupción cuando falla un equipo especializado durante la elaboración. & Elemento de catálogo (lista de valores del dominio) & No aplica (selección de catálogo) & \texttt{«Constancia de recomendación al solicitante hacia USBI (DGB, sin seguimiento articulado)»}, \texttt{«Recuperación de impresora prestada en otra facultad»}, \texttt{«Reasignación en equipo interno disponible»}, \texttt{«No aplica por resolución interna inmediata»} (Rastreo interfacultades: Por confirmar — AA-03) & CU-09 (Paso 4); RN-08b; RC-P10-02, S2-R02, S2-R03, S2-R04; VAL-09; AA-03. \\ \hline
```

```latex
\textbf{Tipo de Corte Estadístico} & Periodicidad del Concentrado Estadístico de Servicios seleccionado al ejecutar CU-10. & Elemento de catálogo (lista de valores del dominio) & No aplica (selección de catálogo) & \texttt{«Corte operativo periódico (EV-12a; dos cortes internos por semestre según S2-R07)»}, \texttt{«Corte semestral de resultados y continuidad / insumo anual a Dirección (EV-12b)»} (Fechas definitivas: Por confirmar — AA-08) & CU-10 (Paso 1, 2 y FA-01); DOC-47 (Sección 8.2); S2-R07; VAL-10; AA-08. \\ \hline
```

En la **Sección 4.3 (Reportes)**, cambia el primer punto a:
```latex
\item \textbf{Concentrado Estadístico de Servicios (CU-10; RS-10-01 y RS-10-02):} anonimizado, en corte operativo periódico (EV-12a) o semestral acumulado (EV-12b; periodicidad frente a los dos informes internos por semestre e insumo anual de Dirección FEI en S2-R07 sujeta a AA-08), sin nombre, matrícula ni contacto. Estructura exacta de columnas: [TBD: ¿Columnas del archivo de Word actual? $\rightarrow$ Coordinación y Administración de la UAT] (AA-07).
```

---

### 1.5 Sección 7.2 (Validación) — Inserción de T4.1 (Prototipo y Guion) y T4.3 (Validación con Interesados)
Inserta estas dos subsecciones en la **Sección 7.2** (antes o después de tu recorrido actual de CU-01 de T4.2):

```latex
\subsubsection{Prototipo de Baja Fidelidad y Guion de Evaluación (T4.1)}

Siguiendo la Práctica~\#12 de Wiegers y Hokanson (2023), se elaboró un prototipo desechable de baja fidelidad (\textit{wireframes} estáticos) compuesto por cinco vistas que cubren el flujo medular de recepción con consentimiento previo (\textbf{CU-01}), evaluación de viabilidad y validación (\textbf{CU-03}), priorización y delegación (\textbf{CU-04}), elaboración con vista técnica restringida (\textbf{CU-05}) y consulta de seguimiento del estudiante.

\begin{instruccion}
\textbf{\textcolor{primary}{Pregunta rectora que el prototipo debe ayudar a responder:}}\\[3pt]
\textit{¿La secuencia de captura de consentimiento previo y datos funcionales (\textbf{CU-01}), dictamen de viabilidad y validación directa (\textbf{CU-03}), delegación y vista técnica restringida sin datos personales sensibles (\textbf{CU-04}/\textbf{CU-05}) y seguimiento del estudiante refleja fielmente el trabajo cotidiano de la UAT y muestra únicamente la información necesaria para cada rol?}
\end{instruccion}

% --- ESPACIO RESERVADO PARA LAS 5 PANTALLAS DEL PROTOTIPO (PNG) ---
\begin{figure}[H]
    \centering
    % Reemplazar el framebox por: \includegraphics[width=0.92\textwidth]{prototipo_cu01.png}
    \framebox{\parbox{0.92\textwidth}{\centering\vspace{1.8cm}
        \textbf{[Espacio para imagen PNG: Pantalla 1 --- CU-01 Solicitar apoyo para ajustes razonables (ROL-01)]}\\\small\textit{Archivo sugerido: \texttt{prototipo\_cu01.png}}
    \vspace{1.8cm}}}
    \caption{Prototipo de baja fidelidad: Pantalla 1 --- Consentimiento informado y captura de solicitud (CU-01; RS-01-01 a RS-01-04).}
    \label{fig:proto_cu01}
\end{figure}

\begin{figure}[H]
    \centering
    % Reemplazar el framebox por: \includegraphics[width=0.92\textwidth]{prototipo_cu03.png}
    \framebox{\parbox{0.92\textwidth}{\centering\vspace{1.8cm}
        \textbf{[Espacio para imagen PNG: Pantalla 2 --- CU-03 Evaluar viabilidad y validar acuerdo (ROL-03)]}\\\small\textit{Archivo sugerido: \texttt{prototipo\_cu03.png}}
    \vspace{1.8cm}}}
    \caption{Prototipo de baja fidelidad: Pantalla 2 --- Evaluación de viabilidad técnica y registro de validación (CU-03; RS-03-01, RS-03-02).}
    \label{fig:proto_cu03}
\end{figure}

\begin{figure}[H]
    \centering
    % Reemplazar el framebox por: \includegraphics[width=0.92\textwidth]{prototipo_cu04.png}
    \framebox{\parbox{0.92\textwidth}{\centering\vspace{1.8cm}
        \textbf{[Espacio para imagen PNG: Pantalla 3 --- CU-04 Priorizar y delegar solicitud (ROL-04)]}\\\small\textit{Archivo sugerido: \texttt{prototipo\_cu04.png}}
    \vspace{1.8cm}}}
    \caption{Prototipo de baja fidelidad: Pantalla 3 --- Cola de solicitudes validadas, priorización y delegación (CU-04; RS-04-01, RS-04-03).}
    \label{fig:proto_cu04}
\end{figure}

\begin{figure}[H]
    \centering
    % Reemplazar el framebox por: \includegraphics[width=0.92\textwidth]{prototipo_cu05.png}
    \framebox{\parbox{0.92\textwidth}{\centering\vspace{1.8cm}
        \textbf{[Espacio para imagen PNG: Pantalla 4 --- CU-05 Elaborar y registrar material adaptado (ROL-05)]}\\\small\textit{Archivo sugerido: \texttt{prototipo\_cu05.png}}
    \vspace{1.8cm}}}
    \caption{Prototipo de baja fidelidad: Pantalla 4 --- Vista técnica restringida sin datos personales sensibles y entrega de material (CU-05; RS-04-02, RS-05-01, PC-01).}
    \label{fig:proto_cu05}
\end{figure}

\begin{figure}[H]
    \centering
    % Reemplazar el framebox por: \includegraphics[width=0.92\textwidth]{prototipo_seguimiento.png}
    \framebox{\parbox{0.92\textwidth}{\centering\vspace{1.8cm}
        \textbf{[Espacio para imagen PNG: Pantalla 5 --- Consulta de seguimiento y preferencia docente (ROL-01)]}\\\small\textit{Archivo sugerido: \texttt{prototipo\_seguimiento.png}}
    \vspace{1.8cm}}}
    \caption{Prototipo de baja fidelidad: Pantalla 5 --- Seguimiento de estados, dictamen UAT y preferencia de notificación a docentes (ROL-01; CU-03, CU-07, RS-07-01).}
    \label{fig:proto_seguimiento}
\end{figure}

\textbf{Guion de evaluación con interesados (ROL-03, ROL-04 y ROL-01):}
\begin{itemize}
    \item \textbf{Tarea para el interesado (sin guiar su operación):} \enquote{Imagine que un estudiante necesita adaptar un examen de su materia para leerlo con lector de pantalla. Recorra las cinco pantallas en orden como si fuera a registrar la solicitud con su consentimiento (Pantalla 1), dictaminar su viabilidad (Pantalla 2), asignarle prioridad y delegarla a servicio social (Pantalla 3), registrar la entrega desde la vista de servicio social (Pantalla 4) y consultar el avance y la preferencia de aviso al docente (Pantalla 5). Señale en voz alta cualquier campo que falte, sobre o no corresponda a quien lo ve.}
    \item \textbf{Preguntas para realizar después de la tarea:}
    \begin{enumerate}
        \item En la Pantalla 1 (\textbf{CU-01}) y la Pantalla 4 (\textbf{CU-05}), ¿alguno de los campos visibles sobra por privacidad (\textbf{AA-04}, \textbf{AA-07}) o falta algún dato indispensable para elaborar y entregar el material (como la obligatoriedad de equipo y notas técnicas en \textbf{AA-13})?
        \item En la Pantalla 2 (\textbf{CU-03}), ¿debe la Coordinación poder pulsar \enquote{Marcar validada por el estudiante} tras una charla presencial, o debe ser exclusivamente el estudiante quien confirme el formato desde su vista (Pantalla 5) (\textbf{RS-03-02})?
        \item En la Pantalla 3 (\textbf{CU-04}) y la Pantalla 5, ¿los estados mostrados y el campo de \textit{Fecha límite} coinciden con la forma en que organizan sus entregas durante picos de demanda, o requieren algún estado/acción adicional (como reportar falla de equipo en la Pantalla 4)?
    \end{enumerate}
    \item \textbf{Alcance y límites de la conclusión (qué NO se puede saber con este prototipo):} Por tratarse de bocetos estáticos de baja fidelidad, este prototipo \textbf{no} permite comprobar la operabilidad real por teclado ni la compatibilidad semántica con lectores de pantalla JAWS/NVDA (\textbf{PC-04}, \textbf{AA-12}), el cumplimiento efectivo del control de acceso en tiempo de ejecución (\textbf{PC-01}), el rendimiento o tiempos de carga, ni la validez de los flujos no prototipados (\textbf{CU-02} docente, \textbf{CU-06} encuesta de satisfacción, \textbf{CU-07} continuidad intersemestral completa, \textbf{CU-08} bitácora en sitio, \textbf{CU-09} contingencias y \textbf{CU-10} concentrado estadístico) ni integraciones diferidas como DGAE (\textbf{AA-01}).
\end{itemize}

\subsubsection{Validación con Interesados --- Segunda Sesión con la UAT (T4.3)}

El Cuadro~\ref{tab:validacion_s2} registra las observaciones de validación extraídas del \textit{Registro de Preguntas y Respuestas de la Segunda Sesión con la UAT} (18/11/2026, fragmentos \textbf{S2-P01} a \textbf{S2-R15}). Cada observación conserva el rol del interesado, los requisitos afectados, el tipo de hallazgo (\textit{Confirma}, \textit{Corrige} o \textit{Contradice}) y su resolución en T4.4 o como asunto abierto (\textbf{AA}).

{\scriptsize
\setlength{\LTleft}{0pt}
\setlength{\LTright}{0pt}
\begin{longtable}{
    @{}
    >{\bfseries\raggedright\arraybackslash}p{1.2cm}
    >{\raggedright\arraybackslash}p{2.1cm}
    >{\raggedright\arraybackslash}p{1.6cm}
    >{\raggedright\arraybackslash}p{1.7cm}
    >{\raggedright\arraybackslash}p{1.6cm}
    >{\raggedright\arraybackslash}p{\dimexpr\textwidth-1.2cm-2.1cm-1.6cm-1.7cm-1.6cm-10\tabcolsep\relax}
    @{}
}
\caption{Registro de observaciones de validación con interesados (Segunda sesión con la UAT)}\label{tab:validacion_s2} \\
\toprule
\rowcolor{tablebg}
\textbf{ID} & \textbf{Rol del Interesado} & \textbf{Evidencia S2} & \textbf{Requisito(s) Afectado(s)} & \textbf{Hallazgo} & \textbf{Observación y Resolución (T4.4 / AA)} \\
\midrule
\endfirsthead

\caption[]{Registro de observaciones de validación con interesados (continuación)} \\
\toprule
\rowcolor{tablebg}
\textbf{ID} & \textbf{Rol del Interesado} & \textbf{Evidencia S2} & \textbf{Requisito(s) Afectado(s)} & \textbf{Hallazgo} & \textbf{Observación y Resolución (T4.4 / AA)} \\
\midrule
\endhead

\midrule
\multicolumn{6}{r}{Continúa en la siguiente página}\\
\endfoot

\bottomrule
\endlastfoot

VAL-01 & Coordinación UAT (ROL-03) y Administración UAT (ROL-04) & S2-P01, S2-P03, S2-P06 & RS-03-02 (RN-01a) & Confirma & Confirmaron que siempre se pregunta y valida directamente con el estudiante si el formato le funciona (p.\,ej., señalética Braille o preferencia por \texttt{.txt} sin formato sobre PDF accesible), teniendo el alumno la última palabra incluso cuando solicita el docente. \textbf{Estado:} RS-03-02 $\rightarrow$ Validado. \\
\addlinespace
VAL-02 & Coordinación UAT (ROL-03) & S2-P07, S2-P19 & RS-01-03, RS-01-04 (OUT-01) & Confirma / Contradice & Confirmó que ninguna parte de la tesina 2023 (DOC-51) se aplica hoy (descarta certificado médico) y que evitan recabar datos personales específicos por privacidad. \textbf{Estado:} RS-01-03 $\rightarrow$ Validado; RS-01-04 $\rightarrow$ Con desacuerdo sobre minimización de identificación (abierto en \textbf{AA-07}). \\
\addlinespace
VAL-03 & Coordinación UAT (ROL-03) y Administración UAT (ROL-04) & S2-P12, S2-P13 & RS-02-01, RS-03-03 (RN-02a) & Confirma & Confirmaron que al hablar con docentes solo se comunican necesidades técnicas específicas y siempre se actúa con el consentimiento previo del estudiante. \textbf{Estado:} RS-02-01 y RS-03-03 $\rightarrow$ Validado (mecanismo de firma sigue en \textbf{AA-04}). \\
\addlinespace
VAL-04 & Coordinación UAT (ROL-03) & S2-P09, S2-P10, S2-R10, S2-R11 & RS-02-03 (IN-04, OUT-07) & Corrige & Delimitó la UAT al ámbito tecnológico (excluyendo ajustes pedagógicos no tecnológicos) y distinguió los talleres directos de la UAT (4--5 h bajo demanda) de los cursos con constancia del ProFA. \textbf{Estado:} RS-02-03 $\rightarrow$ Con desacuerdo, corregido en T4.4 y vinculado a \textbf{AA-16}. \\
\addlinespace
VAL-05 & Coordinación UAT (ROL-03) y Administración UAT (ROL-04) & S2-P14, S2-P15, S2-P20, S2-P21, S2-P22 & RS-06-01, RS-06-02 (CU-06, ROL-01) & Confirma / Contradice & Confirmaron el reajuste iterativo sin condicionamiento (RS-06-01 $\rightarrow$ Validado), pero contradijeron el cierre exclusivo por el estudiante al indicar que frecuentemente el docente verifica y da por cerrado el caso; además atienden a egresados sin fecha de caducidad. \textbf{Estado:} RS-06-02 $\rightarrow$ Con desacuerdo; se registran \textbf{AA-14} y \textbf{AA-15}. \\
\addlinespace
VAL-06 & Administración UAT (ROL-04) & S2-R05 & RS-06-02 (RN-07) & Confirma & Confirmó que la encuesta de satisfacción se solicita siempre al finalizar la entrega del producto o servicio para conteo y mejora continua. \textbf{Nota:} RS-06-02 mantiene \enquote{Con desacuerdo} por VAL-05 (AA-15) y opcionalidad abierta en \textbf{AA-07}. \\
\addlinespace
VAL-07 & Administración UAT (ROL-04) & S2-R06 & Ciclo de vida (CU-06) & Corrige & Aclaró que nunca se cancela una solicitud si el estudiante deja de contestar: se procesa y se avisa cuando está lista. \textbf{Resolución:} Sin cancelación automática; tratamiento de inactividad documentado en \textbf{AA-15}. \\
\addlinespace
VAL-08 & Coordinación UAT (ROL-03) & S2-P16, S2-P17 & RS-07-02 (CU-07) & Confirma & Confirmó que al cambiar de periodo se consulta directamente al estudiante qué necesita y se capacita a sus nuevos profesores (RS-07-02 $\rightarrow$ Validado); señaló casos de deserción definitiva sin reingresos previos (estados de baja/reingreso abiertos en \textbf{AA-14}). \\
\addlinespace
VAL-09 & Coordinación UAT (ROL-03) y Administración UAT (ROL-04) & S2-R01, S2-R02, S2-R03, S2-R04 & RS-03-01, RS-09-03 (RN-08, CU-09) & Confirma / Contradice & Confirmaron que informan inviabilidad por capacidad/desgaste del equipo desde el inicio (RS-03-01 $\rightarrow$ Validado), pero contradijeron la canalización formal a la USBI: son dependencias independientes, solo emiten recomendaciones y el seguimiento es exclusivamente interno. \textbf{Resolución:} RS-09-03 $\rightarrow$ Con desacuerdo, corregido en T4.4 junto con RN-08 y Diccionario de Datos. \\
\addlinespace
VAL-10 & Administración UAT (ROL-04) & S2-R07, S2-P23 & RS-10-01, RS-10-02 (CU-10, EV-12a/b) & Contradice & Contradijo la periodicidad mensual fija al indicar que elaboran reportes internos dos veces por semestre como insumo para el informe anual de la Dirección FEI ($\approx 150$ solicitudes/periodo con subregistro grupal). \textbf{Resolución:} RS-10-01 y RS-10-02 $\rightarrow$ Con desacuerdo, corregidos en T4.4 a \enquote{periodo evaluado} / \enquote{corte operativo periódico} (fechas en \textbf{AA-08}). \\
\addlinespace
VAL-11 & Coordinación UAT (ROL-03) y Administración UAT (ROL-04) & S2-P24, S2-P25, S2-P26 & RS-04-01 (ME-01, OUT-07) & Confirma & Confirmaron picos de demanda en inicio de semestre y exámenes finales por impresiones docentes (RS-04-01 $\rightarrow$ Validado), aclarando que la UAT no controla cronogramas internos de las materias (ratifica \textbf{OUT-07} y \textbf{AA-06}). \\
\addlinespace
VAL-12 & Coordinación UAT (ROL-03) & S2-P18, S2-R08, S2-R09 & PC-04 & Confirma (parcial) & Confirmó el uso de metodologías WCAG (W3C) en evaluaciones técnicas entregadas a la DGTI, desconociendo si la DGTI realiza pruebas posteriores con usuarios con discapacidad. \textbf{Resolución:} Se mantiene \textbf{AA-12} para nivel WCAG exacto y umbral de pruebas. \\
\addlinespace
VAL-13 & Coordinación UAT (ROL-03) & S2-P04, S2-P05, S2-P08 & Sec. 1.3, Sec. 5 (DGAE) & Confirma & Confirmó la desarticulación práctica del aviso de nuevo ingreso tras el examen de admisión y la no ejecución de consultas del Protocolo 2024 en facultad. \textbf{Resolución:} Ratifica la entrega inicial autónoma y mantiene \textbf{AA-01}. \\
\addlinespace
VAL-14 & Coordinación UAT (ROL-03) & S2-R12 & RS-03-04 (CU-03 FA-02) & Confirma & Confirmó que la UAT evalúa propuestas docentes y se apoya en aliados externos como la Sala Braille de la Escuela Normal. \textbf{Estado:} RS-03-04 $\rightarrow$ Validado (ampliado en T4.4 para admitir aliados externos). \\
\end{longtable}
}
```

---

### 1.6 Sección 8.1 (Asuntos Abiertos) — Homologación con DRN v0.6 y DRU v0.6 (`AA-14` a `AA-16`)
Agrega estas tres filas al final de la tabla de **Asuntos Abiertos** (Sección 8.1) y actualiza el texto introductorio de `13 asuntos abiertos` a `16 asuntos abiertos`:

```latex
\addlinespace
\textbf{AA-14} \label{id:AA-14} & \textbf{Pregunta:} ¿El sistema debe admitir solicitudes de egresados (sin cuenta UV vigente) y contemplar estados de suspensión/reactivación del expediente ante bajas o reingresos? \newline \textbf{Decisión que espera:} Definir alcance de acceso para egresados y ciclo de vida ante bajas/reingresos. & Coordinación UAT, Administración UAT y DGTI & Modifica el alcance de ROL-01, autenticación (SU-01) y estados del Expediente de Continuidad en CU-01, CU-07 y RS-07-02. & S2-P17, S2-P22; VAL-05, VAL-08; DOC-46 \\
\addlinespace
\textbf{AA-15} \label{id:AA-15} & \textbf{Pregunta:} ¿Solo el estudiante confirma el cierre definitivo en CU-06 o también el docente, cómo se tratan solicitudes sin respuesta y cómo se registra un reajuste posterior al cierre? \newline \textbf{Decisión que espera:} Fijar regla de cierre definitivo, inactividad sin cancelación y reapertura por reajuste. & Coordinación de la UAT y Administración de la UAT & Modifica las reglas de cierre y reajuste en CU-06, RS-06-02 y el cómputo de ME-01. & S2-P14, S2-P15, S2-P20, S2-P21, S2-P22, S2-R06; VAL-05, VAL-07 \\
\addlinespace
\textbf{AA-16} \label{id:AA-16} & \textbf{Pregunta:} ¿Debe CU-02 (FA-01) distinguir explícitamente los talleres UAT de recomendaciones al ProFA e incluir orientación hacia instancias normativas (DOC-46) ante barreras no tecnológicas? \newline \textbf{Decisión que espera:} Definir catálogo de solicitudes docentes y frontera operativa frente al ProFA. & Coordinación de la UAT y CENDHIU / PUEI & Modifica el catálogo de solicitudes en CU-02 (FA-01), RS-02-03, IN-04 y la frontera con OUT-07. & S2-P09, S2-R10, S2-R11; VAL-04; DOC-46 \\
```

---

### 1.7 Apéndices A (Glosario), B (Reglas de Negocio) y C (Trazabilidad y Tabla de Decisión 2)

**En Apéndice A (Glosario):** agrega el término `ProFA` y actualiza `USBI / DGB`:
```latex
\textbf{ProFA (Programa de Formación de Académicos)} & Homologado (DRN v0.6, VAL-04) & Programa institucional de la UV que oferta cursos formales de capacitación docente con temporalidad, cupo y constancia oficial, distinto a los talleres específicos de 4 a 5 horas impartidos directamente por la UAT bajo demanda. & S2-R10, S2-R11; VAL-04; OUT-07; AA-16. \\ \hline
```

```latex
\textbf{USBI / DGB} & Actualizado por Validación (VAL-09) & Unidad de Servicios Bibliotecarios y de Información / Dirección General de Bibliotecas de la UV. Cuenta con impresora Braille propia y opera de manera independiente a la UAT; ante fallas o límites de capacidad, la UAT únicamente recomienda al solicitante acudir a ella sin canalización formal ni seguimiento articulado. & DOC-47; RC-P10-02; S2-R02, S2-R03, S2-R04; VAL-09; RN-08; AA-03. \\ \hline
```

**En Apéndice B (Reglas de Negocio):** corrige `RN-08` por `VAL-09` (para alinearla con `RN-08a`/`RN-08b` del DRU v0.6):
```latex
RN-08\label{rn:08} & Si una impresora Braille u otro equipo especializado sufre un desperfecto imprevisto a mitad de la elaboración de un apoyo y no puede resolverse internamente, la UAT debe colocar las solicitudes afectadas en contingencia, notificar de inmediato al estudiante, gestionar la recuperación de equipos prestados en otras facultades o el mantenimiento ante el CENDHIU, y puede recomendar al solicitante verificar disponibilidad en la USBI (sin canalización formal ni seguimiento articulado por operar de forma independiente). & Habilitador de acción & Dinámica & RC-P06-01, RC-P10-02, RC-R02-02, S2-R02, S2-R03, S2-R04, VAL-09 & CU-05 (EX-01), CU-09, EV-08, RS-05-02, RS-09-03 \\
```

**En Apéndice C (Matriz de Trazabilidad):** agrega las cuatro filas de los nuevos requisitos de `CU-01` después de `RS-01-05`:
```latex
RS-01-06 & OB-01 & IN-01 & CU-01 p.1--2 & RN-02a, RN-02b & PC-01 & AA-04 \\
RS-01-07 & OB-01 & IN-01 & CU-01 p.8--9 & --- & --- & --- \\
RS-01-08 & OB-01 & IN-01 & CU-01 p.10--11 & RN-02a & --- & --- \\
RS-01-09 & OB-01 & IN-01 & CU-01 FA-05 & RN-02a & PC-01 & --- \\
```

**En Apéndice C (Tabla de Decisión 2):** corrige la fila `A2` por `VAL-09`:
```latex
A2: Cambiar equipo a \enquote{En revisión / mantenimiento}, solicitudes a \enquote{En contingencia por falla de equipo}, registrar gestión ante CENDHIU/facultades o recomendación a USBI (sin seguimiento articulado) y avisar al alumno (RS-05-02, RS-09-01, RS-09-03) & --- & \textbf{X} & --- & --- \\
```

---

## PARTE 2: FRAGMENTOS PARA EL DRU (`documento_de_requisitos_de_usuario_v0.6.tex`)

El DRU v0.6 ya incorpora las correcciones estructurales de la segunda sesión (`VyV-S2`). Únicamente se agregan el ajuste menor de `VAL-14` en `CU-03 FA-02` (aliados externos) y la fila de trazabilidad de T4.4 en el Control de Revisiones y Cambios.

### 2.1 Control de Revisiones y Cambios
Agrega esta fila al final de la tabla (nota: se coloca `0.7` por estar ya en `0.6`; cambiar a `0.3` solo si la entrega exige explícitamente `0.3`):

```latex
0.7 & 22/11/2026 & Verificación de coherencia con la validación formal del DRS v0.3 (VAL-01 a VAL-14) y precisión en \ID{CU}{03} (\ID{FA}{02}) para incluir aliados consultivos externos (p.\,ej., Sala Braille de la Escuela Normal, VAL-14 / S2-R12). & T4.4 & German Uriel Marcial Carrasco & Ahmed Yamil García Ibáñez \\
```

### 2.2 Sección 2.3 (`CU-03`, Flujo Alterno `FA-02`)
Reemplaza únicamente el encabezado de `FA-02` en la ficha de `CU-03`:

```latex
& \textbf{\ID{FA}{02}:} El caso requiere contacto con otra dependencia universitaria o aliado externo. \textbf{Paso de origen:} 2. \textbf{Condición:} La COORDINACIÓN DE LA UAT identifica que la naturaleza del caso requiere contactar a otra instancia universitaria (CENDHIU, Coordinación/Enlace PUEI o autoridades de la facultad) o a un aliado consultivo externo (p.\,ej., Sala Braille de la Escuela Normal, VAL-14 / \ID{S2}{R12}) (\ID{RC}{P04-02}, \ID{RC}{P04-03}, \ID{RC}{R03-01}, \ID{E}{04}, \ID{DOC}{46} $\rightarrow$ Véase \ID{AA}{01}).
```

---

## PARTE 3: FRAGMENTOS PARA EL DRN (`documento_de_requisitos_de_negocio_v0_6.tex`)

El DRN v0.6 ya integra las precisiones de alcance (`OUT-07`), relación independiente con la USBI (`DE-03`, `IN-06`), distinción frente al ProFA (`IN-04`, `ROL-06`), referencia de $\approx 150$ solicitudes (`ME-03`) y los asuntos abiertos `AA-14` a `AA-16`. No requiere cambios de objetivos ni de alcance en T4.4; únicamente se documenta el cierre de coherencia en el Control de Revisiones y Cambios.

### 3.1 Historial de Revisiones y Control de Cambios
Agrega esta fila al final de la tabla (nota: se coloca `0.7` por estar ya en `0.6`; cambiar a `0.3` solo si la entrega exige explícitamente `0.3`):

```latex
\addlinespace
0.7 & T4.4 & 2026-11-22 & \integranteG & \integranteE & Verificación de alineación de objetivos (\ID{OB}{01} a \ID{OB}{04}), alcance (\ID{IN}{01} a \ID{IN}{06}, \ID{OUT}{01} a \ID{OUT}{07}) y asuntos abiertos (\ID{AA}{01} a \ID{AA}{16}) frente al registro formal de validación con interesados del DRS v0.3 (VAL-01 a VAL-14, evidencia S2-P01 a S2-R15); se confirma que no se requieren modificaciones adicionales de alcance ni objetivos. \\
```