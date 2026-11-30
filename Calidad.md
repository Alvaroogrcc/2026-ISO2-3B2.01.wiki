## Calidad

Usamos **ISO/IEC 25010:2011**. Las características críticas son **seguridad**,
**adecuación funcional** y **eficiencia de desempeño**. Si el enunciado pide la
versión 2023, añadimos *Flexibilidad* y ya está.

| Característica | Subcaracterística | Requisito | Cómo se comprueba |
| --- | --- | --- | --- |
| Adecuación funcional | Completitud | 100 % de CU cerrados con tests en verde | JUnit + checklist |
| Eficiencia | Tiempo de respuesta | p95 < 2 s con 10.000 registros | Prueba cronometrada |
| Compatibilidad | Interoperabilidad | 100 % de contratos SSO/HCE/RIS-PACS validados con stubs | Tests de contrato |
| Usabilidad | Aprendibilidad | 5 usuarios, ≤ 3 min y ≥ 80 % de éxito | Prueba con usuarios |
| Fiabilidad | Tolerancia a fallos | 99,5 % de peticiones OK en 8 h; recuperación ≤ 5 min | Carga y caos |
| Seguridad | Confidencialidad | 100 % de endpoints clínicos con rol; 0 accesos indebidos en 20 casos | Tests de permisos |
| Mantenibilidad | Modificabilidad | Cobertura ≥ 80 % en prioritarios y ≥ 60 % en el resto; complejidad ≤ 10 | JaCoCo + revisión |
| Portabilidad | Adaptabilidad | Windows, Linux y macOS con Java 21 en ≤ 30 min | Checklist |

## Qué exigimos antes de mergear

- Cobertura ≥ 80 % en CU prioritarios y ≥ 60 % en el resto.
- Complejidad ciclomática ≤ 10.
- Duplicación < 3 %.
- Linter y formateador sin avisos.
- CI en verde.
- Sin secretos ni dependencias vulnerables.
- Permisos por rol y auditoría de datos clínicos.

## Cómo vamos

Medido el 30/11/2026 sobre `205780e`:

| Métrica | Servidor | Cliente |
| --- | --- | --- |
| Tests | 255 | 130 |
| Fallos | 0 | 0 |
| Cobertura de líneas | 84,6 % | 46,5 % |

Total: **385 tests, 0 fallos**.

## Lo que falta

El servidor cumple. El cliente se queda en 46,5 % porque las vistas Swing
apenas se prueban. Para cerrarlo:

1. Sacar la lógica de las vistas a controladores testeables.
2. Añadir tests de CU-02, CU-05, CU-07, CU-10, CU-15 y CU-19.
3. Poner el 60 % como gate en la CI antes de cerrar It3.

## Cómo lo controlamos

Cada PR pasa CI, revisión y estos umbrales. Si un CU rompe un contrato o baja la
cobertura, se refactoriza antes de mergear.
