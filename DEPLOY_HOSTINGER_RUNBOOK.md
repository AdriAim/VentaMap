# Runbook de despliegue Docker en Hostinger

## Regla principal

Hostinger se actualiza desde el estado local completo de `E:\Proyectos\VentaMap`.
No usar `git pull` en el VPS ni copiar archivos sueltos dentro de un contenedor.

El stack correcto es:

- `/root/ventamap-local`
- `docker-compose.hostinger.yml`
- `.env` existente del VPS
- contenedores `ventamap-web`, `ventamap-chat` y `ventamap-mysql`

`/root/ventagram` y `/root/ventagram-local` son instalaciones antiguas/diferentes. No usar esas carpetas para VentaMap.

## Deploy normal sin seeds

Desde PowerShell, en la raíz del proyecto:

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy-hostinger-db.local.ps1 -SkipChatService
```

Usar `-SkipChatService` solo si no hubo cambios en `VentaMap.ChatService`. Para reconstruir también el chat:

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy-hostinger-db.local.ps1
```

El script:

1. Empaqueta el estado local actual.
2. Sube el `.tar.gz` al VPS.
3. Hace backup de `/root/ventamap-local/.env`.
4. Descomprime el paquete en `/root/ventamap-local`.
5. Conserva el `.env` y los volúmenes persistentes.
6. Ejecuta Docker Compose con `--build --remove-orphans`.
7. Verifica el contenedor web y el puerto 8080.

## Deploy con migraciones

Solo usar si se agregaron migraciones EF y se verificó previamente el estado de `__EFMigrationsHistory`:

```powershell
powershell -ExecutionPolicy Bypass -File .\deploy-hostinger-db.local.ps1 -WithMigrations -SkipChatService
```

No usar seeds para cambios normales de código.

## Verificación remota

```bash
cd /root/ventamap-local
docker compose -f docker-compose.hostinger.yml ps
docker compose -f docker-compose.hostinger.yml logs --tail 100 ventamap-web
docker compose -f docker-compose.hostinger.yml logs --tail 100 ventamap-chat
curl -I http://127.0.0.1:8080
curl -I http://127.0.0.1:8081
```

## Base de datos

Los cambios de columnas agregados por la aplicación se crean al iniciar mediante `EnsureColumnAsync`. No reemplazar el volumen de MySQL ni crear una base nueva.

Antes de usar migraciones, revisar los logs y `__EFMigrationsHistory`; si aparece `Table already exists`, detenerse y no insistir con el rebuild.

## Incidente a evitar

No ejecutar:

```bash
cd /root/ventagram
docker compose ...
```

Ese directorio contiene un proyecto `Ventagram` incompatible con los namespaces y la estructura de VentaMap. Copiar archivos de `VentaMap.Web` allí provoca errores masivos de compilación.
