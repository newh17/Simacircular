# Contrato de API (S0-20)

Responsable: Antuan. Revisa: Marc (contra los prototipos).

El contrato completo está en [`openapi.yaml`](openapi.yaml).

| Recurso | Endpoints principales |
| --- | --- |
| Autenticación | `POST /auth/login`, `POST /auth/registro` |
| Objetos | `GET /objetos`, `POST /objetos`, `GET /objetos/{id}` |
| Solicitudes | `POST /objetos/{id}/solicitudes`, `PATCH /solicitudes/{id}` |
| Transacciones | `GET /transacciones` |
| Indicadores | `GET /indicadores` |
