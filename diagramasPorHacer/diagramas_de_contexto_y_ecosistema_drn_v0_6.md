# Diagramas Actualizados para el DRN v0.6 (Sección 2.2)

Este archivo contiene el código **Mermaid** actualizado para la **Figura 1 (Diagrama de Contexto)** y la **Figura 2 (Mapa de Ecosistema Institucional)** del **`DRN v0.6`**, reflejando únicamente los cambios respaldados por la segunda sesión de licitación (`S2-P01` a `S2-R7`) y las correcciones de coherencia pendientes de `v0.5`.

---

## Resumen de cambios respecto a `DRN v0.5`

| Diagrama | Elemento Ajustado | Motivo / Evidencia |
| :--- | :--- | :--- |
| **Figura 1** (Contexto) | `Administración de la UAT (ROL-04)`: se corrige el error tipográfico *«Sitio Concentrado Estadístico Mensual»* por **`Concentrado Estadístico Periódico (AA-08)`** y se añade `Reporte de Contingencia de Equipo` en entrada (`CU-09`). | Discrepancia de periodicidad en `S2-P04` (`AA-08`); coherencia con `ROL-04` en `CU-09` y errata visual en `DiagramaContexto.png`. |
| **Figura 1** (Contexto) | `Docente (ROL-02)`: se precisa `Solicitud de Apoyo (Material / Taller UAT)`. | Distinción entre talleres específicos de la UAT y cursos externos del ProFA (`S2-R1`, `OUT-07`). |
| **Figura 1** (Contexto) | `Prestador de servicio social (ROL-05)`: se retira *«+ Registro de Bitácora en Sitio»* incrustado erróneamente dentro de la etiqueta de `Vista Técnica Restringida`. | Corrección de errata visual en `DiagramaContexto.png`; alineación con `CU-04`, `CU-05`, `PC-01` y `RN-03b`. |
| **Figura 1** (Contexto) | `Estudiante (ROL-01)` y `Coordinación (ROL-03)`: se añade coma faltante entre `Material Adaptado` y `Expediente de Continuidad`, y se marca `(AA-08)` en el `Concentrado Estadístico Semestral`. | Corrección tipográfica y trazabilidad a `S2-P04` / `AA-08`. |
| **Figura 2** (Ecosistema) | `Infraestructura DGTI / Cuentas UV`: se corrige **`ROL-07` → `ROL-06`** y se agrega `WCAG`. | Corrección reportada en el historial de `v0.5` pero pendiente en la imagen `MapaEcosistema0.2.png`, más evidencia `S2-P03`. |
| **Figura 2** (Ecosistema) | `USBI (DGB) y Otras Facultades`: se reemplaza *«Canalización de impresión por falla»* por **`Recomendación de respaldo en USBI (sin seguimiento articulado)`** y recuperación de equipo prestado. | Independencia operativa de la USBI confirmada en `S2-P07` y `S2-P08` (`DE-03`, `AA-03`). |
| **Figura 2** (Ecosistema) | `CENDHIU / Coordinación PUEI`: se integra **`Dirección FEI`** en el nodo institucional. | Uso de reportes en el informe anual de Dirección FEI (`S2-P04`, `DE-01`, `ROL-06`). |
| **Figura 2** (Ecosistema) | Se incorpora el nodo externo **`ProFA (ROL-06 — OUT-07)`** fuera de la frontera, con relación informativa sin integración. | Delimitación entre talleres UAT y cursos formales con constancia del ProFA (`S2-R1`, `OUT-07`, `AA-16`). |

---

## 1. Figura 1: Diagrama de Contexto del Sistema (`DRN v0.6`)

Pega este bloque en [Mermaid Live Editor](https://mermaid.live/) y expórtalo como `DiagramaContexto.png`.

```mermaid
flowchart LR
    R1["<b>Estudiante en situación de<br/>discapacidad (ROL-01)</b>"]
    R2["<b>Docente<br/>(ROL-02)</b>"]

    SYS(("<b>Sistema de Apoyo al Procedimiento<br/>de Ajustes Razonables<br/>Curriculares (UAT)</b>"))

    R3["<b>Coordinación de la UAT<br/>(ROL-03)</b>"]
    R4["<b>Administración de la UAT<br/>(ROL-04)</b>"]
    R5["<b>Prestador de servicio<br/>social (ROL-05)</b>"]

    R1 -->|"Solicitud de Apoyo, Autorización de Consentimiento,<br/>Material de Origen, Encuesta de Satisfacción"| SYS
    SYS -->|"Acuerdo de Ajuste Validado, Material Adaptado,<br/>Expediente de Continuidad"| R1

    R2 -->|"Solicitud de Apoyo (Material / Taller UAT),<br/>Material de Origen"| SYS
    SYS -->|"Notificación Preventiva a Docente,<br/>Material Adaptado"| R2

    R3 -->|"Dictamen de Viabilidad, Seguimiento Intersemestral,<br/>Gestión de Contingencia Externa"| SYS
    SYS -->|"Solicitudes Pendientes, Expedientes Activos,<br/>Concentrado Estadístico Semestral (AA-08)"| R3

    R4 -->|"Prioridad y Delegación, Registro de Bitácora en Sitio,<br/>Reporte de Contingencia de Equipo"| SYS
    SYS -->|"Concentrado Estadístico Periódico (AA-08),<br/>Alertas de Consentimiento"| R4

    R5 -->|"Material Adaptado, Reporte de Contingencia de Equipo,<br/>Registro de Bitácora en Sitio"| SYS
    SYS -->|"Vista Técnica Restringida (Material de Origen +<br/>Acuerdo de Ajuste Validado sin datos sensibles)"| R5

    classDef actor fill:#ffffff,stroke:#1f4e79,stroke-width:1.8px,color:#111;
    classDef system fill:#eef4fb,stroke:#1f4e79,stroke-width:2.5px,color:#1f4e79;
    class R1,R2,R3,R4,R5 actor;
    class SYS system;
```

---

## 2. Figura 2: Mapa de Ecosistema Institucional (`DRN v0.6`)

Pega este bloque en [Mermaid Live Editor](https://mermaid.live/) y expórtalo como `MapaEcosistema0.6.png` (o sustituyendo `MapaEcosistema0.2.png`).

```mermaid
flowchart TB
    DGAE["<b>Sistema de Ingreso Escolar DGAE / Censo UV</b><br/>(ROL-06 — Aviso Preventivo de Nuevo Ingreso EV-09<br/>en Entregas Subsecuentes — DE-02, AA-01)"]

    HW["<b>Hardware y Software Asistivo en Sitio</b><br/>(Impresoras Braille/3D, JAWS, NVDA,<br/>ZoomText, Dragon — OUT-03)"]

    SYS["<b>Sistema de Apoyo al Procedimiento de<br/>Ajustes Razonables Curriculares</b><br/>(Plataforma Web UAT - FEI)"]

    CENDHIU["<b>CENDHIU / Coordinación PUEI / Dirección FEI</b><br/>(ROL-06 — Gestión Presupuestal,<br/>Políticas de Inclusión e Informes — DE-01)"]

    DGTI["<b>Infraestructura DGTI / Cuentas UV</b><br/>(ROL-06 — Autenticación Institucional<br/>y Lineamientos W3C/WCAG — SU-01, DE-04, PC-04)"]

    USBI["<b>USBI (DGB) y Otras Facultades</b><br/>(ROL-06 — Operación Independiente / Respaldo<br/>en Contingencia — DE-03, AA-03)"]

    PROFA["<b>ProFA (Programa de Formación de Académicos)</b><br/>(ROL-06 — Cursos Formales con Constancia<br/>Fuera de Frontera — OUT-07, AA-16)"]

    DGAE -.->|"Padrón preventivo de admitidos<br/>(Bloqueado por AA-01)"| SYS
    HW -.->|"Registro humano de bitácora (CU-08) y<br/>fallas (CU-09) sin telemetría (OUT-05)"| SYS
    DGTI -.->|"Autenticación de actores (ROL-01 a ROL-05) y<br/>despliegue accesible W3C/WCAG (PC-04, AA-12)"| SYS

    SYS -.->|"Concentrado Estadístico (CU-10, AA-08) y<br/>solicitud de mantenimiento mayor (CU-09, AA-11)<br/>[Mediado por Coordinación ROL-03]"| CENDHIU
    SYS -.->|"Recomendación de respaldo en USBI (sin seguimiento<br/>articulado, S2-P07/P08) y recuperación de equipo<br/>prestado (CU-09, RN-08b, AA-03)"| USBI
    SYS -.->|"Recomendación informativa externa<br/>sin integración (S2-R1, OUT-07, AA-16)"| PROFA

    classDef main fill:#eef4fb,stroke:#1f4e79,stroke-width:2.5px,color:#1f4e79;
    classDef ext fill:#ffffff,stroke:#1f4e79,stroke-width:1.6px,color:#111;
    classDef out fill:#f5f7fa,stroke:#595959,stroke-width:1.5px,stroke-dasharray: 4 4,color:#333;

    class SYS main;
    class DGAE,CENDHIU,DGTI,USBI ext;
    class HW,PROFA out;
```

---

## 3. Cómo integrarlos en la Sección 2.2 de `DRN_v0.6.tex`

Una vez que exportes ambos diagramas como PNG y los coloques en la carpeta de tu proyecto LaTeX, reemplaza los dos bloques `\framebox{...}` de la **Sección 2.2** de `DRN_v0.6.tex` por:

```latex
\Needspace{10\baselineskip}
\subsection{Modelos Visuales de Representación del Alcance}

\begin{figure}[H]
    \centering
    \includegraphics[width=\textwidth]{DiagramaContexto.png}
    \caption{Diagrama de Contexto del Sistema (homologado con los objetos de datos y actores \ID{ROL}{01} a \ID{ROL}{05} del DRU v1.0).}
    \label{fig:diagrama_contexto}
\end{figure}

\begin{figure}[H]
    \centering
    \includegraphics[width=\textwidth]{MapaEcosistema0.6.png}
    \caption{Mapa de Ecosistema Institucional del Sistema de Apoyo a la UAT (distinguiendo flujos directos, gestiones mediadas por la Coordinación, enlaces diferidos y elementos fuera de frontera).}
    \label{fig:diagrama_ecosistema}
\end{figure}
```