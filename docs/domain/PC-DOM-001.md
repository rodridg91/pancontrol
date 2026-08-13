# PanControl — Modelo del Dominio

**Código:** PC-DOM-001  
**Versión:** 2.1.0  
**Estado:** APROBADO  
**Checkpoint:** 2 – Modelo de Datos  
**Fecha:** 13 de agosto de 2026  
**Documento rector:** PC-DOC-001 v1.5.0

## 1. Entidades

### Organización y acceso
- Empresa / Tenant
- Usuario
- Rol

### Comercialización
- Producto
- Política Comercial

### Operaciones
- Venta
- Detalle de Venta
- Medio de Pago
- Detalle de Pago
- Gasto
- Detalle de Gasto
- Categoría de Gasto

### Futuro
Cliente, Sucursal, Categoría de Producto. Quedan fuera del MVP.

Modalidad de Comercialización no es una entidad independiente: es atributo de Política Comercial y queda registrada en el Detalle de Venta.

## 2. Reglas de dominio

### Empresa
En el MVP posee Id y Nombre. No posee dirección. La futura dirección pertenece a Sucursal y una Sucursal podrá identificarse como Casa Matriz. El nombre de Empresa es único globalmente.

### Usuario
Pertenece a una Empresa y tiene un Rol. Posee Id, Nombre, Username y Email. No existe `codigo`. Autenticación y contraseñas se delegan a Django mediante Custom User Model. `username` y `email` son independientes.

### Rol
Pertenece a una Empresa. Cada Empresa puede definir nombres y permisos diferentes. Los permisos pertenecen al Rol concreto y nunca se infieren por nombre. Superadmin posee todos los permisos.

### Producto
Pertenece a una Empresa y su nombre es único dentro de ella. Categoría de Producto queda fuera del MVP.

### Política Comercial
Define modalidad, unidad de medida, precio y condiciones. En datos, las condiciones se almacenan en `condiciones` JSONB.

En el MVP puede ser `{}` o una condición completa basada en cantidad o valor. Para una operación concreta debe existir exactamente una política aplicable. No existe prioridad. El backend impide superposición y valida cobertura.

Una política sin condición representa el caso general de su modalidad. Los cambios de precio o condiciones generan una nueva política y dejan inactiva la anterior. Las políticas nunca se eliminan físicamente.

### Venta y Gasto
Ambos siguen `BORRADOR → CONFIRMADA → ANULADA`. El permiso depende del Rol y el estado determina si la acción es válida. Las anulaciones son lógicas.

### Detalle de Venta
Conserva Producto, Política Comercial, cantidad, unidad, modalidad y monto resultante. El monto histórico no se recalcula contra políticas posteriores.

### Medio y Detalle de Pago
Los medios son administrados por cada Empresa. Una operación puede utilizar múltiples medios y la suma debe coincidir con el total al confirmar.

### Detalle de Gasto
Registra categoría, concepto, cantidad y precio unitario. El precio unitario es el del ticket/comprobante.

### Categoría de Gasto
Es propia de cada Empresa y su nombre es único dentro de ella.

### Auditoría
Es transversal. Cada entrada registra Empresa, Usuario, fecha, entidad/registro, acción y cambios. Una entrada representa un único registro; `cambios` puede contener múltiples campos. Sin `operacion_id` en MVP; una acción que afecta varios registros genera varias entradas.

## 3. Reglas transversales

1. Toda entidad tenant-aware pertenece explícitamente a una Empresa.
2. Las relaciones tenant-aware deben respetar la misma Empresa.
3. Backend refuerza el aislamiento; DB garantiza integridad estructural.
4. Las reglas críticas no dependen exclusivamente del frontend.
5. Entidades persistentes usan `created_at` y `updated_at`.
6. La eliminación de información de negocio es siempre lógica.

**Resultado: Checkpoint 2 – aprobado.**
