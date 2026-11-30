Enlace a nuestro [DECISIONS.md](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/blob/develop/DECISIONS.md).

> Última actualización: 30/11/2026.

## Registro de decisiones

Todas las decisiones se documentan en el archivo [`DECISIONS.md`](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/blob/develop/DECISIONS.md) del repositorio. Aquí se resume el índice:

| ID | Título | Fecha | Estado |
| --- | --- | --- | --- |
| D-001 | Reunión 1: toma de decisiones | 11/10/2026 | Aceptada |
| D-002 | Asignación de esfuerzo y casos de uso | 08/11/2026 | Aceptada |
| D-003 | Iteración 0: módulos, interfaces y comunicación cliente-servidor | 20/11/2026 | Aceptada |
| D-004 | Versionado de módulos y releases | 30/11/2026 | Aceptada |
| D-005 | Etiqueta v.0.1.1 y proceso de release | 30/11/2026 | Aceptada |

### Resumen

- **D-001 · Reunión 1: toma de decisiones (11/10/2026):** se fijan las herramientas de desarrollo y diseño (VS Code, Visual Paradigm, OpenCode y GitHub Copilot), las reuniones semanales los miércoles a las 10:00 y los roles iniciales del equipo.
- **D-002 · Asignación de esfuerzo y casos de uso (08/11/2026):** 960 horas totales repartidas por prioridad; los 21 casos de uso se dividen en dos equipos de 480 horas (≈160 horas por persona) y los títulos de las issues se normalizan con el formato `CU-XX – Nombre (módulo vX.Y.Z) [Xh]`.
- **D-003 · Iteración 0: módulos, interfaces y comunicación cliente-servidor (20/11/2026):** dos módulos Maven (`servidor` y `cliente`), programación orientada a interfaces en las tres capas, contratos transversales de auditoría y seguridad/SSO, y comunicación cliente-servidor mediante `ApiClient` y DTOs sobre una futura API REST.
- **D-004 · Versionado de módulos y releases (30/11/2026):** Semantic Versioning, +1 versión MINOR por cada caso de uso en ambos módulos y sin `-SNAPSHOT`; se define el plan de versiones hasta `v1.0.0` (`1.21.0` en los módulos).
- **D-005 · Etiqueta v.0.1.1 y proceso de release (30/11/2026):** la etiqueta `v.0.1.1` se conserva como registro histórico y no se considera la release de la iteración 2; a partir de ahora las releases se preparan en `release/X.Y.Z` y se integran en `main` mediante pull request, con el nombre `vX.Y.Z`.

## Plantilla de decisión

```
## D-XXX · Título

Fecha: dd/mm/aaaa · It. X · Acta N

### 1. Contexto
...

### 2. Decisión
...

### 3. Consecuencias
...
```
