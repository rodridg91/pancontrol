# PanControl
## Documento de Especificación Funcional

**Código:** PC-DOC-001  
**Versión:** 1.4.0  
**Estado:** APROBADO – preparación de CP2  
**Checkpoint:** 2 – Modelo de Datos  
**Fecha:** 13 de agosto de 2026  
**Proyecto:** PanControl

---

## 1. Propósito

Este documento define la visión, alcance funcional y reglas generales de PanControl. La presente versión sincroniza el funcional con las decisiones consolidadas durante el diseño del dominio y del modelo de datos.

El modelo físico de datos se documenta en PC-DAT-001.

## 2. Visión

PanControl es una plataforma web de gestión para panaderías orientada a transformar datos operativos en información útil para la gestión.

La arquitectura será API First y la lógica crítica de negocio residirá en el backend.

## 3. Arquitectura tecnológica

- Frontend: React + TypeScript + Mantine.
- Backend: Python + Django + Django REST Framework.
- Base de datos: PostgreSQL.

Se utilizarán las facilidades provistas por Django siempre que resulten adecuadas, especialmente autenticación, Custom User Model, ORM, permisos, ContentTypes y manejo de transacciones.

## 4. Multi-tenant

Cada Empresa constituye un tenant.

En el MVP existe una única Empresa operativa, pero el modelo se diseña desde el inicio con aislamiento por Empresa.

Todas las entidades de negocio tenant-aware poseen `empresa_id`. Las relaciones entre ellas deben respetar la Empresa correspondiente.

El aislamiento será reforzado progresivamente en base de datos, backend y frontend. El frontend nunca sustituye las garantías del backend.

## 5. Empresa

En el MVP Empresa posee:

- Id.
- Nombre.

No se registra dirección en Empresa. La dirección será una responsabilidad futura de Sucursal, pudiendo una Sucursal ser marcada como Casa Matriz.

## 6. Usuarios, roles y acceso

### Usuario

El usuario dispone de:

- Id.
- Nombre.
- Username.
- Email.
- Rol.
- Empresa.
- Datos de autenticación gestionados por Django.

`codigo` queda eliminado.

`username` y `email` son campos independientes.

### Rol

Cada Empresa administra sus propios Roles. Dos Empresas pueden tener un rol con el mismo nombre pero permisos diferentes.

Los permisos se asocian al Rol concreto y se resuelven en backend mediante las herramientas de Django. El nombre del Rol nunca determina por sí solo los permisos.

El Superadmin de PanControl posee todos los permisos y constituye una excepción global al esquema de roles de las Empresas.

## 7. Productos

Un Producto pertenece a una Empresa y tiene un nombre único dentro de ella.

La Categoría de Producto queda fuera del MVP. Se reserva para una etapa futura en la que PanControl deba gestionar productos no panificados como café, batidos o productos de heladera.

## 8. Política Comercial

La Política Comercial define cómo se comercializa un Producto bajo determinadas circunstancias.

Una política contiene:

- Modalidad.
- Unidad de medida.
- Precio.
- Condiciones de aplicabilidad.

En el modelo de datos las condiciones se almacenan en un único campo JSONB `condiciones`.

### 8.1 Condiciones MVP

Una política puede no tener condición:

```json
{}
```

Esto representa la política general de la modalidad.

También puede tener una condición basada en cantidad o valor:

```json
{
  "magnitud": "cantidad",
  "operador": "mayor",
  "valor": 6
}
```

La estructura debe ser completa o `{}`. Las claves y valores válidos son controlados por backend.

### 8.2 No ambigüedad

Para una operación concreta debe existir exactamente una Política Comercial aplicable.

El sistema debe impedir la configuración de dos políticas activas que puedan aplicarse simultáneamente a una misma operación.

No existe prioridad entre políticas.

Una política segmentada debe convivir con políticas que cubran los restantes casos cuando esos casos deban ser comercialmente válidos.

### 8.3 Historial de precios

Las políticas comerciales no se modifican para representar un nuevo precio o condición comercial sustancial. Se crea una nueva política y la anterior queda inactiva.

Las políticas históricas no se eliminan.

Un Detalle de Venta conserva la referencia a la Política Comercial utilizada y el monto resultante de la operación, por lo que cambios posteriores no alteran ventas históricas.

### 8.4 Ejemplos

Para chipas pueden existir políticas como:

```text
cantidad <= 5  → venta por unidad
cantidad > 5   → venta por peso
```

Para una modalidad mayorista pueden existir segmentos:

```text
cantidad <= 20 → precio A
cantidad > 20  → precio B
```

Mostrador y Mayorista pueden coexistir porque la modalidad seleccionada determina el conjunto de políticas evaluadas.

## 9. Ventas

Una Venta registra una operación comercial.

En el MVP se utiliza Venta de Mostrador cuando no se identifica al comprador.

Cada Venta contiene uno o varios Detalles de Venta y uno o varios Detalles de Pago.

### 9.1 Carga de cantidades y montos

Para productos comercializados por peso, el frontend puede presentar campos para peso o monto. Según cuál complete el usuario, el frontend prepara el formulario y el backend valida y calcula el resultado correspondiente.

El frontend puede advertir inconsistencias, pero el backend debe validar siempre los valores críticos.

### 9.2 Detalle de Venta

Cada detalle conserva:

- Producto.
- Política Comercial utilizada.
- Cantidad comercialmente relevante.
- Unidad de medida.
- Modalidad.
- Monto resultante.

El monto no vuelve a contrastarse con la política actual después de registrada la operación.

### 9.3 Pagos

Una venta puede ser cancelada mediante uno o varios medios de pago. La suma de los pagos debe coincidir con el total al confirmar la operación.

## 10. Gastos

Un Gasto pertenece a una Empresa y es registrado por un Usuario.

Cada Gasto contiene uno o varios Detalles de Gasto y uno o varios Detalles de Pago.

El precio unitario del gasto es el precio que aparece en el ticket o comprobante.

El total del gasto surge de sus detalles.

## 11. Ciclo de vida

Ventas y Gastos comparten el siguiente ciclo:

```text
BORRADOR
   ↓ confirmar
CONFIRMADA
   ↓ anular
ANULADA
```

El Rol y sus permisos determinan quién puede ejecutar cada acción. El estado determina si la acción es válida.

Las anulaciones son lógicas. Las operaciones de negocio no se eliminan físicamente.

Las modificaciones y anulaciones relevantes deben quedar auditadas.

## 12. Auditoría

PanControl contará con una Auditoría transversal.

Cada entrada registra:

- Empresa.
- Usuario.
- Fecha.
- Entidad y registro afectado.
- Acción.
- Cambios.

`cambios` permite registrar múltiples campos modificados de un mismo registro.

Si una acción afecta varios registros, se generan varias entradas de Auditoría. No se utilizará `operacion_id` en el MVP.

La Auditoría se implementará utilizando las capacidades de Django, incluyendo ContentTypes cuando corresponda.

## 13. Integridad y responsabilidades por capa

### Base de datos

Garantiza PK, FK, unicidad, tipos, CHECK y restricciones estructurales, incluyendo las necesarias para evitar referencias cruzadas entre Empresas.

### Backend

Garantiza:

- autenticación y autorización;
- aislamiento efectivo;
- evaluación de Política Comercial;
- prevención de configuraciones ambiguas;
- cobertura comercial;
- transiciones de estado;
- validación de pagos;
- auditoría;
- reglas transaccionales.

### Frontend

Facilita la carga, muestra advertencias y prepara datos derivados, pero no constituye una barrera de seguridad ni de integridad suficiente por sí sola.

## 14. Fuera del MVP

- Multi-sucursal.
- Dirección mediante Sucursal/Casa Matriz.
- Cliente y funcionalidades asociadas.
- Categoría de Producto.
- Promociones y condiciones temporales avanzadas.
- Funcionalidades comerciales no justificadas por las necesidades actuales.

## 15. Criterio de cierre

La definición funcional fue comparada con el dominio y el modelo de datos. Se verificaron los casos de aislamiento, roles, políticas comerciales, ventas por unidad/peso, gastos, pagos, estados, auditoría y eliminación lógica.

**Resultado: Checkpoint 2 – aprobado conceptualmente.**
