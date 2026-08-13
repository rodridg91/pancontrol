# PanControl
## Modelo del Dominio

**Código:** PC-DOM-001  
**Versión:** 2.0.0  
**Estado:** APROBADO – preparación de CP2  
**Checkpoint:** 2 – Modelo de Datos  
**Fecha de actualización:** 13 de agosto de 2026  
**Documento rector:** PC-DOC-001 v1.4.0

---

## 1. Objetivo

Definir el dominio de negocio de PanControl antes de su implementación técnica. Este documento consolida las decisiones del Checkpoint 1 y las decisiones posteriores utilizadas para cerrar el Checkpoint 2.

No define tablas, índices ni detalles específicos de PostgreSQL; esos aspectos corresponden a PC-DAT-001.

## 2. Entidades del dominio

### Organización y acceso

- Empresa / Tenant
- Usuario
- Rol

### Catálogo y comercialización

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

- Cliente
- Sucursal
- Categoría de Producto

Cliente, Sucursal y Categoría de Producto quedan fuera del MVP.

Modalidad de Comercialización no es una entidad independiente: es un atributo de Política Comercial y queda registrada en el Detalle de Venta al concretarse la operación.

## 3. Reglas de dominio

### 3.1 Empresa / Tenant

Empresa es la raíz del aislamiento multi-tenant. Cada Empresa posee sus propios usuarios, roles, productos, políticas, ventas, gastos, medios de pago y categorías de gasto.

En el MVP Empresa posee únicamente **Id y Nombre**. No posee dirección. La dirección se incorporará posteriormente como atributo de Sucursal; una Sucursal podrá identificarse como Casa Matriz para representar la dirección principal de la Empresa.

El nombre de Empresa es único globalmente.

### 3.2 Usuario

Usuario representa a la persona que utiliza PanControl y pertenece a una única Empresa en el modelo operativo.

Cada Usuario tiene un único Rol vigente.

La identificación funcional del usuario contempla:

- Id.
- Nombre.
- Username.
- Email.
- Rol.
- Empresa.

No existe un campo `codigo`: el Id es el identificador interno del registro y no se mantiene un segundo código con la misma finalidad.

La autenticación y el manejo de contraseñas se delegan a las herramientas estándar de Django mediante un Custom User Model. `username` y `email` son campos independientes.

### 3.3 Rol

Un Rol pertenece a una única Empresa. Cada Empresa puede definir sus propios roles y puede utilizar nombres iguales a los de otras Empresas con permisos diferentes.

Los permisos pertenecen al Rol concreto y se gestionan mediante el sistema de permisos de Django. Nunca se determina el permiso únicamente por el nombre del Rol.

El Superadmin de PanControl constituye una excepción global: posee todos los permisos y no depende de los roles definidos por las Empresas.

### 3.4 Producto

Producto representa un bien comercializado por una Empresa. El nombre de Producto debe ser único dentro de la Empresa.

La Categoría de Producto queda fuera del MVP y se reserva para productos no panificados u otras necesidades futuras.

### 3.5 Política Comercial

Política Comercial define una forma concreta de comercializar un Producto. Un Producto puede tener múltiples políticas activas o históricas, pero para una operación concreta debe existir exactamente una política aplicable.

Una Política Comercial determina:

- modalidad;
- unidad de medida;
- precio;
- condiciones de aplicabilidad.

Las condiciones se representan conceptualmente como una estructura variable. En el modelo de datos se almacenarán en un único campo JSONB llamado `condiciones`.

En el MVP una política puede no tener condiciones o puede tener una condición basada en cantidad o valor.

Una política sin condición representa el caso general de la modalidad a la que pertenece. Si existen políticas segmentadas, estas deben cubrir los casos correspondientes sin generar superposición.

Ejemplos:

```text
cantidad <= 5
cantidad > 5
```

es válido porque cada operación queda en un único segmento.

```text
cantidad >= 5
cantidad > 10
```

es inválido porque existen operaciones para las que ambas políticas serían aplicables.

La regla fundamental es:

> Dos políticas activas no pueden ser simultáneamente aplicables a una misma operación.

La configuración que genere ambigüedad debe ser rechazada por el backend. No se utiliza una prioridad para decidir cuál gana.

Una política sin condición no puede coexistir con otra política aplicable dentro del mismo segmento de modalidad, salvo que exista otra dimensión de segmentación futura, como el tiempo.

Un cambio de precio o de condiciones comerciales genera una nueva política y deja inactiva la anterior. Las políticas nunca se eliminan físicamente.

### 3.6 Venta

Venta representa una transacción comercial. En el MVP se utiliza principalmente como Venta de Mostrador cuando el comprador no está identificado.

Una Venta pertenece a una Empresa y es operada por un Usuario de esa Empresa.

Tiene uno o varios Detalles de Venta y uno o varios Detalles de Pago.

Estados:

```text
BORRADOR → CONFIRMADA → ANULADA
```

El permiso para ejecutar cada transición depende del Rol y de los permisos configurados por la Empresa.

### 3.7 Detalle de Venta

Representa cada producto comercializado dentro de una Venta.

Conserva:

- Producto.
- Política Comercial utilizada.
- Cantidad comercialmente relevante.
- Unidad de medida.
- Modalidad.
- Monto resultante.

Si una operación cambia de venta por unidad a venta por peso, el detalle conserva el peso efectivamente vendido, no la cantidad inicial solicitada.

El monto histórico no se recalcula posteriormente contra una política modificada. La referencia a la Política Comercial permite reconstruir el contexto comercial original porque las políticas históricas nunca se eliminan.

### 3.8 Medio de Pago

Los medios de pago son administrados por cada Empresa. Cada Empresa puede definir sus propios nombres y medios disponibles.

### 3.9 Detalle de Pago

Representa una parte del pago de una Venta o Gasto mediante un Medio de Pago determinado.

Una operación puede utilizar múltiples medios de pago. La suma de sus detalles debe coincidir con el total de la operación al momento de confirmarla.

### 3.10 Gasto

Gasto representa una salida de dinero de la Empresa y es registrado por un Usuario de esa Empresa.

Estados:

```text
BORRADOR → CONFIRMADA → ANULADA
```

### 3.11 Detalle de Gasto

Representa un concepto dentro de un Gasto. Registra categoría, concepto, cantidad y precio unitario.

El precio unitario es el que figura en el ticket o comprobante. El importe del detalle se obtiene de cantidad × precio unitario.

### 3.12 Categoría de Gasto

Cada Empresa administra sus propias categorías de gasto. Los nombres son únicos dentro de la Empresa.

### 3.13 Auditoría

La Auditoría es transversal y permite registrar cualquier registro relevante sin que cada entidad necesite una colección de referencias a sus auditorías.

Cada entrada identifica:

- Empresa.
- Usuario.
- Fecha.
- Entidad y registro afectado.
- Acción.
- Cambios.

Una entrada corresponde a un único registro afectado. `cambios` puede contener múltiples campos modificados del mismo registro.

No existe `operacion_id` en el MVP. Si una acción afecta varios registros, se generan varias entradas de Auditoría.

Las eliminaciones de información de negocio son siempre lógicas; no existe una operación de eliminación física que deba auditarse como tal.

## 4. Reglas transversales

1. Toda entidad de negocio tenant-aware pertenece explícitamente a una Empresa.
2. Las relaciones entre entidades tenant-aware deben respetar la misma Empresa.
3. El backend es responsable de reforzar el aislamiento en las consultas y operaciones.
4. La base de datos debe reforzar la integridad estructural.
5. Las reglas críticas no dependen exclusivamente del frontend.
6. Las entidades persistentes utilizan `created_at` y `updated_at` como metadatos estándar.
7. La eliminación de información de negocio es siempre lógica.

## 5. Criterio de cierre

El dominio fue revisado junto con el documento funcional y el modelo de datos. Las decisiones sobre aislamiento, roles, ventas, gastos, políticas comerciales, auditoría y ciclo de vida fueron sometidas a casos normales y casos límite.

**Resultado: Checkpoint 2 – aprobado conceptualmente.**
