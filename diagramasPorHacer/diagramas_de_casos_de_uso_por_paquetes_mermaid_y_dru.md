# Separación del Diagrama de Casos de Uso en Paquetes UML

Esta separación divide los **10 casos de uso (`CU-01` a `CU-10`)** en **3 paquetes cohesivos** alineados directamente con los objetivos de negocio (`OB-01` a `OB-04`) y el alcance (`IN-01` a `IN-06`) del **DRN v0.6**, utilizando los nombres cortos actualizados y respetando estrictamente los actores y relaciones `«include»` definidos en el **DRU v1.0** (sin incluir a `ROL-06` como actor directo).

| Paquete | Casos de Uso | Actores Involucrados | Alineación al DRN v0.6 | Relaciones `«include»` |
| :--- | :--- | :--- | :--- | :--- |
| **Paquete 1:** Recepción y Continuidad | `CU-01`, `CU-02`, `CU-07` | `ROL-01`, `ROL-02`, `ROL-03` | `OB-02`, `OB-03` / `IN-01`, `IN-03`, `IN-04` | Interna: `CU-07` → `CU-01` (`FA-01`) |
| **Paquete 2:** Producción y Validación de Materiales | `CU-03`, `CU-04`, `CU-05`, `CU-06` | `ROL-01`, `ROL-03`, `ROL-04`, `ROL-05` | `OB-01` / `IN-02` | Externa: `CU-05` → `CU-09` (`EX-01`, hacia Paquete 3) |
| **Paquete 3:** Operación en Sitio y Reportes | `CU-08`, `CU-09`, `CU-10` | `ROL-01`, `ROL-03`, `ROL-04`, `ROL-05` | `OB-04` / `IN-05`, `IN-06` | Interna: `CU-08` → `CU-09` (`FA-02`) |

> **Nota de verificación sobre las flechas `«include»`:** En UML la flecha punteada siempre apunta **desde el caso de uso base hacia el caso de uso incluido** (`CU-07 → CU-01`, `CU-05 → CU-09` y `CU-08 → CU-09`). Los diagramas siguientes corrigen la dirección invertida que aparecía en `CasosDeUso.jpeg`.

---

## 1. Código Mermaid para visualizar y exportar

Puedes pegar cada bloque directamente en [Mermaid Live Editor](https://mermaid.live/) para previsualizarlos y exportarlos como `.png` o `.svg`.

### Diagrama 0: Vista General de Paquetes del Sistema

```mermaid
flowchart LR
    subgraph SYS["Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares (UAT)"]
        direction LR
        P1["<b>«paquete»<br/>Recepción y Continuidad</b><br/>─────────────────<br/>CU-01 Solicitar ajuste razonable<br/>CU-02 Solicitar apoyo docente<br/>CU-07 Dar continuidad intersemestral"]
        P2["<b>«paquete»<br/>Producción y Validación de Materiales</b><br/>─────────────────<br/>CU-03 Validar solicitud<br/>CU-04 Delegar solicitud<br/>CU-05 Elaborar material adaptado<br/>CU-06 Revisar material adaptado"]
        P3["<b>«paquete»<br/>Operación en Sitio y Reportes</b><br/>─────────────────<br/>CU-08 Registrar uso presencial<br/>CU-09 Gestionar contingencia técnica<br/>CU-10 Generar concentrado estadístico"]

        P2 -.->|"«use» (CU-05 incluye CU-09)"| P3
    end

    classDef pkg fill:#eef4fb,stroke:#1f4e79,stroke-width:2px,color:#111;
    class P1,P2,P3 pkg;
    style SYS fill:#f8fafc,stroke:#1f4e79,stroke-width:2px,stroke-dasharray: 5 5,color:#1f4e79
```

---

### Diagrama 1: Paquete «Recepción y Continuidad» (`CU-01`, `CU-02`, `CU-07`)

```mermaid
flowchart LR
    ROL02["👤 Docente<br/>(ROL-02)"]
    ROL01["👤 Estudiante en situación<br/>de discapacidad (ROL-01)"]
    ROL03["👤 Coordinación de la UAT<br/>(ROL-03)"]

    subgraph PKG1["Paquete 1: Recepción y Continuidad"]
        direction TB
        CU02(["<b>CU-02</b><br/>Solicitar apoyo docente"])
        CU01(["<b>CU-01</b><br/>Solicitar ajuste razonable"])
        CU07(["<b>CU-07</b><br/>Dar continuidad intersemestral"])

        CU07 -.->|"«include» (FA-01)"| CU01
    end

    ROL02 --- CU02
    ROL01 --- CU01
    ROL01 ---|"secundario"| CU07
    CU07 --- ROL03

    classDef actor fill:#ffffff,stroke:#595959,stroke-width:1.5px,color:#111;
    classDef uc fill:#eef4fb,stroke:#1f4e79,stroke-width:1.8px,color:#111;
    class ROL01,ROL02,ROL03 actor;
    class CU01,CU02,CU07 uc;
    style PKG1 fill:#f8fafc,stroke:#1f4e79,stroke-width:2px,color:#1f4e79
```

---

### Diagrama 2: Paquete «Producción y Validación de Materiales» (`CU-03` a `CU-06`)

```mermaid
flowchart LR
    ROL01["👤 Estudiante en situación<br/>de discapacidad (ROL-01)"]

    subgraph PKG2["Paquete 2: Producción y Validación de Materiales"]
        direction TB
        CU03(["<b>CU-03</b><br/>Validar solicitud"])
        CU04(["<b>CU-04</b><br/>Delegar solicitud"])
        CU05(["<b>CU-05</b><br/>Elaborar material adaptado"])
        CU06(["<b>CU-06</b><br/>Revisar material adaptado"])
    end

    CU09ref(["<b>CU-09</b><br/>Gestionar contingencia técnica<br/><i>(Paquete 3)</i>"])

    ROL03["👤 Coordinación de la UAT<br/>(ROL-03)"]
    ROL04["👤 Administración de la UAT<br/>(ROL-04)"]
    ROL05["👤 Prestador de servicio<br/>social (ROL-05)"]

    ROL01 ---|"secundario"| CU03
    ROL01 --- CU06

    CU03 --- ROL03
    CU04 --- ROL04
    CU05 --- ROL05

    CU05 -.->|"«include» (EX-01)"| CU09ref

    classDef actor fill:#ffffff,stroke:#595959,stroke-width:1.5px,color:#111;
    classDef uc fill:#eef4fb,stroke:#1f4e79,stroke-width:1.8px,color:#111;
    classDef refuc fill:#f5f5f5,stroke:#595959,stroke-width:1.5px,stroke-dasharray: 4 4,color:#444;
    class ROL01,ROL03,ROL04,ROL05 actor;
    class CU03,CU04,CU05,CU06 uc;
    class CU09ref refuc;
    style PKG2 fill:#f8fafc,stroke:#1f4e79,stroke-width:2px,color:#1f4e79
```

---

### Diagrama 3: Paquete «Operación en Sitio y Reportes» (`CU-08`, `CU-09`, `CU-10`)

```mermaid
flowchart LR
    ROL01["👤 Estudiante en situación<br/>de discapacidad (ROL-01)"]

    subgraph PKG3["Paquete 3: Operación en Sitio y Reportes"]
        direction TB
        CU08(["<b>CU-08</b><br/>Registrar uso presencial"])
        CU09(["<b>CU-09</b><br/>Gestionar contingencia técnica"])
        CU10(["<b>CU-10</b><br/>Generar concentrado estadístico"])

        CU08 -.->|"«include» (FA-02)"| CU09
    end

    ROL05["👤 Prestador de servicio<br/>social (ROL-05)"]
    ROL04["👤 Administración de la UAT<br/>(ROL-04)"]
    ROL03["👤 Coordinación de la UAT<br/>(ROL-03)"]

    ROL01 ---|"secundario"| CU08

    CU08 --- ROL05
    CU08 --- ROL04
    CU09 --- ROL05
    CU09 --- ROL04
    CU09 ---|"secundario"| ROL03
    CU10 --- ROL04
    CU10 --- ROL03

    classDef actor fill:#ffffff,stroke:#595959,stroke-width:1.5px,color:#111;
    classDef uc fill:#eef4fb,stroke:#1f4e79,stroke-width:1.8px,color:#111;
    class ROL01,ROL03,ROL04,ROL05 actor;
    class CU08,CU09,CU10 uc;
    style PKG3 fill:#f8fafc,stroke:#1f4e79,stroke-width:2px,color:#1f4e79
```

---

## 2. Cómo ponerlo en el DRU (Sección 2.2)

En lugar de colocar un único diagrama grande y con líneas cruzadas en la **Sección 2.2**, reemplaza el contenido actual de `\subsection{Diagrama de casos de uso}` por una estructura de **vista general + 3 diagramas por paquete**:

1. **Un párrafo breve** explicando que el modelo de casos de uso se organiza en tres paquetes funcionales trazados al alcance del DRN (`IN-01` a `IN-06`), manteniendo fuera del diagrama a `ROL-06` por ser interesado indirecto.
2. **La Figura de vista general de paquetes** (`DiagramaPaquetes.png`) para que el lector entienda el mapa completo antes de entrar al detalle.
3. **Tres subsecciones ligeras (`\subsubsection*`) o tres figuras consecutivas**, una por cada paquete (`CU_Paquete1_Recepcion.png`, `CU_Paquete2_Produccion.png` y `CU_Paquete3_Operacion.png`), cada una acompañada de una oración breve que indique su propósito y dependencias `«include»`.

### Bloque LaTeX listo para pegar en la Sección 2.2 del DRU

```latex
\Needspace{8\baselineskip}
\subsection{Diagrama de casos de uso}

Para facilitar la comprensión del alcance del \textbf{Sistema de Apoyo al Procedimiento de Ajustes Razonables Curriculares} y evitar el cruce de asociaciones entre actores y casos de uso, el modelo se organiza en \textbf{tres paquetes funcionales} alineados con los elementos \ID{IN}{01} a \ID{IN}{06} del \textbf{DRN v0.6} (Figura~\ref{fig:paquetes-cu}). Las dependencias universitarias vinculadas (\ID{ROL}{06}) no figuran como actores en ninguno de los paquetes debido a que no intercambian información directamente con el sistema, sino mediante el registro que realiza la COORDINACIÓN DE LA UAT.

\begin{figure}[H]
    \centering
    \includegraphics[width=0.95\textwidth]{DiagramaPaquetes.png}
    \caption{Organización del modelo de casos de uso en tres paquetes funcionales (\text{\ID{CU}{01}} a \text{\ID{CU}{10}}).}
    \label{fig:paquetes-cu}
\end{figure}

\subsubsection*{Paquete 1: Recepción y Continuidad (\ID{CU}{01}, \ID{CU}{02} y \ID{CU}{07})}
Agrupa el registro inicial de solicitudes por parte de estudiantes y docentes, la autoidentificación voluntaria y el seguimiento intersemestral (\ID{IN}{01}, \ID{IN}{03}, \ID{IN}{04}). Encapsula internamente la relación \guillemotleft include\guillemotright\ entre \ID{CU}{07} y \ID{CU}{01} (\ID{FA}{01}).

\begin{figure}[H]
    \centering
    \includegraphics[width=0.90\textwidth]{CU_Paquete1_Recepcion.png}
    \caption{Diagrama de casos de uso --- Paquete 1: Recepción y Continuidad.}
    \label{fig:cu-paquete-1}
\end{figure}

\subsubsection*{Paquete 2: Producción y Validación de Materiales (\ID{CU}{03} a \ID{CU}{06})}
Reúne el ciclo técnico de evaluación de viabilidad, validación directa con el estudiante, priorización/delegación con vista restringida, elaboración del material adaptado y verificación de conformidad (\ID{IN}{02}). Su única dependencia externa ocurre en \ID{EX}{01} de \ID{CU}{05}, que incluye a \ID{CU}{09} del Paquete 3.

\begin{figure}[H]
    \centering
    \includegraphics[width=0.92\textwidth]{CU_Paquete2_Produccion.png}
    \caption{Diagrama de casos de uso --- Paquete 2: Producción y Validación de Materiales.}
    \label{fig:cu-paquete-2}
\end{figure}

\subsubsection*{Paquete 3: Operación en Sitio y Reportes (\ID{CU}{08}, \ID{CU}{09} y \ID{CU}{10})}
Concentra el control presencial del equipamiento especializado en horario de 8:00 a 16:00 horas, la gestión de contingencias por fallas técnicas y la emisión del concentrado estadístico anonimizado (\ID{IN}{05}, \ID{IN}{06}). Encapsula internamente la relación \guillemotleft include\guillemotright\ entre \ID{CU}{08} y \ID{CU}{09} (\ID{FA}{02}).

\begin{figure}[H]
    \centering
    \includegraphics[width=0.90\textwidth]{CU_Paquete3_Operacion.png}
    \caption{Diagrama de casos de uso --- Paquete 3: Operación en Sitio y Reportes.}
    \label{fig:cu-paquete-3}
\end{figure}
```

### Recomendaciones rápidas al exportarlos
- **Consistencia de nombres de archivo:** Guarda las imágenes exportadas desde Mermaid Live (o tu herramienta UML como Enterprise Architect/StarUML) con los mismos nombres del bloque LaTeX (`DiagramaPaquetes.png`, `CU_Paquete1_Recepcion.png`, `CU_Paquete2_Produccion.png`, `CU_Paquete3_Operacion.png`).
- **Actores secundarios:** Como verás en los diagramas Mermaid, marqué con la etiqueta `secundario` las líneas donde el actor no dispara el caso de uso (`ROL-01` en `CU-03`, `CU-07` y `CU-08`; `ROL-03` en `CU-09`); si tu docente prefiere asociaciones UML sin etiqueta, basta con cambiar `---|"secundario"|` por `---`.