# AGENTS.md — FarmaSys

Sistema de inventario, ventas y control de caducidad para la farmacia independiente **FarmaPotosí** (Potosí, Bolivia). Se trata como un sistema real, no como una demo genérica: cada decisión debe poder sostenerse en una farmacia en operación.

## Estado actual

- **Base de datos:** implementada y probada en `database/` (ver abajo).
- **Frontend (Vue 3):** conectado a la API real. `frontend/src/api/client.js` (fetch + token + errores) y `frontend/src/stores/app.js` (copia local de lo mostrado, transformada a la forma de las vistas; tras cada operación vuelve a pedir lo que cambió). **Ya no hay datos simulados ni reglas de negocio en el navegador**: todo lo valida el servidor/BD y el mensaje de rechazo se muestra tal cual (`store.attempt(...)`, asíncrono; `store.attemptLocal(...)` solo para el carrito).
- **Backend:** implementado en `backend/` (Express 5 + `pg`), con 89 pruebas de API contra PostgreSQL real (incluye el servidor de la aplicación web). No hay tests automáticos del frontend.
- **Despliegue preparado y ensayado** (`deploy/`, `docs/despliegue.md`): instalación en el servidor de la farmacia (Windows) con un solo script. El ciclo completo (instalar, actualizar con migración, actualizar de nuevo, migración que falla, volver atrás, restaurar respaldos, renovar certificado HTTPS, desinstalar) se ensayó **de verdad** contra un PostgreSQL temporal y una carpeta temporal en modo ensayo (`FARMASYS_REHEARSAL=1`). **Lo único no probado es lo que exige Administrador:** registrar la tarea programada `FarmaSys-API` y la del respaldo, y la regla del cortafuegos; probarlo una vez en el servidor real (o en un Windows de prueba) antes de dejarlo en producción.
- Estructura: `frontend/` (app Vue), `backend/` (API REST), `database/` (SQL), `deploy/` (instalación), `docs/` (documentación; ya reflejan el modelo v2). Los comandos npm se ejecutan dentro de `frontend/`.
- `FarmaSys-old/` (prototipo anterior "Farmarket") ya no está en el disco; nunca fue fuente de verdad.
- **Entorno local de esta PC:** PostgreSQL 18 en `localhost:5432` (acceso de confianza, sin contraseña) con varias bases de otros proyectos. **La base `farmasys` ya existía con el esquema del prototipo anterior y NO debe tocarse**; esta versión usa **`farmasys_dev`** (`backend/.env` → `DATABASE_URL=postgres://postgres@localhost:5432/farmasys_dev`, `.env` está ignorado por git). Para recrearla: `psql -U postgres -c "DROP DATABASE farmasys_dev" -c "CREATE DATABASE farmasys_dev"` y cargar `schema.sql` + `seed.sql`. Los `.sql` empiezan con `SET client_encoding TO 'UTF8'` (psql en Windows usa WIN1252 si no).
- **Primer arranque completo:** ver "Backend" y "Frontend" abajo. Los 3 usuarios del `seed.sql` (`maria.admin`, `luis.regente`, `ana.ventas`) usan la contraseña de desarrollo indicada en el propio seed; cámbiala antes de usar datos reales.
- **Pagos (rama `feature/pagos`, aislada de `main`):** pago por método y venta (efectivo con cambio, QR, tarjeta, pago mixto), QR con confirmación manual auditada y conciliación, devoluciones al anular, movimientos de caja y cierre de turno con arqueo a ciegas. Reglas en `database/schema.sql` (sección 5b y 8.6), API en `backend/src/modules/pagos.routes.js` + `ventas.routes.js`, pantallas `components/pos/*` y `views/CajaView.vue`. **Banco simulado** (solo desarrollo, `BANCO_SIMULADO=1`, prohibido en producción): el cobro QR muestra un QR único por orden (`GET /pagos/:id/qr`) que un celular de la misma red abre (`/banco/:codigo?t=token`, `backend/src/modules/banco.routes.js`); al pagar confirma con `fn_confirmar_pago_qr` (N° de operación `SIM-…`) y el cajero ve el cobro confirmado solo. `PUBLIC_URL` fija la dirección del celular; si falta se detecta la IP de la PC. Con la red compartida del celular: abrir el puerto en el cortafuegos de Windows (`New-NetFirewallRule -DisplayName "FarmaSys dev" -Direction Inbound -Protocol TCP -LocalPort 3000 -Action Allow -Profile Any`). Investigación de respaldo: `docs/investigacion-pagos-qr.md`. **Nota de venta** (no es factura): ticket imprimible en rollo de 80/58 mm (`components/sales/NotaVenta.vue`) con emisor (`EMISOR_*` en `.env`, `GET /api/config`), documento del comprador (`venta.cliente_tipo_doc`/`cliente_doc`), importe en letras y forma de pago con su N° de transacción. En modo demo, botones de datos aleatorios (`utils/demo.js`) y N° de operación QR `SIM-<12 dígitos>`. Documentación: `docs/nota-venta.md` (implementación) y `docs/investigacion-factura.md` (investigación). **Tarjeta:** terminales POS de Red Enlace (`terminal_pos`, `/api/terminales`), voucher completo en `pago`, cierre de lote por terminal en el arqueo (`cierre_lote_tarjeta`) y un punto único de integración (`backend/src/modules/terminal.service.js`; hoy solo simulado). Migración `0004_tarjeta_terminal.sql`. Documentación: `docs/pagos-tarjeta.md` y `docs/investigacion-pagos-tarjeta.md`. **La facturación oficial (SIN) y la integración automática con un banco/pasarela siguen fuera de alcance.**

- **Contabilidad (rama `feature/contabilidad`, desde `feature/pagos`):** Libro Diario, Libro Mayor, balance de comprobación y ventas/utilidad por vendedor, solo para la administradora (`/contabilidad`, `views/ContabilidadView.vue`, API `backend/src/modules/contabilidad.routes.js`). Los asientos los genera **la BD** con cada operación (sección 10 de `schema.sql`; migración `database/migrations/0001_contabilidad.sql`, que además asienta las operaciones previas): venta cobrada (IVA 13 % y IT 3 %, tasas en `configuracion`), anulación, devolución, recepción de lotes, bajas/mermas/ajustes, movimientos de caja y diferencias de arqueo. La administradora registra asientos manuales (gastos, sueldos, pagos a proveedores, capital) y los revierte con contraasiento. Informes en PDF (impresión del navegador) y CSV. Investigación: `docs/investigacion-contabilidad.md`. **Es contabilidad de control interno: validar con un contador** (en especial el IVA de medicamentos).
- **Venta con FEFO obligatorio** (también en `feature/contabilidad`): se vende solo del lote que vence primero; un lote deja de venderse 7 días antes de vencer (`dias_bloqueo_venta`). En el carrito la cantidad se puede escribir a mano y se reparte por lote. Los productos sin stock se ocultan en el POS salvo al buscar. Migración `0003_fefo_obligatorio.sql`. Ver `docs/fefo-venta.md`.
- **Abastecimiento (proveedores, orden de compra, envío y acta de recepción)** (también en `feature/contabilidad`, migración `0005_proveedor_orden_recepcion.sql`): proveedor acreditado con autorización sanitaria (vencida = no admite pedidos), regente y condiciones comerciales; orden de compra `OC-AAAA-NNNN` con fecha esperada, condiciones de pago y bonificación; estado `ENVIADA` (en tránsito, con aviso de atraso); recepción técnica con acta `AR-AAAA-NNNN` (aceptado/rechazado con motivo, registro sanitario, cadena de frío de 2 a 8 °C que bloquea fuera de rango, vencimiento mínimo de 180 días que solo advierte); orden y acta imprimibles en A4. El regente registra y edita proveedores. Ver `docs/proveedores-compras.md` y `docs/investigacion-proveedores-compras.md`.
- **Estado de git (03/12/2026):** todo está en el commit `15b878b` de la rama **`feature/contabilidad`** (creada desde `feature/pagos`; ninguna fusionada a `main`; sin push). Migraciones 0001–0005 aplicadas y registradas en `farmasys_dev`. Verificado: 183 verificaciones SQL, 89 pruebas de API y build del frontend.

## Stack y comandos

Vue 3 (`<script setup>`), Vite 8, Pinia, Vue Router 5 (history, vistas lazy), Tailwind CSS 4 (`@import "tailwindcss"`), `lucide-vue-next`, `@heroicons/vue`, `qrcode`. Destino: Node.js + Express 5 + PostgreSQL (`pg`), JWT + bcrypt, express-validator.

Ejecutar desde `frontend/` (el backend debe estar encendido; en desarrollo Vite reenvía `/api` a `http://localhost:3000`, configurable con `VITE_PROXY_TARGET`, o `VITE_API_URL` para un build sin proxy; ver `frontend/.env.example`):

| Comando | Acción |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build a `dist/` |
| `npm run preview` | Previsualizar el build |

No hay linter, typecheck ni tests configurados.

## Documentación (fuente de verdad, en `docs/`)

| Archivo | Contenido |
|---|---|
| `logica-arquitectura-db.md` | **Modelo de datos de referencia v2** (24 tablas, 3FN, reglas e integridad). Antes `loica-…` (typo corregido). |
| `fefo-venta.md` | Venta con FEFO obligatorio, bloqueo a 7 días y cantidad manual en el carrito |
| `nota-venta.md`, `investigacion-factura.md` | Nota de venta imprimible (no es factura) y su investigación |
| `pagos-tarjeta.md`, `investigacion-pagos-tarjeta.md` | Cobro con tarjeta: terminal POS Red Enlace, voucher, cierre de lote, terminal simulada |
| `proveedores-compras.md`, `investigacion-proveedores-compras.md` | Proveedor acreditado, orden de compra, envío, recepción con acta |
| `investigacion-contabilidad.md` | Libro Diario / Libro Mayor en Bolivia: estructura, IVA/IT, inventario permanente, asientos de FarmaSys y fuentes |
| `despliegue.md` | Guía de instalación, respaldos, HTTPS, actualización y operación en el servidor de la farmacia |
| `casos-de-uso.md` | 3 actores, 19 casos de uso, historias HU-01..10, trazabilidad |
| `requerimientos.md` | Levantamiento de requerimientos, matriz normativa, historias US-01..10 |
| `logica-interfaz.md` | Scrum vs prototipos, pantallas, backlog, sprint 1 |
| `marco-teorico.md` | Marco teórico, tecnología, normativa |

Los documentos ya reflejan el modelo v2; si algo contradice a `logica-arquitectura-db.md` o a este archivo, prevalecen estos.

## Roles y permisos

Roles: `ADMINISTRADOR`, `REGENTE`, `AUXILIAR` (mismos nombres en BD, API y frontend).

| Función | Administrador | Regente | Auxiliar |
|---|:-:|:-:|:-:|
| Crear/editar productos y categorías | ✔ | solicita alta | — |
| Registrar y editar proveedores | ✔ | ✔ | — |
| Activar/desactivar proveedores | ✔ | — | — |
| Enviar la orden de compra al proveedor | ✔ | ✔ | — |
| Crear pedido de compra | ✔ | ✔ | — |
| **Aprobar/rechazar pedido, fijar precios del lote** | ✔ | — | — |
| Ver margen, stock, rotación y vencimientos por línea del pedido | ✔ | ✔ | — |
| Recibir mercadería (crear lote) | ✔ | ✔ | — |
| Ajustes, bajas de lotes vencidos, kardex, alertas | ✔ | ✔ | — |
| Vender (POS) y consultar inventario | ✔ | — | ✔ |
| Usuarios, reportes, informes de desempeño | ✔ | — | — |
| **Contabilidad:** Libro Diario, Libro Mayor, balance, utilidad por vendedor, asientos manuales | ✔ | — | — |

La seguridad real está en el servidor; las guardas del router solo mejoran la experiencia.

## Reglas de negocio (obligatorias)

1. **El lote es el eje del sistema.** No existe stock fuera de un lote, y no existe lote sin compra que lo respalde.
2. **El stock de un producto se deriva** de la suma de `lote.cantidad_actual` de lotes vigentes, ubicados y dentro del plazo de venta. No se guarda `stock` en `producto`. El regente o administrador confirma el estante luego de la recepción. [Ubicaciones y flujo de ingreso](docs/estantes-inventario.md)
3. **Costo y precio pertenecen al lote**, no al producto. Cada lote tiene `costo_unitario`, `precio_minimo` y `precio_venta`, con `precio_venta >= precio_minimo >= costo_unitario` (nunca vender con pérdida). **`precio_minimo = costo_unitario` (decidido).** El precio puede subirse por encima del mínimo; cada cambio queda en un historial.
4. **Solo el administrador** crea productos y aprueba pedidos, porque define rentabilidad. El regente no fija precios.
5. **Solo se vende de un lote existente, vigente (no vencido, no dado de baja) y con unidades.** Sin lote no hay venta. `detalle_venta` guarda `lote_id` y el `precio_unitario` congelado al momento de vender.
6. **FEFO obligatorio (decidido 02/12/2026, reemplaza al FEFO sugerido):** de cada producto solo se vende el lote vendible que vence primero; el siguiente se usa cuando aquel se agota, también dentro de la misma venta (9 del antiguo + 1 del nuevo). Un lote deja de venderse `dias_bloqueo_venta` días antes de vencer (7, en `configuracion`). Lo impone `fn_detalle_venta_validar`. Detalle: `docs/fefo-venta.md`.
7. **Toda venta ocurre en un turno `ABIERTO`** y queda asociada al usuario autenticado.
8. **Kardex inmutable** (`movimiento_stock`): entradas, salidas y ajustes con motivo y usuario. Venta + descuento de lote + kardex son **una sola transacción** con bloqueo de fila sobre el lote.
9. **Borrado lógico** (`activo`) en empleado, usuario, producto y proveedor. No hay `DELETE` físico sobre ellos.
10. `fecha_vencimiento` debe ser posterior a la fecha de compra; `0 <= cantidad_actual <= cantidad_inicial`.
11. El inventario previo al sistema se carga con una compra de tipo `INVENTARIO_INICIAL` (proveedor no obligatorio), no con un proveedor ficticio.
12. El sistema es de control interno y **no sustituye la facturación oficial** ni los libros de control exigidos por la Ley 1737.

## Flujo de compras (aprobado)

1. El administrador mantiene el catálogo. Si falta un medicamento, el regente deja una *solicitud de alta* (tabla `solicitud_producto`) y no puede pedir productos inexistentes.
2. El regente (o el administrador) crea la **orden de compra** (N° `OC-AAAA-NNNN`, que asigna la BD) con proveedor acreditado, productos, cantidades, bonificación, costo estimado, fecha de entrega esperada y condiciones de pago → estado `PENDIENTE_APROBACION`. Si la autorización sanitaria del proveedor está vencida, la BD rechaza el pedido. Cada línea muestra margen, stock actual, rotación y vencimientos próximos, visibles para administrador **y regente**.
3. El administrador **aprueba** (fijando `precio_minimo` y `precio_venta` por línea) o **rechaza** con motivo.
4. Aprobada, la orden se **envía** al proveedor (`POST /compras/:id/enviar` → `ENVIADA`, en tránsito; sin stock todavía). Al llegar la mercadería, el regente hace la **recepción técnica con acta** (`AR-AAAA-NNNN`): por línea, lo aceptado y lo rechazado con su motivo, el registro sanitario y, en cadena de frío, la temperatura (2 a 8 °C). Un lote que vence antes de 180 días se acepta con advertencia. Solo lo aceptado crea el lote. Detalle: `docs/proveedores-compras.md`. Del lote aceptado registra lo físico: `nro_lote`, `fecha_vencimiento`, cantidad recibida. Se crea el lote con los precios aprobados y el movimiento de entrada en el kardex. **Un solo lote por línea en cada recepción** (la API lo rechaza con 422); una recepción parcial posterior puede crear otro lote de la misma línea. La interfaz propone el `nro_lote` (`L<AAMMDDHHmm>-<n>`) y el `nro_factura` (`FAC-<AAAAMMDD>-<HHmm>`), ambos editables.
5. Estados de `compra`: `PENDIENTE_APROBACION → APROBADA → ENVIADA → RECIBIDA` (también `PARCIAL`, `RECHAZADA`, `CANCELADA`). Campos de auditoría: `solicitado_por`, `aprobado_por`, `fecha_aprobacion`, `motivo_rechazo`. `detalle_compra` distingue `cantidad_pedida` y `cantidad_recibida`.
6. **Costo real distinto del aprobado:** se admite una tolerancia pequeña; si se excede, requiere nueva aprobación del administrador. **Recepción parcial:** el pedido queda `PARCIAL` y se completa después o se cierra con lo recibido.
7. Un lote solo puede nacer de una compra `ENVIADA`, `PARCIAL` o `RECIBIDA` (el inventario inicial, también de una `APROBADA`).

## Modelo de datos objetivo

Base: las 14 tablas de `docs/logica-arquitectura-db.md` (`ROL, EMPLEADO, USUARIO, CATEGORIA, PROVEEDOR, PRODUCTO, TURNO, COMPRA, DETALLE_COMPRA, LOTE, VENTA, DETALLE_VENTA, MOVIMIENTO_STOCK, ALERTA`) con estas enmiendas:

- `producto`: solo identidad (nombre, principio activo/concentración, forma, presentación, categoría, código de barras único, requiere receta, `stock_minimo`). Sin precios ni stock.
- `proveedor`: compañías farmacéuticas/distribuidoras; NIT único, contacto, `activo`. Sin contadores ni estado en texto.
- `lote`: `producto_id`, `detalle_compra_id` (N lotes por línea de compra, p. ej. si llegan dos lotes del mismo producto; el proveedor se obtiene por tránsito lote → línea → compra → proveedor), `nro_lote`, `fecha_vencimiento`, cantidades, `costo_unitario`, `precio_minimo` (CHECK = costo), `precio_venta`, `recibido_por`, `estado` almacenado `VIGENTE/BAJA`; `AGOTADO/VENCIDO/POR_VENCER_*` se derivan en la vista `v_lote`. `UNIQUE(producto_id, nro_lote)`.
- Nuevas: `lote_precio_historial`, `solicitud_producto`, `configuracion` (tolerancia de costo %, días de alerta).
- `movimiento_stock` agrega `causa` (`COMPRA, VENTA, ANULACION_VENTA, AJUSTE_INVENTARIO, MERMA, BAJA_VENCIMIENTO`) y `saldo_lote`. `alerta` agrega el tipo `VENCIDO`.
- Vistas: `v_lote`, `v_stock_actual` (solo lotes vendibles), `v_lotes_por_vencer` (≤ 90 días y vencidos), `v_ventas_hoy`, `v_detalle_compra_recepcion` (recibido vs pedido), `v_producto_estadisticas` (ventas 30 d, cobertura, lotes por vencer, último costo/margen: la consulta que ven administrador y regente al decidir un pedido).
- **Un lote es vendible** si `estado = 'VIGENTE'`, `cantidad_actual > 0` y `fecha_vencimiento > hoy` (el día de vencimiento ya no se vende).

### Base de datos implementada (`database/`)

| Archivo | Contenido |
|---|---|
| `schema.sql` | Tablas, `CHECK`, índices, vistas y reglas en el motor (triggers/funciones) |
| `seed.sql` | Datos de desarrollo con fechas relativas a hoy; pasa por las mismas reglas |
| `tests.sql` | 183 verificaciones de reglas (incluye pagos, caja y contabilidad); corre en una transacción que se revierte |

Las reglas críticas las impone PostgreSQL, no solo la aplicación: aprobador solo `ADMINISTRADOR`; aprobar exige precio de venta en todas las líneas; lote solo desde compra aprobada y no vencido; venta solo con turno abierto del mismo empleado; línea de venta solo de lote vendible, con stock y sin bajar del precio mínimo; el `INSERT` en `detalle_venta` descuenta el lote, asienta el kardex y suma el total; kardex y líneas de venta inmutables. Funciones: `fn_anular_venta`, `fn_ajustar_lote`, `fn_baja_lote`, `fn_cambiar_precio_lote` (validan rol, motivo y dejan rastro). El backend debe usar estas funciones y no replicar la lógica.

Cargar y probar (PostgreSQL 14+, base nueva):

```bash
createdb farmasys_test
psql -d farmasys_test -v ON_ERROR_STOP=1 -f database/schema.sql
psql -d farmasys_test -v ON_ERROR_STOP=1 -f database/seed.sql
psql -d farmasys_test -v ON_ERROR_STOP=1 -f database/tests.sql
```

Instalación nueva (producción): `schema.sql` + `init.sql` (roles y parámetros, idempotente) y el primer administrador con `backend/scripts/create-admin.js`. **No** usar `seed.sql` (es solo desarrollo). La zona horaria de la base debe ser la de la farmacia (`ALTER DATABASE … SET timezone`), porque `CURRENT_DATE` decide qué lotes están vencidos.

## Conexión frontend ↔ API

- El token JWT se guarda en `localStorage` (`farmasys-token`); al recargar, el router recupera la sesión con `GET /auth/me`. Un `401` (token vencido o usuario desactivado) cierra la sesión y lleva al login.
- Carga por rol (`loadAll`): todos cargan categorías, productos y directorio de nombres (`/usuarios/directorio`); administrador y regente, además lotes, compras, proveedores, kardex y solicitudes; administrador y auxiliar, ventas y turno. El auxiliar recibe solo lotes vendibles **sin costos** (`/pos/lotes`).
- Listas grandes: productos se recorren por páginas; kardex y ventas cargan las 100 más recientes. Detalles bajo demanda: `purchaseDetail`, `saleDetail`, `lotHistory`. Estadísticas por producto (`statsOf`) con caché que se limpia al cambiar el inventario.
- Dashboard e informes los calcula el servidor (`/reportes/*`); el frontend ya no suma ventas.
- Alertas de la pantalla "Alertas" y el contador del menú se derivan de los lotes/productos cargados (siempre al día); el cron del backend genera además registros en la tabla `alerta`.
- Pendiente de interfaz: paginación y filtros del lado del servidor en Kardex/Ventas cuando el volumen lo pida, pantalla para marcar alertas como leídas y cambio de contraseña propia (el store ya tiene `changePassword`).

## Pantallas y flujos del frontend (v2)

- **Productos** (`ProductosView`): catálogo sin precios ni stock; solo el administrador crea/edita (formulario mínimo de identidad, datos farmacéuticos opcionales). El regente envía *solicitudes de alta*; el administrador las atiende desde la misma pantalla.
- **Compras y pedidos** (`PurchasesView` + `components/purchases/`): lista por estado; `PurchaseForm` (pedido con estadísticas por producto), `PurchaseReview` (el administrador fija precios y aprueba/rechaza con margen y utilidad en vivo), `ReceptionForm` (recepción técnica con acta: aceptado con lote, vencimiento y costo de factura, rechazado con motivo, registro sanitario y temperatura; admite recepción parcial y varios lotes por línea), `PurchaseOrderDoc` y `ReceiptActaDoc` (orden y acta imprimibles en A4). `ProductStats` muestra stock, rotación 30 días, cobertura, vencimientos próximos y último costo/precio/margen a administrador y regente.
- **Lotes**: costo (= precio mínimo), precio, margen, marca FEFO; solo el administrador cambia el precio (nunca bajo el costo) y queda historial.
- **Punto de venta** (`POSView`): una tarjeta por **producto** que muestra el lote del que sale la próxima unidad (FEFO obligatorio). Si la venta agota ese lote, la unidad siguiente sale del lote nuevo: aviso al vendedor y, en el carrito, el reparto por lote con "lote nuevo: tómalo aparte". Sin lote vendible la tarjeta queda bloqueada ("Sin lote disponible"). Exige turno abierto. Ver `docs/fefo-venta.md`.
- **Cobro y caja** (rama `feature/pagos`): el botón "Cobrar" abre `PaymentDialog` (uno o varios métodos; efectivo con cambio; tarjeta con los datos del voucher de la terminal POS: terminal, marca, tipo, lectura, últimos 4, autorización, lote y trace; en la demo, una terminal simulada que aprueba o rechaza). Un QR queda como cobro pendiente (`PendingChargeModal`: vigencia, N° de operación del banco, cobrar el saldo con otro método o cancelar la venta). "Caja y cierre de turno" (`CashDialog`) registra ingresos/retiros y cierra con conteo a ciegas y el cierre de lote de cada terminal POS. El administrador concilia cobros, registra devoluciones y revisa arqueos en `CajaView` (`/caja`), donde también registra las terminales POS (pestaña "Terminales POS").
- **Ventas**: líneas por lote con precio congelado; solo el administrador anula (con motivo) y el stock vuelve a sus lotes.
- **Inventario, Kardex, Alertas, Dashboard, Reportes** calculan todo desde lotes y ventas (sin cifras fijas); el stock cuenta solo lotes vendibles.
- Permisos de ruta: `frontend/src/router/index.js` y `components/layout/Sidebar.vue` (roles `ADMINISTRADOR`, `REGENTE`, `AUXILIAR`).

## Backend (`backend/`)

Express 5 + `pg` + JWT/bcrypt + express-validator + helmet + CORS + rate limit en login. Módulos por característica en `src/modules/*.routes.js`; núcleo en `src/config`, `src/middlewares`, `src/utils`.

Cómo arrancar (PostgreSQL 14+):

```bash
createdb farmasys
psql -d farmasys -f database/schema.sql && psql -d farmasys -f database/seed.sql   # o: npm run db:reset (borra y recrea)
cd backend && npm install && cp .env.example .env   # edita DATABASE_URL y JWT_SECRET (≥ 32 caracteres)
npm run dev                                          # http://localhost:3000/api/health
TEST_DATABASE_URL=postgres://.../farmasys_test npm test   # base DESECHABLE: se recrea entera
```

Principios: **la regla vive en la BD y la API la invoca**. Los triggers/funciones validan rol, turno, lote vendible, precio mínimo y kardex; los errores `RAISE EXCEPTION` llegan como 422 con su mensaje. La API añade lo que la BD no puede: autenticación, RBAC por endpoint (`requireRole`), validación de entrada, la tolerancia de costo al recibir (`configuracion.tolerancia_costo_pct`) y las alertas automáticas (cron diario + `POST /api/alertas/generar`, idempotente). El precio de una línea de venta sale del lote, nunca del cliente. Respuestas `{ ok, data, ...meta }` / `{ ok: false, message }`.

| Módulo | Endpoints principales | Roles |
|---|---|---|
| Auth | `POST /auth/login`, `GET /auth/me`, `POST /auth/password` | todos |
| Usuarios | `GET/POST /usuarios`, `PATCH /usuarios/:id/activo` | administrador |
| Catálogo | `GET/POST /categorias`; `GET/POST/PUT /productos`, `PATCH /productos/:id/activo`, `GET /productos/:id/estadisticas`; `/solicitudes-producto` (+`/atender`, `/rechazar`) | lectura todos; escribe administrador; solicita regente; estadísticas administrador y regente |
| Proveedores | `GET/POST/PUT /proveedores`, `PATCH …/activo` | administrador y regente consultan, registran y editan; solo el administrador activa o desactiva |
| Compras | `GET/POST /compras`, `POST /compras/:id/{aprobar,rechazar,cancelar,recepcion,cerrar}` | administrador y regente; aprobar/rechazar solo administrador |
| Lotes | `GET /lotes`, `GET /lotes/ubicaciones`, `PATCH /lotes/:id/{ubicacion,precio}`, `POST /lotes/:id/{ajuste,baja}` | administrador y regente; precio solo administrador |
| Kardex | `GET /kardex` (solo lectura, inmutable) | administrador y regente |
| POS | `GET /pos/lotes`, `/turnos/{actual,abrir,cerrar}`, `POST /ventas`, `GET /ventas`, `POST /ventas/:id/anular` | administrador y auxiliar; anular solo administrador |
| Alertas e informes | `/alertas`, `/reportes/{dashboard,ventas,inventario}` | alertas administrador y regente; informe de ventas administrador (incluye cobrado por método) |
| Contabilidad | `GET /contabilidad/{cuentas,diario,mayor,balance,ventas-vendedor}`, `GET /contabilidad/asientos/:id`, `POST /contabilidad/asientos`, `POST /contabilidad/asientos/:id/revertir`, `POST/PATCH /contabilidad/cuentas` | solo administrador |
| Pagos y caja | `POST /ventas` (con `pagos`), `POST /ventas/:id/{pagos,cancelar}`; `GET /pagos`, `GET /pagos/:id`, `POST /pagos/:id/{confirmar,cancelar,conciliar}`; `GET /devoluciones`, `POST /devoluciones/:id/realizar`; `POST /turnos/{movimientos,cerrar}`, `GET /turnos`, `GET /turnos/:id/cierre` | vender y cobrar: administrador y auxiliar; conciliar, devoluciones e historial de turnos: solo administrador |

Pagos: el QR se confirma con el N° de operación del banco (el sistema no genera el QR bancario ni consulta al banco; queda listo para una pasarela futura: `fn_confirmar_pago_qr` es el único punto de entrada). Pendiente en el backend: auditoría de intentos de acceso, integración automática con el banco, redondeo del efectivo (decisión abierta) y facturación. Recuperación de contraseña por el administrador del servidor: `node scripts/reset-password.js --username …`.

## Despliegue (`deploy/`, guía completa en `docs/despliegue.md`)

- **Un solo servidor:** el backend sirve también la aplicación web compilada (`env.frontendDist`: `FRONTEND_DIST`, `../web` o `../frontend/dist`) con respaldo a `index.html` para las rutas del router; `/api` desconocido sigue siendo 404/401 JSON. Mismo origen: sin CORS ni proxy. Archivos con hash cacheados 1 año; el resto `no-cache`.
- **Seguridad de arranque:** en `NODE_ENV=production` se rechaza un `.env` con valores de ejemplo (`CAMBIA…`). Helmet **sin** `upgrade-insecure-requests` ni HSTS cuando no hay HTTPS (en LAN por HTTP rompería la carga); con HTTPS (`TLS_PFX_FILE`/`TLS_PFX_PASSPHRASE` o `TLS_CERT_FILE`/`TLS_KEY_FILE`) se activan. Ante `uncaughtException` el proceso sale y el servicio lo reinicia.
- **Empaquetar** (en Windows): `node deploy/package-release.js --version x.y.z` → `release/FarmaSys-x.y.z/` y `.zip` (frontend compilado, backend con dependencias de producción, SQL, scripts). `release/` y `dist/` no se versionan.
- **Scripts de Windows** (`deploy/windows/*.ps1`, Windows PowerShell 5.1, UTF-8 **con BOM**: conservarlo al editarlos): `install.ps1` (BD y usuario propios con clave aleatoria, esquema, `.env` protegido, primer administrador, servicio, respaldo diario, cortafuegos, comprobación), `service.ps1` (tarea programada `FarmaSys-API` con reinicio automático y registro en `logs\api.log`), `backup.ps1` (pg_dump verificado, retención, falla con exit 1 y sin dejar archivo parcial), `restore.ps1` (guarda antes el estado actual), `update.ps1` (respaldo previo, reemplazo conservando `.env`, migraciones de `database/migrations/*.sql` registradas en `schema_migrations`), `new-certificate.ps1` (HTTPS autofirmado), `uninstall.ps1` (nunca borra BD ni respaldos).
- **Modo ensayo:** con la variable `FARMASYS_REHEARSAL=1` los scripts corren sin Administrador y sin registrar tareas ni cortafuegos (el servicio se lanza como proceso normal); `install.ps1` acepta `-PgSuperPassword` y `-AdminPassword` (SecureString) para ejecutarse sin preguntas. Hallazgos del ensayo ya corregidos: los grupos se asignan por **SID** (en Windows en español `BUILTIN\Administrators` no existe), la comprobación HTTPS fuerza TLS 1.2 y usa un validador compilado (el bloque de script falla en PowerShell 5.1), la carpeta de respaldos queda en `BACKUP_DIR` del `.env`, `restore.ps1` recrea el esquema vacío antes de restaurar, y el `.env` se escribe sin BOM.
- Mejora pendiente: la tipografía viene de Google Fonts (sin internet usa una del sistema); alojarla localmente para independencia total.

## Convenciones

- Vistas en `frontend/src/views/` (una por ruta, lazy), componentes en `frontend/src/components/{layout,ui}`, estado en `frontend/src/stores/`.
- Colores y utilidades en `frontend/src/style.css` (`@theme`): primario verde azulado, clases `.btn-primary`, `.btn-secondary`, etc. Moneda: `Bs` con 2 decimales. Idioma de la interfaz: español.
- Validar en el servidor: consultas parametrizadas, `express-validator`, RBAC por endpoint, contraseñas con bcrypt.
- Respuesta API estándar: `{ ok, data, total, page, limit }` / `{ ok: false, message }`.
- No introducir datos "genéricos" o `.demo` en flujos nuevos; todo dato debe provenir de una entidad real del modelo.

## Fases

1. **Documentación:** ✔ este archivo y `docs/` al día con el modelo v2.
2. **Base de datos:** ✔ hecha (`schema.sql`, `seed.sql`, `tests.sql`, validados en PostgreSQL 18). Los documentos de `docs/` ya reflejan el modelo v2.
3. **Frontend:** ✔ hecho y conectado a la API (login real, todas las pantallas). Pendiente: pruebas automáticas del frontend.
4. **Backend:** ✔ hecho (API, JWT, RBAC, alertas, 89 pruebas).
5. **Despliegue:** ✔ preparado y ensayado (empaquetado, scripts de Windows, respaldos, HTTPS opcional, guía). **Siguiente:** instalación real en el servidor de la farmacia (primera vez con Administrador: confirmar tarea programada, cortafuegos y que el servicio arranque solo tras reiniciar/apagar el equipo) y revisión de seguridad final. **Pagos** implementados en `feature/pagos` (pendiente de fusionar a `main`; validar con el banco el flujo QR real y con un contador la facturación). **Facturación oficial (SIN)** sigue fuera de alcance hasta que el usuario lo pida.

## Decisiones pendientes

Contabilidad: (1) validar con un contador el tratamiento de IVA de medicamentos (posibles exenciones) y el plan de cuentas; (2) los ingresos/retiros de caja van a *Fondos de caja por clasificar* y se reclasifican a mano; (3) el pago a proveedores y la liquidación de tarjetas se registran con asiento manual. Pagos: (1) ¿se redondea el efectivo a monedas de Bs 0,10? (sin fuente boliviana confirmada; hoy no se redondea); (2) integración automática del QR con un banco/pasarela (hoy confirmación manual con N° de operación); (3) facturación SIN. Abastecimiento: (1) ¿convertir los pedidos atrasados y las autorizaciones por vencer en alertas de la campana? (hoy solo se ven en Compras y Proveedores); (2) confirmar con el texto oficial de la RM 0260/2004 el rango de cadena de frío y el procedimiento de recepción. Ninguna otra. Decididas: FEFO obligatorio con bloqueo a 7 días, precio mínimo = costo, vencimiento mínimo al recibir 180 días (solo advierte), regente edita proveedores, estructura de carpetas, flujo de compras con aprobación del administrador.
