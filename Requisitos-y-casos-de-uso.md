# Requisitos y casos de uso

RF, actores, casos de uso y diagramas.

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

## Requisitos no funcionales (RNF)

| ID | Descripción | Prioridad |
| --- | --- | --- |
| RNF-01 |  |  |

## Casos de uso

| ID | Nombre | Actor | Descripción | Tiempo |
| --- | --- | --- | --- | --- |
| UC-01 |  |  |  |  |

## Diagramas

<!-- Añadir diagramas de casos de uso -->
