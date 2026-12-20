# Normas de contribución

## Flujo de trabajo

1. Toda tarea empieza con una **issue** (plantilla «Tarea»), con etiqueta de tecnología y etiqueta RA.
2. Se crea una rama desde `develop` con el número de la issue:
   - `feature/S0-16-modelos-odoo`
   - `docs/S0-07-ficha-reto`
   - `fix/S1-04-error-login`
3. Se abre una **Pull Request contra `develop`** con `Closes #N` y una evidencia (captura, enlace o demo).
4. La PR necesita **1 aprobación** de la pareja de revisión antes de fusionarse.
5. `develop` se fusiona en `main` al cerrar cada sprint y se crea un tag (`v0.1-sprint0`, `v0.2-sprint1`...).

## Parejas de revisión

| Autor | Revisa |
| --- | --- |
| Carles | Marc |
| Antuan | Mateo |
| Mateo | Antuan |
| Marc | Carles |

## Commits

Usamos [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/) con el número de issue:

```
feat(odoo): modelo sim.objeto (#16)
docs(api): contrato OpenAPI de solicitudes (#20)
fix(app): filtro de categorías vacío (#42)
```

Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `ci`.
Ámbitos: `spring`, `odoo`, `qt`, `app`, `docs`, `infra`, `cloud`.

## Etiquetas

- **Tecnología:** backend-spring, backend-odoo, frontend-qt, frontend-app, docs, tests, cloud, sostenibilitat, UX, bug.
- **RA:** RA-AD, RA-PSP, RA-DI, RA-PMDM, RA-SGE, RA-NUVOL, RA-SOST.

## Tablero (GitHub Project)

Backlog → Sprint actual → En curso → En revisión → Hecho.
Nadie tiene más de 2 issues en «En curso» a la vez.

## Definition of Done

Una tarea está terminada cuando:

1. Está en `develop` mediante PR revisada por al menos un compañero.
2. Su issue está cerrada, con etiqueta de tecnología y etiqueta RA.
3. Está publicada en MkDocs o enlazada desde él.
4. Si afecta al modelo de datos o a la API, coincide con la versión consensuada.

## Decisiones técnicas

Toda decisión de arquitectura se registra como ADR en `docs/decisiones/` usando la plantilla `plantilla-adr.md`.
