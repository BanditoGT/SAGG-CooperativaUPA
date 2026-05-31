# Módulo 06 — Autenticación y Trazabilidad

## Descripción
Gestiona usuarios, permisos por rol y registro auditable de cada ejecución del motor.

## User Stories
- **US-09:** Tres perfiles de acceso con permisos diferenciados.
- **US-10:** Registrar cada ejecución en `EJECUCION_VALIDACION`.

## Bugs resueltos
- **BG-03:** Sesión no expiraba tras inactividad. Resuelto con timeout de 30 minutos.

## Roles

| Rol | Permisos |
|-----|----------|
| Administrador | Todo: configurar reglas, gestionar usuarios, ejecutar motor, exportar |
| Consultor Técnico | Ver panel, revisar hallazgos, exportar. Sin configuración |
| Gerencia | Indicadores resumidos. Sin detalles técnicos |

## Tabla EJECUCION_VALIDACION

| Campo | Descripción |
|-------|-------------|
| id | Identificador único |
| fecha_ejecucion | Timestamp |
| usuario | Quién ejecutó |
| reglas_ejecutadas | Número de reglas procesadas |
| hallazgos_detectados | Total de inconsistencias |
| duracion_segundos | Tiempo de ejecución |
| estado | completado / error / cancelado |
