# PanControl
## Modelo del Dominio

**Código:** PC-DOM-001  
**Versión:** 0.1.0  
**Estado:** EN DESARROLLO  
**Checkpoint:** 1 – Modelo del Dominio  
**Fecha de inicio:** 8 de agosto de 2026  
**Documento rector:** PC-DOC-001 v1.0.0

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

Estas entidades son candidatas y no se consideran definitivamente aprobadas hasta completar el análisis del dominio.

---

## 4. Reglas de dominio ya establecidas

### 4.1 Empresa / Tenant

Cada empresa constituye un tenant independiente.

Los datos operativos de una empresa no pueden quedar disponibles para otra empresa.

### 4.2 Usuario

Usuario representa exclusivamente a la persona que utiliza PanControl.

Las operaciones relevantes deberán poder asociarse al usuario responsable.

Cliente no forma parte del dominio del MVP.

### 4.3 Historial comercial

Una operación de venta debe conservar las condiciones comerciales aplicables en el momento en que fue registrada.

Modificar posteriormente el precio o las condiciones de un producto no debe alterar ventas históricas.

### 4.4 Comercialización

El dominio debe permitir representar:

- Venta por unidad.
- Venta por peso.
- Venta mediante packs.
- Cambio de modalidad según cantidad.
- Ingreso de peso para obtener importe.
- Ingreso de importe para obtener peso.

### 4.5 Análisis

Los indicadores y reportes serán información derivada de las operaciones registradas y no deberán convertirse innecesariamente en datos operativos duplicados.

---

## 5. Próximo análisis

El siguiente paso del Checkpoint 1 es determinar con precisión:

1. Qué representa cada entidad.
2. Qué responsabilidad pertenece a cada entidad.
3. Qué información debe conocer cada entidad.
4. Cómo se relacionan entre sí.
5. Qué reglas pertenecen al dominio y cuáles corresponden posteriormente a la implementación.

---

## Estado

**Checkpoint 1 – EN DESARROLLO**

No se considerará aprobado hasta completar todos los criterios establecidos en este documento y obtener aprobación explícita.
