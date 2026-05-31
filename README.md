# SAGG — Sistema Automatizado de Gobernanza de Datos y Validación Estructural
**Cooperativa UPA | Amatitlán, Guatemala**

Universidad Mariano Gálvez de Guatemala  
Administración de Tecnologías de Información  
Juan Diego Abraham Daniel Ramírez — Carné: 6691-22-16962

---

## ¿Qué es este proyecto?

Sistema que supervisa y valida la calidad de datos financieros de la Cooperativa UPA.  
Opera sobre una **réplica de solo lectura** — nunca toca datos productivos.

## Estructura del repositorio

```
SAGG/
├── docs/                  Descripción, arquitectura y glosario
├── src/                   Módulos del sistema (documentación de cada uno)
│   ├── 01-modulo-conexion/
│   ├── 02-motor-validaciones/
│   ├── 03-catalogo-metadatos/
│   ├── 04-modulo-ia/
│   ├── 05-panel-visualizacion/
│   └── 06-autenticacion/
├── scrum/                 Toda la gestión SCRUM del proyecto
│   ├── sprints/           Sprint Planning de los 3 sprints
│   ├── daily-scrums/      15 Daily Scrums simulados
│   ├── reviews/           Sprint Reviews
│   └── retrospectivas/    Retrospectivas por Sprint
├── git-workflow/          Simulación del ciclo Branch → PR → Merge
└── README.md
```

## Gestión del proyecto
- **Metodología:** SCRUM — 3 Sprints de 1 semana
- **Tablero Jira:** https://miumg-team-tbj8ox6x.atlassian.net/jira/software/projects/SAGG/boards/35/backlog
- **Velocidad total entregada:** 78 Story Points
