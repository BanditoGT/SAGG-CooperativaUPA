# Módulo 01 — Conexión Segura a Réplica MySQL

## Descripción
Establece conexión de solo lectura a la réplica MySQL de la Cooperativa UPA.

## User Stories
- **US-01:** Conectar el sistema a la réplica con permisos de solo lectura.
- **US-02:** Proteger credenciales en archivo `.env` excluido de Git.

## Tasks
- **TK-01:** Módulo `db_connector.py` con manejo de excepciones.
- **TK-02:** `.gitignore` configurado para excluir credenciales.

## Características
- Conexión exclusiva a réplica (no a producción)
- Credenciales en `.env` (nunca en código fuente)
- Manejo de errores: timeout, conexión rechazada, credenciales inválidas
- Verificación de conexión antes de cada ejecución

## Seguridad
Cuenta de base de datos con permisos exclusivos de `SELECT`.  
Sin `INSERT`, `UPDATE`, `DELETE` ni permisos administrativos.
