# Decisiones de arquitectura (ADR)

| ADR | Decisión | Responsable | Estado |
| --- | --- | --- | --- |
| [ADR-001](ADR-001-estructura-repositorio.md) | Estructura del repositorio | Carles | Propuesta |
| [ADR-002](ADR-002-acceso-spring-odoo.md) | Acceso de Spring Boot a Odoo | Antuan + Mateo | Propuesta |
| [ADR-003](ADR-003-autenticacion.md) | Autenticación de la app | Antuan | Propuesta |
| [ADR-004](ADR-004-tecnologia-movil.md) | Tecnología de la app móvil | Marc | Propuesta |
| [ADR-005](ADR-005-variante-qt.md) | Variante de Qt | Marc | Propuesta |
| [ADR-006](ADR-006-versiones-odoo-postgres.md) | Versión de Odoo y PostgreSQL | Mateo | Propuesta |
| [ADR-007](ADR-007-proveedor-nube.md) | Proveedor de nube | Carles | Propuesta |

## Decisiones a validar con el profesorado (apartado 10.2)

| Decisión | Prepara | Propuesta | Validada |
| --- | --- | --- | --- |
| Usuarios finales como `res.partner` o modelo propio | Mateo | Modelo propio `sim.usuario` vinculado a `res.partner` | |
| Operaciones por API de Odoo vs acceso directo | Antuan | Todo por la API de Odoo en el MVP | |
| Papel de Qt frente a los CRUD de Odoo | Marc | Qt: moderación, incidencias, dashboard | |
| Servicio como producto comercial | Carles | Fuera del MVP | |

Nuevas decisiones: copiar [`plantilla-adr.md`](plantilla-adr.md).
