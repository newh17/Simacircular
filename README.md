# SIMACIRCULAR · «Dona-li una segona vida»

Plataforma digital de economía circular y reutilización para la comunidad educativa del IES Lluís Simarro.
Proyecto intermodular de 2º DAM, curso 2026-2027.

## Equipo

| Persona | Área técnica | Rol Sprint 0 |
| --- | --- | --- |
| Carles | GitHub, MkDocs, definición del producto, sostenibilidad | Coordinación |
| Antuan | Backend Spring Boot | Backend |
| Mateo | Odoo y modelo de datos | Documentación y calidad |
| Marc | Prototipos Qt y app móvil, UX | Frontend |

## Componentes

| Carpeta | Componente | Tecnología |
| --- | --- | --- |
| `backend/` | API REST y lógica de negocio | Spring Boot + PostgreSQL |
| `odoo/addons/simacircular/` | Modelos de datos, vistas CRUD e informes | Odoo |
| `admin-qt/` | Aplicación de administración y moderación | Qt |
| `app-movil/` | App de catálogo, publicación y solicitudes | Android / multiplataforma |
| `infra/` | Entorno local con Docker | Docker Compose |
| `docs/` | Documentación del proyecto | MkDocs |

## Arranque rápido (entorno Odoo + PostgreSQL)

```bash
cd infra
cp .env.example .env
docker compose up -d
# Odoo en http://localhost:8069
```

## Documentación

```bash
pip install mkdocs-material
mkdocs serve
# http://127.0.0.1:8000
```

Normas de contribución: [CONTRIBUTING.md](CONTRIBUTING.md).
