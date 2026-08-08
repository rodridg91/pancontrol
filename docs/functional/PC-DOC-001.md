# PanControl
## Documento de Especificación Funcional

**Código:** PC-DOC-001  
**Versión:** 1.3.0  
**Estado:** APROBADO  
**Checkpoint:** 0 – Documentación Base  
**Fecha:** 8 de agosto de 2026  
**Proyecto:** PanControl  
**Propósito:** Documento rector de la visión, alcance, principios, arquitectura conceptual y metodología del proyecto.

---

## Control de versiones

| Versión | Fecha | Estado | Descripción |
|---|---|---|---|
| 1.3.0 | 08/08/2026 | APROBADO | Sincronización final con el modelo de dominio: roles por empresa, excepción Superadmin y precisión en los detalles de pago de ventas. Aprobación posterior al cierre del Checkpoint 1. |
| 1.2.0 | 08/08/2026 | EN REVISIÓN | Sincronización con el modelo de dominio: categorías de producto fuera del MVP, actualización del modelo de ventas y gastos, y aclaración de sucursales futuras. |
| 1.1.0 | 08/08/2026 | EN REVISIÓN | Incorporación de Cliente al modelo conceptual y definición de Venta de Mostrador. |
| 1.0.0 | 08/08/2026 | APROBADO | Consolidación formal de la documentación base del proyecto y aprobación del Checkpoint 0. |

---

# Índice

1. [Propósito y alcance](#1-propósito-y-alcance)
2. [Visión del proyecto](#2-visión-del-proyecto)
3. [Filosofía del proyecto](#3-filosofía-del-proyecto)
4. [Principios de diseño](#4-principios-de-diseño)
5. [Conceptos y glosario](#5-conceptos-y-glosario)
6. [Arquitectura general](#6-arquitectura-general)
7. [Arquitectura multi-tenant](#7-arquitectura-multi-tenant)
8. [Reglas generales del sistema](#8-reglas-generales-del-sistema)
9. [Alcance del MVP](#9-alcance-del-mvp)
10. [Funcionalidades fuera del MVP](#10-funcionalidades-fuera-del-mvp)
11. [Metodología de desarrollo](#11-metodología-de-desarrollo)
12. [Roadmap y checkpoints](#12-roadmap-y-checkpoints)
13. [Backlog de evolución](#13-backlog-de-evolución)
14. [Criterios de aprobación del Checkpoint 0](#14-criterios-de-aprobación-del-checkpoint-0)
15. [Documentos relacionados](#15-documentos-relacionados)

---

# 1. Propósito y alcance

Este documento establece la definición funcional y conceptual de PanControl durante el Checkpoint 0.

Su objetivo es consolidar las decisiones fundamentales del proyecto antes del inicio del desarrollo técnico.

Este documento define:

- La visión del producto.
- La filosofía de diseño.
- Los principios generales.
- El vocabulario oficial del dominio.
- La arquitectura conceptual.
- El alcance inicial del producto.
- La metodología de desarrollo.
- El roadmap inicial.
- El backlog de evolución.

Este documento **no define todavía** el modelo físico de la base de datos, endpoints concretos de la API, estructura detallada del código ni diseño final de interfaces.

Esos aspectos serán definidos en checkpoints y documentos posteriores.

---

# 2. Visión del proyecto

## 2.1 ¿Qué es PanControl?

PanControl es una plataforma web de gestión para panaderías cuyo objetivo principal es ayudar al dueño del negocio y a sus usuarios a tomar mejores decisiones.

No es un sistema de registro de ventas.

El registro de ventas, gastos, productos y demás operaciones constituye la fuente de datos que alimenta indicadores, estadísticas, reportes y herramientas de análisis.

El valor principal del sistema está en transformar los datos operativos del negocio en información útil para la gestión.

---

# 3. Filosofía del proyecto

## 3.1 Principio fundamental

> **PanControl no es un sistema de registro de ventas. Es un sistema de inteligencia operativa para panaderías.**

Toda funcionalidad deberá cumplir al menos uno de los siguientes objetivos:

- Reducir el tiempo necesario para realizar una tarea.
- Mejorar la calidad de la información.
- Facilitar la toma de decisiones.
- Reducir errores humanos.

Si una funcionalidad no aporta alguno de estos beneficios, deberá cuestionarse su incorporación.

## 3.2 Datos operativos e información analítica

PanControl distinguirá conceptualmente entre:

### Datos operativos

Son hechos registrados durante la operación del negocio.

Ejemplos:

- Ventas.
- Gastos.
- Productos.
- Precios.
- Usuarios.
- Operaciones realizadas.

### Información analítica

Es información derivada de los datos operativos y generada por el sistema.

Ejemplos:

- Ticket promedio.
- Producto más vendido.
- Hora pico.
- Evolución de ventas.
- Rentabilidad.
- Comparaciones entre períodos.

Los datos operativos deberán registrarse una sola vez. La información analítica deberá calcularse a partir de ellos siempre que sea posible, evitando duplicaciones innecesarias.

---

# 4. Principios de diseño

## 4.1 Velocidad

Las operaciones frecuentes, especialmente el registro de ventas, deberán poder realizarse de manera rápida y con la menor cantidad posible de pasos.

## 4.2 Simplicidad

La interfaz deberá mostrar la información necesaria para cada contexto sin agregar complejidad innecesaria.

## 4.3 Datos únicos

Los datos operativos deberán registrarse una sola vez.

Los indicadores y demás información derivada deberán calcularse a partir de los datos originales.

## 4.4 API First

El sistema será diseñado bajo un enfoque API First.

El frontend y futuros clientes consumirán la API. Ningún cliente tendrá acceso directo a la base de datos.

La lógica crítica del negocio residirá en el backend.

## 4.5 Escalabilidad

La arquitectura deberá permitir la evolución del sistema sin requerir rediseños estructurales innecesarios.

## 4.6 El negocio define al software

Las decisiones de software deberán responder a las necesidades reales del negocio.

No se incorporarán funcionalidades únicamente porque sean habituales en otros sistemas.

---

# 5. Conceptos y glosario

## 5.1 Empresa

Representa un negocio dentro del sistema y constituye el tenant principal.

Una empresa posee sus propios:

- Usuarios.
- Roles.
- Productos.
- Políticas Comerciales.
- Ventas.
- Gastos.
- Configuraciones.
- Datos analíticos.

Los datos de una empresa deberán permanecer aislados de los de otras empresas.

## 5.2 Usuario

Es toda persona que utiliza el sistema mediante autenticación.

Ejemplos:

- Dueño.
- Administrador.
- Cajero.
- Encargado.

En el proyecto, el término **usuario** se utilizará exclusivamente para referirse a la persona que utiliza el sistema.

Las operaciones importantes deberán registrar el usuario responsable.

## 5.3 Cliente

Cliente forma parte del modelo del dominio, pero queda fuera del alcance funcional del MVP.

Las ventas del MVP no requerirán identificación del cliente.

El concepto podrá incorporarse funcionalmente posteriormente para funcionalidades como:

- Pedidos online.
- Historial de compras.
- Fidelización.
- Cuenta corriente.
- Entrega a domicilio.
- Reservas.

## 5.4 Venta de Mostrador

Una Venta de Mostrador es una venta realizada a un cliente que no ha sido identificado dentro del sistema.

En el MVP, las ventas habituales de caja serán registradas como Ventas de Mostrador.

Una Venta de Mostrador no requiere asociar un Cliente, aunque la entidad Venta deberá quedar conceptualmente preparada para asociarse a un Cliente en futuras versiones.

## 5.5 Rol

Define los permisos y capacidades de un usuario dentro de una empresa.

Un Rol pertenece a una única Empresa. Una Empresa puede definir múltiples Roles y cada Rol puede ser asumido por múltiples Usuarios de esa Empresa.

Un Usuario asume un único Rol a la vez y no podrá asumir un Rol perteneciente a otra Empresa.

Los nombres y reglas de los Roles pueden variar entre Empresas según sus necesidades.

Roles iniciales previstos como referencia:

- Administrador.
- Cajero.
- Encargado.
- Auditor.

La implementación detallada de permisos se definirá en un checkpoint posterior.

### Superadmin de PanControl

PanControl podrá contar con usuarios pertenecientes a la organización PanControl que actúen como Superadmin.

El Superadmin constituye una excepción al esquema operativo habitual de pertenencia a una Empresa y posee alcance administrativo global y todos los permisos del sistema.

Su intervención estará reservada para situaciones especiales de administración, soporte, mantenimiento o supervisión de la plataforma.

## 5.6 Tenant

Un tenant es el espacio independiente de una empresa dentro de una aplicación multiempresa.

Cada empresa constituye un tenant.

Los usuarios únicamente podrán acceder a la información correspondiente a su tenant, salvo las excepciones administrativas globales previstas para el Superadmin de PanControl.

## 5.7 Política Comercial

La Política Comercial define las condiciones bajo las cuales un producto puede ser comercializado.

El precio no debe considerarse necesariamente un atributo único e inmutable del producto. Puede depender de la modalidad y cantidad de venta.

Para el MVP deberá contemplar los casos reales actualmente existentes en la panadería:

- Venta por unidad.
- Venta por peso.
- Packs de precio fijo.
- Cambio de modalidad según cantidad.

Ejemplos:

- Productos vendidos individualmente.
- Productos vendidos por kilogramo.
- Facturas con precio individual, media docena y docena.
- Chipas vendidas por unidad en cantidades pequeñas, mediante pack a partir de determinada cantidad y por peso cuando corresponda.

La arquitectura deberá permitir futuras reglas comerciales más avanzadas sin necesidad de implementarlas en el MVP.

## 5.8 Datos operativos

Información que representa hechos ocurridos durante la operación del negocio.

## 5.9 Información analítica

Información calculada a partir de los datos operativos para facilitar el análisis y la toma de decisiones.

---

# 6. Arquitectura general

## 6.1 Modelo tecnológico inicial

### Frontend

- React.
- TypeScript.
- Mantine.

### Backend

- Python.
- Django.
- Django REST Framework.

### Base de datos

- PostgreSQL.

## 6.2 Flujo general

```text
Usuario
   ↓
Aplicación Web
   ↓
API REST
   ↓
Backend Django
   ↓
PostgreSQL
```

El usuario interactúa únicamente con la aplicación.

La aplicación se comunica con el backend mediante la API.

El backend aplica las reglas de negocio y accede a la base de datos.

---

# 7. Arquitectura multi-tenant

PanControl será diseñado desde su primera versión como una plataforma multi-tenant.

## 7.1 Base de datos compartida

Inicialmente se utilizará una única base de datos PostgreSQL compartida entre las empresas.

Cada entidad relevante estará asociada a una empresa.

## 7.2 Aislamiento

El backend será responsable de garantizar que un usuario únicamente pueda acceder a los datos de la empresa a la que pertenece.

El aislamiento de datos será una regla crítica de seguridad.

## 7.3 Identificación de la empresa

El usuario no deberá seleccionar manualmente la empresa para operar.

La empresa quedará determinada por la relación entre el usuario autenticado y su empresa.

## 7.4 Evolución futura

La arquitectura deberá permitir evolucionar hacia mecanismos de aislamiento más avanzados si el crecimiento del sistema o los requisitos de seguridad lo justifican.

No se implementará complejidad adicional mientras no exista una necesidad real.

---

# 8. Reglas generales del sistema

## 8.1 Auditoría

Las entidades críticas deberán registrar información suficiente para determinar:

- Quién creó el registro.
- Cuándo se creó.
- Quién realizó la última modificación, cuando corresponda.
- Cuándo se realizó la última modificación.

## 8.2 Eliminación lógica

Cuando un registro deba dejar de estar disponible para operaciones futuras, se priorizará su desactivación o eliminación lógica sobre la eliminación física, preservando el historial cuando sea necesario.

## 8.3 Precios históricos

Una venta deberá conservar las condiciones comerciales y precios aplicables en el momento en que fue registrada.

Una modificación posterior de un producto o de su política comercial no podrá alterar el registro histórico de una venta.

## 8.4 Trazabilidad

Las operaciones críticas deberán poder asociarse con:

- Empresa.
- Usuario.
- Fecha y hora.

## 8.5 Reglas de negocio centralizadas

Las reglas críticas deberán residir en el backend y no depender exclusivamente de validaciones realizadas por el frontend.

---

# 9. Alcance del MVP

El MVP será la primera versión funcional de PanControl capaz de reemplazar las funciones principales actualmente realizadas mediante la planilla de gestión.

## 9.1 Módulo de Usuarios y acceso

Incluirá:

- Inicio de sesión.
- Usuarios.
- Roles y permisos básicos.
- Asociación de usuarios con una empresa.

## 9.2 Módulo de Productos

Incluirá:

- Alta de productos.
- Modificación.
- Activación/desactivación.
- Políticas Comerciales.
- Historial de precios y condiciones comerciales.

La **Categoría de Producto** queda fuera del MVP. Se prevé para futuras versiones, especialmente cuando PanControl deba gestionar catálogos que incluyan productos no panificados, como café, batidos o productos de heladera.

## 9.3 Módulo de Ventas

Incluirá:

- Venta de Mostrador como tipo de venta funcional inicial.
- Preparación conceptual para asociar ventas a un Cliente en futuras versiones.
- Registro de ventas.
- Fecha y hora.
- Usuario responsable.
- Productos vendidos.
- Cantidades.
- Unidad de medida.
- Modalidad de comercialización.
- Monto resultante de cada detalle.
- Total.
- Uno o varios Detalles de Pago.
- Registro histórico de las condiciones comerciales utilizadas.

### Comercialización por unidad

Permitirá registrar cantidades de productos vendidos por unidad.

### Comercialización por peso

Permitirá:

- Ingresar peso y calcular importe.
- Ingresar importe y calcular peso.

La cantidad registrada en el detalle será la cantidad comercialmente relevante para la modalidad utilizada. Por ejemplo, cuando un producto pase a venderse por peso, se registrará el peso efectivamente vendido y no la cantidad inicial de unidades solicitada.

### Packs

Permitirá condiciones como:

- Precio individual.
- Precio por cantidad determinada.
- Precio fijo para packs.

### Cambio de modalidad

Permitirá representar casos en los que un producto cambia su modalidad de comercialización según la cantidad, como las chipas.

El monto resultante del detalle constituye un valor histórico de la operación y no deberá modificarse cuando cambien posteriormente los precios o las políticas comerciales.

## 9.4 Módulo de Gastos

Incluirá:

- Registro de gastos.
- Fecha y hora.
- Usuario responsable.
- Uno o varios Detalles de Gasto.
- Para cada Detalle de Gasto: concepto o nombre, Categoría de Gasto, cantidad y precio unitario.
- Uno o varios Detalles de Pago.
- Total del gasto, determinado a partir de los importes de sus detalles.
- Observaciones.

La Categoría de Gasto pertenece a cada Detalle de Gasto. Por lo tanto, un mismo Gasto puede contener conceptos pertenecientes a categorías diferentes.

El precio registrado en cada Detalle de Gasto es el precio unitario informado en el ticket, comprobante u otra documentación correspondiente.

## 9.5 Dashboard

Incluirá indicadores derivados de los datos operativos, inicialmente orientados a:

- Ventas.
- Gastos.
- Ganancia.
- Ticket promedio.
- Productos vendidos.
- Ventas por horario.
- Medios de pago.

## 9.6 Reportes

Incluirá inicialmente:

- Ventas por período.
- Ventas por producto.
- Gastos por categoría.
- Evolución temporal.
- Información necesaria para análisis de gestión.

La categorización de productos y los reportes basados en Categoría de Producto quedan fuera del MVP y podrán incorporarse cuando esa funcionalidad sea implementada.

La definición detallada de cada indicador y reporte se realizará en los checkpoints correspondientes.

---

# 10. Funcionalidades fuera del MVP

Las siguientes funcionalidades quedan previstas para futuras versiones y no deberán incorporarse al MVP salvo que una decisión posterior modifique formalmente su alcance:

- Control de stock.
- Producción.
- Recetas.
- Compras.
- Proveedores.
- Facturación electrónica.
- Gestión de clientes.
- Pedidos online.
- Programa de fidelización.
- Integración con Mercado Pago.
- Aplicaciones móviles.
- Promociones por horario.
- Promociones por día de la semana.
- Descuentos por cliente.
- Motor avanzado de promociones.
- Gestión de múltiples sucursales.
- Categorías de Producto y clasificación de productos.
- Otras reglas comerciales avanzadas.

La arquitectura podrá prever estas capacidades cuando resulte conveniente, pero no se desarrollarán funcionalmente hasta que formen parte de una versión posterior.

---

# 11. Metodología de desarrollo

PanControl será desarrollado mediante una secuencia de checkpoints.

## 11.1 Regla principal

> **No se comienza un checkpoint nuevo hasta que el anterior haya sido completamente finalizado, probado y aprobado.**

## 11.2 Estados

Cada checkpoint podrá encontrarse en uno de los siguientes estados:

```text
Pendiente
   ↓
En desarrollo
   ↓
Funcional
   ↓
Probado
   ↓
Aprobado
```

## 11.3 Definition of Ready

Antes de comenzar un checkpoint deberán cumplirse las condiciones necesarias para trabajar sobre él.

Un checkpoint no estará listo si existen decisiones previas fundamentales sin resolver.

## 11.4 Definition of Done

Un checkpoint se considerará terminado únicamente cuando:

- La funcionalidad o documentación correspondiente esté completa.
- Cumpla las reglas de negocio definidas.
- Haya sido probada.
- No rompa funcionalidades previamente aprobadas.
- La documentación correspondiente esté actualizada.
- Las decisiones relevantes hayan sido registradas.
- Haya sido revisado y aprobado.

## 11.5 Estado desplegable

Cada checkpoint que incluya software deberá dejar el proyecto en un estado potencialmente desplegable.

## 11.6 Código provisorio

No se utilizarán soluciones deliberadamente provisorias cuando se conozca que deberán ser reemplazadas posteriormente.

Si una funcionalidad no debe desarrollarse todavía, permanecerá fuera del alcance hasta que corresponda.

## 11.7 Regla de arquitectura

> **La arquitectura puede anticiparse a las funcionalidades. Las funcionalidades no deberán obligar a introducir soluciones improvisadas que deterioren la arquitectura.**

Si una nueva funcionalidad requiere cambios estructurales importantes, primero se evaluará la arquitectura y luego se implementará la funcionalidad.

## 11.8 Checkpoints aprobados

Un checkpoint aprobado constituye una referencia estable del proyecto.

Los documentos aprobados no deberán modificarse silenciosamente.

Todo cambio posterior deberá quedar registrado mediante una nueva versión y un historial de modificaciones.

---

# 12. Roadmap y checkpoints

## Checkpoint 0 – Documentación Base

Objetivo:

Establecer la visión, principios, alcance, arquitectura conceptual y metodología del proyecto.

Estado actual:

**Aprobado en versión 1.0.0 y actualizado posteriormente en versiones aprobadas; la versión vigente de este documento es la 1.3.0.**

## Checkpoint 1 – Modelo del Dominio

Objetivo:

Identificar y definir las entidades reales del negocio, sus responsabilidades, relaciones y reglas.

**Estado: Aprobado y cerrado.**

Todavía no se definirá el modelo físico de la base de datos.

## Checkpoint 2 – Modelo de Datos

Objetivo:

Transformar el modelo conceptual del dominio en un modelo de datos implementable.

## Checkpoint 3 – Backend Base

Objetivo:

Construir la base técnica del backend, autenticación, multi-tenancy, usuarios, empresas, roles y API inicial.

## Checkpoint 4 – Productos

Objetivo:

Implementar completamente el módulo de productos y las políticas comerciales definidas para el MVP.

## Checkpoint 5 – Ventas

Objetivo:

Implementar el registro completo de ventas y sus reglas comerciales.

## Checkpoint 6 – Gastos

Objetivo:

Implementar el registro y análisis básico de gastos.

## Checkpoint 7 – Dashboard

Objetivo:

Transformar los datos operativos disponibles en indicadores útiles para la gestión.

## Checkpoint 8 – Reportes

Objetivo:

Implementar las herramientas de análisis y consulta definidas para el MVP.

## Checkpoint 9 – Hardening

Objetivo:

Revisión integral de:

- Seguridad.
- Permisos.
- Auditoría.
- Backups.
- Logs.
- Pruebas.
- Rendimiento.
- Integridad de datos.
- Manejo de errores.

## Checkpoint 10 – Versión 1.0

Objetivo:

Validar que PanControl pueda utilizarse como herramienta principal de gestión en una panadería real y que el MVP cumpla su propósito.

---

# 13. Backlog de evolución

El backlog contiene ideas y funcionalidades identificadas durante el análisis que no forman parte del MVP.

Su existencia no implica compromiso de implementación inmediata.

## Comercial

- Promociones por horario.
- Promociones por día.
- Descuentos por cliente.
- Motor configurable de promociones.
- Campañas comerciales.

## Operación

- Stock.
- Producción.
- Recetas.
- Compras.
- Proveedores.
- Integración con balanzas.
- Gestión de múltiples sucursales.
- Categorías de Producto para ampliar y clasificar el catálogo.

## Clientes

- Gestión de clientes.
- Pedidos online.
- Historial de compras.
- Fidelización.
- Cuenta corriente.
- Delivery.

## Integraciones

- Mercado Pago.
- Facturación electrónica.
- Aplicaciones móviles.

## Inteligencia

- Proyecciones.
- Recomendaciones.
- Análisis predictivo.
- Automatización de decisiones.

Las nuevas ideas deberán evaluarse antes de incorporarse al MVP o a una versión posterior.

---

# 14. Criterios de aprobación del Checkpoint 0

El Checkpoint 0 podrá aprobarse cuando se cumplan todos los siguientes puntos:

- [x] Visión del proyecto definida.
- [x] Filosofía del proyecto definida.
- [x] Principios de diseño definidos.
- [x] Conceptos fundamentales y glosario definidos.
- [x] Arquitectura conceptual definida.
- [x] Estrategia multi-tenant definida.
- [x] Reglas generales definidas.
- [x] Alcance inicial del MVP definido.
- [x] Funcionalidades fuera del MVP identificadas.
- [x] Metodología de desarrollo definida.
- [x] Definition of Ready definida.
- [x] Definition of Done definida.
- [x] Roadmap inicial definido.
- [x] Backlog de evolución creado.
- [x] Revisión final y aprobación formal de la versión 1.0.0.

La versión 1.3.0 fue revisada, sincronizada con el modelo de dominio y aprobada como versión vigente del documento funcional.

---

# 15. Documentos relacionados

Los siguientes documentos serán creados durante los próximos checkpoints:

| Código | Documento | Estado |
|---|---|---|
| PC-DOC-001 | Documento de Especificación Funcional | Aprobado (v1.3.0) |
| PC-DOM-001 | Modelo del Dominio | Aprobado (v1.7.0) |
| PC-DB-001 | Modelo de Datos | Pendiente |
| PC-API-001 | Especificación de API | Pendiente |
| PC-UX-001 | Sistema UX/UI | Pendiente |
| PC-ARC-001 | Arquitectura Técnica | Pendiente |

---

# Anexo A – Principio rector

> **Primero diseñamos el negocio. Después diseñamos el software. Por último escribimos el código.**

PanControl se desarrollará para resolver primero las necesidades reales de una panadería. La posibilidad de comercializarlo posteriormente como producto será una consecuencia de construir un sistema sólido, útil y escalable.

---

# Anexo B – Criterio de producto

> **PanControl no se desarrolla para vender software. Se desarrolla para gestionar una panadería real. Si resuelve ese problema de manera sobresaliente, entonces estará listo para venderse.**

---

# Estado del documento

**PC-DOC-001 – Versión 1.3.0**

**Estado actual: APROBADO**

La versión 1.3.0 fue revisada y aprobada como versión vigente del documento funcional. Los cambios posteriores deberán registrarse mediante una nueva versión y su correspondiente revisión.
