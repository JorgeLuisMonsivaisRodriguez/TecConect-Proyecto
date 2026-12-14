# TecConnect — Libros

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 14 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** El préstamo de libros en ventanilla de Biblioteca requiere comprobar identidad, estatus, adeudos y disponibilidad; hacerlo con registros manuales puede provocar esperas, errores y falta de trazabilidad para estudiantes y personal autorizado.
- **Objetivo:** Documentar una propuesta que ordene el préstamo mediante lectura de credencial QR, validación en el SII, confirmación por matrícula y registro con folio consultable.
- **Alcance:** Incluye requisitos, prototipo, modelos de análisis y diseño, pruebas diseñadas y cierre de calidad. No incluye una aplicación programada ni la validación técnica definitiva del acceso al SII.
- **Logros del proyecto (puntos fuertes):** Se definieron requisitos y un prototipo del recorrido de préstamo en U3, y se modelaron casos de uso, dominio, clases y secuencia en U4; ambas evidencias se consultan desde la sección 3.

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| Ángel David Pérez Sánchez | No pertenecía al equipo | Análisis | Calidad y documentación | Documentación y desarrollo | Análisis y QA |
| Alfonso Herrera Díaz | Desarrollo | Documentación | Análisis | QA | Desarrollo |
| Jorge Luis Monsivais Rodríguez | Calidad y documentación | Coordinación y desarrollo | Coordinación y desarrollo | Coordinación y análisis | Documentación |
| Alexis Rubio Galván | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo | Integrante | Coordinación |
| Jonathan Alfredo Rodríguez Ramírez | Coordinación | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo |
| Gilberto Juárez Hernández | Análisis | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo |

**Cambios de integrantes o proyecto:** En U1 el equipo estaba integrado por Jonathan Alfredo Rodríguez Ramírez, Gilberto Juárez Hernández, Jorge Luis Monsivais Rodríguez y Alfonso Herrera Díaz. Desde U2 continuaron Ángel David Pérez Sánchez, Alfonso Herrera Díaz y Jorge Luis Monsivais Rodríguez. Alexis Rubio Galván se integró en U4, el 3 de diciembre de 2026.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Se definieron problema, propuesta, metodología y organización inicial del equipo. | [Evidencias U1](docs/U1) |
| U2 | Se documentó el modelo de negocio y los procesos AS-IS y TO-BE. | [Evidencias U2](docs/U2) |
| U3 | Se redactaron requisitos y se construyó el prototipo del recorrido de préstamo. | [Evidencias U3](docs/U3) |
| U4 | Se elaboraron los modelos de casos de uso, dominio, clases y secuencia. | [Informe U4](docs/U4/U4-E01_TecConnect_ModeloAnalisis_.pdf) |
| U5 | Se evaluó la calidad de la propuesta y se documentó el cierre del proyecto. | [Informe U5](docs/U5/U5-E01_TecConnect_CalidadYCierre.pdf) |

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | No disponible |
| U3: prototipo o wireframes | [Abrir diseño](docs/U3/prototipo) |
| U4: casos de uso, dominio, clases y secuencia del proyecto | [Abrir editables](docs/U4/modelos) |
| Acuerdos de trabajo | [Abrir acuerdos](gestion/acuerdos) |
| Bitácoras por unidad | [Abrir bitácoras](gestion/bitacoras) |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del informe U5.

## 5. Seguimiento y colaboración

- **Trello:** [Tablero del proyecto](https://trello.com/b/EZI199d4).
- **Rama de integración U5:** U5-INTEGRACION.
- **PR personal de regularización de Ángel David Pérez Sánchez:** [PR #12](https://github.com/JorgeLuisMonsivaisRodriguez/TecConect-Proyecto/pull/12) y [PR #20](https://github.com/JorgeLuisMonsivaisRodriguez/TecConect-Proyecto/pull/20).
- **PR de Jorge Luis Monsivais Rodríguez:** [PR #13](https://github.com/JorgeLuisMonsivaisRodriguez/TecConect-Proyecto/pull/13).
- **PR general hacia main:** [PR #22](https://github.com/JorgeLuisMonsivaisRodriguez/TecConect-Proyecto/pull/22).

## 6. Revisión cruzada y continuidad

- **Proyecto que revisamos:** XALTIL.
- **Proyecto que nos revisó:** TecConect — Equipos TIC.
- **Observaciones y decisiones:** consultar el apartado E del [informe U5](docs/U5/U5-E01_TecConnect_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el apartado F del mismo informe.
- **Siguiente paso prioritario:** Validar con TI y Biblioteca el acceso al SII y los permisos de RNF-01, porque esa comprobación determina si la propuesta puede pasar del análisis a una implementación viable.
