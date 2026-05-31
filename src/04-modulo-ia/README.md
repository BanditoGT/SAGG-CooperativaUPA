# Módulo 04 — Detección de Anomalías (IA)

## Descripción
Identifica valores estadísticamente atípicos usando IQR (Rango Intercuartílico).  
Los resultados son **candidatos para revisión humana** — no errores confirmados.

## User Stories
- **US-06:** Detectar montos atípicos en créditos y pagos para revisión humana.

## Bugs resueltos
- **BG-02:** `ValueError` cuando la tabla tenía menos de 10 registros. Resuelto validando tamaño de muestra.

## Método IQR

```
Límite inferior = Q1 - 1.5 × IQR
Límite superior = Q3 + 1.5 × IQR
Valores fuera del rango = candidatos a anomalía
```

## Resultados de prueba

| Tabla | Anomalías | Campo |
|-------|-----------|-------|
| Créditos | 9 | monto_aprobado |
| Pagos | 6 | monto_pago |
| **Total** | **15** | |

## Controles
- Solo lectura — no modifica ningún dato
- Resultados marcados visualmente diferente al motor de reglas
- Revisión humana obligatoria antes de cualquier acción
