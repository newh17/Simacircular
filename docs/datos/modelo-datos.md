# Modelo de datos (S0-12, S0-13)

Responsable: Mateo. Estado: v0 borrador → v1 tras el taller de datos y la validación con SGE.

Este documento recoge las 8 entidades del apartado 10 del enunciado, sus campos y cómo se relacionan.
Es la propuesta que se llevará al taller de datos (S0-13); allí puede cambiar.

Criterios seguidos:

- Solo los datos que la app necesita (minimización de datos personales, RGPD).
- El `id` no se escribe: Odoo lo crea solo en todas las tablas.
- Lo que se puede calcular no se guarda a mano (estado y progreso de un reto).

## Entidades

| Entidad | Modelo Odoo | Responsabilidad |
| --- | --- | --- |
| Usuario | `sim.usuario` | Identidad, rol, perfil y actividad |
| Categoría | `sim.categoria` | Clasificación y parámetros orientativos de impacto |
| Publicación / Objeto | `sim.objeto` | Información, imágenes, estado, disponibilidad y modalidad |
| Solicitud | `sim.solicitud` | Petición de un usuario sobre una publicación |
| Transacción | `sim.transaccion` | Registro final de donación, préstamo o intercambio |
| Incidencia | `sim.incidencia` | Moderación, conflictos o problemas |
| Reto | `sim.reto` | Objetivo colectivo de reutilización |
| Indicador | `sim.indicador` | Datos agregados de impacto |

## Diagrama ER

```mermaid
erDiagram
    USUARIO ||--o{ OBJETO : publica
    CATEGORIA ||--o{ OBJETO : clasifica
    OBJETO ||--o{ SOLICITUD : recibe
    USUARIO ||--o{ SOLICITUD : hace
    SOLICITUD ||--o| TRANSACCION : genera
    USUARIO ||--o{ INCIDENCIA : reporta
    OBJETO ||--o{ INCIDENCIA : tiene
    CATEGORIA |o--o{ RETO : orienta

    USUARIO {
        char nombre
        char apellidos
        char email
        char password_hash
        selection rol
    }
    CATEGORIA {
        char nombre
        float peso_aprox_kg
        boolean es_electronica
    }
    OBJETO {
        char titulo
        text descripcion
        image foto
        many2one categoria_id
        selection condicion
        selection modalidad
        selection estado
        many2one usuario_id
        date fecha
    }
    SOLICITUD {
        many2one objeto_id
        many2one solicitante_id
        selection estado
        date fecha
        text mensaje
    }
    TRANSACCION {
        many2one solicitud_id
        date fecha_entrega
        date fecha_devolucion
        selection estado
    }
    INCIDENCIA {
        many2one reportado_por_id
        many2one objeto_id
        selection tipo
        text descripcion
        selection estado
        date fecha
        text respuesta
    }
    RETO {
        char titulo
        integer objetivo
        many2one categoria_id
        date fecha_inicio
        date fecha_fin
        integer progreso "calculado"
    }
    INDICADOR {
        char nombre
        float valor
        char unidad
        date fecha_inicio
        date fecha_fin
        boolean es_estimacion
    }
```

### Relaciones

| Relación | Significado |
| --- | --- |
| Usuario 1 — N Objeto | Un usuario publica muchos objetos; cada objeto tiene un único dueño |
| Categoría 1 — N Objeto | Cada objeto pertenece a una categoría |
| Objeto 1 — N Solicitud | Un objeto puede recibir varias solicitudes |
| Usuario 1 — N Solicitud | Un usuario puede hacer muchas solicitudes |
| Solicitud 1 — 0..1 Transacción | Solo la solicitud aceptada genera una transacción |
| Usuario 1 — N Incidencia | Un usuario puede reportar varias incidencias |
| Objeto 1 — N Incidencia | Un objeto puede tener varias incidencias |
| Categoría 0..1 — N Reto | Un reto puede centrarse en una categoría o en todas (vacío) |
| Indicador | Sin relaciones: cada fila es una «foto» del dato en un periodo |

## Campos por entidad

Tipos de campo de Odoo usados: `Char` (texto corto), `Text` (texto largo), `Integer` (número entero),
`Float` (número con decimales), `Boolean` (sí/no), `Date` (fecha), `Image` (imagen),
`Selection` (lista cerrada de valores) y `Many2one` (apunta a una fila de otra tabla).

### Usuario (`sim.usuario`)

| Campo | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `nombre` | Char | Sí | Nombre |
| `apellidos` | Char | Sí | Apellidos |
| `email` | Char | Sí | Email para iniciar sesión. Único |
| `password_hash` | Char | Sí | Contraseña cifrada; nunca se guarda en claro |
| `rol` | Selection | Sí | alumno, profesor, pas, admin |

No se guarda la edad ni la fecha de nacimiento: la app no la necesita.

### Categoría (`sim.categoria`)

| Campo | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `nombre` | Char | Sí | Libros, Calculadoras, Material deportivo… Único |
| `peso_aprox_kg` | Float | Sí | Peso orientativo de un objeto de la categoría (estimación) |
| `es_electronica` | Boolean | No | Marca las categorías TIC para el indicador de dispositivos recuperados |

### Objeto (`sim.objeto`)

| Campo | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `titulo` | Char | Sí | Nombre del objeto |
| `descripcion` | Text | No | Detalles |
| `foto` | Image | No | Fotografía |
| `categoria_id` | Many2one → Categoría | Sí | Categoría del objeto |
| `condicion` | Selection | Sí | Estado físico: nuevo, buen_estado, usado, para_piezas |
| `modalidad` | Selection | Sí | donacion, prestamo, intercambio |
| `estado` | Selection | Sí | Del anuncio: disponible, reservado, entregado, retirado |
| `usuario_id` | Many2one → Usuario | Sí | Quién lo publica |
| `fecha` | Date | Sí | Fecha de publicación |

### Solicitud (`sim.solicitud`)

| Campo | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `objeto_id` | Many2one → Objeto | Sí | Objeto que se pide |
| `solicitante_id` | Many2one → Usuario | Sí | Quién lo pide |
| `estado` | Selection | Sí | pendiente, aceptada, rechazada, cancelada |
| `fecha` | Date | Sí | Fecha de la petición |
| `mensaje` | Text | No | Mensaje para el dueño |

### Transacción (`sim.transaccion`)

| Campo | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `solicitud_id` | Many2one → Solicitud | Sí | Solicitud aceptada de la que viene. Única |
| `fecha_entrega` | Date | Sí | Día en que se entrega el objeto |
| `fecha_devolucion` | Date | Solo en préstamos | Día en que hay que devolverlo |
| `estado` | Selection | Sí | en_curso, completada, cancelada |

El objeto, el dueño y el receptor no se repiten: se obtienen a través de la solicitud.

### Incidencia (`sim.incidencia`)

| Campo | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `reportado_por_id` | Many2one → Usuario | Sí | Quién avisa |
| `objeto_id` | Many2one → Objeto | Sí | Objeto afectado |
| `tipo` | Selection | Sí | contenido_inadecuado, no_entregado, danado, otro |
| `descripcion` | Text | Sí | Qué ha pasado |
| `estado` | Selection | Sí | abierta, en_revision, resuelta, descartada |
| `fecha` | Date | Sí | Fecha del aviso |
| `respuesta` | Text | No | Qué ha hecho el administrador |

Se enlaza al objeto y no a la transacción: desde el objeto se llega a su solicitud y a su transacción.

### Reto (`sim.reto`)

| Campo | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `titulo` | Char | Sí | Nombre del reto |
| `objetivo` | Integer | Sí | Número de objetos a reutilizar |
| `categoria_id` | Many2one → Categoría | No | Vacío = vale cualquier categoría |
| `fecha_inicio` | Date | Sí | Inicio |
| `fecha_fin` | Date | Sí | Fin |
| `progreso` | Integer (calculado) | — | Transacciones completadas de esa categoría entre las dos fechas |

El estado (activo / terminado) no se guarda: se deduce comparando la fecha de hoy con la fecha de fin.

### Indicador (`sim.indicador`)

| Campo | Tipo | Obligatorio | Descripción |
| --- | --- | --- | --- |
| `nombre` | Char | Sí | Objetos reutilizados, Residuos evitados… |
| `valor` | Float | Sí | Resultado |
| `unidad` | Char | Sí | objetos, kg, % |
| `fecha_inicio` | Date | Sí | Inicio del periodo medido |
| `fecha_fin` | Date | Sí | Fin del periodo medido |
| `es_estimacion` | Boolean | No | Marca los datos aproximados, como pide el enunciado |

Se guarda como tabla para conservar el histórico y comparar periodos.

## Reglas de integridad

Propuesta para el taller de datos:

1. El `email` de un usuario no se puede repetir.
2. El `nombre` de una categoría no se puede repetir.
3. `peso_aprox_kg` no puede ser negativo.
4. Un usuario no puede solicitar su propio objeto.
5. Solo se pueden solicitar objetos en estado disponible.
6. Una solicitud genera como máximo una transacción, y solo si está aceptada.
7. En un préstamo, `fecha_devolucion` es obligatoria y no puede ser anterior a `fecha_entrega`.
8. En retos e indicadores, `fecha_fin` no puede ser anterior a `fecha_inicio`.
9. El `objetivo` de un reto debe ser mayor que 0.
10. No se puede borrar un usuario o una categoría que tenga objetos asociados.

## Decisiones pendientes de validar con SGE (apartado 10.2)

- Usuarios: ¿se guardan como contactos de Odoo (`res.partner`) o en el modelo propio `sim.usuario` vinculado a un contacto? Propuesta del equipo: modelo propio vinculado a `res.partner`.

## Historial de versiones

| Versión | Fecha | Cambios |
| --- | --- | --- |
| v0 | 2026-12-21 | Borrador inicial: 8 entidades, campos, relaciones y reglas de integridad |
