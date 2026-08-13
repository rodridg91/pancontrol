# PanControl — Modelo de Datos

**Código:** PC-DAT-001  
**Versión:** 1.2.0  
**Estado:** APROBADO  
**Checkpoint:** 2 – Modelo de Datos  
**Fecha:** 13 de agosto de 2026  
**Base:** PC-DOM-001 v2.1.0 / PC-DOC-001 v1.5.0

## 1. Principios

PostgreSQL como DB. Django como backend, utilizando Custom User Model, autenticación, ORM, permisos y ContentTypes. Toda entidad tenant-aware posee `empresa_id`. Las relaciones deben respetar la Empresa. Eliminación siempre lógica. Entidades persistentes usan `created_at` y `updated_at`.

## 2. Entidades

### Empresa
`id`, `nombre`, `created_at`, `updated_at`. Nombre obligatorio y único globalmente. Sin dirección en MVP.

### Usuario
Custom User Model: `id`, `empresa_id`, `rol_id`, `username`, `email`, `password` gestionado por Django, `nombre`, `created_at`, `updated_at`. Sin `codigo`.

### Rol
`id`, `empresa_id`, `nombre`, permisos N:M de Django, `created_at`, `updated_at`. `UNIQUE(empresa_id, nombre)`.

### Producto
`id`, `empresa_id`, `nombre`, `created_at`, `updated_at`. `UNIQUE(empresa_id, nombre)`.

### Política Comercial
`id`, `empresa_id`, `producto_id`, `modalidad`, `unidad_medida`, `precio`, `condiciones` JSONB/JSONField, `activa`, `created_at`, `updated_at`.

`precio >= 0`. `condiciones` obligatorio, por defecto `{}`. En MVP magnitudes `cantidad`/`valor` y operadores `menor`, `menor_o_igual`, `igual`, `mayor_o_igual`, `mayor`. La condición debe ser completa o `{}`. No existe prioridad; el backend impide políticas activas simultáneamente aplicables. Cambios comerciales generan nueva política e inactivan la anterior.

### Venta
`id`, `empresa_id`, `usuario_id`, `cliente_id` futura/nullable, `fecha`, `estado`, `created_at`, `updated_at`. Estados `BORRADOR`, `CONFIRMADA`, `ANULADA`.

### Detalle de Venta
`id`, `empresa_id`, `venta_id`, `producto_id`, `politica_comercial_id`, `cantidad`, `unidad_medida`, `modalidad`, `monto`, `created_at`, `updated_at`. Cantidad positiva y monto no negativo. Conserva resultado histórico.

### Medio de Pago
`id`, `empresa_id`, `nombre`, `created_at`, `updated_at`. `UNIQUE(empresa_id, nombre)`.

### Detalle de Pago
`id`, `empresa_id`, referencia a una única Venta o Gasto, `medio_pago_id`, `monto`, `created_at`, `updated_at`. Monto positivo.

### Gasto
`id`, `empresa_id`, `usuario_id`, `fecha`, `estado`, `observaciones`, `created_at`, `updated_at`. Estados `BORRADOR`, `CONFIRMADA`, `ANULADA`.

### Detalle de Gasto
`id`, `empresa_id`, `gasto_id`, `categoria_gasto_id`, `concepto`, `cantidad`, `precio_unitario`, `created_at`, `updated_at`. Cantidad positiva y precio unitario no negativo.

### Categoría de Gasto
`id`, `empresa_id`, `nombre`, `created_at`, `updated_at`. `UNIQUE(empresa_id, nombre)`.

### Auditoría
`id`, `empresa_id`, `usuario_id` nullable, `fecha`, `content_type`, `object_id`, `accion`, `cambios` JSONB/JSONField. Acciones iniciales: `CREATE`, `UPDATE`, `ACTIVATE`, `DEACTIVATE`, `CANCEL`. No existe `DELETE` de negocio ni `operacion_id`. Una entrada representa un único registro; `cambios` admite múltiples campos.

## 3. Integridad y aislamiento

Las referencias críticas deben impedir cruces de Empresa:

```text
Usuario.empresa_id = Rol.empresa_id
Politica.empresa_id = Producto.empresa_id
Venta.empresa_id = Usuario.empresa_id
DetalleVenta.empresa_id = Venta.empresa_id = Producto.empresa_id = Politica.empresa_id
Pago.empresa_id = Operacion.empresa_id = MedioPago.empresa_id
Gasto.empresa_id = Usuario.empresa_id
DetalleGasto.empresa_id = Gasto.empresa_id = CategoriaGasto.empresa_id
Auditoria.empresa_id = empresa del registro auditado
```

Se utilizarán PK, FK, unicidad, CHECK, restricciones compuestas e índices cuando correspondan.

## 4. Responsabilidades

**DB:** integridad referencial, unicidad, CHECK, tipos y aislamiento estructural.  
**Backend:** autenticación, permisos, políticas, estados, pagos, auditoría, transacciones y aislamiento efectivo.  
**Frontend:** carga asistida y alertas; no reemplaza backend.

**Resultado: CHECKPOINT 2 – APROBADO.**
