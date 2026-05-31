# Simulación: Branch → Commit → Pull Request → Merge

**Feature:** US-01 / TK-01 — Módulo de conexión segura a réplica MySQL  
**Repositorio:** https://github.com/BanditoGT/SAGG-CooperativaUPA  
**Rama principal:** `main`

---

## Paso 1 — Clonar y actualizar main

```bash
git clone https://github.com/BanditoGT/SAGG-CooperativaUPA.git
cd SAGG-CooperativaUPA
git pull origin main
```

---

## Paso 2 — Crear rama de feature

```bash
git checkout -b feature/SAGG-US01-db-connector
# Switched to a new branch 'feature/SAGG-US01-db-connector'

git branch
#   main
# * feature/SAGG-US01-db-connector
```

---

## Paso 3 — Hacer commits

```bash
git add src/01-modulo-conexion/README.md
git commit -m "feat(SAGG-US01): documentar módulo de conexión segura a réplica MySQL"

git add src/01-modulo-conexion/.env.example
git commit -m "feat(SAGG-US02): agregar plantilla .env.example para credenciales"

git log --oneline
# bcd3456 feat(SAGG-US02): agregar plantilla .env.example
# abc1234 feat(SAGG-US01): documentar módulo de conexión
```

---

## Paso 4 — Publicar rama en GitHub

```bash
git push -u origin feature/SAGG-US01-db-connector
# * [new branch] feature/SAGG-US01-db-connector -> origin/feature/SAGG-US01-db-connector
```

---

## Paso 5 — Crear Pull Request en GitHub

1. Ir a https://github.com/BanditoGT/SAGG-CooperativaUPA
2. Click en **"Compare & pull request"**
3. Completar:

| Campo | Valor |
|-------|-------|
| Título | feat(SAGG-US01/US02): módulo de conexión segura a réplica MySQL |
| Origen | `feature/SAGG-US01-db-connector` |
| Destino | `main` |
| Descripción | Documenta módulo de conexión. Agrega .env.example. Cierra SAGG-US01, US02, TK01, TK02. |
| Revisor | Encargado de Informática |

4. Click en **"Create pull request"**

---

## Paso 6 — Code Review

El revisor verifica:
- Sin credenciales en texto plano en ningún archivo
- `.env` excluido correctamente por `.gitignore`
- Documentación completa y correcta

Aprueba con: *"Documentación correcta. .env.example sin valores reales. Aprobado."*

---

## Paso 7 — Merge a main

En GitHub: click en **"Squash and merge"** → confirmar.

O desde consola:
```bash
git checkout main
git pull origin main
git merge --squash feature/SAGG-US01-db-connector
git commit -m "feat(SAGG-US01/US02): módulo de conexión segura a réplica MySQL"
git push origin main
```

---

## Paso 8 — Limpiar ramas

```bash
# Eliminar rama remota
git push origin --delete feature/SAGG-US01-db-connector

# Eliminar rama local
git branch -d feature/SAGG-US01-db-connector

# Verificar historial final en main
git log --oneline -3
# f1e2d3c feat(SAGG-US01/US02): módulo de conexión segura a réplica MySQL
```

---

## Resumen del ciclo

| # | Paso | Comando |
|---|------|---------|
| 1 | Clonar / actualizar | `git clone ... && git pull origin main` |
| 2 | Crear rama | `git checkout -b feature/SAGG-US01-db-connector` |
| 3 | Commits | `git add <archivo> && git commit -m "feat(...): ..."` |
| 4 | Publicar rama | `git push -u origin feature/SAGG-US01-db-connector` |
| 5 | Pull Request | GitHub → "Compare & pull request" hacia main |
| 6 | Code Review | Revisor inspecciona y aprueba |
| 7 | Merge | "Squash and merge" en GitHub |
| 8 | Limpiar | `git push origin --delete <rama>` + `git branch -d <rama>` |
