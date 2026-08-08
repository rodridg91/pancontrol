# PanControl
## Modelo del Dominio

**Código:** PC-DOM-001  
**Versión:** 0.9.0  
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
- Categoría de Producto
- Política Comercial
- Regla de Precio / Condición Comercial

### Operaciones

- Venta
- Detalle de Venta
- Medio de Pago
- Gasto
- Categoría de Gasto

### Relación con clientes

- Cliente

### Evolución futura

- Sucursal

`Sucursal` se reconoce como una entidad del dominio necesaria para soportar empresas con múltiples establecimientos, pero queda fuera del alcance funcional y de implementación del MVP.

Cliente forma parte del modelo del dominio, pero queda fuera del alcance funcional del MVP.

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

El dominio propio de Producto se limita a su identidad y a su relación con la Política Comercial. Las reglas específicas de comercialización, modalidades de venta y condiciones de precio pertenecen al dominio de Política Comercial y sus elementos comerciales asociados.

### 4.5 Política Comercial

La Política Comercial define las modalidades y condiciones mediante las cuales un Producto puede ser comercializado.

Un Producto puede tener múltiples modalidades de comercialización dentro de su Política Comercial.

Cada modalidad de comercialización pertenece a un único Producto. Una misma modalidad conceptual puede repetirse en distintos Productos, ya que sus precios y condiciones pueden ser diferentes.

Por ejemplo, tanto Facturas como Chipas pueden tener una modalidad de venta por unidad, pero cada Producto puede establecer condiciones y precios diferentes para dicha modalidad.

En el dominio actual se reconocen como modalidades comerciales utilizadas por la panadería:

- Venta por peso.
- Venta por unidad.

Una modalidad de venta por peso debe permitir que el comprador determine la operación a partir del peso solicitado o del importe deseado.

Una modalidad de venta por unidad debe permitir que el comprador determine la operación a partir de la cantidad de unidades solicitadas.

Una modalidad por unidad puede presentar condiciones diferentes según la cantidad, y una cantidad determinada puede provocar un cambio de modalidad, como ocurre cuando un producto pasa de venderse por unidad a venderse por peso.

Actualmente, las condiciones comerciales reales identificadas en la panadería dependen de la cantidad solicitada. No se aplican actualmente ofertas o variaciones de precio por día de la semana, horario, fecha u otras circunstancias temporales.

La arquitectura deberá permitir que futuras versiones incorporen otros criterios que puedan determinar condiciones comerciales, como día de la semana, horario, período de vigencia u otras reglas comerciales, sin que estos criterios formen parte de la funcionalidad del MVP.

No se identificaron otras modalidades de comercialización utilizadas actualmente en la panadería. El dominio deberá poder evolucionar en el futuro si aparecen nuevas modalidades, pero no se incorporarán modalidades hipotéticas al MVP.

La definición concreta de precios, umbrales, cantidades, packs y demás reglas aplicables a cada modalidad continuará analizándose por separado para determinar si corresponde modelarlas como Condiciones Comerciales, Reglas de Precio u otros elementos del dominio.

### 4.6 Cliente

Cliente forma parte del modelo del dominio, pero queda fuera del alcance funcional del MVP.

Las ventas del MVP no requerirán identificación del cliente.

La entidad Cliente podrá utilizarse funcionalmente en futuras versiones para representar compradores identificados y habilitar funcionalidades como pedidos online, historial de compras, fidelización, cuenta corriente, entrega a domicilio o reservas.

### 4.7 Venta de Mostrador

Una Venta de Mostrador es una venta realizada a un cliente que no ha sido identificado dentro del sistema.

En el MVP, las ventas habituales de caja serán registradas como Ventas de Mostrador.

Una Venta de Mostrador no requiere asociar un Cliente.

La entidad Venta deberá quedar conceptualmente preparada para asociarse opcionalmente a un Cliente en futuras versiones.

### 4.8 Historial comercial

Una operación de venta debe conservar las condiciones comerciales aplicables en el momento en que fue registrada.

Modificar posteriormente el precio o las condiciones de un producto no debe alterar ventas históricas.

### 4.9 Comercialización

El dominio debe permitir representar, como mínimo:

- Venta por unidad.
- Venta por peso.
- Cambio de condiciones según cantidad.
- Cambio de modalidad según cantidad.
- Ingreso de peso para obtener importe.
- Ingreso de importe para obtener peso.

No se incorporan al MVP otras modalidades no utilizadas actualmente en la operación real de la panadería.

### 4.10 Análisis

Los indicadores y reportes serán información derivada de las operaciones registradas y no deberán convertirse innecesariamente en datos operativos duplicados.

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
11. Cómo se definirán las Condiciones Comerciales y las Reglas de Precio que forman parte de las modalidades de cada Política Comercial.

---

## Estado

**Checkpoint 1 – EN DESARROLLO**

No se considerará aprobado hasta completar todos los criterios establecidos en este documento y obtener aprobación explícita.
