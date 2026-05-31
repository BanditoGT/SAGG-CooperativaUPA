# Módulo 05 — Panel de Visualización Gerencial

## Descripción
Dashboard web Flask + Chart.js con indicadores para usuarios técnicos y gerenciales.

## User Stories
- **US-07:** Panel con completitud, hallazgos críticos y tendencias históricas.
- **US-08:** Exportar hallazgos en PDF o CSV desde el panel.

## Tasks
- **TK-06:** Blueprint Flask con rutas `/resumen`, `/hallazgos`, `/catalogo`, `/exportar`.

## Rutas

| Ruta | Descripción | Acceso |
|------|-------------|--------|
| `/resumen` | Indicadores generales y tendencia | Todos los roles |
| `/hallazgos` | Lista con filtros por tipo y severidad | Administrador / Consultor |
| `/catalogo` | Catálogo de metadatos de las 15 tablas | Administrador / Consultor |
| `/exportar` | Descarga PDF o CSV | Administrador / Consultor |
