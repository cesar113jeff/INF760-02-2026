# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**Lee primero `AGENTS.md`** (raíz): es la fuente de verdad del proyecto (reglas de negocio, flujo de compras, roles/permisos, API, despliegue, decisiones pendientes). Este archivo solo resume lo necesario para trabajar rápido; si algo contradice a `AGENTS.md` o a `docs/logica-arquitectura-db.md`, prevalecen ellos.

FarmaSys: inventario por lote, ventas (POS), caducidad, compras con aprobación y pagos/caja para la farmacia FarmaPotosí (Bolivia). Interfaz y mensajes en español. Rama actual de trabajo: `feature/contabilidad` (desde `feature/pagos`; ninguna fusionada a `main`). Último commit con todo el trabajo: `15b878b` (contabilidad, nota de venta, FEFO obligatorio, tarjeta con terminal POS y abastecimiento con acta). Migraciones 0001–0005 aplicadas en `farmasys_dev`.

## Comandos

```bash
# Frontend (desde frontend/; el backend debe estar encendido, Vite reenvía /api a localhost:3000)
npm run dev | npm run build | npm run preview      # no hay linter, typecheck ni tests

# Backend (desde backend/)
npm run dev                                         # node --watch, http://localhost:3000/api/health
npm run db:reset                                    # borra y recrea la BD con schema.sql + seed.sql
TEST_DATABASE_URL=postgres://postgres@localhost:5432/farmasys_test npm test   # BD DESECHABLE: se recrea entera
cd backend && node --test --test-concurrency=1 test/api.test.js               # un solo archivo de pruebas

# Base de datos (desde la raíz; cada archivo .sql empieza con SET client_encoding TO 'UTF8')
psql -d farmasys_test -v ON_ERROR_STOP=1 -f database/schema.sql
psql -d farmasys_test -v ON_ERROR_STOP=1 -f database/seed.sql
psql -d farmasys_test -v ON_ERROR_STOP=1 -f database/tests.sql   # 183 verificaciones, transacción revertida

# Empaquetar release (Windows)
node deploy/package-release.js --version x.y.z
```

Entorno local: PostgreSQL 18 en `localhost:5432` sin contraseña. **La base `farmasys` pertenece a un prototipo anterior y NO debe tocarse**; el desarrollo usa `farmasys_dev` (`backend/.env`, ignorado por git). Usuarios del seed: `maria.admin`, `luis.regente`, `ana.ventas`.

## Arquitectura (visión general)

- **La regla vive en la BD y la API la invoca.** `database/schema.sql` impone con triggers/funciones: aprobador solo ADMINISTRADOR, lote solo de compra aprobada, venta solo con turno abierto, línea de venta solo de lote vendible y sobre el precio mínimo, descuento de lote + kardex + total en el `INSERT` de `detalle_venta`, kardex inmutable, pagos/caja. Funciones a usar desde el backend: `fn_anular_venta`, `fn_ajustar_lote`, `fn_baja_lote`, `fn_cambiar_precio_lote`, `fn_confirmar_pago_qr`, `fn_registrar_asiento_manual`, `fn_revertir_asiento`. **Contabilidad** (sección 10 de `schema.sql`): cada operación genera su asiento del Libro Diario por trigger; no los generes desde el backend. Un cambio de esquema nuevo va en `schema.sql` **y** en una migración `database/migrations/NNNN_*.sql`. Los `RAISE EXCEPTION` llegan al cliente como 422 con su mensaje. **No dupliques esas reglas en backend ni frontend**; el backend añade solo autenticación, RBAC (`requireRole`), validación de entrada, tolerancia de costo al recibir y alertas (cron diario).
- **Backend** (`backend/src`): Express 5 + `pg`; un módulo por característica en `modules/*.routes.js`; `config`, `middlewares`, `utils` como núcleo. Respuestas `{ ok, data, ...meta }` / `{ ok: false, message }`. También sirve el frontend compilado (mismo origen, sin CORS). Pruebas de API contra PostgreSQL real en `backend/test/` (`api.test.js`, `static.test.js`, `helpers.js`).
- **Frontend** (`frontend/src`): Vue 3 `<script setup>`, Pinia, Vue Router (vistas lazy, guardas por rol solo como UX). `api/client.js` (fetch + token JWT en `localStorage` + errores) y `stores/app.js` (copia local transformada; tras cada operación vuelve a pedir lo que cambió). Sin datos simulados ni reglas de negocio en el navegador; los rechazos del servidor se muestran tal cual (`store.attempt(...)` asíncrono; `attemptLocal` solo para el carrito). Dashboard/informes los calcula el servidor.
- **Modelo:** el lote es el eje; el stock se deriva (`v_stock_actual`), costo y precio pertenecen al lote, el POS vende con FEFO obligatorio (lote que vence primero; bloqueo a 7 días del vencimiento, `docs/fefo-venta.md`), y el auxiliar nunca recibe costos (`/pos/lotes`).
- **Despliegue** (`deploy/windows/*.ps1`, Windows PowerShell 5.1): conservar la codificación UTF-8 **con BOM** al editarlos. `FARMASYS_REHEARSAL=1` los ejecuta sin Administrador. Migraciones en `database/migrations/*.sql` (registro en `schema_migrations`). Instalación nueva usa `schema.sql` + `init.sql` y `backend/scripts/create-admin.js`, **nunca** `seed.sql`.

## Convenciones

- Moneda `Bs` con 2 decimales; colores/utilidades en `frontend/src/style.css` (`@theme`); no introducir datos genéricos/`.demo`.
- Consultas parametrizadas, `express-validator`, bcrypt. Borrado lógico (`activo`) en empleado, usuario, producto y proveedor.
- Fuera de alcance salvo petición expresa: facturación oficial (SIN) e integración automática con banco/pasarela.
