# PanControl

Sistema de inteligencia operativa para panaderías.

## Estado del proyecto

**Checkpoint 2 – Modelo de Datos: APROBADO**

PanControl se desarrolla con una filosofía **API First**, arquitectura web y enfoque **multi-tenant**. El objetivo principal es transformar los datos operativos de una panadería en información útil para la toma de decisiones.

La definición funcional, el modelo del dominio y el modelo de datos se encuentran sincronizados y aprobados al cierre de CP2.

## Documentación oficial

- `docs/functional/PC-DOC-001.md` — Especificación Funcional, v1.5.0.
- `docs/domain/PC-DOM-001.md` — Modelo del Dominio, v2.1.0.
- `docs/data-model/PC-DAT-001.md` — Modelo de Datos, v1.2.0.

## Arquitectura tecnológica

- Frontend: React + TypeScript + Mantine.
- Backend: Python + Django + Django REST Framework.
- Base de datos: PostgreSQL.

Se utilizarán las facilidades provistas por Django cuando resulten adecuadas, especialmente autenticación, Custom User Model, ORM, permisos, ContentTypes y manejo de transacciones.

## Metodología

El desarrollo se realiza mediante checkpoints. No se comienza un checkpoint nuevo hasta que el anterior haya sido completado, probado y aprobado.

## Estado de checkpoints

| Checkpoint | Alcance | Estado |
|---|---|---|
| CP0 | Documentación base | APROBADO |
| CP1 | Modelo del Dominio | APROBADO |
| CP2 | Modelo de Datos | APROBADO |
| CP3 | Próxima etapa | PENDIENTE |

## Próximo paso

**Checkpoint 3 — pendiente de definición y aprobación de alcance.**
