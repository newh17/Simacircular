# Actores y casos de uso (S0-08)

## Actores

| Actor | Descripción | Aplicación que usa |
| --- | --- | --- |
| Alumnado | | App móvil |
| Profesorado | | App móvil |
| PAS | | App móvil |
| Administración / moderación | | Qt y Odoo |

## Casos de uso

| ID | Caso de uso | Actor | Precondición | Prioridad (MoSCoW) |
| --- | --- | --- | --- | --- |
| CU-01 | Publicar un objeto | | | Must |
| CU-02 | Buscar y filtrar objetos | | | Must |
| CU-03 | Solicitar un objeto | | | Must |
| CU-04 | Aceptar o rechazar una solicitud | | | Must |
| CU-05 | Registrar la entrega | | | Must |

## Diagrama

```mermaid
flowchart LR
    U[Usuario] --> CU01(Publicar objeto)
    U --> CU02(Buscar objetos)
    U --> CU03(Solicitar objeto)
```
