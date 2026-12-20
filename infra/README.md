# Infraestructura

Entorno local con Docker Compose: PostgreSQL + Odoo con el módulo `simacircular` montado.

```bash
cp .env.example .env
docker compose up -d
docker compose logs -f odoo
```

- Odoo: http://localhost:8069
- PostgreSQL: localhost:5432

Para instalar el módulo: Aplicaciones → Actualizar lista de aplicaciones → buscar «SIMACIRCULAR».

Responsable: Mateo (S0-15).
