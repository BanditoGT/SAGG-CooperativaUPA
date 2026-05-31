# Módulo 02 — Motor de Validaciones

## Descripción
Ejecuta 20 reglas de validación sobre 15 tablas financieras. Detecta completitud, unicidad, consistencia referencial y validez.

## User Stories
- **US-03:** Ejecutar 20 reglas y obtener reporte de hallazgos.
- **US-04:** Configurar nuevas reglas sin modificar código fuente.

## Tasks
- **TK-03:** Clase `ValidationEngine` con `execute_all_rules()`.
- **TK-04:** Tabla `REGLA_VALIDACION` en BD propia del sistema.

## Bugs resueltos
- **BG-01:** Consultas SQL fallaban con nombres de tabla con tildes. Resuelto con backticks.

## Tipos de validación

| Tipo | Descripción | Hallazgos detectados |
|------|-------------|----------------------|
| Completitud | Campos obligatorios vacíos | 8.3% promedio |
| Unicidad | Registros duplicados | 67 |
| Referencial | Registros huérfanos | 53 |
| Validez | Formatos y rangos incorrectos | Variable |

## Estructura tabla REGLA_VALIDACION

| Campo | Descripción |
|-------|-------------|
| nombre | Código (ej. VAL-COMP-001) |
| tabla_evaluada | Tabla financiera objetivo |
| condicion_sql | Consulta de detección |
| tipo_validacion | completitud / unicidad / referencial / validez |
| severidad | bajo / medio / alto / crítico |
| activa | true / false |
