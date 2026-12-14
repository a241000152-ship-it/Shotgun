# Rocket Launcher

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Docente:** Prof. Ruth Aivi Chávez Rodríguez  
**Institución:** Instituto Tecnológico Superior de San Pedro de las Colonias (TecNM) — Grupo ISC 5A  
**Equipo:** C6 – Shotgun  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 10 de diciembre de 2026.

---

## 1. Contexto del proyecto

* **Problema:** Exclusión tecnológica provocada por la obsolescencia prematura de software en teléfonos inteligentes Android antiguos, los cuales conservan su funcionalidad física pero no soportan aplicaciones modernas por exigencias de nivel de API, memoria RAM (equipos de 1 GB o menos), almacenamiento interno y procesador.
* **Objetivo:** Definir los requisitos, arquitectura de flujo y modelos de análisis necesarios para que **Rocket Launcher** consulte versiones disponibles de una aplicación, compare sus requisitos técnicos frente a las capacidades reales del dispositivo Android antiguo, aplique optimización esencial (eliminando animaciones y procesos secundarios pesados), verifique la integridad del paquete candidato, facilite su instalación con acceso directo en escritorio y registre el resultado funcional de forma trazable.
* **Alcance:** Incluye el proceso prioritario TO-BE (consulta de compatibilidad previa, validación de recursos, verificación de integridad, optimización esencial, instalación con acceso directo y bitácora de pruebas) tanto en línea como mediante tarjeta microSD. Quedan fuera la personalización secundaria (temas claro/oscuro o cambio de idioma de RF-06) y la ejecución física definitiva de pruebas sobre hardware real.
* **Logros del proyecto (puntos fuertes):**
  1. Trazabilidad completa desde el flujo mejorado TO-BE de 9 pasos y los requisitos verificables (`RF-01` a `RF-04`, `RNF-01`) hasta los cuatro modelos UML conectados y el prototipo visual de 13 pantallas (`docs/U3/` y `docs/U4/U4-E01_RocketLauncher_ModeloAnalisis.pdf`).
  2. Auditoría de calidad y diseño de casos de prueba verificables (`CP-01` a `CP-05`) que bloquean descargas incompatibles o paquetes alterados antes de instalar (`docs/U5/U5-E01_RocketLauncher_CalidadYCierre.pdf`).

---

## 2. Integrantes y roles por unidad

**Cambios de integrantes o proyecto:** Sin cambios de integrantes ni de proyecto; el equipo C6 – Shotgun mantuvo sus seis integrantes durante todo el semestre, consolidando la coordinación formal de integración y cierre en Sergio Garza Favela en U4 y U5.

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sergio Garza Favela | Análisis | Análisis | Desarrollo | Coordinador | Coordinador |
| Gustavo Elías de la Cruz Castillo | Análisis | Análisis | Análisis | Análisis 1 | Análisis 1 |
| Juan Pablo García Padilla | Análisis | Análisis | Análisis | Análisis 2 | Análisis 2 |
| Gustavo Ángel García Estrada | Desarrollo | Desarrollo | Desarrollo | Desarrollo | Desarrollo |
| Jesús Antonio Montoya Alvarado | Calidad (QA) | Calidad (QA) | Calidad (QA) | Calidad (QA) | Calidad (QA) |
| Luiggi Vizcarra Salazar | Documentación | Documentación | Documentación | Documentación | Documentación |

---

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
| :--- | :--- | :--- |
| **U1** | Planteamiento del problema, propuesta inicial, acta, metodología y análisis individuales del proyecto Rocket Launcher. | [Evidencias U1](docs/U1/) |
| **U2** | Modelo de negocio y procesos AS-IS / TO-BE de 9 pasos con compuertas de validación técnica de hardware e integridad. | [Evidencias U2](docs/U2/) |
| **U3** | Especificación de requisitos funcionales y no funcionales (`RF-01` a `RF-04`, `RNF-01`) y prototipo visual de 13 pantallas. | [Evidencias U3](docs/U3/) |
| **U4** | Modelo de análisis integrado (Casos de Uso, Dominio, Clases de Diseño y Secuencia) y escenarios individuales por rol. | [Informe U4](docs/U4/U4-E01_RocketLauncher_ModeloAnalisis.pdf) |
| **U5** | Auditoría de calidad, pruebas diseñadas no ejecutadas, revisión cruzada, pendientes de continuidad y cierre de equipo. | [Informe U5](docs/U5/U5-E01_RocketLauncher_CalidadYCierre.pdf) |

---

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
| :--- | :--- |
| **U2:** Procesos AS-IS y TO-BE | [Abrir editables](docs/U2/) |
| **U3:** Prototipo o wireframes | [Abrir diseño](docs/U3/prototipos/) |
| **U4:** Casos de uso, dominio, clases y secuencia del proyecto | [Abrir editables](docs/U4/modelos/) |

**Pruebas:** Diseñadas, no ejecutadas; consultar el **Apartado B** del informe [U5-E01_RocketLauncher_CalidadYCierre.pdf](docs/U5/U5-E01_RocketLauncher_CalidadYCierre.pdf).

---

## 5. Seguimiento y colaboración

* **Trello:** [Tablero del proyecto](https://trello.com/) *(sustituir por la URL exacta del tablero del equipo)*
* **Actividad principal de U5:** [Cierre, homologación de evidencias e integración final en main](https://trello.com/) *(sustituir por la URL de la tarjeta de cierre)* — Se homologaron los entregables de U1 a U5, se diseñaron las pruebas de aceptación y se integró el informe de calidad y cierre.
* **PR individuales U5:**
  * [Sergio Garza Favela](../../pulls)
  * [Gustavo Elías de la Cruz Castillo](../../pulls)
  * [Juan Pablo García Padilla](../../pulls)
  * [Gustavo Ángel García Estrada](../../pulls)
  * [Jesús Antonio Montoya Alvarado](../../pulls)
  * [Luiggi Vizcarra Salazar](../../pulls)
* **Rama de integración U5:** [u5-integracion](../../tree/u5-integracion) *(ajustar al nombre real de la rama de integración si difiere)*
* **PR general hacia `main`:** [Consultar PR del repositorio](../../pulls)

---

## 6. Revisión cruzada y continuidad

* **Proyecto que revisamos:** Equipo asignado en revisión cruzada de clase *(colocar nombre exacto del equipo revisado)*.
* **Proyecto que nos revisó:** Equipo asignado en revisión cruzada de clase *(colocar nombre exacto o «No se recibió revisión»)*.
* **Observaciones y decisiones:** Consultar el **Apartado E** del informe [U5-E01_RocketLauncher_CalidadYCierre.pdf](docs/U5/U5-E01_RocketLauncher_CalidadYCierre.pdf).
* **Pendientes de continuidad:** Consultar el **Apartado F** del mismo informe [U5-E01_RocketLauncher_CalidadYCierre.pdf](docs/U5/U5-E01_RocketLauncher_CalidadYCierre.pdf).
* **Siguiente paso prioritario:** Realizar el inventario físico de teléfonos Android antiguos y medir experimentalmente el ahorro efectivo de memoria RAM tras recortar animaciones y procesos secundarios en equipos con ≤ 1 GB de RAM, ya que este umbral técnico condiciona directamente las reglas de autorización de descarga (`RF-01`, `RF-03`) y la estabilidad de ejecución (`RNF-01`).