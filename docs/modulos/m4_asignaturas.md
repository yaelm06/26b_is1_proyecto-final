# Módulo 4: Asignaturas/Materias

> Equipo 4

---

# Tabla de contenido

- [Resumen](#resumen)
- [Definición de una asignatura o materia](#definición-de-una-asignatura-o-materia)
- [Objetivo y Alcance](#objetivo-y-alcance)
- [Requerimientos funcionales](#requerimientos-funcionales)
- [Actores](#actores)
- [Diagrama de contexto](#diagrama-de-contexto)
- [Diagrama de casos de uso](#diagrama-de-casos-de-uso)
- [Diagrama de componentes](#diagrama-de-componentes)
- [Componentes por caso de uso](#componentes-por-caso-de-uso)
- [Diagrama de actividades](#diagrama-de-actividades)
- [Diagrama de secuencia](#diagrama-de-secuencia)
- [Diagrama de estados](#diagrama-de-estados)
- [Diagrama de clases](#diagrama-de-clases)
- [Reglas de negocio y validaciones](#reglas-de-negocio-y-validaciones)
- [Trazabilidad de casos de uso](#trazabilidad-de-casos-de-uso)
- [Roles y permisos](#roles-y-permisos)
- [Modelo de clases y relaciones](#modelo-de-clases-y-relaciones)
- [Diccionario de datos del modelo propuesto](#diccionario-de-datos-del-modelo-propuesto)
- [Catálogos y valores permitidos](#catálogos-y-valores-permitidos)
- [Integración y homologación de conceptos](#integración-y-homologación-de-conceptos)
- [Glosario y Abreviaturas](#glosario-y-abreviaturas)
- [Requerimientos No funcionales](#requerimientos-no-funcionales)
- [Referencias y pendientes institucionales](#referencias-y-pendientes-institucionales)

---

# Resumen

El módulo de **Asignaturas/Materias** permite consultar y administrar la información académica de las unidades de aprendizaje de un programa educativo, incluyendo el mapa curricular, el avance curricular, las asignaturas sugeridas para el siguiente periodo y la información propia de cada asignatura.

También permite mantener la estructura académica del plan de estudios mediante el registro y modificación de asignaturas, la definición de sus datos académicos, su seriación y la asociación de su temario o programa de estudios.

# Definición de una asignatura o materia

Una **asignatura**, **materia** o **unidad de aprendizaje (U.A.)** es una unidad académica que forma parte del plan de estudios de un programa educativo.

**Ejemplo:** Álgebra Lineal y Ensambladores son asignaturas pertenecientes al programa educativo de Ingeniería en Computación (ICO-F19).

Cada asignatura posee información que permite identificarla, conocer su carga académica y ubicarla dentro de la estructura curricular. Los programas de estudio institucionales muestran de manera recurrente datos como la clave, el nombre de la unidad de aprendizaje, las horas teóricas y prácticas, los créditos, el carácter, el tipo, el periodo curricular, el área curricular, el núcleo de formación y la seriación.

**Datos y metadatos principales de una asignatura**

| Dato | Tipo conceptual | Descripción | Regla o condición |
|---|---|---|---|
| **Clave** | Texto | Identificador institucional de la unidad de aprendizaje. | Debe identificar de forma única a la asignatura dentro del catálogo correspondiente. |
| **Nombre** | Texto | Nombre oficial de la asignatura o unidad de aprendizaje. | Es obligatorio. |
| **Horas teóricas** | Número entero | Horas destinadas al desarrollo teórico de la asignatura. | Deben ser iguales o mayores que cero. |
| **Horas prácticas** | Número entero | Horas destinadas a actividades prácticas. | Deben ser iguales o mayores que cero. |
| **Total de horas** | Número entero | Carga horaria total de la unidad de aprendizaje. | Debe ser consistente con las horas teóricas y prácticas registradas. |
| **Créditos** | Número entero | Valor académico asignado a la unidad de aprendizaje. | Debe corresponder al valor definido en el plan de estudios. |
| **Carácter** | Enumeración CaracterAsignatura | Clasificación de la asignatura. **Ejemplo:** Obligatoria u optativa. | Debe pertenecer a los valores definidos por el plan. |
| **Tipo** | Referencia a TipoUnidadAprendizaje | Forma académica de la unidad de aprendizaje. **Ejemplo:** Curso, taller o curso-taller. | Debe corresponder a un tipo válido. |
| **Periodo curricular** | Referencia a PeriodoCurricular | Periodo del plan en el que se ubica la asignatura. **Ejemplo:** Séptimo u Octavo. | Debe corresponder a la estructura del plan de estudios. |
| **Área curricular** | Referencia a AreaCurricular | Área académica o disciplinaria a la que pertenece la asignatura. **Ejemplo:** Ciencias Sociales y Humanidades. | Debe estar definida dentro del programa educativo. |
| **Núcleo de formación** | Referencia a NucleoFormacion | Clasificación de la asignatura dentro del plan. **Ejemplo:** Básico, sustantivo o integral. | Debe pertenecer a los núcleos definidos por el plan. |
| **U.A. antecedente** | Referencia a asignatura | Unidad de aprendizaje que antecede a otra dentro de una relación de seriación. | Puede no existir. |
| **U.A. consecuente** | Referencia a asignatura | Unidad de aprendizaje relacionada como continuación dentro de la seriación. | Puede no existir. |
| **Formación común** | Relación entre planes | Indica si la unidad de aprendizaje es compartida con otros programas educativos. | Puede no aplicar. |
| **Espacio académico** | Relación / catálogo | Espacio académico en el que la unidad de aprendizaje puede impartirse. | Una asignatura puede estar disponible en más de un espacio académico. |
| **Estado** | Enumeración EstadoAsignatura | Indica si la asignatura se encuentra activa o inactiva dentro del catálogo. | Una asignatura inactiva conserva su información histórica. |

> **Nota:** Grupo, aula, horario, docente asignado y modalidad de impartición corresponden a la oferta de una asignatura en un periodo determinado y no a la definición base de la materia. **Por esta razón, estos datos no se contemplan dentro de la definición principal de una asignatura en este módulo.**

# Objetivo y Alcance

El objetivo del módulo es facilitar la consulta y administración de la información académica de las asignaturas y su relación con el plan de estudios.

El módulo contempla:

- Consulta del mapa curricular.
- Consulta del avance curricular.
- Consulta de asignaturas sugeridas para el siguiente periodo.
- Consulta de información de las asignaturas.
- Búsqueda y filtrado de asignaturas.
- Consulta del temario o programa de una asignatura.
- Registro y modificación de asignaturas.
- Activación o desactivación de asignaturas.
- Definición de datos académicos y seriación.
- Gestión del plan de estudios y mapa curricular.
- Registro del temario o programa de una asignatura.

# Requerimientos funcionales

| ID | Requerimiento |
|---|---|
| **RF01** | El sistema deberá permitir al alumno consultar el mapa curricular de su programa educativo. |
| **RF02** | El sistema deberá permitir al alumno consultar su avance curricular mediante el estado de las asignaturas de su plan de estudios. |
| **RF03** | El sistema deberá mostrar al alumno las asignaturas sugeridas para el siguiente periodo. |
| **RF04** | El sistema deberá permitir consultar la información académica de una asignatura. |
| **RF05** | El sistema deberá permitir buscar y filtrar asignaturas utilizando criterios disponibles, como clave, nombre, periodo curricular, área curricular, núcleo o carácter. |
| **RF06** | El sistema deberá permitir al alumno y al profesor consultar el temario o programa de una asignatura. |
| **RF07** | El sistema deberá permitir al coordinador de la carrera registrar una asignatura. |
| **RF08** | El sistema deberá permitir al coordinador de la carrera modificar la información de una asignatura. |
| **RF09** | El sistema deberá permitir al coordinador de la carrera activar o desactivar una asignatura sin eliminar su información histórica. |
| **RF10** | El sistema deberá permitir al coordinador definir los datos académicos de una asignatura, como horas teóricas, horas prácticas, créditos, carácter, tipo, área curricular, núcleo y periodo curricular. |
| **RF11** | El sistema deberá permitir al coordinador definir la seriación de las asignaturas. |
| **RF12** | El sistema deberá permitir al coordinador gestionar la organización de las asignaturas dentro del plan de estudios y mapa curricular. |
| **RF13** | El sistema deberá permitir al coordinador registrar el archivo o enlace institucional correspondiente al temario o programa de estudios de una asignatura. |

# Reglas de negocio y validaciones

| Regla | Aplicación y excepción |
|---|---|
| RN01 | La clave institucional de `Asignatura` es única; UC07 rechaza duplicados. |
| RN02 | La pareja (`idPlan`, `idAsignatura`) es única en `AsignaturaPlan`. Cambiar su posición no modifica otros planes. |
| RN03 | Horas teóricas y prácticas son enteros no negativos; `totalHoras` se calcula como su suma. Créditos deben coincidir con el plan aprobado; no se infieren de las horas. |
| RN04 | Una seriación une dos asignaturas del mismo plan; se prohíben autorreferencias, duplicados y ciclos. |
| RN05 | Desactivar una asignatura impide nuevas incorporaciones según la política del plan, pero conserva calificaciones, inscripciones y referencias históricas. |
| RN06 | El avance usa acreditaciones oficiales de Calificaciones y asignaturas del plan del alumno. Las sugerencias excluyen asignaturas acreditadas o inscritas y respetan prerrequisitos; requieren datos actualizados. |
| RN07 | La edición de plan, catálogos y temario exige autorización del coordinador para el programa de su competencia y auditoría de cambios. |
| RN08 | Si falta un temario vigente, UC06 informa la indisponibilidad; no presenta una referencia rota como documento válido. |

# Actores

| Actor | ¿Qué representa? | Funciones dentro del módulo |
|---|---|---|
| **Alumno** | Estudiante inscrito en un programa educativo. | Consulta el mapa curricular, su avance curricular, asignaturas sugeridas, información académica de las materias y temarios. |
| **Profesor** | Personal académico encargado de impartir una o más asignaturas. | Consulta la información académica y el temario o programa de las asignaturas. |
| **Coordinador académico** | Responsable académico de supervisar y mantener la estructura curricular del programa educativo. | Registra y modifica asignaturas, administra su estado, define datos académicos y seriación, organiza el plan de estudios y registra temarios o enlaces institucionales. |

# Roles y permisos

**Leyenda:** ✅ Permitido dentro del alcance del rol; ⚠️ condicionado a identidad y ámbito autorizado; ❌ denegado. Las operaciones sin asignación explícita se deniegan.

| Caso de uso | Alumno | Profesor | Coordinador académico | No autenticado |
|---|---|---|---|---|
| UC01 Consultar mapa curricular | ⚠️ Propio | ❌ | ❌ | ❌ |
| UC02 Consultar avance curricular | ⚠️ Propio | ❌ | ❌ | ❌ |
| UC03 Consultar asignaturas sugeridas | ⚠️ Propio | ❌ | ❌ | ❌ |
| UC04 Consultar información de asignatura | ✅ Consulta | ✅ Consulta | ❌ | ❌ |
| UC05 Buscar y filtrar asignaturas | ✅ Consulta | ❌ | ❌ | ❌ |
| UC06 Consultar temario de asignatura | ✅ Consulta | ✅ Consulta | ❌ | ❌ |
| UC07 Registrar asignatura | ❌ | ❌ | ⚠️ Programa asignado | ❌ |
| UC08 Modificar asignatura | ❌ | ❌ | ⚠️ Programa asignado | ❌ |
| UC09 Activar o desactivar asignatura | ❌ | ❌ | ⚠️ Programa asignado | ❌ |
| UC10 Definir datos académicos | ❌ | ❌ | ⚠️ Programa asignado | ❌ |
| UC11 Definir seriación | ❌ | ❌ | ⚠️ Programa asignado | ❌ |
| UC12 Gestionar plan de estudios y mapa curricular | ❌ | ❌ | ⚠️ Programa asignado | ❌ |
| UC13 Registrar temario de asignatura | ❌ | ❌ | ⚠️ Programa asignado | ❌ |


El alumno consulta únicamente su trayectoria. El profesor solo consulta la información académica y los temarios habilitados; no obtiene trayectorias individuales. El coordinador administra únicamente los programas y planes asignados. El backend valida sesión, rol y ámbito en cada solicitud, con permisos específicos para integraciones externas. Ocultar controles en la interfaz no concede ni sustituye autorización.

# Diagrama de contexto

Vista de los actores y módulos externos con los que intercambia datos M4.

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-contexto.wsd)

![Contexto de M4](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-contexto.png)

# Diagrama de casos de uso

Representa las funciones principales del módulo y los actores que interactúan con ellas.

**Código fuente:** [Archivo UML del diagrama de casos de uso](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcu.wsd)

![Diagrama de casos de uso del Módulo 4: Asignaturas/Materias](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcu.png)


# Trazabilidad de casos de uso

La sesión autenticada y el acceso desde el menú Asignaturas son precondiciones comunes. Los enlaces de cada vista aparecen en las secciones de diagramas.

| RF | UC | Actor | Resultado o excepción principal | Diagramas |
|---|---|---|---|---|
| RF01 | UC01 Consultar mapa curricular | Alumno | Sin resultados: lista vacía informada | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu01.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu01.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu01.wsd) |
| RF02 | UC02 Consultar avance curricular | Alumno | Sin datos: mensaje y sin cálculo | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu02.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu02.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu02.wsd) |
| RF03 | UC03 Consultar asignaturas sugeridas | Alumno | Sin datos: mensaje y sin cálculo | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu03.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu03.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu03.wsd) |
| RF04 | UC04 Consultar información de asignatura | Alumno y Profesor | Sin resultados: lista vacía informada | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu04.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu04.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu04.wsd) |
| RF05 | UC05 Buscar y filtrar asignaturas | Alumno | Sin resultados: lista vacía informada | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu05.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu05.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu05.wsd) |
| RF06 | UC06 Consultar temario de asignatura | Alumno y Profesor | Sin resultados: lista vacía informada | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu06.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu06.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu06.wsd) |
| RF07 | UC07 Registrar asignatura | Coordinador académico | Datos inválidos: rechazo sin persistir | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu07.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu07.wsd) |
| RF08 | UC08 Modificar asignatura | Coordinador académico | Datos inválidos: rechazo sin persistir | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu08.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu08.wsd) |
| RF09 | UC09 Activar o desactivar asignatura | Coordinador académico | Datos inválidos: rechazo sin persistir | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu09.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu09.wsd) |
| RF10 | UC10 Definir datos académicos | Coordinador académico | Datos inválidos: rechazo sin persistir | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu10.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu10.wsd) |
| RF11 | UC11 Definir seriación | Coordinador académico | Datos inválidos: rechazo sin persistir | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu11.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu11.wsd) |
| RF12 | UC12 Gestionar plan de estudios y mapa curricular | Coordinador académico | Datos inválidos: rechazo sin persistir | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu12.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu12.wsd) |
| RF13 | UC13 Registrar temario de asignatura | Coordinador académico | Datos inválidos: rechazo sin persistir | [Actividad](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.wsd), [Secuencia](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu13.wsd), [Componentes](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu13.wsd) |

# Diagrama de componentes

El diagrama representa la organización de los componentes del módulo de Asignaturas/Materias, sus responsabilidades y las relaciones entre ellos. Incluye las funciones de consulta académica, administración de asignaturas, gestión curricular y gestión de temarios.

**Código fuente:** [Diagrama de componentes del Módulo 4](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco.wsd)

![Diagrama de componentes - Módulo 4: Asignaturas/Materias](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco.png)

## Componentes por caso de uso

Cada vista muestra los mismos componentes de M4 que intervienen en la operación; los módulos externos solo se consultan cuando son necesarios.

### UC01: Consultar mapa curricular

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu01.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu01.wsd)

![Componentes: Consultar mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu01.png)

### UC02: Consultar avance curricular

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu02.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu02.wsd)

![Componentes: Consultar avance curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu02.png)

### UC03: Consultar asignaturas sugeridas

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu03.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu03.wsd)

![Componentes: Consultar asignaturas sugeridas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu03.png)

### UC04: Consultar información de asignatura

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu04.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu04.wsd)

![Componentes: Consultar información de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu04.png)

### UC05: Buscar y filtrar asignaturas

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu05.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu05.wsd)

![Componentes: Buscar y filtrar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu05.png)

### UC06: Consultar temario de asignatura

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu06.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu06.wsd)

![Componentes: Consultar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu06.png)

### UC07: Registrar asignatura

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu07.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu07.wsd)

![Componentes: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu07.png)

### UC08: Modificar asignatura

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu08.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu08.wsd)

![Componentes: Modificar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu08.png)

### UC09: Activar o desactivar asignatura

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu09.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu09.wsd)

![Componentes: Activar o desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu09.png)

### UC10: Definir datos académicos

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu10.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu10.wsd)

![Componentes: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu10.png)

### UC11: Definir seriación

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu11.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu11.wsd)

![Componentes: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu11.png)

### UC12: Gestionar plan de estudios y mapa curricular

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu12.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu12.wsd)

![Componentes: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu12.png)

### UC13: Registrar temario de asignatura

**Fuente PlantUML:** [n1-m4-asignaturas-dco-cu13.wsd](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu13.wsd)

![Componentes: Registrar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dco-cu13.png)

# Diagrama de actividades

Representa el flujo de acciones y decisiones de cada funcionalidad. Se muestra un diagrama por cada caso de uso.

Los flujos de los diagramas de actividades parten del **Menú principal** y desde ahí se accede al **Panel de Asignaturas/Materias** antes de seleccionar la funcionalidad correspondiente. Se considera que el actor cuenta con una sesión autenticada; la autenticación pertenece al **Módulo de Inicio de Sesión**.

## Alumno

### UC01: Consultar mapa curricular

El alumno accede al módulo desde el menú principal y consulta la organización de las asignaturas correspondiente a su plan de estudios.

**Código fuente:** [Diagrama de actividades UC01](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu01.wsd)

![Diagrama de actividades - UC01: Consultar mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu01.png)

### UC02: Consultar avance curricular

El alumno consulta su avance curricular a partir del plan de estudios, las asignaturas acreditadas y las asignaturas inscritas.

**Código fuente:** [Diagrama de actividades UC02](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu02.wsd)

![Diagrama de actividades - UC02: Consultar avance curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu02.png)

### UC03: Consultar asignaturas sugeridas

El alumno consulta las asignaturas que puede considerar para el siguiente periodo de acuerdo con su trayectoria y las relaciones de seriación.

**Código fuente:** [Diagrama de actividades UC03](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu03.wsd)

![Diagrama de actividades - UC03: Consultar asignaturas sugeridas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu03.png)

### UC05: Buscar y filtrar asignaturas

El alumno busca asignaturas mediante los criterios disponibles y puede ajustar los filtros para refinar los resultados.

**Código fuente:** [Diagrama de actividades UC05](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu05.wsd)

![Diagrama de actividades - UC05: Buscar y filtrar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu05.png)

## Alumno y Profesor

### UC04: Consultar información de asignatura

El alumno o docente consulta la información académica registrada de una asignatura seleccionada.

**Código fuente:** [Diagrama de actividades UC04](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu04.wsd)

![Diagrama de actividades - UC04: Consultar información de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu04.png)

### UC06: Consultar temario de asignatura

El alumno o docente consulta el archivo o enlace institucional del temario asociado a una asignatura.

**Código fuente:** [Diagrama de actividades UC06](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu06.wsd)

![Diagrama de actividades - UC06: Consultar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu06.png)

## Coordinador académico

### UC07: Registrar asignatura

El coordinador registra una nueva asignatura después de validar los datos requeridos y comprobar que su clave no esté duplicada.

**Código fuente:** [Diagrama de actividades UC07](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.wsd)

![Diagrama de actividades - UC07: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu07.png)

### UC08: Modificar asignatura

El coordinador modifica la información general de una asignatura existente conservando sus relaciones y antecedentes no modificados.

**Código fuente:** [Diagrama de actividades UC08](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.wsd)

![Diagrama de actividades - UC08: Modificar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu08.png)

### UC09: Activar o desactivar asignatura

El coordinador cambia el estado de una asignatura sin eliminar su información histórica.

**Código fuente:** [Diagrama de actividades UC09](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.wsd)

![Diagrama de actividades - UC09: Activar o desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu09.png)

### UC10: Definir datos académicos

El coordinador define y valida la carga y clasificación académica de una asignatura.

**Código fuente:** [Diagrama de actividades UC10](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.wsd)

![Diagrama de actividades - UC10: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu10.png)

### UC11: Definir seriación

El coordinador establece las relaciones de antecedente o consecuente entre asignaturas y el sistema valida su consistencia.

**Código fuente:** [Diagrama de actividades UC11](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.wsd)

![Diagrama de actividades - UC11: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu11.png)

### UC12: Gestionar plan de estudios y mapa curricular

El coordinador organiza las asignaturas dentro del plan de estudios y actualiza la estructura del mapa curricular.

**Código fuente:** [Diagrama de actividades UC12](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.wsd)

![Diagrama de actividades - UC12: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu12.png)

### UC13: Registrar temario de asignatura

El coordinador registra el archivo o enlace institucional del temario y lo asocia con la asignatura correspondiente.

**Código fuente:** [Diagrama de actividades UC13](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.wsd)

![Diagrama de actividades - UC13: Registrar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dac-cu13.png)
# Diagrama de secuencia

Interacciones por caso de uso; la numeración de los archivos heredados se normalizará sin alterar el identificador oficial.

### UC01: Consultar mapa curricular

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu01.wsd)

![Secuencia UC01: Consultar mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu01.png)

### UC02: Consultar avance curricular

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu02.wsd)

![Secuencia UC02: Consultar avance curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu02.png)

### UC03: Consultar asignaturas sugeridas

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu03.wsd)

![Secuencia UC03: Consultar asignaturas sugeridas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu03.png)

### UC04: Consultar información de asignatura

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu04.wsd)

![Secuencia UC04: Consultar información de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu04.png)

### UC05: Buscar y filtrar asignaturas

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu05.wsd)

![Secuencia UC05: Buscar y filtrar asignaturas](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu05.png)

### UC06: Consultar temario de asignatura

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu06.wsd)

![Secuencia UC06: Consultar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu06.png)

### UC07: Registrar asignatura

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu07.wsd)

![Secuencia UC07: Registrar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu07.png)

### UC08: Modificar asignatura

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu08.wsd)

![Secuencia UC08: Modificar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu08.png)

### UC09: Activar o desactivar asignatura

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu09.wsd)

![Secuencia UC09: Activar o desactivar asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu09.png)

### UC10: Definir datos académicos

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu10.wsd)

![Secuencia UC10: Definir datos académicos](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu10.png)

### UC11: Definir seriación

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu11.wsd)

![Secuencia UC11: Definir seriación](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu11.png)

### UC12: Gestionar plan de estudios y mapa curricular

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu12.wsd)

![Secuencia UC12: Gestionar plan de estudios y mapa curricular](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu12.png)

### UC13: Registrar temario de asignatura

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu13.wsd)

![Secuencia UC13: Registrar temario de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dse-cu13.png)

# Diagrama de estados

Representa los cambios de estado de los objetos principales del módulo. Se muestran los diagramas correspondientes a los objetos que poseen un ciclo de vida relevante.
El ciclo de vida persistente distingue los eventos de registro, desactivación y reactivación. La segunda versión heredada repetía el mismo modelo y se retira.

[Código fuente PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-des-asignatura.wsd)

![Estados de asignatura](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-des-asignatura.png)

# Diagrama de clases

**Modelo de dominio de M4 para integrar al diagrama general.** Una `Asignatura` identifica la materia del catálogo. `AsignaturaPlan` describe cómo se cursa esa materia dentro de un plan. Esta distinción permite compartir una materia entre programas, conservar una sola clave institucional y cambiar su ubicación en un plan sin afectar los demás.

[Código fuente del diagrama de clases de M4](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcl.wsd)

![Clases de M4 con atributos, relaciones y multiplicidades del catálogo y del plan](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-dcl.png)

# Modelo de clases y relaciones

El diagrama principal distingue `Asignatura`, que identifica la unidad institucional, de `AsignaturaPlan`, que describe su participación en un plan. El mapa curricular es una vista derivada del plan, los periodos y la seriación.

| Clase | Definición y responsabilidad | Datos administrados | UC |
|---|---|---|---|
| `ProgramaEducativo` | Oferta académica a la que pertenece un plan. | Clave y nombre. | 01, 12 |
| `PlanEstudios` | Versión aprobada de la estructura curricular. | Clave, estado y créditos requeridos. | 01, 02, 12 |
| `Asignatura` | Unidad institucional reusable entre planes. | Clave, nombre y estado. | 04, 07–09 |
| `AsignaturaPlan` | Incorporación y carga de una asignatura en un plan. | Periodo, horas, créditos y referencias a catálogos. | 01–05, 10–12 |
| `Seriacion` | Restricción dirigida entre dos incorporaciones del mismo plan. | Antecedente y consecuente. | 03, 11 |
| `Temario` | Recurso institucional asociado a una asignatura. | Tipo, referencia y vigencia. | 06, 13 |
| `EspacioAcademico` | Dependencia institucional donde puede impartirse una asignatura. | Identificador y nombre. | 04 |

| Origen | Destino | Tipo y multiplicidad | Justificación |
|---|---|---|---|
| `ProgramaEducativo` | `PlanEstudios` | Asociación 1 a 0..* | Un programa conserva versiones históricas de sus planes. |
| `PlanEstudios` | `AsignaturaPlan` | Composición 1 a 0..* | La incorporación solo tiene sentido dentro del plan. |
| `Asignatura` | `AsignaturaPlan` | Asociación 1 a 0..* | Una unidad puede figurar en varios planes. |
| `AsignaturaPlan` | `Seriacion` | Asociación 1 a 0..* en cada extremo | Requisitos dirigidos dentro del plan. |
| `Asignatura` | `Temario` | Asociación 1 a 0..* | Permite versiones y una referencia vigente. |
| `Asignatura` | `EspacioAcademico` | Asociación 0..* a 0..* | No representa aula ni grupo. |

| Clase | Operación | Propósito | Parámetros | Resultado |
|---|---|---|---|---|
| `PlanEstudios` | `obtenerMapaCurricular()` | Ordenar incorporaciones y seriaciones. | `idPlan` | Vista curricular. |
| `Asignatura` | `activar()` / `desactivar()` | Cambiar disponibilidad sin baja física. | `idAsignatura`, actor | Estado y registro de auditoría. |
| `AsignaturaPlan` | `obtenerPrerrequisitos()` | Resolver antecedentes del plan. | `idAsignaturaPlan` | Lista de incorporaciones. |
| `Seriacion` | `validarAciclica()` | Impedir ciclos. | Antecedente, consecuente | Booleano y error. |

Por ejemplo, Álgebra Lineal conserva una clave institucional en `Asignatura`, mientras su ubicación, créditos y carácter se fijan en `AsignaturaPlan` para ICO-F19. Una relación de seriación referencia las incorporaciones, no dos nombres libres.

# Diccionario de datos del modelo propuesto

Este es un **diseño lógico propuesto**, no un inventario de tablas ya implementadas. Entero significa entero positivo para identificadores; `Texto(n)` fija longitud máxima. Las claves foráneas no admiten valores ajenos a la entidad indicada. `NULL` se permite solo cuando se indica «No» en obligatorio.

| Entidad | Atributo | Definición | Tipo y longitud / dominio | Obligatorio | Predeterminado | Clave o restricción | Ejemplo válido |
|---|---|---|---|---|---|---|---|
| ProgramaEducativo | idPrograma | Identificador interno | Entero | Sí | Ninguno | PK | 1 |
| ProgramaEducativo | clave | Clave institucional | Texto(20) | Sí | Ninguno | Única | ICO |
| ProgramaEducativo | nombre | Nombre oficial | Texto(160) | Sí | Ninguno | No vacío | Ingeniería en Computación |
| PlanEstudios | idPlan | Identificador del plan | Entero | Sí | Ninguno | PK | 19 |
| PlanEstudios | idPrograma | Programa propietario | Entero | Sí | Ninguno | FK ProgramaEducativo | 1 |
| PlanEstudios | clave | Clave o versión del plan | Texto(30) | Sí | Ninguno | Única por programa | F19 |
| PlanEstudios | creditosRequeridos | Créditos para completar el plan | Entero | Sí | Ninguno | Mayor que 0; verificar fuente | 400 |
| PlanEstudios | estado | Vigencia administrativa | Texto(12): propuesto Borrador/Vigente/Cerrado | Sí | Borrador | Dominio por aprobar | Vigente |
| Asignatura | idAsignatura | Identificador interno | Entero | Sí | Ninguno | PK | 101 |
| Asignatura | clave | Clave institucional | Texto(30) | Sí | Ninguno | Única | UA-101 |
| Asignatura | nombre | Nombre oficial | Texto(160) | Sí | Ninguno | No vacío | Álgebra Lineal |
| Asignatura | estado | Disponibilidad | Texto(8): Activa/Inactiva | Sí | Activa | Enum EstadoAsignatura | Activa |
| AsignaturaPlan | idAsignaturaPlan | Identificador de incorporación | Entero | Sí | Ninguno | PK | 1001 |
| AsignaturaPlan | idPlan | Plan de la incorporación | Entero | Sí | Ninguno | FK PlanEstudios | 19 |
| AsignaturaPlan | idAsignatura | Unidad incorporada | Entero | Sí | Ninguno | FK Asignatura; única con idPlan | 101 |
| AsignaturaPlan | numeroPeriodo | Posición curricular | Entero | Sí | Ninguno | FK PeriodoCurricular del plan | 1 |
| AsignaturaPlan | horasTeoricas | Carga teórica | Entero | Sí | 0 | >=0 | 3 |
| AsignaturaPlan | horasPracticas | Carga práctica | Entero | Sí | 0 | >=0 | 2 |
| AsignaturaPlan | totalHoras | Suma calculada | Entero derivado | Sí | Calculado | horasTeoricas+horasPracticas | 5 |
| AsignaturaPlan | creditos | Créditos aprobados | Entero | Sí | Ninguno | >=0; fuente del plan | 8 |
| AsignaturaPlan | caracter | Obligatoriedad | Texto(12): Obligatoria/Optativa | Sí | Ninguno | Enum CaracterAsignatura | Obligatoria |
| AsignaturaPlan | idTipo | Forma académica | Entero | Sí | Ninguno | FK TipoUnidadAprendizaje | 1 |
| AsignaturaPlan | idArea | Área del plan | Entero | Sí | Ninguno | FK AreaCurricular | 1 |
| AsignaturaPlan | idNucleo | Núcleo del plan | Entero | Sí | Ninguno | FK NucleoFormacion | 1 |
| Seriacion | idSeriacion | Identificador de relación | Entero | Sí | Ninguno | PK | 1 |
| Seriacion | idAntecedente | Incorporación requisito | Entero | Sí | Ninguno | FK AsignaturaPlan | 1001 |
| Seriacion | idConsecuente | Incorporación dependiente | Entero | Sí | Ninguno | FK AsignaturaPlan; distinto de antecedente; pareja única; mismo plan; sin ciclos | 1002 |
| Temario | idTemario | Identificador de versión | Entero | Sí | Ninguno | PK | 1 |
| Temario | idAsignatura | Unidad documentada | Entero | Sí | Ninguno | FK Asignatura | 101 |
| Temario | tipoRecurso | Modo de referencia | Texto(7): Archivo/Enlace | Sí | Ninguno | Enum TipoRecursoTemario | Enlace |
| Temario | referencia | Ruta o URL institucional | Texto(2048) | Sí | Ninguno | Accesible y permitida | https://fi.uaemex.mx/ |
| Temario | vigente | Vigencia del recurso | Booleano | Sí | Verdadero | Máximo uno vigente por asignatura | Verdadero |
| EspacioAcademico | idEspacio | Identificador institucional | Entero | Sí | Ninguno | PK | 1 |
| EspacioAcademico | nombre | Nombre oficial | Texto(160) | Sí | Ninguno | Único por institución, sujeto a confirmación | Facultad de Ingeniería |
| AsignaturaEspacio | idAsignatura | Unidad disponible | Entero | Sí | Ninguno | FK Asignatura; PK compuesta | 101 |
| AsignaturaEspacio | idEspacio | Espacio asociado | Entero | Sí | Ninguno | FK EspacioAcademico; PK compuesta | 1 |
| AreaCurricular | idArea | Identificador | Entero | Sí | Ninguno | PK | 1 |
| AreaCurricular | idPlan | Plan que define el área | Entero | Sí | Ninguno | FK PlanEstudios | 19 |
| AreaCurricular | nombre | Nombre oficial | Texto(160) | Sí | Ninguno | Único por plan | Ciencias Sociales y Humanidades |
| TipoUnidadAprendizaje | idTipo | Identificador | Entero | Sí | Ninguno | PK | 1 |
| TipoUnidadAprendizaje | nombre | Nombre oficial | Texto(80) | Sí | Ninguno | Único | Curso |
| NucleoFormacion | idNucleo | Identificador | Entero | Sí | Ninguno | PK | 1 |
| NucleoFormacion | nombre | Nombre oficial | Texto(80) | Sí | Ninguno | Único | Básico |
| PeriodoCurricular | idPlan | Plan propietario | Entero | Sí | Ninguno | FK PlanEstudios; PK compuesta | 19 |
| PeriodoCurricular | numero | Ordinal | Entero | Sí | Ninguno | PK compuesta; >0; rango por plan | 1 |

`avanceCurricular` es una vista calculada con datos oficiales de Alumnos, Inscripciones y Calificaciones; no se guarda como atributo de M4. Su denominador es el total aplicable al plan del alumno y requiere una definición compartida de acreditación y equivalencias.

# Catálogos y valores permitidos

Un **catálogo administrable** contiene registros cuya vigencia depende de fuentes oficiales o del plan; una **enumeración** fija los estados permitidos por el diseño. El coordinador puede gestionar referencias curriculares únicamente dentro de un plan autorizado, pero la incorporación de valores institucionales exige respaldo documental y trazabilidad. Los códigos internos de este documento son propuestas, no claves oficiales de la UAEMéx.

**Carácter de asignatura.** Clasifica la obligatoriedad de `AsignaturaPlan` dentro del plan y afecta el cálculo de avance y la selección de optativas; no describe la asignatura institucional por sí sola. Se propone el dominio cerrado siguiente, sujeto a la versión aprobada del plan:

| Código interno | Valor | Definición | Condición | Estado |
|---|---|---|---|---|
| OBL | Obligatoria | Debe cubrirse conforme al plan. | Incorporación obligatoria. | Propuesto |
| OPT | Optativa | Se elige dentro de reglas de oferta y créditos del plan. | Incorporación optativa. | Propuesto |

**Núcleo de formación.** Agrupa la incorporación según la estructura curricular, permite reportar créditos por núcleo y depende de la versión del plan. La fuente institucional F19 muestra las tres denominaciones siguientes; su codificación es interna.

| Código interno | Valor | Definición | Condición | Estado |
|---|---|---|---|---|
| BAS | Básico | Fundamentos de formación. | Según plan aprobado. | Verificar asignación por UA |
| SUS | Sustantivo | Formación disciplinaria. | Según plan aprobado. | Verificar asignación por UA |
| INT | Integral | Integración y aplicación. | Según plan aprobado. | Verificar asignación por UA |

**Estado de asignatura.** Es un dominio persistente del catálogo; no equivale al estado de la materia para un alumno.

| Código interno | Valor | Definición | Condición | Estado |
|---|---|---|---|---|
| ACT | Activa | Habilitada para nuevas asociaciones. | Registro válido. | Propuesto |
| INA | Inactiva | Se conserva históricamente sin nuevas asociaciones. | Desactivación autorizada. | Propuesto |

**Estado del plan de estudios.** Dominio interno propuesto para controlar borradores, versiones aplicables y cierres históricos. Su adopción y transiciones requieren acuerdo de Coordinación; no se presenta como estado institucional ya confirmado.

| Código interno | Valor | Definición | Condición | Estado |
|---|---|---|---|---|
| BOR | Borrador | Versión en preparación. | No utilizable para trayectoria oficial. | Propuesto |
| VIG | Vigente | Versión aplicable según fecha y cohorte. | Aprobación registrada. | Propuesto |
| CER | Cerrado | Versión retenida históricamente. | Sin nuevas incorporaciones. | Propuesto |

**Tipo de recurso del temario.** Describe cómo se almacena o referencia el programa de estudios, sin cambiar su contenido académico.

| Código interno | Valor | Definición | Condición | Estado |
|---|---|---|---|---|
| ARC | Archivo | Documento institucional almacenado. | Validar formato, acceso y versión. | Propuesto |
| ENL | Enlace | URL institucional. | Validar origen y disponibilidad. | Propuesto |

**Catálogos administrables y datos pendientes.** La lista de tipos de unidad de aprendizaje (por ejemplo curso, taller, curso-taller) y de áreas curriculares no se declara completa: los programas de estudios disponibles solo permiten comprobar valores de unidades concretas. `TipoUnidadAprendizaje` y `AreaCurricular` son entidades referenciadas, nunca texto libre. `AreaCurricular` y `PeriodoCurricular` pertenecen a `PlanEstudios`; el catálogo de espacios académicos se administra institucionalmente, no por M4. Para ICO-F19, la página de periodos consultada presenta primero a noveno, mientras el mapa mostrado en SICDE llega a décimo. **No se fija un rango cerrado hasta conciliar ambas fuentes oficiales.** Tampoco se precargan créditos, áreas, tipos o espacios no verificados para todos los periodos. La carga inicial requiere el mapa y los programas oficiales de todas las unidades.

El estado de una materia **respecto al alumno** se obtiene de Inscripciones y Calificaciones: no inscrita, inscrita, acreditada o no acreditada son categorías de trayectoria para acordar con esos equipos, no estados persistentes de `Asignatura`. La formación común se deriva de la presencia de una misma `Asignatura` en varios planes. La seriación es una relación dirigida; programa educativo y espacio académico son entidades, no valores de texto.

**Periodos y unidades publicadas para ICO-F19.** La página institucional de periodos enumera nueve periodos y 64 títulos. Estos títulos sirven para cotejar la carga inicial; la página no publica en la misma tabla clave, créditos, área, tipo ni carácter, por lo que no completan por sí solos esos catálogos.

| Periodo curricular publicado | Unidades de aprendizaje listadas por la Facultad |
|---|---|
| 1 | Física; Álgebra superior; Programación I; Geometría analítica; Cálculo I; El ingeniero y su entorno socioeconómico. |
| 2 | Epistemología; Ecuaciones diferenciales; Álgebra lineal; Programación II; Química; Cálculo II; Inglés 5. |
| 3 | Comunicación y relaciones humanas; Probabilidad y estadística; Matemáticas discretas; Paradigmas de programación I; Bases de datos I; Cálculo III; Inglés 6. |
| 4 | Arquitectura de computadoras; Métodos estadísticos; Métodos numéricos; Paradigmas de programación II; Bases de datos II; Electromagnetismo; Inglés 7. |
| 5 | Circuitos eléctricos y electrónicos; Transmision de datos; Investigación de operaciones; Ingeniería de software I; Ensambladores; Inteligencia artificial; Inglés 8. |
| 6 | Sistemas analógicos; Protocolos de comunicación de datos; Administración de recursos informáticos; Ingeniería de software II; Compiladores; Procesamiento de imágenes digitales. |
| 7 | Sistemas digitales; Arquitectura de redes; Administración de proyectos informáticos; Ciencia de los datos; Sistemas operativos; Robótica; Graficación computacional. |
| 8 | Análisis y diseño de redes; Sistemas embebidos; Seguridad de la información; Gestión de proyectos de investigación; Tecnologías computacionales I; Reconocimiento de patrones; Ética profesional y sustentabilidad; Visión artificial. |
| 9 | Proyecto integralde comunicación de datos; Proyecto integral de ingeniería de software; Tecnologías computacionales II; Gestión de redes; Computing in industry; Interacción hombre-máquina; Tecnologías emergentes; Tópicos de tecnologías de datos; Sistemas interactivos. |

Los códigos internos de `PeriodoCurricular` serían los ordinales 1–9 para esta fuente, activos solo después de confirmar la versión de plan y la posible presencia de un décimo periodo. No se infiere de esta lista que todas las materias sean obligatorias o que el catálogo institucional de unidades esté completo.
**Fuente e imagen del modelo de catálogos:** [PlantUML](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-catalogos.wsd) · [PNG](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-catalogos.png)

![Catálogos de M4](../architecture/diagrams/nivel-1-modulos/n1-m4-asignaturas-catalogos.png)

# Integración y homologación de conceptos

| Concepto | Denominación homologada | Sinónimos | Definición | Responsable | Observación |
|---|---|---|---|---|---|
| Unidad académica | Asignatura | Materia, unidad de aprendizaje | Unidad del catálogo institucional. | M4 | `AsignaturaPlan` conserva sus datos por plan. |
| Personal docente | Profesor | Docente | Rol que consulta información y temarios. | M3 | Igualar identificador con modelo de Profesores. |
| Gestión curricular | Coordinador académico | Coordinador de carrera | Rol con ámbito de programas asignados. | M1 / M4 | Confirmar denominación y asignaciones de rol. |
| Posición del plan | Periodo curricular | Semestre del mapa | Ordinal dentro del plan. | M4 | Diferente del ciclo escolar. |
| Ciclo de impartición | Periodo escolar | Ciclo | Intervalo con fechas y oferta. | M10 | No es atributo de AsignaturaPlan. |
| Oferta académica | Programa educativo | Carrera | Programa que agrupa planes. | M4 | Denominación institucional. |
| Estructura curricular | Plan de estudios | Plan | Versión aprobada de reglas y unidades. | M4 | El mapa es su representación. |
| Unidad impartida | Grupo | Sección | Oferta de una asignatura durante un periodo. | Aulas/Grupos | No se duplica en M4. |
| Lugar institucional | Espacio académico | Facultad, centro | Dependencia donde puede impartirse. | Catálogo institucional | Aula es un recinto asignable distinto. |
| Documento académico | Temario | Programa de estudios | Recurso oficial con objetivos y contenidos. | M4 | Validar nomenclatura institucional. |

| Módulo externo | Clase o servicio | Intercambio | Dirección | Finalidad y acuerdo pendiente |
|---|---|---|---|---|
| Inicio de sesión | Identidad y roles | Usuario, rol, ámbito autorizado. | M1 → M4 | Validación backend por operación. |
| Alumnos | Alumno, plan vigente | Identificador y plan. | Alumnos → M4 | UC02–03 solo del titular. |
| Inscripciones | Inscripción, grupo | Materias inscritas y periodo escolar. | Inscripciones → M4; M4 → Inscripciones catálogo | Excluir inscripciones vigentes de sugerencias. |
| Calificaciones | Acta, acreditación | Resultado oficial por alumno y UA. | Calificaciones → M4 | Acordar regla de equivalencias y acreditación. |
| Profesores / Aulas | Profesor, grupo, aula | Oferta y disponibilidad. | M4 → oferta | No asignar aulas desde M4. |
| Calendario de exámenes | ReferenciaAsignatura | Identificador de UA. | M4 → Calendario | M4 propone entero y Calendario usa UUID: acordar tipo antes de integrar. |
| Periodos escolares | PeriodoEscolar | Fechas de un ciclo. | M10 → M4 | No confundir con PeriodoCurricular. |

Los identificadores de M4 en este documento son tipos **propuestos**. La discrepancia `idAsignatura` entero/UUID queda abierta para resolución entre equipos. El diagrama general de clases conserva el alias `Materia` junto al nombre `Asignatura` e incorpora `PlanEstudios` y `AsignaturaPlan`. Los tipos y multiplicidades definitivos requieren acuerdo entre equipos.

# Glosario y Abreviaturas

| Término | Definición |
|---|---|
| **Asignatura / Materia / U.A.** | Unidad de aprendizaje que forma parte del plan de estudios de un programa educativo. |
| **Programa educativo** | Carrera o programa académico al que pertenece un plan de estudios. |
| **Plan de estudios** | Estructura académica que define y organiza las unidades de aprendizaje de un programa educativo. |
| **Mapa curricular** | Representación de las asignaturas que integran un plan de estudios y su organización por periodos. |
| **Seriación** | Relación académica que establece una secuencia entre determinadas unidades de aprendizaje. |
| **Carga académica** | Conjunto de horas y créditos asociados a una unidad de aprendizaje. |
| **Carácter** | Clasificación de una asignatura, por ejemplo obligatoria u optativa. |
| **Tipo** | Forma académica de una unidad de aprendizaje, por ejemplo curso, taller o curso-taller. |
| **Área curricular** | Área académica o disciplinaria a la que pertenece una asignatura. |
| **Núcleo de formación** | Clasificación de una unidad de aprendizaje dentro de los núcleos básico, sustantivo o integral. |
| **Periodo curricular** | Posición dentro del plan de estudios, por ejemplo séptimo. Es diferente del periodo escolar, que identifica un ciclo de impartición. |
| **Temario / Programa de estudios** | Documento institucional que contiene la identificación, objetivos, contenidos y organización de una unidad de aprendizaje. |
| **Avance curricular** | Progreso del alumno dentro de su plan de estudios de acuerdo con el estado de sus asignaturas. |
| **Asignatura sugerida** | Materia que puede recomendarse al alumno para un periodo posterior de acuerdo con su situación académica y el plan de estudios. |
| **RF** | Requerimiento funcional. |
| **RNF** | Requerimiento no funcional. |
| **UC** | Caso de uso (*Use Case*). |
| **UML** | Lenguaje Unificado de Modelado (*Unified Modeling Language*). |

# Requerimientos No funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| **RNF01** | Usabilidad | La información de las asignaturas y del mapa curricular deberá presentarse de forma clara y comprensible para los usuarios. |
| **RNF02** | Rendimiento | Las consultas, búsquedas y filtros de asignaturas deberán responder en un tiempo adecuado bajo condiciones normales de uso. |
| **RNF03** | Seguridad | El sistema deberá restringir las funciones de modificación del catálogo y del plan de estudios a usuarios autorizados. |
| **RNF04** | Integridad | El sistema deberá conservar la consistencia de la información académica al modificar asignaturas, seriaciones o el plan de estudios. |
| **RNF05** | Disponibilidad | La información de las asignaturas deberá estar disponible para consulta durante los periodos en que los usuarios requieran acceder al sistema. |
| **RNF06** | Mantenibilidad | La estructura del módulo deberá permitir actualizar asignaturas, planes de estudio y temarios sin afectar innecesariamente otros módulos. |


# Referencias y pendientes institucionales

- [Periodos de Ingeniería en Computación F19, Facultad de Ingeniería UAEMéx](https://fi.uaemex.mx/portal/coordinacion/ICO/periodos_ICO_F19.php).
- [Mapa curricular de Ingeniería en Computación, Facultad de Ingeniería UAEMéx](https://fi.uaemex.mx/portal/coordinacion/ICO/mapaCurricular_ICO_F3.php). La URL F3 no acredita por sí sola los valores de F19.
- [Formato universal y acuerdos de diagramas](../architecture/diagrams/FORMATO_UNIVERSAL.md).
- Pendiente: obtener una fuente institucional exhaustiva y vigente de tipos, áreas, espacios, créditos, carácter y periodos de todas las unidades ICO-F19; acordar las discrepancias de identificadores y roles con los otros equipos. No se presentan muestras parciales como catálogos completos.
