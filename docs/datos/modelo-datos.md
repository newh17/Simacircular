# Modelo de datos (S0-12, S0-13)

Responsable: Mateo. Estado: **v0 borrador** → v1 tras el taller de datos y la validación con SGE.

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
```

## Reglas de integridad
- 

## Historial de versiones

| Versión | Fecha | Cambios |
| --- | --- | --- |
| v0 | | Borrador inicial |
