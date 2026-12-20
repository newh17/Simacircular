# Arquitectura (S0-18)

Responsable: Antuan.

## Nivel 1 · Contexto

```mermaid
flowchart LR
    App[App móvil] -->|HTTPS / JSON| API[API Spring Boot]
    Qt[Aplicación Qt] -->|HTTPS / JSON| API
    API -->|JSON-RPC| Odoo[Odoo]
    Odoo --- DB[(PostgreSQL)]
```

## Nivel 2 · Contenedores

_Pendiente: protocolos, puertos y propietario de cada dato._

## Propiedad de los datos

| Dato | Propietario | Quién lo lee | Quién lo escribe |
| --- | --- | --- | --- |
| | | | |
