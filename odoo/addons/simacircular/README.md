# Módulo Odoo `simacircular`

Entidades a modelar (S0-16), según el apartado 10 del enunciado:

| Entidad | Modelo propuesto |
| --- | --- |
| Usuario | `sim.usuario` (vinculado a `res.partner`, pendiente de validar con SGE) |
| Categoría | `sim.categoria` |
| Publicación / Objeto | `sim.objeto` |
| Solicitud | `sim.solicitud` |
| Transacción | `sim.transaccion` |
| Incidencia | `sim.incidencia` |
| Reto | `sim.reto` |
| Indicador | `sim.indicador` |

- `models/`: un fichero por modelo.
- `views/`: menús, acciones y vistas lista/formulario (S0-17).
- `security/ir.model.access.csv`: permisos de cada modelo.

Responsable: Mateo.
