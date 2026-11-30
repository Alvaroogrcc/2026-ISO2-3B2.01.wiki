## Plan de gestión de la calidad

Este apartado recoge el plan de calidad del proyecto, las características de
**ISO/IEC 25010** que se consideran críticas, sus subcaracterísticas y los
requisitos comprobables que se usan como criterio de aceptación. Se aplica el
enfoque *quality by design*: la calidad se define antes de implementar y se mide
durante todo el desarrollo.

## Norma de referencia

- Se adopta **ISO/IEC 25010:2011** como marco de calidad del producto, que es la
  que ya se venía usando en la planificación y en los requisitos no funcionales.
- **Justificación:** el enunciado pide identificar y justificar las
  características relevantes, no una versión concreta. La edición de 2011 cubre
  las 8 características que el proyecto necesita. La edición de 2023 añade
  **Flexibilidad** como novena característica; si el enunciado exige la versión
  más reciente, se añadirá esa fila sin cambiar el resto del plan.
- Las características marcadas como **críticas** son **seguridad**,
  **adecuación funcional** y **eficiencia de desempeño**, por tratarse de un
  sistema sanitario con datos clínicos, permisos por rol y consultas de agenda.

## Características, subcaracterísticas y requisitos comprobables

Cada fila define **una** subcaracterística representativa y un requisito con un
número verificable. Los identificadores `RNF-*` enlazan con la tabla de
requisitos no funcionales de la página
[Requisitos y casos de uso](Requisitos-y-casos-de-uso).

| Característica | Subcaracterística | Requisito comprobable | Verificación |
| --- | --- | --- | --- |
| **Adecuación funcional** (crítica) | Completitud funcional | **RNF-FUN-01:** el 100 % de los casos de uso cerrados tiene criterios de aceptación y pruebas JUnit en verde; 0 CU prioritarios sin probar | JUnit + lista de comprobación por issue |
| **Eficiencia de desempeño** (crítica) | Comportamiento temporal | **RNF-EF-01:** las consultas de agenda, citas y listas de espera responden con **p95 < 2 s** con 10.000 registros | Prueba cronometrada |
| **Compatibilidad** | Interoperabilidad | **RNF-PRO-01:** el 100 % de los intercambios con SSO, HCE, admisión y RIS/PACS se validan contra su contrato mediante stubs; 0 campos incompatibles | Pruebas de contrato con dobles |
| **Usabilidad** | Aprendibilidad | 5 usuarios nuevos completan «consultar y gestionar una cita» en **≤ 3 min** sin ayuda, con **≥ 80 %** de éxito | Prueba con usuarios |
| **Fiabilidad** | Tolerancia a fallos | **99,5 %** de peticiones correctas en una prueba de 8 h; recuperación **≤ 5 min** tras una caída simulada | Prueba de carga y de caos |
| **Seguridad** (crítica) | Confidencialidad | **RNF-SEG-01:** el 100 % de los endpoints con datos clínicos exige autenticación y rol; **0 accesos no autorizados** en 20 casos de prueba | Pruebas de seguridad y de permisos |
| **Mantenibilidad** | Modificabilidad | **RNF-PRO-03:** cobertura **≥ 80 %** de líneas en CU prioritarios y **≥ 60 %** en el resto; complejidad ciclomática **≤ 10** por método; un CU afecta a **≤ 2** módulos | JaCoCo + revisión de código |
| **Portabilidad** | Adaptabilidad | Arranque en Windows, Linux y macOS con Java 21 en **≤ 30 min**, con **0 pasos manuales no documentados** | Lista de comprobación de instalación |

### Subcaracterísticas secundarias y por qué no son críticas

| Característica | Subcaracterística descartada | Motivo |
| --- | --- | --- |
| Adecuación funcional | Corrección funcional | Se cubre con la completitud funcional y las pruebas de aceptación |
| Eficiencia de desempeño | Utilización de recursos | El sistema es cliente-servidor de escritorio; no hay restricción de hardware |
| Compatibilidad | Coexistencia | No se comparte entorno con otras aplicaciones en el alcance actual |
| Usabilidad | Accesibilidad | Se valorará en la iteración de cierre; no hay requisito formal todavía |
| Fiabilidad | Disponibilidad | Se mide en la prueba de 8 h; no hay SLA del hospital en el enunciado |
| Seguridad | Integridad | Se apoya en auditoría y permisos, ya cubiertos por confidencialidad |
| Mantenibilidad | Testabilidad | Se garantiza con las pruebas automáticas del requisito de modificabilidad |
| Portabilidad | Instalabilidad | Se cubre con adaptabilidad y el manual de instalación |

## Umbrales de calidad (*quality gates*)

Se aplican a cada caso de uso antes de fusionar su pull request:

- Cobertura **≥ 80 %** en CU prioritarios y **≥ 60 %** en el resto.
- Complejidad ciclomática **≤ 10** por método.
- Duplicación **< 3 %**.
- Linter y formateador **sin avisos**.
- CI en verde (cliente, servidor y Javadoc).
- Sin secretos ni dependencias con vulnerabilidades altas o críticas.
- Control de acceso por rol aplicado y accesos a datos clínicos auditados.

## Evidencia actual

Medición del **30/11/2026** sobre el commit `205780e` de `develop`:

| Métrica | Servidor | Cliente |
| --- | --- | --- |
| Pruebas ejecutadas | 255 | 130 |
| Fallos | 0 | 0 |
| Cobertura de instrucciones | 82,0 % | 41,6 % |
| Cobertura de ramas | 86,1 % | 46,5 % |
| Cobertura de líneas | **84,6 %** | **46,5 %** |

Total del proyecto: **385 pruebas, 0 fallos** (`mvn -B verify`).

## Brecha detectada y plan de mejora

- El **servidor cumple** el umbral de cobertura (84,6 % de líneas).
- El **cliente no cumple** el umbral del 60 % (46,5 % de líneas). Las vistas
  Swing son la parte con menor cobertura porque dependen de la interfaz gráfica.
- **Plan de mejora:**
  1. Extraer la lógica de presentación de las vistas Swing a controladores
     testeables, dejando en la vista solo el montaje de componentes.
  2. Añadir pruebas de controlador y de DTO para CU-02, CU-05, CU-07, CU-10,
     CU-15 y CU-19, que son los que más han crecido en la iteración 2.
  3. Revisar la cobertura por paquete con JaCoCo y fijar el umbral del 60 % como
     *quality gate* en la CI antes del cierre de la iteración 3.
- Esta brecha se declara de forma explícita: no se sube el umbral ni se excluyen
  paquetes del informe para aparentar cumplimiento.

## Control y mejora continua

- **Control:** cada pull request pasa por CI, revisión de otra persona y
  comprobación de los umbrales anteriores.
- **Refactoring:** se aplica como parte del mantenimiento de la calidad cuando un
  caso de uso rompe un contrato, supera la complejidad o reduce la cobertura.
- **Trazabilidad:** las decisiones de calidad se registran en `DECISIONS.md` y los
  resultados de cada ejecución se reflejan en la sección de evidencia de esta
  página.
