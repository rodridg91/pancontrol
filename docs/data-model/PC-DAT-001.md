# PanControl
## Modelo de Datos

**Código:** PC-DAT-001  
**Versión:** 1.1.0  
**Estado:** APROBADO – preparación de CP2  
**Checkpoint:** 2 – Modelo de Datos  
**Fecha:** 13 de agosto de 2026  
**Documentos base:** PC-DOM-001 v2.0.0 y PC-DOC-001 v1.4.0

## 1. Principios

- PostgreSQL como base de datos.
- Django como framework backend, utilizando autenticación, Custom User Model, ORM, permisos y ContentTypes.
- Toda entidad de negocio tenant-aware posee `empresa_id`.
- Las relaciones tenant-aware deben respetar la misma Empresa.
- Las reglas estructurales corresponden a DB/Django y las reglas de negocio al backend.
- La eliminación de información de negocio es siempre lógica.
- Las entidades persistentes utilizan `created_at` y `updated_at`.

## 2. Entidades

### Empresa

`id`, `nombre`, `created_at`, `updated_at`.

Nombre obligatorio y único globalmente. No posee dirección en el MVP; la futura dirección pertenece a Sucursal/Casa Matriz.

### Usuario

Custom User Model de Django: `id`, `empresa_id`, `rol_id`, `username`, `email`, `password` gestionado por Django, `nombre`, `created_at`, `updated_at`.

No existe `codigo`. El Superadmin es una excepción global con todos los permisos.

### Rol

`id`, `empresa_id`, `nombre`, permisos N:M de Django, `created_at`, `updated_at`.

`UNIQUE(empresa_id, nombre)`. Los permisos pertenecen al Rol concreto y nunca se infieren por nombre.

### Producto

`id`, `empresa_id`, `nombre`, `created_at`, `updated_at`.

`UNIQUE(empresa_id, nombre)`. Categoría de Producto fuera del MVP.

### Política Comercial

`id`, `empresa_id`, `producto_id`, `modalidad`, `unidad_medida`, `precio`, `condiciones` JSONB/JSONField, `activa`, `created_at`, `updated_at`.

`precio >= 0`. `condiciones` es obligatorio y por defecto `{}`. En el MVP las magnitudes son `cantidad` y `valor`; los operadores son `menor`, `menor_o_igual`, `igual`, `mayor_o_igual`, `mayor`.

Ejemplo:

```json
{"magnitud":"cantidad","operador":"mayor","valor":6}
```

Una condición debe estar completa o ser `{}`. La validación corresponde a Django/backend.

Una política inactiva no puede utilizarse en nuevas ventas. Los cambios de precio o condiciones generan una nueva política y dejan inactiva la anterior. Nunca se eliminan físicamente.

No existe prioridad. Para una operación concreta debe existir exactamente una política aplicable. El backend impide configuraciones con políticas activas simultáneamente aplicables y valida la cobertura comercial correspondiente.

### Venta

`id`, `empresa_id`, `usuario_id`, `cliente_id` futura/nullable, `fecha`, `estado`, `created_at`, `updated_at`.

Estados: `BORRADOR`, `CONFIRMADA`, `ANULADA`.

### Detalle de Venta

`id`, `empresa_id`, `venta_id`, `producto_id`, `politica_comercial_id`, `cantidad`, `unidad_medida`, `modalidad`, `monto`, `created_at`, `updated_at`.

Cantidad positiva y monto no negativo. Conserva el resultado histórico y la política utilizada; no se recalcula contra políticas posteriores.

### Medio de Pago

`id`, `empresa_id`, `nombre`, `created_at`, `updated_at`.

`UNIQUE(empresa_id, nombre)`. Administrado por cada Empresa.

### Pago de Venta / Pago de Gasto

`id`, `empresa_id`, referencia a la operación correspondiente, `medio_pago_id`, `monto`, `created_at`, `updated_at`.

Monto positivo. La suma de pagos debe coincidir con el total al confirmar.

### Gasto

`id`, `empresa_id`, `usuario_id`, `fecha`, `estado`, `observaciones`, `created_at`, `updated_at`.

Estados: `BORRADOR`, `CONFIRMADA`, `ANULADA`.

### Detalle de Gasto

`id`, `empresa_id`, `gasto_id`, `categoria_gasto_id`, `concepto`, `cantidad`, `precio_unitario`, `created_at`, `updated_at`.

Cantidad positiva y precio unitario no negativo. El importe es cantidad × precio unitario.

### Categoría de Gasto

`id`, `empresa_id`, `nombre`, `created_at`, `updated_at`.

`UNIQUE(empresa_id, nombre)`.

### Auditoría

`id`, `empresa_id`, `usuario_id` nullable para procesos automáticos, `fecha`, `content_type`, `object_id`, `accion`, `cambios` JSONB/JSONField.

Acciones iniciales: `CREATE`, `UPDATE`, `ACTIVATE`, `DEACTIVATE`, `CANCEL`. No existe `DELETE` como operación de negocio.

Una entrada representa un único registro afectado. `cambios` puede contener múltiples campos modificados del mismo registro. No existe `operacion_id`; una acción que afecta varios registros genera varias entradas.

## 3. Integridad y aislamiento

Todas las entidades tenant-aware poseen `empresa_id`. Las referencias críticas deben impedir referencias cruzadas entre Empresas, incluyendo:

```text
Usuario.empresa_id = Rol.empresa_id
Politica.empresa_id = Producto.empresa_id
Venta.empresa_id = Usuario.empresa_id
DetalleVenta.empresa_id = Venta.empresa_id = Producto.empresa_id = Politica.empresa_id
PagoVenta.empresa_id = Venta.empresa_id = MedioPago.empresa_id
Gasto.empresa_id = Usuario.empresa_id
DetalleGasto.empresa_id = Gasto.empresa_id = CategoriaGasto.empresa_id
PagoGasto.empresa_id = Gasto.empresa_id = MedioPago.empresa_id
Auditoria.empresa_id = empresa del registro auditado
```

Se utilizarán PK, FK, restricciones únicas, CHECK, restricciones compuestas e índices cuando correspondan.

## 4. Responsabilidad por capa

**Base de datos:** integridad referencial, unicidad, CHECK, tipos, claves y aislamiento estructural.

**Django/backend:** autenticación, permisos, evaluación de políticas, prevención de ambigüedad, cobertura comercial, transacciones, estados, pagos, auditoría y aislamiento efectivo.

**Frontend:** carga asistida, cálculo de presentación, alertas y confirmaciones. No reemplaza las validaciones del backend.

## 5. Cierre de CP2

El modelo fue probado mediante casos de aislamiento, referencias cruzadas, roles, productos, políticas generales y segmentadas, ventas por unidad/peso, gastos, pagos, ciclo de vida, auditoría y eliminación lógica.

No se identificaron inconsistencias estructurales que requieran modificar el modelo aprobado.

**Resultado: CHECKPOINT 2 – APROBADO.**
