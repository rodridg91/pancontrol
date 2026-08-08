# PanControl
## Modelo del Dominio

**Código:** PC-DOM-001  
**Versión:** 1.5.0  
**Estado:** EN DESARROLLO  
**Checkpoint:** 1 – Modelo del Dominio  
**Fecha de actualización:** 8 de agosto de 2026  
**Documento rector:** PC-DOC-001 v1.1.0 (en revisión)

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

## 3. Entidades candidatas iniciales

Las siguientes entidades surgen de la documentación aprobada y constituyen el punto de partida del análisis:

### Organización y acceso

- Empresa / Tenant
- Usuario
- Rol

### Catálogo y comercialización

- Producto
- Categoría de Producto (futuro)
- Política Comercial
- Modalidad de Comercialización

### Operaciones

- Venta
- Detalle de Venta
- Medio de Pago
- Detalle de Pago
- Gasto
- Detalle de Gasto
- Categoría de Gasto

### Relación con clientes

- Cliente

### Evolución futura

- Sucursal

`Sucursal` se reconoce como una entidad del dominio necesaria para soportar empresas con múltiples establecimientos, pero queda fuera del alcance funcional y de implementación del MVP.

`Cliente` forma parte del modelo del dominio, pero queda fuera del alcance funcional del MVP.

`Categoría de Producto` forma parte del modelo conceptual futuro, pero queda fuera del alcance funcional y de implementación del MVP.

Estas entidades son candidatas y no se consideran definitivamente aprobadas hasta completar el análisis del dominio.

---

## 4. Reglas de dominio ya establecidas

### 4.1 Empresa / Tenant

Empresa representa la entidad principal a la que pertenecen las demás entidades operativas del sistema.

Cada empresa constituye un tenant independiente.

Una empresa puede tener múltiples usuarios, productos, ventas, gastos y demás entidades propias del negocio.

Cada una de esas entidades pertenece a una única empresa.

La relación general se expresa conceptualmente como:

```text
Empresa 1 ──── N Usuarios
Empresa 1 ──── N Productos
Empresa 1 ──── N Ventas
Empresa 1 ──── N Gastos
...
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

Estos usuarios constituyen una excepción al modelo operativo habitual de Usuario perteneciente a una única Empresa y deberán manejarse mediante un nivel de acceso administrativo específico.

Su intervención estará limitada a situaciones especiales de administración, soporte, seguridad o mantenimiento, según los permisos que se definan posteriormente.

La existencia de estos usuarios no modifica el principio de aislamiento de los datos de las Empresas.

#### Relación futura entre Usuario y Sucursal

Cuando se incorpore la funcionalidad multi-sucursal, un Usuario de una Empresa podrá trabajar en una o varias Sucursales pertenecientes a esa misma Empresa.

Por lo tanto, la futura relación entre Usuario y Sucursal deberá permitir que:

- Una Empresa tenga múltiples Sucursales.
- Un Usuario pueda estar habilitado para trabajar en una o varias Sucursales de su Empresa.
- Una Sucursal pueda tener múltiples Usuarios habilitados.
- Un Usuario no pueda quedar asociado a una Sucursal perteneciente a otra Empresa.

Esta relación no forma parte de la funcionalidad del MVP, ya que durante el MVP cada Empresa opera con una única Sucursal/establecimiento.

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

Rol define el alcance de un Usuario dentro de PanControl.

Un Rol posee un nombre y un conjunto de reglas o permisos que determinan qué acciones puede o no puede realizar el Usuario que lo posee.

Un mismo Rol puede ser asumido por múltiples Usuarios.

Cada Usuario asume un único Rol vigente en un momento determinado.

El cambio de Rol de un Usuario deberá poder registrarse históricamente para preservar la trazabilidad de las responsabilidades que tuvo a lo largo del tiempo.

La definición concreta de los permisos y reglas de cada Rol se establecerá posteriormente, una vez que estén identificadas las acciones y capacidades del sistema.

### 4.4 Producto

Producto representa el bien comercializado por una Empresa.

En el MVP, un Producto se comercializa dentro de la única Sucursal/establecimiento operativo de su Empresa.

Un Producto posee un nombre que permite identificarlo dentro del catálogo de la Empresa.

Cada Producto posee una Política Comercial, que define las modalidades y condiciones mediante las cuales puede ser comercializado.

El dominio propio de Producto se limita a su identidad y a su relación con la Política Comercial. Las reglas específicas de comercialización y precio pertenecen al dominio de Política Comercial y sus modalidades asociadas.

#### Categoría de Producto

La Categoría de Producto es un concepto del dominio futuro destinado a agrupar Productos de un mismo tipo o naturaleza.

Una Categoría de Producto puede contener múltiples Productos.

Cada Producto pertenece a una única Categoría de Producto.

La categoría pertenece conceptualmente al Producto y no a la Venta. Una Venta puede contener Productos pertenecientes a categorías diferentes.

La Categoría de Producto no forma parte del alcance funcional ni de la implementación del MVP. Se mantiene prevista para futuras versiones con el fin de permitir clasificación y análisis del catálogo sin modificar el concepto de Producto.

### 4.5 Política Comercial

La Política Comercial define las modalidades y condiciones mediante las cuales un Producto puede ser comercializado.

Un Producto posee una Política Comercial, y una Política Comercial pertenece a un único Producto.

Una Política Comercial puede contener múltiples Modalidades de Comercialización.

Una misma modalidad conceptual puede existir en distintos Productos. Esto no implica que sus precios, cantidades, umbrales o reglas sean iguales, ya que cada modalidad pertenece a la Política Comercial del Producto correspondiente.

Por ejemplo, tanto Facturas como Chipas pueden tener una modalidad de venta por unidad, pero cada Producto puede establecer condiciones y precios diferentes dentro de su propia Política Comercial.

La Política Comercial es responsable de determinar cómo puede comercializarse un Producto y de resolver las reglas necesarias para obtener el resultado comercial de una operación.

En el dominio actual se reconocen como modalidades comerciales utilizadas por la panadería:

- Venta por peso.
- Venta por unidad.

La modalidad por peso debe permitir que la operación se determine a partir del peso solicitado o del importe deseado.

La modalidad por unidad debe permitir que la operación se determine a partir de la cantidad de unidades solicitadas.

La cantidad puede modificar las condiciones comerciales y el precio aplicable, y puede incluso provocar un cambio de modalidad.

Por ejemplo, un Producto puede venderse por unidad hasta determinada cantidad y pasar a venderse por peso cuando se supera un umbral establecido.

Actualmente, la cantidad es el único criterio dinámico utilizado en la panadería para determinar cambios de condiciones o modalidad. No se aplican actualmente ofertas o variaciones de precio por día de la semana, horario, fecha u otras circunstancias temporales.

La arquitectura deberá permitir que futuras versiones incorporen otros criterios comerciales, como día de la semana, horario, período de vigencia u otras reglas, sin que estos criterios formen parte de la funcionalidad del MVP.

No se identificaron otras modalidades de comercialización utilizadas actualmente en la panadería. El dominio podrá evolucionar si aparecen nuevas modalidades, pero no se incorporarán modalidades hipotéticas al MVP.

### 4.6 Modalidad de Comercialización

Modalidad de Comercialización representa una forma concreta mediante la cual un Producto puede ser vendido dentro de su Política Comercial.

Cada Modalidad de Comercialización pertenece a una única Política Comercial.

Una misma modalidad conceptual puede repetirse en distintos Productos, por ejemplo, Venta por Unidad puede existir tanto para Facturas como para Chipas. Cada una conserva sus propias reglas comerciales porque pertenece a la Política Comercial de un Producto diferente.

Las modalidades actualmente utilizadas son:

- Venta por Peso.
- Venta por Unidad.

#### Venta por Peso

La operación puede partir de:

- Un peso solicitado, para obtener el importe correspondiente.
- Un importe solicitado, para determinar el peso correspondiente.

La cantidad de peso involucrada puede determinar el precio o provocar la aplicación de una condición comercial diferente cuando corresponda.

#### Venta por Unidad

La operación parte de una cantidad de unidades solicitadas.

La cantidad puede determinar el precio aplicable o provocar un cambio de modalidad cuando se alcanza un umbral definido.

Ejemplos conceptuales del dominio:

```text
Facturas
1 unidad  → precio individual
6 unidades → precio especial
12 unidades → precio especial
```

```text
Chipas
1–5 unidades → venta por unidad
6 unidades → condición especial
Más de determinada cantidad → venta por peso
```

Las reglas concretas de cada modalidad serán definidas posteriormente a partir de los casos reales del negocio y no mediante entidades abstractas que no sean necesarias.

### 4.7 Venta

Venta representa una transacción comercial entre la Empresa y el comprador.

En el MVP, cuando el comprador no está identificado, la operación se registra como una Venta de Mostrador.

Una Venta es operada por un único Usuario, que queda registrado como responsable de la operación.

Una Venta pertenece a una única Empresa.

Una Venta registra los productos comercializados mediante uno o varios Detalles de Venta.

Cada Detalle de Venta registra, como mínimo:

- Producto comercializado.
- Cantidad involucrada, expresada según corresponda a la modalidad de comercialización.
- Modalidad mediante la cual se realizó la venta.
- Precio aplicado en el momento de la operación.
- Monto correspondiente al detalle de la venta.

El precio aplicado y el monto registrado en una Venta constituyen valores históricos de la operación. Modificar posteriormente el precio o las condiciones comerciales del Producto no debe modificar una Venta ya registrada.

El precio y el monto registrados en la operación pertenecen al contexto de la Venta y no constituyen el precio actual del Producto.

La Venta registra uno o varios Detalles de Pago mediante los cuales se informa cómo fue cancelada la operación.

La Venta deberá quedar conceptualmente preparada para asociarse opcionalmente a un Cliente en futuras versiones.

El monto total de la Venta corresponde a la operación registrada y se obtiene a partir de los montos de sus Detalles de Venta.

### 4.8 Detalle de Venta

Detalle de Venta representa cada ítem comercializado dentro de una Venta.

Una Venta tiene uno o varios Detalles de Venta.

Cada Detalle de Venta identifica el Producto comercializado y conserva los valores concretos de la operación.

La Política Comercial del Producto determina las reglas que permiten establecer la cantidad, la unidad de medida, la modalidad y el precio aplicables al momento de realizar la operación.

El Detalle de Venta conserva como valores históricos, entre otros:

- Producto.
- Cantidad efectivamente vendida.
- Unidad de medida correspondiente.
- Modalidad de comercialización aplicada.
- Precio aplicado.
- Monto resultante.

Estos valores no deben recalcularse posteriormente utilizando la Política Comercial vigente. Una modificación futura de precios o condiciones comerciales no debe alterar los Detalles de Venta ya registrados.

### 4.9 Medio de Pago

Medio de Pago representa el método mediante el cual una Empresa puede recibir o realizar el pago de una operación.

Un Medio de Pago puede ser utilizado en múltiples Ventas y múltiples Gastos.

Ejemplos de medios de pago que pueden existir en el sistema incluyen:

- Efectivo.
- Mercado Pago.
- Tarjeta de débito.
- Tarjeta de crédito.
- Transferencia.

La lista concreta de medios de pago disponibles deberá ser configurable según las necesidades de cada Empresa y no debe quedar limitada a los ejemplos anteriores.

Medio de Pago representa el método disponible, no una operación de pago concreta.

### 4.10 Detalle de Pago

Detalle de Pago representa una parte concreta del pago de una operación realizada mediante un Medio de Pago determinado.

Una Venta puede tener uno o varios Detalles de Pago.

Un Gasto puede tener uno o varios Detalles de Pago.

Cada Detalle de Pago registra como mínimo:

- Medio de Pago utilizado.
- Monto aplicado mediante ese medio.

La suma de los montos de los Detalles de Pago debe coincidir con el monto total de la operación a la que pertenecen.

Por ejemplo, una Venta de $10.000 puede registrarse mediante:

```text
Efectivo       $6.000
Mercado Pago   $4.000
----------------------
Total         $10.000
```

El mismo mecanismo se aplica a los Gastos. Un Gasto de $10.000 puede, por ejemplo, registrarse como $7.000 en efectivo y $3.000 mediante transferencia.

La información específica de una operación de pago que no describe al Medio de Pago como método general deberá pertenecer al Detalle de Pago. Esto permite incorporar posteriormente identificadores de transacción u otros datos propios de una operación concreta sin alterar la definición del Medio de Pago.

### 4.11 Gasto

Gasto representa una salida de dinero de la Empresa.

Un Gasto pertenece a una única Empresa y es registrado por un único Usuario, que queda identificado como responsable de la operación.

Un Gasto está compuesto por uno o varios Detalles de Gasto.

El Gasto registra la salida de dinero correspondiente a una operación de compra o desembolso realizada por la Empresa.

La información económica del Gasto se registra a partir de la información disponible en el comprobante, ticket u otra documentación correspondiente. No se aplican Políticas Comerciales ni reglas de precio sobre los Gastos.

Un Gasto puede tener uno o varios Detalles de Pago, utilizando el mismo mecanismo de pago definido para las Ventas.

El monto total del Gasto corresponde a la suma de los montos de sus Detalles de Gasto.

Los valores registrados en un Gasto son históricos y no deben modificarse como consecuencia de cambios posteriores en precios o información de otros registros.

### 4.12 Detalle de Gasto

Detalle de Gasto representa cada concepto adquirido o registrado dentro de un Gasto.

Un Gasto tiene uno o varios Detalles de Gasto.

Cada Detalle de Gasto registra como mínimo:

- Nombre del concepto o producto adquirido.
- Categoría de Gasto.
- Cantidad.
- Precio.

El usuario registra directamente la información obtenida del ticket, comprobante u otra documentación correspondiente.

El objetivo de registrar el detalle y su categoría es permitir posteriormente el análisis de en qué conceptos y categorías se utiliza el dinero de la Empresa.

No se aplican sobre los Detalles de Gasto las reglas de comercialización utilizadas para los Productos vendidos por la Empresa.

### 4.13 Categoría de Gasto

Categoría de Gasto representa una clasificación utilizada para agrupar Detalles de Gasto del mismo tipo y facilitar el análisis de las salidas de dinero de la Empresa.

Una Categoría de Gasto puede estar asociada a múltiples Detalles de Gasto.

Cada Detalle de Gasto pertenece a una única Categoría de Gasto.

La Categoría de Gasto pertenece conceptualmente al Detalle de Gasto y no al Gasto completo, ya que un mismo Gasto puede contener conceptos pertenecientes a categorías diferentes.

Por ejemplo, un mismo ticket puede registrar harina como Materia Prima, bolsas como Packaging y productos de limpieza como Limpieza.

### 4.14 Cliente

Cliente forma parte del modelo del dominio, pero queda fuera del alcance funcional del MVP.

Las ventas del MVP no requerirán identificación del cliente.

La entidad Cliente podrá utilizarse funcionalmente en futuras versiones para representar compradores identificados y habilitar funcionalidades como pedidos online, historial de compras, fidelización, cuenta corriente, entrega a domicilio o reservas.

### 4.15 Venta de Mostrador

Una Venta de Mostrador es una venta realizada a un cliente que no ha sido identificado dentro del sistema.

En el MVP, las ventas habituales de caja serán registradas como Ventas de Mostrador.

Una Venta de Mostrador no requiere asociar un Cliente.

La entidad Venta deberá quedar conceptualmente preparada para asociarse opcionalmente a un Cliente en futuras versiones.

### 4.16 Historial comercial

Una operación de venta debe conservar las condiciones comerciales aplicables en el momento en que fue registrada.

Modificar posteriormente el precio o las condiciones de un producto no debe alterar ventas históricas.

### 4.17 Comercialización

El dominio debe permitir representar, como mínimo:

- Venta por unidad.
- Venta por peso.
- Cambio de condiciones según cantidad.
- Cambio de modalidad según cantidad.
- Ingreso de peso para obtener importe.
- Ingreso de importe para obtener peso.

No se incorporan al MVP otras modalidades no utilizadas actualmente en la operación real de la panadería.

### 4.18 Análisis

Los indicadores y reportes serán información derivada de las operaciones registradas y no deberán convertirse innecesariamente en datos operativos duplicados.

El registro de los Detalles de Gasto y sus Categorías deberá permitir analizar posteriormente la distribución y evolución de los gastos de la Empresa.

---

## 5. Próximo análisis

El siguiente paso del Checkpoint 1 es determinar con precisión:

1. Qué representa cada entidad.
2. Qué responsabilidad pertenece a cada entidad.
3. Qué información debe conocer cada entidad.
4. Cómo se relacionan entre sí.
5. Qué reglas pertenecen al dominio y cuáles corresponden posteriormente a la implementación.
6. Cómo se representa una Venta de Mostrador y cómo queda preparada la relación opcional con Cliente.
7. Qué diferencias existen entre el contexto de una Venta de Mostrador y otros contextos de venta futuros.
8. Cómo se incorporará Sucursal en una futura versión sin alterar el concepto de Empresa.
9. Cómo se gestionará la evolución de Roles y la trazabilidad de las acciones realizadas por Usuarios.
10. Cómo se modelará la relación futura entre Usuarios y Sucursales.
11. Cómo se definirán las reglas comerciales de cada Modalidad de Comercialización sin introducir entidades innecesarias.
12. Qué categorías y estructura deberán tener los Gastos.
13. Cómo se configurarán los Medios de Pago disponibles para cada Empresa.
14. Qué alcance futuro tendrá la Categoría de Producto y cómo se relacionará con Producto.

---

## Estado

**Checkpoint 1 – EN DESARROLLO**

No se considerará aprobado hasta completar todos los criterios establecidos en este documento y obtener aprobación explícita.
