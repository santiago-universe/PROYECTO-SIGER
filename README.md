## Proyecto SIGER - Grupo 7

## Integrantes

- Julian Estiven Diaz Beltran
- Frankind Santiago Lopez Forero
- Heber Santiago Jainover Cepeda Rocha

### Servicio Nacional de Aprendizaje (SENA) | Regional Boyacá – Centro Minero

**Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (ADSO)  
**Competencia:** `220501093` - Evaluar requisitos de la solución de software de acuerdo con metodologías de análisis y estándares.  
**Resultado de Aprendizaje (RAP):** `RAP 02` - Modelar las funciones del software de acuerdo con el informe de requisitos técnicos.

---

## 1. Resumen del proyecto

El proyecto **SIGER (Sistema de Gestión Integral)** consiste en el desarrollo de una solución tecnológica para la Institución Educativa Técnica de Firavitoba, ubicada en el municipio de Firavitoba, Boyacá.

Actualmente, algunos procesos académicos y administrativos de la institución se realizan mediante procedimientos manuales y herramientas independientes, como hojas de cálculo. Esta situación puede generar desorganización de la información, duplicidad de datos, demoras en las actividades y dificultades para consultar y controlar los procesos institucionales.

SIGER busca centralizar y facilitar la gestión de la información institucional mediante una plataforma que permita administrar estudiantes, matrículas, asistencia, biblioteca, restaurante escolar (PAE), comunicación con padres de familia y generación de reportes.

El propósito de este repositorio es organizar la documentación del proyecto y relacionar los Requisitos Funcionales (RF), definidos en la Especificación de Requisitos de Software (ERS), con sus respectivos casos de uso y diagramas UML. De esta manera, se busca mantener la trazabilidad entre las necesidades de la institución y las funciones que ofrecerá el sistema.

### Alcance de la primera versión

- Registro, consulta y actualización de usuarios y roles.
- Gestión de la información de los estudiantes.
- Administración de los procesos de matrícula.
- Registro y consulta de asistencia de los estudiantes.
- Gestión de préstamos y devoluciones de libros en la biblioteca.
- Administración de la información del restaurante escolar (PAE).
- Gestión de la información de contacto de padres de familia y acudientes.
- Envío y consulta de comunicaciones institucionales, de acuerdo con los permisos disponibles.
- Generación y consulta de reportes institucionales.
- Control de acceso según los roles y permisos asignados.

### Funcionalidades fuera del alcance

Para la primera versión no se contempla el desarrollo de una aplicación móvil independiente ni la integración con plataformas externas que no estén definidas en los requisitos del proyecto. Estas funcionalidades podrán evaluarse para versiones futuras.

---

## 2. Estructura del repositorio

La siguiente estructura es una propuesta para organizar los documentos, plantillas y diagramas del proyecto SIGER. Puede ajustarse de acuerdo con las carpetas reales creadas por el equipo.

```text
SIGER/
├── docs/
│   ├── ERS_SIGER_IEEE830.pdf
│   ├── Formato_Plantilla_Casos_de_Uso_UML_SENA.pdf
│   ├── Ejemplos_Casos_de_Uso.pdf
│   └── diagramas/
│       ├── casos_de_uso/
│       ├── actividades/
│       ├── secuencia/
│       └── clases/
├── casos_de_uso/
│   ├── MOD-00_usuarios_roles/
│   ├── MOD-01_gestion_estudiantes/
│   ├── MOD-02_matriculas/
│   ├── MOD-03_asistencia/
│   ├── MOD-04_biblioteca/
│   ├── MOD-05_restaurante_escolar/
│   ├── MOD-06_comunicacion/
│   └── MOD-07_reportes/
├── templates/
│   ├── plantilla_caso_de_uso.md
│   └── plantilla_caso_de_uso.docx
└── README.md
```

---

## 3. Actores del sistema

Los actores representan a las personas o sistemas externos que interactúan directamente con SIGER. Sus permisos y funciones deben corresponder con los requisitos definidos para el proyecto.

| Actor                             | Descripción                                                                                                                     | Módulos principales                                          |
| :-------------------------------- | :------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------- |
| Administrador                     | Usuario responsable de administrar el sistema, gestionar usuarios, asignar roles y configurar permisos.                         | Usuarios y roles, configuración y demás módulos autorizados. |
| Rector o directivo                | Consulta información institucional y reportes para apoyar la gestión educativa.                                                 | Reportes, estudiantes y asistencia, según permisos.          |
| Secretario(a)                     | Registra y actualiza la información de los estudiantes y gestiona los procesos de matrícula.                                    | Gestión de estudiantes y matrículas.                         |
| Coordinador                       | Realiza seguimiento a la asistencia y consulta información relacionada con los procesos institucionales.                        | Asistencia y reportes.                                       |
| Docente                           | Registra y consulta la asistencia de los estudiantes que tiene asignados.                                                       | Asistencia.                                                  |
| Encargado de biblioteca           | Administra la información de los libros, los préstamos y las devoluciones.                                                      | Biblioteca.                                                  |
| Encargado del restaurante escolar | Gestiona la información de los beneficiarios y el control del servicio de alimentación escolar.                                 | Restaurante escolar (PAE).                                   |
| Padre de familia o acudiente      | Recibe comunicaciones relacionadas con el estudiante y consulta la información que el sistema tenga habilitada para este actor. | Comunicación.                                                |
| Estudiante                        | Beneficiario de los procesos institucionales y de los servicios gestionados mediante SIGER.                                     | Consulta de información, según permisos definidos.           |

### Reglas para el modelado de actores

- A la izquierda del diagrama se ubica normalmente el actor principal, que inicia la interacción.
- A la derecha se pueden ubicar los actores secundarios o sistemas externos que apoyan el proceso.
- Un botón, formulario, pantalla o módulo interno no representa un actor.
- Cada actor debe relacionarse únicamente con las funciones que puede realizar según sus permisos.

---

## 4. Módulos, requisitos y casos de uso

Cada caso de uso debe estar relacionado, como mínimo, con un Requisito Funcional (RF) de la ERS de SIGER. Los códigos y rangos de la siguiente tabla son una propuesta de organización; deben verificarse y ajustarse para que coincidan exactamente con la matriz de requisitos funcionales aprobada para el proyecto.

| Módulo                        | Prefijo de RF | Requisitos funcionales propuestos | Casos de uso                                                                                                                                                  |
| :---------------------------- | :------------ | :-------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| MOD-00 Usuarios y roles       | RF-US         | RF-US-01 a RF-US-06               | Registrar usuario, iniciar sesión, administrar usuarios, asignar roles, gestionar permisos y desactivar usuario.                                              |
| MOD-01 Gestión de estudiantes | RF-EST        | RF-EST-01 a RF-EST-06             | Registrar estudiante, actualizar información, consultar estudiante, buscar estudiante, importar información y administrar registros.                          |
| MOD-02 Matrículas             | RF-MAT        | RF-MAT-01 a RF-MAT-06             | Registrar matrícula, actualizar matrícula, consultar matrículas, validar información, gestionar estados y generar listados de matriculados.                   |
| MOD-03 Asistencia             | RF-ASI        | RF-ASI-01 a RF-ASI-06             | Registrar asistencia, consultar asistencia, actualizar registros, identificar inasistencias, generar informes y consultar historiales.                        |
| MOD-04 Biblioteca             | RF-BIB        | RF-BIB-01 a RF-BIB-06             | Registrar libro, consultar libros, registrar préstamo, registrar devolución, consultar historial y gestionar inventario bibliográfico.                        |
| MOD-05 Restaurante escolar    | RF-PAE        | RF-PAE-01 a RF-PAE-06             | Registrar beneficiarios, consultar beneficiarios, administrar información del PAE, registrar entrega del servicio, actualizar información y generar reportes. |
| MOD-06 Comunicación           | RF-COM        | RF-COM-01 a RF-COM-05             | Registrar acudiente, consultar datos de contacto, enviar comunicados, notificar novedades y consultar historial de comunicaciones.                            |
| MOD-07 Reportes               | RF-REP        | RF-REP-01 a RF-REP-06             | Generar reportes, consultar reportes, exportar información, generar listados, consultar estadísticas y filtrar información.                                   |

---

## 5. Instrucciones paso a paso para aprendices

Para documentar correctamente cada caso de uso del proyecto SIGER, se debe seguir este flujo de trabajo:

```text
[1. Identificar RF] -> [2. Modelar diagrama UML] -> [3. Exportar imagen/SVG] -> [4. Diligenciar especificación] -> [5. Control de versiones]
```

### Paso 1. Identificación y alcance

- Revisar la matriz de requisitos funcionales de la ERS de SIGER.
- Seleccionar el requisito funcional que corresponde al proceso que se va a modelar.
- Identificar el objetivo que busca cumplir el actor al interactuar con el sistema.
- Definir qué actividades hacen parte del caso de uso y cuáles quedan por fuera de su alcance.

### Paso 2. Construcción del diagrama UML

Se pueden utilizar herramientas CASE como:

- [Draw.io](https://app.diagrams.net/)
- [StarUML](https://staruml.io/)
- [PlantUML](https://plantuml.com/)
- Astah o Enterprise Architect.

#### Reglas de modelado UML

- **Límite del sistema (Boundary):** debe encerrar los casos de uso que pertenecen al módulo correspondiente.
- **Actores:** representan a las personas o sistemas externos que interactúan con SIGER.
- **Relación `<<include>>`:** representa una funcionalidad obligatoria que se ejecuta como parte de otro caso de uso. La flecha discontinua apunta al caso de uso incluido.
- **Relación `<<extend>>`:** representa una funcionalidad opcional o condicional que amplía un caso de uso. La flecha discontinua apunta al caso de uso base.

Ejemplo: el caso de uso **Registrar préstamo** puede incluir **Consultar disponibilidad del libro**, cuando esta validación sea obligatoria según los requisitos del sistema.

### Paso 3. Exportación del diagrama

- Exportar los diagramas en formato PNG o SVG.
- Guardar cada archivo en la carpeta correspondiente dentro de `docs/diagramas/casos_de_uso/`.
- Utilizar nombres claros que permitan identificar el módulo y el caso de uso.

### Paso 4. Diligenciamiento de la ficha técnica

- Utilizar la plantilla ubicada en `templates/plantilla_caso_de_uso.md`.
- Completar todos los campos con información clara, técnica y verificable.
- Relacionar el caso de uso con el requisito funcional correspondiente.
- Describir tanto el flujo normal como los flujos alternativos o excepciones.

### Paso 5. Control de versiones

Cuando se utilice Git, se recomienda realizar commits que indiquen claramente el módulo y el cambio realizado.

Ejemplo:

```bash
git add .
git commit -m "docs(MOD-04): agrega CU Registrar prestamo"
```

---

## 6. Plantilla de especificación de casos de uso

La siguiente tabla sirve como formato base para documentar cada caso de uso. Se debe copiar y completar con la información correspondiente a cada funcionalidad de SIGER.

| Campo                               | Detalle / especificación                                                                                                                 |
| :---------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre del caso de uso**          | Verbo en infinitivo + objeto. Ejemplo: Registrar estudiante.                                                                             |
| **Código**                          | `CU-XX - Nombre_del_caso_de_uso`                                                                                                         |
| **Versión**                         | 1.0 (Borrador / Revisión / Aprobado).                                                                                                    |
| **Fecha de creación**               | DD/MM/AAAA.                                                                                                                              |
| **Autor(es)**                       | Nombres y apellidos de los aprendices responsables.                                                                                      |
| **Requisito(s) asociado(s)**        | Código RF y descripción exacta del requisito funcional según la ERS de SIGER.                                                            |
| **Descripción**                     | Resumen del objetivo y resultado del caso de uso.                                                                                        |
| **Actor(es)**                       | **Principal:** actor que inicia la acción. **Secundarios:** sistemas o servicios externos de apoyo, si existen.                          |
| **Precondiciones**                  | Estados o condiciones necesarias antes de ejecutar el caso de uso, por ejemplo, tener una sesión activa y los permisos correspondientes. |
| **Flujo normal (principal)**        | Describir en orden las acciones del actor y las respuestas del sistema.                                                                  |
| **Flujo alternativo / excepciones** | Describir situaciones como datos incompletos, registros duplicados, información no encontrada, errores de conexión o falta de permisos.  |
| **Postcondiciones**                 | Estado en el que queda la información del sistema después de finalizar el caso de uso.                                                   |
| **Prioridad**                       | Alta / Media / Baja.                                                                                                                     |
| **Reglas de negocio (RN)**          | Reglas institucionales relacionadas con el caso de uso.                                                                                  |
| **Observaciones**                   | Dependencias técnicas, conexión a internet o servicios externos necesarios.                                                              |

---

## 7. Ejemplo orientador: Registrar estudiante

| Campo                               | Detalle / especificación                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| :---------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Nombre del caso de uso**          | Registrar estudiante.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Código**                          | `CU-EST-01` (MOD-01).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Versión**                         | 1.0.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **Fecha de creación**               | 10/12/2026.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Autor(es)**                       | Aprendiz responsable del caso de uso.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Requisito(s) asociado(s)**        | `RF-EST-01` - El sistema debe permitir registrar estudiantes con sus datos personales y académicos. Este código y su descripción deben verificarse con la ERS definitiva.                                                                                                                                                                                                                                                                                                                                            |
| **Descripción**                     | Permite al secretario(a) registrar la información de un estudiante en SIGER para mantener actualizada la base de datos institucional.                                                                                                                                                                                                                                                                                                                                                                                |
| **Actor(es)**                       | **Principal:** Secretario(a).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Precondiciones**                  | El usuario debe haber iniciado sesión y contar con permisos para acceder al módulo de gestión de estudiantes. También debe disponer de la información necesaria para realizar el registro.                                                                                                                                                                                                                                                                                                                           |
| **Flujo normal**                    | 1. El secretario(a) ingresa al módulo de gestión de estudiantes.<br>2. Selecciona la opción Registrar estudiante.<br>3. El sistema muestra el formulario de registro.<br>4. El secretario(a) ingresa los datos personales y académicos solicitados.<br>5. El sistema valida que los campos obligatorios estén completos.<br>6. El sistema verifica que el estudiante no se encuentre registrado previamente.<br>7. El sistema guarda la información.<br>8. El sistema muestra un mensaje de confirmación.            |
| **Flujo alternativo / excepciones** | **A1 - Datos incompletos o inválidos:** el sistema identifica los campos que deben corregirse, informa al usuario y no guarda el registro hasta que la información sea válida.<br><br>**A2 - Estudiante ya registrado:** el sistema informa que existe un registro con los mismos datos de identificación y evita crear un duplicado.<br><br>**A3 - Error de conexión:** el sistema informa que no fue posible confirmar el registro. La información no debe mostrarse como guardada si la operación no se completó. |
| **Postcondiciones**                 | El estudiante queda registrado en la base de datos institucional y disponible para los procesos correspondientes, siempre que el registro haya finalizado correctamente.                                                                                                                                                                                                                                                                                                                                             |
| **Prioridad**                       | Alta.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Reglas de negocio (RN)**          | RN-01: cada estudiante debe contar con un registro único dentro del sistema.                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Observaciones**                   | El caso de uso pertenece al módulo de gestión de estudiantes y requiere conexión con la base de datos.                                                                                                                                                                                                                                                                                                                                                                                                               |

---

## 8. Reglas del negocio

Las siguientes reglas representan condiciones generales que deben tenerse en cuenta al modelar y desarrollar los módulos de SIGER. Deben validarse con las necesidades y procedimientos de la institución.

| Código    | Regla                                                                                                                                              |
| :-------- | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RN-01** | Cada estudiante debe contar con un registro único en el sistema para evitar la duplicidad de información.                                          |
| **RN-02** | Solamente los usuarios autorizados pueden registrar, modificar o actualizar la información de los estudiantes.                                     |
| **RN-03** | Los procesos de matrícula deben contar con la información requerida del estudiante para completar el registro.                                     |
| **RN-04** | Los docentes solamente pueden registrar y consultar la asistencia de los estudiantes que tienen asignados, de acuerdo con sus permisos.            |
| **RN-05** | Cada registro de asistencia debe estar asociado a un estudiante y a una fecha determinada.                                                         |
| **RN-06** | Los préstamos de biblioteca deben quedar asociados al estudiante que recibe el libro.                                                              |
| **RN-07** | No se debe registrar la devolución de un libro que no tenga un préstamo activo.                                                                    |
| **RN-08** | Los beneficiarios del restaurante escolar deben estar registrados en el sistema para facilitar su control.                                         |
| **RN-09** | La información institucional solamente puede ser consultada o modificada por usuarios que tengan los permisos correspondientes.                    |
| **RN-10** | Los reportes deben generarse utilizando información registrada en los diferentes módulos de SIGER.                                                 |
| **RN-11** | Las comunicaciones dirigidas a padres de familia o acudientes deben utilizar los datos de contacto registrados y disponibles en el sistema.        |
| **RN-12** | El sistema debe conservar los registros históricos de asistencia, matrículas, préstamos y demás procesos para facilitar su consulta y seguimiento. |

---

## 9. Requisitos no funcionales relevantes para los casos de uso

| Categoría                       | Requisito clave                                                                                                                                 |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Rendimiento**                 | Las consultas de información deben responder en menos de 3 segundos en condiciones normales de funcionamiento.                                  |
| **Seguridad**                   | El sistema debe utilizar autenticación mediante usuario y contraseña, controlar los permisos por roles y proteger la información institucional. |
| **Fiabilidad y disponibilidad** | El sistema debe conservar la información registrada y contar con mecanismos de copias de seguridad para prevenir pérdidas de datos.             |
| **Usabilidad**                  | La plataforma debe contar con una interfaz sencilla, organizada y comprensible para los diferentes integrantes de la comunidad educativa.       |
| **Portabilidad**                | El sistema debe funcionar en navegadores como Google Chrome y Microsoft Edge.                                                                   |
| **Mantenibilidad**              | El sistema debe permitir realizar actualizaciones y correcciones sin afectar innecesariamente los módulos existentes.                           |
| **Integridad**                  | La información debe mantenerse organizada, consistente y relacionada correctamente entre los diferentes módulos.                                |

Los valores específicos de rendimiento, disponibilidad, recuperación y seguridad deben coincidir con los definidos en la ERS aprobada. Si todavía no se han establecido, deben tratarse como propuestas pendientes de validación.

---

## 10. Criterios de evaluación y buenas prácticas

| Aspecto                         | Criterio de aceptación                                                                                                                                          |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Consistencia**                | Los nombres de los casos de uso deben iniciar con un verbo en infinitivo, por ejemplo: Registrar, Consultar, Modificar, Actualizar o Generar.                   |
| **Trazabilidad**                | Todo caso de uso debe estar relacionado, como mínimo, con un Requisito Funcional (RF) de la ERS de SIGER.                                                       |
| **Completitud de flujos**       | El flujo normal debe describir claramente las acciones del actor y las respuestas del sistema.                                                                  |
| **Manejo de errores**           | Los flujos alternativos deben contemplar fallos de validación, registros duplicados, información no encontrada, errores de conexión y denegaciones de permisos. |
| **Claridad de actores**         | No se deben confundir los actores con componentes internos del software, como botones, formularios o pantallas.                                                 |
| **Coherencia con el diagrama**  | Las relaciones `<<include>>` y `<<extend>>` deben corresponder con las especificaciones de los casos de uso.                                                    |
| **Organización**                | Los diagramas y las fichas técnicas deben guardarse en las carpetas correspondientes del repositorio.                                                           |
| **Calidad de la documentación** | La información debe ser clara, verificable y coherente con los procesos de la Institución Educativa Técnica de Firavitoba.                                      |

---

## 11. Equipo de trabajo y créditos

**Proyecto:** Sistema de Gestión Integral (SIGER).

**Cliente:** Institución Educativa Técnica de Firavitoba.

**Ubicación:** Firavitoba, Boyacá, Colombia.

**Población beneficiaria:**

- Estudiantes.
- Docentes.
- Directivos.
- Personal administrativo.
- Padres de familia y acudientes.

**Aprendices desarrolladores (SENA ADSO):**

- Julian Estiven Diaz Beltran.
- Frankind Santiago Lopez Forero.
- Heber Santiago Jainover Cepeda Rocha.

**Centro:** SENA Centro Minero – Regional Boyacá (Sogamoso, Colombia).

**Coordinación:** Área de Teleinformática, Sistemas y Software (ADSO).

**Documento base:** Especificación de Requisitos de Software (ERS) del proyecto SIGER, basada en IEEE 830.

**Vigencia:** Año 2026.

---

**SIGER - Sistema de Gestión Integral**

Solución tecnológica orientada a mejorar la organización, el control y la gestión de los procesos académicos y administrativos de la Institución Educativa Técnica de Firavitoba.
