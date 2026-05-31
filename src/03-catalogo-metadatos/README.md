# Módulo 03 — Catálogo Dinámico de Metadatos

## Descripción
Genera automáticamente la documentación técnica de la base de datos leyendo `INFORMATION_SCHEMA`.

## User Stories
- **US-05:** Documentar 15 tablas con 312 columnas en menos de 2 minutos.

## Tasks
- **TK-05:** Módulo `metadata_catalog.py` que genera JSON con estructura de tablas.

## Resultados de prueba

| Métrica | Resultado |
|---------|-----------|
| Tablas documentadas | 15 / 15 (100%) |
| Columnas documentadas | 312 |
| Tiempo de generación | 1.8 minutos |
| Intervención manual | Ninguna |

## Información documentada por columna
Nombre · Tipo de dato · Longitud · Permite nulos · Llave primaria · Llave foránea · Valor por defecto
