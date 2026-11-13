## Actores

| Actor | Descripción |
| --- | --- |
| Paciente | Usuario que accede al sistema para gestionar sus citas, recibir notificaciones, consultar su historial y acceder a la información de sus pruebas y seguimiento. |
| Médico | Profesional sanitario que prescribe pruebas diagnósticas, programa seguimientos, consulta agendas, realiza informes y accede a imágenes clínicas y estadísticas. |
| Personal Administrativo / Admisión | Usuario responsable de la admisión y gestión de datos de pacientes, asignación y reprogramación de citas, organización de agendas diarias y control de listas de espera. |
| Administrador del Sistema | Usuario encargado de la configuración global de la plataforma (parámetros, protocolos, horarios), gestión de roles, permisos, auditoría de accesos y supervisión general. |
| SSO Corporativo | Sistema externo de autenticación centralizada que valida la identidad de los usuarios y gestiona el inicio de sesión único en la plataforma. |
| Historia Clínica Electrónica (HCE) | Sistema externo hospitalario con el que se intercambia información clínica del paciente (antecedentes, solicitudes e informes) mediante estándares sanitarios (HL7/FHIR). |
| Sistema de Gestión de Pacientes y Admisión | Sistema externo central que sincroniza los datos demográficos, altas, bajas e información administrativa de los pacientes del centro o servicio de salud. |
| Plataforma RIS/PACS | Sistema externo especializado de radiología y archivo/comunicación de imágenes médicas que almacena y sirve los estudios e imágenes diagnósticas en estándar DICOM. |

## Requisitos funcionales (RF)

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RF-01 | El sistema debe permitir al paciente consultar y gestionar sus citas programadas (confirmar asistencia, solicitar cambio o cancelar). | Prioritaria|
| RF-02 | El sistema debe enviar al paciente notificaciones y recordatorios automáticos sobre citas, preparación previa a pruebas y disponibilidad de nuevos informes. | Alta* |
| RF-03 | El sistema debe permitir al paciente consultar su historial de pruebas diagnósticas realizadas. | Media |
| RF-04 | El sistema debe permitir al paciente reportar incidencias del servicio y responder encuestas de satisfacción. | Baja |
| RF-05 | El sistema debe permitir al paciente consultar información y recomendaciones sobre sus pruebas de seguimiento y revisiones periódicas programadas. | Alta |
| RF-06 | El sistema debe permitir al médico prescribir pruebas diagnósticas especificando indicación clínica, justificación y nivel de prioridad (urgente, preferente, ordinaria). | Prioritaria |
| RF-07 | El sistema debe permitir al médico programar pruebas de seguimiento periódicas, generando automáticamente la necesidad de citas futuras. | Alta* |
| RF-08 | El sistema debe permitir al médico consultar el estado de tramitación de sus solicitudes y la disponibilidad de agendas de realización. | Media* |
| RF-09 | El sistema debe permitir al médico crear, editar y consultar informes clínicos, así como acceder a las imágenes médicas asociadas a sus pacientes. | Prioritaria |
| RF-10 | El sistema debe permitir al médico registrar la realización efectiva de la prueba y documentar cualquier incidencia durante el procedimiento. | Alta |
| RF-11 | El sistema debe permitir al médico consultar estadísticas sobre sus solicitudes (tiempos de espera, uso de recursos y adherencia del paciente al seguimiento). | Baja |
| RF-12 | El sistema debe permitir al personal administrativo gestionar el ciclo de vida de los pacientes en el sistema (alta, modificación y baja). | Prioritaria |
| RF-13 | El sistema debe permitir al personal administrativo gestionar citas (asignación, reprogramación y cancelación) a partir de las pruebas solicitadas por los médicos. | Prioritaria|
| RF-14 | El sistema debe permitir al personal administrativo configurar y gestionar las agendas de los médicos para cada día. | Media* |
| RF-15 | El sistema debe permitir al personal administrativo gestionar listas de espera, prioridades y asignación de huecos de agenda. | Alta |
| RF-16 | El sistema debe permitir al personal administrativo generar informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones. | Baja |
| RF-17 | El sistema debe permitir al administrador configurar parámetros maestros (tipos de prueba, protocolos, horarios, políticas de citación y prioridades). | Prioritaria |
| RF-18 | El sistema debe permitir al administrador gestionar usuarios, roles y permisos de acceso. | Prioritaria |
| RF-19 | El sistema debe registrar pistas de auditoría de actividades y de accesos a datos clínicos. | Alta* |
| RF-20 | El sistema debe integrarse con otros sistemas hospitalarios (SSO, HCE, admisión y RIS/PACS). | Media |
| RF-21 | El sistema debe permitir al administrador generar estadísticas globales y reportes consolidados de uso del sistema. | Baja |

| ID | Descripción | Prioridad | CDU asociado | Actor principal |
| --- | --- | --- | --- | --- |
| RF-01 | El sistema debe permitir al paciente consultar y gestionar sus citas programadas (confirmar asistencia, solicitar cambio o cancelar). | Prioritaria | CU-01 · Consultar y gestionar citas | Paciente |
| RF-02 | El sistema debe enviar al paciente notificaciones y recordatorios automáticos sobre citas, preparación previa a pruebas y disponibilidad de nuevos informes. | Alta* | CU-02 · Notificaciones y recordatorios | Paciente |
| RF-03 | El sistema debe permitir al paciente consultar su historial de pruebas diagnósticas realizadas. | Media | CU-03 · Historial de pruebas diagnósticas | Paciente |
| RF-04 | El sistema debe permitir al paciente reportar incidencias del servicio y responder encuestas de satisfacción. | Baja | CU-04 · Incidencias y encuestas de satisfacción | Paciente |
| RF-05 | El sistema debe permitir al paciente consultar información y recomendaciones sobre sus pruebas de seguimiento y revisiones periódicas programadas. | Alta | CU-05 · Información de seguimiento y revisiones | Paciente |
| RF-06 | El sistema debe permitir al médico prescribir pruebas diagnósticas especificando indicación clínica, justificación y nivel de prioridad (urgente, preferente, ordinaria). | Prioritaria | CU-06 · Prescribir pruebas diagnósticas | Médico |
| RF-07 | El sistema debe permitir al médico programar pruebas de seguimiento periódicas, generando automáticamente la necesidad de citas futuras. | Alta* | CU-07 · Programar pruebas de seguimiento | Médico |
| RF-08 | El sistema debe permitir al médico consultar el estado de tramitación de sus solicitudes y la disponibilidad de agendas de realización. | Media* | CU-08 · Consultar estado de solicitudes y agendas | Médico |
| RF-09 | El sistema debe permitir al médico crear, editar y consultar informes clínicos, así como acceder a las imágenes médicas asociadas a sus pacientes. | Prioritaria | CU-09 · Informes clínicos e imágenes médicas | Médico |
| RF-10 | El sistema debe permitir al médico registrar la realización efectiva de la prueba y documentar cualquier incidencia durante el procedimiento. | Alta | CU-10 · Registrar realización de la prueba | Médico |
| RF-11 | El sistema debe permitir al médico consultar estadísticas sobre sus solicitudes (tiempos de espera, uso de recursos y adherencia del paciente al seguimiento). | Baja | CU-11 · Estadísticas del médico | Médico |
| RF-12 | El sistema debe permitir al personal administrativo gestionar el ciclo de vida de los pacientes en el sistema (alta, modificación y baja). | Prioritaria | CU-12 · Gestionar pacientes | Administrativo |
| RF-13 | El sistema debe permitir al personal administrativo gestionar citas (asignación, reprogramación y cancelación) a partir de las pruebas solicitadas por los médicos. | Prioritaria | CU-13 · Gestionar citas | Administrativo |
| RF-14 | El sistema debe permitir al personal administrativo configurar y gestionar las agendas de los médicos para cada día. | Media* | CU-14 · Configurar agendas médicas | Administrativo |
| RF-15 | El sistema debe permitir al personal administrativo gestionar listas de espera, prioridades y asignación de huecos de agenda. | Alta | CU-15 · Gestionar listas de espera | Administrativo |
| RF-16 | El sistema debe permitir al personal administrativo generar informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones. | Baja | CU-16 · Informes operativos | Administrativo |
| RF-17 | El sistema debe permitir al administrador configurar parámetros maestros (tipos de prueba, protocolos, horarios, políticas de citación y prioridades). | Prioritaria | CU-17 · Configurar parámetros maestros | Administrador del sistema |
| RF-18 | El sistema debe permitir al administrador gestionar usuarios, roles y permisos de acceso. | Prioritaria | CU-18 · Gestionar usuarios, roles y permisos | Administrador del sistema |
| RF-19 | El sistema debe registrar pistas de auditoría de actividades y de accesos a datos clínicos. | Alta* | CU-19 · Auditoría de actividades y accesos | Administrador del sistema |
| RF-20 | El sistema debe integrarse con otros sistemas hospitalarios (SSO, HCE, admisión y RIS/PACS). | Media | CU-20 · Integración con sistemas hospitalarios | Administrador del sistema |
| RF-21 | El sistema debe permitir al administrador generar estadísticas globales y reportes consolidados de uso del sistema. | Baja | CU-21 · Estadísticas globales y reportes | Administrador del sistema |

## Requisitos no funcionales (RNF)

| ID | Tipo | Requisito / Restricción | Descripción | Característica ISO 25010 |
|---|---|---|---|---|
| RNF-PRO-01 | Producto | Interoperabilidad | El sistema deberá permitir una integración fácil y progresiva con los sistemas corporativos existentes, incluyendo SSO, HCE, gestión de pacientes, admisión y RIS/PACS, mediante estándares como DICOM, HL7 y FHIR. | Compatibilidad |
| RNF-PRO-02 | Producto | Multiplataforma | El sistema deberá disponer de una arquitectura cliente-servidor que permita el acceso desde diferentes plataformas: escritorio (Windows, Linux y Mac), dispositivos móviles (Android, iOS y iPadOS) y navegador web. Los visores de imágenes deberán ser compatibles con DICOM. | Portabilidad y compatibilidad |
| RNF-PRO-03 | Producto | Modularidad | Los módulos del sistema deberán presentar una alta cohesión y un bajo acoplamiento, aplicando los principios SOLID, la programación orientada a interfaces y el patrón arquitectónico MVC. | Mantenibilidad |
| RNF-PRO-04 | Producto | Desarrollo modular | El desarrollo deberá organizarse en componentes independientes, implementando un componente por iteración. Cada componente se gestionará como un módulo Maven dentro de un proyecto multimódulo. | Mantenibilidad |
| RNF-PRO-05 | Producto | Versionado | Las versiones de los componentes deberán gestionarse mediante el estándar Semantic Versioning (SemVer). | Mantenibilidad |
| RNF-PRO-06 | Producto | Guardarraíles arquitectónicos | La arquitectura deberá establecer reglas, límites y contratos explícitos que eviten decisiones arquitectónicas implícitas o arbitrarias por parte de los agentes de IA. | Mantenibilidad |
| RP-01 | Proceso | Tecnologías de desarrollo | Se establece Java como tecnología preferente, utilizando Eclipse o Visual Studio Code como entorno de desarrollo y Visual Paradigm para el modelado. Los agentes y modelos de lenguaje son de libre elección. | — |
| RP-02 | Proceso | Control de versiones | Se deberá utilizar Git Flow. No se permitirán commits directamente sobre la rama `main` y será obligatorio utilizar Pull Requests. | — |
| RP-03 | Proceso | Trazabilidad | Cada compromiso derivado de una reunión deberá generar un issue utilizando la plantilla establecida. Se registrarán las horas de trabajo con y sin asistencia de agentes. | — |
| RP-04 | Proceso | Gestión del proyecto | Se deberá mantener un tablero Kanban, una Wiki y coherencia entre la planificación, los issues y los commits. | — |
| RP-05 | Proceso | Documentación | Las suposiciones razonadas deberán quedar documentadas en la memoria, la Wiki y el archivo `DECISIONS.md`. También se deberán mantener los archivos `PLAN.md` y `CONTEXT.md`. | — |
| RP-06 | Proceso | Simplicidad arquitectónica | Se deberá evitar la sobreingeniería y la introducción de deuda técnica innecesaria durante el desarrollo. | — |
| RP-07 | Proceso | Supervisión humana | Las decisiones finales y la responsabilidad sobre el desarrollo recaerán en el equipo, que deberá revisar y auditar el trabajo realizado por los agentes de IA. | — |
| RP-08 | Proceso | Calidad del software | Se deberán identificar y derivar requisitos funcionales y no funcionales siguiendo ISO/IEC 25010, aplicando el enfoque Quality by Design y considerando el refactoring como parte del mantenimiento de la calidad. | — |

> RP: Restricción de proyecto
