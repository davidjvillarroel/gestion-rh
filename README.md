# Gestión de proyectos ambientales y de recursos hídricos

Propuesta de sistema web para registrar proyectos, ubicarlos en el mapa y hacerles seguimiento. Es un prototipo de prueba.

## Funcionalidades
- Visor geográfico con capas, filtros, medición y edición de geometrías
- Importación y exportación de datos tabulares y espaciales
- Reportes y fichas técnicas
- Registro de licencias ambientales, con vista móvil instalable (PWA)
- Usuarios con roles y alcance, historial de cambios y verificación en dos pasos

## Tecnologías
Python · Django · GeoDjango · PostgreSQL + PostGIS · Leaflet · Chart.js · openpyxl

## Requisitos para ejecutarlo
Python, PostgreSQL con PostGIS y las librerías GDAL/GEOS. Variables de entorno principales: `DJANGO_SECRET_KEY`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `DB_HOST` y `DB_PORT`.

```bash
pip install -r requirements.txt
python src/manage.py migrate
python src/manage.py createsuperuser
python src/manage.py runserver
```

## Nota
El repositorio no incluye datos reales. Los nombres que aparecen en las pruebas son ficticios.
