# PanControl
## Modelo del Dominio

**Código:** PC-DOM-001  
**Versión:** 1.7.0  
**Estado:** APROBADO  
**Checkpoint:** 1 – Modelo del Dominio  
**Fecha de actualización:** 8 de agosto de 2026  
**Documento rector:** PC-DOC-001 v1.3.0 (aprobado)

---

## 1. Objetivo

Definir el dominio de negocio de PanControl antes de diseñar el modelo físico de datos o comenzar la implementación.

El objetivo es identificar las entidades reales del negocio, sus responsabilidades, relaciones, reglas y límites.

Este documento no define todavía tablas, claves, índices ni detalles específicos de PostgreSQL.

---

## 2. Criterios del Checkpoint 1

El checkpoint se considerará terminado cuando:

- Las entidades fundamentales del dominio estén identificadas.
- Las responsabilidades de cada entidad estén definidas.
- Las relaciones entre entidades estén definidas.
- Las reglas de negocio relevantes estén documentadas.
- Las decisiones sobre ventas por unidad, peso y políticas comerciales estén resueltas.
- El concepto Usuario esté correctamente diferenciado de Cliente.
- El concepto Venta de Mostrador esté correctamente definido.
- El aislamiento por Empresa/Tenant esté contemplado en el dominio.
- No existan entidades importantes introducidas únicamente por conveniencia técnica.
- El modelo haya sido revisado y aprobado.

---

## 3. Entidades del dominio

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

### Relación con clientes

- Cliente (futuro)

### Evolución futura

- Sucursal (futuro)
- Categoría de Producto (futuro)

`Cliente`, `Sucursal` y `Categoría de Producto` forman parte del modelo conceptual futuro, pero quedan fuera del alcance funcional y de implementación del MVP.

`Modalidad de Comercialización` no constituye una entidad independiente. La modalidad es parte de la definición de una Política Comercial y, al concretarse una operación, queda registrada en el Detalle de Venta.

---

## 4. Reglas de dominio

### 4.1 Empresa / Tenant

Empresa representa la entidad principal a la que pertenecen las entidades operativas del sistema.

Cada empresa constituye un tenant independiente.

Una empresa puede tener múltiples usuarios, productos, ventas, gastos, medios de pago, categorías de gasto y demás entidades propias del negocio.

Cada entidad operativa pertenece a una única empresa.

Relaciones principales:

```text
Empresa 1 ──── N Usuarios
Empresa 1 ──── N Roles
Empresa 1 ──── N Productos
Empresa 1 ──── N Ventas
Empresa 1 ──── N Gastos
Empresa 1 ──── N Medios de Pago
Empresa 1 ──── N Categorías de Gasto
```

Los datos operativos de una empresa no pueden quedar disponibles para otra empresa.

#### Datos básicos de Empresa

En el MVP, Empresa deberá contemplar como mínimo:

- Nombre.
- Dirección operativa.

El MVP está pensado para una empresa con una única sucursal/establecimiento.

La dirección registrada en Empresa representa la dirección operativa del establecimiento durante esta etapa.

El nombre de la empresa deberá ser único dentro del sistema. No podrán existir dos empresas distintas con el mismo nombre.

#### Sucursales

Una empresa podrá tener múltiples sucursales en futuras versiones.

`Sucursal` será una entidad independiente que permitirá que una misma Empresa opere en más de un establecimiento.

La funcionalidad multi-sucursal no forma parte del MVP.

La arquitectura deberá evitar que la incorporación futura de Sucursal obligue a redefinir el concepto de Empresa o a duplicar empresas para representar establecimientos diferentes.

### 4.2 Usuario

Usuario representa exclusivamente a la persona que utiliza PanControl.

En la mayoría de los casos, un Usuario pertenece a una única Empresa y desarrolla sus actividades dentro de ella.

Cada Empresa puede tener múltiples Usuarios.

Un Usuario pertenece a una única Empresa en el modelo operativo del sistema.

Cada Usuario tiene un único Rol vigente en un momento determinado.

El Rol puede cambiar a lo largo del tiempo, pero un Usuario no posee más de un Rol simultáneamente.

El Rol determina el alcance de las acciones que el Usuario puede realizar dentro de PanControl.

El Usuario es responsable de las acciones que realiza en el sistema. Las operaciones relevantes deberán poder asociarse al Usuario responsable para garantizar trazabilidad y auditoría.

#### Identificación del Usuario

En el dominio, un Usuario deberá contar como mínimo con:

- Nombre identificatorio.
- Código identificatorio.
- Rol vigente.
- Empresa a la que pertenece.

El código permitirá diferenciar usuarios que puedan tener nombres iguales o similares.

El código de Usuario deberá ser único dentro de su Empresa.

#### Usuarios de la organización PanControl

El dominio deberá contemplar la existencia de usuarios pertenecientes a la organización que opera PanControl y que puedan requerir acceso administrativo o de soporte sobre el sistema.

El **Superadmin de PanControl** constituye una excepción al modelo operativo habitual: posee alcance global y todos los permisos del sistema, y puede intervenir sobre las Empresas cuando corresponda por razones de administración, soporte, seguridad o mantenimiento.

El Superadmin no utiliza los roles definidos por las Empresas operativas y su acceso no modifica el principio de aislamiento de los datos. La forma concreta de implementar esta excepción se definirá posteriormente en el modelo de datos, autenticación y permisos.

#### Relación futura entre Usuario y Sucursal

Cuando se incorpore la funcionalidad multi-sucursal, un Usuario de una Empresa podrá trabajar en una o varias Sucursales pertenecientes a esa misma Empresa.

Por lo tanto, la futura relación entre Usuario y Sucursal deberá permitir que:

- Una Empresa tenga múltiples Sucursales.
- Un Usuario pueda estar habilitado para trabajar en una o varias Sucursales de su Empresa.
- Una Sucursal pueda tener múltiples Usuarios habilitados.
- Un Usuario no pueda quedar asociado a una Sucursal perteneciente a otra Empresa.

Esta relación no forma parte de la funcionalidad del MVP.

#### Información adicional a definir posteriormente

Los siguientes datos pueden ser necesarios para la implementación de autenticación y administración, pero no se consideran todavía decisiones cerradas del dominio:

- Identificador de acceso.
- Correo electrónico.
- Estado del usuario (activo/inactivo).
- Información de autenticación.
- Fecha de alta.
- Fecha de baja o desactivación.

Estos aspectos se definirán cuando corresponda analizar autenticación, seguridad y modelo de datos.

### 4.3 Rol

Rol define el alcance de un Usuario dentro de una Empresa.

Un Rol pertenece a una única Empresa.

Una Empresa puede definir múltiples Roles, y cada Empresa puede utilizar nombres, reglas y permisos diferentes para sus roles.

Un Rol posee un nombre y un conjunto de reglas o permisos que determinan qué acciones puede o no puede realizar el Usuario que lo posee.

Un mismo Rol puede ser asumido por múltiples Usuarios de la Empresa a la que pertenece.

Cada Usuario asume un único Rol vigente en un momento determinado.

Un Usuario no puede asumir un Rol perteneciente a otra Empresa.

El cambio de Rol de un Usuario deberá poder registrarse históricamente para preservar la trazabilidad de las responsabilidades que tuvo a lo largo del tiempo.

La definición concreta de los permisos y reglas de cada Rol se establecerá posteriormente, una vez que estén identificadas las acciones y capacidades del sistema.

### 4.4 Producto

Producto representa el bien comercializado por una Empresa.

En el MVP, un Producto se comercializa dentro de la única Sucursal/establecimiento operativo de su Empresa.

Un Producto posee un nombre que permite identificarlo dentro del catálogo de la Empresa.

Un Producto puede tener múltiples Políticas Comerciales. Cada Política Comercial pertenece a un único Producto.

El dominio propio de Producto se limita a su identidad y a su relación con sus Políticas Comerciales.

#### Categoría de Producto

La Categoría de Producto es un concepto del dominio futuro destinado a agrupar Productos de un mismo tipo o naturaleza.

Una Categoría de Producto puede contener múltiples Productos.

Cada Producto pertenece a una única Categoría de Producto.

La categoría pertenece conceptualmente al Producto y no a la Venta. Una Venta puede contener Productos pertenecientes a categorías diferentes.

La Categoría de Producto no forma parte del alcance funcional ni de la implementación del MVP. Se prevé para futuras versiones, especialmente cuando PanControl deba gestionar productos no panificados, como café, batidos o productos de heladera.

### 4.5 Política Comercial

Política Comercial representa una forma concreta de comercializar un Producto y define las condiciones necesarias para determinar el resultado comercial de una operación.

Un Producto puede tener múltiples Políticas Comerciales.

Cada Política Comercial pertenece a un único Producto.

La Política Comercial determina, según corresponda:

- La modalidad de comercialización.
- La unidad de medida relevante.
- Las condiciones según cantidad.
- El precio o criterio utilizado para determinar el importe.
- Los umbrales que puedan modificar las condiciones o la modalidad.

Las modalidades actualmente utilizadas son:

- Venta por peso.
- Venta por unidad.

La modalidad no constituye una entidad independiente. Es una característica de la Política Comercial y, al concretarse una operación, queda registrada en el Detalle de Venta.

#### Venta por Peso

La operación puede partir de:

- Un peso solicitado, para obtener el importe correspondiente.
- Un importe solicitado, para determinar el peso correspondiente.

La cantidad comercialmente relevante es el peso efectivamente vendido.

#### Venta por Unidad

La operación parte de una cantidad de unidades solicitadas.

La cantidad puede determinar el precio aplicable o provocar un cambio de modalidad cuando se alcanza un umbral definido.

Por ejemplo, un Producto puede venderse por unidad hasta determinada cantidad y pasar a venderse por peso cuando se supera un umbral.

Actualmente, la cantidad es el único criterio dinámico utilizado en la panadería para determinar cambios de condiciones o modalidad. No se aplican actualmente ofertas o variaciones de precio por día de la semana, horario, fecha u otras circunstancias temporales.

La arquitectura deberá permitir que futuras versiones incorporen otros criterios comerciales, como día de la semana, horario, período de vigencia u otras reglas, sin que estos criterios formen parte de la funcionalidad del MVP.

No se incorporan modalidades hipotéticas al MVP.

### 4.6 Venta

Venta representa una transacción comercial entre la Empresa y el comprador.

En el MVP, cuando el comprador no está identificado, la operación se registra como una Venta de Mostrador.

Una Venta es operada por un único Usuario, que queda registrado como responsable de la operación.

Una Venta pertenece a una única Empresa.

Una Venta registra los productos comercializados mediante uno o varios Detalles de Venta.

La Venta registra uno o varios Detalles de Pago mediante los cuales se informa cómo fue cancelada la operación.

La Venta deberá quedar conceptualmente preparada para asociarse opcionalmente a un Cliente en futuras versiones.

El monto total de la Venta corresponde a la suma de los montos de sus Detalles de Venta.

### 4.7 Detalle de Venta

Detalle de Venta representa cada ítem comercializado dentro de una Venta.

Una Venta tiene uno o varios Detalles de Venta.

Cada Detalle de Venta identifica el Producto comercializado y conserva los valores concretos de la operación.

Cada Detalle de Venta registra como mínimo:

- Producto comercializado.
- Cantidad efectivamente vendida.
- Unidad de medida correspondiente.
- Modalidad de comercialización utilizada.
- Monto resultante de la operación.

La cantidad registrada es la cantidad comercialmente relevante para la modalidad utilizada.

Por ejemplo:

```text
Venta por unidad → 6 unidades
Venta por peso   → 730 gramos
```

Si un cliente solicita ocho chipas y la política determina que a partir de cierto umbral deben venderse por peso, el detalle registra el peso efectivamente vendido y no la cantidad inicial de unidades solicitada.

La Política Comercial determina el resultado durante la operación, pero el Detalle de Venta conserva el resultado histórico de la operación. El monto registrado no debe modificarse por cambios posteriores en precios o políticas.

No se registra un campo genérico `Precio Aplicado` en el Detalle de Venta del MVP. El precio o criterio utilizado para determinar el monto pertenece a la Política Comercial; el Detalle de Venta conserva el resultado efectivamente comercializado y cobrado.

### 4.8 Medio de Pago

Medio de Pago representa el método mediante el cual una Empresa puede recibir o realizar el pago de una operación.

Un Medio de Pago pertenece a una única Empresa.

Una Empresa puede tener múltiples Medios de Pago.

Un Medio de Pago puede ser utilizado en múltiples Detalles de Pago.

Ejemplos de medios de pago que pueden existir incluyen:

- Efectivo.
- Mercado Pago.
- Tarjeta de débito.
- Tarjeta de crédito.
- Transferencia.

La lista concreta de medios de pago disponibles deberá ser configurable según las necesidades de cada Empresa.

### 4.9 Detalle de Pago

Detalle de Pago representa una parte concreta del pago de una operación realizada mediante un Medio de Pago determinado.

Una Venta puede tener uno o varios Detalles de Pago.

Un Gasto puede tener uno o varios Detalles de Pago.

Cada Detalle de Pago registra como mínimo:

- Medio de Pago utilizado.
- Monto aplicado mediante ese medio.

La suma de los montos de los Detalles de Pago debe coincidir con el monto total de la operación a la que pertenecen.

### 4.10 Gasto

Gasto representa una salida de dinero de la Empresa.

Un Gasto pertenece a una única Empresa y es registrado por un único Usuario, que queda identificado como responsable de la operación.

Un Gasto está compuesto por uno o varios Detalles de Gasto.

Un Gasto puede tener uno o varios Detalles de Pago.

El monto total del Gasto corresponde a la suma de los importes de sus Detalles de Gasto.

Los valores registrados en un Gasto son históricos.

### 4.11 Detalle de Gasto

Detalle de Gasto representa cada concepto adquirido o registrado dentro de un Gasto.

Un Gasto tiene uno o varios Detalles de Gasto.

Cada Detalle de Gasto registra como mínimo:

- Nombre del concepto o producto adquirido.
- Categoría de Gasto.
- Cantidad.
- Precio unitario.

El precio unitario es el precio informado en el ticket, comprobante u otra documentación correspondiente al momento de registrar el gasto.

El importe del detalle se obtiene a partir de la cantidad y el precio unitario.

El usuario registra directamente la información obtenida del ticket, comprobante u otra documentación correspondiente.

No se aplican sobre los Detalles de Gasto las reglas de comercialización utilizadas para los Productos vendidos por la Empresa.

### 4.12 Categoría de Gasto

Categoría de Gasto representa una clasificación utilizada para agrupar Detalles de Gasto del mismo tipo y facilitar el análisis de las salidas de dinero de la Empresa.

Una Categoría de Gasto pertenece a una única Empresa.

Una Empresa puede tener múltiples Categorías de Gasto.

Una Categoría de Gasto puede estar asociada a múltiples Detalles de Gasto.

Cada Detalle de Gasto pertenece a una única Categoría de Gasto.

La Categoría de Gasto pertenece conceptualmente al Detalle de Gasto y no al Gasto completo, ya que un mismo Gasto puede contener conceptos pertenecientes a categorías diferentes.

### 4.13 Cliente

Cliente forma parte del modelo del dominio, pero queda fuera del alcance funcional del MVP.

Las ventas del MVP no requerirán identificación del cliente.

La entidad Cliente podrá utilizarse funcionalmente en futuras versiones para representar compradores identificados y habilitar funcionalidades como pedidos online, historial de compras, fidelización, cuenta corriente, entrega a domicilio o reservas.

### 4.14 Venta de Mostrador

Una Venta de Mostrador es una venta realizada a un cliente que no ha sido identificado dentro del sistema.

En el MVP, las ventas habituales de caja serán registradas como Ventas de Mostrador.

Una Venta de Mostrador no requiere asociar un Cliente.

La entidad Venta deberá quedar conceptualmente preparada para asociarse opcionalmente a un Cliente en futuras versiones.

### 4.15 Historial comercial

Una operación de venta debe conservar el resultado comercial aplicable en el momento en que fue registrada.

Modificar posteriormente el precio o las condiciones de un producto no debe alterar ventas históricas.

La Política Comercial vigente se utiliza para determinar nuevas operaciones. Los Detalles de Venta ya registrados conservan sus valores históricos.

### 4.16 Reglas de comercialización

El dominio debe permitir representar, como mínimo:

- Venta por unidad.
- Venta por peso.
- Cambio de condiciones según cantidad.
- Cambio de modalidad según cantidad.
- Ingreso de peso para obtener importe.
- Ingreso de importe para obtener peso.

La cantidad registrada en un Detalle de Venta siempre corresponde a la unidad comercialmente relevante para la modalidad efectivamente utilizada.

No se incorporan al MVP otras modalidades o criterios comerciales no utilizados actualmente en la operación real de la panadería.

### 4.17 Análisis

Los indicadores y reportes serán información derivada de las operaciones registradas y no deberán convertirse innecesariamente en datos operativos duplicados.

El registro de los Detalles de Gasto y sus Categorías deberá permitir analizar posteriormente la distribución y evolución de los gastos de la Empresa.

---

## 5. Relaciones consolidadas

```text
Empresa 1 ──── N Usuario
Empresa 1 ──── N Rol
Rol 1 ──────── N Usuario
Empresa 1 ──── N Producto
Producto 1 ─── N Política Comercial
Empresa 1 ──── N Venta
Usuario 1 ──── N Venta
Venta 1 ────── N Detalle de Venta
Producto 1 ─── N Detalle de Venta
Empresa 1 ──── N Medio de Pago
Medio de Pago 1 ─── N Detalle de Pago
Venta 1 ────── N Detalle de Pago
Empresa 1 ──── N Gasto
Usuario 1 ──── N Gasto
Gasto 1 ────── N Detalle de Gasto
Empresa 1 ──── N Categoría de Gasto
Categoría de Gasto 1 ─── N Detalle de Gasto
Gasto 1 ────── N Detalle de Pago
```

Relaciones futuras:

```text
Empresa 1 ──── N Sucursal
Usuario N ───── N Sucursal
Categoría de Producto 1 ─── N Producto
Venta N ─────── 0..1 Cliente
```

Las relaciones futuras quedan fuera de la implementación del MVP.

---

## 6. Prueba de dominio

El modelo fue probado conceptualmente contra casos reales representativos de la operación de la panadería.

### Caso 1 – Venta por peso a partir de un importe

Cliente solicita $1.000 de pan.

El sistema determina el peso correspondiente según la Política Comercial.

Resultado registrado:

```text
Producto: Pan
Cantidad: peso efectivamente vendido
Unidad: gramos
Modalidad: peso
Monto: $1.000
```

**Resultado: APROBADO.**

### Caso 2 – Venta por peso a partir de una cantidad

Cliente solicita 1 kg de pan.

El sistema determina el importe correspondiente según la Política Comercial.

Resultado registrado:

```text
Producto: Pan
Cantidad: 1.000
Unidad: gramos
Modalidad: peso
Monto: importe determinado
```

**Resultado: APROBADO.**

### Caso 3 – Producto vendido por unidad con condiciones según cantidad

Las chipas se venden individualmente hasta determinado umbral y presentan una condición especial a partir de seis unidades.

El modelo permite determinar el precio según la cantidad sin convertir la modalidad en una entidad independiente.

**Resultado: APROBADO.**

### Caso 4 – Cambio de modalidad según cantidad

Si un cliente solicita más de seis chipas, la operación pasa a determinarse por peso.

Si solicita ocho unidades y el peso efectivo es 730 gramos, el Detalle de Venta registra:

```text
Producto: Chipa
Cantidad: 730
Unidad: gramos
Modalidad: peso
Monto: importe determinado
```

Las ocho unidades inicialmente solicitadas no constituyen la cantidad comercialmente relevante de la operación y no se registran como cantidad del detalle en el MVP.

**Resultado: APROBADO.**

### Caso 5 – Facturas con condiciones según cantidad

El modelo permite representar precio individual, condición por media docena y condición por docena mediante distintas Políticas Comerciales del Producto.

**Resultado: APROBADO.**

### Caso 6 – Venta compuesta y múltiples medios de pago

Una Venta puede contener múltiples Detalles de Venta con diferentes productos, modalidades y unidades de medida.

Una misma Venta puede tener múltiples Detalles de Pago.

La suma de los montos de los Detalles de Venta debe coincidir con el total de la Venta, y la suma de los Detalles de Pago debe coincidir con ese mismo total.

**Resultado: APROBADO.**

### Caso 7 – Gasto compuesto con distintas categorías

Un mismo Gasto puede contener múltiples Detalles de Gasto pertenecientes a distintas Categorías de Gasto.

Por ejemplo, un mismo ticket puede contener Materia Prima, Packaging y Limpieza.

**Resultado: APROBADO.**

### Caso 8 – Gasto con múltiples medios de pago

Un Gasto puede tener múltiples Detalles de Pago y utilizar distintos Medios de Pago.

La suma de los Detalles de Pago debe coincidir con el total del Gasto.

**Resultado: APROBADO.**

### Caso 9 – Cambio posterior de precio

Una Venta registrada conserva su monto histórico aunque la Política Comercial del Producto cambie posteriormente.

**Resultado: APROBADO.**

### Caso 10 – Cambio posterior de Política Comercial

Una Venta registrada conserva sus valores históricos aunque la Política Comercial del Producto sea reemplazada o modificada para futuras operaciones.

**Resultado: APROBADO.**

### Resultado general de la prueba

Todos los casos representativos fueron resueltos sin introducir entidades adicionales ni excepciones específicas para un caso particular.

La prueba permitió simplificar el modelo eliminando `Modalidad de Comercialización` como entidad independiente y eliminando `Precio Aplicado` como dato genérico del Detalle de Venta.

El modelo resultante conserva la información necesaria para representar las operaciones actuales y preservar su resultado histórico.

---

## 7. Estado

**Checkpoint 1 – MODELO DEL DOMINIO APROBADO Y CERRADO**

El modelo conceptual, sus relaciones y sus reglas han sido definidos, probados contra casos reales representativos, revisados y aprobados.

El Checkpoint 1 queda formalmente cerrado. Los cambios posteriores que afecten este modelo deberán registrarse mediante una nueva versión y su correspondiente revisión.
