## Costes

| Concepto | Importe | Notas |
| --- | --- | --- |
| Agente (OpenCode + Copilot) | 0 € ~60€ | Ya disponible |
| Visual Paradigm | 15$/mes/persona ~90€ | Licencias |

## Fechas clave

| Hito | Fecha |
| --- | --- |
| 1-Planificación completa | 13/11/2026 |
| 3-Entrega final | 15/12/2026 |

## Planificación por iteración

| Iteración | Casos de uso | Inicio | Fin previsto | Fin real | Versión del módulo | Release |
| --- | --- | --- | --- | --- | --- | --- |
| **It1** | CU-01, CU-06, CU-09, CU-12, CU-13, CU-17, CU-18 | 09/11/2026 | 20/11/2026 | 21/11/2026 | `1.7.0` (padre `0.1.0`) | [v0.1.0](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v0.1.0) (tag 23/11/2026) · [v.0.1.1](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v.0.1.1) |
**It2** | CU-02, CU-05, CU-07, CU-10, CU-15, CU-19 | 23/11/2026 | 27/11/2026 | 30/11/2026 | `1.13.0` (padre `0.2.0`) | [v0.2.0](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v0.2.0) publicada (PR #79) |
| **It3** | CU-03, CU-04, CU-08, CU-11, CU-14, CU-16, CU-20, CU-21 | 30/11/2026 | 04/12/2026 | 07/12/2026 | `1.21.0` (padre `0.3.0`) | [v0.3.0](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v0.3.0) (07/12/2026) |
| **ItN** | Cierre, integración y despliegue | 07/12/2026 | 09/12/2026 | 13/12/2026 | `1.22.0` (padre `1.0.0`) | [v1.0.0](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v1.0.0) prevista |Plan·DeepSeek V4.1 Flash 1017OpenCode Go·low

- **It0** no aparece porque no tiene casos de uso; se cerró con la decisión D-003 el 20/11/2026.
- El **08/12/2026** es festivo; por eso ItN ocupa el 07 y el 09/12/2026.
- El fin real de It1 es el **21/11/2026** (cierre de código); el tag `v0.1.0` se publicó el **23/11/2026**.
- It2 se cerró el **30/11/2026** e It3 el **07/12/2026**. Las fechas de ItN se mantienen como previsión hasta que se cierren sus casos de uso.
- El **hotfix v0.3.1** no es una iteración: corrige interfaz, tablas, roles y estructura. En `main` usa `0.3.1` / `1.22.0`; en `develop` mantiene `0.3.1-SNAPSHOT` / `1.22.0-SNAPSHOT`.

## Versiones

| Versión | Fecha | Cambios |
| --- | --- | --- |
| [**v0.1.0**](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v0.1.0) | 23/11/2026 | It1: 7 CU prioritarios. La release publicada conserva `0.1.0-SNAPSHOT` en el padre y `1.0.0-SNAPSHOT` en los módulos; se corrige a versiones simples desde la siguiente release. |
| [**v0.2.0**](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v0.2.0) | 30/11/2026 | It2: 6 CU altos. Padre `0.2.0`; módulos `1.13.0`. |
| [**v0.3.0**](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v0.3.0) | 07/12/2026 | It3: 8 CU medios/bajos. Padre `0.3.0`; módulos `1.21.0`. |
| [**v0.3.1**](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v0.3.1) | 08/12/2026 | Hotfix: login por rol, tablas, CU-01/CU-13/CU-18 y reorganización del árbol. `main`: padre `0.3.1`, módulos `1.22.0`. `develop`: `0.3.1-SNAPSHOT`, `1.22.0-SNAPSHOT`. |
| [**v1.0.0**](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/releases/tag/v1.0.0) | Prevista 15/12/2026 | ItN: cierre, integración y despliegue. Padre `1.0.0`; módulos `1.22.0`. |

### Versiones por componente e iteración

| Componente | It0 | It1 | It2 | It3 | Hotfix v0.3.1 | ItN |
| --- | --- | --- | --- | --- | --- | --- |
| `radiodiagnostico` (padre) | `0.1.0` | `0.1.0` | `0.2.0` | `0.3.0` | `0.3.1` | `1.0.0` |
| `servidor` | `1.0.0` | `1.7.0` | `1.13.0` | `1.21.0` | `1.22.0` | `1.22.0` |
| `cliente` | `1.0.0` | `1.7.0` | `1.13.0` | `1.21.0` | `1.22.0` | `1.22.0` |

- Se aplica **Semantic Versioning**.
- Cada caso de uso que modifique un módulo sube **+1 versión menor (MINOR)** de ese módulo.
- El `pom` padre representa la versión del producto y sube una MINOR al cerrar cada iteración/release.
- En cada release, el `pom` padre y los módulos quedan con la versión publicada.
- En `develop`, las versiones del hotfix llevan sufijo `-SNAPSHOT` (`0.3.1-SNAPSHOT` / `1.22.0-SNAPSHOT`); en `main` se publican sin sufijo.
- El detalle del reparto de versiones por CU está en las decisiones **D-004, D-006 y D-007** de [`DECISIONS.md`](https://github.com/Alvaroogrcc/2026-ISO2-3B2.01/blob/develop/DECISIONS.md).
# Planificaciones (Trabajo Teórico)
## Planificación Con Agentes - Con Calidad (La que vamos a usar)
### Casos de uso
> Esto es una copia de la pestaña issues, lo hemos duplicado para mantenerlo y poder pasarla al word de la entrega

| CU | Caso de uso | Personas | Prioridad | Total (h) | R (h) | A (h) | D (h) | I (h) | T (h) |
|----|-------------|----------|-----------|-----------|-------|-------|-------|-------|-------|
| CU-01 | Consultar/gestionar citas | Juan, Álvaro, Víctor | prioritaria | 72 | 7 | 11 | 14 | 29 | 11 |
| CU-02 | Notificaciones y recordatorios | Raúl, Abraham, Marcelino | alta | 36 | 4 | 5 | 5 | 16 | 6 |
| CU-03 | Historial de pruebas | Raúl, Abraham, Marcelino | media | 24 | 2 | 4 | 4 | 10 | 4 |
| CU-04 | Incidencias y encuestas | Juan, Álvaro, Víctor | baja | 27 | 3 | 4 | 5 | 11 | 4 |
| CU-05 | Información de seguimiento | Raúl, Abraham, Marcelino | alta | 30 | 3 | 5 | 6 | 12 | 4 |
| CU-06 | Prescribir pruebas | Raúl, Abraham, Marcelino | prioritaria | 84 | 8 | 13 | 13 | 37 | 13 |
| CU-07 | Programar seguimiento | Juan, Álvaro, Víctor | alta | 42 | 4 | 6 | 6 | 19 | 7 |
| CU-08 | Estado solicitudes/agendas | Raúl, Abraham, Marcelino | media | 27 | 3 | 4 | 5 | 11 | 4 |
| CU-09 | Informes clínicos e imágenes | Raúl, Abraham, Marcelino | prioritaria | 96 | 9 | 14 | 14 | 45 | 14 |
| CU-10 | Registrar realización | Juan, Álvaro, Víctor | alta | 48 | 5 | 7 | 7 | 21 | 8 |
| CU-11 | Estadísticas del médico | Juan, Álvaro, Víctor | baja | 24 | 2 | 3 | 5 | 10 | 4 |
| CU-12 | Gestionar pacientes | Raúl, Abraham, Marcelino | prioritaria | 60 | 6 | 9 | 9 | 27 | 9 |
| CU-13 | Gestionar citas | Juan, Álvaro, Víctor | prioritaria | 84 | 8 | 13 | 12 | 38 | 13 |
| CU-14 | Configurar agendas | Juan, Álvaro, Víctor | media | 30 | 3 | 5 | 5 | 12 | 5 |
| CU-15 | Gestionar listas de espera | Raúl, Abraham, Marcelino | alta | 54 | 5 | 8 | 8 | 25 | 8 |
| CU-16 | Informes operativos | Raúl, Abraham, Marcelino | baja | 36 | 4 | 5 | 6 | 15 | 6 |
| CU-17 | Configurar parámetros maestros | Juan, Álvaro, Víctor | prioritaria | 36 | 4 | 5 | 5 | 16 | 6 |
| CU-18 | Usuarios, roles y permisos | Juan, Álvaro, Víctor | prioritaria | 48 | 5 | 8 | 6 | 21 | 8 |
| CU-19 | Auditoría de accesos | Juan, Álvaro, Víctor | alta | 30 | 3 | 5 | 4 | 13 | 5 |
| CU-20 | Integración hospitalaria | Juan, Álvaro, Víctor | media | 39 | 4 | 6 | 6 | 17 | 6 |
| CU-21 | Estadísticas globales | Raúl, Abraham, Marcelino | baja | 33 | 3 | 5 | 6 | 14 | 5 |

Totales: **960 h** (Prioritarias 480 h · Altas 240 h · Medias/bajas 240 h).

> Grupo 1 - Raúl, Abraham, Marcelino.

> Grupo 2 - Juan, Álvaro, Víctor.

### Iteración 1 — Base

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 8 | 12 | 12 | 36 | 12 | **80** |
| G1 | Abraham | 8 | 12 | 12 | 37 | 11 | **80** |
| G1 | Marcelino | 7 | 12 | 12 | 36 | 13 | **80** |
| | **Subtotal** | **23** | **36** | **36** | **109** | **36** | **240** |
| G2 | Juan | 8 | 13 | 13 | 34 | 12 | **80** |
| G2 | Álvaro | 8 | 12 | 12 | 35 | 13 | **80** |
| G2 | Víctor | 8 | 12 | 12 | 35 | 13 | **80** |
| | **Subtotal** | **24** | **37** | **37** | **104** | **38** | **240** |
| | **TOTAL it1** | **47** | **73** | **73** | **213** | **74** | **480** |

### Iteración 2 — Altos 

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 4 | 6 | 6 | 18 | 6 | **40** |
| G1 | Abraham | 4 | 6 | 6 | 18 | 6 | **40** |
| G1 | Marcelino | 4 | 6 | 7 | 17 | 6 | **40** |
| | **Subtotal** | **12** | **18** | **19** | **53** | **18** | **120** |
| G2 | Juan | 4 | 6 | 6 | 18 | 6 | **40** |
| G2 | Álvaro | 4 | 6 | 5 | 18 | 7 | **40** |
| G2 | Víctor | 4 | 6 | 6 | 17 | 7 | **40** |
| | **Subtotal** | **12** | **18** | **17** | **53** | **20** | **120** |
| | **TOTAL it2** | **24** | **36** | **36** | **106** | **38** | **240** |

### Iteración 3 — Medios + Bajos

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 4 | 6 | 7 | 17 | 6 | **40** |
| G1 | Abraham | 4 | 6 | 7 | 16 | 7 | **40** |
| G1 | Marcelino | 4 | 6 | 7 | 17 | 6 | **40** |
| | **Subtotal** | **12** | **18** | **21** | **50** | **19** | **120** |
| G2 | Juan | 4 | 6 | 7 | 17 | 6 | **40** |
| G2 | Álvaro | 4 | 6 | 7 | 16 | 7 | **40** |
| G2 | Víctor | 4 | 6 | 7 | 17 | 6 | **40** |
| | **Subtotal** | **12** | **18** | **21** | **50** | **19** | **120** |
| | **TOTAL it3** | **24** | **36** | **42** | **100** | **38** | **240** |

### Tabla General

| Fase | Inicio | Elaboración | Construcción | Construcción  | Transición | Totales |
|---|---|---|---|---|---|---|
| Iteración | it0 | it1 | it2 |it3 | itN | |
| Coste | 1000 | 12000 | 6000|6000 | 2000 | 27.000 € (+≈60 € licencias) |
| Esfuerzo | 40 | 480 | 240 | 240 | 80 | 1.080 h |
| Agenda (día fin) | 5 | 15 | 20 | 25 | 27 | 27 días |

## Planificación Sin Calidad
### Casos de uso — asignaciones, prioridad y desglose RADIT

> Versión **sin calidad**: se restan los porcentajes de calidad del desglose RADIT.

> Porcentajes: R −5 % · A −5 % · D −5 % · I −15 % · T −30 % (redondeo al entero).

> Total: 960 h → 847 h (ahorro 113 h ≈ 11,8 %).

> Prioridades: Prioritarias 418 h · Altas 214 h · Medias/bajas 215 h.

| CU | Caso de uso | Personas | Prioridad | Total (h) | R (h) | A (h) | D (h) | I (h) | T (h) |
|----|-------------|----------|-----------|-----------|-------|-------|-------|-------|-------|
| CU-01 | Consultar/gestionar citas | Juan, Álvaro, Víctor | prioritaria | 63 | 7 | 10 | 13 | 25 | 8 |
| CU-02 | Notificaciones y recordatorios | Raúl, Abraham, Marcelino | alta | 32 | 4 | 5 | 5 | 14 | 4 |
| CU-03 | Historial de pruebas | Raúl, Abraham, Marcelino | media | 22 | 2 | 4 | 4 | 9 | 3 |
| CU-04 | Incidencias y encuestas | Juan, Álvaro, Víctor | baja | 24 | 3 | 4 | 5 | 9 | 3 |
| CU-05 | Información de seguimiento | Raúl, Abraham, Marcelino | alta | 27 | 3 | 5 | 6 | 10 | 3 |
| CU-06 | Prescribir pruebas | Raúl, Abraham, Marcelino | prioritaria | 72 | 8 | 12 | 12 | 31 | 9 |
| CU-07 | Programar seguimiento | Juan, Álvaro, Víctor | alta | 37 | 4 | 6 | 6 | 16 | 5 |
| CU-08 | Estado solicitudes/agendas | Raúl, Abraham, Marcelino | media | 24 | 3 | 4 | 5 | 9 | 3 |
| CU-09 | Informes clínicos e imágenes | Raúl, Abraham, Marcelino | prioritaria | 83 | 9 | 13 | 13 | 38 | 10 |
| CU-10 | Registrar realización | Juan, Álvaro, Víctor | alta | 43 | 5 | 7 | 7 | 18 | 6 |
| CU-11 | Estadísticas del médico | Juan, Álvaro, Víctor | baja | 22 | 2 | 3 | 5 | 9 | 3 |
| CU-12 | Gestionar pacientes | Raúl, Abraham, Marcelino | prioritaria | 53 | 6 | 9 | 9 | 23 | 6 |
| CU-13 | Gestionar citas | Juan, Álvaro, Víctor | prioritaria | 72 | 8 | 12 | 11 | 32 | 9 |
| CU-14 | Configurar agendas | Juan, Álvaro, Víctor | media | 27 | 3 | 5 | 5 | 10 | 4 |
| CU-15 | Gestionar listas de espera | Raúl, Abraham, Marcelino | alta | 48 | 5 | 8 | 8 | 21 | 6 |
| CU-16 | Informes operativos | Raúl, Abraham, Marcelino | baja | 32 | 4 | 5 | 6 | 13 | 4 |
| CU-17 | Configurar parámetros maestros | Juan, Álvaro, Víctor | prioritaria | 32 | 4 | 5 | 5 | 14 | 4 |
| CU-18 | Usuarios, roles y permisos | Juan, Álvaro, Víctor | prioritaria | 43 | 5 | 8 | 6 | 18 | 6 |
| CU-19 | Auditoría de accesos | Juan, Álvaro, Víctor | alta | 27 | 3 | 5 | 4 | 11 | 4 |
| CU-20 | Integración hospitalaria | Juan, Álvaro, Víctor | media | 34 | 4 | 6 | 6 | 14 | 4 |
| CU-21 | Estadísticas globales | Raúl, Abraham, Marcelino | baja | 30 | 3 | 5 | 6 | 12 | 4 |

Totales: **847 h** (Prioritarias 418 h · Altas 214 h · Medias/bajas 215 h).


> Grupo 1 - Raúl, Abraham, Marcelino.

> Grupo 2 - Juan, Álvaro, Víctor.

### Iteración 1 — Base (Prioritarios)

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 8 | 11 | 11 | 31 | 8 | **69** |
| G1 | Abraham | 8 | 12 | 12 | 30 | 8 | **70** |
| G1 | Marcelino | 7 | 11 | 11 | 31 | 9 | **69** |
| | **Subtotal** | **23** | **34** | **34** | **92** | **25** | **208** |
| G2 | Juan | 8 | 12 | 12 | 29 | 9 | **70** |
| G2 | Álvaro | 8 | 12 | 12 | 30 | 8 | **70** |
| G2 | Víctor | 8 | 11 | 11 | 30 | 10 | **70** |
| | **Subtotal** | **24** | **35** | **35** | **89** | **27** | **210** |
| | **TOTAL it1** | **47** | **69** | **69** | **181** | **52** | **418** |

### Iteración 2 — Altos

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 4 | 6 | 6 | 15 | 5 | **36** |
| G1 | Abraham | 4 | 6 | 6 | 15 | 5 | **36** |
| G1 | Marcelino | 4 | 6 | 7 | 15 | 3 | **35** |
| | **Subtotal** | **12** | **18** | **19** | **45** | **13** | **107** |
| G2 | Juan | 4 | 6 | 6 | 15 | 5 | **36** |
| G2 | Álvaro | 4 | 6 | 6 | 15 | 5 | **36** |
| G2 | Víctor | 4 | 6 | 5 | 15 | 5 | **35** |
| | **Subtotal** | **12** | **18** | **17** | **45** | **15** | **107** |
| | **TOTAL it2** | **24** | **36** | **36** | **90** | **28** | **214** |

### Iteración 3 — Medios + Bajos

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 4 | 6 | 7 | 15 | 4 | **36** |
| G1 | Abraham | 4 | 6 | 7 | 14 | 5 | **36** |
| G1 | Marcelino | 4 | 6 | 7 | 14 | 5 | **36** |
| | **Subtotal** | **12** | **18** | **21** | **43** | **14** | **108** |
| G2 | Juan | 4 | 6 | 7 | 14 | 5 | **36** |
| G2 | Álvaro | 4 | 6 | 7 | 14 | 5 | **36** |
| G2 | Víctor | 4 | 6 | 7 | 14 | 4 | **35** |
| | **Subtotal** | **12** | **18** | **21** | **42** | **14** | **107** |
| | **TOTAL it3** | **24** | **36** | **42** | **85** | **28** | **215** |

### Tabla General

| Fase | Inicio | Elaboración | Construcción | Construcción  | Transición | Totales |
|---|---|---|---|---|---|---|
| Iteración | it0 | it1 | it2 |it3 | itN | |
| Coste | 1000 | 10450 | 5350|5375 | 2000 | 24.175 € |
| Esfuerzo | 40 | 418 | 214 | 215 | 80 | 967 h |
| Agenda (día fin) | 5 | 14 | 19 | 24 | 26 | 26 días |

## Planificación Sin Calidad Ni Agentes
### Casos de uso — asignaciones, prioridad y desglose RADIT

> Versión **sin calidad ni agentes**: se resta la calidad y se elimina la ganancia de la IA en implementación y pruebas.

> Porcentajes:  I +150 % · T +100 % (sin IA). Redondeo.

> Total: 960 h → 1494 h (+534 h ≈ +55,6 %).

> Prioridades: Prioritarias 743 h · Altas 378 h · Medias/bajas 373 h.

| CU | Caso de uso | Personas | Prioridad | Total (h) | R (h) | A (h) | D (h) | I (h) | T (h) |
|----|-------------|----------|-----------|-----------|-------|-------|-------|-------|-------|
| CU-01 | Consultar/gestionar citas | Juan, Álvaro, Víctor | prioritaria | 109 | 7 | 10 | 13 | 63 | 16 |
| CU-02 | Notificaciones y recordatorios | Raúl, Abraham, Marcelino | alta | 57 | 4 | 5 | 5 | 35 | 8 |
| CU-03 | Historial de pruebas | Raúl, Abraham, Marcelino | media | 39 | 2 | 4 | 4 | 23 | 6 |
| CU-04 | Incidencias y encuestas | Juan, Álvaro, Víctor | baja | 41 | 3 | 4 | 5 | 23 | 6 |
| CU-05 | Información de seguimiento | Raúl, Abraham, Marcelino | alta | 45 | 3 | 5 | 6 | 25 | 6 |
| CU-06 | Prescribir pruebas | Raúl, Abraham, Marcelino | prioritaria | 128 | 8 | 12 | 12 | 78 | 18 |
| CU-07 | Programar seguimiento | Juan, Álvaro, Víctor | alta | 66 | 4 | 6 | 6 | 40 | 10 |
| CU-08 | Estado solicitudes/agendas | Raúl, Abraham, Marcelino | media | 41 | 3 | 4 | 5 | 23 | 6 |
| CU-09 | Informes clínicos e imágenes | Raúl, Abraham, Marcelino | prioritaria | 150 | 9 | 13 | 13 | 95 | 20 |
| CU-10 | Registrar realización | Juan, Álvaro, Víctor | alta | 76 | 5 | 7 | 7 | 45 | 12 |
| CU-11 | Estadísticas del médico | Juan, Álvaro, Víctor | baja | 39 | 2 | 3 | 5 | 23 | 6 |
| CU-12 | Gestionar pacientes | Raúl, Abraham, Marcelino | prioritaria | 94 | 6 | 9 | 9 | 58 | 12 |
| CU-13 | Gestionar citas | Juan, Álvaro, Víctor | prioritaria | 129 | 8 | 12 | 11 | 80 | 18 |
| CU-14 | Configurar agendas | Juan, Álvaro, Víctor | media | 46 | 3 | 5 | 5 | 25 | 8 |
| CU-15 | Gestionar listas de espera | Raúl, Abraham, Marcelino | alta | 86 | 5 | 8 | 8 | 53 | 12 |
| CU-16 | Informes operativos | Raúl, Abraham, Marcelino | baja | 56 | 4 | 5 | 6 | 33 | 8 |
| CU-17 | Configurar parámetros maestros | Juan, Álvaro, Víctor | prioritaria | 57 | 4 | 5 | 5 | 35 | 8 |
| CU-18 | Usuarios, roles y permisos | Juan, Álvaro, Víctor | prioritaria | 76 | 5 | 8 | 6 | 45 | 12 |
| CU-19 | Auditoría de accesos | Juan, Álvaro, Víctor | alta | 48 | 3 | 5 | 4 | 28 | 8 |
| CU-20 | Integración hospitalaria | Juan, Álvaro, Víctor | media | 59 | 4 | 6 | 6 | 35 | 8 |
| CU-21 | Estadísticas globales | Raúl, Abraham, Marcelino | baja | 52 | 3 | 5 | 6 | 30 | 8 |

Totales: **1494 h** (Prioritarias 743 h · Altas 378 h · Medias/bajas 373 h).

> Grupo 1 - Raúl, Abraham, Marcelino.

> Grupo 2 - Juan, Álvaro, Víctor.

### Iteración 1 — Base (Prioritarios)

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 8 | 11 | 11 | 77 | 17 | **124** |
| G1 | Abraham | 8 | 12 | 12 | 77 | 15 | **124** |
| G1 | Marcelino | 7 | 11 | 11 | 77 | 18 | **124** |
| | **Subtotal** | **23** | **34** | **34** | **231** | **50** | **372** |
| G2 | Juan | 8 | 12 | 12 | 74 | 18 | **124** |
| G2 | Álvaro | 8 | 12 | 12 | 75 | 17 | **124** |
| G2 | Víctor | 8 | 11 | 11 | 74 | 19 | **123** |
| | **Subtotal** | **24** | **35** | **35** | **223** | **54** | **371** |
| | **TOTAL it1** | **47** | **69** | **69** | **454** | **104** | **743** |

### Iteración 2 — Altos

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 4 | 6 | 6 | 38 | 9 | **63** |
| G1 | Abraham | 4 | 6 | 7 | 38 | 8 | **63** |
| G1 | Marcelino | 4 | 6 | 6 | 37 | 9 | **62** |
| | **Subtotal** | **12** | **18** | **19** | **113** | **26** | **188** |
| G2 | Juan | 4 | 6 | 6 | 38 | 9 | **63** |
| G2 | Álvaro | 4 | 6 | 5 | 38 | 10 | **63** |
| G2 | Víctor | 4 | 6 | 6 | 37 | 11 | **64** |
| | **Subtotal** | **12** | **18** | **17** | **113** | **30** | **190** |
| | **TOTAL it2** | **24** | **36** | **36** | **226** | **56** | **378** |

### Iteración 3 — Medios + Bajos

| Equipo | Persona | r | a | d | i | p | **Total** |
|---|---|---|---|---|---|---|---|
| G1 | Raúl | 4 | 6 | 7 | 37 | 9 | **63** |
| G1 | Abraham | 4 | 6 | 7 | 36 | 10 | **63** |
| G1 | Marcelino | 4 | 6 | 7 | 36 | 9 | **62** |
| | **Subtotal** | **12** | **18** | **21** | **109** | **28** | **188** |
| G2 | Juan | 4 | 6 | 7 | 36 | 9 | **62** |
| G2 | Álvaro | 4 | 6 | 7 | 35 | 10 | **62** |
| G2 | Víctor | 4 | 6 | 7 | 35 | 9 | **61** |
| | **Subtotal** | **12** | **18** | **21** | **106** | **28** | **185** |
| | **TOTAL it3** | **24** | **36** | **42** | **215** | **56** | **373** |

### Tabla General

| Fase | Inicio | Elaboración | Construcción | Construcción  | Transición | Totales |
|---|---|---|---|---|---|---|
| Iteración | it0 | it1 | it2 |it3 | itN | |
| Coste | 1000 | 18575 | 9450|9325 | 2000 | 40.350 € |
| Esfuerzo | 40 | 743 | 378 | 373 | 80 | 1.614 h |
| Agenda (día fin) | 5 | 21 | 29 | 37 | 39 | 39 días |

## Comparativa Con Agentes vs Sin Calidad vs Sin Calidad Ni Agentes

| Concepto | Con agentes con calidad (Actual) | Sin calidad | Sin calidad ni agentes |
| :--- | :---: | :---: | :---: |
| Horas | 1.080 | 967 (−10 %) | 1.614 (+49 %) |
| Coste | 27.000 € (+≈60 € licencias) | 24.175 € | 40.350 € |
| Días laborables | 2+20 | 2+18 | 2+32 |
| Fin del proyecto | 4/12 | ≈ 2/12 | ≈ 22/12 |
> 2 (dias de inicio fijos) + 20 (Construcción)