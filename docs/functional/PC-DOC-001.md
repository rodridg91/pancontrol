# PanControl — Documento de Especificación Funcional

**Código:** PC-DOC-001  
**Versión:** 1.5.0  
**Estado:** APROBADO  
**Checkpoint:** 2 – Modelo de Datos  
**Fecha:** 13 de agosto de 2026

## 1. Visión y tecnología

PanControl es una plataforma web de gestión para panaderías, API First y orientada a transformar datos operativos en información útil.

- Frontend: React + TypeScript + Mantine.
- Backend: Python + Django + Django REST Framework.
- Base de datos: PostgreSQL.

Se utilizarán las facilidades de Django para Custom User Model, autenticación, ORM, permisos, ContentTypes y transacciones.

## 2. Empresa, aislamiento y acceso

Cada Empresa constituye un tenant. En el MVP existe una única Empresa operativa, pero todas las entidades tenant-aware poseen `empresa_id` y las relaciones deben respetar la Empresa correspondiente.

Empresa posee únicamente Id y Nombre. No posee dirección; la futura dirección pertenece a Sucursal/Casa Matriz.

Usuario posee Id, Nombre, Username, Email, Rol y Empresa. No existe `codigo`. `username` y `email` son independientes y la autenticación es gestionada por Django.

Cada Rol pertenece a una Empresa. Los permisos pertenecen al Rol concreto y no se determinan por su nombre. El Superadmin posee todos los permisos.

## 3. Productos y Política Comercial

Producto pertenece a una Empresa y su nombre es único dentro de ella. Categoría de Producto queda fuera del MVP.

Política Comercial contiene modalidad, unidad de medida, precio y `condiciones` JSONB. En el MVP `condiciones` es `{}` o una condición completa basada en cantidad o valor.

Para cada operación debe existir exactamente una política aplicable. No existe prioridad. El backend debe impedir políticas activas superpuestas y validar la cobertura comercial. Una política sin condición representa el caso general de su modalidad.

Los cambios de precio o condiciones generan una nueva política y dejan inactiva la anterior. Las políticas históricas nunca se eliminan. El Detalle de Venta conserva la política utilizada y el monto resultante.

## 4. Ventas y Gastos

Venta y Gasto siguen:

```text
BORRADOR → CONFIRMADA → ANULADA
```

El Rol y sus permisos determinan quién puede ejecutar acciones; el estado determina si son válidas. Las anulaciones y eliminaciones de negocio son lógicas.

Venta contiene Detalles de Venta y Detalles de Pago. El detalle conserva Producto, Política Comercial, cantidad, unidad, modalidad y monto. El monto histórico no se recalcula contra políticas posteriores.

Gasto contiene Detalles de Gasto y Detalles de Pago. El precio unitario del gasto es el que figura en el ticket o comprobante.

La suma de pagos debe coincidir con el total al confirmar.

## 5. Auditoría

Auditoría es transversal y registra Empresa, Usuario, fecha, entidad/registro, acción y cambios. `cambios` puede contener múltiples campos de un mismo registro. Si una acción afecta varios registros se generan varias entradas. No existe `operacion_id` en el MVP.

## 6. Responsabilidades

**DB:** PK, FK, unicidad, CHECK, tipos, restricciones estructurales y referencias sin cruce de Empresa.  
**Backend:** autenticación, permisos, aislamiento efectivo, evaluación de políticas, estados, pagos, auditoría y reglas transaccionales.  
**Frontend:** carga asistida y alertas; no reemplaza las validaciones del backend.

## 7. Fuera del MVP

Multi-sucursal, dirección mediante Sucursal/Casa Matriz, Cliente, Categoría de Producto, promociones y condiciones temporales avanzadas.

**Resultado: Checkpoint 2 – aprobado.**
