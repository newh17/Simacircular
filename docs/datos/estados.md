# Diagramas de estados (S0-14)

Responsables: Mateo y Antuan.

## Publicación

```mermaid
stateDiagram-v2
    [*] --> Disponible
    Disponible --> Reservada
    Reservada --> Entregada
    Reservada --> Disponible
    Entregada --> [*]
```

## Solicitud
_Pendiente._

## Transacción
_Pendiente._

## Incidencia
_Pendiente._
