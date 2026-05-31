# Arquitectura del Sistema

## Módulos

| # | Módulo | Función |
|---|--------|---------|
| 01 | Conexión | Acceso de solo lectura a réplica MySQL |
| 02 | Motor de validaciones | 20 reglas sobre 15 tablas financieras |
| 03 | Catálogo de metadatos | Documenta 312 columnas automáticamente |
| 04 | Módulo IA | Detecta anomalías estadísticas (IQR) |
| 05 | Panel visualización | Dashboard Flask + Chart.js |
| 06 | Autenticación | 3 roles + trazabilidad de ejecuciones |

## Principios de seguridad

| Principio | Implementación |
|-----------|---------------|
| Integridad | Solo lectura — nunca escribe en producción |
| Confidencialidad | 3 perfiles: Administrador / Consultor / Gerencia |
| Trazabilidad | Tabla EJECUCION_VALIDACION por cada ejecución |
| Mínimo privilegio | Cuenta técnica solo con SELECT |
| Autenticidad | Contraseñas en hash bcrypt |
