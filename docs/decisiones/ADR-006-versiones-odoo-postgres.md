# ADR-006: Versión de Odoo y PostgreSQL

- **Estado:** Propuesta
- **Fecha:** 2026-12-21
- **Responsable:** Mateo

## Contexto
Hay que fijar qué versión de Odoo y de PostgreSQL usa todo el equipo, para que el entorno de Docker (S0-15) sea igual en todos los ordenadores.

La versión importa porque cambia la forma de escribir el módulo. Por ejemplo, en Odoo 19 las vistas de lista se escriben con `<list>` en vez de `<tree>`, y las restricciones de la base de datos con `models.Constraint` en vez de `_sql_constraints`. Además, el `__manifest__.py` del módulo indica para qué versión está hecho, y Odoo no deja instalar un módulo de otra versión.

Los apuntes de la UD5 de SGE (actualizados en octubre de 2024) usan Odoo 17, pero en clase este curso hemos trabajado con Odoo 19 en Docker.

## Opciones consideradas
1. Odoo 17: la de los apuntes de la UD5 y la que había en `infra/.env.example`.
2. Odoo 19: la que usamos en clase este curso.

Para la base de datos se mantiene PostgreSQL 16, que ya estaba en `infra/docker-compose.yml` y funciona con Odoo 19.

## Decisión
Propuesta inicial: la que use el profesor de SGE, fijada en infra/docker-compose.yml.

Se elige Odoo 19.0 (imagen `odoo:19.0`) y PostgreSQL 16 (imagen `postgres:16`), porque es la versión con la que trabajamos en SGE y así podemos seguir lo visto en clase.

La versión de Odoo se fija en `infra/.env.example` (`ODOO_VERSION=19.0`) y la de PostgreSQL en `infra/docker-compose.yml`.

## Consecuencias
- Todo el código del módulo `simacircular` se escribe con la sintaxis de Odoo 19.
- La versión del módulo en `__manifest__.py` pasa de `17.0.0.1.0` a `19.0.0.1.0`. Con `17.0` Odoo 19 lo marca como no instalable ("incompatible version").
- Quien ya tenga un fichero `infra/.env` con `ODOO_VERSION=17.0` tiene que cambiarlo a `19.0`.
- Comprobado el 2026-12-21: `docker compose up -d` arranca Odoo 19.0 y PostgreSQL 16, y el módulo `simacircular` se instala sin errores en una base de datos de prueba.
- Pendiente: que el profesor de SGE lo valide y que otra persona del equipo lo pruebe en su ordenador (S0-15).
